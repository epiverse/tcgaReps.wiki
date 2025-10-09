## Get the data

The embeddings (Gemini 1.5 Flash) for TCGA's Pathology Reports is available in this githup repository, at ```javascript
tsv = await (await fetch('https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv')).text()
```