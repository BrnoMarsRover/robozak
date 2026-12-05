# Robožák

Repozitář projektu Robožák – software, plošné spoje, 3D modely a dokumentace.

Odkaz na stránky: https://brnomarsrover.github.io/robozak/

Dokumentace se píše v [MkDocs](https://www.mkdocs.org/) ve složce `docs/` a po každém pushi do `main` se automaticky publikuje na GitHub Pages.

## Struktura repozitáře

| Složka | Co sem patří |
|---|---|
| `docs/` | Dokumentace (Markdown). Obrázky do `docs/images/`. |
| `pcbs/` | KiCad projekty, každá deska ve vlastní podsložce. |
| `software/` | Firmware a další software. |
| `cad/` | 3D modely (STEP, STL, odkazy na Fusion). |

<!-- toto není nutné
## Lokální náhled dokumentace

```bash
pip install mkdocs
mkdocs serve
```

Pak otevři <http://127.0.0.1:8000>.

## Zapnutí GitHub Pages (jednorázově)

1. Pushni do `main`, workflow vytvoří větev `gh-pages`.
2. **Settings → Pages → Source: Deploy from a branch → `gh-pages` / `root`**.

-->