# Changelog

## v0.33

### Other changes

Reworked the lowercase `y` in Regular and Bold. The stroke no longer bends at the baseline and the arms meet lower, so the `y` looks less like a `v` with a tail.

Added space between `f` and `ä ö ü` in all four styles, and moved the dots on `ä ö ü` slightly to the right, so the dots no longer crowd the top of the `f`.

Made the en dash as wide as the figures in all four styles. Its bar is now half an em long, so it is easier to tell apart from the hyphen.

Added the arrows `← → ↑ ↓ ↩` in all four styles.

Moved the hyphen, en dash and em dash up to the middle of the lowercase `x` in all four styles, the same height as the arrows.

### Adjusted outlines

| Weight | Glyphs |
|---|---|
| Regular | `y ä ö ü - – —` |
| Bold | `y ä ö ü - – —` |
| Italic | `ä ö ü - – —` |
| Bold Italic | `ä ö ü - – —` |

### Updated kerning

| Weight | Retuned |
|---|---|
| All four styles | `f→ä f→ö f→ü ff→ä ff→ö ff→ü` |

## v0.32

### No-op hints by default

Removed the `ttfautohint` hinting from all fonts. On e-readers that apply hinting, such as Kindle, the hints moved the bottoms of round letters like `o`, `e` and `s` up onto the baseline, so these letters looked higher than letters with flat serifs. 

Every glyph now has a single instruction that does nothing, which the Kobo (KF) fonts already had. This stops the e-reader from applying its own automatic hinting, so the letters keep their designed positions and Libron looks a lot better on Kindle devices.

If you'd like to have a version of Libron that retains these hints for use on Linux or Windows, where such hints may be visually more appealing, simply install **Libron H**, a new variant.

### Figures

Added small-cap figures through `smcp` and `c2sc` in all four styles. Added old-style figures through `onum`. They are tabular, the same as the default figures. Add `pnum` for proportional figures, and `lnum` to restore lining figures. Added kerning for the new old-style and small-cap figures, and refined the old-style `4`.

### Combining accents

Improved combining-mark attachment and stacking, including Lithuanian stress marks and dot handling on `i` and `j`.

Builds now check combining-accent shaping in every generated TTF style and variant.

### CrossPoint Reader builds

The `cpfont` files now include IPA characters, so dictionary pronunciations no longer show question marks. Libron does not draw these characters yet, so they come from Noto Sans, the same fallback that CrossPoint uses for its own fonts. Other characters that Libron does not have, such as Greek and Cyrillic, also use Noto Sans in the `cpfont` files.

### Specimens

Regenerated the specimens with the current outlines. The simulated e-reader page now uses left-aligned body text and tighter spacing after its enlarged opening `T`.

### Adjusted outlines

Italic `v` and `w` are adapted from Crimson Pro in Italic and Bold Italic.

| Weight | Glyphs |
|---|---|
| Regular | `E F K R b q Ç đ Ę ħ ĸ ŋ Ŧ ŧ Ȩ ḃ ḕ ḗ Ḳ Ḵ ṑ ṓ Ṛ Ṟ – — ₫ ™` |
| Bold | `E F K R q Ç đ Ę ħ ĸ ŋ Ŧ ŧ Ȩ ḕ ḗ ṑ ṓ Ṛ Ṟ – — ₫ ™` |
| Italic | `E F K R q v w Ç đ Ę ħ Ŧ ŧ Ȩ ḕ ḗ ṑ ṓ Ṛ Ṟ – — ₫ ™` |
| Bold Italic | `E F K R q v w Ç đ Ę ħ Ŧ ŧ Ȩ ḕ ḗ ṑ ṓ Ṛ Ṟ – — ₫ ™` |

Only the small caps of `Ç` and `Ŧ` changed. The capitals are unchanged.

### Updated kerning

| Weight | Retuned |
|---|---|
| Regular | `o→y ə→y` |

### Updated spacing

| Weight | Glyphs |
|---|---|
| Regular | `R b ḃ Ṛ Ṟ – — ™` |
| Bold | `R Ṛ Ṟ – — ™` |
| Italic | `R v w Ṛ Ṟ – — ™` |
| Bold Italic | `R v w Ṛ Ṟ – — ™` |

## v0.31

### Superscripts, subscripts and fractions

Completed superscript and subscript digits and added their signs and parentheses in all four styles. Adjusted the new small figures for weight, height and spacing, including italic subscript placement. Added the remaining encoded fractions.

Completed `sups` and added `subs`, `sinf`, `numr`, `dnom` and `frac`. The `frac` feature supports multi-digit fractions with `/` or `⁄` and works with proportional and tabular figures.

### Unicode spaces

Added 14 Unicode spaces, including en, em, figure, punctuation, thin, hair and narrow no-break spaces.

### Polish typography

Moved the Polish acute accents on `ć ń ó ś ź` 50 units right in Regular and Bold.

### Adjusted outlines

| Weight | Glyphs |
|---|---|
| Regular | `ó ć ı ń ś ź ǩ ȟ ḃ ḋ ḟ ḣ ḧ ḱ Ḳ Ḵ Ṃ Ṇ Ṉ Ṛ Ṟ ṫ Ṿ Ẉ ẗ ẞ` |
| Bold | `ó ć ı ń ś ź ǩ ȟ ḃ ḋ ḟ ḣ ḧ ḱ Ṃ Ṇ Ṉ Ṛ Ṟ ṫ Ṿ Ẉ ẗ ẞ` |
| Italic | `ḋ Ṃ Ṇ Ṉ Ṛ Ṟ ṫ Ṿ Ẉ ẗ ẞ` |
| Bold Italic | `ḋ Ṃ Ṇ Ṉ Ṛ Ṟ ṫ Ṿ Ẉ ẗ ẞ` |

### Updated spacing

| Weight | Glyphs |
|---|---|
| Regular | `ì í î ï ĩ ī ĭ į ı ǐ ǩ ȉ ȋ ḃ ḋ ḯ ḱ Ṇ Ṉ ṫ ẗ ẞ ỉ` |
| Bold | `ṫ ẗ ẞ` |
| Italic | `ẞ` |
| Bold Italic | `ẞ` |

## v0.30

### CrossPoint Reader builds

Releases now include `Libron_CrossPoint.zip` for CrossPoint Reader. It contains sizes 12, 14, 16 and 18, with all four styles in each `cpfont` file. The builds use the same relaxed line spacing as the CrossPoint fonts in my eBook Fonts repository.

### Capital sharp S

Replaced the `SS` placeholder at U+1E9E with a capital sharp S outline in all four styles. Updated its small caps form and added a `smcp` substitution from lowercase `ß`. The design is preliminary and may change in a later release.

### Polish typography

Added steeper Polish acute accents for `ć ń ó ś ź`, their capitals, and their small caps in all four styles. These forms use the OpenType `locl` feature when the text is tagged as Polish. Readers that do not apply language-specific forms use the default accents.

Each style has 17 new alternate glyphs: 15 letters and two combining marks. Unicode character coverage is unchanged.

Strengthened the ogoneks, reshaped `Ą`, and corrected the attachment of `ę`. The ogonek on italic and bold italic `ę` also moved 70 units left. Adjusted the default acute positions on `ć ń ó ź` in all four styles.

### Adjusted outlines

Updated accented capitals, `Æ Ł Œ`, and their small caps to match the current base letters. Corrected the cedilla placement on `Ḩ ḩ`.

| Weight | Glyphs |
|---|---|
| All four styles | `² Æ ó Ą ć Ę ę Ł ń Œ Ţ ź Ȩ Ḩ ḩ Ḷ Ḻ Ṣ Ṭ Ṯ Ẓ Ẕ` |

The corresponding capital small caps and the currency forms `£ ₣ ₤ ₺` were also updated.

### Updated kerning

| Weight | Added | Retuned |
|---|---|---|
| Regular | — | `f→i k→a` |
| Bold | `T→h T→k t→k` | `k→a` |

Regular `fi` now overlaps when ligatures are disabled. Bold `Th`, `Tk`, and `tk` now match regular. Regular and bold `ka` now share a value between their previous settings. The accented equivalents follow the same adjustments, and the new Polish alternates retain the kerning of their default forms.

Reset 14 Regular kern pairs to zero: `AX Ax CJ Cv Cy Kx gX gx kx rr sh zv zw zy`. These changes reduce inconsistent pixel spacing and occasional contacts at small reading sizes, including with slight ink expansion. Outlines and sidebearings are unchanged.

### Updated spacing

Restored equal widths for tabular figures and currency symbols that had drifted after outline edits. Corrected spacing on several accented capitals and their small caps.

| Weight | Glyphs |
|---|---|
| Regular | `2 4 Ę Ţ ƒ Ȩ Ḷ Ḻ Ṭ Ṯ` |
| Bold | `Ę ƒ Ȩ Ḷ Ḻ` |
| Italic | `7 ƒ ₽` |
| Bold Italic | `7 ƒ ₽` |

## v0.25

### Small caps

Libron now has small caps in all four styles, through the `smcp` and `c2sc` features. They are derived from the capitals: scaled to a little above the x-height, thickened to match the lowercase stems, spaced more openly, and kerned from the capitals' own pairs.

**Note**: KOReader, Calibre and browsers use these native small caps correctly. Kobo's built-in reader ignores the `smcp` and `c2sc` font features and shrinks the capitals with its native renderer. Use [NickelTypeFix](https://github.com/nicoverbruggen/NickelTypeFix) to get native small caps working.

## v0.24

Libron now supports [CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader). The converted `cpfont` files are built and published in [ebook-fonts](https://github.com/nicoverbruggen/ebook-fonts), at 12, 14, 16 and 18 point sizes, with all four styles.

### Fixed accent placement

| Weight | Glyphs |
|---|---|
| Regular | `ù ú û ü ũ ū ŭ ů ű ȕ ȗ ụ ủ` |

The accents on these sat too far to the right, over the right stem of the `u` instead of over the middle of the letter. They are now back on the `u` anchor, which is where the other weights already placed them.

As part of this release, v0.10 of [kobofix.py](https://github.com/nicoverbruggen/kobo-font-fix) is now being used to build the `KF` variant of Libron.

## v0.23

As part of this release, v0.9.2 of [kobofix.py](https://github.com/nicoverbruggen/kobo-font-fix) is now being used to build the `KF` variant of Libron.

## v0.22

### Adjusted outlines

| Weight | Glyphs |
|---|---|
| Regular | `S i j s` |
| Bold | `5 C S Z c i j n r` |
| Italic | `5` |

## v0.21

### Adjusted outlines

| Weight | Glyphs |
|---|---|
| Regular | `C E F G K L M N V W Z b c d h i k l m n p r s u v w` |

### Updated kerning

| Weight | Added | Removed | Retuned |
|---|---|---|---|
| Regular | `a→l` | — | — |

### Updated spacing

| Weight | Glyphs |
|---|---|
| Regular | `c` |

## v0.20

### Adjusted outlines

| Weight | Glyphs |
|---|---|
| Regular | `A E F H L a b d g h i j q s t u y z` |
| Bold | `A E F L g q t u y z` |
| Italic | `A E F L` |
| Bold Italic | `A E F L` |

### Updated kerning

| Weight | Added | Removed | Retuned |
|---|---|---|---|
| Regular | `d→c d→e d→o r→i t→h t→k` | `e→s` | `J→a d→v` |
| Italic | — | — | `F→r` |
| Bold Italic | — | — | `F→r` |

### Updated spacing

| Weight | Glyphs |
|---|---|
| Regular | `E F L a d k` |
| Bold | `E F L` |

As part of this release, v0.9.1 of [kobofix.py](https://github.com/nicoverbruggen/kobo-font-fix) is now being used to build the `KF` variant of Libron.

## v0.11

Updated to v0.8 of [kobofix.py](https://github.com/nicoverbruggen/kobo-font-fix) with improved hinting.

## v0.10

Initial public release as the successor to [Readerly](https://github.com/nicoverbruggen/readerly).
