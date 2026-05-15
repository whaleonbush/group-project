# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a minimal repository containing:
- `profile_card.html` — A static HTML/CSS profile card page (the only runnable artifact)
- `README.md` — Describes a Python Excel filtering program whose source files are **not committed** to the repo

### Running the application

Serve the static HTML file locally:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/profile_card.html` in a browser.

### Linting

No formal linter is configured. The HTML can be validated with Python's built-in parser:

```bash
python3 -c "import html.parser; p = html.parser.HTMLParser(); p.feed(open('profile_card.html').read()); print('Valid')"
```

### Testing

There are no automated tests in this repository. Manual verification consists of opening the profile card in a browser and confirming it renders correctly with all interactive hover effects.

### Important notes

- The Python source files (`excel_filter.py`, `create_sample_data.py`, `build_exe.py`, `requirements.txt`) mentioned in the README do **not** exist in the repository. Do not attempt to run them.
- The `develop` branch adds only an empty `index.html` — no additional functionality.
- No build step, package manager, or CI/CD pipeline exists.
