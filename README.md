# Camp Asquam Family Tree

A simple, static family tree website for Camp Asquam, designed to be hosted for free on **GitHub Pages**.

## Repository Structure

```text
camp-asquam-family/
├── index.html          # Main website (layout, styling, and tree logic)
├── family.json         # Family member records (names, generations, photos, notes)
├── logo.png            # (Add your Camp Asquam logo here)
├── README.md           # This guide
└── photos/             # Family portrait images (e.g., photos/arthur.jpg)
    └── .gitkeep
```

## How to Add Your Logo
Drop your logo image into the root folder and name it `logo.png`. The site will automatically display it in the header (until then, a pine-tree emblem is shown).

## How to Update Family Members
1. **In VS Code:** Open `family.json` and edit or add entries in the `people` list.
2. **Or using the website:** Click **Update Tree Data**, add people with the form, click **Download `family.json`**, and replace `family.json` in this folder.

### Example Entry in `family.json`
```json
{
  "id": "p13",
  "name": "Jane Whitman",
  "generation": 3,
  "years": "1986 – Present",
  "photo": "photos/jane.jpg",
  "spouseId": "",
  "parentIds": ["p3", "p4"],
  "note": "Best s'mores maker at the campfire."
}
```
- If a photo file doesn't exist yet, the card automatically displays the person's initials.

## Publishing Changes to GitHub Pages
After saving edits in VS Code:
1. Open the **Source Control** tab.
2. Enter a short commit message and click **Commit**.
3. Click **Sync Changes** (Push). Your live GitHub Pages site updates within ~1 minute.
