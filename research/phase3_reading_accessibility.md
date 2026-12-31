# Apotelex — Phase 3: Reading Accessibility

**Document:** `research/phase3_reading_accessibility.md`
**Project:** Apotelex
**Version:** 0.1
**Status:** Complete
**Document language:** English

---

## 1. Objective

This document completes Phase 3 of `Language Engineering Project.md`: research on dyslexia and reading, and the constraints that research places on Apotelex.

The plan asks for phonological processing, orthographic consistency, grapheme recognition, visual crowding, word recognition, reading fluency, working memory, morphological processing, and reading comprehension. It also asks the project to separate evidence from untested design assumptions.

This phase does not choose a font, a letter shape, a new phoneme, or a syllable that is still open. It does not claim that Apotelex removes dyslexia.

## 2. Decisions this research must respect

- One letter, one phoneme. No silent letter. No unwritten phonemic distinction. `alphabet.md`, `general_rules.md` §§3–5.
- `é` is /ɛ/, not a stress mark.
- Stress and vowel length do not distinguish words.
- H, K, Q, W, and Y are not vocabulary letters.
- Simple nucleus: one of `a e é i o u`.
- Permitted sequences: `ng` is /n/ + /g/, `sc` is /s/ + /k/. `xc` is illegal. `syllables.md` §5.
- Single codas `n`, `s`, `r`, and `l` are approved. Other single codas are not. Onset inventory is not approved. `syllables.md` §6.
- A finite verb writes exactly one of present, past, and future. Completed, ongoing, and repeated are separate markers. Their spellings are not chosen.
- One word, one concept, one grammatical category. One affix, one function.
- English glosses in the linguistic documents are not spellings.

## 3. Evidence

### 3.1. Phonology and orthographic consistency

A phonological difficulty is found in readers with dyslexia in both consistent and inconsistent spellings. The reading cost is much larger when the spelling does not reliably tell the sound.

Landerl, Wimmer, and Frith (1997) compared German and English children with dyslexia. Both groups were weak on a phonological task. English children, reading the less consistent spelling, were far more impaired in reading words. The same consistency difference appeared in children without dyslexia. German, Italian, Spanish, Turkish, and Greek beginners have been reported to read through letter-sound mapping with less difficulty than English beginners.

Ziegler and Goswami (2005) describe the grain-size consequence. A consistent letter-to-sound spelling lets the reader use a small unit, the letter or the sequence. An inconsistent spelling pushes the reader toward larger and less reliable units.

Seymour, Aro, and Erskine (2003) compared foundation reading across European orthographies. Children learning consistent spellings pulled ahead of children learning English.

For Apotelex this confirms the alphabet already adopted. It does not add a letter. A later pronunciation that depends on the following letter would spend this advantage. `sc` stays /sk/ before every vowel for that reason. `c` does not become /s/ before `e`, `é`, or `i`.

Consistency reduces the spelling obstacle. It does not remove the phonological difficulty. The language must not be described as a cure.

### 3.2. Grapheme recognition and crowding

Readers with dyslexia are often more affected by crowding: a letter is harder to identify when other letters sit close to it.

Zorzi and colleagues (2012) increased letter spacing in 14-point Times for Italian and French children with dyslexia. The spaced text was read faster and with fewer errors. The gain appeared without training. Perea, Panadero, Moret-Tatay, and Gómez (2012) reported a related spacing gain for Spanish children, including a comprehension gain.

The result is not "any wider spacing is better." Galliussi, Perondi, Chia, Gerbino, and Bernardis (2020) separated letter shape, letter spacing, and word spacing. Letter shape, including shapes sold as dyslexia-friendly, had no effect. Wider letter spacing without a matching increase in word spacing slowed reading.

So spacing is a display rule with a condition. If letter spacing is increased, word spacing is increased with it. The rule belongs to the published page, not to the spelling.

### 3.3. Special fonts

Kuster, Wearden, and Pijl (2018) found that the Dyslexie font did not make reading faster or more accurate than Arial, for children with or without dyslexia. Most children preferred an ordinary font. Marinus and colleagues (2016) found a small speed gain for Dyslexie over Arial that disappeared when Arial was given the same letter and word spacing. Wery and Diliberto (2017) and the studies gathered by Shanahan (2019) likewise fail to show a reliable gain from OpenDyslexic or Dyslexie in rate, accuracy, or eye movements.

The project's planning note is right. A special font is not the intervention. Spacing and the organization of the text are the part that has evidence, and even that evidence is about display.

Apotelex does not adopt a dyslexia font, a weighted letter, or a new glyph. `é` stays the vowel /ɛ/. In display, the accent has to stay visible at the size actually used, because `e` and `é` are different phonemes. That is a publishing constraint, not a change to the alphabet.

`b`, `d`, and `p` remain confusable in handwriting. The alphabet has no `q`. Adding a new letter shape to prevent reversal would be a new phoneme or a second spelling of an old one. Neither is adopted.

### 3.4. Word recognition, fluency, and working memory

Fluency in the studies above is words or syllables read correctly in a given time. The manipulations that help are the ones that make the next letter or the next word easier to segment: consistent spelling, and letter spacing paired with word spacing.

Verbal working memory is commonly limited in dyslexia. The language already keeps one function on one affix and keeps time separate from aspect. Those choices limit how much a reader must unpack from a single ending. Spellings of the six verb markers are still open. When they are chosen, a short marker costs less memory than a fused ending. No character count is fixed here.

### 3.5. Morphological processing and comprehension

A reader recognizes a word faster when the pieces are stable and each piece has one job. Apotelex already requires that. A tense ending that also meant "completed," "ongoing," or "hypothetical" would hide the piece boundaries. That fusion stays rejected.

Comprehension in the plan's sense is the single interpretation already required in Phase 2. Spacing studies that measured comprehension (Perea et al., 2012) did not ask the reader to choose between two parses. Apotelex still has to be tested on that point. Phase 14 is the test. This document does not report one.

## 4. Requirements

| Topic | Status | Rule |
| --- | --- | --- |
| Letter-to-sound consistency | Fixed, confirmed | One letter keeps one phoneme in every position, except only where `syllables.md` already states a sequence. No new context rule |
| Dyslexia font or special letter shape | Rejected | Not part of the language. Evidence does not show a reading gain once spacing is matched |
| Letter spacing | Requirement for display | If letters are spaced more widely, words are spaced more widely as well. Not a spelling rule |
| Closed coda set | Confirmed | The approved single codas are `n`, `s`, `r`, and `l`. Another coda needs its own decision |
| Further consonant sequences | Requirement | A new sequence needs an explicit reason. `ng` and `sc` stay the only approved sequences. `xc` stays illegal |
| One function per affix | Confirmed | Time, aspect, hypothesis, question, and command stay separate markers |
| Claim that the language removes dyslexia | Rejected | Consistency lowers the spelling barrier. It does not remove the phonological difficulty |
| Reading test | Deferred | Phase 14. No benefit is claimed before a test |

A later style sheet may specify a sans-serif face, a minimum size, left alignment, and the paired letter and word spacing. That sheet is a candidate for publication. It is not a linguistic rule, and this phase does not choose the face or the point size.

## 5. What Phase 3 does not decide

- The onset inventory.
- Whether a syllable may omit the onset or the coda.
- Where `ng` and `sc` sit.
- Nasal normalization.
- The spellings of the time, aspect, question, command, and hypothesis markers.
- A font, a point size, or a color.
- Any dictionary entry.

## 6. Sources

1. Landerl, K., Wimmer, H., and Frith, U. (1997). The impact of orthographic consistency on dyslexia: A German-English comparison. *Cognition, 63*, 315–334.
2. Seymour, P. H. K., Aro, M., and Erskine, J. M. (2003). Foundation literacy acquisition in European orthographies. *British Journal of Psychology, 94*, 143–174.
3. Ziegler, J. C., and Goswami, U. (2005). Reading acquisition, developmental dyslexia, and skilled reading across languages: A psycholinguistic grain size theory. *Psychological Bulletin, 131*, 3–29.
4. Zorzi, M., Barbiero, C., Facoetti, A., Lonciari, I., Carrozzi, M., Montico, M., Bravar, L., George, F., Pech-Georgel, C., and Ziegler, J. C. (2012). Extra-large letter spacing improves reading in dyslexia. *Proceedings of the National Academy of Sciences, 109*, 11455–11459.
5. Perea, M., Panadero, V., Moret-Tatay, C., and Gómez, P. (2012). The effects of inter-letter spacing in visual-word recognition: Evidence with young normal readers and developmental dyslexics. *Learning and Instruction, 22*, 420–430.
6. Galliussi, J., Perondi, L., Chia, G., Gerbino, W., and Bernardis, P. (2020). Inter-letter spacing, inter-word spacing, and font with dyslexia-friendly features: testing text readability in people with and without dyslexia. *Annals of Dyslexia, 70*, 141–152.
7. Marinus, E., Mostard, M., Segers, E., Schubert, T. M., Madelaine, A., and Wheldall, K. (2016). A special font for people with dyslexia: Does it work and, if so, why? *Dyslexia, 22*, 233–244.
8. Kuster, S. M., van Weerdenburg, M., Gompel, M., and Bosman, A. M. T. (2018). Dyslexie font does not benefit reading in children with or without dyslexia. *Annals of Dyslexia, 68*, 25–42.
9. Wery, J. J., and Diliberto, J. A. (2017). The effect of a specialized dyslexia font, OpenDyslexic, on reading rate and accuracy. *Annals of Dyslexia, 67*, 114–127.
10. Shanahan, T. (2019). What about special fonts for kids with dyslexia or other reading problems? *Reading Rockets*.

---

**Current status:** Phase 3 complete. Display spacing is a publishing constraint. The linguistic constraints confirm the alphabet and the syllable decisions already made. No font and no new spelling are adopted.
