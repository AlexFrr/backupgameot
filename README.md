# Backup Tibia OT (C:\forgottenserver-1.2)

Stand: 18.12.2026

- `data/` ohne `logs/`
- Maps sind xz-komprimiert (GitHub-Limit 100 MB): `data/world/forgotten.otbm.xz`, `data/__world/map.otbm.xz`
  Entpacken: `xz -d datei.otbm.xz` (oder 7-Zip)
- `config.lua`: mysqlUser/mysqlPass durch `HIER_EINTRAGEN` ersetzt
- NICHT enthalten: `key.pem`, die exe/dlls und `tfs1-2/` (Quellcode/Original-Server)
