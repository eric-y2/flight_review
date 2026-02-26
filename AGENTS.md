# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
PX4 Flight Review — a Python web application for analyzing drone/UAV flight logs (ULog format). Uses Bokeh for plotting and Tornado as web server. Single-service app with embedded SQLite database.

### Running the app
```bash
cd app && python3 serve.py --port 5006 --allow-websocket-origin="*"
```
The app serves on port 5006. The `--allow-websocket-origin="*"` flag is required in cloud/headless environments for Bokeh WebSocket connections to work.

### Database setup
Run `python3 app/setup_db.py` to initialize/upgrade the SQLite database (creates `data/logs.sqlite` and required directories). This is idempotent.

### Lint / Tests
- Lint: `./run_pylint.sh` (runs from repo root; sets `PYTHONPATH` automatically)
- CI tests Python 3.9–3.11, but `pyfftw>=0.15` now works on 3.12 as well.
- Pylint exit code 24 is normal — it indicates only refactor/convention warnings (score 9.97/10), not errors.

### Key gotchas
- `~/.local/bin` must be on `PATH` for pip-installed scripts (pylint, bokeh, etc.) to be found. The update script handles this.
- Git submodules must be initialized (`git submodule update --init --recursive`) — the `app/plot_app/libevents` submodule is required for log event parsing.
- The `.python-version` file says 3.7.4 but this is outdated; Python 3.9+ is required per CI.
- System packages `libfftw3-dev` and `libatlas3-base` are needed for `pyfftw` and `scipy` to work correctly.
