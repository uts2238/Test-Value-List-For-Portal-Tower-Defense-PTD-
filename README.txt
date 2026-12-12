PORTAL TOWER DEFENSE — STARTER PROJECT

CONTENTS
- index.html: site UI, unit value list, and trade calculator
- config/site.js: site name, logo URL, currency name, tagline, and default appearance
- config/units.js: all unit entries and their values
- config/items.js: item entries (currently empty)
- assets/units/: the 10 unit images supplied in the chat
- assets/placeholder.svg: fallback unit/item image
- assets/portal-logo-fallback.svg: text-based fallback if the remote logo cannot load

OPENING THE SITE
1. Extract the ZIP to a folder.
2. Open index.html in your browser.
3. Keep the config and assets folders next to index.html.

EDITING THE SITE
- Change branding, the logo URL, currency name, tagline, or default theme in config/site.js.
- Add/rename units and update values in config/units.js.
- Add items in config/items.js.
- The site loads these JavaScript config files directly, so it can still be opened by double-clicking index.html (no local web server required).

UNIT FIELDS
- name: exact in-game display name.
- img: image path relative to index.html. Put your images in assets/units/.
- rarity: displayed rarity text.
- base: Normal value in Portal Crates.
- valueNote: keep as "O/C" while the Normal value is open/being calculated; remove it when entering a number.
- signedValue: Signed value in Portal Crates.
- signedValueNote: keep as "O/C" while the Signed value is open/being calculated; remove it when entering a number.
- demand: number or "N/A".
- stability: "Rising", "Stable", "Falling", or "Unrated".

ITEM FIELDS
- name, img, rarity, base, valueNote, demand, stability.
- Put item pictures in assets/items/ (create the folder if needed).
- Items do not use the Normal/Signed unit selector.

IMPORTANT LOGO NOTE
The logo is configured to the Discord image URL you provided. Discord attachment URLs with signed query parameters can expire. If it stops loading, save/re-upload that logo into assets/portal-logo.webp and change logoUrl in config/site.js to "assets/portal-logo.webp". The local fallback logo will display if the external image is unavailable.

CURRENT ROSTER
- 10 units, Normal and Signed variants only.
- All Normal and Signed values start as O/C.
- Items list is empty until you add entries.
- The corrected in-game labels included are Soldier Morty, Angry Jerry, King, UFO, G-Man, and Heavy Morty. The other four starter labels remain editable in config/units.js.

The site is designed to work locally from the extracted folder.
