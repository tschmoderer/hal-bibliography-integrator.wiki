# Minimal example 

To integrate a HAL bibliography into a website, you will need the researcher's HAL unique identifier: [idHal](https://doc.archives-ouvertes.fr/identifiant-auteur-idhal-cv/).

## Tutorial

0. Download the latest [release](https://github.com/tschmoderer/hal-bibliography-integrator/releases) and extract the *hal-bibliography-integrator.min.es.js* and *hal-bibliography-integrator.css* files from the "dist.zip" archive.

1. Insert the following HTML node where you want to display the bibliography:

   ```html
   <div id="hal-bibliography-integrator"></div>
   ```

2. In the `<head>` of your page, add the following code to load the CSS resources:

   ```html
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.3.0/css/all.min.css" integrity="sha512-SzlrxWUlpfuzQ+pcUCosxcglQRNAq/DZjVsC0lE40xsADsfeQoEypE+enwcOiGjk/bSuGGKHEyjSoQ1zVisanQ==" crossorigin="anonymous" referrerpolicy="no-referrer" />
   <link rel="stylesheet" href="./path/to/hal-bibliography-integrator.css">
   ```

3. (*Optional*) If some article titles contain mathematical expressions, you can ensure proper rendering by adding the following code to the `<head>` of your page:

   ```html
   <script>
        MathJax = {
            tex: {
                inlineMath: [['$', '$'], ['\\(', '\\)']],
                processEscapes: true,
                tags: "all"
            },
            svg: {
                fontCache: 'global'
            },
            loader: {
                load: ['[tex]/html']
            }
        };
    </script>

    <script defer src="https://cdn.jsdelivr.net/npm/mathjax@4/tex-svg.js"></script>
   ```

4. At the end of the `<head>` section of your HTML page, add the following code and configure the target **idHal** and the list of desired publication types (see the supported types list below). The debug key enables additional logs in the browser console.
   ```html
   <script type="text/javascript">
        const hal_bibliography_integrator_conf = {
            "id": "idHal",  // enter HAL identifier
            "typeList": [   // Configure documents to fetch
                "THESE",
                "ART",
                "PROCEEDINGS",
                "UNDEFINED",
                "COMM"
            ],
            "doit": true,         // trigger
            "debug": false,       // disable logs
            "onLoad": "expanded", // section default behavior (expanded || collapsed)
        }
    </script>

   ```
    *Note*: The different publication sections are displayed in the order defined in the *typeList* array.

5. At the end of the `<body`> of your HTML page, add the following code to load and start the module:

   ```html
   <script type="module">
    import { hbi_start } from './path/to/hal-bibliography-integrator.min.es.js'
    hbi_start(hal_bibliography_integrator_conf);
    </script>
   ```

## Result

![result](https://github.com/tschmoderer/hal-bibliography-integrator/blob/dbbca892801e81a592d4d323d204b1b40e593df8/.github/img/result.png)