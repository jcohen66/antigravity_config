---
name: python-package-installation
description: Installing Python packages the right way
---

# How to properly install python packages in this project

Always use `uv add` not `pip install` to add packages.

After that always run `uv python freeze > requirements.txt` for compatibility reasons.
