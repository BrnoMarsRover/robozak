# Jak psát dokumentaci

!!! warning "VZOR / NÁVOD"
    Tato stránka je jen návod pro autory. Až ji nebudete potřebovat, smažte soubor
    `docs/jak_psat_dokumentaci.md` a řádek „Jak psát dokumentaci“ v `mkdocs.yml`.

## Jak poznat vzor

Každá stránka obsahuje na začátku žlutý blok **VZOR**. Text pod ním ukazuje,
co a jak na stránku psát. Všechno, co je potřeba nahradit, je označené jako
`[DOPLNIT: …]`.

Při psaní stránky:

1. Smaž blok `!!! warning "VZOR …"` (i s odsazeným textem pod ním).
2. Nahraď všechna `[DOPLNIT: …]` skutečným obsahem.
3. Ukázkové řádky, které nepotřebuješ, smaž.

Rychlá kontrola, jestli někde nezůstal vzor:

```bash
grep -rn -e "VZOR" -e "DOPLNIT" docs/
```

## Kam co patří

| Obsah | Soubor |
|---|---|
| Úvod, autoři, odkaz na repo | `docs/index.md` |
| Novinky, úkoly, termíny (nejnovější nahoře) | `docs/updates.md` |
| Zadání a navržené řešení | `docs/big_picture.md` |
| Seznam a nákup komponent | `docs/construction/komponenty.md` |
| Návody na sestavení | `docs/construction/navody.md` |
| Blokové schéma, konektory | `docs/hardware/zapojeni.md` |
| Napájení a spotřeba | `docs/hardware/napajeni.md` |
| Pinout mikrokontroléru | `docs/hardware/pinout.md` |
| Jednotlivé desky (BOM, schéma, chyby) | `docs/hardware/<deska>/<deska>.md` |
| Software, flashování, knihovny | `docs/software/software.md` |
| Obrázky | `docs/images/` |

## Přidání nové stránky

1. Vytvoř soubor `.md` ve správné složce v `docs/`.
2. Přidej ho do `nav:` v `mkdocs.yml`, jinak se nezobrazí v menu:

```yaml
  - Hardware:
      - Nová deska: hardware/nova_deska/nova_deska.md
```

## Markdown tahák

```markdown
## Nadpis sekce
### Podnadpis

**tučně**, *kurzíva*, `kód`

- odrážka
1. číslovaný seznam

[Text odkazu](https://example.com)
[Odkaz na jinou stránku](../hardware/pinout.md)
![Popis obrázku](../images/nazev.png)

| Sloupec A | Sloupec B |
|-----------|-----------|
| hodnota   | hodnota   |
```

Upozornění (admonition):

```markdown
!!! note "Poznámka"
    Odsazený text o 4 mezery.

!!! danger "Pozor"
    Důležité varování.
```

!!! note "Poznámka"
    Takhle vypadá poznámka.

!!! danger "Pozor"
    Takhle vypadá varování.

## Cesty k obrázkům

Cesta je vždy relativní k souboru, ze kterého odkazuješ:

- z `docs/index.md` → `images/obrazek.png`
- z `docs/hardware/zapojeni.md` → `../images/obrazek.png`
- z `docs/hardware/main_board/main_board.md` → `../../images/obrazek.png`

Diagramy z draw.io ukládej jako `.drawio.svg`. Dají se zobrazit jako obrázek
a zároveň znovu otevřít a upravit v draw.io.
