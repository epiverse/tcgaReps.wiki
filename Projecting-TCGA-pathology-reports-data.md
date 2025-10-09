## Get the data

The 9,523 embeddings (Gemini 1.5 Flash) for TCGA's Pathology Reports are available in this githup repository at

```html
https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv
```

for simplicity ...

```javascript
url = "https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv"
```

... reading that tsv file with the embeddings as a numerical 9,523 column array, each element itself a numeric array with 768 dimentions

```javascript
tsv = await (await fetch(url)).text();
vec = cli.tsv2vec(tsv)
```