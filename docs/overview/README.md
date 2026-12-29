# Ontology for Biomedical Investigations (OBI) at a glance

![Ontology for Biomedical Investigations (OBI) overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from OBI v2026-11-03. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Core biology (COB) (14), Basic Formal Ontology (8) |
| Reused ontologies | Gene Ontology (233), Uberon anatomy (150), ChEBI chemicals (128), PATO qualities (92), Information artifacts (IAO) (73), NCBI Taxonomy (57) |
| Domain | Assay (1,885), Measurement device (199), Data transformation (197), Specimen (155), Material separation device (96), Study design (101), Container (20), Environmental control device (73) |

## Relationships on the map

- Assay → `has specified input` → Specimen
- Assay → `has specified input` → ChEBI chemicals
- Specimen → `derives from` → Uberon anatomy
- Data transformation → `has specified input` → Information artifacts (IAO)
- Measurement device → `has part` → Material separation device
- Specimen → `has grain` → ChEBI chemicals
- Measurement device → `has part` → Container

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
