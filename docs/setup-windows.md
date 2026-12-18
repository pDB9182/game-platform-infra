# Windows 10 setup

## 1. Enable CPU virtualization
- Reboot, enter BIOS (usually `Del`).
- AMD: set `SVM Mode` to `Enabled`. Save and exit.
- Check: Task Manager > Performance > CPU shows "Virtualization: Enabled".

## 2. Install WSL2
PowerShell as admin:
```powershell
wsl --install -d Ubuntu
```
Reboot, then create the Ubuntu user.

## 3. Limit WSL memory (16GB host)
Create `%UserProfile%\.wslconfig`:
```ini
[wsl2]
memory=10GB
processors=8
swap=4GB
```
Apply with `wsl --shutdown`.

## 4. Install Docker Desktop
- Use the WSL2 backend.
- Settings > Resources > WSL integration: enable Ubuntu.

## 5. Clone inside WSL, not under /mnt/c
```bash
cd ~
git clone https://github.com/<you>/game-platform-infra.git
```
Files under `/mnt/c` are slow for Docker volumes. Keep data on the C: SSD, not the D: HDD.
