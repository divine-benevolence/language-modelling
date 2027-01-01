# CLAUDE.md: Language Modelling, the complete guide

Instructions for any assistant (or person) editing this repository. PROMPT.md is the authoring spec.

## Standing rules from the owner

1. **The last page is always the references page.** `sources.md` stays the final entry of `_config.yml` → `navigation`. It
   is generated from the `## References` table of every page and `tools/sources_extra.yml`: add the source there and run
   `python3 tools/build_sources.py`.
2. **The appearance selector is a paint-palette icon, icon only** (`#prefsOpen`). Never a label, never "Aa".
3. **Be creative and visual.** Every chapter has figures or a live lab, and ends with a summary for a ten-year-old with
   something to try (`_data/ten.yml`, printed by `_includes/ten.html`).
4. **Nothing appears out of nowhere.** The Big Picture comes first.
5. **Numbers are honest.** Computed, printed by code that ran, or cited with a date. A lab that simplifies says so.
6. **Plain words** in everything new. No hype, no emoji. No inline `style=` in Markdown.

## Build and check

```bash
bundle exec jekyll build --baseurl /language-modelling     # LC_ALL=C.UTF-8
node tools/test_labs.js                                    # lab arithmetic
node tools/test_bigpic.js                                  # the drawing, and every number in its text (bigpic.facts.js)
python3 tools/build_sources.py --check                     # sources.md matches the References tables
python3 tools/check_reader.py _site /language-modelling    # the rules above, and every internal link
```

## Layout

- The Big Picture is one word at every size, from a library to a bit and back. Text in `_data/bigpic.yml`, drawing in
  `assets/js/bigpic.js`, camera in `tour.js` and `tour.css` (shared with sibling guides; the `--t-*` colours at the end of
  `tour.css` are this guide's). The deepest point is at (0, 0), so that small things keep their precision. Sizes come from the
  published configuration of Llama 3.1 8B, the word numbers from the public o200k vocabulary.
- `assets/css/style.css`: the design ("Latent Press") with the Paper and Night themes; `themes.css`: four more themes and the
  appearance panel. Dark themes are listed together in the `:is(...)` rules of `style.css`.
- `_data/labs.yml` lists every lab. In formulas write `\\_` for an underscore between single `$`, otherwise Markdown makes
  italics out of it.
- `warmth.js` (the sepia slider) and `footbar.js` (star, bookmark, share, cite, visitor count) are the same file in every
  guide: change them everywhere at once. `_includes/seo.html` writes the preview card and citation tags.

## Step-by-step walkthroughs

- `<details class="walk" id="walk-ID" data-walk="PACK/ID"><summary>Title</summary></details>` on one line, with a blank line on both sides. It is always
  closed at first. Opened, it lists every step with its formula and variables, then runs the same steps on real tensors: each formula is
  drawn with the tensors in the places of their names, and large tensors as a stack of channels.
- `assets/js/walk.js` is the engine and explains the format at the top; `assets/css/walk.css` its look. Packs here: `walk-calib.js`, `walk-kd.js`, `walk-llmq.js`, `walk-lm.js`, `walk-net.js`, `walk-qat.js`, `walk-rl.js`, `walk-sys.js`, `walk-train.js`, `walk-vision.js`.
  Engine, style, packs and `tools/test_walks.js` are the same files in every guide: change them everywhere at once.
- `node tools/test_walks.js` runs every walkthrough with every setting. Numbers are computed in the page, never typed.

## Languages

- The chapters are written in English only. `assets/js/i18n.js` shows them in Chinese, block by block, from the generated dictionaries in
  `i18n/zh/`. It is the same file in every guide: change it everywhere at once. Never edit a dictionary by hand.
- After an edit the changed paragraph shows in English until the dictionaries are made again. How:
  `scripts/guides-i18n/README.md` in `divine-benevolence.github.io`.
- `translate="no"` on an element keeps it, and all inside it, in English.
