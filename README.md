# scratch-card

## Use the actual prototype entry point

The checked-in HTML entry point is [iindex.html](iindex.html), not `index.html`, and it references [main.scss](main.scss) directly. For a plain static preview, compile the Sass and point the preview to the produced CSS rather than expecting a browser to compile the SCSS.
