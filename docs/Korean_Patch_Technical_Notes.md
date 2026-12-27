# Korean Patch Technical Notes

The Korean patch for the PS1 version of *Snatcher* (SLPS-00154) is built with pepa's English patch tools, [snatcher-translated](https://github.com/pepasjc/snatcher-translated) (MIT). This document covers how the Korean version differs from pepa's English patch:

- what had to change for Korean
- bugs that were fixed
- what was added

Each item gives its purpose and how it is implemented.

- **Translation:** The Korean text is not translated from pepa's English. It was translated directly from the Japanese script and the Japanese voice audio. Only the tools are pepa's.
- **Release images:** There are two.
  - Subtitle version: the original voices with Korean subtitles
  - Dub version: the subtitle version with the prologue and epilogue narration replaced by Korean voice
  - Both are uncensored.
- **Companion document:** [Voice subtitle speaker corrections](Speaker_Corrections.md)
- **Units:** A CD sector is 1/150 of a second. 10 video frames = 25 sectors.

---

## 1. Text display

### 1.1 Hangul font

- **pepa:** Each 12×12 1-bit glyph slot in the executable holds a pair of two English letters.
- **Korean version:**
  - Each Hangul syllable takes one slot (full width).
  - Latin letters and digits stay as two letters per slot (half width), as in pepa's patch.
  - The glyph slots cannot hold all 11,172 Hangul syllables. At build time, only the syllables actually used in dialogue, subtitles, name plates, long strings and the keypad are registered.
- **Fonts:**
  - Hangul: LimgulMono12
  - Latin and digits: MaruMinya12
  - Red disclaimer screen: MGalmuri15
  - The period, comma, ellipsis and `: ;` were redrawn as 2×2 dots.
- **Note:** The glyph slot layout changes with every build. A save state made with a different build shows garbled text. Memory card saves are not affected.

### 1.2 Half-width spaces and line wrapping

- **Purpose:** Korean puts a space between words. Full-width spaces would fill an 18-cell line too quickly.
- **Implementation:**
  - New codes were added for a half-width space and a half-width backstep.
  - `render_text` (0x800367D8), which draws text, was changed to count these codes in half cells.
  - Line breaks are placed at build time: the width is measured in half cells, and the break mark `￥` is inserted between words in advance.
  - The engine's runtime word-wrap hook counts the half-width codes as zero cells. Otherwise it would break lines that already fit.
  - The string width check was also changed to count in half cells. Counting the English way, a half-width space counts as a full cell and raises false warnings.
- **Gaudi terminal:** The terminal screen (window mode 7) is 14 cells wide. Terminal lines are wrapped at 14 cells and all other lines at 18.

### 1.3 Latin text at the start of a subtitle line

- **Symptom:** When the second line of a subtitle next to a face (12 cells per line) began with Latin text, as in "GPS와", the Latin letters came out as full-width characters. "46XY" and "46XX" had the same problem.
- **Cause:** The Latin letter pairs were built only from the whole sentence before it was split into lines. The pair "GP" that the line needed did not exist; only " G" and "PS" did. A pair missing from the table was printed as full-width characters instead.
- **Fix:**
  - Latin pairs are registered separately for every line as the subtitle is actually split.
  - Existing glyph slots keep their positions.
  - The build warns if any pair is still missing.

### 1.4 Text outline and the 14-row text plate

- **Purpose:** Voice subtitles have no dialogue box background (2.1), so the text sits directly on the game image. Every character gets an outline so it stays readable over bright images.
  - No drop shadow is used.
  - The red text color is (255,110,90).
- **Problem:** The text plate is 12 rows tall. A 12-row Hangul font starts at row 0, so there was no room to draw the outline above the top row.
- **Implementation (dialogue plate 0x16, opening subtitle slot):**
  - The plate is extended to 14 rows, leaving a spare row above and below the text.
  - `render_text` normally unpacks the plate onto the stack (about 14 KB) and then uploads it to VRAM. With 14 rows this copy is skipped and the plate is uploaded straight from the original buffer, so the stack does not grow.
  - The outline work area (sp+0x570) overflows at 14 rows, so it was moved to a rotating three-row buffer (sp+0x648).
  - Four screen y values are raised by 1, so the text stays where it was.
  - Lines are shifted 1 pixel right to make room for the left outline of the first character.
- **Implementation (menu and input plate 0x17):**
  - Screens affected: the command, question and destination lists, the text input fields, and the number dial
  - Four immediate values in the executable (0x800461AC, 0x80046760, 0x8004E960, 0x80046B2C) are decreased by 1, moving the sprite up one row.
  - The highlight bar, cursor and mouse hit areas are unchanged.
  - The menu plate can be extended only when the dialogue plate is also 14 rows.
- **Rejected alternatives:**
  - Switching to a font one pixel smaller (LimgulMono11): Hangul gets smaller.
  - Moving only the image down one row: the top outline of the input fields gets cut off.

### 1.5 Gaudi person-file key links

- **Symptom:** In the Gaudi person search (B040), some result pages ended mid-sentence.
- **Cause:** pepa's key table handling moves 11 large entries to the end of the bank and relinks them. When a Korean entry had been moved out to a long string (in high RAM), the key still pointed at the truncated head left at the end of the bank.
- **Fix:** If the entry has a long string, the key points at the long string.

### 1.6 Text in images

The text in these images was redrawn in Korean:

- memo screens
- the red disclaimer screen
- the staff roll
- opening captions
- image labels
- Gibson's note

The opening movie is left as the original (section 8).

---

## 2. Voice subtitle display

### 2.1 No dialogue box

- **pepa:** During voice lines, the subtitle borrows the game's dialogue box (gold rectangular frame and translucent background) and the wait cursor (◇).
- **Korean version:** Voice subtitles show only the text, with no frame, background or wait cursor.
  - The two gold horizontal lines that frame the bottom of the screen when a face appears (the face band) are kept as in the original.
- **Purpose:** The original voice scenes show only the voice and the face, with no dialogue box. Removing the box matches the original screen. Readability comes from the outline (1.4).
- **Unchanged:**
  - Dialogue and menus where the game itself uses the box are unchanged.
  - The opening is handled separately (2.3).
- **Fixed along with it:**
  - If the menu cursor came back while a voice subtitle was still up, pepa's panel adjustment turned the box back on. The box now stays hidden in that case too.
  - When game dialogue follows a voice card, the original order is kept: the face band goes down first, then the rectangular frame comes up.

### 2.2 Vertical position of three-line subtitles

- **Symptom:** Subtitles next to a face start below the name plate line (y 173). Next to a face, the name plate line is empty, so three-line subtitles looked pushed to the bottom of the area.
- **Fix:** Only three-line subtitles shown next to a face are raised by 6 pixels.
  - One- and two-line subtitles, subtitles with a name plate and no face, game dialogue, the opening and the ending are unchanged.

### 2.3 Opening subtitle position

- **Symptom:** The dark band in the opening has a fixed height of three lines. pepa places each card directly under the image, so one- and two-line cards left the bottom of the band empty.
- **Fix:**
  - The last line of every card is placed where the last line of a three-line card goes.
  - Each line is centered on the screen (x 128).
  - The skull diagram card (text pre-drawn in the image) is drawn at the same position.

### 2.4 Ending subtitles

Ending voice subtitles do not use the normal dialogue layout.

- The dialogue box frame, background, name plate and wait cursor are hidden.
- The text is placed in the letterbox below the image (y 213 / 227 / 241, 14-pixel line spacing), and each line is centered.
- No advance beep is played when the subtitle closes.
- The cues that use this layout are listed in 4.7.

### 2.5 Dynamite Metal's face

- **Symptom:** Metal Gear's face did not appear during the bomb conversation in B260.
- **Cause:** pepa's face table classifies face file 445 (Metal Gear wearing dynamite) as an unnamed face. It matched no speaker, so the subtitle used the faceless layout and the face was moved off screen.
- **Fix:** File 445 is classified as Metal Gear.
  - This conversation loads only face 445 (confirmed from a save state).

### 2.6 When a voice subtitle closes

- In pepa's patch, the engine's advance beep plays when a voice subtitle closes. The Korean version does not play it for voice subtitles.
  - Beeps in game dialogue (button advance, page advance, auto-close) are unchanged.
- When the face band starts to open or close, the voice subtitle text on screen at that moment is cleared, so text is not left on top of the moving band.
  - When the band opens, a subtitle that has not yet been shown for its minimum reading time stays.

### 2.7 Face and menu overlapping

- **Symptom:** Some lines open the command menu right after the voice. When the menu cursor came back, pepa treated the subtitle as finished and moved the text to the default position (x 14). The text and name plate then overlapped the face.
- **Fix:**
  - A voice subtitle drawn next to a face is still treated as a subtitle after the menu opens.
  - The text is cleared as soon as the face starts to slide out.
  - There are two routines that close the face band. Flashback scenes and some others close it with a different routine (0x80048EAC). The same rule is applied to both.

---

## 3. Engine behavior fixes

### 3.1 In-game clock (ending hang)

- **Symptom:** In the ending (B260), the game hung after a voice line instead of moving on.
- **Cause:**
  - While Korean subtitles were being drawn, the game loop fell behind by one frame for each subtitle card.
  - When the voice ended, the playback clock `ctx+0x1B20` was slightly short of the script's target `ctx+0x1B24` (7246 / 7260).
  - The script task waiting for the target (0x8004AAE0) never finished.
- **Fix:** The subtitle code checks every frame. If all of the following hold, it sets the clock to the target:
  - the script is waiting for the target
  - the clock is below the target by 120 frames (2 seconds) or less
  - the CD is neither playing nor seeking
  - The executable is not changed; this is done entirely inside the subtitle code.
- **Verified:**
  - From the hung state (7246/7260), the task completed.
  - At the boundary, a gap of 121 is left alone and a gap of 120 is corrected.
  - Nothing changes while the CD is playing or seeking.

### 3.2 Last-line subtitles being redrawn

- **pepa's behavior:** A subtitle marked as the last line of a conversation (`last`) closes on the first frame the CD position leaves its range.
- **Symptom:** In DuckStation, the position is sometimes lost for about 6 frames right after a cue starts. The subtitle then moved over the face and was drawn again from the start.
- **Fix:**
  - A lost position is ignored for a last-line subtitle that has been up for less than 30 frames.
  - While waiting to close, the subtitle keeps its layout next to the face.

### 3.3 Wrong subtitle appearing when the recording changes

- **Cause:** The game switches the CD filter to the next recording first and seeks afterwards. In between, the CD position stays on the last sector of the old recording.
- **Symptom:** In B230, that position happened to fall inside another cue (`B230_a_06d`). The Chief's line appeared before Metal Gear's first line.
- **Fix:**
  - This is not applied to every cue. Only marked cues are held back after a recording change until the CD position moves.
  - Currently, the only marked cue is `B230_a_06d`.

### 3.4 Opening images being erased

- **Cause:** Part of the opening images (the bottom of the skull's red background, the mold and germ pictures in the briefing) share the VRAM area of the subtitle text plate (384,384). Clearing or redrawing a subtitle filled this area with zero and erased the images.
- **Fix:**
  - Clearing a subtitle no longer fills the area.
  - The opening subtitle plate was moved to a VRAM slot that no image uses.

---

## 4. Voice subtitle data

pepa's voice subtitle data is kept as is. A separate override set rewrites only the cues that change. There are 612 overrides.

| Override | Count |
|---|---|
| Start/end position | 314 start, 295 end |
| Speaker | 111 ([list](Speaker_Corrections.md)) |
| Close dialogue box at end | 30 |
| Ending layout | 31 |
| Merge two cues into one | by skipping the second cue (4.3) |
| Split one cue into two | 18 |
| Cue copied from another scene | 5 |
| New subtitle | 4 |
| Recording-change guard | 1 (3.3) |

### 4.1 Start and end positions

- **Cause:** pepa's cues are butted against each other. Of 990 neighboring cue pairs within the same recording, 817 (83%) have "end of first = start of next". The pause between lines therefore goes into the start of the next line.
- **Symptoms:**
  - The subtitle appears before the voice.
  - If a face slides in or out during that pause, the subtitle is drawn with the wrong layout.
- **Fix:** Start and end points were matched to the actual voice by viewing and listening to the Japanese audio waveform. The end of one cue and the start of the next are usually moved together.
- **Result (compared with pepa's values):**

| | Cues changed | Later | Earlier | Median later | Median earlier | Max |
|---|---|---|---|---|---|---|
| Start | 295 | 161 | 131 | 1.06 s | 0.49 s | 5.51 s later, 3.53 s earlier |
| End | 289 | 160 | 129 | | | 6.25 s earlier |

- There are 262 boundaries where the end of one cue and the start of another cue in the same recording were set to the same value.

**B240 `m_28` → `m_30`: deliberately delayed**

- **Symptom:** During Mika's line (`m_28`), the subtitle code hides Gillian's face off screen. On Gillian's line (`m_30`) it brings the face back, but the original script closes the face band right as `m_30` starts. The hidden face and the dialogue box briefly reappeared and slid down, and the subtitle overlapped the band.
- **Fix:** The start of `m_30` (and the end of `m_28`) was moved from 138583 to 138673, 90 sectors (0.6 s) later.
  - The subtitle now appears after the band has fully closed, so the face is never brought back.
- **Trade-off:** On this line the subtitle appears after the voice starts. Unlike the original, the band slides down without the face.
- **Rejected alternative:** Code that skips bringing a hidden face back when the band is about to close. In the actual game the subtitle position was still off, and the code could affect other scenes, so it was removed.

### 4.2 Closing the dialogue box at the end

- **pepa's behavior:** pepa's `last` marks the last line of a conversation. A subtitle without it stays on screen after its range ends, until the next subtitle starts.
- **Korean version:**
  - The flag is turned on for cues whose subtitle stayed into the next scene after the voice ended.
  - It is turned off on cues that are followed by more subtitles. Example: `B0D0_1053` is followed by the copied cue `B0D0_1054` (4.5).
- For the close flag where two cues are merged, see 4.3.

**All cues whose close flag was changed**

| Cue | Change | pepa English |
|---|---|---|
| `B010_029` | on | Go on, hold it. |
| `B010_f5_0b` | on | Hey, Metal Gear! |
| `B020_038a` | on | Wh-what's this?! |
| `B060_012` | off (on in pepa) | Thank you for calling Joy Division, |
| `B070_012` | off (on in pepa) | Thank you for calling Joy Division, |
| `B0C0_023` | off (on in pepa) | Thank you. Goodbye. |
| `B0D0_1053` | off (on in pepa) | As she said, you make your own future. |
| `B0D0_1054` | on | Ugh, so where's this stand supposed to be, anyway? |
| `B0E0_000` | off (on in pepa) | Thank you for shopping with us. |
| `B130_r_13f` | on | So they've secured a hospital to maintain it. |
| `B130_r_22` | on | Finding out is your job. |
| `B140_replay_01bh` | on | It appears that this discovery was what got Gibson killed |
| `B140_replay_01bi` | on | by the Snatchers. |
| `B140_replay_01br` | on | Gibson must have uncovered this using |
| `B1D0_c5f79_0` | on | You really fooled me, playing two parts like that. |
| `B200_r_16b` | on | thanks to a new collaborator. |
| `B200_r_27b` | on | Surely you've heard that a JUNKER will attend as a special … |
| `B200_r_57b` | on | A leg wound is fatal for a bounty hunter. |
| `B240_c9f36` | on | The old man. Harry was our son. |
| `B260_c12f14b` | on | And everything fell apart. |
| `B260_c12f22` | on | It was all because of you, Jamie. Your beauty. |
| `B260_c13f8d` | on | You would sleep forever, Gillian. |
| `B260_c13f9b` | on | and records into the shelter. |
| `B260_c14f19` | on | Look at this. |
| `B260_c14f8` | on | Through them, I simply reveal what lies within us. |
| `B260_e_07` | on | Let's live together when I get back, Jamie. |
| `B260_f23_0` | on | Get this runt out of here! |
| `B260_f25_0` | on | Metal! |
| `B260_f2_0b` | on | My will alone shall decide humanity's future. |
| `B260_f51_0` | on | Hurry! Three minutes! |


### 4.3 Merging two cues into one

- **Intent:** Show a line that pepa split into two cues as a single subtitle.
- **Method:** Skip the second cue. The first cue's subtitle then stays on screen through the second cue's slot, so the two cues become one.

### 4.4 Splitting one cue into two

- **Purpose:** Where pepa grouped lines into one cue with a long pause or a change of speaker inside it, the subtitle has to be split as well.
- **Method:** The cue is split at a sector between the two lines, and the second part becomes a new cue named `original-name~2`.
- When two voices run together in one recording with no gap to split at, the speaker is left empty and the speaker names are written in the text, as in `(메탈기어) …` ("(Metal Gear) …").

| New piece | Original cue | Piece start (sector) | Piece speaker | pepa English of original cue |
|---|---|---|---|---|
| `B080_1_08~2` | `B080_1_08` | 90827 | same as original | Jean... I'm sorry, lad. It wasn't your fault. |
| `B140_f3_12~2` | `B140_f3_12` | 149129 | same as original | Thank you, Metal Gear. Now the real work begins. |
| `B200_c_01~2` | `B200_c_01` | 66909 | Chin | It's them! Snatchers! Get them! |
| `B200_r_00~2` | `B200_r_00` | 78091 | Randam | My arm! My Blaster! My leg's been hit! |
| `B200_r_02~2` | `B200_r_02` | 79387 | same as original | Who's there? Chin! Chin Shu Ho, you bastard! |
| `B200_r_55~2` | `B200_r_55` | 119762 | same as original | You'll blow yourself up before you let them snatch you? |
| `B200_r_60c~2` | `B200_r_60c` | 123831 | Gillian | I've always held on to things. December's late for firework… |
| `B200_r_60c~3` | `B200_r_60c` | 124530 | same as original | I've always held on to things. December's late for firework… |
| `B230_h_32~2` | `B230_h_32` | 98209 | (none) | That sounds good. You, Jean and me. Metal, it's all right. |
| `B240_m_03~2` | `B240_m_03` | 130540 | same as original | I know! And a good one! |
| `B260_c12f10~2` | `B260_c12f10` | 28273 | same as original | Your beauty captivated me, Jamie. Your smile filled my hear… |
| `B260_c12f19~2` | `B260_c12f19` | 42978 | same as original | Far from home, Jamie quickly grew close to Gillian, |
| `B260_c14f13~2` | `B260_c14f13` | 20146 | same as original | Remove all doubt, and Snatchers can be their gods. |
| `B260_e_04~2` | `B260_e_04` | 75593 | same as original | And going to the Kremlin might bring my memory back. |
| `B260_e_05~2` | `B260_e_05` | 76115 | same as original | Then I could love you even more than I do now. |
| `B260_e_06~2` | `B260_e_06` | 76753 | same as original | Wait for me. I'll destroy the factory beneath the Kremlin. |
| `B260_e_09~2` | `B260_e_09` | 81526 | same as original | Harry and I will be waiting for you. |
| `B260_e_19~2` | `B260_e_19` | 86703 | same as original | Yes, it's me. They had no proper frame, so this body's temp… |


### 4.5 Cues copied from another scene

Where a voice that pepa subtitled in only one scene also plays in another scene, the cue was copied there.

- `B180_006`–`007b`: the videophone's "number not in service" announcement.
  - pepa's subtitles exist only in B060 and B070.
  - The same announcement also plays when calling from B180.
- `B0D0_1054`: In B0D0, a voice line from Gillian follows Metal Gear's "you make your own future" line, but it had no subtitle.
  - pepa's `B0E0_103` subtitles the same voice, so it was copied.
  - pepa's English text does not match what this voice actually says.

| New cue | Scene | Copied pepa cue | pepa English |
|---|---|---|---|
| `B180_006` | B180 | `B060_006` | That number is not in service at this time. |
| `B180_006b` | B180 | `B060_006b` | Please check the number and dial again. |
| `B180_007` | B180 | `B060_007` | The number you have dialed is not in service. |
| `B180_007b` | B180 | `B060_007b` | Please check the number and try again. |
| `B0D0_1054` | B0D0 | `B0E0_103` | Ugh, so where's this stand supposed to be, anyway? |


### 4.6 New subtitles

New cues were created for four Metal Gear voice lines in B0E0 that pepa did not subtitle. The voice location (XA file, channel, sector range) is given directly.

| New cue | Scene | Voice (XA file / channel) | Range (sectors) | Speaker |
|---|---|---|---|---|
| `B0E0_f54_0` | B0E0 | 54 / 1 | 30841–32185 (9.0 s) | Metal Gear |
| `B0E0_f56_0` | B0E0 | 56 / 1 | 32985–33689 (4.7 s) | Metal Gear |
| `B0E0_f58_0` | B0E0 | 58 / 1 | 33993–34329 (2.2 s) | Metal Gear |
| `B0E0_f60_0` | B0E0 | 60 / 1 | 34713–35849 (7.6 s) | Metal Gear |


### 4.7 Cues using the ending layout

These cues use the layout in 2.4. Split pieces follow the layout of their original cue.

`B260_e_01`, `B260_e_02`, `B260_e_03`, `B260_e_04`, `B260_e_04~2`, `B260_e_05`, `B260_e_06`, `B260_e_06~2`, `B260_e_07`, `B260_e_08`, `B260_e_09`, `B260_e_09~2`, `B260_e_10`, `B260_e_11`, `B260_e_12`, `B260_e_13`, `B260_e_14`, `B260_e_15`, `B260_e_16`, `B260_e_17`, `B260_e_18`, `B260_e_19`, `B260_e_19b`, `B260_e_19~2`, `B260_e_22`, `B260_e_23`, `B260_e_24`, `B260_e_25`, `B260_e_26`, `B260_e_27`, `B260_e_28`



### 4.8 Speakers

Speakers were corrected to match the voice actually heard in the game. The speaker decides the name plate and face layout, so a wrong speaker gives the wrong name plate or makes the face disappear.

- No speaker in pepa → named: 50
- Changed to another character: 55
- Named → no speaker: 6

The full per-cue list is in [Voice subtitle speaker corrections](Speaker_Corrections.md).

---

## 5. Hangul input for names and passwords

### 5.1 Purpose

- **pepa:** The input screens use an English keyboard, and the answers are in English.
- **Korean version:** The Japanese original takes kana input, so the Korean version takes Hangul input.
  - English answers would not match the Korean dialogue.
  - Players who don't know the English names could not use the Gaudi person search.
- **Input screens:** The whole game uses one keypad, so every input field takes Hangul.
  - Gaudi person search (B040)
  - Napoleon's password (B060, B070)
  - hospital name (B1A0)
  - chart password (B1D0)

### 5.2 Keypad

- **Layout:** Cheonjiin, the Korean mobile phone keypad. A build can also choose a Dubeolsik (standard two-set) keypad.
- **Center block:**
  - vowel keys ㅣ ㆍ ㅡ and arrows ← →
  - consonant keys ㄱ ㄴ ㄷ / ㅂ ㅅ ㅈ / ㅇ
  - Pressing a consonant key repeatedly cycles through its row (for example ㄱ → ㅋ → ㄲ).
  - The OK key is two cells wide.
- **Side blocks:** A guide showing the consonant cycles in faint text with dotted lines. The cursor moves only within the center keys. The mouse can point at the side blocks, but clicking them does nothing.
- **Original wide OK cell:** Its label was removed.
- **Bottom right:** "START → OK" is written in the same blue as the OK key. START is the game's own OK shortcut.
- **Input field text:** Characters in the input fields are outlined too. They were re-spaced at 14-pixel intervals to make room for the outline.

### 5.3 Answers and dialogue

- The answers are Korean renderings of the original kana answers.
- Wrong-answer responses are the same as in the original. Where the original accepted similar-looking kana (such as ソ and ン) as wrong answers, these were adapted to likely Hangul typos.
- The 160 Gaudi keys were adapted from the original kana keys, with person names matching the Korean spellings.
  - All hidden joke keywords from the original are included.
  - Sergio Glazer's Korean name is not found when typed without a space; the first or last name alone works. The original behaves the same way.
- Dialogue that mentions an answer must match the Korean answer. The build reports any dialogue that still contains an English answer.

### 5.4 Syllables that can be composed

- **Constraint:** The keypad can compose only syllables that exist in the font. Only syllables used in the translation are registered in the font (1.1), so typing a syllable that never appears in the translation prints separate jamo, such as "배ㄴ".
- **Extra syllables:** More syllables are added to the spare glyph slots. Candidates are limited to the 2,350 syllables of KS X 1001, in this order:
  1. likely typo syllables when entering puzzle answers
  2. likely typo syllables when entering Gaudi keys
  3. frequently used syllables (frequency from the NSMC corpus)
- **Location:** The composition code and the syllable table live in the space of `render_text`'s copy code (0x80037A00–0x8003AF00).
  - With the 14-row plate (1.4), this copy code is always skipped, so the space is free.
  - The spare glyph slots are therefore used only for jamo and extra syllables.
- **Result:** Syllable table 1,821/1,821; 270 extra syllables (puzzle answer typos 153/153, Gaudi key typos 117/146). 24 glyph slots are left free as a margin.

### 5.5 The last cell of an input field

- **Symptom:** In an 8-cell input field, after entering ㅅ in cell 7 and ㆍ in cell 8, nothing more could be typed. Six 8-character answers could not be completed.
- **Cause:** The original game code (0x8004FA44) blocks keys once the field is full, before the Hangul composition code sees them.
- **Fix:**
  - Even when the field is full, keys are passed to the composition code, and the result is accepted if it fits in the field.
  - A consonant + ㆍ state is shown with 38 glyphs drawn in a single cell.

---

## 6. Dub version

### 6.1 Why only the prologue and epilogue

- The scene clock follows the CD position of the voice stream. A Korean voice line must therefore fit inside the sectors of the Japanese line and cannot be longer.
- Within this constraint, the prologue and epilogue narration were chosen as the feasible scope.

### 6.2 Implementation

- **Separation:** The Japanese voice is recorded together with background sound. demucs separates the voice.
- **Mixing:**
  - Only within each line's range, the Japanese voice is subtracted from the original sound and the Korean voice is added.
  - Ranges without dialogue keep the original sectors.
- **Sectors:** The number and position of sectors do not change, so subtitles and screen timing are the same as in the subtitle version. Only the changed sectors are re-encoded to XA.
- **Overlong lines:** A Korean line longer than its slot is not sped up, because that would change the pitch. The overflow is cut off, so lines are shortened to fit when they are made.
- **Subtitles:** The dub version keeps the subtitles.
- **Closing narration of the epilogue:** The game prints this part (about 14 seconds) itself in green text, so pepa has no subtitle for it. The dub version adds a Korean narration text for this range.

### 6.3 Voices

- The Korean voices were made with the ElevenLabs free plan.
- The original voice actors' voices were not used.
- A local TTS (Qwen3-TTS) was also tried but not used, because its Korean intonation sounded unnatural.

---

## 7. Images

- **Uncensored:** pepa's uncensor restoration is used. It restores the graying of the corpses in the factory ruins and the mosaic over the maggots in the hospital to the original images left on the disc.
  - Following the principle of carrying over the original's content without toning it down, only the uncensored version is released.
- **Lisa locker room image:**
  - pepa offers the Saturn version's image as an option, which needs a Saturn disc to build.
  - The Korean version uses the PC Engine version's image. The build converts it to the game's image format (192×128, 256 colors) and stores it in `CXF_B080`.

---

## 8. Left unchanged

**Principle:** Do not damage the original. Behavior that the Japanese original also has is not changed unless it is critical.

| What | Why |
|---|---|
| Dialogue box stays after the B140 `01bh` voice | The Japanese original does the same |
| Face band and dialogue box come up in the middle of the B230 `h_07` voice | The Japanese original does the same. From that point the rest of this line's subtitle is hidden behind the box |
| Videophone dial table, `ハズレ`, `数☆` | Data the engine compares input against. Changing it breaks the phone calls |
| Opening movie | Left as the original |
| Gaudi's hidden joke keywords | Hidden content of the original |

- **Boot info card:** pepa shows a patch information card image when the game starts. The Korean version leaves it out because it does not look good. Credits and version information are in the README.

---

## 9. Distribution

- **Format:** Two xdelta3 patches (subtitle version, dub version) against the original disc image.
- **Original:** redump dump, 573,702,192 bytes, SHA1 `e6cd330feb594b3951089da866db1a400f0173f6`
- **Finding the original:** The apply script finds the original by size and SHA1 regardless of the file name, and also checks the SHA1 of the result.
- **No original data inside:** When the beginnings of two files are identical, xdelta3 does not index the source side and stores original sectors inside the patch as is. This was corrected so that the patches contain no original sectors.
- **Result hashes:** `docs/해시.md`

---

## 10. Known limitations

- **Input:** Syllables not in the font are entered as separate jamo (5.4).
- **Last cell:** In the last cell of an input field, about 41 syllables built by cycling a double final consonant, such as 않·많·닮·삶, cannot be completed. No answer contains such a syllable.
- **Save states:** Loading a save state from a different build gives garbled text (1.1).
- **Faces:** Lines whose speaker was corrected may show a face that the original did not.
- **`B240_m_30`:** The subtitle appears after the voice starts (4.1).
- **Tested on:** the DuckStation emulator. Not tested on real PS1 hardware.

---

## 11. Credits and licenses

- **Tools:** pepa's [snatcher-translated](https://github.com/pepasjc/snatcher-translated), MIT License
- **Fonts:** LimgulMono12, MaruMinya (x12y12pxMaruMinyaHangul), MGalmuri15. Each license is in `LICENSES/`.
- **Syllable frequency:** [NSMC](https://github.com/e9t/nsmc) (CC0)
- **Dub voices:** ElevenLabs free plan
- Snatcher © Konami
