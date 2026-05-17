# Net-SSH-Ctrl 🖥️🔌

Outil CLI Windows — Interface interactive en PowerShell pour scanner votre réseau WiFi, contrôler des appareils distants via SSH.

## Fonctionnalités

- 📡 Scan réseau — Détecte tous les appareils sur votre réseau local
- 🔗 Connexion SSH interactive
- 📤 Upload de fichiers via SCP
- ⏻ Shutdown / Restart d'appareils distants
- ℹ️ Infos appareil (hostname, OS, uptime)
- 💾 Sauvegarde CSV
- 🔍 Recherche d'appareils

## Installation rapide

```powershell
curl -o %temp%\net-ssh-ctrl.ps1 https://raw.githubusercontent.com/mecaniquedutrading33-blip/net-ssh-ctrl/main/net-ssh-ctrl.ps1
powershell -ExecutionPolicy Bypass -File %temp%\net-ssh-ctrl.ps1
```

## Utilisation

Lancez le script, un menu interactif s'affiche.