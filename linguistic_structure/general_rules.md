# Apotelex — General Linguistic Rules

**Document:** `linguistic_structure/general_rules.md`
**Project:** Apotelex
**Version:** 0.1
**Status:** Draft — General Principles

---

## 1. Objective

This document defines general linguistic principles and rules that apply throughout Apotelex.

It serves as the central reference for rules that are not exclusively related to the alphabet or syllable construction.

The document will eventually cover:

- Orthographic consistency.
- General pronunciation principles.
- Stress and intonation.
- Vowel duration.
- Context-dependent pronunciation.
- General grammatical principles.
- Morphological consistency.
- Word formation.
- Exceptions and normalization rules.

Specific alphabet definitions belong in `alphabet.md`.

Syllable structure and permitted sound combinations belong in `syllables.md`.

## 2. General Design Principles

Apotelex must prioritize:

1. Explicit and predictable rules.
2. Semantic precision.
3. Minimal ambiguity.
4. Consistent grammatical behavior.
5. Regular word formation.
6. Computational compatibility.
7. Ease of learning and practical use.

Rules should be defined explicitly rather than left to convention or interpretation.

Exceptions should be avoided unless they provide a clear linguistic benefit.

## 3. Pronunciation and Orthographic Consistency

### 3.1. Phonetic Consistency

Pronunciation must follow the phonetic values established in `alphabet.md`.

A letter must not acquire an undocumented pronunciation based on its position in a word.

Contextual pronunciation rules must be explicitly documented.

### 3.2. No Silent Characters

Standard Apotelex words must not contain letters that are written but not pronounced.

### 3.3. No Unwritten Phonemic Distinctions

A phonemic distinction must have an explicit written representation.

The language must not depend on an unmarked pronunciation difference to distinguish words.

## 4. Stress and Accentuation

Apotelex will not use written stress marks or accentuation rules.

The following principles are established:

- Lexical stress will not distinguish words.
- No fixed syllable stress pattern will be required.
- Stress will not change the identity of a phoneme.
- A word must not require a particular stress pattern to be understood.
- Natural speech intonation is permitted.
- Intonation must not create an undocumented lexical distinction.

The character É is a distinct vowel letter representing /ɛ/. It is not an accent mark.

## 5. Vowel Duration

Vowel length will not distinguish words.

The standard pronunciation should favor short and consistent vowel duration.

No long-vowel notation will be introduced in the standard orthography.

## 6. Nasal Consonants

The alphabet contains two nasal consonants:

- M = /m/
- N = /n/

Both phonemes are retained.

A possible orthographic normalization of nasal consonants in syllable-final position has been proposed.

The idea is to use N as the standard written representation for final nasal sounds, including sounds that may be realized as /m/.

Examples under consideration:

| Original form | Possible normalized form |
| --- | --- |
| em | en |
| exemplo | exenplo |

**Status: Not decided.**

The exact rule must be evaluated during the development of `syllables.md`.

The project must determine:

- Whether normalization applies to every syllable-final nasal.
- Whether M remains permitted in other positions.
- Whether the rule depends on the following consonant.
- Whether morphological boundaries affect normalization.
- Whether normalization applies to inflected forms.

No automatic conversion should be implemented until these conditions are defined.

## 7. Consonant Sequences and Contextual Rules

Apotelex should avoid unnecessary consonant sequences and pronunciation exceptions.

Some combinations may be considered for future rules, including:

- SC
- XC
- N followed by another consonant.
- NG.
- Other combinations identified during syllable development.

These are candidates for analysis, not approved syllable structures.

The existence of a consonant sequence in another language does not automatically justify its adoption in Apotelex.

### 7.1. Potential Orthographic Sequences

Some sequences may be permitted when they represent predictable sounds and do not create unnecessary ambiguity.

The following examples are reserved for analysis:

- `sc`
- `xc`
- `ng`

The exact phonetic interpretation of these sequences must be defined before adoption.

## 8. Grammatical Architecture

The grammar of Apotelex must prioritize explicit relationships between words.

Future grammatical specifications should address:

- Subject identification.
- Object identification.
- Agent and recipient roles.
- Verb structure.
- Tense and aspect.
- Negation.
- Logical operators.
- Quantification.
- Conditional statements.
- Reference resolution.
- Word order.
- Morphological composition.

The language should make grammatical relationships explicit whenever possible.

### 8.1. Morphological Consistency

Prefixes and suffixes should have clearly defined functions.

Each affix should have:

- One documented grammatical or semantic function.
- Explicit attachment rules.
- Defined ordering rules.
- Defined compatibility restrictions.
- Predictable interaction with other affixes.

An affix should not have unrelated meanings without an explicit rule.

### 8.2. Verb Inflection

Verb conjugation and temporal distinctions will be specified in a dedicated grammatical section in the future.

Potential temporal categories include:

- Present.
- Past.
- Future.

Possible suffixes and their interactions with consonant endings must be evaluated.

No specific conjugation system is approved yet.

## 9. Semantic Precision and Ontology

Apotelex will use an explicit conceptual structure to organize meaning.

The ontology will eventually define:

- Concepts.
- Categories.
- Properties.
- Relations.
- Hierarchies.
- Semantic dependencies.
- Concept composition.
- Logical constraints.

The lexical system should be compatible with this ontology.

A word should refer to a clearly defined concept in the canonical vocabulary.

The exact relationship between words, concepts, and definitions will be specified in the lexical database design.

## 10. Accessibility

General linguistic rules must be evaluated for their effect on:

- Reading accuracy.
- Pronunciation accuracy.
- Cognitive load.
- Working memory.
- Word recognition.
- Morphological processing.
- Ease of learning.

The project should favor regularity and predictability, but must not assume that simplicity alone guarantees accessibility.

Practical testing and research are required.

## 11. Open Decisions

The following topics remain open:

- Nasal normalization rules.
- Exact treatment of consonant sequences.
- Verb conjugation.
- Tense and aspect marking.
- Subject and object marking.
- Word order.
- Prefix and suffix ordering.
- General sentence structure.
- Logical and semantic composition.
- Ontology structure.
- Treatment of grammatical exceptions.

These subjects should be developed systematically before the canonical dictionary is constructed.

---

**Current status:** Initial general framework. Specific grammatical rules remain under development.
