## ECE 3401 – Digital Systems Design / ECE 3402 – Computer Organization & Design
**University of Connecticut** · Department of Electrical and Computer Engineering

## VHDL Development Setup (macOS, Ubuntu Linux, & Windows 10/11)

This guide walks through setting up a local VHDL simulation environment on **macOS**, **Ubuntu Linux**, or **Windows 10/11 (via WSL)** using **Visual Studio Code**, **GHDL**, and either **GTKWave** or **WaveTrace**.

---

## macOS Setup

### 1. Install VS Code and Homebrew

1. Download and install [Visual Studio Code](https://code.visualstudio.com/download) (`.dmg`).
2. Open VS Code and launch the integrated terminal (`Ctrl + ~` or **Terminal > New Terminal**).
3. Install **Homebrew** (Apple Silicon Macs) by running:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   > **Important:** After the script finishes, check the terminal output under **"Next steps"** and run the commands it provides to add `brew` to your `PATH`.

### 2. Install GHDL

Because the official Homebrew cask for [GHDL](https://ghdl.github.io/ghdl/) does not pass macOS Gatekeeper notarization, install it via the `open-tap` community repository:

```bash
brew tap open-tap/casks
brew trust open-tap/casks
brew install --cask open-tap/casks/ghdl
```

Remove the macOS Gatekeeper quarantine flag from the installed binary so macOS allows it to execute:

```bash
xattr -dr com.apple.quarantine "$(realpath $(which ghdl))"
```

Verify the installation:

```bash
ghdl --version
```

### 3. Install Waveform Viewer

* **Option A — GTKWave (Free & Open Source, Standalone App):** As recommended on the [GTKWave homepage](https://gtkwave.sourceforge.net/), use the `randomplum` Homebrew tap for modern macOS compatibility:
  ```bash
  brew tap randomplum/gtkwave
  brew install --HEAD randomplum/gtkwave/gtkwave
  ```
  Verify the installation with `gtkwave -V`.
* **Option B — WaveTrace:** See the [WaveTrace Setup](#wavetrace-setup-all-platforms) section below.

---

## Ubuntu Linux Setup

### 1. Install Visual Studio Code

Open a terminal (`Ctrl + Alt + T`) and install [Visual Studio Code](https://code.visualstudio.com/download) via Snap (which automatically configures updates):

```bash
sudo snap install --classic code
```

*(Alternatively, download the `.deb` package from the [VS Code download page](https://code.visualstudio.com/download) and run `sudo apt install ./code_*.deb`.)*

### 2. Install GHDL and GTKWave

Both **GHDL** and **GTKWave** are available directly in Ubuntu's official package repositories. Update your package index and install both tools:

```bash
sudo apt update
sudo apt install -y ghdl gtkwave
```

Verify both installations:

```bash
ghdl --version
gtkwave -V
```

*(If you prefer viewing waveforms inside VS Code instead of GTKWave, follow the WaveTrace steps below.)*

---

## Windows 10/11 Setup (via WSL)

You will leverage the **Windows Subsystem for Linux (WSL)**. WSL is a lightweight Linux Virtual Machine (VM) that runs as a native Windows application.

### 1. Install WSL and Ubuntu Linux

1. Open **PowerShell** as **Administrator** (right-click the Start menu > **Terminal (Admin)** or **PowerShell (Admin)**) and run:
   ```powershell
   wsl --install
   ```
   *(If you run into issues or are on an older Windows build, follow the Manual Installation Steps on the [Microsoft WSL Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install).)*
2. **Restart your computer** when prompted.
3. Open the **Ubuntu** application by searching for **Ubuntu** in the Windows Start menu, and follow the prompt to create a Linux username and password.

### 2. Install GHDL and GTKWave in Ubuntu

Inside your **Ubuntu** terminal window, update your package index and install both **GHDL** and **GTKWave** (Windows 11 WSLg supports Linux GUI apps like GTKWave natively):

```bash
sudo apt update
sudo apt install -y ghdl gtkwave
```

Verify both installations:

```bash
ghdl --version
gtkwave -V
```

### 3. Connect Visual Studio Code to WSL

1. Download and install [Visual Studio Code for Windows](https://code.visualstudio.com/download).
2. Open VS Code on Windows, go to **Extensions** (`Ctrl + Shift + X`), search for **WSL** (by Microsoft), and click **Install**.
3. Click the blue **Remote Window** button (`><`) in the bottom-left corner of VS Code and select **Connect to WSL** (or run `code .` directly from your Ubuntu terminal).

---

## WaveTrace Setup (All Platforms)

If you prefer viewing waveforms directly inside VS Code (note: the free tier displays up to 8 signals at a time):

1. Open the **Extensions** sidebar in VS Code (`Cmd + Shift + X` on macOS, `Ctrl + Shift + X` on Ubuntu/Windows). *(On Windows, ensure you are connected to WSL so the extension installs in your Ubuntu environment.)*
2. Search for **WaveTrace** and click **Install**.
3. *(Optional, if using multiple VS Code profiles)* Click the **gear icon** next to WaveTrace and select **Apply Extension to All Profiles**.
