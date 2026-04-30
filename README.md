# Masterlist Rekap Barang PO – Order Status Lookup

A simple, single-page web app that lets anyone check the status of their order by searching with their name.  
Data is read in real-time from the **public Google Sheet** – no login, no backend needed.

---

## Live Usage

Open `index.html` in any modern browser (or deploy it to GitHub Pages / any static host).

1. Type your name in the search box and press **Cari** (or hit Enter).
2. All matching orders from every monthly sheet will appear, showing:
   - **Nama** – your name
   - **Pesanan** – the order description
   - **Status** – e.g. ORDERED, DONE, PENDING, CANCELLED
3. If nothing is found, the page shows *"No order found for this name."*

---

## Google Sheet Setup

| Detail | Value |
|--------|-------|
| Sheet ID | `1II1chAq09MF7PlaBNpOoUKcTo_QxsWCutz7AlIxm5r8` |
| Required columns | **A** = Nama, **B** = Pesanan, **N** = Status |
| Sheet must be | **Public** (Anyone with the link can view) |

### Adding a New Monthly Tab

1. Duplicate an existing monthly sheet tab in Google Sheets and rename it (e.g. `Juni 26`).
2. Open `index.html` and find the `TABS` array near the top of the `<script>` block:

```js
const TABS = ['Mar 26', 'April 26', 'Mei 26'];
```

3. Add the new tab name to the array:

```js
const TABS = ['Mar 26', 'April 26', 'Mei 26', 'Juni 26'];
```

4. Save and redeploy. The new tab is now included in every search.

---

## Deploying to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages** → Source: **Deploy from a branch** → branch `main` / root `/`.
3. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Local Development

No build step required. Just open the file:

```bash
open index.html        # macOS
xdg-open index.html   # Linux
start index.html       # Windows
```

Or serve with any static file server:

```bash
npx serve .
```
