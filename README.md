# HVDC: how it works, and what is still open

A technical explainer of high-voltage direct current transmission (LCC, VSC-MMC, DC breakers) and its open problems: the DC transformer, meshed-grid protection, and 800 V DC for data centres.

**Read it at [mvalente.pt/hvdc](https://www.mvalente.pt/hvdc/).**

![HVDC](og.png)

## Run locally

Plain HTML, CSS and ES modules. No build step and no third-party requests. The modules need a server, so opening `index.html` straight from disk will not work:

```
python -m http.server
```

Then open http://localhost:8000.

## Layout

| Path | What |
|---|---|
| `index.html` | the article |
| `hvdc.css` | styles |
| `js/` | the interactive figures (three.js), and `ui.js` for the page chrome |
| `vendor/` | three.js and its `Line2` addons, vendored |
| `fonts/` | Sofia Sans and STIX Two Text, self-hosted |

## Third-party

| | Licence |
|---|---|
| [three.js](https://threejs.org) (`vendor/`) | MIT, see `vendor/THREE-LICENSE` |
| [Sofia Sans](https://github.com/lettersoup/Sofia-Sans) | SIL OFL 1.1, see `fonts/OFL-Sofia-Sans.txt` |
| [STIX Two Text](https://github.com/stipub/stixfonts) | SIL OFL 1.1, see `fonts/OFL-STIX-Two-Text.txt` |

By [Matilde Valente](https://www.mvalente.pt).
