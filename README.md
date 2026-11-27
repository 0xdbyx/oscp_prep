# oscp_prep

Kali setup script that install various tools. Tools that can come in handy for OSCP preparation.

The script installs or updates selected Kali packages, refreshes standalone tools from their official GitHub releases, and consolidates useful Linux and Windows payloads into an HTTP-ready folder.

## Folder layout

```text
~/Desktop/http-server/
├── linux/
├── windows/
├── check-broken-symlinks.sh
├── TOOL-SELECTION-GUIDE.txt
└── HTTP-SERVER-CHEATSHEET.txt
```

## Recommended install

Clone the repository into a persistent location and expose the script in `~/.local/bin`:

```bash
git clone https://github.com/0xdbyx/oscp_prep.git ~/.local/share/oscp_prep
chmod +x ~/.local/share/oscp_prep/oscp_prep.sh
mkdir -p ~/.local/bin
ln -sfn ~/.local/share/oscp_prep/oscp_prep.sh ~/.local/bin/oscp_prep
```

Ensure `~/.local/bin` is in your `PATH`, then run:

```bash
oscp_prep
```

When installed by [`fresh_kali_setup`](https://github.com/0xdbyx/fresh_kali_setup), this is configured automatically.

## Self-update behavior

Each normal run checks `origin/main` before doing the setup work:

```text
run oscp_prep
    ↓
fetch origin/main
    ↓
fast-forward if a newer commit exists
    ↓
restart using the updated script
    ↓
update/repair managed tools
```

Automatic updating is skipped if:

- the script is not running from a Git checkout;
- GitHub cannot be reached;
- the local checkout contains modified tracked files; or
- the local branch has diverged from `origin/main`.

This avoids overwriting local changes.

## Managed Kali packages

```text
bloodyad
bloodhound-ce-python
bloodhound
feroxbuster
ghidra
python3-impacket
impacket-scripts
kali-tools-windows-resources
ligolo-ng
ligolo-ng-common-binaries
peass
pspy
rubeus
seclists
sharphound
snmp-mibs-downloader
chisel
curl
python3
```

The script runs `apt install` for this managed set, which installs missing packages and upgrades them to the candidate version available in the current APT metadata. It does **not** perform a full Kali upgrade.

## GitHub release tools

The following standalone tools are refreshed from their official upstream GitHub release repositories:

```text
PrintSpoofer*.exe
SigmaPotato*.exe
GodPotato*.exe
JuicyPotato*.exe
RunasCs.exe
```

If the GitHub API is unavailable, the script keeps the existing downloaded files rather than deleting them.

## Check broken symlinks

```bash
~/Desktop/http-server/check-broken-symlinks.sh
```

A normal `oscp_prep` run also removes stale managed links, rebuilds them from the currently installed package files, and reports any unresolved links at the end.
