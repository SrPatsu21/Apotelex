# Apotelex — Alphabet and Phonetic System

**Document:** `linguistic_structure/alphabet.md`  
**Project:** Apotelex  
**Version:** 0.1 — Initial Proposal  
**Status:** Draft

---

## 1. Objective

This document defines the writing system and phonetic inventory of Apotelex.

The primary objective is to establish a consistent relationship between written characters and spoken sounds.

The alphabet must prioritize:

- Phonetic consistency.
- Semantic and orthographic precision.
- Ease of reading and writing.
- Visual distinction between characters.
- Compatibility with computational processing.
- Accessibility for people with different reading and writing difficulties.
- A structure that supports future morphological and grammatical rules.

Syllable construction and permitted sound combinations will be specified separately in `syllables.md`.

## 2. Writing System

### 2.1. Base Script

**Proposal:** Modified Latin alphabet.

The Latin alphabet will be the primary writing system of Apotelex.

The initial design will avoid:

- Unnecessary alternative spellings.
- Silent letters.
- Letters representing multiple unrelated sounds.
- Multiple letters representing the same sound.
- Pronunciation rules that depend unnecessarily on neighboring characters.

### 2.2. Character Policy

The following rules are proposed:

1. Each alphabetic character represents exactly one phoneme.
2. Each phoneme has exactly one standard written representation.
3. Digraphs should be avoided.
4. Diacritics should not be introduced unless there is a compelling linguistic reason.
5. Uppercase and lowercase versions of a character represent the same phoneme.
6. Pronunciation should not depend on whether a character is uppercase or lowercase.
7. The alphabet should remain compatible with ordinary keyboards and common text-processing systems.

These principles are design goals. Their practical consequences must be evaluated before final approval.

## 3. Initial Alphabet Proposal

The initial proposal contains 18 letters.

### 3.1. Vowels

| Letter | IPA | Description |
|---|---|---|
| A a | /a/ | Open central vowel |
| E e | /e/ | Close-mid front unrounded vowel |
| I i | /i/ | Close front unrounded vowel |
| O o | /o/ | Close-mid back rounded vowel |
| U u | /u/ | Close back rounded vowel |

The proposal uses five basic vowel phonemes.

Each vowel should maintain a stable pronunciation regardless of its position in a word.

### 3.2. Consonants

| Letter | IPA | Description |
|---|---|---|
| P p | /p/ | Voiceless bilabial plosive |
| B b | /b/ | Voiced bilabial plosive |
| T t | /t/ | Voiceless alveolar plosive |
| D d | /d/ | Voiced alveolar plosive |
| K k | /k/ | Voiceless velar plosive |
| G g | /g/ | Voiced velar plosive |
| F f | /f/ | Voiceless labiodental fricative |
| V v | /v/ | Voiced labiodental fricative |
| S s | /s/ | Voiceless alveolar fricative |
| Z z | /z/ | Voiced alveolar fricative |
| H h | /h/ | Voiceless glottal fricative |
| M m | /m/ | Bilabial nasal |
| N n | /n/ | Alveolar nasal |
| L l | /l/ | Alveolar lateral approximant |
| R r | /ɾ/ | Alveolar tap |

**Correction:** The initial proposal contains 15 consonants, not 13. Together with the five vowels, the alphabet contains 20 letters.

## 4. Proposed Alphabet

The complete initial inventory is:

```text
A B D E F G H I K L M N O P R S T U V Z
```

Lowercase:

```text
a b d e f g h i k l m n o p r s t u v z
```

The inventory is ordered alphabetically for documentation purposes.

## 5. Excluded Characters

The following characters are not included in the initial proposal:

| Character | Reason for exclusion |
|---|---|
| C | Could duplicate /k/ or /s/ in existing orthographies |
| Q | Could duplicate /k/ or require a digraph |
| W | Not necessary in the initial phonetic inventory |
| X | Could represent multiple sounds or sound combinations |
| Y | Its phonetic interpretation varies between writing systems |
| J | Its pronunciation varies considerably across languages |

These exclusions are provisional. A character may be reconsidered if the phonetic inventory requires it.

## 6. Phonetic Principles

### 6.1. Phoneme and Grapheme Relationship

A fundamental design objective is:

```text
1 grapheme = 1 phoneme
1 phoneme = 1 grapheme
```

This means that a written character should have one predictable phonetic value, and a phoneme should not have multiple alternative spellings.

The system must distinguish between:

- **Grapheme:** A written unit.
- **Phoneme:** A sound unit that distinguishes meaning.
- **Phonetic realization:** The actual physical pronunciation of a phoneme.

The distinction is important because a phoneme may have small pronunciation variations without requiring different letters.

### 6.2. Vowel Stability

Vowels should have stable phonetic values.

The system should avoid unpredictable vowel reduction, silent vowels, and context-dependent pronunciation.

### 6.3. Consonant Stability

Consonants should also maintain stable phonetic values.

Voicing contrasts must remain explicit where they distinguish phonemes.

For example:

- /p/ and /b/
- /t/ and /d/
- /k/ and /g/
- /f/ and /v/
- /s/ and /z/

### 6.4. Accent and Pronunciation Variation

The language should define a standard pronunciation model.

Regional or individual pronunciation differences may be accepted when they do not create ambiguity between phonemes.

The final specification must distinguish phonemic contrasts from acceptable phonetic variation.

## 7. International Phonetic Alphabet (IPA)

The International Phonetic Alphabet will be used as the technical reference for documenting pronunciation.

IPA will not determine which characters Apotelex must use.

The process is:

1. Define the intended phonetic inventory.
2. Assign a written character to each phoneme.
3. Document each phoneme using IPA.
4. Evaluate whether the chosen characters are practical and distinguishable.
5. Test the system with speakers and readers.

Reference:

https://www.internationalphoneticassociation.org/IPAcharts/IPA_chart_orig/IPA_charts.html

## 8. Accessibility and Readability

The writing system must be evaluated for accessibility.

Relevant criteria include:

- Visual similarity between characters.
- Character recognition.
- Consistency between spelling and pronunciation.
- Reading speed and accuracy.
- Cognitive load.
- Orthographic complexity.
- Ease of distinguishing words.
- Compatibility with screen readers and assistive technologies.

The project must not assume that a simplified alphabet automatically solves reading difficulties.

Accessibility decisions should be supported by research and practical testing.

## 9. Open Decisions

The following questions remain unresolved:

- Should /h/ be included, or should the alphabet use an even smaller consonant inventory?
- Should /ɾ/ be the standard realization of R, or should another rhotic phoneme be considered?
- Should /ʃ/ (as in English *ship*) be included?
- Should /ʒ/ (as in English *measure*) be included?
- Should /j/ and /w/ be phonemes in Apotelex?
- Should the language distinguish additional vowel qualities?
- Should vowel length be phonemic?
- Should stress be represented in writing?
- Should the alphabet permit any additional characters for foreign names or technical notation?

These decisions must be resolved before the alphabet is considered final.

## 10. Completion Criteria

The alphabet specification will be considered complete when:

- Every phoneme has a defined IPA representation.
- Every phoneme has one standard written character.
- No character has multiple standard phonetic values.
- No phoneme has multiple standard spellings.
- Uppercase and lowercase behavior is specified.
- Pronunciation rules are documented.
- The inventory has been evaluated for readability and accessibility.
- The alphabet has been tested with representative words and speakers.

Only after this stage should the project define syllable construction in `syllables.md`.

---

**Current status:** Initial proposal. No phonetic inventory or character mapping is considered permanently approved.