# KanjiObsession Share-Alike Datasets

This repository contains the processed, cleaned, and aggregated linguistic and stroke datasets used by the **KanjiObsession** application.

In accordance with the **Share-Alike (SA)** requirements of the Creative Commons Attribution-ShareAlike licenses (CC BY-SA 3.0 and CC BY-SA 4.0), these datasets are freely available to the public.

## Data Sources & Attribution

The datasets provided in this repository are derived from the following open-source projects:

1. **JMdict** (Japanese-Multilingual Dictionary)
   - **Copyright**: Property of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/jmdict/j_jmdict.html) (EDRDG).
   - **License**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
   - **Included Files**: `dictionary.csv`, `meanings.csv`, `part_of_speech.csv`, `field.csv`, `pos_meaning_link.csv`, `field_meaning_link.csv`.

2. **KANJIDIC2** (Kanji Dictionary Database)
   - **Copyright**: Property of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/kanjidic/kanjd2index.html) (EDRDG).
   - **License**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
   - **Included Files**: `kanji.csv`, `kanji_reading.csv`, `junction_kanji_kanji_reading.csv`.

3. **KanjiVG** (Kanji Stroke Order Data)
   - **Copyright**: Created by and © [Ulrich Apel](https://kanjivg.tagaini.net/).
   - **License**: [Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/).
   - **Included Files**: `strokes.csv`.
   - **Modifications**: The stroke paths from KanjiVG were resampled to equidistant coordinates and normalized to fit a standardized Cartesian coordinate space (`[-1, 1]` range with Cartesian orientation - origin at center, Y pointing up). The polyline curves were compressed using Ramer-Douglas-Peucker (RDP) and Catmull-Rom spline keypoint extraction to retain only the essential keypoints.

4. **Kanjium (pitch accent data)**
   - **Copyright**: Japanese pitch accent dictionary (`accents.txt`) created by [Miloš Suzuki (mifunetoshiro)](https://github.com/mifunetoshiro/kanjium).
   - **License**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
   - **Included Files**: `dictionary.csv` (pitch accent data column).
   - **Modifications**: Normalized fullwidth characters to halfwidth, stripped grammatical part-of-speech context tags in parentheses, and mapped/merged the accent patterns directly with JMdict dictionary entries by spelling and reading. The accents of the course words were checked against the sources 5 to 7 and corrected where two of them agree.

5. **UniDic** (pitch accent check)
   - **Copyright**: Copyright (c) 2011-2017, [The UniDic Consortium](https://clrd.ninjal.ac.jp/unidic/). All rights reserved.
   - **License**: BSD 3-Clause License.
   - **Use**: Accent types (`aType`) compared with the pitch accents; accents confirmed or corrected with it are in `dictionary.csv` (pitch accent data column).

6. **NAIST Japanese Dictionary** (pitch accent check, through [Open JTalk](https://open-jtalk.sourceforge.net/) and pyopenjtalk-plus)
   - **Copyright**: Copyright (c) 2009, Nara Institute of Science and Technology, Japan. All rights reserved.
   - **License**: BSD 3-Clause License.
   - **Use**: As UniDic.

7. **Wiktionary** (pitch accent check)
   - **Copyright**: [Wiktionary contributors](https://en.wiktionary.org/).
   - **License**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
   - **Use**: The accents of the Japanese pronunciation sections (`{{ja-pron}}`), with their dictionary references, compared with the pitch accents; accents confirmed or corrected with it are in `dictionary.csv` (pitch accent data column).

---


## File Formats & Schemas

All datasets are saved as plain, UTF-8 encoded CSV files using a semicolon (`;`) delimiter to prevent conflicts with English definitions containing commas.

### 1. `dictionary.csv`
Contains the base vocabulary entries, readings, and pitch accents.
- `item_id`: Unique integer matching the JMdict sequence number (`ent_seq`).
- `word`: The written form of the word (Kanji, Hiragana, or Katakana).
- `reading`: The kana reading of the word.
- `pitch_accent`: Binary pitch accent representation or pattern.

### 2. `meanings.csv`
Contains the English definitions for dictionary entries.
- `item_id`: Reference to the dictionary entry.
- `meaning_id`: Incrementing identifier for the meaning index within this entry.
- `meaning`: The English definition text.

### 3. `strokes.csv`
Contains the resampled stroke keypoint coordinates.
- `kanji`: The Japanese character (Kanji, Hiragana, or Katakana).
- `stroke_num`: 1-based stroke index (e.g. 1st stroke, 2nd stroke...).
- `x_coords`: Comma-separated list of floating-point X-coordinates of keypoints (in Cartesian space `[-1, 1]`).
- `y_coords`: Comma-separated list of floating-point Y-coordinates of keypoints (in Cartesian space `[-1, 1]`).

### 4. `kanji.csv`
Linguistic properties of individual Kanji characters.
- `item_id`: Stable generated unique ID for the character.
- `literal`: The single Kanji character.
- `predecessors`: Comma-separated list of character literals that serve as components/predecessors for this Kanji.
- `stroke_count`: Total number of strokes.
- `freq`: Frequency ranking in Japanese newspapers.
- `grade`: School grade level.
- `jlpt`: JLPT proficiency level.
- `meaning`: Core English meaning summary.

### 5. `kanji_reading.csv`
Kanji reading conventions.
- `reading_id`: Unique reading identifier.
- `reading`: The kana representation of the reading (Katakana for On-yomi, Hiragana for Kun-yomi).
- `spoken_as`: The phonological pronunciation.
- `on_yomi`: `1` if On-yomi (Chinese-derived), `0` otherwise.
- `is_nanori`: `1` if name-reading (Nanori), `0` otherwise.
- `is_rendaku`: `1` if sequential voicing (Rendaku) is applied, `0` otherwise.
- `is_gemination`: `1` if gemination (Sokuon) occurs, `0` otherwise.
- `is_handakuonka`: `1` if p-sound conversion (Handakuon) occurs, `0` otherwise.

### 6. `junction_kanji_kanji_reading.csv`
Links Kanji characters to their valid readings.
- `id`: Junction identifier.
- `item_id`: Reference to the Kanji character `item_id`.
- `reading_id`: Reference to the reading `reading_id`.
- `count`: Usage count in high-frequency vocabulary.

### 7. `junction_word_kanji_kanji_reading.csv`
Distributes a compound word's reading across its constituent Kanji.
- `word_item_id`: Reference to the dictionary entry.
- `position`: The character index in the word (0-based).
- `kanji_reading_id`: Reference to the character reading junction.

### 8. `part_of_speech.csv` / `field.csv`
Attribution metadata for parts of speech and specialized fields of use.
- `Id`: Primary key.
- `part_of_speech` / `field`: The full name of the tag.
- `abbreviation`: The abbreviated tag representation (e.g., `n`, `vs`, `chem`).
- `explanation`: Textual description.

### 9. `pos_meaning_link.csv` / `field_meaning_link.csv`
Links part of speech or field classifications to specific word meanings.
- `item_id`: Reference to dictionary entry.
- `meaning_id`: Reference to meaning within that entry.
- `pos_id` / `field_id`: Reference to the POS or Field metadata record.

---

## Licensing & Reuse

Please see `LICENSE-CC-BY-SA-3.0.txt` and `LICENSE-CC-BY-SA-4.0.txt` for the full texts of the licenses. If you modify and redistribute these datasets, you **must** release your modifications under the same Share-Alike terms and provide appropriate attribution to the source projects.
