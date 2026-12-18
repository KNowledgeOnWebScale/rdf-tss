# RDF Time Series Sources

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25306128.svg)](https://doi.org/10.5281/zenodo.25306128)

RDF Time Series Sources (RDF-TSS) describes how to connect an RDF knowledge graph to time series: the readings stay compact, in the metadata or in an external CSV, Parquet or Arrow file, and RDF describes where they are and what they mean.

**The specification moved to the W3C RDF Stream Processing Community Group: [https://w3c-cg.github.io/rsp/spec/profiles/tss](https://w3c-cg.github.io/rsp/spec/profiles/tss).** The spec in this repository is no longer maintained, and its published page redirects there.

## Vocabulary

The terms are in [tss.ttl](tss.ttl), under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). For now, the namespace `https://w3id.org/tss#` still dereferences to the vocabulary in this repository.

## Developing

Build the spec using [Bikeshed](https://speced.github.io/bikeshed):

```
bikeshed spec spec.bs <output file>
```
