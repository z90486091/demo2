# Runbook: `/caveman` + `/ponytail` slash commands in VS Code + GitHub Copilot

## Goal
- Install the two skills as **personal Copilot skills** so they work in every repo
- Use them in Copilot Chat as `/caveman` and `/ponytail`

## How it works
- VS Code Copilot looks for personal skills in `~/.copilot/skills/` (Windows: `%USERPROFILE%\.copilot\skills\`)
- Each skill = a folder containing `SKILL.md`, and it shows up as a `/` command in chat
- Sources:
  - Caveman: `github.com/JuliusBrussee/caveman` → `skills/caveman/`
  - Ponytail: `github.com/DietrichGebert/ponytail` → `skills/ponytail/`

## Prerequisites
- [ ] VS Code with the GitHub Copilot + Copilot Chat extensions, signed in
- [ ] VS Code updated to the latest version (Help → Check for Updates)
- [ ] `git` installed, or a browser to download ZIP files (Path B)

---

## Step 1: Download the repos

### Path A: git (Windows PowerShell)
```powershell
$tmp = "$env:TEMP\skills-src"
New-Item -ItemType Directory -Force $tmp | Out-Null
Set-Location $tmp
git clone --depth 1 https://github.com/JuliusBrussee/caveman.git
git clone --depth 1 https://github.com/DietrichGebert/ponytail.git
```

### Path A: git (bash / WSL / Git Bash / macOS)
```bash
mkdir -p /tmp/skills-src && cd /tmp/skills-src
git clone --depth 1 https://github.com/JuliusBrussee/caveman.git
git clone --depth 1 https://github.com/DietrichGebert/ponytail.git
```

### If Zscaler breaks `git clone` (SSL certificate error)
- Option 1: use the Windows certificate store for git
  ```powershell
  git config --global http.sslBackend schannel
  ```
- Option 2: point git at an exported Zscaler root CA file
  ```powershell
  git config --global http.sslCAInfo "C:\path\to\zscaler-root.pem"
  ```
- Option 3: skip git and use Path B

### Path B: ZIP download (no git)
- [ ] Browser → `https://github.com/JuliusBrussee/caveman` → **Code → Download ZIP**
- [ ] Browser → `https://github.com/DietrichGebert/ponytail` → **Code → Download ZIP**
- [ ] Extract both ZIPs into `%TEMP%\skills-src\`
- [ ] Rename the extracted folders to `caveman` and `ponytail` (drop the `-main` / `-master` suffix)

---

## Step 2: Copy the skills into the personal skills folder

### Windows PowerShell
```powershell
$dst = "$env:USERPROFILE\.copilot\skills"
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\skills-src\caveman\skills\caveman"   $dst
Copy-Item -Recurse -Force "$env:TEMP\skills-src\ponytail\skills\ponytail" $dst
Get-ChildItem "$dst\*\SKILL.md"
```

### bash
```bash
mkdir -p ~/.copilot/skills
cp -r /tmp/skills-src/caveman/skills/caveman   ~/.copilot/skills/
cp -r /tmp/skills-src/ponytail/skills/ponytail ~/.copilot/skills/
ls ~/.copilot/skills/*/SKILL.md
```

### Expected result
```
.copilot/skills/caveman/SKILL.md
.copilot/skills/ponytail/SKILL.md
```

---

## Step 3: Check the skill frontmatter
- [ ] Open each `SKILL.md` and confirm the top of the file looks like this:
  ```yaml
  ---
  name: caveman        # or ponytail
  description: ...
  ---
  ```
- [ ] `name` must match the folder name
- [ ] If the file has `user-invocable: false`, delete that line (it hides the skill from the `/` menu)

---

## Step 4: Reload VS Code
- [ ] `Ctrl+Shift+P` → **Developer: Reload Window**

---

## Step 5: Verify
- [ ] Open Copilot Chat in **Agent** mode
- [ ] Type `/`, and both `caveman` and `ponytail` should be in the list
- [ ] Optional: `Ctrl+Shift+P` → **Chat: Open Customizations** to see installed skills
- [ ] Smoke test:
  - `/caveman explain what a UDR is`: reply should be terse, caveman-style
  - `/ponytail add a date-of-birth field to a form`: should pick the minimal option (for example, a native `<input type="date">`)

---

## Usage
- Use per prompt: `/caveman <prompt>` or `/ponytail <prompt>`
- Stack both (ponytail's README suggests running it alongside caveman): `/ponytail` for code, `/caveman` for terse replies
- Turn off: start a new chat, or say "normal mode" / "stop ponytail"

---

## Optional: per-repo install (shared with your team)
- [ ] Copy the same folders into `<repo>/.github/skills/` instead of the personal folder
- [ ] Commit them, so anyone on the team using Copilot in that repo gets the commands

## Optional: always-on (no slash command needed)
- [ ] Ponytail: copy the repo's `AGENTS.md` (compact rules) into `<repo>/.github/copilot-instructions.md`
- [ ] Note: always-on rules apply to every chat in that repo

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Skills missing from the `/` menu | Update VS Code; reload the window; check that the path is `.copilot\skills\<name>\SKILL.md` and not one level too deep |
| Folder ends up nested (`skills\caveman\caveman\SKILL.md`) | Move `SKILL.md` up one level |
| Still not listed | Try VS Code **Insiders**, since skill support may land there first |
| Skill has no effect in Ask mode | Switch to **Agent** mode |
| `git clone` SSL error | See the Zscaler options in Step 1, or use Path B |
| Org policy blocks skills | Your Copilot admin may have customizations disabled, so fall back to `.github/copilot-instructions.md` |

---

## Update
- [ ] Re-run Steps 1 and 2 (the copy overwrites the old files), then Step 4

## Uninstall
```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.copilot\skills\caveman","$env:USERPROFILE\.copilot\skills\ponytail"
```
```bash
rm -rf ~/.copilot/skills/caveman ~/.copilot/skills/ponytail
```

## Cleanup
```powershell
Remove-Item -Recurse -Force "$env:TEMP\skills-src"
```
