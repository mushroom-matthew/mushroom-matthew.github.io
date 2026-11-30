# mushroom-matthew.com

Personal website of Matthew Getzin, served by GitHub Pages from the `master` branch
at [mushroom-matthew.com](https://mushroom-matthew.com) (set by the `CNAME` file).

It is plain HTML and CSS: no framework, no build step, no dependencies to update.

## Editing

| What                        | Where                                                         |
| --------------------------- | ------------------------------------------------------------- |
| All page content            | `index.html`, one commented block per section                  |
| Colours, fonts, layout      | `css/styles.css`; colours are the variables at the top        |
| CV and thesis PDFs          | `docs/` (update the CV link in `index.html` if you rename it) |
| Photos                      | `images/`                                                     |
| Not-found page              | `404.html`                                                    |

The dark theme follows the visitor's system setting; its colours are in the
`prefers-color-scheme: dark` block near the top of the stylesheet.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

then open <http://localhost:8000>. Opening `index.html` straight from disk shows the
content, but browsers block the fonts and the spore-print graphic over `file://`.

## Credits

Fonts are self-hosted from `fonts/`: [Fraunces](https://github.com/undercasetype/Fraunces)
and [IBM Plex](https://github.com/IBM/plex), both under the SIL Open Font License
(licence texts are in that folder).
