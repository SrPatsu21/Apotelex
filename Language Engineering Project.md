# Language Engineering Project
## Project Planning and Design Specification

**Status:** Initial planning  
**Document language:** English  
**Project type:** Constructed language (Apotelex)  
**Primary objective:** Develop a precise, systematic, accessible, and logically structured language.

---

# 1. Project Philosophy

The language will be designed around the following fundamental principles.

## 1.1. Semantic Unambiguity

Every word must represent a clearly defined concept.

- Different concepts must have different lexical representations.
- A word must not have unrelated meanings.
- A word must have exactly one grammatical category.
- Context should not be required to determine the fundamental meaning of a word.
- Ambiguous expressions must be prevented through vocabulary, morphology, and grammar rules.

## 1.2. Semantic Composition

Complex words should be constructed from smaller meaningful components.

- Prefixes and suffixes must have explicitly defined functions.
- Compound words should follow predictable composition rules.
- Each component must contribute a known semantic operation.
- Word formation should be systematic and reproducible.
- New concepts should preferably be constructed from existing roots rather than invented independently.

## 1.3. Phonetic Simplicity

The writing system should have a consistent relationship between written characters and spoken sounds.

- Each grapheme should represent one defined phoneme.
- Redundant characters and spelling combinations should be eliminated.
- Pronunciation should be predictable from spelling.
- Word boundaries must be unmistakable.
- Phonetic rules must be consistent across all words.

## 1.4. Learning Accessibility and Dyslexia Considerations

The language should be designed to minimize unnecessary reading and decoding difficulties.

This must be considered during the development of the writing system, vocabulary, morphology, and grammar.

Areas to investigate:

- Consistent grapheme-to-phoneme correspondence.
- Reduced spelling irregularities.
- Clear visual distinction between characters.
- Avoidance of unnecessary character combinations.
- Predictable word construction.
- Consistent syllable structures.
- Controlled word length.
- Clear separation between words.
- Predictable grammatical markers.
- Reduced cognitive load when interpreting sentences.
- Consistent visual presentation and text formatting.

The project should investigate scientific research concerning dyslexia and reading accessibility.

Design decisions must be evaluated through actual reading and comprehension tests rather than assumptions about what is dyslexia-friendly.

The objective is not to claim that the language can eliminate dyslexia-related difficulties, but to investigate whether a more systematic linguistic structure can reduce certain barriers.

## 1.5. Learning Simplicity

The language should be relatively easy to learn and use.

- Regular grammatical rules.
- Minimal exceptions.
- Predictable word formation.
- Consistent pronunciation.
- Explicit grammatical relationships.
- No unnecessary irregularities.

## 1.6. Philosophical and Scientific Precision

The language must be capable of expressing complex concepts without relying on subjective interpretation.

It should support:

- Philosophy.
- Mathematics.
- Physics.
- Computer science.
- Formal logic.
- Scientific communication.
- Abstract reasoning.

The vocabulary must distinguish concepts that natural languages frequently group under the same word.

## 1.7. Linguistics and Formal Logic

A fundamental objective is to bring natural language structures closer to formal logic.

The language should eventually support:

- Explicit semantic structures.
- Formal grammatical rules.
- Predictable interpretation.
- Logical relationships between statements.
- Explicit negation.
- Explicit quantification.
- Explicit conditions.
- Explicit subjects and agents.
- Computer-based parsing.
- Conversion into formal logical representations.

Ideally, a sentence should have one valid structural interpretation.

---

# 2. Ambiguity Prevention — Mandatory Before Dictionary Construction

**This section is a prerequisite for dictionary development.**

No dictionary construction or large-scale vocabulary generation should begin until the fundamental ambiguity rules have been investigated and documented.

Ambiguity cannot be eliminated through vocabulary alone. Grammar, morphology, sentence structure, reference, and discourse must also be considered.

The project must investigate and define the following areas.

## 2.1. Lexical Ambiguity

Determine whether a word can have:

- Multiple meanings.
- Multiple grammatical categories.
- Multiple interpretations depending on context.
- Figurative meanings.
- Idiomatic meanings.

Initial design principle:

One word = one concept = one grammatical category.

Whether a single concept may have multiple carefully distinguished definitions remains an open research question.

## 2.2. Grammatical Ambiguity

Investigate how to prevent sentences from having multiple valid grammatical interpretations.

Questions to resolve:

- Can word order change?
- Must grammatical roles be explicitly marked?
- How are subjects and objects distinguished?
- How are modifiers associated with words?
- How are subordinate clauses constructed?
- How are questions represented?
- How are commands represented?
- How are compound sentences structured?

## 2.3. Subject and Agent Identification

The subject should be identifiable quickly and reliably.

Investigate a system using prefixes, suffixes, or other grammatical markers to identify:

- Subject.
- Object.
- Agent.
- Recipient.
- Possessor.
- Other grammatical roles.

A particularly important objective is to make the subject explicit without requiring long or complicated expressions.

## 2.4. Reference and Pronouns

Define how the language identifies entities across sentences.

Investigate:

- Pronoun reference.
- Repeated references.
- Multiple entities of the same category.
- Demonstratives.
- Possessive references.
- Ambiguous antecedents.

The reader should always be able to determine which entity a reference identifies.

## 2.5. Negation

Negation must have a formally defined scope.

Investigate:

- Word-level negation.
- Sentence-level negation.
- Double negation.
- Negation of properties.
- Negation of relationships.
- Negative quantification.

Prefixes and suffixes may be used to express negation, provided their meaning and scope are unambiguous.

## 2.6. Quantification and Logical Relationships

Define explicit mechanisms for expressing:

- All.
- Some.
- None.
- Exactly one.
- At least one.
- At most one.
- If.
- Only if.
- If and only if.
- And.
- Or.
- Exclusive or.
- Unless.
- There exists.
- For every.

The language must distinguish logical operations that natural languages frequently express ambiguously.

## 2.7. Tense, Aspect, and Time

Investigate how to distinguish:

- Past.
- Present.
- Future.
- Completed actions.
- Ongoing actions.
- Repeated actions.
- Hypothetical actions.
- Conditional actions.

Time references should have predictable interpretations.

## 2.8. Sentence Structure

Determine whether sentences should follow a fixed structure or use explicit grammatical markers.

The objective is to ensure that sentence interpretation does not depend on arbitrary assumptions.

## 2.9. Formal Verification

Investigate whether grammatical rules can be represented as formal constraints.

Potential techniques:

- Context-free grammars.
- Attribute grammars.
- Formal semantics.
- Predicate logic.
- First-order logic.
- Parsing algorithms.
- Type systems.
- Semantic validation.

Eventually, every valid sentence should be parseable into a predictable structural representation.

---

# 3. Scientific and Linguistic References

Before defining the grammar, research existing projects that attempted to construct languages with reduced or eliminated ambiguity.

These references should be studied before creating our own rules.

Phase 2 of that research is complete in `research/phase2_ambiguity_references.md`. The requirements in that document bind later grammar work. Present, past, and future stay the three verb times already named in `linguistic_structure/syllables.md`.

## 3.1. Attempto Controlled English (ACE)

**Priority: Very High**

Attempto Controlled English is a controlled subset of English designed for precise knowledge representation and formal reasoning.

It is particularly relevant because:

- It has a formally defined grammar.
- It restricts constructions that introduce ambiguity.
- Sentences can be translated into first-order logic.
- It supports computer-based parsing.
- It connects linguistic expressions with formal representations.

Research references:

- Fuchs, N. E., Kaljurand, K., and Schneider, G. (2006). *Attempto Controlled English Meets the Challenges of Knowledge Representation, Reasoning, Interoperability and User Interfaces.*
- Fuchs, N. E., Schwitter, R. (1996). *Attempto Controlled English: A Seemingly Informal Bridgehead in Formal Territory.*
- Hoefler, S. (2004). *The Syntax of Attempto Controlled English: An Abstract Grammar for ACE 4.0.*

Resources:

- https://attempto.ifi.uzh.ch/
- https://attempto.ifi.uzh.ch/site/pubs/

## 3.2. Loglan

**Priority: High**

Loglan was designed by James Cooke Brown with the objective of creating a logical language.

Investigate:

- Its relationship with predicate logic.
- Its grammatical structure.
- Its phonetic system.
- Its approach to ambiguity.
- Its vocabulary construction.

Reference:

- James Cooke Brown, *Loglan* (1960), Scientific American.

## 3.3. Lojban

**Priority: Very High**

Lojban developed from the Loglan project and is one of the most relevant existing constructed languages for this project.

Investigate:

- Predicate-based grammar.
- Explicit grammatical relationships.
- Morphological rules.
- Phonetic spelling.
- Word-boundary identification.
- Logical operators.
- Quantification.
- Formal grammar validation.

Reference:

- John Woldemar Cowan, *The Complete Lojban Language.*

Resource:

- https://lojban.org/publications/cll/

## 3.4. Dyslexia and Reading Research

**Priority: Very High**

Research should focus on the cognitive and linguistic aspects of reading, not only typography.

Investigate:

- Phonological processing.
- Orthographic consistency.
- Grapheme recognition.
- Visual crowding.
- Word recognition.
- Reading fluency.
- Working memory.
- Morphological processing.
- Reading comprehension.

Research must distinguish between interventions with demonstrated benefits and design assumptions that have not been validated.

Phase 3 of that research is complete in `research/phase3_reading_accessibility.md`. A special font is not part of the language. Letter spacing, when increased, is increased together with word spacing. That is a display rule.

---

# 4. Source Languages

The language will use existing languages as sources of vocabulary, linguistic structures, and conceptual roots.

The objective is not to directly combine their grammatical systems, but to identify useful properties and incorporate them into a new, consistent structure.

## 4.1. Latin

**Role: Conceptual roots and word formation**

Reasons for inclusion:

- Extensive historical vocabulary.
- Rich derivational morphology.
- Prefixes and suffixes.
- Established terminology in philosophy and science.
- Useful roots for abstract concepts.

## 4.2. German

**Role: Compound word construction**

Reasons for inclusion:

- Productive compound formation.
- Ability to combine concepts into larger expressions.
- Useful vocabulary for philosophical and abstract concepts.
- Interesting morphological structures.

Example:

*Weltanschauung* — a combination of the concepts of world and worldview.

## 4.3. English

**Role: Practical vocabulary and accessible roots**

Reasons for inclusion:

- Large vocabulary.
- Many short and familiar words.
- Useful everyday terminology.
- Some words may be preserved when they satisfy the project's rules.

English spelling and pronunciation irregularities must not be inherited automatically.

## 4.4. Greek

**Role: Philosophy, science, mathematics, and terminology**

Reasons for inclusion:

- Extensive philosophical vocabulary.
- Important scientific roots.
- Historical mathematical terminology.
- Useful conceptual distinctions.
- Rich word-forming elements.

Additional requirement:

The Greek alphabet should be retained for mathematical notation and symbolic naming.

This does not mean that the language itself must use the Greek alphabet. The primary writing system will remain the Western Latin alphabet.

## 4.5. Turkish

**Role: Agglutinative morphology and grammatical markers**

Turkish is particularly interesting because it uses agglutination.

Agglutination means that grammatical and semantic elements can be attached to a root in a systematic sequence.

For example, a root can receive separate suffixes that express grammatical information.

This is relevant to our project because we want to investigate:

- Prefix-based and suffix-based word formation.
- Explicit subject marking.
- Explicit grammatical roles.
- Negation through morphological elements.
- Predictable transformations of roots.
- Construction of complex concepts from smaller components.

Important distinction:

We are not necessarily adopting Turkish grammar. We are studying its morphological principles and deciding which ones can be adapted.

One specific objective is to investigate whether a subject marker can be attached to a word or verb so that the subject becomes identifiable immediately.

## 4.6. Finnish

**Role: Grammar and morphological organization**

Research pending.

Potential areas of interest:

- Case systems.
- Grammatical relationships.
- Morphological regularity.
- Word formation.
- Sentence structure.

No decision to incorporate Finnish structures should be made before researching them.

---

# 5. Dictionary Acquisition

The primary objective is to acquire a large multilingual lexical database that can be analyzed and processed programmatically.

## 5.1. Primary Source: Wiktionary / Wiktextract

**Selected source: Wiktextract**

Resources:

- https://github.com/tatuylonen/wiktextract
- https://kaikki.org/dictionary/rawdata.html

Wiktextract extracts structured linguistic information from Wiktionary and provides it in machine-readable formats.

The project will use the English Wiktionary dataset as its initial data source.

Reasons for selection:

- Contains entries from hundreds of languages.
- Provides definitions in English.
- Includes grammatical information.
- Includes etymological information.
- Includes pronunciation data.
- Provides examples and additional linguistic metadata.
- Supports automated processing.

Current downloaded dataset:

- Approximate compressed size: 2.9 GB.
- Format: JSONL.
- Compression: GZIP (`.gz`).

The original archive must be preserved without modifications.

The dataset will be processed locally using Python.

## 5.2. Data Structure and Processing

The original Wiktextract data must remain separate from the project's own dictionary.

Two distinct data layers should be maintained:

**Layer 1 — Raw Linguistic Data**

Contains the original extracted information from Wiktionary.

No semantic restrictions from the new language should be applied to this layer.

Its purpose is to preserve the source material for research and comparison.

**Layer 2 — Project Lexical Database**

Contains selected and processed concepts that may eventually become part of the new language.

This layer must follow the project's semantic, grammatical, and morphological rules.

The project's lexical database should not inherit unnecessary ambiguities from source languages.

## 5.3. Copyright and Licensing

Wiktionary licensing reference:

https://en.wiktionary.org/wiki/Wiktionary:Copyrights

The referenced copyright page contains a warning that it is outdated and unofficial. Therefore, it must not be treated as the sole authoritative licensing document.

Relevant official reference:

https://foundation.wikimedia.org/wiki/Terms_of_Use

Wiktionary text is generally made available under:

- Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- GNU Free Documentation License (GFDL).

The project must distinguish between:

- Individual words and linguistic facts.
- Original definitions written by contributors.
- Examples and quotations.
- Etymological descriptions.
- Other third-party materials.

The fact that individual words and concepts are not generally protected by copyright does not mean that copied definitions and other creative expressions can be freely redistributed.

Important requirements:

- Preserve source attribution.
- Record original source URLs whenever possible.
- Record the applicable licenses.
- Distinguish original project definitions from imported definitions.
- Record whether imported content has been modified.
- Review ShareAlike obligations before distributing adapted material.

The Wiktextract software itself is MIT licensed, but this does not automatically change the licensing of the extracted Wiktionary content.

## 5.4. Data Collection Requirements

For the original dataset:

- Preserve the original archive.
- Record the download date.
- Record the dataset version or source dump date.
- Record the original download URL.
- Record the license information.
- Preserve attribution information.
- Record the file checksum when possible.

No source data should be permanently discarded during the initial processing stage.

The canonical dictionary must only be constructed after the project's semantic and grammatical rules have been established.

---

# 6. Dictionary Data Structure

The project will eventually create its own unified lexical database.

The database should use JSON or JSONL to allow processing by software and artificial intelligence systems.

## 6.1. Initial Schema

The following structure is provisional and subject to revision.

The proposed structure intentionally avoids unnecessary arrays and identifiers.

A lexical entry should contain:

- One lexical word.
- One grammatical category.
- One canonical definition.
- One or more source languages, if applicable.

Example:

```json
{
  "source_languages": [
    "English"
  ],
  "word": "light",
  "part_of_speech": "noun",
  "pronunciation": {
    "ipa": "/laɪt/"
  },
  "definition": {
    "meaning": "Visible electromagnetic radiation",
    "meaning_in_target_language": null,
    "domain": "physics",
    "examples": [
      "Sunlight illuminates the room."
    ]
  }
}
```

## 6.2. Semantic Restrictions

The following principles are proposed for the new language:

1. A lexical word must represent exactly one concept.
2. A lexical word must belong to exactly one grammatical category.
3. A lexical word must have exactly one canonical definition.
4. Different concepts must have different lexical words.
5. Prefixes and suffixes may create new concepts through explicitly defined semantic operations.
6. Every concept must have a unique representation in the canonical vocabulary.

A word must not simultaneously function as a noun, verb, adjective, or another grammatical category.

If a concept requires a different grammatical function, a separate lexical representation or a formally defined morphological transformation must be used.

## 6.3. Definition Policy — Open Research Question

The definition system requires further investigation.

The initial preference is:

**One lexical word = one concept = one canonical definition.**

However, the meaning of a concept and its textual definition are not necessarily the same thing.

A concept may require additional descriptive information without introducing additional meanings.

Questions to investigate:

- Can one concept have multiple valid descriptions?
- How should borderline cases be represented?
- How should abstract concepts be defined?
- How can definitions avoid circular references?
- Should definitions use only previously established concepts?
- How should concepts with continuous properties be represented?
- How should relationships between similar concepts be documented?

The objective is to distinguish between multiple descriptions of the same concept and genuinely different concepts.

This policy must be finalized before large-scale dictionary construction.

---

# 7. Alphabet, Writing System, and Phonetics

## 7.1. Writing System

**Initial decision: Western Latin alphabet.**

The language will use a modified version of the existing Latin alphabet.

A completely new writing system is not currently planned.

The final character inventory has not yet been defined.

## 7.2. Alphabet Definition

The first step is to determine which characters will exist in the language.

This decision must be made before selecting the final phonetic inventory.

The project must investigate:

- Which letters should be retained.
- Which letters should be removed.
- Which new characters, if any, are necessary.
- Whether uppercase and lowercase forms are needed.
- Whether diacritics should be permitted.
- Whether every character should have exactly one sound.
- Whether different characters can represent the same sound.

The alphabet should be as simple and consistent as possible.

## 7.3. Phonetic Combinations

After defining the alphabet, determine which combinations of characters and sounds are permitted.

Investigate:

- Consonant combinations.
- Vowel combinations.
- Diphthongs.
- Syllable construction.
- Permitted consonant clusters.
- Word beginnings and endings.
- Sound transitions.
- Pronunciation consistency.

The objective is to establish a complete set of valid character combinations and their corresponding sounds.

No arbitrary pronunciation rules should exist.

## 7.4. Redundant Character Elimination

Redundant letters and spelling combinations should be eliminated.

Examples to investigate:

| Existing spelling | Issue |
|---|---|
| PH and F | Can represent the same sound |
| C and K | Can represent the same sound |
| QU | May be replaceable by a simpler combination |
| X | Can represent multiple consonant sounds |
| TH | Represents two distinct English phonemes |

These are examples for analysis, not final decisions.

The new alphabet must not inherit English spelling conventions automatically.

## 7.5. IPA as a Reference Tool

The International Phonetic Alphabet (IPA) will be used as a reference when documenting and studying sounds.

Reference:

https://www.internationalphoneticassociation.org/IPAcharts/IPA_chart_orig/IPA_charts.html

However, the IPA will not determine the alphabet or the phonetic inventory.

The project's own alphabet and permitted sound combinations must be defined first.

Afterward, IPA notation can be used to document the pronunciation of each character and valid combination.

## 7.6. Future Phonetic Specification

A separate specification should eventually define:

- Character-to-sound correspondence.
- Permitted consonants.
- Permitted vowels.
- Permitted diphthongs.
- Valid sound combinations.
- Syllable structure.
- Stress rules.
- Word-boundary rules.
- Pronunciation rules.
- Any permitted exceptions.

The final objective is to make pronunciation completely predictable from written form.
---

# 8. Mathematical and Symbolic System

Mathematics will have its own formal specification.

This specification must be developed before dictionary construction.

The project should investigate:

- Number representation.
- Numerical bases.
- Arithmetic operators.
- Mathematical notation.
- Variable naming.
- Greek alphabet usage.
- Logical symbols.
- Symbolic composition.
- Relationships between linguistic and mathematical notation.

Octal and hexadecimal systems are potential subjects of investigation.

The numerical base has not yet been selected.

The mathematical system must remain logically consistent with the language without requiring the alphabet size to equal the numerical base.

---

# 9. Linguistic Architecture and Prefix/Suffix System

The language should prioritize systematic morphological construction.

## 9.1. Prefixes

Prefixes may be used to modify the semantic properties of roots.

Potential functions:

- Negation.
- Opposite properties.
- Subject identification.
- Logical operations.
- Concept classification.
- Temporal relationships.

## 9.2. Suffixes

Suffixes may be used to construct new concepts or specify grammatical information.

Potential functions:

- Subject identification.
- Object identification.
- Agent identification.
- Recipient identification.
- Temporal marking.
- Aspect marking.
- Grammatical relationships.
- Semantic transformations.

## 9.3. Explicit Subject Identification

A major requirement is that the subject of a sentence should be identifiable as quickly as possible.

Investigate whether grammatical markers can encode the subject directly into the verb or another sentence component.

The final mechanism must be unambiguous and should not require unnecessary repetition.

## 9.4. Morphological Formalization

Every prefix and suffix must have:

- A unique identifier.
- A defined function.
- A defined semantic operation.
- Explicit attachment rules.
- Defined ordering rules.
- Compatibility restrictions.
- Examples.
- Formal validation rules.

No affix should have multiple unrelated functions.

---

# 10. Development Phases

The project should follow a strict development sequence.

| Phase | Description | Status |
|---|---|---|
| 1 | Define project philosophy | In progress |
| 2 | Research ambiguity-free languages and formal grammars | Complete. See `research/phase2_ambiguity_references.md` |
| 3 | Research dyslexia and reading accessibility | Complete. See `research/phase3_reading_accessibility.md` |
| 4 | Define semantic rules | Pending |
| 5 | Define grammatical rules | Pending |
| 6 | Define morphology and affix system | Pending |
| 7 | Define mathematical notation | Pending |
| 8 | Define phoneme inventory | Pending |
| 9 | Define orthography | Pending |
| 10 | Design final dictionary schema | Pending |
| 11 | Process downloaded dictionaries | Pending |
| 12 | Build canonical vocabulary | Pending |
| 13 | Develop parser and validation tools | Pending |
| 14 | Test language comprehension and ambiguity | Pending |
| 15 | Publish formal documentation | Pending |

## Mandatory Development Rule

Dictionary construction must not begin until the following are sufficiently defined:

- Semantic model.
- Definition policy.
- Grammatical categories.
- Sentence structure.
- Subject and object identification.
- Negation.
- Quantification.
- Reference resolution.
- Prefix and suffix rules.
- Mathematical notation requirements.

This prevents the dictionary from becoming the foundation of an inconsistent linguistic system.

---

# 11. Software and Computational Infrastructure

The language should eventually have a software implementation.

Potential technologies:

- Python for dictionary processing.
- JSON or JSONL for structured data.
- SQLite or PostgreSQL for the semantic database.
- Formal grammar definitions for parsing.
- Automated validation tools.
- Unit tests for grammatical rules.
- Semantic validation.
- Export tools for Markdown and other dictionary formats.

Potential future components:

1. Dictionary parser.
2. Morphological analyzer.
3. Sentence parser.
4. Semantic validator.
5. Logical representation generator.
6. Dictionary search interface.
7. Language documentation generator.

The system should eventually be capable of checking whether a sentence follows the official grammar and whether its semantic construction is valid.

---

# 12. Long-Term Objective

The final result should be more than a vocabulary or an alternative writing system.

It should be a complete linguistic system with:

- A formally defined grammar.
- A controlled semantic model.
- A consistent phonetic system.
- A structured dictionary.
- A productive morphology.
- Explicit logical relationships.
- Mathematical notation.
- Computer-readable specifications.
- Accessibility-oriented design.
- Automated linguistic validation.

The ultimate objective is to create a language in which human communication, linguistic structure, and formal logic are closely connected.

**Core principle: Every linguistic construction should have a defined structure, a defined function, and a predictable interpretation.**



Algumas observações importantes para a próxima versão
Três referências merecem atenção especial:

1. Attempto Controlled English: provavelmente a referência mais importante para estudar a ligação entre linguagem e lógica formal. Seu texto pode ser convertido em representações de lógica de primeira ordem. 
attempto.ifi.uzh.ch+1


2. Lojban: vale estudar especialmente sua gramática, identificação de funções das palavras e regras de construção. 
lojban.org+1


3. Pesquisa sobre dislexia: não devemos assumir que fontes especiais resolvem o problema. Estudos apontam que espaçamento e organização visual podem importar mais do que fontes especificamente desenvolvidas para dislexia. 
PubMed Central (PMC)+1


Uma decisão de arquitetura que considero muito importante: futuramente, quero que nosso dicionário seja também uma espécie de ontologia: não apenas uma lista de palavras e significados, mas uma estrutura de conceitos e relações entre eles.

Assim poderemos aproximar ainda mais o projeto de sistemas de tipos, lógica de predicados e linguagens de programação.

O documento acima será nossa primeira versão do planejamento. Não precisamos implementar nada ainda; primeiro vamos amadurecer as regras.