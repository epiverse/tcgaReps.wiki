## Get the data

The 9,523 report embeddings (Gemini 1.5 Flash) for TCGA's Pathology Reports are available in this githup repository at

```html
https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv
```

for simplicity ...

```javascript
url = "https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv"
```

..., now reading that tsv file with the embeddings as a numerical 9,523 column array, each element itself a numeric array with 768 dimensions.

### get some help

A small cli (command line interface) is being developed to help with the data wrangling. You can get the cli by importing it to your browser console: 

```javascript
cli = await import('https://epiverse.github.io/cli/cli.mjs')
```

or by moving the analysis to cli's own live app, at https://epiverse.github.io/cli

```javascript
tsv = await (await fetch(url)).text();
vec = cli.tsv2vec(tsv)
```

## Get the Metadata

The metadata is a simple 4 column table with the row number, cancer_type, patient, and full cancer_name. That file is conveniently kept and maintained as a [gist](https://gist.github.com): https://gist.githubusercontent.com/jonasalmeida/83ebc7506bf52f60d50384f028715b47/raw/14bf85d905403a7ce37cfc5554218ce1eaa37f7d/cancer_type_name_meta.tsv . If additional metadata is needed, it would just have to be packed as additional columns in this table, or be provided as additional metadata tables to the projector [configuration JSON file](https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/315b6b2b9ab6072e4b2d34eec4e80a73/raw/d462c177efbb6c5a46fe681882c7bae8a8c52caf/embeddings_9523).

## Projecting
The tensorflow projector is an interactive application at https://projector.tensorflow.org and provides basic dimensionality reduction via PCA, TSNE, and UMAP. The configuration of a projection is performed by keeping the specification of sources listed appropriately and hosted as a JSON file, as in 
```javascript
{
  "embeddings": [
    {
      "tensorName": "tcgaPathEmbeddings_9523",
      "tensorShape": [
        9523,
        768
      ],
      "tensorPath": "https://raw.githubusercontent.com/epiverse/tcgaReps/refs/heads/main/embeddings_9523.tsv",
      "metadataPath": "https://gist.githubusercontent.com/jonasalmeida/83ebc7506bf52f60d50384f028715b47/raw/14bf85d905403a7ce37cfc5554218ce1eaa37f7d/cancer_type_name_meta.tsv"
    }
  ]
}
```
the projection composition ...

> https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/d8bc4ffb60ce46ca4a6e49aa05a863e7/raw/67ce406f93f466e96e823f013bcea0727fd6d3ab/embeddings_9523.json

... can now be used to distribute the config of this projection of TCGA Pathology reports. For convenience, this was mapped to a URL shortener , https://bit.ly/48z9RoN, which directs you to 
```javascript
https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/315b6b2b9ab6072e4b2d34eec4e80a73/raw/d462c177efbb6c5a46fe681882c7bae8a8c52caf/embeddings_9523 
```
