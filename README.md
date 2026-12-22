# Dream Pantry

A dreamcore pantry and recipe app in a single file, `index.html`. Phones get a compact layout; windows 1080 px and wider get an editable table and side-by-side recipes.

- **Pantry:** track food you have in stock or need to buy.
- **Recipes:** see what you can cook with what you have, and add your own recipes.
- **Ask Claude:** get new recipe ideas from the Claude API, based on what is in stock.
- **OneDrive:** data is saved to `Code/Recipes/Pantry-YYYY.xlsx`. The first time the app is opened each year it creates a new workbook and carries everything over.

## Setup

1. Host `index.html` on an https address, for example GitHub Pages (Settings > Pages > Deploy from a branch > `main`, `/ (root)`).
2. In the Azure portal, open the app registration and add the app's exact address, including the final slash (for example `https://surfacage.github.io/pantry/`), under Authentication as a **Single-page application** redirect.
3. Make sure the registration accepts personal Microsoft accounts, which is the only kind the app signs in.
4. Sign in and allow access to your files.

## Ask Claude (optional)

1. In the [Claude Console](https://platform.claude.com), create a workspace for this app, set a low monthly spend limit, and create an API key inside it.
2. In the app, open **Recipes > Ask Claude**, tap **Get recipes** and paste the key.

The key is kept in that browser's local storage and sent only to Anthropic. **Never commit it to this repo.** Requests send in-stock food names, amounts, days left and your request text. The model is set by `CLAUDE_MODEL`.

Opening a recipe from Claude looks up similar recipes with the API's web search tool, sending the dish name and main ingredients. Each lookup uses one or two searches, billed separately from tokens. Links are saved with the recipe, so they are only looked up once.

## Settings

The application ID, OneDrive folder and file name are set near the top of the app's main script (`CLIENT_ID`, `FOLDER`, `FILE_PREFIX`). The application ID is a public identifier, not a secret.

Includes [JSZip](https://stuk.github.io/jszip/).
