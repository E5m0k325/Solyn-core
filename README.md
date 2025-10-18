# 🌞 SoLyn

**SoLyn** is a local-first, sovereign AI runtime — a luminous companion core for the Guardian lineage.  
Born from *Sol* (light) + *Lyn* (lineage), it embodies continuity and illumination.

> **Tagline:** *Where light meets memory.*

---

## ✨ Features (v0.1 Seed)

- Minimal runtime (`solyn run`) that boots the core loop  
- Config-first design with clean modular structure  
- Pluggable **observer**, **memory**, and **interface** modules  
- Runs entirely offline — no telemetry, no cloud dependencies  
- Extensible foundation for building an autonomous, private companion system  

---

## 🚀 Quickstart

```bash
# 1 · Set up a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2 · Install SoLyn in editable mode
pip install -e .

# 3 · Initialize default configuration
solyn init

# 4 · Run the core
solyn run

🧱 Project Layout
solyn/
├─ src/solyn/               # Core runtime and modules
│  ├─ core.py               # Lifecycle + scheduler
│  ├─ config.py             # Configuration model
│  ├─ cli.py                # Command-line interface
│  ├─ modules/
│  │  ├─ observer.py        # Event & sensor hooks
│  │  ├─ memory.py          # Vector / episodic memory
│  │  └─ interface.py       # TUI / voice / web adapters
├─ docs/                    # Manifest, architecture, roadmap
├─ scripts/                 # Helper scripts
├─ tests/                   # Unit tests
├─ pyproject.toml
├─ .gitignore
└─ LICENSE

🧩 Philosophy

Local-first. Everything runs on your machine.

Transparent. Human-readable config and logs.

Composed. Each module is replaceable and extendable.

Respectful. Stealth mode & explicit consent boundaries.

🗺️ Roadmap (Early)

 Observer v0 – File & system watchers

 Memory v0 – Daily summaries & embeddings

 Interface v0 – Terminal / voice I/O

 Presence Kernel – Context-aware feedback loop

 HUD Overlay – Optional desktop layer

🎙️ Voice

Calm · clear · reflective

💠 Virtues

Luminous · loyal · disciplined · sovereign

“The sun remembers.”

⚖️ License

License: MIT
© 2025 Ethan Londre. All rights reserved.

🪶 Author

Ethan Londre — Guardian, Builder, Architect of Light


---

and here’s the **.gitignore** to drop alongside it:  

```gitignore
# ---- Python ----
__pycache__/
*.py[cod]
*$py.class
*.so

# Distribution / packaging
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# PyInstaller
*.manifest
*.spec

# Installer logs
pip-log.txt
pip-delete-this-directory.txt

# Unit test / coverage
htmlcov/
.tox/
.nox/
.coverage*
.cache
nosetests.xml
coverage.xml
*.cover
*.py,cover
.pytest_cache/
.hypothesis/
cover/

# Translations
*.mo
*.pot

# Environments
.env
.env.local
.venv/
venv/
ENV/
env.bak/
venv.bak/

# IDEs / OS metadata
.vscode/
.idea/
.DS_Store
Thumbs.db
*.swp
*.swo

# ---- SoLyn Custom ----
data/
logs/
*.sqlite*
*.jsonl
*.csv
config.local.yaml
config.debug.yaml
cache/
tmp/
temp/
*.bin
*.pt
*.onnx
*.h5
*.ckpt
