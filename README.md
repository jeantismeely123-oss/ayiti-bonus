# ayiti-bonus
from pathlib import Path import zipfile, textwrap, json  root = Path("/mnt/data/ayiti_bonus_mvp") (root / "public").mkdir(parents=True, exist_ok=True)  files = { "package.json": r'''{   "name": "ayiti-bonus-mvp",   "version": "0.1.0",   "private": true,   "description": "Prototype front-end for AYITI BONUS",   "scripts": { "start": "vite --host 0.0
