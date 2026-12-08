# GitaLawCorpus: Dataset Schema

## 1. Overview

GitaLawCorpus is a structured, hierarchical, and verse-grounded philosophical knowledge resource constructed from the Bhagavad Gita. The dataset represents philosophical teachings through a Condition–Relation–Effect (CRE) framework at two levels of abstraction:

- **Fine-Grained Philosophical Laws (FGLs):** Individual philosophical propositions extracted from supporting verses.
- **Canonical Philosophical Laws (CPLs):** Higher-level philosophical principles constructed by organizing semantically and conceptually related FGLs.

The dataset preserves philosophical classifications, hierarchical associations, speaker information, and textual evidence.

## 2. Dataset Format

| Property | Specification |
|---|---|
| Dataset name | GitaLawCorpus |
| File format | JSON |
| Character encoding | UTF-8 recommended |
| Organization | Chapter-wise |
| Language | English |
| Source text | Bhagavad Gita |
| Knowledge representation | Condition–Relation–Effect (CRE) |
| Hierarchical levels | FGL and CPL |
| Mapping type | Non-exclusive, many-to-many |
| Speaker | Lord Krishna |

Each chapter-wise JSON file follows the naming convention:

`GitaLawCorpus_CHXX.json`

Here, `XX` represents the two-digit chapter number.

Examples:

- `GitaLawCorpus_CH02.json`
- `GitaLawCorpus_CH03.json`
- `GitaLawCorpus_CH18.json`

## 3. Root-Level JSON Structure

Each JSON file contains six principal components.

| JSON key | Data type | Description |
|---|---|---|
| `Dataset` | String | Name of the dataset. |
| `Chapter` | Integer | Chapter number of the Bhagavad Gita. |
| `Statistics` | Object | Chapter-level corpus and evidence statistics. |
| `Fine_Grained_Laws` | Array of objects | Collection of CRE-based Fine-Grained Philosophical Laws. |
| `Canonical_Philosophical_Laws` | Array of objects | Collection of Canonical Philosophical Laws. |
| `FGL_CPL_Mapping` | Array of objects | Explicit hierarchical associations between FGLs and CPLs. |

## 4. Chapter-Level Statistics Schema

The `Statistics` object contains quantitative information describing the chapter-level organization, hierarchical associations, and textual evidence.

| Attribute | Data type | Description |
|---|---|---|
| `Total_FGLs` | Integer | Total number of Fine-Grained Philosophical Laws. |
| `Total_CPLs` | Integer | Total number of Canonical Philosophical Laws. |
| `Total_Mappings` | Integer | Total number of FGL–CPL associations. |
| `FGLs_with_Multiple_CPLs` | Integer | Number of FGLs associated with more than one CPL. |
| `Singleton_CPLs` | Integer | Number of CPLs containing exactly one constituent FGL. |
| `Duplicate_Mappings_Removed` | Integer | Number of duplicate FGL–CPL associations removed during dataset construction. |
| `Unmapped_FGLs` | Integer | Number of FGLs without an associated CPL. |
| `Empty_CPLs` | Integer | Number of CPLs without constituent FGLs. |
| `FGL_Verse_Associations` | Integer | Total number of associations between FGLs and supporting verse IDs. |
| `CPL_Verse_Associations` | Integer | Total number of associations between CPLs and supporting verse IDs. |
| `Distinct_Supporting_Verses` | Integer | Number of unique supporting verse IDs associated with the philosophical laws. |

### Example: Chapter 2 Statistics

| Attribute | Value |
|---|---:|
| Total FGLs | 86 |
| Total CPLs | 23 |
| Total mappings | 94 |
| FGLs with multiple CPLs | 7 |
| Singleton CPLs | 3 |
| Duplicate mappings removed | 0 |
| Unmapped FGLs | 0 |
| Empty CPLs | 0 |
| FGL–Verse associations | 88 |
| CPL–Verse associations | 73 |
| Distinct supporting verses | 63 |

## 5. Fine-Grained Philosophical Law (FGL) Schema

Each object in the `Fine_Grained_Laws` array contains 13 attributes.

| Attribute | Data type | Description |
|---|---|---|
| `FGL_ID` | String | Globally unique identifier of the Fine-Grained Philosophical Law. |
| `Chapter` | Integer | Chapter from which the philosophical law is extracted. |
| `Candidate_Law` | String | Concise natural-language formulation of the philosophical law. |
| `Condition_C` | String | Circumstance, prerequisite, state, or context under which the philosophical law applies. |
| `Relation_R` | String | Substantive philosophical relationship connecting the condition and the effect. |
| `Effect_E` | String | Consequence, implication, characterization, or prescribed outcome expressed by the law. |
| `Relation_Nature` | String | Classification of the nature of the philosophical relationship. |
| `Domain` | String | Conceptual or philosophical domain associated with the law. |
| `Supporting_Verse_Reference` | String | Human-readable reference to the supporting verse or verses. |
| `Supporting_Verse_IDs` | Array of strings | Machine-readable identifiers of the supporting verses. |
| `Supporting_Text` | String | English translation of the supporting textual evidence. |
| `Speaker` | String | Speaker responsible for the philosophical teaching. |
| `Parent_CPLs` | Array of strings | Identifiers of all Canonical Philosophical Laws associated with the FGL. |

## 6. Condition–Relation–Effect (CRE) Representation

The CRE framework constitutes the fundamental knowledge representation mechanism of GitaLawCorpus.

| Component | JSON attribute | Semantic function |
|---|---|---|
| Condition (C) | `Condition_C` | Specifies the context, prerequisite, or applicable state. |
| Relation (R) | `Relation_R` | Expresses the philosophical relationship between the condition and effect. |
| Effect (E) | `Effect_E` | Specifies the resulting consequence, implication, characterization, or prescribed outcome. |

The CRE representation is expressed in natural language. It does not, by itself, constitute a formal logical axiom or establish empirical causality.

The `Relation_Nature` attribute provides an additional classification of the relationship expressed by `Relation_R`.

## 7. Canonical Philosophical Law (CPL) Schema

Each object in the `Canonical_Philosophical_Laws` array contains eight attributes.

| Attribute | Data type | Description |
|---|---|---|
| `CPL_ID` | String | Globally unique identifier of the Canonical Philosophical Law. |
| `Chapter` | Integer | Chapter associated with the canonical philosophical law. |
| `Canonical_Philosophical_Law` | String | Name of the higher-level philosophical principle. |
| `Description` | String | Natural-language description of the canonical philosophical principle. |
| `Constituent_FGLs` | Array of strings | Identifiers of the Fine-Grained Philosophical Laws belonging to the CPL. |
| `Constituent_Count` | Integer | Number of constituent Fine-Grained Philosophical Laws. |
| `Supporting_Verse_IDs` | Array of strings | Unique supporting verse identifiers aggregated from constituent FGLs. |
| `Supporting_Text` | String | Aggregated textual evidence associated with the constituent FGLs. |

A CPL represents a higher-level conceptual abstraction of one or more related FGLs.

## 8. FGL–CPL Mapping Schema

The `FGL_CPL_Mapping` array explicitly represents hierarchical associations between the two philosophical levels.

| Attribute | Data type | Description |
|---|---|---|
| `FGL_ID` | String | Identifier of the constituent Fine-Grained Philosophical Law. |
| `CPL_ID` | String | Identifier of the associated Canonical Philosophical Law. |

Each mapping object represents one FGL–CPL association.

Example:

`{"FGL_ID": "FGL_CH02_001", "CPL_ID": "CPL_CH02_04"}`

The hierarchical mapping is non-exclusive. An FGL may belong to multiple CPLs, and a CPL may contain multiple FGLs.

The mapping information is represented in three complementary forms:

- `Parent_CPLs` in FGL records.
- `Constituent_FGLs` in CPL records.
- Explicit associations in `FGL_CPL_Mapping`.

These three representations must remain mutually consistent.

## 9. Identifier Conventions

GitaLawCorpus employs structured identifiers to ensure unique identification and machine-readable references.

| Entity | Identifier pattern | Example |
|---|---|---|
| Fine-Grained Philosophical Law | `FGL_CHXX_YYY` | `FGL_CH02_001` |
| Canonical Philosophical Law | `CPL_CHXX_YY` | `CPL_CH02_04` |
| Supporting verse | `BG_XX_YYY` | `BG_02_011` |

### Identifier Components

| Component | Meaning |
|---|---|
| `FGL` | Fine-Grained Philosophical Law |
| `CPL` | Canonical Philosophical Law |
| `BG` | Bhagavad Gita |
| `CH` | Chapter |
| `XX` | Two-digit chapter number |
| `YYY` | Three-digit FGL sequence number or verse number |
| `YY` | Two-digit CPL sequence number |

FGL and CPL sequence numbers are chapter-specific. Their complete identifiers distinguish records across chapters.

## 10. Philosophical Domain Classification

The `Domain` attribute identifies the principal conceptual domain of each FGL.

| Domain | Description |
|---|---|
| Psychological | Mental states, emotions, cognition, attachment, desire, and behavioural regulation. |
| Ethical | Moral principles, duties, responsibilities, and prescribed conduct. |
| Social | Interpersonal relationships, social responsibilities, reputation, and collective behaviour. |
| Spiritual | Spiritual practices, devotion, self-realization, liberation, and transcendence. |
| Metaphysical | The nature of existence, the self, material reality, and divine reality. |
| Epistemological | Knowledge, understanding, perception, and the acquisition of philosophical knowledge. |

Each FGL is assigned one primary philosophical domain.

## 11. Relation Nature Classification

The `Relation_Nature` attribute identifies the semantic nature of the philosophical relationship expressed within the CRE representation.

| Relation Nature | Description |
|---|---|
| Causal | Expresses a cause-and-effect relationship. |
| Normative | Specifies an obligation, recommendation, prohibition, or prescribed conduct. |
| Definitional | Defines or characterizes a philosophical concept or state. |
| Metaphysical | Expresses a relationship concerning existence, reality, or the intrinsic nature of entities. |
| Descriptive | Describes a philosophical state, property, phenomenon, or relationship. |
| Conditional | Expresses an implication dependent on a specified condition. |
| Enabling | Identifies a condition or process that facilitates an outcome. |
| Comparative | Establishes a comparison between entities, states, or outcomes. |
| Teleological | Expresses a relationship oriented toward a purpose or ultimate goal. |
| Sequential | Represents an ordered progression of states, events, or processes. |
| Epistemic | Expresses a relationship involving knowledge, awareness, or understanding. |
| Analogical | Explains a philosophical relationship through analogy. |
| Inhibitory | Represents a relationship that prevents, restricts, or obstructs an outcome. |

Each FGL is assigned one primary Relation Nature category.

## 12. Textual Evidence and Provenance

Every FGL is associated with one or more supporting verses from the Bhagavad Gita.

| Attribute | Purpose |
|---|---|
| `Supporting_Verse_Reference` | Human-readable verse reference. |
| `Supporting_Verse_IDs` | Machine-readable verse identification. |
| `Supporting_Text` | Supporting English verse translation. |
| `Speaker` | Attribution of the philosophical teaching. |

The corpus supports both single-verse and multi-verse evidence.

Single-verse reference example:

`"Supporting_Verse_Reference": "Text 11"`

`"Supporting_Verse_IDs": ["BG_02_011"]`

Multi-verse reference example:

`"Supporting_Verse_Reference": "Texts 42-43"`

`"Supporting_Verse_IDs": ["BG_02_042", "BG_02_043"]`

Supporting text may contain individual verse labels, combined verse labels, or newline-separated verse passages.

The supporting verse IDs provide the primary machine-readable mechanism for textual provenance.

CPL-level supporting verse IDs are obtained by aggregating the unique supporting verse IDs of their constituent FGLs.

## 13. Speaker Attribution

Philosophical law identification is restricted to teachings attributed to Lord Krishna.

The `Speaker` attribute preserves this attribution.

Expected value:

`"Speaker": "Lord Krishna"`

Utterances attributed to other speakers are excluded from philosophical law identification under the corpus construction policy.

## 14. Hierarchical Organization

The dataset represents three interconnected levels of philosophical information:

**Supporting Verses → Fine-Grained Philosophical Laws → Canonical Philosophical Laws**

| Level | Knowledge unit | Function |
|---|---|---|
| Textual level | Supporting verse | Provides textual evidence and provenance. |
| Fine-grained level | FGL | Represents an individual philosophical proposition through CRE. |
| Canonical level | CPL | Represents a higher-level philosophical principle. |

Multiple FGLs may originate from the same supporting verse. An FGL may also be supported by multiple verses.

Similarly, multiple FGLs may belong to the same CPL, and an individual FGL may belong to multiple CPLs.

## 15. Data Integrity and Validation Constraints

The following constraints define the expected structural integrity of GitaLawCorpus.

| Constraint ID | Validation criterion |
|---|---|
| V01 | Every FGL must have a unique `FGL_ID`. |
| V02 | Every CPL must have a unique `CPL_ID`. |
| V03 | Every FGL must contain all three CRE components. |
| V04 | Every FGL must have at least one supporting verse ID. |
| V05 | Every FGL must belong to at least one CPL. |
| V06 | Every CPL must contain at least one constituent FGL. |
| V07 | Every FGL must have a valid philosophical domain. |
| V08 | Every FGL must have a valid Relation Nature category. |
| V09 | Every FGL–CPL mapping must reference existing identifiers. |
| V10 | Duplicate FGL–CPL associations must not exist. |
| V11 | `Parent_CPLs` must agree with the explicit mapping records. |
| V12 | `Constituent_FGLs` must agree with the explicit mapping records. |
| V13 | `Constituent_Count` must equal the number of constituent FGLs. |
| V14 | Supporting verse identifiers must follow the prescribed identifier convention. |
| V15 | CPL supporting verse IDs must correspond to the union of constituent FGL supporting verse IDs. |
| V16 | Chapter identifiers must be consistent with the associated records. |
| V17 | Speaker attribution must conform to the corpus construction policy. |
| V18 | Chapter-level statistics must agree with the corresponding data records. |
| V19 | All mandatory attributes must contain valid, non-null values. |
| V20 | Supporting verse references and textual evidence must be consistent with the source text. |

These constraints describe the expected validation requirements. They do not constitute a claim that every record has been independently validated.

## 16. Corpus-Level Statistics

The reported corpus-level statistics are as follows:

| Characteristic | Value |
|---|---:|
| Source chapters | 18 |
| Source verses | 700 |
| Law-containing chapters | 17 |
| Fine-Grained Philosophical Laws | 858 |
| Canonical Philosophical Laws | 200 |
| FGL–CPL associations | 866 |
| Philosophical domains | 6 |
| Relation Nature categories | 13 |
| FGL attributes | 13 |
| CPL attributes | 8 |
| Mapping attributes | 2 |
| Chapter-level statistical attributes | 11 |

Corpus-level statistics should be verified against the corresponding dataset release.

## 17. Computational Research Applications

The schema supports the following computational research tasks:

- Philosophical law extraction
- Structured philosophical knowledge representation
- Philosophical domain classification
- Relation Nature classification
- Semantic representation learning
- Canonical philosophical coherence analysis
- Canonical philosophical separation analysis
- Hierarchical semantic alignment
- Canonical law retrieval
- Philosophical semantic clustering
- Cross-chapter philosophical relationship discovery
- Philosophical network analysis
- Philosophical community detection
- Knowledge graph construction
- Philosophical axiom generation
- Propositional logic formalization
- First-order logic formalization
- Automated philosophical reasoning
- Explainable and verse-grounded artificial intelligence
- Neuro-symbolic knowledge representation

Formal reasoning and other downstream applications require additional computational representations and validation beyond the present natural-language schema.

## 18. Source Text and Licensing

GitaLawCorpus is based on the English translation of the Bhagavad Gita by A. C. Bhaktivedanta Swami Prabhupada.

Source: https://prabhupadabooks.com/bg

The original philosophical annotations and third-party supporting verse translations must be distinguished for licensing purposes.

Redistribution and reuse of supporting verse translations are subject to the applicable copyright and permissions of the source edition.

Refer to the repository's licensing documentation for the permitted conditions of dataset reuse.

## 19. Associated Research

**GitaLawCorpus: From Verses to Laws through Hierarchical Philosophical Knowledge Discovery in the Bhagavad Gita**

The dataset provides a foundation for computational philosophy, digital humanities, structured philosophical knowledge discovery, and future formal reasoning research.

## 20. Contact

**Apurba Paul**

Department of Computer Science and Engineering

Institute of Engineering and Management, Kolkata, India.
