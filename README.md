# Magic Book

A pixel grimoire for **Logseq DB**. By night, an old dark fantasy game on a terminal; by day, the aged manual that came in the box.

![Dark mode](screenshots/dark.png)

![Light mode](screenshots/light.png)

| Dark details | Light details |
|---|---|
| ![Headings, callouts and highlights in dark mode](screenshots/details-dark.png) | ![Headings, callouts and highlights in light mode](screenshots/details-light.png) |

![Cyrillic titles](screenshots/cyrillic.png)

*Rendered on a test page with Logseq's own styles and sample content; some icons are simplified.*

- Illuminated initials, a sword under every page title, open and closed books as bullets.
- Everything on the same pixel grid, with dithered page edges.
- Titles in Latin and Cyrillic (Russian, Ukrainian, Belarusian), with two fonts drawn for this theme.
- **Nothing to install**: the fonts are inside the CSS file.

Made for Logseq DB 2.0.4. It is not meant for the older file-based version.

## Install

**Quick:** copy all of [`magic_book.css`](magic_book.css) into your graph's `custom.css`.

**As a plugin:** download this repository (Code > Download ZIP), unzip it, turn on developer mode in Logseq and use *Load unpacked plugin* with the folder. Then pick Magic Book Dark or Light among the themes.

## Customize

Colors and sizes are variables in section 2 of [`src/magic_book.css`](src/magic_book.css). Edit them and run `python3 build.py` to regenerate `magic_book.css`.

## En español

Un grimorio de píxeles para Logseq DB. Para instalarlo, copia todo el contenido de `magic_book.css` en el `custom.css` de tu grafo. No hay que instalar fuentes: van dentro del archivo.

## Credits

| Font | Author | License |
|---|---|---|
| [Cozette](https://github.com/the-moonwitch/Cozette) | Ines and contributors | MIT |
| [Jacquard 12 and 24](https://github.com/scfried/soft-type-jacquard) | The Soft Type Project Authors | SIL OFL 1.1 |
| Magic Book Cyrillic, magicbook24 | Derived from Jacquard for this theme | SIL OFL 1.1 |

## License

Copyleft 🄯 2026 Alfredo Arévalo. Copyright (C) 2026 TU NOMBRE, released under the GPL.

The theme is free software under the [GNU General Public License](LICENSE), version 3 or (at your option) any later version. It comes with no warranty.

The GPL does **not** cover the fonts, neither the files in `fonts/` nor their copies embedded in `magic_book.css`. They keep their own licenses: [SIL OFL 1.1](fonts/LICENSE-OFL.txt) for Jacquard, Magic Book Cyrillic and magicbook24, and [MIT](fonts/LICENSE-Cozette.txt) for Cozette.
