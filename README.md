# ColBERT Late Interaction Lab

An interactive, source-linked explainer for ColBERT's token-level MaxSim retrieval. Compare late interaction with a single pooled vector, inspect the similarity matrix, step through query-token matches, and rerank three teaching documents.

## Run locally

```sh
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000/`.

## Public page

https://openagent.studio/colbert-late-interaction-maxsim-lab-20260812-143458/

The page is a standalone HTML, CSS, and JavaScript artifact. It uses transparent hand-authored teaching vectors and does not call a model or content-generation API.
