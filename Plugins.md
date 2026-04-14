This package provides plugins to extend the module’s functionality. Plugins are configurable through the dictionary contained in the "plugins" key of the *hal_bibliography_integrator_conf* variable:

```html
<script type="text/javascript">
    const hal_bibliography_integrator_conf = {
        ...
        "plugins": {
            "plugin-name": {},
        }
    }
</script>
```