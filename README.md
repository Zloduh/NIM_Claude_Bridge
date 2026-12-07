# Universal Claude Code & OpenAI Bridge (NVIDIA NIM Edition v3)

Self-contained installer & guided configurator for running Claude Code CLI and OpenAI-compatible local tools through NVIDIA NIM on `http://127.0.0.1:3456`.

## Quick Install (One-Liner from Shell)

### Windows (PowerShell)
```powershell
irm https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge.ps1 | iex
```
To re-run the model selector / AI Advisor later:
```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge.ps1))) -Models
```

### Linux (Bash)
```bash
curl -fsSL https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge_linux.sh | bash
```
To re-run the model selector / AI Advisor later:
```bash
curl -fsSL https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge_linux.sh | bash -s -- --models
```

### macOS / OSX (Terminal)
```bash
curl -fsSL https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge_osx.sh | bash
```
To re-run the model selector / AI Advisor later:
```bash
curl -fsSL https://raw.githubusercontent.com/Zloduh/NIM_Cloude_Bridge/main/setup_universal_nim_bridge_osx.sh | bash -s -- --models
```
