# 🧪 Tests

## Global CSS file loading test

In PageSpeed Insights the website scored a bit low. There was a layout shift that us caused by the fonts. We imported the `global.css` styling in the root `+layout.svelte`. I wanted to test if that caused a delay in loading time. So my plan was to save these scores with the `global.css` being imported in the `+layout.svelte`

## User tests

### Statsreader/[uid] page

#### Taken

1. Ga naar `/statsreader/2`.
2. Open fullscreen dmv de `Toggle fullscreen` knop.
3. Sluit fullscreen dmv de `Toggle fullscreen` knop.
4. Open fullscreen dmv de `f` toets op je toetsenboard.
5. Sluit fullscreen dmv de `f` toets op je toetsenboard.

#### Scenario's

1. Je bent een commentator die graag de statstieken wilt oplezen voor een wedstrijd. Je wilt graag meer ruimte voor de statistieken scherm en opent daarom alleen het statistieken gedeelte op volledig scherm.

#### Feedback

- `Toggle fullscreen` knop mag wel wat duidelijker.