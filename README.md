# OntoMS-PF

**OntoMS-PF** is an ontology extension of [OntoMS](http://w3id.org/OntoMS) for describing phase-field and related multiphysics simulations — their models, solver configurations, input files, results, and validation — in a machine-interpretable way.

It represents the input file of a PACE3D phase-field simulation as a set of linked, semantically typed configuration records, enabling automated ingestion into [Kadi4Mat](https://kadi.iam.kit.edu/), provenance tracking, and semantic comparison of simulation setups.

- **Namespace:** `https://w3id.org/OntoMS-PF#`
- **Version:** 0.1.0
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Documentation:** see [`index.html`](./index.html) (generated with [WIDOCO](https://github.com/dgarijo/Widoco))

---

## Table of Contents

- [Overview](#overview)
- [Motivation](#motivation)
- [Scope and Structure](#scope-and-structure)
- [Key Modelling Patterns](#key-modelling-patterns)
- [Metrics](#metrics)
- [Repository Contents](#repository-contents)
- [Serialization Formats](#serialization-formats)
- [Getting Started](#getting-started)
- [Reusing External Vocabularies](#reusing-external-vocabularies)
- [Tooling: ODIT](#tooling-odit)
- [Versioning](#versioning)
- [How to Cite](#how-to-cite)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Overview

Phase-field simulations are configured through large, flat input files ("infiles") containing hundreds of key–value entries that control the model, the numerics, the material properties, the boundary conditions, and the output. These files are human-readable but not machine-interpretable: the meaning of each key, the relationships between settings, and the provenance of a given run are implicit.

OntoMS-PF makes this information explicit. It maps each infile entry to a typed property on a well-defined configuration class, groups related settings into coherent records, and links those records into a description of the whole simulation. The result is a representation that can be ingested, queried, compared, and tracked automatically.

## Motivation

OntoMS-PF was developed to support FAIR (Findable, Accessible, Interoperable, Reusable) research data management for phase-field simulations. Specifically, it enables:

- **Automated ingestion** — a simulation infile can be transformed into a structured Kadi4Mat collection without manual metadata entry.
- **Semantic comparison** — two simulation setups can be compared at the level of meaning rather than raw text.
- **Provenance tracking** — the link between an input file, its configuration records, the execution environment, and the produced results is captured explicitly.
- **Documentation** — every configuration key carries a human-readable definition, sourced where possible from the PACE3D documentation.

## Scope and Structure

OntoMS-PF organises a simulation description around a central `SimulationInfile` (the *Simulation input file*), which is linked to a family of configuration records, each covering one aspect of the simulation. The main groups are:

- **Phase-field model configuration** — the phase-field model, interfacial energy, kinetics, and per-phase orientation/anisotropy settings.
- **Solid mechanics** — a dedicated module covering the solid-mechanics solver configuration, storage/output options, boundary conditions, and eigenstrain models.
- **Physical properties and material data** — concentration, energy, material-property matrices, and physical-property configuration.
- **Numerics and execution** — domain discretization, time-stepping, parallel execution, I/O, randomness, and barrier/shift configuration.
- **Initialization** — the initial field assignment, including the (open) family of geometric fill operations.
- **Provenance and results** — execution environment, HPC cluster, simulation execution, post-processor, and raw/inferred measurement results.

Configuration records are connected to the `SimulationInfile` through `has…` object properties (e.g. `hasSolidMechanicsConfiguration`, `hasInterfacialEnergyConfiguration`), giving a navigable, modular description.

## Key Modelling Patterns

A few deliberate design patterns recur throughout the ontology:

- **One infile key → one typed property.** The vast majority of infile entries map to a single datatype property whose `rdfs:comment` records the originating key, e.g. `Metadata key mapped from infile entry 'SolidMechanics.Boundary.frequency'`. This makes the mapping fully data-driven for ingestion tools.
- **Aggregating properties for repeated keys.** Where one logical concept is expressed by many phase-indexed infile keys (e.g. per-phase angles), a single `rdf:JSON`-typed property carries a structured list-of-dictionaries, and its comment records an aggregation pattern, e.g. `Aggregates infile entries matching pattern 'Phasefield.a.Angles[*]'`. The same approach handles the open family of fill operations (`Fill*`).
- **Open families by design.** Constructs such as the geometric fill operations are modelled so that new variants (e.g. a new fill shape) require no ontology change — the operation name is carried as data, not as schema.
- **Sourced definitions.** Each datatype property carries a `skos:definition`. Definitions are grounded in the PACE3D documentation and the simulation key-set descriptions where available; the small number that are inferred from analogous keys are explicitly marked for review.

## Metrics

| Element | Count |
|---|---|
| Classes | 111 |
| Object properties | 78 |
| Datatype properties | 242 |
| Annotation properties | 25 |
| Individuals | 35 |
| Total triples | 2,815 |

*(Figures correspond to version 0.1.0.)*

## Repository Contents

| Path | Description |
|---|---|
| `ontology.ttl` | The ontology in Turtle (primary, human-readable source). |
| `ontology.owl` | The ontology in RDF/XML (OWL). |
| `ontology.nt` | The ontology in N-Triples. |
| `ontology.jsonld` | The ontology in JSON-LD. |
| `index.html` | Generated HTML documentation (WIDOCO). |
| `406.html` | Content-negotiation helper page. |
| `webvowl/` | Interactive [WebVOWL](http://www.visualdataweb.de/webvowl/) visualisation of the ontology. |
| `resources/` | Supporting assets for the documentation (CSS, images, provenance). |
| `README.md` | This file. |

## Serialization Formats

The ontology is provided in four equivalent serializations. All represent the same RDF graph; choose whichever your tooling prefers:

- **Turtle** (`ontology.ttl`) — compact and readable; recommended for editing and review.
- **RDF/XML** (`ontology.owl`) — widely supported by OWL tooling.
- **N-Triples** (`ontology.nt`) — line-based; convenient for diffing and streaming.
- **JSON-LD** (`ontology.jsonld`) — convenient for web and JavaScript consumers.

## Getting Started

### Browse the documentation

Open `index.html` in a browser for the full human-readable documentation, including class and property listings, definitions, and diagrams. The `webvowl/` directory provides an interactive graph view.

### Open in Protégé

1. Download `ontology.ttl` (or `ontology.owl`).
2. Open it in [Protégé](https://protege.stanford.edu/).
3. Explore the class hierarchy, object/datatype properties, and individuals.

### Query with SPARQL

Load any serialization into a triple store (e.g. [Apache Jena](https://jena.apache.org/), [RDFLib](https://rdflib.readthedocs.io/), [GraphDB](https://graphdb.ontotext.com/)) and query it. For example, to list every configuration property together with the infile key it maps from, inspect the `rdfs:comment` markers described in [Key Modelling Patterns](#key-modelling-patterns).

```python
from rdflib import Graph
g = Graph().parse("ontology.ttl", format="turtle")
print(f"{len(g)} triples loaded")
```

## Reusing External Vocabularies

OntoMS-PF reuses and aligns with established vocabularies rather than reinventing terms:

- **[OntoMS](http://w3id.org/OntoMS)** — the parent simulation ontology it extends.
- **[Metadata4Ing (m4i)](http://w3id.org/nfdi4ing/metadata4ing#)** — research-data and method/processing metadata.
- **[PMD Core Ontology (pmd)](https://w3id.org/pmd/co/)** — materials-science digital entities and processes.
- **[PROV-O](http://www.w3.org/ns/prov#)** — provenance.
- **[EMMO](https://w3id.org/emmo#)** — elementary multiperspective material concepts.
- **[MUSICODE / Onto4OLAE](http://w3id.org/MUSICODE/Onto4OLAE/)** — measurement-result concepts.
- **[SKOS](http://www.w3.org/2004/02/skos/core#)**, **[Dublin Core](http://purl.org/dc/terms/)**, **[FOAF](http://xmlns.com/foaf/0.1/)**, **[schema.org](https://schema.org/)** — labels, definitions, and descriptive metadata.

## Tooling: ODIT

OntoMS-PF is designed to be consumed by **ODIT** (Ontology-based Data Ingestion Tool), which reads a PACE3D infile and ingests it into a Kadi4Mat collection. ODIT relies on the ontology's mapping markers:

- Single-key markers (`Metadata key mapped from infile entry '…'`) route each entry to the right record and property.
- Aggregation markers (`Aggregates infile entries matching pattern '…'`) gather repeated, phase-indexed, or open-family keys into structured `rdf:JSON` values.

Because ODIT is driven entirely by these markers, the ingestion logic is decoupled from the ontology's internal property names: extending or refining the ontology does not require changing the tool.

## Versioning

OntoMS-PF follows semantic versioning. The current release is **0.1.0** (`owl:versionIRI` `https://w3id.org/OntoMS-PF/0.1.0`). Breaking changes to class or property identifiers will be reflected by a major version increment; additive, backward-compatible changes by a minor increment.

## How to Cite

If you use OntoMS-PF in your work, please cite it. A suggested form:

> *OntoMS-PF: An Ontology for Phase-Field and Multiphysics Simulation Input Files.* Version 0.1.0. Available at https://w3id.org/OntoMS-PF.

*(A formal citation / DOI will be added here once published.)*

## Contributing

Contributions, issues, and suggestions are welcome. If you find an inaccurate definition, a missing key, or a modelling improvement, please open an issue or a pull request. When proposing new terms, please follow the existing conventions:

- Class names in `UpperCamelCase`, property names in `lowerCamelCase`.
- Every datatype property carries an `rdfs:comment` mapping marker and a `skos:definition`.
- Reuse external vocabulary terms where a suitable one exists.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material for any purpose, provided you give appropriate credit.

## Contact

For questions about OntoMS-PF, please open an issue in this repository or contact the maintainers via the ORCID identifiers listed in the ontology metadata.
