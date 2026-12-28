## ECE 3401 – Digital Systems Design / ECE 3402 – Computer Organization & Design
**University of Connecticut** · Department of Electrical and Computer Engineering

## VHDL Development Setup on macOS

This guide walks through setting up a local VHDL simulation environment on macOS using **Visual Studio Code**, **GHDL**, and either **GTKWave** or **WaveTrace**.

---

## 1. Install VS Code and Homebrew

1. Download and install [Visual Studio Code](https://code.visualstudio.com/download).
2. Open VS Code and launch the integrated terminal (`Ctrl + ~` or **Terminal > New Terminal**).
3. Install **Homebrew** by running the following command:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   > **Important:** After the script finishes, check the terminal output under **"Next steps"** and run the commands it provides to add `brew` to your `PATH` (especially on Apple Silicon Macs).

---

## 2. Install GHDL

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

---

## 3. Install Waveform Viewer

### Option A: GTKWave (Free & Open Source, Standalone App)
As recommended on the [GTKWave homepage](https://gtkwave.sourceforge.net/), use the `randomplum` Homebrew tap for modern macOS compatibility:

```bash
brew tap randomplum/gtkwave
brew install --HEAD randomplum/gtkwave/gtkwave
```

Verify the installation:

```bash
gtkwave -V
```

### Option B: WaveTrace (Integrated in VS Code, Free up to 8 Signals)
If you prefer viewing waveforms directly inside VS Code (note: the free tier displays up to 8 signals at a time):

1. Open the **Extensions** sidebar in VS Code (`Cmd + Shift + X`).
2. Search for **WaveTrace** and click **Install**.
3. Click the **gear icon** next to WaveTrace and select **Apply Extension to All Profiles**.
