# Apotelex — Alphabet and Phonetic Inventory

**Document:** `linguistic_structure/alphabet.md`
**Project:** Apotelex
**Version:** 0.4
**Status:** Draft — Phonetic Inventory

---

## 1. Objective

This document defines the alphabet of Apotelex and the standard phonetic value of each letter.

It establishes the relationship between written characters and phonemes.

General linguistic rules are specified in `general_rules.md`.

Syllable construction and permitted sound combinations are specified in `syllables.md`.

## 2. Writing System

### 2.1. Base Script

**Primary writing system:** Modified Latin alphabet.

The standard alphabet uses Latin characters, including the additional vowel character É.

### 2.2. Character Principles

1. Each alphabetic character represents one standard phoneme.
2. Each phoneme has one standard written representation.
3. Digraphs should be avoided.
4. Uppercase and lowercase versions of a character represent the same phoneme.
5. The standard alphabet does not use silent letters.
6. The standard alphabet does not use alternative spellings for the same phoneme.

These principles describe the intended standard. Explicit orthographic rules may define limited exceptions.

## 3. Vowels

The current vowel inventory contains six phonemes.

| Letter | IPA | Description |
| --- | --- | --- |
| A a | /a/ | Open central vowel |
| E e | /e/ | Close-mid front unrounded vowel |
| É é | /ɛ/ | Open-mid front unrounded vowel |
| I i | /i/ | Close front unrounded vowel |
| O o | /o/ | Close-mid back rounded vowel |
| U u | /u/ | Close back rounded vowel |

## 4. Consonants

The current consonant inventory contains sixteen phonemes.

| Letter | IPA | Description |
| --- | --- | --- |
| B b | /b/ | Voiced bilabial plosive |
| C c | /k/ | Voiceless velar plosive |
| D d | /d/ | Voiced alveolar plosive |
| F f | /f/ | Voiceless labiodental fricative |
| G g | /g/ | Voiced velar plosive |
| J j | /ʒ/ | Voiced postalveolar fricative |
| L l | /l/ | Alveolar lateral approximant |
| M m | /m/ | Bilabial nasal |
| N n | /n/ | Alveolar nasal |
| P p | /p/ | Voiceless bilabial plosive |
| R r | /ɾ/ | Alveolar tap |
| S s | /s/ | Voiceless alveolar fricative |
| T t | /t/ | Voiceless alveolar plosive |
| V v | /v/ | Voiced labiodental fricative |
| X x | /ʃ/ | Voiceless postalveolar fricative |
| Z z | /z/ | Voiced alveolar fricative |

## 5. Complete Alphabet

The current alphabet contains 22 letters:

- 6 vowels.
- 16 consonants.

Uppercase:

```text
A B C D E É F G I J L M N O P R S T U V X Z
```

Lowercase:

```text
a b c d e é f g i j l m n o p r s t u v x z
```

The inventory is ordered alphabetically for documentation purposes.

H, K, Q, W, and Y are not letters of this alphabet. They do not occur in Apotelex vocabulary. ASCII may still use them in numbers, operators, punctuation, and technical notation. That use does not add them to the phonetic alphabet.

## 6. Extended Character Systems

Characters outside the standard alphabet may be used in specialized contexts.

### 6.1. ASCII

ASCII characters are permitted for:

- Numbers.
- Mathematical operators.
- Programming syntax.
- Punctuation.
- Technical notation.
- Computational identifiers.

ASCII characters do not automatically belong to the phonetic alphabet.

### 6.2. Greek Alphabet

The Greek alphabet is permitted for:

- Mathematical notation.
- Logical notation.
- Scientific notation.
- Symbolic naming.
- Technical and philosophical references.

Greek characters do not automatically belong to the standard phonetic inventory.

### 6.3. Character Function Examples

| Character | System | Function |
| --- | --- | --- |
| X | Apotelex Alphabet | /ʃ/ |
| χ | Greek notation | Greek letter Chi |
| × | Mathematical notation | Multiplication |
| ∧ | Logical notation | Conjunction |
| É | Apotelex Alphabet | /ɛ/ |

## 7. Phonetic References

The International Phonetic Alphabet (IPA) is the technical reference used to document the sounds of Apotelex.

The following resources are adopted as references:

1. International Phonetic Association — IPA Charts:
   <https://www.internationalphoneticassociation.org/IPAcharts/IPA_chart_orig/IPA_charts.html>

IPA is used to describe and document phonemes. It does not determine the written characters of Apotelex.

---

**Current status:** Draft. The current inventory contains 22 letters and 22 proposed phoneme-to-character mappings. Further additions should be avoided unless a clear linguistic requirement is identified.
