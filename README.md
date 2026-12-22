# Dream Pantry

A mobile-friendly, dreamcore pantry and recipe app in a single file, `index.html`.

- **Pantry:** track food you have in stock or need to buy.
- **Recipes:** see what you can cook with what you have, and add your own recipes.
- **OneDrive:** data is saved to `Code/Recipes/Pantry-YYYY.xlsx`. The first time the app is opened each year it creates a new workbook and carries everything over.

## Setup

1. Host `index.html` on an https address, for example GitHub Pages (Settings > Pages > Deploy from a branch > `main`, `/ (root)`).
2. Open the app, tap **Not connected** and copy the redirect address.
3. In the Azure portal, open the app registration and add that address under Authentication as a **Single-page application**.
4. Sign in and allow access to your files.

The application ID, OneDrive folder and file name are set near the top of the app's main script (`CLIENT_ID`, `FOLDER`, `FILE_PREFIX`). The application ID is a public identifier, not a secret.

Includes [JSZip](https://stuk.github.io/jszip/).
