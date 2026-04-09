# Add a new plugin 

# Adding support for new HAL types

To add support for a new publication type, follow these steps:
1. Clone this Git repository.
2. Open the *hal-utils.js* file in your local repository.
3. In the *hal_helpers* variable, add a new entry for the new publication type:

```json
{
   "TYPE": {
       "icon": "icon class",
       "title_en": "section title for this publication type"
   }
}
```

Make sure to replace "TYPE" with the keyword corresponding to the new publication type. Specify the icon class using an icon provided by [Font Awesome](https://fontawesome.com/icons). Also provide the section title in English for this publication type.

4. Update the [wiki](https://github.com/tschmoderer/hal-bibliography-integrator/wiki#list-of-supported-hal-publication-types-) files by adding the new supported type to the table.
5. Once your changes are complete, you can contribute by opening a pull request on this repository or by sending the updated version via email to [T. Schmoderer](mailto:timothee.schmoderer[at]univ-orleans.fr).

