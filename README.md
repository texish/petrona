# Petrona

Petrona is a serif for text and headlines, by Ringo R. Seeber.

Scripts: Latin.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/Petrona` | Thin, ExtraLight, Light, Regular, Medium, SemiBold, Bold, ExtraBold, Black, each upright and italic | 2.001 | by its file |

## Where it is from

The project is at [RingoSeeber/Petrona](https://github.com/RingoSeeber/Petrona). As far as can be told, the files are an earlier build of Google Fonts: those it gives for download today are of the same version, and not the same byte for byte.

Nothing is changed in them for texish. They are collected here for [texish](https://github.com/texish/texish).

## In texish

texish has no name for it, so a document loads the file, and names it:

    \loadfont{petrona}{fonts/Petrona/static/Petrona-Regular.ttf}
    {\typeface{petrona} …}

Each other file that is loaded under the same name adds its style to it.

## License

Petrona is under the SIL Open Font License 1.1. The text is in `LICENSE`, and beside the fonts in each folder.

> Copyright 2019 The Petrona Project Authors (https://github.com/RingoSeeber/Petrona)
