# Social preview and adk.dev card

`source.html` draws two images:

- `social-preview.png` (1280×640): the repository's social preview. Upload it in Settings → General → Social preview.
- `adk-docs-card.png` (1280×720): the card image for this list on the adk.dev Community Resources page ([google/adk-docs#2750](https://github.com/google/adk-docs/pull/2750)).

To make them again after a change, run headless Chrome from this folder. Use the absolute path of `source.html` in the `file:///` URL.

```sh
chrome --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --virtual-time-budget=3000 --allow-file-access-from-files \
  --window-size=1280,640 --screenshot=social-preview.png \
  "file:///<absolute-path>/source.html"

chrome --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --virtual-time-budget=3000 --allow-file-access-from-files \
  --window-size=1280,720 --screenshot=adk-docs-card.png \
  "file:///<absolute-path>/source.html#card"
```

The font is Archivo, under the SIL Open Font License 1.1 (`fonts/OFL.txt`).
