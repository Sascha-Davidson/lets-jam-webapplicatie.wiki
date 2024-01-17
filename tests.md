# 🧪 Tests

## Global CSS file loading test

In PageSpeed Insights the website scored a bit low. There was a layout shift that us caused by the fonts. We imported the `global.css` styling in the root `+layout.svelte`. I wanted to test if that caused a delay in loading time. So my plan was to save these scores with the `global.css` being imported in the `+layout.svelte`