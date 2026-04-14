
The **artscore** plugin (article score) adds metrics to publications of type ART (journal articles). The plugin retrieves journal metrics ([SJR](https://www.scimagojr.com/journalrank.php), [quartile](https://www.scimagojr.com/journalrank.php), [h-index](https://www.scimagojr.com/journalrank.php), [CiteScore](https://www.scopus.com/sources)) as well as citation counts from [semantic scholar](https://www.semanticscholar.org/). 

![artscore-light](https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/plugins/artscore/artscore-light.png)

To enable the plugin, follow these steps:

1. Make sure you have added the main *hal.js* module to your website by following the 1.instructions in the [tutorial](#tutorial).

2. In the `<head>` section of your page, add the stylesheet:
```html
<link rel="stylesheet" href="./path/to/hal-artscore.css">
```

3. To retrieve information from [scopus](https://www.scopus.com/sources) (to obtain the journal’s CiteScore), obtain an API key from this [link](https://dev.elsevier.com/) and configure the plugin using the variable:
```html
<script type="text/javascript">
const hal_bibliography_integrator_conf = {
    ...
    "plugins": {
        "artscore": {
            "scopus": {
                "apiKey": "your-api-key",
            }
        }
    }
}
</script>
``` 
At the end of the `<body>` section, add the link to the plugin script:
```html
<script type="text/javascript" src="./path/to/hal-artscore.js"></script>
```

**Warnings**:

- Only items of type "ART" (journal articles) are processed.
- Some issues related to missing data can be resolved by manually configuring the plugin; see the [documentation](https://tschmoderer.github.io/hal-bibliography-integrator/).
