---
last_reviewed: 2026-12-18
---

# Desktop application development

The following tools assume the use of _Python_, in line with it being the main general purpose language. However, if you are creating a computationally intensive desktop application, you may need to reconsider this.

| Purpose                          | Default Tool                                              | Why?                                                                                                                                                                                                                                                                                                    | Alternatives                                                                                               |
| -------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| CLI (Command Line Interface)     | [Typer](https://github.com/fastapi/typer)                 | Widely used, open source, [facilitates testing](https://typer.tiangolo.com/tutorial/testing/), uses FastAPI paradigms                                                                                                                                                                                   | [Click](https://github.com/pallets/click) - Typer is based on this, DC's only existing desktop app uses it |
| GUI (Graphical User Interface)   | [PyQt](https://www.riverbankcomputing.com/software/pyqt/) | Use the latest major version (currently PyQt6). Drag-and-drop interface (Qt Designer) or IDE (Qt Creator) to quickly create interfaces, supports Mac/Windows/Linux, [GPL v3 license](https://choosealicense.com/fr/licenses/gpl-3.0/) which is typically OK for us as an open source organisation. [^1] | Prefer [Kivy](https://github.com/kivy/kivy) for mobile and touch screen apps                               |
| Distributables/installers        | [PyInstaller](https://pyinstaller.org/en/stable/)         | Most widely used, supports Mac/Windows/Linux, almost all requirements can be met (with some configuration)                                                                                                                                                                                              |                                                                                                            |
| TUI (Text-based User Interface)^ | [Textual](https://textual.textualize.io/)                 | Open source, widely used, used by [nf-core](https://nf-co.re/docs/nf-core-tools/cli/tui)                                                                                                                                                                                                                |                                                                                                            |

^Technically, a CLI is a type of TUI. With a CLI you are only ever interacting via typed commands, whilst a TUI
is a customised text-based interface which can take hotkeys and mouse inputs, hence why we have different paved path
tools.

[^1]: Note that commercial Qt licensing differs.
