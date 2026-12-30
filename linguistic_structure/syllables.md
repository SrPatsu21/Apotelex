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
| S | /s/ | Under consideration |
| R | /ɾ/ | Under consideration |
| L | /l/ | Under consideration |

These single consonants are not yet approved as codas. `ng` is not a single coda consonant. It is the two-consonant sequence defined in §5.

The project must determine whether each consonant can occur:

- At the end of a syllable.
- At the end of a word.
- Before another consonant.
- At morphological boundaries.

## 5. Permitted Consonant Sequences

Two sequences are permitted. Each letter keeps the phoneme in `alphabet.md`. Neither sequence is a new letter or a new phoneme.

| Sequence | Pronunciation | Status |
| --- | --- | --- |
| `ng` | /n/ + /g/ | Permitted |
| `sc` | /s/ + /k/ | Permitted |
| `xc` | — | Rejected. Not a permitted sequence |

`c` is /k/, so `sc` is /sk/. `x` is /ʃ/ and does not combine with `c`.

The syllable positions where `ng` and `sc` may occur are still open. The sequences themselves are legal.

### 5.1. N Followed by a Consonant

The possibility of allowing N before other consonants will be investigated.

The initial question is whether N may precede any consonant or only a restricted set.

The resulting sequences must be evaluated for:

- Pronunciation difficulty.
- Phonetic consistency.
- Word recognition.
- Reading accessibility.
- Possible ambiguity.

`ng` is the one approved case of N followed by a consonant. Other N-plus-consonant sequences remain under investigation.

### 5.2. Other Sequences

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

Verb time and the three aspect markers are defined in `general_rules.md` §8.2.

A finite verb has one written time: present, past, or future. Completed, ongoing, and repeated are separate aspect markers. They are not three extra tenses, and they are not fused into the time ending.

Those markers may add a syllable-final consonant. No spelling is approved. The coda inventory must leave room for the time marker and the aspect marker as separate material.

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
- Which consonant clusters are permitted besides `ng` and `sc`? `xc` is rejected.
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

**Current status:** Initial framework. `ng` (/n/ + /g/) and `sc` (/s/ + /k/) are permitted sequences. `xc` is rejected. The rest of the syllable structure is not approved.
