
The **wordcloud** plugin allows you to integrate a keyword cloud associated with an author. The keywords are extracted from the publications displayed by the main module. Therefore, to use this plugin, you must follow the procedure described in the tutorial above to integrate the main module. However, if you want to display only the word cloud without the publications, you can simply add the following style:
```html
<style>
  #hal-bibliography-integrator {display: none;}
<style>
```

![wordcloud-light](https://github.com/tschmoderer/hal-bibliography-integrator/blob/15038cde7345d0bf0cb3a94ded936433bffeff86/.github/img/plugins/wordcloud/wordcloud-light.png)

To integrate the author's keyword cloud into your page, follow these steps:

1. Where you want the keyword cloud to appear, insert the following HTML node:
```html
<div id="hal-wordcloud-integrator"></div>
```

2. In the <head> section of your page, add the link to the stylesheet specific to the word cloud. Make sure to specify the correct path to the *hal-wordcloud.css* file:
```html
<link rel="stylesheet" href="./path/to/hal-wordcloud.css">
```

3. At the end of the `<body>` section of your page, add the following script to load the *hal-wordcloud.js* file. Also make sure to specify the correct path:
```html
<script type="text/javascript" src="./path/to/hal-wordcloud.js"></script>
```