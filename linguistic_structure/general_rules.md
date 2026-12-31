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

The pattern under consideration, not an Apotelex spelling, is a syllable-final `m` written as `n`. No Apotelex word is proposed by that pattern.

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

- N followed by another consonant, other than the permitted `ng`.
- Other combinations identified during syllable development.

`ng` and `sc` are permitted sequences. Their pronunciations are fixed in `syllables.md` §5. `xc` is rejected.

The existence of a consonant sequence in another language does not automatically justify its adoption in Apotelex.

### 7.1. Potential Orthographic Sequences

Some sequences may be permitted when they represent predictable sounds and do not create unnecessary ambiguity.

Permitted sequences, each letter with its own phoneme:

- `ng` is /n/ + /g/.
- `sc` is /s/ + /k/.

`xc` is not permitted.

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

### 8.2. Verb time and aspect

A finite verb carries exactly one written time:

- Present.
- Past.
- Future.

There is no finite form without a time. The root stays free of time. The time marker does not change the root's concept.

Three aspect markers are required. Each is separate from the time marker.

| Marker | Claim at the time's reference point |
| --- | --- |
| Completed | The event has reached its end |
| Ongoing | The event is in progress |
| Repeated | The event happens on more than one occasion |

If no aspect marker is present, the sentence claims the time only. It does not claim completion, continuation, or repetition.

English perfect and perfect progressive are not further markers. They are combinations of a time, the completed or ongoing marker, and, when needed, a written interval. The same written form cannot also mean a hypothesis. Past + completed is a real completion before a past reference.

The shape of the six markers is not chosen. Their fit with syllable endings remains open in `syllables.md`.

Conditional, hypothetical, and modal operators are not aspect markers. Their spellings remain open.

### 8.3. Clause order, hypothesis, quantity, and negation

The subject comes first. The rest of the clause follows it.

A clause operator may stand outside that order. The approved exceptions are conditional operators (`if … then`, `if not … then`) and the particles for hypothesis, question, and command. The particle comes before the clause. Inside the clause, the subject still comes first.

These orders are not legal:

- A quantifier placed after its noun, as in `customer no`.
- Verb-fronting used to make a question or a command.

**Hypothetical.** A particle before the clause asks the reader to consider that clause and does not assert that the clause is actual. The particle is not a function wrapped around the clause in parentheses. Time and aspect inside the clause describe the imagined situation. The spelling of the particle is not chosen. The label `[particle]` below is not a spelling. The rest of each line is an English gloss, not an Apotelex sentence.

```text
[particle] the customer had entered.
[particle] if the card was valid then the customer entered.
```

The first sentence considers a past completed entering. It does not claim that the entering happened. The second is the hypothetical conditional: the `if … then` stays, and the particle marks the whole conditional as not actual. Past + completed remains a factual completion before a past reference when the particle is absent.

**Quantity and definiteness.** A counted noun writes its number. `one` is only the number 1, in the same series as `two` and `three`. It states how many. It does not identify which entity. These English words name the functions. The Apotelex spellings are not chosen.

English `a` and `an` have no Apotelex word. In Portuguese that article is also `um`, separate from the number. Here the number `one` already states a count of one, so a second indefinite article would repeat it. A singular indefinite noun is written with `one`.

| Word | What it fixes |
| --- | --- |
| `one`, `two`, `three`, … | The count. `one customer entered` is a count of one. `two customers entered` is a count of two |
| `some` | At least one. Under a universal subject, the referent may differ for each subject. The count is not fixed at one |
| `the` | The one entity already unique in the context. Not a number |
| `every` | Each member of the set. The subject quantifier has wide scope |

`Every customer inserts some card` means: for every customer, at least one card, and the cards may differ. `Every customer inserts one card` means: for every customer, the count of cards is one. `Every customer inserts the card` means: every customer inserts the card that the context has already made unique.

**Negation.** Three scopes have three writings.

| Scope | Shape | Example reading |
| --- | --- | --- |
| Verb | The subject stays in place. A negation marker applies to the verb | The customer did not enter |
| Subject quantifier | The whole subject is `no` + noun, and that subject stays first | No customer entered |
| Sentence | An operator applies to the whole clause | The clause is a false sentence |

`No` fused after the noun is the rejected inversion, not a fourth negation.

**Alphabet limit.** A vocabulary word uses only the 22 letters in `alphabet.md`. H, K, Q, W, and Y do not occur in those words. English words in this section name functions. They are not spellings.

A logical operator may also be written with an ASCII symbol, such as `&&`, `||`, `!`, or `~`. The symbol is technical notation, not a phonetic word. The verbal form, when one is chosen, uses only the 22 letters.

**Questions and commands.** A question or a command is marked twice: a particle before the clause, and final punctuation. The subject stays first after the particle. The verb does not move. Intonation is not the mark.

| Sentence | Shape |
| --- | --- |
| Statement | Subject first, and a final period |
| Question | Question particle, then the clause, then `?` |
| Command | Command particle, then the clause, then the command punctuation |

The particles and the command punctuation character are not chosen yet. Necessity (`must`) is a modal operator. It is not the command particle.

Observation, not a rule: a later grammar may also allow the question particle as a prefix on the verb, or next to the questioned term, so that its position selects which part is asked. That pattern is not adopted. The current rule is the particle before the whole clause, together with final punctuation.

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

The reading research is in `research/phase3_reading_accessibility.md`. A special font is not part of the language. Wider letter spacing, if used, is paired with wider word spacing. That is a display rule. A reading benefit is not claimed before a test.

## 11. Open Decisions

The following topics remain open:

- Nasal normalization rules.
- Exact treatment of consonant sequences.
- The written shape of the three time markers and the three aspect markers.
- Verb conjugation beyond time and aspect.
- The spelling of the hypothetical operator, the conditional, sentence negation, and the question and command particles.
- The command punctuation character.
- Subject and object marking beyond subject-first order.
- Prefix and suffix ordering.
- General sentence structure.
- Logical and semantic composition.
- Ontology structure.
- Treatment of grammatical exceptions.

These subjects should be developed systematically before the canonical dictionary is constructed.

---

**Current status:** Initial general framework. Specific grammatical rules remain under development.
