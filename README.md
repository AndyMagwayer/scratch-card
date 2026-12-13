# Scratch-card artwork scaffold

[iindex.html](iindex.html) links directly to [main.scss](main.scss), not a compiled CSS file. That Sass file and [index.js](index.js) are empty in the checked revision; [package.json](package.json) only declares Sass as a development dependency. Opening the HTML will show the available markup but won't provide a complete scratch-to-reveal interaction.

The markup separates the cover, drawing canvas and a render image marked for Safari/iOS. Keep those layers distinct if turning the scaffold into a full demo.
