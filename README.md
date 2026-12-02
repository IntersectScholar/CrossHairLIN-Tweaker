# CrossHairLIN‑Tweaker

**Author:** IntersectScholar

**Domain:** Game companion – cross‑hair customization

---

## Overview

CrossHairLIN‑Tweaker is an open‑source companion that lets you adjust CrossHairLIN settings and fine‑tune in‑game cross‑hair behavior for supported titles. It provides a straightforward interface for creating, saving, and applying custom cross‑hair configurations, helping you achieve the visual feedback you prefer while playing.

---

## Features

- **Real‑time adjustment** – Modify size, opacity, color, and offset while the game is running.
- **Profile management** – Save multiple configurations and switch between them instantly.
- **Per‑title support** – Pre‑defined presets for a growing list of popular games; add new titles via simple JSON files.
- **Overlay integration** – Seamlessly draws the cross‑hair on top of the game window without affecting performance.
- **Automation hooks** – Command‑line options and hot‑key bindings for quick changes during gameplay.
- **Open‑source** – Fully transparent codebase under the MIT license; contributions are welcome.

---

## Getting Started

### Prerequisites

- Windows 10 / 11 (64‑bit) or Linux with compatible graphics drivers.
- .NET 6 runtime (Windows) or Mono (Linux).

### Installation

1. Download the latest release from the link below.
2. Extract the archive to a folder of your choice.
3. Run `CrossHairLIN-Tweaker.exe` (or the appropriate binary for Linux).

### Basic Usage

| Action | How to perform |
|--------|----------------|
| Open the main window | Double‑click the executable or run `crosshairlin-tweaker --ui`. |
| Change cross‑hair size | Use the **Size** slider or enter a numeric value. |
| Adjust color | Click the color swatch and pick a new hue. |
| Save a profile | Click **Save**, give it a name, and it appears in the profile list. |
| Load a profile | Select a saved profile and press **Load**. |
| Assign a hot‑key | Open **Settings → Hot‑keys**, choose an action, and press the desired key combo. |

For detailed command‑line options, run `crosshairlin-tweaker --help`.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Now-blue?style=for-the-badge" alt="Download"></a>

---

Feel free to open issues for bugs, feature requests, or general discussion. Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```