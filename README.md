# Welcome to Defold

This project was created from the "desktop" project template. This means that the settings in ["game.project"](defold://open?path=/game.project) have been changed to be suitable for a desktop game:

- The screen size is set to 1280x720
- Projection is set to Fixed Fit
- macOS and Windows icons are set
- Mouse clicks are bound to action "touch"
- A simple script in a game object is set up to receive and react to input

[Build and run](defold://project.build) to see it in action. You can of course alter these settings to fit your needs.

Check out [the documentation pages](https://defold.com/learn) for examples, tutorials, manuals and API docs.

If you run into trouble, help is available in [our forum](https://forum.defold.com).

Happy Defolding!

---

## Required languages

Use this roadmap for new game UI, tutorials, errors, consent, age checks, notifications,
shop text and purchase metadata. It describes targets, not shipped translations.
Preserve existing languages, including Armenian and Arabic where already enabled.
Do not enable a locale or advertise it in a store until its in-game UI has passed review.

| Priority | Language targets (game locale tags) |
| --- | --- |
| 1 · Required minimum | English `en`, Latin American Spanish `es-419`, Brazilian Portuguese `pt-BR`, German `de`, French `fr`, Japanese `ja`, Korean `ko`, Traditional Chinese `zh-Hant`, Russian `ru`, Turkish `tr` |
| 2 · Next | Italian `it`, Indonesian `id`, Vietnamese `vi`, Polish `pl`, Simplified Chinese `zh-Hans` |
| 2 · Check per game | Arabic `ar` requires contextual letter forms, bidirectional layout and mixed numbers. Preserve working implementations. Defer Thai `th` until stacked marks and word wrapping pass on devices. |
| 3 · Optional | Dutch `nl`, Swedish `sv`, Danish `da`, Norwegian Bokmål `nb`, Ukrainian `uk`, Armenian `hy`. Hindi `hi` needs Devanagari shaping tests and Hebrew `he` needs bidirectional tests before enabling. |

Map tags to the game's existing keys and each store's supported locales. Keep
`zh-Hant` and `zh-Hans` separate. Do not silently rename saved language keys.


### Language acceptance checks

1. Check every translated string against each font actually used, including bold,
   buttons, notices and fallback fonts. Refresh subsets after editing translations.
   Check Turkish dotted/dotless I, Polish and Vietnamese accents, and both Chinese scripts.
2. On a small Android phone and an iPhone, inspect menus, tutorial, consent, shop,
   prices and error dialogs. Test long German, Portuguese and Russian labels at
   narrow widths. Reject missing glyphs, clipped marks, split clusters and overlaps.
3. For complex scripts check the actual renderer, not only the font. Test
   `ซื้อตอนนี้` and multiline Thai, mixed RTL text with `200 / $0.99`, and
   `सिक्के खरीदें` for Hindi. Confirm reading order after wrapping. Review
   Japanese, Korean and Traditional Chinese screenshots with native speakers.
   Have consent and age-related wording reviewed separately.

Check the Defold font resources and compiled glyph ranges for this project.

