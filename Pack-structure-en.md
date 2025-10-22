# Pack structure

Each pack for TL is a zip archive with the `.tl` extension. The changed extension is needed to make it easier to install packs in the Android app. If you want to modify a pack manually, you can either open the `.tl` file with an archiver, or change the extension from `.tl` to `.zip` and then open it with an archiver. The result will be the same.

Inside the zip archive you can see the following structure:
- `Authors` - contains author icons
  - Supported formats: `.gif`, `.png`, `.webp`, `.jpg`
  - Preferred format for animations - `.gif`
  - Preferred format for static images - lossless `.webp`
- `Modified` - contains modified files
- `Previews` - contains images to display on the pack information page
  - Supported formats: `.png`, `.jpg`, `.webp`, `.gif`
  - Preferred format for animations - `.gif`
  - Preferred format for static images - lossy `.webp` (takes up less space)
- `Icon.gif`/`Icon.png`/`Icon.webp` - pack icon
  - Preferred format for animations - `.gif`
  - Preferred format for static images - lossless `.webp`
- `Settings.json` - pack information

Structure of `Settings.json`:
```yaml
{
    "packStructureVersion": 23, # <number> - pack structure version. Used to indicate support for certain functions
    "title": "Example name", # <string> - pack name. Shown in online and offline lists
    "guid": "11111111-2222-3333-4444-555555555555", # <guid/uuid format string> - pack identifier. All packs must have a unique `guid`
    "descriptionRussian": "Супер классный пак", # <string> - pack description in Russian
    "descriptionEnglish": "Super cool pack", # <string> - pack description in English
    "authors": [
        {
            "file": "1.png", # <string> - path to the author's icon in the `Authors` folder
            "name": "Author name", # <string> - author name that will be displayed on the pack information page
            "color": "#ff9c2121", # <string in #aarrggbb format> - argb color string (alpha, red, green, blue) in hexadecimal
            "link": "https://somecoolsitefortheauthor.com", # <string> - link to the author's page. Clicking on the author in the app will open the browser to this page
            "icon_height": 70 # optional <number in range 70 to 110> - allows increasing the author's icon. Useful for large icons so the author name is vertically centered
        }
    ], # <array of authors> - information about pack authors
    "version": 1, # <number> - pack version. Needed for updating packs via the server
    "predefined_tags": [
        1
    ] # <array of numbers> - list of tags for the pack that can be used for filtering on the packs page
}