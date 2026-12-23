# Streamlit Custom Style

**Brand a Streamlit app without CSS hacks that break on the next upgrade: a sample app to copy from, and an agent skill that applies the same approach to yours.**

[![Streamlit app](https://github.com/Paldom/streamlit-custom-style/actions/workflows/streamlit-app.yml/badge.svg)](https://github.com/Paldom/streamlit-custom-style/actions/workflows/streamlit-app.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/Paldom/streamlit-custom-style)](https://skills.sh/Paldom/streamlit-custom-style)

| Light | Dark |
| --- | --- |
| ![The sample app's input page in light mode: dark blue sidebar, green primary button, red and green keyed buttons, a bordered card](docs/input-light.png) | ![The same page in dark mode, with the same readable button labels](docs/input-dark.png) |

🎨 **one theme file** → 🧩 **one setup function** → ✂️ **a few scoped CSS rules, only where the theme cannot reach**

For developers whose Streamlit app has to look like their company's product. Most styling snippets online target Streamlit's internal class names, and those change with every release. Streamlit's own theme options now cover fonts, colors, dark mode, sidebar, charts and spacing, so very little CSS is left to write. Checked with Streamlit 1.69.

## What you get

- 🎨 **A brand in one file.** Colors, self-hosted fonts, radii, chart palettes, dark mode and a separate sidebar scheme in a TOML file you can share between apps.
- 🛟 **Styling that survives upgrades.** The only CSS uses `.st-key-*`, a class name your own code controls.
- ♿ **Buttons and links people can read.** The palette is measured in light and dark mode. Streamlit keeps button labels white, so a bright brand color fails there.
- 🔒 **Fonts from your own server.** No request to a font CDN, so no visitor addresses sent to one.
- 🤖 **An agent that knows all this.** Ask for "a dark sidebar and our brand colors" and it edits the theme instead of adding CSS.

## Use the skill

```bash
npx skills add Paldom/streamlit-custom-style
```

It works with any agent that reads [Agent Skills](https://agentskills.io), such as Claude Code, Codex or Cursor. Then ask in plain words:

```text
use our brand colors #E63946 and #1D3557 and the Inter font
make the sidebar dark and let users switch to dark mode
I need a red delete button next to the normal ones
remove the empty space at the top of the page
```

## Run the sample app

You need Python 3.11 or newer.

```bash
git clone https://github.com/Paldom/streamlit-custom-style.git
cd streamlit-custom-style
pip install -r requirements.txt
streamlit run Home.py
```

`pytest tests/` opens every page once and fails on an exception.

## Which layer for what

Use the first one that can do the job.

| Layer | Where | Survives upgrades | Use it for |
| --- | --- | --- | --- |
| 1. Theme options | `.streamlit/brand-theme.toml` | Yes | Colors, fonts, sizes, borders, spacing, charts, dark mode, sidebar |
| 2. Shared setup | `init_page()` in `helpers.py` | Yes | Page title, icon, logo, loading the CSS file |
| 3. Keyed CSS | `assets/styles.css`, only `.st-key-*` | Mostly | An extra button color, a card around a container |
| 4. Streamlit's own markup | nowhere | No | Avoid it |

| I want to | Do this |
| --- | --- |
| Change the colors | `primaryColor`, `backgroundColor`, `textColor`, `linkColor` |
| Add a font | `[[theme.fontFaces]]`, the file in `static/fonts/`, and `enableStaticServing = true` |
| Style the sidebar or dark mode | `[theme.sidebar]`, `[theme.dark]`, `[theme.dark.sidebar]` |
| Brand the charts | `chartCategoricalColors` and its sequential and diverging versions |
| Close the gap at the top | `paddingTop` (Streamlit 1.66 or newer) |
| Get a red or green button | `st.button("Delete", key="warning")` and one `.st-key-warning button` rule |
| See every option your version has | `streamlit config show` |

Streamlit's built-in charts read the palette by themselves. Plotly, Altair and Matplotlib figures need their own template with the same colors.

## Limits

- **Pin the minor version** (`streamlit>=1.69,<1.70`) and look at the app before you upgrade. Even theme defaults change: 1.67 gave Streamlit new default colors.
- **Not white-label.** Streamlit's own menu and some of its branding stay.
- **The palette is an example.** Bring your own colors, and check white text on `primaryColor` for a contrast of at least 4.5:1.

## What is in the repo

```
.claude/skills/streamlit-custom-style/   the skill, an annotated theme template, CSS patterns
.streamlit/                              config.toml and the brand theme
Home.py, pages/, helpers.py              the sample app
assets/styles.css                        all the CSS there is
tests/                                   smoke tests, also run in CI
```

Changes are listed in [CHANGELOG.md](CHANGELOG.md). Issues and pull requests are welcome.

[MIT](LICENSE)
