# Installation Guide

OctoPublisher can be installed either as a standard global .NET Tool or downloaded directly as a self-contained single-file binary with zero prerequisites.

---

### Option 1: Global .NET Tool (Recommended)

Requires [.NET 10 SDK](https://dotnet.microsoft.com/download) installed on your machine.

#### Install from NuGet.org

```bash
dotnet tool install -g OctoPublisher
```

#### Update to Latest Version

```bash
dotnet tool update -g OctoPublisher
```

#### Uninstall

```bash
dotnet tool uninstall -g OctoPublisher
```

#### Verify Installation

```bash
octopublish --version
```

Expected output:
```text
[INFO] OctoPublisher CLI v1.0.0 (.NET 10)
```

---

### Option 2: Self-Contained Standalone Binaries

If you do not have the .NET SDK installed, or you are running in minimal CI/CD containers (such as Alpine or Ubuntu runner images without .NET), you can download prebuilt standalone binaries directly from GitHub Releases.

| Platform | Architecture | Binary Name | Download |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 | `octopublish-win-x64.exe` | [GitHub Releases](https://github.com/OctoCore-Dev/OctoPublisher/releases) |
| **Linux** | x64 | `octopublish-linux-x64` | [GitHub Releases](https://github.com/OctoCore-Dev/OctoPublisher/releases) |
| **macOS** | Apple Silicon (ARM64) | `octopublish-osx-arm64` | [GitHub Releases](https://github.com/OctoCore-Dev/OctoPublisher/releases) |

#### Linux / macOS Setup

```bash
# 1. Download binary (example: Linux x64)
curl -LO https://github.com/OctoCore-Dev/OctoPublisher/releases/latest/download/octopublish-linux-x64

# 2. Grant executable permissions
chmod +x octopublish-linux-x64

# 3. Move to system PATH
sudo mv octopublish-linux-x64 /usr/local/bin/octopublish

# 4. Verify
octopublish --version
```

#### Windows PowerShell Setup

```powershell
# 1. Download binary to a directory in your PATH (e.g., C:\Tools)
Invoke-WebRequest -Uri "https://github.com/OctoCore-Dev/OctoPublisher/releases/latest/download/octopublish-win-x64.exe" -OutFile "C:\Tools\octopublish.exe"

# 2. Verify
octopublish --version
```

---

### Option 3: GitHub Packages (Internal Feed)

If your organization uses GitHub Packages as a private package source:

```bash
dotnet tool install -g OctoPublisher --add-source "https://nuget.pkg.github.com/OctoCore-Dev/index.json"
```
