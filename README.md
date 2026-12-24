# WSL-2-Manager

# Windows Subsystem for Linux (WSL)

Run Linux command-line tools, Bash scripts, containers, and GUI apps directly on Windows without dual-booting or managing a heavy virtual machine. **Windows Subsystem for Linux (WSL)** bridges Linux and Windows workflows side by side on the same machine.

## Key Features

* **Native Linux environment:** Run Linux binaries, shells (Bash, Zsh, Fish), and utilities directly on Windows.
* **Fast startup and low overhead:** Boot Linux distributions quickly with lightweight virtualization under the hood.
* **Linux GUI and audio support:** Launch graphical Linux apps alongside Windows desktop apps with sound support.
* **Cross-system file access:** Read and write Windows files from Linux and Linux files from Windows across shared paths.
* **Multiple distributions:** Install and run distros such as Ubuntu, Debian, or Kali Linux side by side.
* **Container and toolchain ready:** Pair with Docker, Git, Python, Node.js, Rust, Go, and DevOps workflows.

## Setup Steps

1. **Open a terminal as Administrator:** Launch PowerShell or Windows Command Prompt with elevated privileges.
2. **Install WSL:** Run the standard install command:
   ```powershell
   wsl --install


# Troubleshooting Guide — Windows Subsystem for Linux (WSL)

Common fixes for installation, startup, networking, and DNS issues when running **Windows Subsystem for Linux (WSL)** on Windows.

## Installation & Startup Issues

* **Virtualization disabled in BIOS/UEFI:** If `wsl --install` fails or WSL 2 reports virtualization errors, reboot into your motherboard firmware settings (BIOS/UEFI) and enable **Intel VT-x** or **AMD-V** (SVM Mode).
* **Missing Windows features:** If installation stalls or throws feature errors, enable required optional components from an elevated PowerShell or Command Prompt and restart:
  ```powershell
  dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
  dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

  ## **Outdated WSL client or kernel: Update WSL directly from an elevated terminal and restart running instances:**

  wsl --update
  wsl --shutdown

  ##Stuck or hung distribution: Force-terminate all running instances and reopen your distribution from the Start menu:

  wsl --shutdown

  ##Networking & DNS Issues

    No internet or broken DNS resolution inside WSL: Inspect /etc/resolv.conf inside Linux. If auto-generated DNS fails behind a VPN or corporate proxy, configure WSL networking in %UserProfile%\.wslconfig:

    [wsl2]
   networkingMode=mirrored
   dnsTunneling=true

Apply changes by running wsl --shutdown in PowerShell.

VPN blocks WSL traffic: VPNs often alter virtual network adapters and routing tables. Enabling networkingMode=mirrored and dnsTunneling=true in .wslconfig helps align WSL traffic with Windows network interfaces.

Cannot reach WSL services from Windows (or vice versa): Verify the distribution is running with wsl --list --verbose, confirm the service binds to 0.0.0.0 rather than only 127.0.0.1 when accessed externally, and check Windows Defender Firewall rules if connections time out.

   _<ElicitationsGroup message="Want to expand this README further?">
     <Elicitation label="Generate GitHub repository topics for WSL" query="Generate GitHub repository topics for a Windows          Subsystem for Linux (WSL) project to boost discoverability."/>
     <Elicitation label="Add a .wslconfig configuration reference table" query="Create a concise .wslconfig reference table for a Windows Subsystem for Linux (WSL) GitHub README."/>
   </ElicitationsGroup>_

  
