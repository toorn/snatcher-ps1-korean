# Snatcher (PS1) Korean Patch

[한국어](README.md) | English

A Korean fan translation patch for the Japanese PlayStation release of *Snatcher* (SLPS-00154).

## pepa's tools and thanks

This patch was made with the tools from pepa's Snatcher English patch repository,
[snatcher-translated](https://github.com/pepasjc/snatcher-translated) (MIT License, [LICENSES/LICENSE-pepa-MIT.txt](LICENSES/LICENSE-pepa-MIT.txt)).
Without those tools, which rebuild the disc, add subtitles to the voices and patch the game engine, this Korean patch could not exist.
Many thanks to pepa.

## Fonts and voices

- Fonts: LimgulMono12 (Korean), MaruMinya 12 (Latin letters and digits), MGalmuri15 (red warning screen)
- Korean voices in the dub version: made with the ElevenLabs free plan

## What is different in the Korean patch

- Korean is shown full-width; Latin letters, spaces and other punctuation are half-width.
- Unlike pepa's patch, voiced-line subtitles appear without a dialogue box.
- The vertical position of 3-line dialogue has been adjusted.
- Text has an outline for readability.
- Some wrong speaker information has been corrected.
- Faces now appear in some scenes where they did not show before (including Dynamite Metal).
- The position of the ending subtitles has been changed.
- A version with some scenes dubbed in Korean is available (dub version: prologue and epilogue).
- Unlike pepa's patch, there is only an uncensored version.
- Lisa's picture uses the PC Engine version's picture.
- Text input (Gaudi's name search, Napoleon's password, the hospital name, the chart cipher) is in Hangul, as the Japanese original takes kana: the keyboard works like the Korean phone "Cheonjiin" layout: vowels are built from ㅣ ㆍ ㅡ, a consonant key cycles on repeated presses (ㄱ→ㅋ→ㄲ), and → separates two consonants from the same key. The names to type in Gaudi are listed in [docs/가우디_키워드.md](docs/가우디_키워드.md) (Korean).

The purpose and implementation of each change are described in the [Korean Patch Technical Notes](docs/Korean_Patch_Technical_Notes.md), and every corrected speaker is listed in [Voice Subtitle Speaker Corrections](docs/Speaker_Corrections.md).

## Screenshots

| Gaudi's name search | Napoleon's password |
|---|---|
| ![Cheonjiin keyboard in Gaudi's name search](docs/images/gaudi_keyboard.png) | ![Napoleon's password input](docs/images/napoleon_keyboard.png) |

<div align="center">

https://github.com/user-attachments/assets/aa92d420-cde5-4919-826d-302335f137aa

</div>

## Known issues

- When typing names and passwords, a syllable that is not in the game's font does not join into one letter; its jamo show separately (e.g. typing "밴" shows "배ㄴ"). The game's font has too few slots, so only the syllables used in the translated text and the answers (about 1,260) are included. Every answer and Gaudi keyword types correctly.

## How to patch

You need: the Japanese `Snatcher (Japan).bin` (redump BIN/CUE). Its hashes are in [docs/해시.md](docs/해시.md).

1. Download the latest `Snatcher-PS1-Korean-vXXX.zip` from [Releases](../../releases) and unzip it.
2. Put your original `.bin` in that folder (any file name works).
3. Run `apply.bat` on Windows, or `sh apply.sh` on Linux and macOS, and choose the subtitle version (1) or the dub version (2).
   It checks the hashes of the original and of the result automatically.
4. Open the `.cue` with the same name as the new `.bin` in your emulator.

You can also apply it yourself with Delta Patcher, MultiPatch or xdelta3:

```
xdelta3 -d -B 1073741824 -s "Snatcher (Japan).bin" "Snatcher (Japan) [T-Ko v1.0].xdelta" "Snatcher (Japan) [T-Ko v1.0].bin"
```

## Removing the patch

The patch does not change the original `.bin`; it makes a separate new `.bin`.
To go back, delete the new `.bin` and keep using the original.

## Terms of use

This patch is free. Do not sell it or distribute it together with a disc image.
Snatcher is (c) Konami.
