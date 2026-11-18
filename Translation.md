## How the translation feature works

Translation is optional and off by default. When you turn it on, the text the game prints is translated on your own device, in your browser, by a small machine-translation model. Nothing is sent to any server, and the game itself isn't changed. The translator only reads a copy of lines the game has already shown, translates them while the game is in a waiting state, and lists them in a side panel. Translated lines are cached so the same line is not translated twice (**Clear cached lines** deletes them).

It needs two zip files, both added under **Translation → Add translation zip…**:

- the **translation engine**, and
- a **language pack**, which holds the model for one pair of languages, such as Japanese to English.

As of this writing, prebuilt zips are in the repository, in the `other/translationpacks/` folder:

- `translation.engine.zip`, the engine
- `translation.ja-en.zip`, Japanese to English
- `translation.ko-en.zip`, Korean to English
- `translation.zh-Hans-en.zip`, Chinese (Simplified) to English

Add the engine and the language you want, then tick **Enable translation**.
- The repo hosted page may also offer a **Load bundled translation files** button that adds the engine and the Japanese pack for you.

The engine is fixed: the page only accepts the engine published with this project. If you need another language however you can build your own pack.

## Building your own language pack

A language pack is a zip of three model files for one language pair.

1. Open Mozilla's Firefox Translations models page: <https://mozilla.github.io/translations/firefox-models/>

2. Find the language pair you want, for example `ja-en` for Japanese to English. Clicking the pair's entry (the `ja-en` tag) shows a box that lists the three files the model is made of.

3. Download the three files. For a pair written as `<pair>` (the two language codes joined, such as `jaen`, `koen` or `zhen`) they are:
   - `model.<pair>.intgemm.alphas.bin`
   - `lex.50.50.<pair>.s2t.bin`
   - `vocab.<pair>.spm`

   Some pairs have separate vocabulary files, `srcvocab.<pair>.spm` and `trgvocab.<pair>.spm`, instead of one `vocab` file. Use whichever the model page lists.
4. If the files you downloaded end in `.zst`, decompress them first (for example with `zstd -d`, or an archiver that supports zstd) so you end up with the plain `.bin` and `.spm` files, named as above.
5. Put the three files together in one zip. They can be at the top of the zip or in a folder. Keep the file names exactly as they are: the page recognizes a language pack by those names.
6. Add the zip under **Translation → Add translation zip…**, together with the engine zip. If you have multiple language packs already loaded in the page, a selector lets you choose which model to use.

If you want a pack with a name, checksums and notes inside it, the repository has a small builder, `tools/make-translation-pack.mts`; its header explains the options. It is not needed for a working pack.

## Notice

The translation from these models is very rough. The model is small and runs entirely on your device, and it only has a line or two of context, so expect mistakes, flat or odd phrasing, and some lines it cannot handle at all. It is meant to give you a rough idea of what is on screen, not an accurate translation. If you need accuracy, consider a different translator or your own pipeline.

Also note:

- **Copy to clipboard.** Turn on **Enable copy to clipboard** under **Translation**. Tap a line in the panel to copy it, hold a line to copy a span from that point to the lastest line or hold the latest line to copy the last 50. You can paste or route the text from clipboard into whatever translator you prefer. 
- Both the game's text and the translation panel are ordinary text in the page, so browser extensions that look up or translate text on the page, such as Rikaichan and similar dictionary extensions, should work with it. If an extension needs to select text, turn on **enable text selection** under **View**
