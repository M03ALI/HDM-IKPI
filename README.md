# HDM Dashboard — Windows Desktop Build

Runs the Hospital KPI Dashboard as a standalone Windows app: its own window, no
browser, no Deploy button, company logo as the icon. Streamlit is the internal
engine only. Data is stored in `%APPDATA%\HealthDataMatrics\` (persists between
runs).

## Build on GitHub (recommended)
1. Put these files in a repo, keeping the layout:
   `.github/workflows/build-windows.yml` and the `desktop/` folder at the root.
2. Actions tab → **Build Windows App** → **Run workflow** (or push a tag `v1.0.0`).
3. When it finishes: open the run → **Artifacts** → download **HDM-Dashboard-Windows**
   → unzip → `HDM-Dashboard.exe`. (Tagged runs attach the `.exe` to the release.)

## Build locally on Windows
```bat
cd desktop
pip install -r requirements-desktop.txt
pyinstaller --clean --noconfirm hospitalapp.spec
```
Result: `desktop\dist\HDM-Dashboard.exe`.

## To update the app later
Edit `hospitalapp_builder.py`, re-run it, copy the new `hospitalapp.py` into
`desktop/`, commit, and rebuild.
