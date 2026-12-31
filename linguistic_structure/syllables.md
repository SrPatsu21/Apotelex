# Apotelex — Syllable Structure

**Document:** `linguistic_structure/syllables.md`
**Project:** Apotelex
**Version:** 0.3
**Status:** Draft — Simple codas `n`, `s`, `r`, `l` approved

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

This version records every syllable consequence of decisions already made. It approves the single codas `n`, `s`, `r`, and `l`. It does not approve an onset inventory or any consonant sequence other than `ng` and `sc`.

## 2. Letters inside a syllable

A syllable string uses only the 22 letters in `alphabet.md`.

| Class | Letters |
| --- | --- |
| Vowels | `a e é i o u` |
| Consonants | `b c d f g j l m n p r s t v x z` |

Uppercase and lowercase are the same phoneme. Syllable rules ignore case.

`H`, `K`, `Q`, `W`, and `Y` do not occur in a syllable. Digits, ASCII operator symbols, and punctuation are not syllable letters. They may occur around a word. They are not pronounced as part of it.

Each letter keeps the phoneme in `alphabet.md`. A letter is not silent. A letter does not change that phoneme because of the letter next to it, unless a rule in this document says so. No such position rule is approved, except the two sequences in §5, and those sequences are sums of the two phonemes.

`é` is the vowel /ɛ/. It is not a stress mark and it is not a variant of `e`.

## 3. What is not a syllable feature

These facts are already fixed outside this document. Syllable parsing uses them.

- Vowel length does not distinguish words. No long-vowel mark is part of a syllable.
- Stress does not distinguish words, does not select a phoneme, and is not required to identify a word. A syllable boundary must not be decided by stress.
- Intonation is not a syllable mark and does not create a lexical distinction.
- A written word is a span with no internal space. Syllable division happens inside that span. It does not cross a space.

## 4. Working model

A syllable may be analyzed as:

| Component | Description | Status |
| --- | --- | --- |
| Onset | Consonant material before the nucleus | Optional or required: not decided |
| Nucleus | The vowel center | A simple nucleus is one of the six vowels |
| Coda | Consonant material after the nucleus | Optional or required: not decided |

```text
(Onset) + Nucleus + (Coda)
```

The parentheses are the working notation. They are not an approval of onset-less or coda-less syllables.

A simple nucleus is exactly one of `a`, `e`, `é`, `i`, `o`, `u`. Each of those six can be a simple nucleus.

The working model does not put a vowel in the onset or in the coda. It does not put a consonant in a simple nucleus.

These are not decided:

- A nucleus of two vowels.
- A diphthong.
- A syllabic consonant.
- A repeated letter, such as `aa` or `nn`.
- Whether the onset or the coda may be absent.

## 5. Permitted consonant sequences

Two sequences are permitted. Each letter keeps its own phoneme. Neither sequence is a new letter, a digraph, or a new phoneme. The alphabet rule against digraphs forbids one new sound written with two letters. It does not forbid these two sequences.

| Sequence | Pronunciation | Status |
| --- | --- | --- |
| `ng` | /n/ + /g/ | Permitted |
| `sc` | /s/ + /k/ | Permitted |
| `xc` | — | Rejected in every position |

`c` is /k/ in every position, including before `e`, `é`, and `i`. `sc` is therefore /sk/ before every vowel. It is not /s/ and it is not /ʃ/.

`n` stays /n/ in `ng`. The sequence is not the single phoneme /ŋ/. No nasal assimilation rule is approved.

`x` is /ʃ/ in every position. It does not combine with `c`. It is not /ks/ and it is not /s/.

Where `ng` and `sc` may sit in the syllable is still open. The sequences themselves are legal. No other sequence is approved. No other sequence is rejected, except `xc`.

### 5.1. N followed by a consonant

`ng` is the one approved case of `n` followed by a consonant.

Whether `n` may precede any other consonant is not decided. A later sequence still has to be adopted explicitly. It is not adopted because another language has it.

### 5.2. Other sequences

Further sequences need their own decision. A sequence of three consonants, including one that contains `ng` or `sc`, is not approved by the approval of those two pairs.

## 6. Onset and coda

No onset consonant is approved. No onset consonant is rejected. The pool, when a later decision is made, is the 16 consonants in §2. A simple onset is one consonant. That statement does not approve any onset consonant.

Four single codas are approved. Each keeps the phoneme in `alphabet.md`. One of them may stand after the nucleus, at the end of a syllable or at the end of a word.

| Coda | IPA | Status |
| --- | --- | --- |
| `n` | /n/ | Approved |
| `s` | /s/ | Approved |
| `r` | /ɾ/ | Approved |
| `l` | /l/ | Approved |

`m`, `b`, `c`, `d`, `f`, `g`, `j`, `p`, `t`, `v`, `x`, and `z` are not approved as single codas.

These positions stay open:

- Which consonants may begin a syllable.
- A coda consonant before another consonant, except `n` in the approved sequence `ng` and `s` in the approved sequence `sc`.
- A consonant at a morphological boundary.

`ng` and `sc` are sequences of two consonants. They are not extra single codas. `r` and `l` are not approved before another consonant.

## 7. Syllable boundaries

A deterministic boundary rule is not approved.

These parts are already fixed:

- The domain is one written word, as defined in §3.
- Stress and vowel length are not boundary evidence.
- `xc` cannot be kept together, because the sequence is illegal.
- `ng` and `sc` are legal pairs, so a later boundary rule may keep each pair inside one syllable or place the boundary inside the pair. That choice is not made.
- Two vowels in a row have no boundary rule yet.
- A single consonant between two vowels has no boundary rule yet.

## 8. Morphemes and verb markers

An affix spelling is not chosen. When one is chosen, it uses the 22 letters and obeys §5.

These boundary questions are open:

- Whether a syllable boundary may fall inside a morpheme boundary, or only at one.
- Whether an affix has extra limits on its first or last sound.
- Whether a morphological boundary changes nasal spelling.

Verb time and aspect are defined in `general_rules.md` §8.2.

- A finite verb has one written time: present, past, or future.
- Completed, ongoing, and repeated are separate aspect markers.
- The six markers have no spelling.
- They are not fused into one ending.
- A future spelling may need a syllable-final consonant. That possibility does not approve any coda consonant.

## 9. Nasal normalization

Final-nasal spelling is not decided. `m` and `n` both remain letters.

The open proposal is to write a syllable-final nasal with `n` even when the sound is close to /m/. That proposal does not approve a coda `n`, a coda `m`, or a conversion rule.

Until a rule is approved, syllable-final `m` is not rewritten as `n`.

## 10. What can already be checked

A checker can already do only this:

- Reject a vocabulary string that contains a letter outside the 22.
- Reject `xc` anywhere.
- Accept `ng` as /n/ + /g/ and `sc` as /s/ + /k/ when some larger rule has allowed that place.
- Accept one of `n`, `s`, `r`, or `l` as a single coda after a simple nucleus.
- Pronounce every other letter with the single phoneme in `alphabet.md`.
- Ignore stress and vowel length.

A checker cannot yet accept or reject a full word, an onset, or a syllable that omits the onset or the coda. Whether those omissions are legal is still open.

## 11. Design criteria

Every later syllable decision should be judged by:

- Phonetic clarity.
- Ease of articulation.
- Ease of recognition.
- Reading accessibility.
- Consistency.
- Compatibility with morphological rules.
- Compatibility with computational parsing.

The language favors structures that are predictable and easy to distinguish. Unnecessary clusters are avoided. A cluster is not adopted only because another language has it.

## 12. Open decisions

- May a syllable omit the onset?
- May a syllable omit the coda?
- Which consonants may appear in the onset?
- Which consonants may appear in the coda besides the approved single codas `n`, `s`, `r`, and `l`?
- Which consonant sequences are permitted besides `ng` and `sc`?
- May the onset contain more than one consonant?
- May the coda contain more than one consonant?
- May `ng` or `sc` occupy the onset, the coda, or the boundary between syllables?
- May two vowels occur in a row?
- Are diphthongs permitted?
- Are repeated letters permitted?
- How are syllable boundaries determined?
- How do prefixes and suffixes affect syllable boundaries?
- How does nasal normalization work, if it is adopted?
- Which syllable shapes, if any, do the six verb markers use?

## 13. Completion criteria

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

**Current status:** `ng` (/n/ + /g/) and `sc` (/s/ + /k/) are permitted sequences. `xc` is rejected. Simple nuclei are the six vowels. Single codas `n`, `s`, `r`, and `l` are approved. Onset, other codas, other sequences, boundaries, and nasal spelling are not approved.
