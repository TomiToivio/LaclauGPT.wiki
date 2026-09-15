<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LaclauGPT</h1><p><strong>LaclauGPT</strong> is an open research framework for <strong>LLM-assisted computational discourse analysis and social data science</strong>.</p><p>The project combines methods from natural language processing, large language models, computational social science, and qualitative political discourse analysis. Its theoretical core is inspired especially by the discourse theory of <strong>Ernesto Laclau and Chantal Mouffe</strong> and by <strong>Emilia Palonen's</strong> work on populism, polarisation, political identities, and hegemonic discourse.</p><p>LaclauGPT is designed as <strong>human-in-the-loop research software</strong>. LLM-generated interpretations are treated as provisional analytical proposals rather than automatic research findings. Researchers should be able to inspect the underlying evidence, revise classifications, reject interpretations, and validate corpus-level conclusions.</p><p>Main project repository:</p><p><a href="https://github.com/TomiToivio/LaclauGPT">https://github.com/TomiToivio/LaclauGPT</a></p><hr><h1>What does LaclauGPT analyse?</h1><p>LaclauGPT is intended for research questions involving contested political and social meaning.</p><p>Rather than treating discourse analysis as simple keyword counting or sentiment classification, LaclauGPT attempts to model <strong>relations between actors, concepts, demands, identities, signifiers, and political frontiers</strong>.</p><p>Examples of analytical concepts include:</p><ul><li><p>discourse and articulation</p></li><li><p>nodal points</p></li><li><p>floating signifiers</p></li><li><p>empty signifiers</p></li><li><p>chains of equivalence and difference</p></li><li><p>political demands</p></li><li><p>collective identities</p></li><li><p>antagonistic frontiers</p></li><li><p>affective investment</p></li><li><p>ideological formations</p></li><li><p>myths and imaginaries</p></li><li><p>populist articulation</p></li><li><p>polarisation</p></li><li><p>hegemonic processes</p></li></ul><p>The purpose is not to ask merely:</p><blockquote><p>"Which words occur in this corpus?"</p></blockquote><p>but questions such as:</p><blockquote><p>"How are political identities constructed?"</p></blockquote><blockquote><p>"Which concepts organise a discourse?"</p></blockquote><blockquote><p>"Which actors and demands are articulated together?"</p></blockquote><blockquote><p>"How does the meaning of a contested signifier differ between competing discourses?"</p></blockquote><blockquote><p>"What kind of political frontier separates an imagined 'Us' from an imagined 'Other'?"</p></blockquote><blockquote><p>"How do these articulations change between actors, platforms, places, or periods?"</p></blockquote><hr><h1>The theoretical idea</h1><p>A central principle of LaclauGPT is that political meaning is <strong>relational</strong>.</p><p>A concept does not automatically possess a politically important meaning because it occurs frequently. Its role depends on how it is articulated with other concepts, demands, actors, identities, and oppositions.</p><p>For example, a term may operate as:</p><ul><li><p>a <strong>nodal point</strong> organising a discourse;</p></li><li><p>a <strong>floating signifier</strong> contested between different political projects;</p></li><li><p>an <strong>empty signifier</strong> representing a broader collection of heterogeneous demands;</p></li><li><p>or simply an ordinary term without any of these functions.</p></li></ul><p>These roles have to be supported by evidence.</p><p>Likewise:</p><ul><li><p>frequency is not hegemony;</p></li><li><p>negative sentiment is not antagonism;</p></li><li><p>semantic similarity is not equivalence;</p></li><li><p>mentioning "the people" is not automatically populism;</p></li><li><p>vague language is not automatically empty signification.</p></li></ul><p>LaclauGPT therefore combines computational methods with explicit theoretical interpretation and human validation.</p><p>The canonical theory and methodology document is:</p><p><a href="https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md">https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md</a></p><hr><h1>Modular architecture</h1><p>LaclauGPT is divided into a <strong>meta-repository</strong> and three core implementation projects.</p><pre><code class="language-text">                         LaclauGPT
                 theory / paper / contracts
                           │
                           │
                canonical data contract
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   Data Collection    Data Analysis    Data Visualization
          │                │                │
          └──────────────► │ ─────────────► │
</code></pre><p>The intended research pipeline is:</p><pre><code class="language-text">Sources
   │
   ▼
LaclauGPT Data Collection
   │
   │ canonical records
   ▼
LaclauGPT Data Analysis
   │
   │ enriched canonical records
   ▼
LaclauGPT Data Visualization
   │
   ▼
Researcher interpretation
</code></pre><p>The modules are intentionally separated so that each can also be installed and used independently.</p><hr><h1>1. LaclauGPT</h1><p>Repository:</p><p><a href="https://github.com/TomiToivio/LaclauGPT">https://github.com/TomiToivio/LaclauGPT</a></p><p>The main <strong>LaclauGPT</strong> repository is the project's scientific and architectural centre.</p><p>It is a <strong>meta-repository</strong>, not a fourth implementation module.</p><p>It contains:</p><ul><li><p>the scientific paper;</p></li><li><p>theoretical documentation;</p></li><li><p>methodological principles;</p></li><li><p>project-wide architecture;</p></li><li><p>the canonical data contract;</p></li><li><p>interoperability specifications;</p></li><li><p>full-system installation instructions;</p></li><li><p>Git submodule references to the implementation repositories.</p></li></ul><p>Executable collection, analysis, and visualization code belongs in the corresponding module repositories.</p><p>The meta-repository acts as the project's <strong>source of truth for theory and cross-module architecture</strong>.</p><hr><h1>2. LaclauGPT Data Collection</h1><p>Repository:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Collection">https://github.com/TomiToivio/LaclauGPT-Data-Collection</a></p><p><strong>LaclauGPT Data Collection</strong> handles acquisition and normalization of research material.</p><p>Its responsibilities include:</p><ul><li><p>source collection;</p></li><li><p>browser-assisted capture;</p></li><li><p>collectors and scrapers;</p></li><li><p>ingestion;</p></li><li><p>normalization;</p></li><li><p>provenance;</p></li><li><p>scheduling;</p></li><li><p>collection-side storage adapters.</p></li></ul><p>It is deliberately independent from discourse analysis.</p><p>A collector should ideally know how to answer:</p><blockquote><p>"What did we collect, where did it come from, and how can the rest of LaclauGPT identify it?"</p></blockquote><p>It should not decide:</p><blockquote><p>"What does this discourse mean politically?"</p></blockquote><p>That belongs to Data Analysis.</p><h3>Example environments</h3><p>The same collection architecture can be used in several environments.</p><p>A researcher may run it interactively from a laptop, for example with a Firefox-assisted collector and a local backend.</p><p>A Linux research server may run collectors through scheduled jobs.</p><p>Larger deployments can use shared infrastructure.</p><h3>Storage</h3><p>Local-first operation supports technologies such as:</p><pre><code class="language-text">SQLite
CSV
JSONL
local filesystem
</code></pre><p>Distributed deployments can instead use:</p><pre><code class="language-text">MongoDB
Redis
S3-compatible object storage
CSC Allas
</code></pre><p>These storage systems are adapters. They must not create competing representations of the same research object.</p><hr><h1>3. LaclauGPT Data Analysis</h1><p>Repository:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Analysis">https://github.com/TomiToivio/LaclauGPT-Data-Analysis</a></p><p><strong>LaclauGPT Data Analysis</strong> is the principal analytical engine.</p><p>It converts collected canonical records into structured, evidence-linked analytical proposals.</p><p>The analysis system may combine:</p><ul><li><p>traditional NLP;</p></li><li><p>named-entity recognition;</p></li><li><p>embeddings;</p></li><li><p>semantic similarity;</p></li><li><p>clustering;</p></li><li><p>topic modelling;</p></li><li><p>classification;</p></li><li><p>statistical analysis;</p></li><li><p>multimodal analysis;</p></li><li><p>LLM-assisted interpretation;</p></li><li><p>codebooks;</p></li><li><p>contextual memory;</p></li><li><p>retrieval;</p></li><li><p>corpus-level comparison.</p></li></ul><p>A simplified pipeline looks like this:</p><pre><code class="language-text">Canonical record
      │
      ▼
Codebooks / contextual memory
      │
      ▼
NLP / embeddings / statistics
      │
      ▼
LLM-assisted discourse analysis
      │
      ▼
Structured validated proposal
      │
      ▼
Evidence + provenance + uncertainty
      │
      ▼
Human review
</code></pre><p>The framework deliberately separates <strong>descriptive computation</strong> from <strong>theoretical interpretation</strong>.</p><p>For example, an embedding model may establish that two expressions occur in similar semantic contexts. That is computational evidence.</p><p>Whether those expressions form a Laclaudian <strong>chain of equivalence</strong> is a separate theoretical interpretation.</p><h3>LLM independence</h3><p>The analysis architecture is provider-neutral.</p><p>Local Ollama models can be used, but Ollama is an adapter rather than the conceptual centre of the system.</p><p>Other local or remote models may be supported without changing the LaclauGPT analytical schema.</p><p>Cloud inference should always be an explicit configuration choice rather than an invisible fallback.</p><hr><h1>4. LaclauGPT Data Visualization</h1><p>Repository:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Visualization">https://github.com/TomiToivio/LaclauGPT-Data-Visualization</a></p><p><strong>LaclauGPT Data Visualization</strong> provides researcher-facing ways to explore the results produced by Data Analysis.</p><p>Possible visualization forms include:</p><ul><li><p>interactive dashboards;</p></li><li><p>tables;</p></li><li><p>temporal views;</p></li><li><p>plots;</p></li><li><p>semantic maps;</p></li><li><p>geographical maps;</p></li><li><p>discourse networks;</p></li><li><p>actor networks;</p></li><li><p>signifier networks;</p></li><li><p>ideological-formation comparisons;</p></li><li><p>corpus comparisons;</p></li><li><p>researcher-readable analytical summaries.</p></li></ul><p>Visualization is intentionally separated from analysis.</p><p>Its responsibility is primarily:</p><blockquote><p>"How can researchers inspect and compare the analytical results?"</p></blockquote><p>rather than:</p><blockquote><p>"How should those results be inferred?"</p></blockquote><p>This separation helps keep analytical assumptions testable and prevents UI code from silently becoming part of the methodology.</p><hr><h1>One canonical data model</h1><p>The modules communicate through a shared <strong>canonical record contract</strong>.</p><p>The basic principle is:</p><blockquote><p><strong>One phenomenon, one record contract, many storage adapters.</strong></p></blockquote><p>Each research object has a stable identity based primarily on:</p><pre><code class="language-text">source_url
</code></pre><p>or an equivalent stable URI-like identifier when a conventional URL does not exist.</p><p>A simplified record can contain information such as:</p><pre><code class="language-text">identity
source
content
media
provenance
entities
topics
signifiers
relations
formations
uncertainty
human review
</code></pre><p>Not every source needs every field.</p><p>For example, a text-only document does not require video frames, OCR results, or speech transcription.</p><p>Multimodal information is optional rather than defining a different data model.</p><p>The same conceptual record should survive transitions such as:</p><pre><code class="language-text">CSV
  ↕
SQLite
  ↕
MongoDB
  ↕
JSONL
  ↕
Parquet
</code></pre><p>Changing the storage backend must not change the meaning of the data.</p><hr><h1>Local-first, distributed when necessary</h1><p>LaclauGPT is designed to work first on ordinary research computers.</p><p>A minimal deployment can use:</p><pre><code class="language-text">researcher laptop
       │
       ├── local files
       ├── CSV / JSONL
       ├── SQLite
       └── local LLM
</code></pre><p>The same conceptual system can scale toward:</p><pre><code class="language-text">collection workers
       │
       ▼
    MongoDB
       │
       ├── Redis
       │
       └── S3 / CSC Allas
       │
       ▼
analysis workers
       │
       ▼
visualization server
</code></pre><p>This allows the same research framework to operate on anything from a small qualitative corpus to large-scale social-media datasets.</p><hr><h1>Human-in-the-loop research</h1><p>LaclauGPT does <strong>not</strong> assume that an LLM can replace a social scientist.</p><p>Instead, the LLM acts as a structured analytical assistant.</p><p>A model can propose interpretations such as:</p><pre><code class="language-text">candidate nodal point
candidate articulation
candidate floating signifier
candidate political frontier
possible ideological formation
</code></pre><p>but important claims remain reviewable.</p><p>The system should retain:</p><ul><li><p>source evidence;</p></li><li><p>provenance;</p></li><li><p>model information;</p></li><li><p>prompts or analytical configuration when appropriate;</p></li><li><p>uncertainty;</p></li><li><p>alternative interpretations;</p></li><li><p>researcher review.</p></li></ul><p>Empty or uncertain results are valid.</p><p>The system should prefer:</p><blockquote><p>"There is insufficient evidence to make this interpretation."</p></blockquote><p>over inventing theoretical certainty.</p><hr><h1>Document-level and corpus-level analysis</h1><p>An important distinction in LaclauGPT is between <strong>document-level evidence</strong> and <strong>corpus-level interpretation</strong>.</p><p>A single document may provide evidence for a possible relation.</p><p>For example:</p><pre><code class="language-text">"AI" ↔ "national competitiveness"
</code></pre><p>But determining that <strong>AI is a floating signifier</strong> requires comparison across competing articulations.</p><p>For example:</p><pre><code class="language-text">Accelerationist discourse
        │
        └── AI → progress → abundance → acceleration

Critical-AI discourse
        │
        └── AI → extraction → inequality → corporate power

Existential-risk discourse
        │
        └── AI → AGI → loss of control → existential risk
</code></pre><p>The political significance lies partly in the <strong>contest over the meaning of AI</strong>, rather than simply the frequency of the term.</p><p>This distinction between local evidence and corpus-level structure is central to the methodology.</p><hr><h1>Example research case: ideological contestation over AI</h1><p>One major research application of LaclauGPT is the study of political and ideological contestation surrounding <strong>AI and AGI</strong>.</p><p>Rather than assuming that "AI" has one stable social meaning, the project can examine how different formations articulate it.</p><p>Possible formations include, for example:</p><pre><code class="language-text">AI accelerationism / techno-optimism

existential-risk / AI-safety discourse

Critical AI Studies

lab and technology-industry discourse

political and governmental discourse

labour and civil-society discourse

anti-AI or technology-sceptical mobilisation
</code></pre><p>The research question is therefore not simply:</p><blockquote><p>"Are people positive or negative about AI?"</p></blockquote><p>A Laclaudian analysis asks instead:</p><blockquote><p>"What does AI come to signify within different political projects, which concepts become attached to it, which subjects and adversaries are constructed around it, and how is its meaning contested?"</p></blockquote><p>This makes AI an especially interesting object for studying <strong>floating and potentially empty signification</strong>.</p><hr><h1>Interoperability</h1><p>The modules should communicate through documented contracts rather than importing each other's internal Python implementation.</p><p>The preferred boundary is:</p><pre><code class="language-text">Collection
    ↓
CanonicalRecord
    ↓
Analysis
    ↓
CanonicalRecord + analysis
    ↓
Visualization
</code></pre><p>This means each project can evolve independently while remaining compatible.</p><p>It also makes it possible to replace components.</p><p>For example:</p><pre><code class="language-text">different collector
       ↓
same canonical record
       ↓
same analysis

different LLM
       ↓
same structured analysis contract

different visualization frontend
       ↓
same analytical output
</code></pre><p>This modularity is intentional.</p><hr><h1>Privacy and research-data boundaries</h1><p>All public LaclauGPT repositories follow a strict separation between <strong>public software</strong> and <strong>private research material</strong>.</p><p>Public repositories may contain:</p><ul><li><p>source code;</p></li><li><p>documentation;</p></li><li><p>synthetic examples;</p></li><li><p>public conceptual codebooks;</p></li><li><p>tests;</p></li><li><p>example configurations containing placeholders.</p></li></ul><p>They should not contain:</p><ul><li><p>research datasets;</p></li><li><p>participant information;</p></li><li><p>private target lists;</p></li><li><p>credentials;</p></li><li><p>API tokens;</p></li><li><p>cookies;</p></li><li><p>browser profiles;</p></li><li><p>private URLs;</p></li><li><p>deployment secrets;</p></li><li><p>private codebooks;</p></li><li><p>machine-specific credentials;</p></li><li><p>generated private research outputs.</p></li></ul><p>Runtime and study-specific material belongs in ignored <code inline="">data/</code> directories, private infrastructure, or separate private research repositories.</p><hr><h1>Project repositories</h1>
Project | Purpose
-- | --
LaclauGPT | Theory, scientific paper, architecture, canonical contracts and full-system documentation
LaclauGPT Data Collection | Collection, ingestion, capture, normalization and provenance
LaclauGPT Data Analysis | NLP, LLM-assisted discourse analysis, statistics, codebooks and contextual memory
LaclauGPT Data Visualization | Dashboards, plots, networks, maps and research-facing exploration

<hr><h1>Optional and experimental projects</h1><p>The wider LaclauGPT ecosystem can also contain experimental components such as:</p><pre><code class="language-text">LaclauGPT Research Assistant
    └── agent-based research assistance and tooling

LaclauGPT Simulation Laboratory
    └── agent-based and social simulation experiments

LaclauGPT Experimental Laboratory
    └── exploratory methods and prototypes
</code></pre><p>These projects may interact with the core system but should <strong>not become hidden dependencies</strong> of Collection, Analysis, Visualization, or the scientific-paper repository.</p><p>The stable core remains:</p><pre><code class="language-text">Collection → Analysis → Visualization
</code></pre><p>with the main <strong>LaclauGPT</strong> repository defining theory, methodology, architecture, and interoperability.</p><hr><h1>Design principles</h1><p>LaclauGPT follows several project-wide principles:</p><ol><li><p><strong>Theory before automation</strong><br>Computational convenience should not redefine theoretical concepts.</p></li><li><p><strong>Evidence before classification</strong><br>Analytical claims should remain traceable to source material.</p></li><li><p><strong>Human review before research conclusions</strong><br>LLM output is analytical material, not truth by fiat.</p></li><li><p><strong>One canonical data contract</strong><br>Storage technology must not redefine the research object.</p></li><li><p><strong>Local-first architecture</strong><br>The software should remain useful without cloud infrastructure.</p></li><li><p><strong>Distributed when useful</strong><br>MongoDB, Redis, S3-compatible storage, HPC, and servers can extend rather than replace the local workflow.</p></li><li><p><strong>Modules communicate through contracts</strong><br>Collection, Analysis, and Visualization should not depend on each other's implementation internals.</p></li><li><p><strong>Privacy by repository design</strong><br>Public code and private research data remain structurally separated.</p></li><li><p><strong>Uncertainty is legitimate output</strong><br>The system may abstain when evidence does not support an interpretation.</p></li><li><p><strong>Computational methods assist social-scientific interpretation</strong><br>The goal is augmented research, not automated social theory.</p></li></ol><hr><h1>In one sentence</h1><blockquote><p><strong>LaclauGPT is a modular, human-in-the-loop social data science framework that uses NLP and LLMs to investigate how contested meanings, identities, signifiers, and political formations are constructed across large collections of discourse.</strong></p></blockquote><hr><h1>Further reading</h1><p>Project:</p><p><a href="https://github.com/TomiToivio/LaclauGPT">https://github.com/TomiToivio/LaclauGPT</a></p><p>Theory:</p><p><a href="https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md">https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md</a></p><p>Data Collection:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Collection">https://github.com/TomiToivio/LaclauGPT-Data-Collection</a></p><p>Data Analysis:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Analysis">https://github.com/TomiToivio/LaclauGPT-Data-Analysis</a></p><p>Data Visualization:</p><p><a href="https://github.com/TomiToivio/LaclauGPT-Data-Visualization">https://github.com/TomiToivio/LaclauGPT-Data-Visualization</a></p></body></html><!--EndFragment-->
</body>
</html># LaclauGPT

**LaclauGPT** is an open research framework for **LLM-assisted computational discourse analysis and social data science**.

The project combines methods from natural language processing, large language models, computational social science, and qualitative political discourse analysis. Its theoretical core is inspired especially by the discourse theory of **Ernesto Laclau and Chantal Mouffe** and by **Emilia Palonen's** work on populism, polarisation, political identities, and hegemonic discourse.

LaclauGPT is designed as **human-in-the-loop research software**. LLM-generated interpretations are treated as provisional analytical proposals rather than automatic research findings. Researchers should be able to inspect the underlying evidence, revise classifications, reject interpretations, and validate corpus-level conclusions.

Main project repository:

https://github.com/TomiToivio/LaclauGPT

---

# What does LaclauGPT analyse?

LaclauGPT is intended for research questions involving contested political and social meaning.

Rather than treating discourse analysis as simple keyword counting or sentiment classification, LaclauGPT attempts to model **relations between actors, concepts, demands, identities, signifiers, and political frontiers**.

Examples of analytical concepts include:

* discourse and articulation
* nodal points
* floating signifiers
* empty signifiers
* chains of equivalence and difference
* political demands
* collective identities
* antagonistic frontiers
* affective investment
* ideological formations
* myths and imaginaries
* populist articulation
* polarisation
* hegemonic processes

The purpose is not to ask merely:

> "Which words occur in this corpus?"

but questions such as:

> "How are political identities constructed?"

> "Which concepts organise a discourse?"

> "Which actors and demands are articulated together?"

> "How does the meaning of a contested signifier differ between competing discourses?"

> "What kind of political frontier separates an imagined 'Us' from an imagined 'Other'?"

> "How do these articulations change between actors, platforms, places, or periods?"

---

# The theoretical idea

A central principle of LaclauGPT is that political meaning is **relational**.

A concept does not automatically possess a politically important meaning because it occurs frequently. Its role depends on how it is articulated with other concepts, demands, actors, identities, and oppositions.

For example, a term may operate as:

* a **nodal point** organising a discourse;
* a **floating signifier** contested between different political projects;
* an **empty signifier** representing a broader collection of heterogeneous demands;
* or simply an ordinary term without any of these functions.

These roles have to be supported by evidence.

Likewise:

* frequency is not hegemony;
* negative sentiment is not antagonism;
* semantic similarity is not equivalence;
* mentioning "the people" is not automatically populism;
* vague language is not automatically empty signification.

LaclauGPT therefore combines computational methods with explicit theoretical interpretation and human validation.

The canonical theory and methodology document is:

https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md

---

# Modular architecture

LaclauGPT is divided into a **meta-repository** and three core implementation projects.

```text
                         LaclauGPT
                 theory / paper / contracts
                           │
                           │
                canonical data contract
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   Data Collection    Data Analysis    Data Visualization
          │                │                │
          └──────────────► │ ─────────────► │
```

The intended research pipeline is:

```text
Sources
   │
   ▼
LaclauGPT Data Collection
   │
   │ canonical records
   ▼
LaclauGPT Data Analysis
   │
   │ enriched canonical records
   ▼
LaclauGPT Data Visualization
   │
   ▼
Researcher interpretation
```

The modules are intentionally separated so that each can also be installed and used independently.

---

# 1. LaclauGPT

Repository:

https://github.com/TomiToivio/LaclauGPT

The main **LaclauGPT** repository is the project's scientific and architectural centre.

It is a **meta-repository**, not a fourth implementation module.

It contains:

* the scientific paper;
* theoretical documentation;
* methodological principles;
* project-wide architecture;
* the canonical data contract;
* interoperability specifications;
* full-system installation instructions;
* Git submodule references to the implementation repositories.

Executable collection, analysis, and visualization code belongs in the corresponding module repositories.

The meta-repository acts as the project's **source of truth for theory and cross-module architecture**.

---

# 2. LaclauGPT Data Collection

Repository:

https://github.com/TomiToivio/LaclauGPT-Data-Collection

**LaclauGPT Data Collection** handles acquisition and normalization of research material.

Its responsibilities include:

* source collection;
* browser-assisted capture;
* collectors and scrapers;
* ingestion;
* normalization;
* provenance;
* scheduling;
* collection-side storage adapters.

It is deliberately independent from discourse analysis.

A collector should ideally know how to answer:

> "What did we collect, where did it come from, and how can the rest of LaclauGPT identify it?"

It should not decide:

> "What does this discourse mean politically?"

That belongs to Data Analysis.

### Example environments

The same collection architecture can be used in several environments.

A researcher may run it interactively from a laptop, for example with a Firefox-assisted collector and a local backend.

A Linux research server may run collectors through scheduled jobs.

Larger deployments can use shared infrastructure.

### Storage

Local-first operation supports technologies such as:

```text
SQLite
CSV
JSONL
local filesystem
```

Distributed deployments can instead use:

```text
MongoDB
Redis
S3-compatible object storage
CSC Allas
```

These storage systems are adapters. They must not create competing representations of the same research object.

---

# 3. LaclauGPT Data Analysis

Repository:

https://github.com/TomiToivio/LaclauGPT-Data-Analysis

**LaclauGPT Data Analysis** is the principal analytical engine.

It converts collected canonical records into structured, evidence-linked analytical proposals.

The analysis system may combine:

* traditional NLP;
* named-entity recognition;
* embeddings;
* semantic similarity;
* clustering;
* topic modelling;
* classification;
* statistical analysis;
* multimodal analysis;
* LLM-assisted interpretation;
* codebooks;
* contextual memory;
* retrieval;
* corpus-level comparison.

A simplified pipeline looks like this:

```text
Canonical record
      │
      ▼
Codebooks / contextual memory
      │
      ▼
NLP / embeddings / statistics
      │
      ▼
LLM-assisted discourse analysis
      │
      ▼
Structured validated proposal
      │
      ▼
Evidence + provenance + uncertainty
      │
      ▼
Human review
```

The framework deliberately separates **descriptive computation** from **theoretical interpretation**.

For example, an embedding model may establish that two expressions occur in similar semantic contexts. That is computational evidence.

Whether those expressions form a Laclaudian **chain of equivalence** is a separate theoretical interpretation.

### LLM independence

The analysis architecture is provider-neutral.

Local Ollama models can be used, but Ollama is an adapter rather than the conceptual centre of the system.

Other local or remote models may be supported without changing the LaclauGPT analytical schema.

Cloud inference should always be an explicit configuration choice rather than an invisible fallback.

---

# 4. LaclauGPT Data Visualization

Repository:

https://github.com/TomiToivio/LaclauGPT-Data-Visualization

**LaclauGPT Data Visualization** provides researcher-facing ways to explore the results produced by Data Analysis.

Possible visualization forms include:

* interactive dashboards;
* tables;
* temporal views;
* plots;
* semantic maps;
* geographical maps;
* discourse networks;
* actor networks;
* signifier networks;
* ideological-formation comparisons;
* corpus comparisons;
* researcher-readable analytical summaries.

Visualization is intentionally separated from analysis.

Its responsibility is primarily:

> "How can researchers inspect and compare the analytical results?"

rather than:

> "How should those results be inferred?"

This separation helps keep analytical assumptions testable and prevents UI code from silently becoming part of the methodology.

---

# One canonical data model

The modules communicate through a shared **canonical record contract**.

The basic principle is:

> **One phenomenon, one record contract, many storage adapters.**

Each research object has a stable identity based primarily on:

```text
source_url
```

or an equivalent stable URI-like identifier when a conventional URL does not exist.

A simplified record can contain information such as:

```text
identity
source
content
media
provenance
entities
topics
signifiers
relations
formations
uncertainty
human review
```

Not every source needs every field.

For example, a text-only document does not require video frames, OCR results, or speech transcription.

Multimodal information is optional rather than defining a different data model.

The same conceptual record should survive transitions such as:

```text
CSV
  ↕
SQLite
  ↕
MongoDB
  ↕
JSONL
  ↕
Parquet
```

Changing the storage backend must not change the meaning of the data.

---

# Local-first, distributed when necessary

LaclauGPT is designed to work first on ordinary research computers.

A minimal deployment can use:

```text
researcher laptop
       │
       ├── local files
       ├── CSV / JSONL
       ├── SQLite
       └── local LLM
```

The same conceptual system can scale toward:

```text
collection workers
       │
       ▼
    MongoDB
       │
       ├── Redis
       │
       └── S3 / CSC Allas
       │
       ▼
analysis workers
       │
       ▼
visualization server
```

This allows the same research framework to operate on anything from a small qualitative corpus to large-scale social-media datasets.

---

# Human-in-the-loop research

LaclauGPT does **not** assume that an LLM can replace a social scientist.

Instead, the LLM acts as a structured analytical assistant.

A model can propose interpretations such as:

```text
candidate nodal point
candidate articulation
candidate floating signifier
candidate political frontier
possible ideological formation
```

but important claims remain reviewable.

The system should retain:

* source evidence;
* provenance;
* model information;
* prompts or analytical configuration when appropriate;
* uncertainty;
* alternative interpretations;
* researcher review.

Empty or uncertain results are valid.

The system should prefer:

> "There is insufficient evidence to make this interpretation."

over inventing theoretical certainty.

---

# Document-level and corpus-level analysis

An important distinction in LaclauGPT is between **document-level evidence** and **corpus-level interpretation**.

A single document may provide evidence for a possible relation.

For example:

```text
"AI" ↔ "national competitiveness"
```

But determining that **AI is a floating signifier** requires comparison across competing articulations.

For example:

```text
Accelerationist discourse
        │
        └── AI → progress → abundance → acceleration

Critical-AI discourse
        │
        └── AI → extraction → inequality → corporate power

Existential-risk discourse
        │
        └── AI → AGI → loss of control → existential risk
```

The political significance lies partly in the **contest over the meaning of AI**, rather than simply the frequency of the term.

This distinction between local evidence and corpus-level structure is central to the methodology.

---

# Example research case: ideological contestation over AI

One major research application of LaclauGPT is the study of political and ideological contestation surrounding **AI and AGI**.

Rather than assuming that "AI" has one stable social meaning, the project can examine how different formations articulate it.

Possible formations include, for example:

```text
AI accelerationism / techno-optimism

existential-risk / AI-safety discourse

Critical AI Studies

lab and technology-industry discourse

political and governmental discourse

labour and civil-society discourse

anti-AI or technology-sceptical mobilisation
```

The research question is therefore not simply:

> "Are people positive or negative about AI?"

A Laclaudian analysis asks instead:

> "What does AI come to signify within different political projects, which concepts become attached to it, which subjects and adversaries are constructed around it, and how is its meaning contested?"

This makes AI an especially interesting object for studying **floating and potentially empty signification**.

---

# Interoperability

The modules should communicate through documented contracts rather than importing each other's internal Python implementation.

The preferred boundary is:

```text
Collection
    ↓
CanonicalRecord
    ↓
Analysis
    ↓
CanonicalRecord + analysis
    ↓
Visualization
```

This means each project can evolve independently while remaining compatible.

It also makes it possible to replace components.

For example:

```text
different collector
       ↓
same canonical record
       ↓
same analysis

different LLM
       ↓
same structured analysis contract

different visualization frontend
       ↓
same analytical output
```

This modularity is intentional.

---

# Privacy and research-data boundaries

All public [LaclauGPT](https://github.com/TomiToivio/LaclauGPT) repositories follow a strict separation between **public software** and **private research material**.

Public repositories may contain:

* source code;
* documentation;
* synthetic examples;
* public conceptual codebooks;
* tests;
* example configurations containing placeholders.

They should not contain:

* research datasets;
* participant information;
* private target lists;
* credentials;
* API tokens;
* cookies;
* browser profiles;
* private URLs;
* deployment secrets;
* private codebooks;
* machine-specific credentials;
* generated private research outputs.

Runtime and study-specific material belongs in ignored `data/` directories, private infrastructure, or separate private research repositories.

---

# Project repositories

| Project                                                                                    | Purpose                                                                                   |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| [LaclauGPT](https://github.com/TomiToivio/LaclauGPT)                                       | Theory, scientific paper, architecture, canonical contracts and full-system documentation |
| [[LaclauGPT Data Collection](https://github.com/TomiToivio/LaclauGPT-Data-Collection)](https://github.com/TomiToivio/LaclauGPT-Data-Collection)       | Collection, ingestion, capture, normalization and provenance                              |
| [[LaclauGPT Data Analysis](https://github.com/TomiToivio/LaclauGPT-Data-Analysis)](https://github.com/TomiToivio/LaclauGPT-Data-Analysis)           | NLP, LLM-assisted discourse analysis, statistics, codebooks and contextual memory         |
| [[LaclauGPT Data Visualization](https://github.com/TomiToivio/LaclauGPT-Data-Visualization)](https://github.com/TomiToivio/LaclauGPT-Data-Visualization) | Dashboards, plots, networks, maps and research-facing exploration                         |

---

# Optional and experimental projects

The wider LaclauGPT ecosystem can also contain experimental components such as:

```text
LaclauGPT Research Assistant
    └── agent-based research assistance and tooling

LaclauGPT Simulation Laboratory
    └── agent-based and social simulation experiments

LaclauGPT Experimental Laboratory
    └── exploratory methods and prototypes
```

These projects may interact with the core system but should **not become hidden dependencies** of Collection, Analysis, Visualization, or the scientific-paper repository.

The stable core remains:

```text
Collection → Analysis → Visualization
```

with the main **LaclauGPT** repository defining theory, methodology, architecture, and interoperability.

---

# Design principles

LaclauGPT follows several project-wide principles:

1. **Theory before automation**
   Computational convenience should not redefine theoretical concepts.

2. **Evidence before classification**
   Analytical claims should remain traceable to source material.

3. **Human review before research conclusions**
   LLM output is analytical material, not truth by fiat.

4. **One canonical data contract**
   Storage technology must not redefine the research object.

5. **Local-first architecture**
   The software should remain useful without cloud infrastructure.

6. **Distributed when useful**
   MongoDB, Redis, S3-compatible storage, HPC, and servers can extend rather than replace the local workflow.

7. **Modules communicate through contracts**
   Collection, Analysis, and Visualization should not depend on each other's implementation internals.

8. **Privacy by repository design**
   Public code and private research data remain structurally separated.

9. **Uncertainty is legitimate output**
   The system may abstain when evidence does not support an interpretation.

10. **Computational methods assist social-scientific interpretation**
    The goal is augmented research, not automated social theory.

---

# In one sentence

> **LaclauGPT is a modular, human-in-the-loop social data science framework that uses NLP and LLMs to investigate how contested meanings, identities, signifiers, and political formations are constructed across large collections of discourse.**

---

# Further reading

Project:

https://github.com/TomiToivio/LaclauGPT

Theory:

https://github.com/TomiToivio/LaclauGPT/blob/main/THEORY.md

Data Collection:

https://github.com/TomiToivio/LaclauGPT-Data-Collection

Data Analysis:

https://github.com/TomiToivio/LaclauGPT-Data-Analysis

Data Visualization:

https://github.com/TomiToivio/LaclauGPT-Data-Visualization