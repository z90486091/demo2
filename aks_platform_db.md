# AKS to platform dbs - discussion
## Q1
How do I connect from aks on a spoke to a database on another spoke... Different subscriptions..hub.spoke network architecture and spoke to spoke communication is not allowed
### Answer
This is a general Azure networking question, not really a codebase question. The repo is Azure/bicep. I could search for relevant examples (private endpoints, hub-spoke) in bicep repo, but the question is conceptual. Answer: use Private Endpoints + DNS, or VNet peering via hub transit (but spoke-to-spoke not allowed), so options: private endpoint in the AKS spoke, or expose via hub firewall/NVA, or Private Link. Search bicep repo for private endpoint examples to cite.Answer the networking question conceptually, citing bicep samples.Since spoke-to-spoke traffic is blocked (a common hub-spoke policy where each spoke only routes through the hub firewall and lateral spoke traffic is denied), the standard solution is **Azure Private Link / Private Endpoints** — it doesn't require any VNet routing between the spokes at all.

## Recommended approach: Private Endpoint in the AKS spoke

1. **Create a private endpoint for the database inside the AKS spoke's VNet** (in a dedicated subnet). The endpoint gets a private IP *local to your spoke*, so AKS pods reach it over the local VNet — no spoke-to-spoke traffic ever occurs. Private endpoints work across subscriptions and even across tenants (the connection just needs approval on the resource side). The pattern is: `Microsoft.Network/privateEndpoints` with a `privateLinkServiceConnections` entry pointing at the database resource ID and the appropriate `groupIds` (e.g. `sqlServer` for Azure SQL, `Sql` for Cosmos DB, `postgresqlServer`, etc.) — see `src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep` for a Cosmos DB example. bicep:71-88 

2. **Disable public network access** on the database (`publicNetworkAccess: 'Disabled'`) so traffic can only flow over the private endpoint. bicep:64-68 

3. **Sort out DNS.** The database's public FQDN must resolve to the private endpoint IP. Two pieces:
   - A Private DNS Zone (e.g. `privatelink.database.windows.net`) linked to the **AKS spoke VNet** via `Microsoft.Network/privateDnsZones/virtualNetworkLinks`. bicep:116-130 
   - A `privateDnsZoneGroups` resource on the endpoint to auto-register the A record. bicep:132-144 

   Cross-subscription caveat: if your org centralizes `privatelink.*` zones in the hub subscription, link the AKS spoke VNet to that existing zone instead of creating a new one — a zone name can only exist once. If AKS uses a custom DNS server or the hub's DNS forwarder, make sure that resolver can resolve the zone too.

## Alternatives (if Private Link isn't possible)

- **Route through the hub firewall**: if "spoke-to-spoke not allowed" is a firewall *policy* rather than a hard rule, you can request an explicit allow rule on the hub firewall/NVA for AKS-subnet → database-subnet on the DB port. This keeps traffic private but requires a policy exception. The `hub-and-spoke` sample shows the typical topology with an Azure Firewall in the hub and UDRs forcing spoke traffic through it. bicep:52-88 
- **Private Link Service**: if the "database" is a self-hosted DB behind a Standard Load Balancer rather than a PaaS resource, publish it via a Private Link Service in its spoke and consume it via a private endpoint in the AKS spoke — same cross-subscription mechanics.
- **Public endpoint + firewall rules** (last resort): works but exposes the DB to the internet path; not recommended.

Private Endpoint is the cleanest fit for your constraints: no peering changes, no firewall exceptions, and it works across subscriptions natively.
### Citations
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep (L64-68)
```text
    databaseAccountOfferType: 'Standard'
    enableAutomaticFailover: false
    enableMultipleWriteLocations: false
    publicNetworkAccess: publicNetworkAccess
  })
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep (L71-88)
```text
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2020-06-01' = {
  name: privateEndpointName
  location: location
  properties: {
    subnet: {
      id: subNet.id
    }
    privateLinkServiceConnections: [
      {
        name: 'MyConnection'
        properties: {
          privateLinkServiceId: databaseAccount.id
          groupIds: ['Sql']
        }
      }
    ]
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/private-endpoint-webapp/main.bicep (L116-130)
```text
resource privateDNSZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: privateDNSZoneName
  location: 'global'
}

resource virtualNetworkLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  name: '${privateDNSZone.name}/${privateDNSZone.name}-link'
  location: 'global'
  properties: {
    registrationEnabled: false
    virtualNetwork: {
      id: virtualNetwork.id
    }
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/private-endpoint-webapp/main.bicep (L132-144)
```text
resource privateDNSZoneGroup 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2020-06-01' = {
  name: '${privateEndpoint.name}/dnsgroupname'
  properties: {
    privateDnsZoneConfigs: [
      {
        name: 'config1'
        properties: {
          privateDnsZoneId: privateDNSZone.id
        }
      }
    ]
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/hub-and-spoke/main.bicep (L52-88)
```text
module Hubfwl 'modules/fwl.bicep' = {
  name: 'hub-fwl'
  scope: hubrg
  params: {
    prefix: 'hub'
    hubId: hubVNET.outputs.id
  }
}

module HubToSpokePeering 'modules/peering.bicep' = {
  name: 'hub-to-spoke-peering'
  scope: hubrg
  params: {
    localVnetName: hubVNET.outputs.name
    remoteVnetName: 'spoke'
    remoteVnetId: spokeVNET.outputs.id
  }
}

module SpokeToHubPeering 'modules/peering.bicep' = {
  name: 'spoke-to-hub-peering'
  scope: spokerg
  params: {
    localVnetName: spokeVNET.outputs.name
    remoteVnetName: 'hub'
    remoteVnetId: hubVNET.outputs.id
  }
}

module route 'modules/rot.bicep' = {
  name: 'spoke-rot'
  scope: spokerg
  params: {
    prefix: 'spoke'
    azFwlIp: Hubfwl.outputs.privateIp
  }
}
```
## Q2
Vnets are separated
### Answer
User clarifies VNets are separated — no peering/routing at all. Private endpoint still works: it creates a NIC in the AKS spoke VNet, traffic goes over Microsoft backbone via Private Link, no VNet connectivity needed. Confirm and explain.That's fine — Private Link doesn't need any VNet connectivity between the two sides. That's exactly why it's the right answer here.

How it works with fully separated VNets:

- The **private endpoint is just a NIC in your AKS spoke's subnet** with an IP from *your* VNet range. AKS pods connect to that local IP.
- Traffic from that NIC to the database travels over the **Microsoft backbone via Private Link** — it never touches VNet peering, the hub firewall, or any route table. The two VNets stay completely isolated.
- Cross-subscription is supported natively: you create the `Microsoft.Network/privateEndpoints` resource in the AKS subscription, referencing the database's resource ID in the other subscription. The connection shows up as *pending* on the database side until someone with rights on it approves it (or you approve via `privateEndpointConnections` if you have access to both subs). bicep:71-88 

The only real gotcha is **DNS**: the database FQDN must resolve to the endpoint's private IP inside the AKS spoke. Link a `privatelink.*` zone to the AKS spoke VNet (or to whatever DNS the cluster actually uses — watch out if AKS is configured with a custom DNS server pointing at the hub, since that resolver needs the zone too). bicep:116-144 

One caveat: if the database is **not** a PaaS resource (e.g., a self-hosted DB on a VM in the other spoke), a private endpoint can't attach to it directly. In that case the DB side must first be published behind a Standard Load Balancer + **Private Link Service**, and then your AKS spoke consumes it with a private endpoint the same way.
### Citations
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep (L71-88)
```text
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2020-06-01' = {
  name: privateEndpointName
  location: location
  properties: {
    subnet: {
      id: subNet.id
    }
    privateLinkServiceConnections: [
      {
        name: 'MyConnection'
        properties: {
          privateLinkServiceId: databaseAccount.id
          groupIds: ['Sql']
        }
      }
    ]
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/private-endpoint-webapp/main.bicep (L116-144)
```text
resource privateDNSZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: privateDNSZoneName
  location: 'global'
}

resource virtualNetworkLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  name: '${privateDNSZone.name}/${privateDNSZone.name}-link'
  location: 'global'
  properties: {
    registrationEnabled: false
    virtualNetwork: {
      id: virtualNetwork.id
    }
  }
}

resource privateDNSZoneGroup 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2020-06-01' = {
  name: '${privateEndpoint.name}/dnsgroupname'
  properties: {
    privateDnsZoneConfigs: [
      {
        name: 'config1'
        properties: {
          privateDnsZoneId: privateDNSZone.id
        }
      }
    ]
  }
}
```
## Q3
Db has vnet integration so I can't create a private link endpoint?
### Answer
User confuses VNet integration (delegated subnet on DB side, e.g., Azure SQL MI, PostgreSQL Flexible Server, App Service) with private endpoint support. VNet integration is outbound/regional injection; private endpoints are inbound — they can coexist for many services, but some (e.g., PostgreSQL Flexible Server with VNet integration) cannot use private endpoints simultaneously. Clarify.Not necessarily — it depends on which database service it is. "VNet integration" and "private endpoint" are different mechanisms and aren't mutually exclusive in general:

- **VNet integration** (a delegated subnet on the DB side) controls how the service is *injected into* a VNet — it's about the service's own placement/outbound path.
- **Private endpoint** is an *inbound* access path — a NIC in *your* VNet that tunnels to the resource instance.

For most PaaS databases (Azure SQL, Cosmos DB, Storage, Key Vault, etc.) you can have both: the service sits in its VNet/subscription, and you add a private endpoint in your AKS spoke regardless of how the service itself is networked. The endpoint attaches to the *resource*, not to its VNet.

However, there are real exceptions where you're right:

- **Azure Database for PostgreSQL Flexible Server** and **MySQL Flexible Server**: if deployed with VNet integration (private access), you **cannot** add a private endpoint — it's one or the other, chosen at creation time.
- **SQL Managed Instance**: lives in its own delegated subnet; private endpoints aren't supported the same way.
- Some legacy/Classic-style deployments have similar restrictions.

If your DB is one of those VNet-injected-only services, your options are:

1. **Hub firewall exception** — ask for an allow rule permitting AKS-subnet → DB-subnet on the DB port. This is the standard answer when Private Link is off the table, since spoke-to-spoke through the hub is a policy decision, not a technical limit.
2. **Private Link Service** — put an internal Standard Load Balancer in front of the DB (works for VM-hosted or ILB-fronted services), publish it as a Private Link Service in the DB subscription, and consume it via a private endpoint in the AKS spoke. This works even for VNet-injected resources since the LB sits in the same VNet.
3. **Redeploy/migrate** the DB without VNet integration so private endpoints become available — usually not practical.

Which database service is it? That determines whether the private endpoint path is actually blocked.
## Q4
The db is azure postgres flexible server
### Answer
PostgreSQL Flexible Server with VNet integration can't use private endpoints. Options: hub firewall exception, Private Link Service via ILB (Flexible Server doesn't have a public IP behind LB — actually PLS requires an LB in front; Flexible Server VNet-injected has a private IP in the delegated subnet, so you could put an ILB with backend pointing to that IP? ILB backend pools can target IPs — yes, ILB supports backend pool by IP address, so PLS over ILB targeting the server's private IP works). Or redeploy without VNet integration.That confirms it — **PostgreSQL Flexible Server deployed with VNet integration cannot use private endpoints**. Microsoft made it an either/or choice at server creation: VNet-injected (delegated subnet) or private-endpoint-based access. There's no way to bolt a private endpoint onto a VNet-integrated Flexible Server afterward.

Your realistic options:

1. **Hub firewall exception (most practical).** "Spoke-to-spoke not allowed" is a firewall/NSG policy, not a technical limit — both spokes already route through the hub. Request an explicit allow rule on the hub firewall/NVA: AKS pod/subnet CIDR → Flexible Server's delegated subnet IP on TCP 5432. The server already has a private IP in its spoke, so once the firewall permits it, connectivity just works. DNS resolves normally since the server's FQDN already points at its private IP.

2. **Private Link Service + internal load balancer.** Deploy an internal Standard LB in the DB spoke with a backend pool targeting the Flexible Server's private IP (ILB backend pools support IP-based targets), then publish it via a Private Link Service. Your AKS spoke consumes it with a private endpoint — no spoke-to-spoke routing needed, works cross-subscription. This adds an extra hop and a health probe on 5432, but preserves the "no lateral traffic" policy.

3. **Redeploy the server without VNet integration.** Then private endpoints become available. Requires migration (dump/restore or logical replication), so usually only worth it if option 1 is politically impossible and option 2 is too complex.

If the "no spoke-to-spoke" rule is a hard security boundary that can't get exceptions, option 2 is the only path that keeps the DB private. Otherwise option 1 is the simplest — it's a single firewall rule, and the traffic never leaves the Microsoft backbone.
## Q5
Tldr
### Answer
Summarize.**TL;DR:** Postgres Flexible Server with VNet integration can't use private endpoints. Your options:

1. **Hub firewall rule** allowing AKS spoke → DB spoke on port 5432 — simplest, needs a policy exception.
2. **Private Link Service** — internal load balancer in front of the DB's private IP, consumed via private endpoint in the AKS spoke — keeps the no-spoke-to-spoke rule.
3. **Redeploy the DB** without VNet integration to enable private endpoints — requires migration.
## Q6
1 and 3 are no-go
### Answer
User picks option 2: Private Link Service + ILB. Explain how to set it up for Flexible Server.Then **Private Link Service + internal load balancer** is your path. Here's what it looks like:

**DB spoke (DB subscription):**
1. Internal Standard Load Balancer with:
   - Frontend private IP in a subnet in the DB spoke VNet
   - Backend pool targeting the Flexible Server's private IP (ILB backend pools support IP-based targets — the server's IP is in its delegated subnet)
   - Health probe on TCP 5432
   - Load balancing rule forwarding TCP 5432
2. Private Link Service (`Microsoft.Network/privateLinkServices`) attached to that LB's frontend IP configuration.

**AKS spoke (AKS subscription):**
3. Private endpoint in a subnet in the AKS spoke VNet, with `privateLinkServiceId` pointing at the PLS resource ID from the other subscription. The connection lands as *pending* on the PLS until approved — either approve manually in the portal/CLI, or add the AKS subscription to the PLS `visibility`/`autoApproval` lists to skip manual approval.
4. DNS: create an A record (e.g., in a `privatelink.postgres.database.azure.com` zone linked to the AKS VNet, or just a static entry in whatever DNS the cluster uses) mapping the server's FQDN to the private endpoint IP. Alternatively, point your app's connection string at the endpoint IP directly — but keep the FQDN for TLS, since Postgres validates the certificate hostname.

**Caveats:**
- The Flexible Server's private IP should be stable, but verify — if it ever changes, the ILB backend breaks. Check whether your deployment exposes a stable IP.
- TLS still works end-to-end; the LB is just TCP passthrough.
- `sslmode=require` (or `verify-full`) in the connection string as usual.

Net result: AKS pods → private endpoint (local IP) → Private Link over the Microsoft backbone → PLS → ILB → Postgres. No peering, no firewall exception, no spoke-to-spoke routing.
## Q7
How can I check?
Check whether your deployment exposes a stable IP.
### Answer
User asks how to check the Flexible Server's private IP stability. Answer: resolve FQDN, check via az CLI, DNS lookup. This is general Azure knowledge; no repo search needed really.A few ways to check the Flexible Server's private IP:

**Resolve the server's FQDN** — from a VM/pod in the DB spoke (or anywhere that can resolve it):

```bash
nslookup <server-name>.postgres.database.azure.com
```

The returned private IP is what the ILB backend pool should target.

**Via Azure CLI:**

```bash
az postgres flexible-server show \
  -g <db-resource-group> -n <server-name> \
  --query "{fqdn: fullyQualifiedDomainName, network: network}"
```

This shows the FQDN and the delegated subnet it's injected into — the IP itself isn't directly exposed as a property, so DNS resolution is the reliable way to get it.

**On stability:** Microsoft doesn't document the VNet-injected IP as guaranteed-static, but in practice it stays fixed for the life of the server — it's allocated from the delegated subnet at provisioning. The realistic risks are:

- **HA failover** — if zone-redundant HA is enabled, a failover *can* move the IP to the standby's subnet. Check `highAvailability` in the CLI output above; if it's `ZoneRedundant` or `SameZone`, verify the IP after any failover event.
- **Major maintenance/restore operations** — rare, but a point-in-time restore creates a *new* server with a new IP.

Practical safeguard: after building the ILB, re-run `nslookup` periodically (or alert on the health probe going down) so you catch an IP change rather than discovering it via an outage. If HA is enabled, test a forced failover once to confirm whether the IP survives.
## Q8
Db subnet will be a cidr
### Answer
User notes the DB subnet is a CIDR — meaning ILB backend pool can target the subnet CIDR? Actually ILB backend pools by IP require specific IPs, not CIDR. But you can add the whole subnet? No — backend pool IP entries must be individual IPs. However, you could target the server's IP. Alternatively, if the delegated subnet is small, you could add multiple IPs? Azure ILB backend pools support up to N IP addresses; you can't specify a CIDR. But you could add the subnet's IPs — Flexible Server only uses one. Point: you still need the specific IP; CIDR doesn't help directly, though a small delegated subnet means few possible IPs. Respond concisely.Right — the delegated subnet is a CIDR range, but the Flexible Server only occupies **one IP** within it. ILB backend pools don't accept a CIDR; each backend entry must be an individual IP address.

Two implications:

- You still need to resolve the server's actual IP (via `nslookup` on the FQDN) and add that single IP to the backend pool.
- If the delegated subnet is small (e.g., a /28), a defensive option is to add **all usable IPs in the subnet** to the backend pool. Only the one the server actually holds will pass the health probe on TCP 5432, so traffic goes to the right place — and if the IP ever moves within the subnet (e.g., after HA failover), the LB self-heals without you updating the backend.

The second approach only works if nothing else in that subnet listens on 5432 — which should be true, since it's a delegated subnet reserved for Postgres. Check the subnet size first; if it's large, stick with the single resolved IP plus monitoring on the health probe.
## Q9
What can target a fqdn? App gateway? If not a load balancer
### Answer
Question: what can target an FQDN as backend? Azure Load Balancer can't. Application Gateway supports FQDN backend pools. Also Azure Firewall, NAT? For Private Link Service, it requires a Standard LB frontend — PLS can't attach to App Gateway. So if using FQDN backend, App Gateway works but then PLS can't front it... Actually PLS requires standard LB. So options: App Gateway with FQDN backend (but it's L7, adds HTTP semantics — Postgres is TCP, App Gateway is HTTP/HTTPS only, so it can't proxy raw TCP 5432!). Important: App Gateway is L7 HTTP(S) only — cannot forward Postgres TCP. So answer: LB can't do FQDN; App Gateway can but is L7-only so useless for Postgres. Alternatives: keep IP-based LB backend, or use a VM running nginx/haproxy streaming proxy resolving FQDN, behind ILB+PLS.Application Gateway does support FQDN targets in its backend pool — but it won't help you here, because it's **L7 only (HTTP/HTTPS)**. Postgres speaks raw TCP on 5432, and App Gateway can't proxy that. So for this use case it's a dead end.

What can/can't target an FQDN:

- **Azure Load Balancer**: no — backend pools are NICs or static IPs only.
- **Application Gateway**: yes, FQDN backends — but HTTP/S only, so unusable for Postgres.
- **Azure Firewall**: supports FQDN rules, but that's egress filtering, not a load-balanced frontend for PLS.
- **Private Link Service itself**: must attach to a Standard LB frontend — no FQDN option.

If you genuinely need FQDN-based targeting (e.g., the server IP isn't stable), the workable pattern is:

**ILB → proxy VM/VMSS → Postgres FQDN.** Put a small VM (or VMSS) running an L4 proxy like **nginx `stream`**, **HAProxy**, or **Envoy TCP proxy** in the DB spoke. The proxy resolves `server.postgres.database.azure.com` and forwards TCP 5432. The ILB backend pool targets the proxy VM's NIC/IP (static, under your control), and PLS fronts the ILB as before. HAProxy/nginx re-resolve the FQDN, so if the server's IP changes, the proxy follows it automatically.

That adds a component to manage, but it's the standard way to get FQDN semantics into a Private Link chain for a non-HTTP workload. If the IP turns out to be stable in practice, skip the proxy and just use the IP backend directly — simpler and fewer failure modes.
## Q10
Alb with target as db nic?
### Answer
User asks: ALB (Azure Load Balancer) with target as DB NIC? Flexible Server is VNet-injected — it doesn't expose a NIC you can target. The server has a private IP in the delegated subnet but no visible NIC resource in your subscription. So NIC-based backend pool won't work; IP-based backend works.No — a VNet-injected Flexible Server doesn't have a NIC you can target. The server gets a private IP in the delegated subnet, but that NIC lives in a Microsoft-managed subscription and isn't a resource in yours. NIC-based backend pools only work for VMs/VMSS NICs that exist in your subscription.

That's exactly why the **IP-based backend pool** is the right mechanism here: you add the server's private IP (resolved from the FQDN) as a backend entry — Azure ILB supports arbitrary IPs as long as they're reachable within the VNet. The delegated subnet IP qualifies.

So the setup stays:

- ILB frontend: private IP in a normal subnet in the DB spoke
- Backend pool: the Flexible Server's private IP (or all usable IPs in the delegated subnet, per the earlier trick)
- Health probe: TCP 5432
- Rule: TCP 5432 passthrough
- PLS on the ILB frontend → private endpoint in the AKS spoke

One thing to verify: the delegated subnet's NSG (if any) must allow inbound 5432 from the ILB frontend subnet — delegated subnets often have restrictive NSGs or none at all.
## Q11
What would change the ip address of a postgres flexible server with vnet integration? Eg a db server re-start etc or ?
### Answer
General Azure knowledge question. Answer directly.For a VNet-integrated Flexible Server, the private IP is allocated from the delegated subnet at provisioning and is generally stable. What can change it:

**Likely to change the IP:**
- **HA failover** — with zone-redundant or same-zone HA enabled, the standby can take over with a different IP in the delegated subnet. This is the main realistic risk.
- **Point-in-time restore / geo-restore** — creates a *new* server with a new IP (and new name, unless you rename).
- **Changing the network config** — e.g., moving to a different delegated subnet or VNet (requires redeployment in most cases anyway).
- **Delete + recreate** — obviously.

**Unlikely to change the IP:**
- **Simple restart / stop-start** — the IP allocation persists across restarts. Microsoft doesn't guarantee it contractually, but restarts don't reallocate in practice.
- **Scaling compute/storage** — in-place operation, IP stays.
- **Minor version patching / maintenance windows** — normally in-place; the IP survives.

**The honest caveat:** Microsoft doesn't document the injected IP as a guaranteed-static property — the FQDN is the stable contract, the IP is an implementation detail. That's why the earlier suggestions were:

- Add all usable IPs in the delegated subnet to the ILB backend pool (self-heals if the IP moves within the subnet), or
- Put an L4 proxy (HAProxy/nginx stream) behind the ILB that resolves the FQDN, or
- At minimum, alert on the ILB health probe so an IP change pages you instead of silently breaking connectivity.

If HA is enabled on the server, treat the IP as *will eventually change* and pick one of the first two options. If it's a single-node server, the IP-backend approach with probe alerting is probably fine.
## Q12
Can ilb read from some mapping which stays updated for a fqdn even if db ip ever changes
### Answer
Question: can ILB dynamically resolve FQDN? No — ILB backend pools are static IPs/NICs, no DNS resolution. Options: automation (Function/Automation runbook updating backend pool via API on DNS change), or proxy VM resolving FQDN. Answer directly.No — Azure Load Balancer backend pools are static configuration. The LB data plane doesn't do DNS resolution; whatever IPs you register are what it uses until something updates them via the control plane. There's no "resolve this FQDN continuously" option.

To get that behavior you need one of:

1. **Automation that syncs DNS → backend pool.** A small Azure Function or Automation runbook on a timer (e.g., every 5 min) that resolves `server.postgres.database.azure.com`, compares it to the ILB backend pool entries, and calls `az network lb address-pool update` (or the REST API) if it changed. Cheap, no extra infra in the data path, but there's a gap between IP change and sync — mitigate by also triggering it off the health probe alert.

2. **L4 proxy behind the ILB (the cleaner answer).** HAProxy or nginx `stream` on a VM/VMSS resolves the FQDN itself — nginx can re-resolve on a `resolver` interval, HAProxy supports DNS SRV/A resolution for server lines. The ILB backend points at the proxy's static IP, and the proxy follows the DB's IP automatically. This is the only option with no control-plane lag.

3. **All-subnet-IPs backend trick** (from earlier) — works only if the IP stays within the delegated subnet, which covers the HA-failover case but not a subnet/VNet move.

If you want zero data-path components, option 1 is the pragmatic choice — IP changes are rare events, and pairing the sync job with a probe-down alert keeps the blind spot small. If you want it self-healing with no automation to maintain, option 2.
## Q13
Option 2 solution. E2e with all components
### Answer
User wants end-to-end architecture for option 2: ILB → proxy VM (HAProxy/nginx) → Postgres FQDN, with PLS + private endpoint. Provide full component list and traffic flow. Maybe cite bicep samples for private endpoint/PLS. Could search repo for privateLinkServices examples quickly.Provide E2E architecture for option 2. No more searches needed — write the answer with diagram and component list.End-to-end design for the proxy-based Private Link chain:

```mermaid
flowchart LR
    subgraph AKSsub["AKS subscription"]
        Pod["AKS pod"] --> PE["Private endpoint<br/>(NIC in AKS spoke subnet)"]
    end
    PE -->|"Private Link (Microsoft backbone)"| PLS
    subgraph DBsub["DB subscription"]
        PLS["Private Link Service"] --> ILB["Internal Standard LB<br/>frontend private IP"]
        ILB --> VMSS["Proxy VMSS<br/>HAProxy/nginx stream"]
        VMSS -->|"resolves FQDN"| PG["Postgres Flexible Server<br/>(delegated subnet)"]
    end
```

## Components

**DB subscription / DB spoke:**

1. **Proxy tier** — a small VMSS (2+ instances for HA) or VMs running HAProxy/nginx `stream`. Config resolves `<server>.postgres.database.azure.com` and forwards TCP 5432. HAProxy example:

   ```
   listen pg
       bind *:5432
       mode tcp
       server pg1 <server>.postgres.database.azure.com:5432 resolvers dns check
   ```

   With a `resolvers` section pointing at Azure DNS (`168.63.129.16`) and a short `hold`/`resolve` interval, the proxy re-resolves the FQDN continuously — DB IP changes are absorbed here.

2. **Internal Standard Load Balancer** — frontend private IP in a normal (non-delegated) subnet; backend pool = proxy VMSS NICs; health probe TCP 5432 (or a dedicated probe port on the proxy that checks upstream connectivity); rule TCP 5432 → 5432.

3. **Private Link Service** (`Microsoft.Network/privateLinkServices`) — attached to the ILB frontend IP config. Set `visibility`/`autoApproval` subscription lists so the AKS-side endpoint auto-approves, or approve manually.

**AKS subscription / AKS spoke:**

4. **Private endpoint** in a dedicated subnet of the AKS spoke VNet, `privateLinkServiceId` = the PLS resource ID from the DB subscription. Same shape as the `privateEndpoints` sample, just pointing at a PLS instead of a PaaS resource. bicep:71-88 

5. **DNS** — a Private DNS Zone (e.g. `privatelink.postgres.database.azure.com` or a custom zone) linked to the AKS spoke VNet, with an A record mapping the server's FQDN to the endpoint IP — via `virtualNetworkLinks` + `privateDnsZoneGroups` as in the webapp sample. bicep:116-144  Keep the real FQDN in the app's connection string so TLS hostname validation still passes (`sslmode=verify-full` works end-to-end — the proxy is TCP passthrough, no TLS termination).

## Traffic flow

Pod → endpoint private IP (local VNet) → Private Link tunnel → PLS → ILB → healthy proxy instance → Postgres private IP. No peering, no hub firewall involvement, no spoke-to-spoke routing.

## Ops notes

- **Failure modes**: proxy VM down → ILB probe removes it; DB IP change → proxy re-resolves; ILB/PLS are managed.
- **Monitoring**: alert on ILB health probe and on proxy upstream-check failures.
- **NSGs**: allow ILB frontend subnet → proxy subnet on 5432, and proxy subnet → delegated subnet on 5432.
- **Cost/complexity**: the VMSS is the only thing you own and patch — everything else is managed.
### Citations
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep (L71-88)
```text
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2020-06-01' = {
  name: privateEndpointName
  location: location
  properties: {
    subnet: {
      id: subNet.id
    }
    privateLinkServiceConnections: [
      {
        name: 'MyConnection'
        properties: {
          privateLinkServiceId: databaseAccount.id
          groupIds: ['Sql']
        }
      }
    ]
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/private-endpoint-webapp/main.bicep (L116-144)
```text
resource privateDNSZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: privateDNSZoneName
  location: 'global'
}

resource virtualNetworkLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  name: '${privateDNSZone.name}/${privateDNSZone.name}-link'
  location: 'global'
  properties: {
    registrationEnabled: false
    virtualNetwork: {
      id: virtualNetwork.id
    }
  }
}

resource privateDNSZoneGroup 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2020-06-01' = {
  name: '${privateEndpoint.name}/dnsgroupname'
  properties: {
    privateDnsZoneConfigs: [
      {
        name: 'config1'
        properties: {
          privateDnsZoneId: privateDNSZone.id
        }
      }
    ]
  }
}
```
## Q14
Mermaidjs for this
### Answer
User wants the mermaid diagram for the E2E solution. Provide a fuller diagram.```mermaid
flowchart LR
    subgraph AKSsub["AKS subscription"]
        subgraph AKSspoke["AKS spoke VNet"]
            Pod["AKS pod<br/>(app, sslmode=verify-full)"]
            PE["Private endpoint<br/>NIC: 10.1.x.x"]
            DNS["Private DNS Zone<br/>privatelink.postgres.database.azure.com<br/>A record: server FQDN → PE IP"]
        end
    end

    Pod -->|"TCP 5432 to FQDN"| PE
    Pod -.->|"FQDN lookup"| DNS

    PE ==>|"Private Link<br/>Microsoft backbone"| PLS

    subgraph DBsub["DB subscription"]
        subgraph DBspoke["DB spoke VNet"]
            PLS["Private Link Service<br/>auto-approval: AKS sub"]
            ILB["Internal Standard LB<br/>frontend private IP<br/>probe: TCP 5432"]
            subgraph VMSS["Proxy VMSS (2+ instances)"]
                P1["HAProxy/nginx stream<br/>resolves FQDN via 168.63.129.16"]
            end
            PG["Postgres Flexible Server<br/>delegated subnet, private IP"]
        end
    end

    PLS --> ILB
    ILB -->|"TCP 5432"| P1
    P1 -->|"re-resolves FQDN<br/>TCP 5432"| PG
```

Key points the diagram shows:

- **DNS stays in the AKS spoke** — the pod resolves the real server FQDN to the private endpoint's local IP, so TLS hostname validation still works end-to-end.
- **The only cross-subscription link is Private Link** — no peering, no hub firewall path.
- **The proxy is the only FQDN-aware hop** — it re-resolves the server name via Azure DNS (`168.63.129.16`), absorbing any DB IP change (HA failover, etc.).
- **Everything downstream of the ILB is TCP passthrough** — no TLS termination anywhere in the chain.
```
## Q15
Bicep for vmss... Scale size 1 or 2?
### Answer
User wants Bicep for the proxy VMSS and asks scale size 1 or 2. Recommend 2 for HA (ILB probe needs a healthy backend; single instance = SPOF during patching). Provide Bicep snippet for VMSS with HAProxy cloud-init.**Scale: 2.** A single instance makes the proxy your new single point of failure — every VM patch, reboot, or HAProxy restart drops all DB connectivity. With 2 instances behind the ILB, the health probe drains around a down instance. Go to 3 only if you need zone spread (`zones: ['1','2','3']` with `zoneBalance`).

Bicep for the proxy tier (DB subscription):

```bicep
// proxy.bicep — DB spoke
param location string = resourceGroup().location
param subnetId string              // subnet for proxy VMSS (non-delegated)
param lbBackendPoolId string       // ILB backend pool resource ID
param lbProbeId string             // ILB health probe resource ID
param pgFqdn string                // e.g. myserver.postgres.database.azure.com
param adminUsername string = 'azureuser'
@secure()
param sshPublicKey string

var haproxyCfg = '''
global
    log /dev/log local0
defaults
    mode tcp
    timeout connect 5s
    timeout client  1h
    timeout server  1h
resolvers azuredns
    nameserver dns1 168.63.129.16:53
    hold valid 10s
listen pg
    bind *:5432
    server pg1 ${PGFQDN}:5432 resolvers azuredns check inter 2s fall 3 rise 2
'''

var cloudInit = format('''#cloud-config
package_update: true
packages:
  - haproxy
write_files:
  - path: /etc/haproxy/haproxy.cfg
    content: |
{0}
runcmd:
  - systemctl enable --now haproxy
  - systemctl restart haproxy
''', indent(haproxyCfg, 6))

resource vmss 'Microsoft.Compute/virtualMachineScaleSets@2024-03-01' = {
  name: 'pgproxy-vmss'
  location: location
  sku: {
    name: 'Standard_B2s'   // plenty for TCP passthrough
    capacity: 2
  }
  zones: pickZones('Microsoft.Compute', 'virtualMachineScaleSets', location, 2)
  properties: {
    orchestrationMode: 'Flexible'   // or 'Uniform' — Flexible is the current default
    upgradePolicy: { mode: 'Automatic' }
    virtualMachineProfile: {
      osProfile: {
        computerNamePrefix: 'pgproxy'
        adminUsername: adminUsername
        customData: base64(cloudInit)
        linuxConfiguration: {
          disablePasswordAuthentication: true
          ssh: { publicKeys: [ { path: '/home/${adminUsername}/.ssh/authorized_keys', keyData: sshPublicKey } ] }
        }
      }
      storageProfile: {
        imageReference: { publisher: 'Canonical', offer: '0001-com-ubuntu-server-jammy', sku: '22_04-lts-gen2', version: 'latest' }
        osDisk: { createOption: 'FromImage', managedDisk: { storageAccountType: 'Premium_LRS' } }
      }
      networkProfile: {
        networkInterfaceConfigurations: [
          {
            name: 'pgproxy-nic'
            properties: {
              primary: true
              ipConfigurations: [
                {
                  name: 'ipconfig1'
                  properties: {
                    subnet: { id: subnetId }
                    loadBalancerBackendAddressPools: [ { id: lbBackendPoolId } ]
                  }
                }
              ]
            }
          }
        ]
      }
    }
  }
}
```

And the ILB + PLS it plugs into:

```bicep
resource ilb 'Microsoft.Network/loadBalancers@2024-01-01' = {
  name: 'pgproxy-ilb'
  location: location
  sku: { name: 'Standard' }
  properties: {
    frontendIPConfigurations: [
      { name: 'fe', properties: { privateIPAllocationMethod: 'Dynamic', subnet: { id: lbSubnetId } } }
    ]
    backendAddressPools: [ { name: 'proxies' } ]
    probes: [ { name: 'pg', properties: { protocol: 'Tcp', port: 5432, intervalInSeconds: 5 } } ]
    loadBalancingRules: [
      {
        name: 'pg5432'
        properties: {
          frontendIPConfiguration: { id: resourceId('Microsoft.Network/loadBalancers/frontendIPConfigurations', 'pgproxy-ilb', 'fe') }
          backendAddressPool: { id: resourceId('Microsoft.Network/loadBalancers/backendAddressPools', 'pgproxy-ilb', 'proxies') }
          probe: { id: resourceId('Microsoft.Network/loadBalancers/probes', 'pgproxy-ilb', 'pg') }
          protocol: 'Tcp'
          frontendPort: 5432
          backendPort: 5432
          enableFloatingIP: false
          idleTimeoutInMinutes: 30   // keep long-lived pg connections alive
        }
      }
    ]
  }
}

resource pls 'Microsoft.Network/privateLinkServices@2024-01-01' = {
  name: 'pg-pls'
  location: location
  properties: {
    loadBalancerFrontendIpConfigurations: [ { id: ilb.properties.frontendIPConfigurations[0].id } ]
    ipConfigurations: [
      { name: 'pls-nat', properties: { privateIPAllocationMethod: 'Dynamic', subnet: { id: plsNatSubnetId }, primary: true, privateIPAddressVersion: 'IPv4' } }
    ]
    visibility: { subscriptions: [ aksSubscriptionId ] }
    autoApproval: { subscriptions: [ aksSubscriptionId ] }
  }
}
```

Notes:

- **HAProxy `resolvers`** block is what makes the FQDN re-resolve — `hold valid 10s` re-checks DNS every 10s, so a DB IP change is picked up without touching the ILB.
- **`idleTimeoutInMinutes: 30`** on the LB rule matters — default 4 min will kill idle pooled connections.
- **PLS needs its own NAT subnet** (`plsNatSubnetId`) separate from the LB frontend subnet.
- The health probe on 5432 checks HAProxy's listener; if you want it to reflect *upstream* health, have HAProxy `check` the server and expose a dedicated status port for the probe instead.
- `Standard_B2s` is fine — this is pure TCP forwarding, CPU use is trivial.
## Q16
And this solution is only for postgres? For Oracle and MySQL etc private link endpoints will work?
### Answer
Answer: the proxy+PLS pattern works for any TCP service, not just Postgres. For MySQL Flexible Server — same restriction as Postgres (VNet-integrated can't use PE). Oracle on Azure — typically VM-hosted (Oracle Database@Azure or IaaS), so PLS/ILB or direct PE not applicable; PLS works. Clarify per-service.No — the ILB + proxy + Private Link Service pattern is **generic TCP plumbing**, not Postgres-specific. It works for anything reachable at an IP/FQDN on a TCP port: Oracle (1521), MySQL (3306), SQL Server (1433), Redis, Kafka, whatever. You'd just change the listen port and the target FQDN in the HAProxy config.

The reason we needed it here is specific to **Flexible Server's VNet-injection restriction**, not to Postgres itself. Per service:

- **Azure Database for MySQL Flexible Server** — same problem as Postgres: if deployed with VNet integration, private endpoints are not supported. Same proxy+PLS workaround applies.
- **Azure SQL Database / SQL Managed Instance** — Azure SQL supports private endpoints natively (`groupIds: ['sqlServer']`), so no proxy needed; just a private endpoint in the AKS spoke. SQL MI is VNet-injected and doesn't support PE — same workaround territory.
- **Oracle** — there's no Oracle PaaS in Azure with private endpoint support. Oracle runs either as IaaS VMs or Oracle Database@Azure (which is VNet-injected into your subscription). For a VM-hosted Oracle DB you can put an ILB in front of the VM NIC directly (no proxy needed — the NIC is a stable target) and publish via PLS. For Oracle Database@Azure, the proxy+PLS pattern applies since you don't control the NICs.
- **Cosmos DB, Storage, Key Vault, etc.** — native private endpoint support; the whole proxy contraption is unnecessary.

Rule of thumb:

| DB networking model | Solution |
|---|---|
| PaaS with native PE support | Private endpoint directly — done |
| VNet-injected PaaS (Postgres/MySQL Flexible, SQL MI, Oracle@Azure) | ILB + proxy + PLS |
| Self-managed on a VM you own | ILB targeting the VM NIC + PLS (no proxy) |

So the architecture we designed is your reusable template for any VNet-injected or otherwise PE-incompatible data service — swap the port and FQDN and it carries over.
## Q17
I need to use ple for other db engines.. this is a custom solution just for postgres
### Answer
User says they need PLE (private link endpoint) for other DB engines, and this custom solution is just for Postgres. Clarify: the proxy+PLS pattern is generic — works for any TCP DB. But if they want native PLE for other engines, that works too where supported. Reassure: the solution isn't Postgres-specific; only the port/FQDN change. For engines with native PE support, use direct PE.It's not Postgres-specific — the same ILB + proxy + PLS chain works for any TCP database. Postgres was just the example. To reuse it for another engine you change exactly two things:

- **The port** — HAProxy `bind`/server line and the ILB rule/probe: 3306 for MySQL, 1521 for Oracle, 1433 for SQL Server, etc.
- **The target FQDN** — the `server pg1 ...` line in the HAProxy config points at whatever the DB's FQDN is.

Everything else — VMSS, ILB, PLS, private endpoint, DNS zone pattern — is identical. You could even run **one proxy VMSS serving multiple engines** by adding more `listen` blocks (different frontend ports → different DBs), though separate stacks per DB keeps blast radius and NSG rules cleaner.

The distinction that matters isn't the engine, it's the **networking model**:

- **Native private endpoint support** (Azure SQL DB, Cosmos DB, MySQL Flexible *without* VNet integration, etc.) → skip all of this, just create a private endpoint directly in the AKS spoke. Simpler and cheaper.
- **VNet-injected / no PE support** (Postgres Flexible with VNet integration, MySQL Flexible with VNet integration, SQL MI, Oracle Database@Azure) → this proxy+PLS pattern, port/FQDN swapped.
- **Self-managed on your own VM** → ILB targeting the VM NIC + PLS, no proxy needed.

So: use native PLE wherever the service supports it, and keep this custom stack as the fallback template for the engines that don't.
## Q18
As I said I need 2 solutions - one for postgres and another for all non-postgres
### Answer
User wants two solutions: one for Postgres (the proxy+PLS custom stack) and one for all non-Postgres DBs (native private endpoints). Summarize both concisely.Two-track solution:

## Track 1 — Postgres Flexible Server (VNet-integrated): custom proxy stack

Since VNet-injected Postgres can't use private endpoints:

```mermaid
flowchart LR
    Pod["AKS pod"] --> PE["Private endpoint<br/>(AKS spoke)"]
    PE ==>|"Private Link"| PLS["Private Link Service"]
    PLS --> ILB["Internal Standard LB"]
    ILB --> VMSS["HAProxy VMSS (x2)<br/>resolves FQDN"]
    VMSS --> PG["Postgres Flexible Server<br/>delegated subnet"]
```

- ILB + HAProxy VMSS + PLS in the DB subscription; private endpoint + DNS zone in the AKS subscription.
- HAProxy `resolvers` block re-resolves the FQDN, absorbing IP changes (HA failover).
- TCP passthrough end-to-end — TLS hostname validation intact.

## Track 2 — All non-Postgres engines: native private endpoint

For anything with native PE support (Azure SQL, Cosmos DB, MySQL Flexible *without* VNet integration, Storage, etc.):

```mermaid
flowchart LR
    Pod["AKS pod"] --> PE["Private endpoint<br/>(AKS spoke)"]
    PE ==>|"Private Link"| DB["PaaS database<br/>(other subscription)"]
```

- `Microsoft.Network/privateEndpoints` in the AKS spoke, `privateLinkServiceId` = the DB resource ID, correct `groupIds` per engine (`sqlServer`, `Sql`, `mysqlServer`, ...). bicep:71-88 
- Cross-subscription: connection lands as pending on the DB side → approve (manually or via RBAC).
- DNS: `privatelink.*` zone per service linked to the AKS VNet + `privateDnsZoneGroups` for auto-registration. bicep:116-144 
- Set `publicNetworkAccess: 'Disabled'` on each DB.

**Exception within Track 2:** if a non-Postgres engine is also VNet-injected (MySQL Flexible with VNet integration, SQL MI, Oracle Database@Azure), it falls back to the Track 1 stack — same components, different port/FQDN.
### Citations
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/cosmosdb-private-endpoint/main.bicep (L71-88)
```text
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2020-06-01' = {
  name: privateEndpointName
  location: location
  properties: {
    subnet: {
      id: subNet.id
    }
    privateLinkServiceConnections: [
      {
        name: 'MyConnection'
        properties: {
          privateLinkServiceId: databaseAccount.id
          groupIds: ['Sql']
        }
      }
    ]
  }
}
```
**File:** src/Bicep.Core.Samples/Files/user_submitted/101/private-endpoint-webapp/main.bicep (L116-144)
```text
resource privateDNSZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: privateDNSZoneName
  location: 'global'
}

resource virtualNetworkLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  name: '${privateDNSZone.name}/${privateDNSZone.name}-link'
  location: 'global'
  properties: {
    registrationEnabled: false
    virtualNetwork: {
      id: virtualNetwork.id
    }
  }
}

resource privateDNSZoneGroup 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2020-06-01' = {
  name: '${privateEndpoint.name}/dnsgroupname'
  properties: {
    privateDnsZoneConfigs: [
      {
        name: 'config1'
        properties: {
          privateDnsZoneId: privateDNSZone.id
        }
      }
    ]
  }
}
```
## Q19
Mermaidjs for both tracks
### Answer
Provide two mermaid diagrams, one per track.## Track 1 — Postgres Flexible Server (VNet-integrated): proxy + PLS stack

```mermaid
flowchart LR
    subgraph AKSsub["AKS subscription"]
        subgraph AKSspoke["AKS spoke VNet"]
            Pod["AKS pod<br/>(sslmode=verify-full)"]
            PE["Private endpoint<br/>NIC: local IP"]
            DNS["Private DNS Zone<br/>A record: server FQDN → PE IP"]
        end
    end

    Pod -->|"TCP 5432 to FQDN"| PE
    Pod -.->|"FQDN lookup"| DNS

    PE ==>|"Private Link<br/>Microsoft backbone"| PLS

    subgraph DBsub["DB subscription"]
        subgraph DBspoke["DB spoke VNet"]
            PLS["Private Link Service<br/>auto-approval: AKS sub"]
            ILB["Internal Standard LB<br/>probe: TCP 5432<br/>idle timeout: 30 min"]
            subgraph VMSS["HAProxy VMSS (x2)"]
                P1["resolves FQDN<br/>via 168.63.129.16"]
            end
            PG["Postgres Flexible Server<br/>delegated subnet"]
        end
    end

    PLS --> ILB
    ILB -->|"TCP 5432"| P1
    P1 -->|"re-resolves FQDN<br/>TCP 5432"| PG
```

## Track 2 — Non-Postgres engines: native private endpoint

```mermaid
flowchart LR
    subgraph AKSsub["AKS subscription"]
        subgraph AKSspoke["AKS spoke VNet"]
            Pod["AKS pod"]
            PE["Private endpoint<br/>NIC: local IP"]
            DNS["Private DNS Zone<br/>privatelink.* per service<br/>auto-registered via dnsZoneGroup"]
        end
    end

    Pod -->|"TCP to FQDN"| PE
    Pod -.->|"FQDN lookup"| DNS

    PE ==>|"Private Link<br/>Microsoft backbone"| DB

    subgraph DBsub["DB subscription"]
        DB["PaaS database<br/>Azure SQL / Cosmos DB /<br/>MySQL Flexible (no VNet integration)<br/>publicNetworkAccess: Disabled"]
        Approve["Pending connection<br/>→ approve"]
        DB -.-> Approve
    end
```

## Track 2 exception — VNet-injected non-Postgres engines

```mermaid
flowchart LR
    Pod["AKS pod"] --> PE["Private endpoint<br/>(AKS spoke)"]
    PE ==>|"Private Link"| PLS["Private Link Service"]
    PLS --> ILB["Internal Standard LB"]
    ILB --> VMSS["HAProxy VMSS<br/>resolves FQDN"]
    VMSS --> DB["MySQL Flexible (VNet-integrated) /<br/>SQL MI / Oracle Database@Azure"]
```

Same Track 1 stack — only the port (3306 / 1433 / 1521) and target FQDN change.

# Drawio diagram
Here's a drawio XML you can import (File → Import → XML, or paste into a new diagram via Extras → Edit Diagram). It covers both tracks:

```xml
<mxfile host="app.diagrams.net">
  <diagram name="AKS-to-DB-PrivateLink" id="track1">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1400" pageHeight="900" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />

        <!-- AKS Subscription -->
        <mxCell id="aksSub" value="AKS Subscription" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;verticalAlign=top;fontSize=14;fontStyle=1" vertex="1" parent="1">
          <mxGeometry x="40" y="120" width="360" height="560" as="geometry" />
        </mxCell>
        <mxCell id="aksSpoke" value="AKS Spoke VNet" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;verticalAlign=top;fontSize=12" vertex="1" parent="1">
          <mxGeometry x="60" y="160" width="320" height="500" as="geometry" />
        </mxCell>
        <mxCell id="pod" value="AKS Pod&#10;(app, sslmode=verify-full)" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="90" y="200" width="140" height="60" as="geometry" />
        </mxCell>
        <mxCell id="dns" value="Private DNS Zone&#10;privatelink.postgres.database.azure.com&#10;A record: server FQDN → PE IP" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=10" vertex="1" parent="1">
          <mxGeometry x="90" y="300" width="260" height="70" as="geometry" />
        </mxCell>
        <mxCell id="pe" value="Private Endpoint&#10;NIC: local IP" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="90" y="420" width="140" height="60" as="geometry" />
        </mxCell>

        <!-- DB Subscription -->
        <mxCell id="dbSub" value="DB Subscription" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;verticalAlign=top;fontSize=14;fontStyle=1" vertex="1" parent="1">
          <mxGeometry x="560" y="120" width="800" height="560" as="geometry" />
        </mxCell>
        <mxCell id="dbSpoke" value="DB Spoke VNet" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;verticalAlign=top;fontSize=12" vertex="1" parent="1">
          <mxGeometry x="580" y="160" width="760" height="500" as="geometry" />
        </mxCell>
        <mxCell id="pls" value="Private Link Service&#10;auto-approval: AKS sub" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="610" y="420" width="160" height="60" as="geometry" />
        </mxCell>
        <mxCell id="ilb" value="Internal Standard LB&#10;probe: TCP 5432&#10;idle timeout: 30 min" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="820" y="420" width="160" height="70" as="geometry" />
        </mxCell>
        <mxCell id="vmss" value="HAProxy VMSS (x2)&#10;resolves FQDN via 168.63.129.16&#10;re-resolves every 10s" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="1030" y="420" width="180" height="70" as="geometry" />
        </mxCell>
        <mxCell id="pg" value="Postgres Flexible Server&#10;delegated subnet&#10;private IP" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="1030" y="200" width="180" height="70" as="geometry" />
        </mxCell>

        <!-- Edges Track 1 -->
        <mxCell id="e1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="pod" target="pe">
          <mxGeometry relative="1" as="geometry" />
          <mxCell value="TCP 5432 to FQDN" as="label" />
        </mxCell>
        <mxCell id="e1b" value="TCP 5432 to FQDN" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="pod" target="pe">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e2" value="FQDN lookup" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;dashed=1" edge="1" parent="1" source="pod" target="dns">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e3" value="Private Link (Microsoft backbone)" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=3;strokeColor=#0066CC" edge="1" parent="1" source="pe" target="pls">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e4" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="pls" target="ilb">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e5" value="TCP 5432" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="ilb" target="vmss">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e6" value="re-resolves FQDN&#10;TCP 5432" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="vmss" target="pg">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <!-- Title -->
        <mxCell id="title" value="Track 1 — Postgres Flexible Server (VNet-integrated): Proxy + Private Link Service" style="text;html=1;fontSize=16;fontStyle=2" vertex="1" parent="1">
          <mxGeometry x="40" y="40" width="700" height="30" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
  <diagram name="Track2-Native-PE" id="track2">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1400" pageHeight="900" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />

        <mxCell id="t2title" value="Track 2 — Non-Postgres engines: native Private Endpoint" style="text;html=1;fontSize=16;fontStyle=2" vertex="1" parent="1">
          <mxGeometry x="40" y="40" width="700" height="30" as="geometry" />
        </mxCell>

        <mxCell id="t2aksSub" value="AKS Subscription" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;verticalAlign=top;fontSize=14;fontStyle=1" vertex="1" parent="1">
          <mxGeometry x="40" y="120" width="400" height="400" as="geometry" />
        </mxCell>
        <mxCell id="t2aksSpoke" value="AKS Spoke VNet" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;verticalAlign=top;fontSize=12" vertex="1" parent="1">
          <mxGeometry x="60" y="160" width="360" height="340" as="geometry" />
        </mxCell>
        <mxCell id="t2pod" value="AKS Pod" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="90" y="200" width="140" height="50" as="geometry" />
        </mxCell>
        <mxCell id="t2dns" value="Private DNS Zone&#10;privatelink.* per service&#10;auto-registered via dnsZoneGroup" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=10" vertex="1" parent="1">
          <mxGeometry x="90" y="290" width="280" height="70" as="geometry" />
        </mxCell>
        <mxCell id="t2pe" value="Private Endpoint&#10;NIC: local IP" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="90" y="400" width="140" height="60" as="geometry" />
        </mxCell>

        <mxCell id="t2dbSub" value="DB Subscription" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;verticalAlign=top;fontSize=14;fontStyle=1" vertex="1" parent="1">
          <mxGeometry x="600" y="120" width="500" height="400" as="geometry" />
        </mxCell>
        <mxCell id="t2db" value="PaaS Database&#10;Azure SQL / Cosmos DB /&#10;MySQL Flexible (no VNet integration)&#10;publicNetworkAccess: Disabled" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;fontSize=11" vertex="1" parent="1">
          <mxGeometry x="660" y="200" width="280" height="90" as="geometry" />
        </mxCell>
        <mxCell id="t2approve" value="Pending connection → approve" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#b85450;dashed=1;fontSize=10" vertex="1" parent="1">
          <mxGeometry x="660" y="330" width="220" height="40" as="geometry" />
        </mxCell>

        <mxCell id="t2e1" value="TCP to FQDN" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=2" edge="1" parent="1" source="t2pod" target="t2pe">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="t2e2" value="FQDN lookup" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;dashed=1" edge="1" parent="1" source="t2pod" target="t2dns">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="t2e3" value="Private Link (Microsoft backbone)" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;strokeWidth=3;strokeColor=#0066CC" edge="1" parent="1" source="t2pe" target="t2db">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="t2e4" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;dashed=1" edge="1" parent="1" source="t2db" target="t2approve">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Two pages in one file: **"AKS-to-DB-PrivateLink"** (Track 1: pod → PE → PLS → ILB → HAProxy VMSS → Postgres) and **"Track2-Native-PE"** (pod → PE → PaaS DB directly). The thick blue edge is the Private Link path; dashed edges are DNS lookups and the approval flow.
