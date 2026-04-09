This repository contains a JavaScript module that simplifies the integration of an author's **HAL bibliography** into a website. The code uses the [HAL API](https://api.archives-ouvertes.fr/docs) to retrieve data and displays it in a style similar to the [HAL CV](https://cv.hal.science/). The package also provides several plugins to enhance the displayed information.

# Configure the module

```html
<script type="text/javascript">
    const hal_integrator_config = {
        ...
        "plugins": {
            "plugin-name": {},
        }
    }
</script>
```

# Supported HAL publication types <a name="typelist"></a>

The table below provides the keywords to use in the typeList key to retrieve the full list of publications of a given type. The last column indicates whether the type is supported by the JavaScript module:

| Keyword     | Description 🇬🇧 | Description 🇫🇷| Supported<br/>Pris en charge | Default icon |
| :---------: | ----------- |----------- | :------------: | :------------: |
| ART         | Journal article | Article de journal | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/newspaper-solid.svg" alt="fa-newspaper" width="20"/> |
| COMM        | Conference paper | Communication dans un congrès | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/microphone-solid.svg" alt="fa-microphone" width="20"/> |
| COUV        | Book chapter | Chapitre de livre | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/book-open-solid.svg" alt="fa-book" width="20"/> |
| THESE       | PhD thesis |Thèse | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/graduation-cap-solid.svg" alt="fa-graduation-cap" width="20"/> |
| OUV         | Book | Livre | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/book-solid.svg" alt="fa-book" width="20"/> |
| UNDEFINED   | Preprint | Preprint, document de travail | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/file-pen-solid.svg" alt="fa-file-pen" width="20"/> |
| REPORT      | ? | ? | :x: |  |
| OTHER       | ? | ? | :x: |  |
| MEM         | ? | ? | :x: |  |
| IMG         | Image | Image | :x: |  |
| POSTER      | Conference poster | Poster de conférence |  :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/image-solid.svg" alt="fa-image" width="20"/> |
| ISSUE       | ? | ? | :x: |  |
| PROCEEDINGS | Proceedings | Proceedings | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/file-solid.svg" alt="fa-file" width="20"/> |
| HDR         | | Habilitation à diriger des recherche | :x: |  |
| NOTICE      | ? | ? | :x: |  |
| PATENT      | Patent |Brevet | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/lightbulb-solid.svg" alt="fa-lightbulb" width="20"/> |
| BLOG        | ? | ? | :x: |  |
| REPORT_LABO | ? | ? | :x: |  |
| VIDEO       | Video | Vidéo | :x: |  |
| REPORT_MAST | ? | ? | :x: |  |
| LECTURE     | Lesson | Cours | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/book-open-solid.svg" alt="fa-book-open" width="20"/> |
| REPORT_LPRO | ? | ? | :x: |  |
| REPORT_LICE | ? | ? | :x: |  |
| TRAD        | ? | ? | :x: |  |
| SOFTWARE    | Software | Logiciel | :heavy_check_mark: | <img src="https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/icons/microchip-solid.svg" alt="fa-microchip" width="20"/> |
| CREPORT     | ? | ? | :x: |  |
| PRESCONF    | ? | ? | :x: |  |
| REPORT_DOCT | ? | ? | :x: |  |
| REPORT_ETAB | ? | ? | :x: |  |
| MAP | ? | ? | :x: |  |
| SON | ? | ? | :x: |  |
| REPORT_FORM | ? | ? | :x: |  |
| REPORT_GMAST | ? | ? | :x: |  |
| OTHERREPORT | ? | ? | :x: |  |
| NOTE | ? | ? | :x: |  |
| SYNTHESE | ? | ? | :x: |  |
| REPORT_FPROJ | ? | ? | :x: |  |
| REPORT_GLICE | ? | ? | :x: |  |
| REPACT | ? | ? | :x: |  |
| MEMLIC | ? | ? | :x: |  |
| REPORT_RFOINT | ? | ? | :x: |  |
| REPORT_COOR | ? | ? | :x: |  |
| ETABTHESE | ? | ? | :x: |  |
| REPORT_RETABINT | ? | ? | :x: |  |
| MANUAL | ? | ? | :x: |  |
| DOUV | ? | ? | :x: |  |

# Limitations

- Only one publication section per page is supported when the *hal.js* script is loaded.
