# Acme Logistics data mart

An example of a star schema with its documentation: shipments and warehouse stock at Acme
Logistics, a fictional company. It is described with [varda](https://mluttikh.github.io/varda/),
one short YAML file per table.

**[Open the website](https://mluttikh.github.io/acme-logistics-mart-demo/)**

It goes with the [Acme Logistics vocabulary](https://mluttikh.github.io/acme-logistics-demo/), made with
[termloom](https://mluttikh.github.io/termloom/). The two show how a data model and a vocabulary work
together, while each has a team, a repository and releases of its own:

- [Shipment, the table](https://mluttikh.github.io/acme-logistics-mart-demo/tables/shipment.html) says
  under *Meaning* which term each row and column stands for, and links to it.
- [Shipment, the term](https://mluttikh.github.io/acme-logistics-demo/c/shipment.html) says under *In
  the data* which tables hold it, and links back.

## How the two are connected

Each side publishes one file, and the other keeps a copy of it.

| File | From | What it says |
|---|---|---|
| [`meaning/acme-1.1.1.digest.json`](meaning/acme-1.1.1.digest.json) | the vocabulary | Every term, with its definition and status |
| [`bindings.json`](https://mluttikh.github.io/acme-logistics-mart-demo/bindings.json) | this data mart | Every table and column, with the term it means and the address of its page |
| [`rdf/mart.r2rml.ttl`](https://mluttikh.github.io/acme-logistics-mart-demo/rdf/mart.r2rml.ttl) | this data mart | How an RDF tool reads each row as a thing of the vocabulary, in R2RML |

## What is in the repository

- `varda.yaml`: the settings, such as the address of the website and the release of the vocabulary.
- `tables/`: a file for each fact and dimension, in a folder for each subject.
- `codes/`: the code lists, with the term each code stands for.
- `fields/`: the metadata this team keeps itself, such as who owns a table.
- `meaning/`: the pinned release of the vocabulary.
- `.github/workflows/publish.yml`: checks every change, and publishes the website.

## Propose a change from the browser

Every table on the website has *Propose a change*. It opens varda's editor right there, with nothing
to install: try [Carrier](https://mluttikh.github.io/acme-logistics-mart-demo/edit/index.html#/tables/transport/carrier.yaml).
What you change stays in your own browser, until you choose *Changes* and *Ask for these changes*. That
opens an issue here on GitHub, for you to send.

## Try it yourself

```bash
pip install "varda @ git+https://github.com/mluttikh/varda"
git clone https://github.com/mluttikh/acme-logistics-mart-demo
cd acme-logistics-mart-demo
varda edit .                  # change tables in your browser
varda check . --strict        # check the model and what it means
varda site . --out public     # write the website
```

To take over a newer release of the vocabulary, run `varda bind pull acme VERSION`. It says what
changes for these tables.
