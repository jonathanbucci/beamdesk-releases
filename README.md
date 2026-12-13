# BeamDesk Releases

Public installer downloads for **BeamDesk** — fast, approachable lighting plot
drafting and paperwork for theatre, dance, film, and studio designers.

## Screenshots

![A finished BeamDesk light plot exported to PDF — a plan of the stage with hung lighting positions, a fixture schedule, and a trim table](assets/screenshot-light-plot-pdf.png)

*A finished light plot, exported to PDF. The production shown is fictional.*

![The BeamDesk drawing window — a dark-themed light plot in progress, with the fixture catalog on the left and the layer manager on the right](assets/screenshot-drawing-window.png)

*Drafting a plot in the BeamDesk drawing window. The production shown is fictional.*

## Download

**[Get the latest release](../../releases/latest)** — installers for Windows,
macOS, and Linux.

BeamDesk requires a **license code** to activate. Don't have one yet? Email
**beamdesk@jbp.design**.

## Choose your installer

| Platform | File | Notes |
|---|---|---|
| **Windows** | `BeamDesk_<version>_x64-setup.exe` | Recommended. A `.msi` is also provided. |
| **macOS** | `BeamDesk_<version>_universal.dmg` | Universal — Intel + Apple Silicon. |
| **Linux** | `BeamDesk_<version>_amd64.AppImage` | A `.deb` is also provided. |

## Installation notes (alpha builds)

Alpha builds are **not yet code-signed**, so your OS may warn you the first time:

- **macOS:** open the `.dmg` and drag BeamDesk to Applications. If the first launch
  is blocked, open **System Settings → Privacy & Security**, scroll to the message
  about BeamDesk, and click **Open Anyway** — then confirm. You only need to do this
  once. (The older *right-click → Open* trick no longer bypasses Gatekeeper on
  macOS 15 Sequoia and later.) If macOS instead reports the app is
  *"damaged and can't be opened,"* the download's quarantine flag needs clearing —
  open **Terminal** and run this once, then reopen the app:

  ```
  xattr -dr com.apple.quarantine /Applications/BeamDesk.app
  ```

- **Windows:** if SmartScreen shows *"Windows protected your PC,"* click
  **More info → Run anyway.**

---

This repository hosts **release binaries only** — BeamDesk's source code is private.
Questions? Email **beamdesk@jbp.design**.

© 2026 Jonathan Bucci Productions, LLC.
