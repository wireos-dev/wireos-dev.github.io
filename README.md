# wireos.dev

The home page of [WireOS](https://github.com/wireos-dev/wireos), served
by GitHub Pages at <https://www.wireos.dev>. It has no build step: each
language has a page, `index.html` in English, `zh-TW/index.html`, and
`zh-CN/index.html`, which share `style.css`. Edit them and push; a
change to the English page is carried to both translations in the same
commit.

Clips and pictures are not kept here: the pages link to them in the
[media](https://github.com/wireos-dev/media) repository.

GitHub Pages lets a browser keep `style.css` for 10 minutes, so a page
changed with it could be drawn with the old one: raise the `?v=` after
`style.css` in all three pages whenever `style.css` changes.
