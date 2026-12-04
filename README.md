# Anupam Gupta | Portfolio

Open `index.html` to preview. Click After the Ticket in Projects to open the case study. The case study closes with Key Findings followed by the GitHub repository banner and footer links back to Projects. The résumé is the supplied PDF.

## Add the project repository URL
Open `dc-parking.html` in a text editor. Find `const REPOSITORY_URL = "";` and paste your actual public GitHub project URL between the quotes. Both the small hero button and the final repository banner will open the same URL automatically. Until then, the hero button scrolls to the repository banner, which is marked link pending.

## Deploy
Upload the contents of this folder to your `gup-ta.github.io` repository root (not the ZIP itself). GitHub Settings → Pages → Deploy from a branch → main → /(root) → Save.

## Data
The case study uses aggregated values recomputed from the uploaded September 2026 CSV following the final notebook. The original interactive unpaid-fines Plotly figure also includes citation coordinates and original fine amounts, as in the notebook. No ticket IDs or raw CSV are included. Plotly.js is bundled inside dc-parking.html. The CARTO street-map tiles require internet access and the figure requires WebGL support. The source notebook and data are not bundled. Publish them separately in your project repository if desired. Review the PDF for contact details before making it public.

## Map compatibility
The coordinate heatmap is the default and works without WebGL or map tiles. The original notebook street-map figure remains accessible via the Original street map button. If it fails or takes too long, the coordinate view returns automatically.
