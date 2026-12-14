# Apotelex — Syllable Structure

**Document:** `linguistic_structure/syllables.md`
**Project:** Apotelex
**Version:** 0.1
**Status:** Draft — Initial Structure

---

## 1. Objective

This document defines the syllable structure of Apotelex.

Its purpose is to establish:

- Permitted syllable structures.
- Consonant and vowel positions.
- Permitted consonant sequences.
- Syllable boundaries.
- Word division.
- Pronunciation constraints.
- Rules for syllable construction.

The alphabet and phonetic inventory are defined in `alphabet.md`.

General linguistic principles are defined in `general_rules.md`.

## 2. Basic Syllable Structure

A syllable may be analyzed through three components:

| Component | Description |
| --- | --- |
| Onset | Consonant or consonant sequence before the vowel |
| Nucleus | Central component of the syllable, normally a vowel |
| Coda | Consonant or consonant sequence after the vowel |

The following abstract structure will be used during development:

```text
(Onset) + Nucleus + (Coda)
```

Parentheses indicate optional components.

The nucleus is expected to contain a vowel.

Whether Apotelex will permit syllables without an onset or without a coda remains to be formally specified.

## 3. Vowel Inventory

The current vowel inventory is:

| Letter | IPA |
| --- | --- |
| A | /a/ |
| E | /e/ |
| É | /ɛ/ |
| I | /i/ |
| O | /o/ |
| U | /u/ |

The phonetic values are defined in `alphabet.md`.

The project currently favors short vowel duration.

Vowel length will not distinguish words.

## 4. Potential Syllable-Final Consonants

The following consonants are candidates for syllable-final position:

| Candidate | IPA or interpretation | Status |
| --- | --- | --- |
| N | /n/ | Under consideration |
| NG | Not yet defined | Under consideration |
| S | /s/ | Under consideration |
| R | /ɾ/ | Under consideration |
| L | /l/ | Under consideration |

These candidates are not yet approved.

The project must determine whether each consonant can occur:

- At the end of a syllable.
- At the end of a word.
- Before another consonant.
- At morphological boundaries.

The sequence NG requires special attention because it may represent a consonant sequence or a different phonetic interpretation. Its exact function must be defined before adoption.

## 5. Potential Consonant Sequences

The following sequences have been identified for analysis:

### 5.1. SC

The sequence `sc` may be considered for use in Apotelex.

Its pronunciation and permitted positions must be determined.

### 5.2. XC

The sequence `xc` may also be considered.

Its pronunciation and permitted positions must be determined.

### 5.3. N Followed by a Consonant

The possibility of allowing N before other consonants will be investigated.

The initial question is whether N may precede any consonant or only a restricted set.

The resulting sequences must be evaluated for:

- Pronunciation difficulty.
- Phonetic consistency.
- Word recognition.
- Reading accessibility.
- Possible ambiguity.

### 5.4. Other Sequences

Additional consonant sequences may be considered when supported by a clear phonetic or grammatical purpose.

The language should avoid unnecessary clusters.

No sequence should be adopted solely because it exists in another language.

## 6. Syllable Boundaries

The project must establish a deterministic method for identifying syllable boundaries.

This includes:

- Division between consecutive vowels.
- Division between vowels and consonant sequences.
- Treatment of consonants between vowels.
- Treatment of permitted consonant clusters.
- Interaction with prefixes and suffixes.
- Interaction with word boundaries.

The rules must eventually allow a parser to identify syllables consistently.

## 7. Morphological Boundaries

Syllable construction must be compatible with morphological composition.

Prefixes and suffixes may introduce new consonant sequences when attached to a root.

The project must determine whether:

- Syllable boundaries can cross morpheme boundaries.
- Affixes have restrictions on their initial and final sounds.
- Verb endings require special syllable structures.
- Morphological boundaries affect consonant normalization.

These rules will be coordinated with `general_rules.md`.

## 8. Verb Endings

Verb conjugation may introduce additional word-final or syllable-final consonants.

Potential distinctions include:

- Present.
- Past.
- Future.

The actual grammatical markers have not yet been defined.

Their phonetic and syllabic compatibility must be evaluated when the verb morphology is designed.

## 9. Nasal Normalization

The possible normalization of final nasal consonants is still unresolved.

The project has considered using N as the standard spelling for syllable-final nasal sounds, including cases where the pronunciation may resemble /m/.

Examples under consideration:

| Original form | Possible normalized form |
| --- | --- |
| em | en |
| exemplo | exenplo |

This rule must be evaluated together with the final definition of syllable codas.

No final normalization rule is established in this document.

## 10. Syllable Design Criteria

Every proposed syllable structure should be evaluated according to:

- Phonetic clarity.
- Ease of articulation.
- Ease of recognition.
- Reading accessibility.
- Consistency.
- Compatibility with morphological rules.
- Compatibility with computational parsing.

The language should favor structures that are predictable and easy to distinguish.

## 11. Open Decisions

The following questions remain unresolved:

- Which consonants may appear in the onset?
- Which consonants may appear in the coda?
- Are consonant clusters permitted?
- Which consonant clusters are permitted?
- Can a syllable contain more than one consonant in the onset?
- Can a syllable contain more than one consonant in the coda?
- Can two vowels occur consecutively?
- Are diphthongs permitted?
- How are syllable boundaries determined?
- How do prefixes and suffixes affect syllable boundaries?
- How should nasal normalization work?
- Which syllable structures are permitted for verb endings?

## 12. Completion Criteria

The syllable specification will be considered complete when:

- The permitted syllable structures are defined.
- Onset, nucleus, and coda restrictions are documented.
- Permitted consonant sequences are listed.
- Syllable boundaries can be determined consistently.
- Morphological interactions are specified.
- Pronunciation rules are documented.
- The structures have been evaluated for accessibility.
- A computational parser can validate syllable structures.

---

**Current status:** Initial framework. No complete syllable structure or consonant-cluster inventory has been approved.
