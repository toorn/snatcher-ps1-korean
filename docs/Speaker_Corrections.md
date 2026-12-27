# Voice Subtitle Speaker Corrections

This list accompanies the "Voice subtitle data" section of the [Korean Patch Technical Notes](Korean_Patch_Technical_Notes.md). It lists all 111 voice subtitle cues whose speaker in the Korean version differs from pepa's data.

- **Baseline:** voice subtitle data in pepa's repository at commit `ea70e9b` (2026-11-13)
- **Basis for the speaker:** the Japanese voice actually heard in the game
- **What the speaker controls:** the subtitle's name plate and face layout follow the speaker.
  - With a wrong speaker, another character's name plate is attached, or the subtitle waits for a face that is not on screen and uses the faceless layout.
  - With no speaker, the subtitle uses the full 18-cell width with no name plate. In scenes with the next-to-face layout, any face on screen is also cleared.
- **How to read the tables**
  - "Cue" is pepa's cue name. Names ending in `~2` are the second piece of a cue that the Korean version split in two.
  - "pepa English" is pepa's English subtitle, included to help find the line. Some lines do not match the actual voice.
- **Note:** Correcting a speaker may show a face on a line where the original showed none.

## 1. Summary

| Change | Count |
|---|---|
| No speaker in pepa → named | 50 (B140 report scene 47, B010 3) |
| Changed to another character | 55 |
| Named → no speaker | 6 |

In addition, four new subtitles were created for voices that pepa did not subtitle (B0E0, speaker Metal Gear). See section 4.6 of the technical notes.

**B140 report scene**

- In pepa's data, the speaker is empty for 47 lines of the report scene (the replay on XA 18 channel 6 and the f3 recording).
- As a result, the face shown in the original disappeared, and the subtitles used the full width.
- The same recording is also used in B080, where pepa's speakers are Metal Gear for 25 lines and the Chief for 1.
- The Korean version sets these lines in B140 to the Chief. `B140_f3_00t` is Gillian's question, so it is Gillian.

## 2. B140 report scene

| Cue | pepa speaker | Corrected speaker | pepa English (for finding the line) |
|---|---|---|---|
| `B140_f3_00` | (none) | Chief | Dancer Isabella Velvet's account was used |
| `B140_f3_00b` | (none) | Chief | to make a composite of the man Gibson had been … |
| `B140_f3_00c` | (none) | Chief | HQ's main computer, Gaudi, checked the composit… |
| `B140_f3_00d` | (none) | Chief | Two men matched and became suspects: |
| `B140_f3_00e` | (none) | Chief | Ivan Rodriguez and Freddy Nielsen. Ivan was cle… |
| `B140_f3_00f` | (none) | Chief | Despite his tan, there was no malignant melanom… |
| `B140_f3_00g` | (none) | Chief | His Liquid Sky case was handed over |
| `B140_f3_00h` | (none) | Chief | to the Narcotics Enforcement Special Investigat… |
| `B140_f3_00i` | (none) | Chief | A search of Freddy Nielsen's home |
| `B140_f3_00j` | (none) | Chief | found large amounts of sunscreen. |
| `B140_f3_00k` | (none) | Chief | His wife, Lisa Nielsen, was exposed as a Snatch… |
| `B140_f3_00l` | (none) | Chief | The skin cells found |
| `B140_f3_00m` | (none) | Chief | under Gibson's nails were identified as Lisa's. |
| `B140_f3_00n` | (none) | Chief | Freddy Nielsen was also exposed as a Snatcher a… |
| `B140_f3_00o` | (none) | Chief | The hair in Gibson's hand was identified as Fre… |
| `B140_f3_00p` | (none) | Chief | So Lisa and Freddy were the two Snatchers who k… |
| `B140_f3_00q` | (none) | Chief | What of Randam Hajile, the bounty hunter who sa… |
| `B140_f3_00r` | (none) | Chief | All the data on his bounty hunter |
| `B140_f3_00s` | (none) | Chief | registration turned out to be false. None of it… |
| `B140_f3_00t` | (none) | Gillian | What about the account for his bounty payments? |
| `B140_f3_00u` | (none) | Chief | It's a shared bounty account. The money was mov… |
| `B140_f3_00v` | (none) | Chief | There's no lead there. |
| `B140_replay_01b` | (none) | Chief | After Gibson contacted you, |
| `B140_replay_01bb` | (none) | Chief | you went straight to the Factory ruins in M Dis… |
| `B140_replay_01bc` | (none) | Chief | Someone had murdered Gibson inside the Factory … |
| `B140_replay_01bd` | (none) | Chief | Hair and skin tissue found on his body indicated |
| `B140_replay_01be` | (none) | Chief | that two Snatchers, a man and a woman, were res… |
| `B140_replay_01bf` | (none) | Chief | Meanwhile, a floppy disk containing Gibson's |
| `B140_replay_01bg` | (none) | Chief | research revealed a major weakness of the Snatc… |
| `B140_replay_01bh` | (none) | Chief | It appears that this discovery was what got Gib… |
| `B140_replay_01bi` | (none) | Chief | by the Snatchers. |
| `B140_replay_01bj` | (none) | Chief | Their weakness lies in the differences between … |
| `B140_replay_01bk` | (none) | Chief | Their artificial skin is sensitive to ultraviol… |
| `B140_replay_01bl` | (none) | Chief | Long exposure causes cancer resembling malignan… |
| `B140_replay_01bm` | (none) | Chief | This limits where and when they can act. |
| `B140_replay_01bn` | (none) | Chief | Only at night, in midwinter when daylight hours… |
| `B140_replay_01bo` | (none) | Chief | Their artificial skin takes at least six months… |
| `B140_replay_01bp` | (none) | Chief | They are vulnerable during those six months. |
| `B140_replay_01bq` | (none) | Chief | They must avoid ultraviolet light throughout th… |
| `B140_replay_01br` | (none) | Chief | Gibson must have uncovered this using |
| `B140_replay_01bs` | (none) | Chief | the skills he developed as a Science Cop. |
| `B140_replay_01bt` | (none) | Chief | That's why they were using sunscreen even in mi… |
| `B140_replay_01bu` | (none) | Chief | This means they need one thing to survive. |
| `B140_replay_01bv` | (none) | Chief | A hospital equipped to treat their cancerous ar… |
| `B140_replay_01bw` | (none) | Chief | Gibson may have found the hospital maintaining … |
| `B140_replay_01bx` | (none) | Chief | To retrace Gibson's steps, whale meat found in … |
| `B140_replay_01by` | (none) | Chief | to Outer Heaven, the only restaurant that serve… |

## 3. Other scenes

| Cue | pepa speaker | Corrected speaker | pepa English (for finding the line) |
|---|---|---|---|
| `B010_fly_0` | (none) | Gillian | My first day, and already a case. |
| `B010_fly_0b` | (none) | Gillian | Gibson, an ace JUNKER, has cornered a suspected… |
| `B010_fly_0c` | (none) | Gillian | Is the man really a Snatcher? And what are Snat… |
| `B020_038a` | Gillian | Metal Gear | Wh-what's this?! |
| `B0C0_007` | Catherine | Metal Gear | Gillian! |
| `B0D0_1035` | Gillian | Harry | Really? Maybe it's my imagination. |
| `B120_000` | Lisa | Catherine | So that's what you're like? Get out! Don't come… |
| `B120_002` | Lisa | Catherine | Thank you. Goodbye. |
| `B120_c4f22` | Gillian | Napoleon | Ow! |
| `B120_f43_0` | Gillian | Metal Gear | We're outside. |
| `B130_r_18b` | Randam | Gillian | That's how it is. You're the JUNKER. |
| `B130_r_26` | Metal Gear | Gillian | He's a Snatcher hunter, all right. |
| `B130_r_26b` | Metal Gear | Gillian | There's a Snatcher in him. |
| `B190_c4f74_0` | Gillian | Metal Gear | Where is she? |
| `B1A0_c5f47_0` | Woman | Catherine | Eeek! Pervert! |
| `B1A0_c5f48_0` | Woman | Catherine | Get out of here, now! |
| `B1D0_c5f81_0` | Napoleon | Metal Gear | Bless you. |
| `B1D0_f10_0` | Gillian | Metal Gear | Benson? Could it be Chief Benson Cunningham? |
| `B1D0_f11_0` | Metal Gear | Gillian | Or our mechanic. His full name is Harry Benson. |
| `B1D0_f34_0` | Metal Gear | Gillian | Beryllium is Be. |
| `B1D0_f35_0` | Metal Gear | Gillian | Nitrogen is N. |
| `B1D0_f36_0` | Metal Gear | Gillian | Sulfur is S. |
| `B1D0_f37_0` | Metal Gear | Gillian | Oxygen is O. |
| `B1D0_f3_0` | Napoleon | Metal Gear | I can't handle winter. |
| `B1D0_f3_0b` | Napoleon | Metal Gear | Napoleon Bonaparte sent his Grand Army into Rus… |
| `B1D0_f3_0c` | Napoleon | Metal Gear | The snow forced him into a disastrous retreat. |
| `B1E0_f40_0` | Gillian | Randam | So this is Queen Hospital. |
| `B1E0_f60_0` | Gillian | Randam | And that's the Snatchers' nest. Right beneath u… |
| `B1F0_r_06` | Randam | (none) | Gillian! Gillian! Hey, Gillian! |
| `B1F0_r_28` | Gillian | Metal Gear | It's no use! |
| `B200_c7f13_0` | Metal Gear | Randam | What's truly frightening is that once covered i… |
| `B200_c7f13_0b` | Metal Gear | Randam | they're indistinguishable from humans. |
| `B200_c7f14_0` | Randam | Gillian | Human or Snatcher? Human weakness leads to mist… |
| `B200_c7f45_0` | Gillian | Randam | Who's this guy? |
| `B200_c7f46_0` | Randam | Gillian | That's the director of Queen Hospital. |
| `B200_c7f5_0` | Randam | Gillian | Now! |
| `B200_c_01` | Gillian | (none) | It's them! Snatchers! Get them! |
| `B200_c_01~2` | Gillian | Chin | second piece split from `B200_c_01` |
| `B200_f80_0` | Gillian | Randam | It looks the same, but this isn't the ground fl… |
| `B200_f84_0` | Gillian | Randam | The run-down ground floor is a decoy to hide th… |
| `B200_f84_1` | Gillian | Randam | They made it look abandoned, |
| `B200_f84_1b` | Gillian | Randam | while working around the clock underground. |
| `B200_r_00~2` | Gillian | Randam | second piece split from `B200_r_00` |
| `B200_r_02` | Gillian | Randam | Who's there? Chin! Chin Shu Ho, you bastard! |
| `B200_r_55` | Gillian | Randam | You'll blow yourself up before you let them sna… |
| `B200_r_60c~2` | Randam | Gillian | second piece split from `B200_r_60c` |
| `B220_c8f2` | Metal Gear | Gillian | Snatchers! |
| `B220_c8f3` | Gillian | (none) | Get them! |
| `B230_f42` | Mika | Gillian | Gillian! |
| `B230_h_16` | Harry | Metal Gear | Gillian. |
| `B230_h_32~2` | Harry | (none) | second piece split from `B230_h_32` |
| `B230_h_64` | Mika | Gillian | Harry! Harry! |
| `B230_j_23` | Madnar | (none) | Gillian. We have Dr. Lorraine. We just need her… |
| `B230_j_23b` | Madnar | (none) | At our Kremlin. Until then, behave yourself, Dr… |
| `B240_c9f10` | Gillian | Mika | Cryogenic sleep? Artificial hibernation? |
| `B240_c9f30` | Gillian | Mika | Somewhere in Siberia. |
| `B240_f84` | Gillian | Metal Gear | Or we're dead, along with everyone in the city. |
| `B240_f98` | Mika | Metal Gear | Gillian... |
| `B240_m_09` | Gillian | Metal Gear | Convince them not to drop a nuclear bomb on the… |
| `B260_c13f25` | Madnar | Gillian | After ten years, Lucifer mutated naturally. |
| `B260_c13f31` | Madnar | Gillian | But the test exposed a flaw in the artificial s… |
| `B260_c13f35` | Gillian | Jamie | Then all of it... |
| `B260_f27_0` | Madnar | Randam | What a nuisance! |
| `B260_f43_0` | Gillian | Madnar | Stop! |
