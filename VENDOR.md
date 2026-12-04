# Vendored assets

Everything the page loads is served from this repository. Nothing is fetched from another host.

| File | What | Source | Licence |
|---|---|---|---|
| `fonts/google-sans-flex-regular.woff2`, `fonts/google-sans-flex-medium.woff2` | Google Sans Flex, Regular and Medium | the same TTFs the Petal app embeds (from github.com/googlefonts/googlesans-flex) | SIL OFL 1.1, `fonts/OFL-google-sans-flex.txt` |
| `fonts/jetbrains-mono-regular.woff2` | JetBrains Mono Regular | the same TTF the Petal app embeds (from github.com/JetBrains/JetBrainsMono) | SIL OFL 1.1, `fonts/OFL-jetbrains-mono.txt` |
| `img/petal.svg`, `favicon-32.png`, `apple-touch-icon.png` | Petal app icon | Petal app | same as the app |
| `img/*.webp` | Screenshots of Petal running on its built-in synthetic demo notes | Petal app, converted to WebP with metadata stripped | same as the app |

The fonts are subsets made with fonttools 4.69.1 (`pyftsubset`, WOFF2):
Google Sans Flex keeps Latin, Latin-1 and Latin Extended-A plus common punctuation and arrows;
JetBrains Mono keeps printable ASCII and Latin-1. Neither font declares a Reserved Font Name.
