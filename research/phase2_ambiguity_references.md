# Apotelex — Phase 2: Ambiguity, Formal Languages, and Grammar Targets

**Document:** `research/phase2_ambiguity_references.md`
**Project:** Apotelex
**Version:** 0.1
**Status:** Complete
**Document language:** English

---

## 1. Objective

This document completes Phase 2 of `Language Engineering Project.md`: research languages and formalisms that reduce grammatical ambiguity, and turn that research into constraints for Apotelex.

It studies:

- Attempto Controlled English (ACE).
- Loglan.
- Lojban.
- The formal devices those projects actually use: construction rules, interpretation rules, morphology algorithms, parsing expression grammars, discourse representation structures, and first-order logic.

Phase 3 (dyslexia and reading accessibility) is out of scope here.

This document does not define Apotelex grammar, morphemes, a dictionary, or a parser.

## 2. Decisions this research must respect

Earlier project documents already fix the following. Phase 2 does not reopen them.

### 2.1. Three verb times

`linguistic_structure/syllables.md` §8 and `linguistic_structure/general_rules.md` §8.2 name three temporal distinctions for verb endings:

- Present.
- Past.
- Future.

`Language Engineering Project.md` §2.7 lists the same three times, and also lists aspect and mood as separate questions: completed, ongoing, repeated, hypothetical, and conditional.

The markers themselves are not chosen. Syllables only require that the eventual markers be phonetically legal, including the possibility that a verb ending adds a syllable-final consonant.

### 2.2. Other fixed constraints

From `alphabet.md`, `general_rules.md`, and the project plan:

- One standard letter represents one phoneme, and one phoneme has one standard spelling.
- The character É is the vowel /ɛ/. It is not a stress mark.
- Lexical stress does not distinguish words. Vowel length does not distinguish words.
- A standard word has no silent letter.
- A phonemic distinction has a written form.
- One lexical word has one concept and one grammatical category.
- A prefix or suffix has one documented function.
- Intonation must not create an undocumented lexical distinction.
- Dictionary construction waits until the semantic and grammatical rules exist.
- The future dictionary is an ontology of concepts and relations, not only a word list.

## 3. How to read the recommendations

Each later section separates four statuses:

| Status | Meaning |
| --- | --- |
| Fixed | Already decided in an earlier Apotelex document |
| Requirement | A constraint this phase adopts for later grammar work |
| Candidate | A concrete mechanism worth testing in Phase 5 or 6. Not approved |
| Rejected | A feature of a source language that Apotelex will not copy |

A requirement says what the grammar must achieve. A candidate says one way to achieve it.

## 4. Attempto Controlled English

### 4.1. What it is

ACE is a controlled subset of English developed at the University of Zurich since 1995. Version 6.7 was announced in 2013. Every ACE sentence is an English sentence, and most English sentences are not ACE sentences.

ACE is defined by two small rule sets:

- **Construction rules** decide which sentences are legal.
- **Interpretation rules** assign exactly one meaning to each legal sentence.

If a writer wants another meaning, the writer must rephrase. The language does not keep both readings.

The Attempto Parsing Engine (APE) maps an ACE text to a discourse representation structure (DRS). That DRS is a syntactic variant of first-order logic. From the DRS, tools export OWL, SWRL, RuleML, and TPTP. The reasoner RACE checks consistency and answers queries. AceRules can use more than one rule semantics, including stable models and strong negation.

Primary descriptions used here:

- ACE construction rules, interpretation rules, and the 6.7 troubleshooting guide: <https://attempto.ifi.uzh.ch/site/docs/>
- Fuchs, Kaljurand, and Schneider (2006), on ACE as knowledge representation.
- Hoefler (2004), *The Syntax of Attempto Controlled English*, an abstract grammar for ACE 4.0.
- Overview with examples: <https://en.wikipedia.org/wiki/Attempto_Controlled_English>

### 4.2. Vocabulary split

ACE keeps two vocabularies apart:

- **Function words and fixed phrases** are built in. Determiners, quantifiers, pronouns, coordinators, `if … then`, and phrases such as `it is false that` and `it is possible that` have fixed logical meaning.
- **Content words** come from an extendable lexicon: nouns, verbs, adjectives, adverbs. ACE does not know what a domain noun means. It knows the grammatical class and the logical skeleton around it.

Verbs are stored with a valency: intransitive, transitive, or ditransitive. The same English verb can sit in more than one class. ACE then requires a hyphenated particle (`look-up`, `apply-for`) so the class is visible in the spelling.

### 4.3. Sentence construction

A text is a sequence of declarative sentences that can share antecedents. Questions and commands are separate sentence types.

A simple sentence is:

```text
subject + verb + complements + adjuncts
```

Every sentence has a subject and a verb. Complements are required by the verb's valency. Adjuncts are optional.

Composite sentences are built by coordination, subordination, quantification, and negation.

Verified construction and interpretation behavior:

- Every noun phrase has a determiner or quantifier (`a`, `every`, `no`, `some`, `at least 5`, …). A bare plural such as `Women are human` is illegal. `Every woman is a human` is legal and universally quantified. `A woman is a human` is existentially quantified.
- The troubleshooting guide forbids every verb tense except the simple present. Verbs are third person, indicative. Passive is allowed and is defined as meaning the same thing as the active sentence with `by`.
- `and` coordinates sentences and like phrases. `or` coordinates sentences, verb phrases, and relative clauses. `and` binds more tightly than `or`. A comma can override that binding.
- A relative clause attaches in a determined way. `A customer inserts a card that is valid and opens an account` means that the customer opens the account. The card opens the account only if the relative pronoun is repeated: `that is valid and that opens an account`.
- `if … then` is the conditional. The condition comes first. The troubleshooting guide forbids a comma before `then`.
- Modality is separate from the conditional: `can` / `must`, and `it is possible that` / `it is necessary that`.
- Sentence subordination also includes `it is true that`, `it is false that`, `it is not provable that`, and verbs such as `believe`.
- A quantifier's scope runs to the end of the sentence, or to the end of its coordinated sentence. Writing the quantifiers in another order changes the scope. `Every customer inserts a card` is customer-wide. `There is a card that every customer inserts` is one shared card.
- Negation has several written forms with different scope: `does not` / `is not` on the verb phrase, `no` and `there is no` on a quantifier, `it is false that` on a whole sentence, and `it is not provable that` for negation as failure.
- Anaphoric reference uses definite noun phrases, pronouns, and variables. Proper names are always accessible and always name the same object. Another noun phrase is not accessible from outside a negation, a modal auxiliary, a subordinated sentence, a question, or a command. Interpretation rules then pick the accessible antecedent.
- Plurals are collective by default. `each of` forces a distributive reading.
- Yes/no questions and wh-questions end with `?`. A command is an addressee, a comma, an uncoordinated verb phrase, and `!`.
- The troubleshooting guide tells writers to keep sentences short, to give every action an agent, and to avoid stacking negation, quantification, and coordination in one sentence.

### 4.4. What ACE shows about formal grammar

Hoefler's abstract grammar uses syntactic features such as definite, existential, and universal on noun phrases, and wh-features on constituents. The implementation behind APE is a logic grammar, not an informal style guide. The important split is:

1. A surface grammar accepts or rejects the string.
2. A deterministic interpretation builds one DRS.
3. The DRS, not the English sentence, is what theorem provers see.

DRS is used because a text has cross-sentence anaphora. A first-order formula per isolated sentence would drop those discourse referents. First-order logic remains the export format for deduction.

### 4.5. Consequences for Apotelex

| ACE feature | Status in Apotelex | Reason |
| --- | --- | --- |
| Construction rules plus interpretation rules, one meaning per legal sentence | Requirement | Matches plan §1.7 and §2.9 |
| Closed function vocabulary with fixed logic, open content lexicon | Requirement | Matches the ontology plan and §2.6 |
| DRS-like discourse form, exportable to first-order logic | Requirement for the later semantic target | Reference across sentences needs discourse referents |
| Simple present as the only verb tense | Rejected | Present, past, and future are already required |
| English spelling, phrasal verbs, and hyphenation | Rejected | Conflicts with the one-letter-one-phoneme alphabet |
| One word allowed in several valency classes | Rejected | One word has one grammatical category. A different valency needs another word or a defined morphological transformation |
| Passive as a second surface order | Candidate for a later, explicit voice rule | Not adopted. If voice exists, it must be one defined transformation with one meaning |
| Surface order determines quantifier scope | Candidate | The requirement is that scope is written and unique. In-situ order and a prenex are both still open |
| Anaphor accessibility limits | Candidate | Strong model for plan §2.4. The pronoun inventory is not designed here |
| Separate written forms for verb negation, quantifier negation, and sentence negation | Requirement | Plan §2.5. These scopes must not share one marker |
| Negation as failure (`it is not provable that`) | Open | This is a reasoning mode, not a core sentence meaning |
| `if … then` as subordination, distinct from modality | Requirement | Conditional is not a verb tense. Possibility and necessity are not the conditional |
| `and` tighter than inclusive `or`, with an explicit grouper | Requirement | Plan §2.6 also requires exclusive or as its own operator. ACE `or` is not that operator |
| Questions and commands as marked sentence types | Requirement | Intonation must not be the only signal |
| Relative clause has one attachment host | Requirement | The host rule itself is a Phase 5 candidate. ACE's host is the immediately preceding nominal |
| Writer rephrases instead of the grammar keeping two readings | Requirement | |

## 5. Loglan

### 5.1. What it is

James Cooke Brown began Loglan in the 1950s as a logical language and as an instrument for testing the Sapir–Whorf hypothesis. The scientific test is not a goal of Apotelex. The grammatical design is.

The reference used here is Brown, *Loglan 1: A Logical Language*, revised fourth edition, HTML edition maintained by Randall Holmes:

<https://randall-holmes.github.io/Loglan/Loglan1/index.html>

The plan also points at Brown's 1960 *Scientific American* article. *Loglan 1* is the fuller statement of the grammar. The Institute's current description includes a parsing expression grammar for the language.

Loglan separates:

- **Predicate words**, which carry relational claims.
- **Little words**, which carry structure: tense, negation, conversion of argument places, connection, description, and quantification.
- **Names.**

A predicate is a claim with blanks. The blanks are arguments. `madzo` is the whole relation "… makes … out of …", not a bare noun and not a bare verb. Place count is part of the predicate: one-place through five-place predicates are described, and unused trailing places may be left unsaid. Brown treats that omission as an obviously incomplete claim, not as a second meaning of the word.

Chapter 2 designs word forms so a string can be resolved into words. The resolution uses pauses, stress, and the shapes of structure words, names, and predicates. That solution depends on phonology Apotelex has already refused or not yet approved. See §8.4 below.

### 5.2. Tense: `pa`, `na`, `fa`, and nothing

Chapter 3.6 states the rule that matters for Apotelex.

The bare predicate has no time in it. Time is an optional little word placed on the predicate:

- `pa` — past.
- `na` — present.
- `fa` — future.
- no tense word — a time-free claim.

Brown's example of the fourth value is the difference between `Da sucmi` ("X is a swimmer", a property with no event time) and a tensed sentence that locates an actual swimming event. He explicitly counts four simple tenses: `pa`, `na`, `fa`, or nothing. Compound tenses exist under the lexeme PA and are described as elaborations of these.

Tense sits outside the predicate. Conversion (`nu`, `fu`, `ju`) operates on the bare predicate, and tense applies to the result: `pa nu vedma`, not a fused "past participle" inside the root.

Negation (`no`) can sit before the tense word or before the predicate, and those positions are different claims. Chapter 3.9 starts from that distinction. Sentence negation and negative arguments are handled again in later chapters, so Loglan does not use one `no` for every scope.

Argument order can be retagged. Chapter 4 defines optional case tags. The predicate's place structure stays fixed while the spoken order changes.

### 5.3. Consequences for Apotelex

| Loglan feature | Status in Apotelex | Reason |
| --- | --- | --- |
| Content predicate kept free of time, with time as a separate operator | Requirement | Protects "one concept". Present, past, and future must not create three unrelated words |
| Three time operators: past, present, future | Fixed | Already required by syllables §8 and general rules §8.2. Loglan is independent confirmation that three operators are enough for speaker-relative time |
| Fourth, unmarked, time-free finite form | Rejected for finite verbs | Apotelex has committed to three verb distinctions. A silent fourth reading would be an unwritten distinction, which general rules §3.3 forbid. A timeless lexical root remains available because the root is not the finite verb |
| Optional omission of trailing arguments | Open | Loglan treats the omission as visible incompleteness. Apotelex still has to decide whether every place is obligatory in a finite sentence |
| One predicate word used as noun, verb, and adjective | Rejected | One grammatical category per word. The place-structure idea can survive as a property of the concept, with a morphological link between categories |
| Little-word grammar for negation, connection, and place conversion | Candidate | The requirement is one function per operator. The words are not adopted |
| Stress-and-pause word resolution | Rejected as a copy | Apotelex has no lexical stress. See §8.4 |
| Sapir–Whorf experimental program | Rejected | Outside the project |

## 6. Lojban

### 6.1. What it is

Lojban is the Logical Language Group's language, begun in 1987 after a split from the Loglan Institute. It keeps the predicate design and rebuilds the phonology, the lexicon, and the machine grammar. The reference used here is John Woldemar Cowan, *The Complete Lojban Language* (CLL):

<https://lojban.org/publications/cll/>

The maintained morphology and grammar are a parsing expression grammar. The current reference implementation is the `ilmentufa` PEG:

<https://github.com/lojban/ilmentufa>

Lojban's design claim is grammatical: a text has one syntactic parse. It does not claim that every content word is free of vagueness, and it does not claim that metaphorical modifier groups (`tanru`) are semantically obvious. Apotelex should copy the first discipline and refuse the second.

### 6.2. Morphology and the parse

Words fall into structure words (`cmavo`), predicate words (`brivla`: `gismu`, `lujvo`, `fuhivla`), and names (`cmevla`).

The morphology algorithm resolves a sound stream before the sentence grammar runs. In outline:

- A pause cannot occur inside a word. Some boundaries require a pause, including before a vowel-initial word and around names.
- A predicate word contains a consonant cluster. A structure word does not.
- Stress participates in the brivla definition. The PEG description uses penultimate stress on the brivla core.
- The scan is left to right and yields one division.

The sentence grammar then classifies structure words into syntactic classes (`selma'o`) such as PU, ZAhO, A, GA, NA, and UI. The historical machine grammar was a YACC grammar. The current official form is a PEG, which is deterministic by design: the first successful alternative is the parse.

Terminators can sometimes be omitted. The grammar still returns one parse. That default parse can group the sentence in a way the speaker did not intend. Lojban treats the elidable terminator as the repair. For Apotelex, a grammar that is unambiguous only after the writer remembers an optional closer is a weak repair. Required structure is the safer requirement.

### 6.3. Predicates, places, and roles

A `bridi` is a claim: one `selbri` (the predicate) and its `sumti` (the arguments). A root predicate (`gismu`) has a fixed place structure. `klama` is "x1 goes to x2 from x3 via x4 by means x5", not the English word "go".

Default place order is x1, x2, x3, …. The structure words `fa`, `fe`, `fi`, `fo`, and `fu` tag a place, so order can change without changing the role. `se` and related converters swap places on the predicate itself.

This is the strongest existing answer to plan §2.3. The subject, in the narrow sense of the first place, is identifiable from the place tag or from the default order. Lojban does not need the listener to guess from animacy or from real-world likelihood.

`tanru` stack predicates in front of a head, with a default left-grouping and with `ke` … `ke'e` to override it. The grouping can be parsed. The semantic contribution of each modifier is not fixed by the grammar. That is residual ambiguity, and it conflicts with plan §1.2, which requires each component to contribute a known semantic operation.

### 6.4. Time and aspect

CLL chapter 10 separates speaker-relative time from event-relative aspect.

Speaker-relative time is selma'o PU:

- `pu` — past.
- `ca` — present.
- `ba` — future.

Distance from the reference point is a different class, ZI (`zi`, `za`, `zu`). When time and space markers are combined, time is written first, so the combination has one order.

Aspect is selma'o ZAhO, an event contour. The CLL warns that PU and ZAhO must not be confused. The three contours that match plan §2.7 most directly are:

- `pu'o` — the event has not yet begun.
- `ca'o` — the event is in progress.
- `ba'o` — the event has ended.

Further contours mark the start (`co'a`), the stop (`co'u`), completion (`mo'u`), continuing after the natural end (`za'o`), achievement (`co'i`), pause (`de'a`), and resumption (`di'a`).

Repetition is again a different class. ROI markers, including `re'u`, count occasions. Interval properties (TAhE) mark habitual and similar patterns. These attach in a fixed order inside one tense complex: interval property, then event contour.

A bare bridi has no PU marker. As in Loglan, the untensed claim does not locate the event in the speaker's past, present, or future. Aspect markers, when present, do make a definite claim about the event's contour.

Tense and aspect words are grammatically parallel to modal operators, but the CLL keeps their semantics distinct. A modal such as `mu'i` fills a place of an underlying predicate ("motivated by"). A tense locates the event relative to a reference point. Attitude words (selma'o UI) sit outside the truth-conditional claim.

### 6.5. Connection, quantification, negation

CLL chapter 14 builds logical connectives from four vowels, with a separate word shape for each grammatical level (sentence, predicate, argument, and others). The four basic functions are and, inclusive or, if and only if, and whether-or-not. Negation on either side of a connective produces the other truth functions. Exclusive or is one of those derived functions. It is not left to context.

The same connective meaning uses different word classes at different syntactic levels, because Lojban refuses to let one shape connect unlike constituents. That is a direct answer to plan §2.2.

Quantifiers include `ro` (each), `su'o` (at least one), `no` (none), and numerical `pa` (exactly one). A prenex (`roda zo'u …`) gives a quantifier scope over the following claim. Quantified descriptions also have an inner and an outer quantifier. Some of those inner quantifiers are implicit on the descriptor (`le` versus `lo`). Implicit quantifiers are exactly the sort of unwritten distinction Apotelex's general rules resist. The explicit quantifier inventory is the useful part. The implicit defaults are not.

Bridi negation (`na`) and scalar negation are different operators. Moving a negation across a prenex quantifier inverts that quantifier. Scope is computable because the position of `na` is part of the syntax.

### 6.6. Consequences for Apotelex

| Lojban feature | Status in Apotelex | Reason |
| --- | --- | --- |
| One syntactic parse, produced by a deterministic grammar | Requirement | Phase 13 can implement it. Phase 2 only fixes the target |
| Morphology resolved before sentence structure | Requirement | A parser cannot guess word boundaries |
| Cluster-and-stress morphology | Rejected as a copy | No lexical stress, and consonant clusters are still unapproved |
| Fixed place structure, with explicit place tags when order changes | Candidate | Best existing model for plan §2.3. The tag inventory is not adopted |
| Unmarked metaphorical `tanru` | Rejected | Grouping would be parseable and meaning would not. Compounds need a defined semantic operation |
| PU trio `pu` / `ca` / `ba` separate from the predicate | Requirement, already matched by the three Apotelex times | Confirms the syllables decision |
| Untensed bridi as a normal finite claim | Rejected | Same reason as Loglan's bare predicate. The three times are overt on the finite verb |
| ZAhO aspect orthogonal to PU time | Requirement | Completed, ongoing, and not-yet-begun are aspect. They must not be fused into the three tense endings |
| ROI/TAhE repetition orthogonal to both | Requirement | "Repeated" in plan §2.7 is not a fourth tense |
| A large aspect inventory beyond ongoing, completed, and repeated | Open | `co'a`, `co'u`, `za'o`, and the rest stay available as later distinctions if a semantic need is shown |
| Modal operators distinct from tense | Requirement | Aligns with ACE modality |
| Attitude particles inside the core language | Rejected | They do not change the truth-conditional claim. A scientific register can omit them |
| Connectives closed under truth functions, exclusive or included, one shape per syntactic level | Requirement | Plan §2.6 |
| Explicit quantifiers, including all, at least one, none, and exactly one | Requirement | Plan §2.6 |
| Implicit quantifiers on descriptors | Rejected | Unwritten semantic distinction |
| Prenex as the scope tool | Candidate | Alternative to ACE's surface-order scope. Phase 5 chooses one |
| Elidable terminators as the main grouping repair | Rejected | Omission must not be the normal way to get the intended grouping |

## 7. Formal grammar, mapped to these projects

Plan §2.9 lists techniques. Phase 2 records what each one is for. It does not choose an implementation.

| Technique | Use in the sources | Role for Apotelex |
| --- | --- | --- |
| Construction rules | ACE surface syntax. Loglan and Lojban word-class grammar | The future grammar document. A string is legal or it is not |
| Interpretation rules | ACE, one meaning per legal sentence. Lojban place structures and connective truth tables | Required companion of the grammar. Syntax alone does not state scope, anaphora, or quantifier meaning |
| Deterministic parser: PEG or a logic grammar (DCG) | Current Lojban and Loglan PEGs. APE's Prolog grammar. Hoefler's feature-based abstract grammar | Target for Phase 13. A PEG commits to one alternative at each choice. That matches "one structural interpretation" |
| Context-free grammar | The core of all three syntaxes, before features and semantic actions | Acceptable as the description language. Left recursion and ambiguity must be eliminated or resolved by a stated rule |
| Discourse representation structure | ACE's actual semantic target | Required shape of the cross-sentence meaning. Anaphora needs referents that survive the sentence boundary |
| First-order logic | Export from the ACE DRS. The connective and quantifier core of Loglan and Lojban | Required export for later deduction. It is a bad store for the discourse itself |
| Attribute grammar | Hoefler's features (definite, existential, universal, wh) are a small step in this direction | Candidate for passing agreement and scope features through the parse. Not the first formalism to write |
| Type system | Not the surface grammar of these languages. OWL export from ACE is a restricted type-like ontology | Later check on the ontology in Phase 4 and Phase 10. A sentence can be syntactically legal and still combine concepts of the wrong sort |
| Semantic validation | RACE on ACE texts. Lojban has no single official theorem prover inside the language definition | Phase 13–14 work, after the logical form exists |
| Parsing algorithm as a research topic | Already settled in practice by PEG and chart/DCG parsing | No separate research project. Pick a deterministic grammar when Phase 5 is written |

The stack this phase requires, when grammar work begins, is:

```text
written sentence
  → deterministic word segmentation
  → one syntactic parse
  → one discourse representation
  → first-order export for deduction
```

Word segmentation cannot wait for the sentence parser. ACE can lean on English spaces and a lexicon. Lojban cannot, so it resolves words from phonology. Apotelex writing already separates words. Speech still needs a rule that does not use stress.

## 8. Requirements for Apotelex

### 8.1. Tense, aspect, and time

This is the point where the new research meets the syllables decision.

**Fixed.** A finite verb is in exactly one of three times: present, past, or future. The marker is grammatical material added to a time-free root. The root's concept does not change with the time. The three markers are still unnamed. Their syllable shape is still open, including a possible final consonant.

**Requirement.** The finite verb writes its time. There is no fourth, unmarked finite reading. Loglan and Lojban allow that fourth reading. Apotelex does not, because an unmarked time would be an unwritten distinction between "present" and "time not claimed".

**Fixed.** Aspect is not part of those three endings. Three aspect markers are required. Their shapes are not chosen. The record is `general_rules.md` §8.2.

| Plan §2.7 item | Classification | Writing |
| --- | --- | --- |
| Past, present, future | Tense. Fixed | Exactly one, always written on the finite verb |
| Ongoing | Aspect. Fixed | Separate marker. The event is in progress at the chosen time |
| Completed | Aspect. Fixed | Separate marker. The event has reached its end by the chosen time |
| Repeated | Aspect. Fixed | Separate marker. The event happens on more than one occasion. Not a fourth tense |
| Hypothetical | Mood. Fixed | A particle before the clause. It does not assert actuality. Time and aspect inside stay ordinary. A hypothetical conditional is the particle before `if … then` |
| Conditional | Logic. Fixed | `if … then`, and `if not … then`, outside the clause. Not a verb ending |

**Requirement.** If an aspect marker is absent, the sentence does not claim completion, continuation, or repetition. It claims only the event at the chosen tense. That default is not a fourth tense.

**Rejected as extra markers.** English perfect and perfect progressive. Present + completed covers the completion reading of the present perfect. Past + completed covers a factual past perfect. Perfect progressive is ongoing over a written interval that begins before the reference point. Comrie (1976) separates perfect from perfective. Dahl (1985) treats the English perfect progressive as a language-specific combination, not a category that needs its own morpheme. Lojban builds the same readings by combining PU time with ZAhO aspect instead of adding a fused tense.

**Requirement.** Possibility and necessity are modal operators. They are not tenses, aspects, or conditionals.

**Candidate, not a morpheme.** Aspect markers are additional grammatical material with their own attachment rules. They are not fused into the tense ending, because syllables still have to budget final consonants for three tense endings first. Whether aspect is a suffix, a prefix, or a separate particle is Phase 6.

**Rejected.** English-style fused forms such as one ending that means "past and completed" or "present and ongoing". ACE's ban on every tense but the simple present.

### 8.2. Lexical and grammatical ambiguity

**Requirement.** Function words are a closed class with one logical function each. Content words are an open class. A content word has one category and one concept.

**Requirement.** A relational concept has a fixed list of places. Using the concept in another category is a defined morphological transformation, not a second reading of the same word.

**Requirement.** A modifier constructs a new concept only by a documented operation. Unmarked modifier stacks are not legal.

**Requirement.** Each legal sentence has one syntactic parse and one interpretation rule for scope, attachment, and anaphora. A second meaning requires a second sentence.

### 8.3. Roles, order, reference, negation, and quantity

**Fixed.** The subject comes first inside a clause. `if … then` and `if not … then` join clauses. Hypothesis, question, and command are particles before the clause. Placing a quantifier after its noun is illegal. The record is `general_rules.md` §8.3.

**Requirement.** A relative clause and a modifier have one legal host.

**Fixed.** A question or a command has a particle before the clause and final punctuation. The subject stays first. Verb-fronting is rejected. Necessity is not the command particle. A particle prefixed to the verb, or placed on the questioned term, is recorded only as a later option. The record is `general_rules.md` §8.3.

**Candidate.** ACE accessibility: a referent inside negation, modality, a subordinate clause, a question, or a command is not available outside that domain unless a later rule names an exception. Proper-name identity across a text is a useful special case.

**Fixed.** Three negation scopes have three writings: verb negation under a subject that stays first, a subject whose quantifier is `no`, and an operator on the whole clause. Postposing `no` after the noun is illegal. The record is `general_rules.md` §8.3.

**Fixed.** `one` is the number 1, not a definite article. English `a` and `an` have no word, because a count of one is already `one`. `the` is the entity already unique in the context. `some` is at least one and may vary under a universal subject. The subject quantifier has wide scope. A counted noun writes its number. Implicit quantifiers are rejected. `at most one`, `only if`, and `if and only if` remain to be given spellings in the grammar phase. The record is `general_rules.md` §8.3.

**Requirement.** Conjunction, inclusive disjunction, and exclusive disjunction are different operators. Precedence is stated. A grouping override is a written operator, not an optional comma.

### 8.4. Word boundaries and the syllable budget

**Requirement.** Written words are already separated. The segmentation rule for writing can be the space, once the orthography says that a space is the only word boundary and that spaces do not occur inside a word.

**Rejected.** Copying Lojban or Loglan spoken resolution. Both use stress, and Lojban uses consonant clusters as the signature of a content word. Apotelex has abolished lexical stress and has not approved clusters.

**Open.** The spoken boundary. It has to be designed with syllables, and it cannot be stress.

**Requirement for syllables, still without approving a coda.** The three tense endings are the first morphological customers of the coda inventory. Aspect, mood, and logical operators should be planned as separate material so they do not each demand another final consonant on the same syllable. Nasal normalization stays undecided. Nothing in ACE, Loglan, or Lojban chooses it.

### 8.5. Ontology

**Requirement.** The later lexical database stores concepts, place structures, and relations between concepts. Function words are specified by the grammar, not discovered by mining source dictionaries.

**Requirement.** An imported source word does not enter the canonical vocabulary with its source ambiguity. ACE's split is the model: the logical skeleton is fixed by the language, and the domain concept is defined by Apotelex.

**Open.** The schema, the definition policy, and the type constraints on concept combination. Those are Phases 4 and 10.

## 9. What Phase 2 does not decide

- The spelling or the phonemes of the three tense markers.
- The inventory of aspect markers beyond the three plan categories ongoing, completed, and repeated.
- The spelling of clause operators and of the question and command marks. Subject-first order is fixed.
- The pronoun system.
- Prenex versus in-situ quantifiers.
- Whether trailing predicate places may be omitted.
- Voice.
- Mathematical notation.
- Any change to `alphabet.md` or any approval of a syllable shape.
- Dyslexia and typography.
- A parser, a lexicon, or dictionary processing.

## 10. Phase status and next work

Phase 2 is complete. The requirements in §8 bind later phases. The candidates do not. Vocabulary spellings from this phase use only the 22 letters in `alphabet.md`. H, K, Q, W, and Y are not among them. English glosses are not spellings. ASCII operator symbols are not phonetic words.

The development sequence in the project plan continues at Phase 3: reading accessibility. Phase 4 then writes the semantic rules, using §8.2 and §8.5. Phase 5 writes the grammar, using §8.1 and §8.3. Phase 6 chooses affix shapes under the syllable budget in §8.4.

## 11. Sources

1. Attempto project documentation: construction rules, interpretation rules, troubleshooting guide, syntax report, and lexicon specification. <https://attempto.ifi.uzh.ch/site/docs/>
2. Fuchs, N. E., Kaljurand, K., and Schneider, G. (2006). *Attempto Controlled English Meets the Challenges of Knowledge Representation, Reasoning, Interoperability and User Interfaces.*
3. Hoefler, S. (2004). *The Syntax of Attempto Controlled English: An Abstract Grammar for ACE 4.0.* <https://attempto.ifi.uzh.ch/site/pubs/papers/hoefler2004theSyntax.pdf>
4. Attempto Controlled English overview. <https://en.wikipedia.org/wiki/Attempto_Controlled_English>
5. Brown, J. C. *Loglan 1: A Logical Language*, revised fourth edition, especially Chapter 3.6. <https://randall-holmes.github.io/Loglan/Loglan1/chap3.html>
6. Brown, J. C. (1960). "Loglan". *Scientific American.* Cited in the project plan. The grammatical claims used above are taken from *Loglan 1*, not reconstructed from the article.
7. Cowan, J. W. *The Complete Lojban Language.* Chapter 10 (PU, ZI, ZAhO, ROI) and Chapter 14 (connectives). <https://lojban.org/publications/cll/>
8. Lojban PEG morphology and grammar, `ilmentufa`. <https://github.com/lojban/ilmentufa>
9. Apotelex: `Language Engineering Project.md` §§2–3 and §10; `linguistic_structure/alphabet.md`; `linguistic_structure/general_rules.md` §§3–8; `linguistic_structure/syllables.md` §8.

---

**Current status:** Phase 2 complete. Requirements in §8 are in force for later specification. No morpheme, syllable shape, or dictionary entry is approved by this document.
