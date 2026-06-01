# let_it_drop_site

Public-facing site for **Let It Drop** (Plinko-mechanic decision tool, iOS / macOS).

Static site built with [mkdocs-material](https://squidfunk.github.io/mkdocs-material/). Deployed at
`https://kontiki.info/let_it_drop_site/`.

## Pages

- `/` — landing
- `/privacy/` — privacy policy (required for App Store submission)
- `/support/` — support / contact / FAQ (required for App Store submission)
- `/credits/` — third-party libraries, icons, art, audio attribution
- `/changelog/` — release history

`docs/_internal/` is reference material that does not appear in the public navigation.

## Local development

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
# http://127.0.0.1:8000/let_it_drop_site/
```

## Build

```sh
mkdocs build      # output: site/
```
