
The charts plugin generates scientific visualizations from an author’s HAL publications. It displays:
- bibliometric indicators (number of publications, citations, h-index);
- scientific topic charts extracted from HAL keywords;
- application domain charts derived from HAL domain codes;
- a citations per year histogram, with configurable source ([Semantic Scholar](https://www.semanticscholar.org/), [Scopus](https://www.scopus.com/)).

![charts](https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/plugins/charts/results_citations_metrics.png)

To enable the plugin, follow these steps:

1. Make sure you have added the main hal.js module to your website by following the instructions in the [tutorial](#tutorial).

2. Where you want the charts to appear, insert the following HTML node:
```html
<div id="hal-charts-integrator"></div>
```

3. In the `<head>` section of your page, add the stylesheet:
```html
<link rel="stylesheet" href="./path/to/hal-charts.css">
```
4. Configure the plugin via `hal_bibliography_integrator_conf`. The minimal configuration does not require any key:
```html
<script type="text/javascript">
const hal_bibliography_integrator_conf = {
    // ...
    "plugins": {
        "charts": {}
    }
}
</script>
```

5. At the end of the `<body>` section, add the link to the plugin script:
```html
<script type="text/javascript" src="./path/to/hal-charts.js"></script>
```

---
#### Configuration Options

All options are optional.

```html
<script type="text/javascript">
const hal_bibliography_integrator_conf = {
    // ...
    "plugins": {
        "charts": {

            // Charts to display (all by default)
            // Available keys: "metrics", "thematiques", "domaines", "citations"
            "show": ["metrics", "citations"],

            // Maximum number of categories in topic/domain charts
            "maxCategories": 6,

            // Citation source: Semantic Scholar (recommended, free, native CORS)
            "semanticScholar": {
                "authorId": "2109238827",
                "apiKey":   "your-key" // optional — 8x faster (1 req/s → 10 req/s)
            },

            // Citation source: Scopus (fallback if Semantic Scholar fails)
            "scopus": {
                "apiKey":   "your-elsevier-key",
                "authorId": "57346250300"
            },

            // Manual renaming of automatically detected topics
            "renameThematiques": {
                "deep learning": "Deep Learning",
                "mri":           "MRI"
            },

            // Manual renaming of HAL domains
            "renameDomaines": {
                "spi.signal": "Signal Processing",
                "sdv.can":    "Oncology"
            }
        }
    }
}
</script>
``` 

---
#### Citation Sources

The plugin attempts to retrieve citations in the following order:

| Priority | Source                               | Key Required          | Speed                                    |
| -------- | ------------------------------------ | --------------------- | ---------------------------------------- |
| 1        | **Semantic Scholar** (by `authorId`) | no                    | ~1 req/s without key, ~10 req/s with key |
| 2        | **Semantic Scholar** (by HAL name)   | no                    | same, less reliable results              |
| 3        | **Semantic Scholar** (by HAL DOI)    | no                    | same, batch POST                         |
| 4        | **Scopus**                           | `apiKey` + `authorId` | depends on Elsevier quota                |

To find your **Semantic Scholar Author ID**, go to [semanticscholar.org](https://www.semanticscholar.org/), search for your profile, and copy the number at the end of the URL:

```
https://www.semanticscholar.org/author/firstname-name/123456789
                                                      ^^^^^^^^^
```

To request a **Semantic Scholar API key** (free, increases the limit from 1 to 10 req/s): [semanticscholar.org/product/api](https://www.semanticscholar.org/product/api)

---

**Warnings:**
- Without a configured Semantic Scholar `authorId`, the plugin searches for the author using their HAL identifier. Results may be incorrect if the name is ambiguous.
- Loading citations may take several dozen seconds without an API key, depending on the number of cited publications. A progress message is displayed.
- The citations-per-year chart reflects the **publication year of the citing articles**, consistent with Google Scholar and Web of Science.
