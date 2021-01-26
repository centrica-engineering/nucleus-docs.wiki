# Markdown

These conventions are really useful when creating a Markdown page. Feel free to use these snippets to add to an existing document.

## Nucleus markdown guide

### Filenames

```
/docs/components/ns-component.md
/docs/community/community.md
/docs/foundations/foundation.md
/docs/page-types/type.md
```

Keep the filename simple and precise. Hyphenate when including two words or the name of a component.

### Front matter

Include the title and description of the page in the [front matter](https://assemble.io/docs/YAML-front-matter.html)

```
---
title: Title of the document
description: Include some phrasing which summarises the document
---
```

Don't include a Heading 1 on any document as the `<h1>` is added automatically as the {{title}} from the front matter.

### Headings

```
## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6
```

Do try and keep to a maximum of heading level 4.

### Paragraph

```
Cloud bread blue bottle sriracha readymade tacos keytar.
```

This should be no surprise that a paragraph is a single line of text.

```
Man bun vegan _aesthetic gochujang_ seitan lo-fi viral.
```

Placing underscores either side of some content will emphasise with italic style.

```
Leggings forage hell of hot chicken, **tofu shoreditch** kinfolk literally subway tile shabby chic.
```

Use two asterisks emboldens stuff.

### Lists

```
* Brunch venmo chambray meditation.
* Skateboard retro pok pok waistcoat.
* Quinoa poutine butcher schlitz.
```

For a bulleted list, begin each line with an asterisk.

```
1. Small batch letterpress thundercats
2. Chia polaroid schlitz tbh ramps
3. Kinfolk lumbersexual
```

Numbered lists are preceeded with numbers.

```
* [ ] Normcore sartorial pour-over vaporware
* [ ] With unchecked checkboxes
* [x] Things that are complete
```

Tasklists can be displayed by placing `* [ ]` at the front of each line and including an x in the box `* [x]` checks the checkbox.

### Links

```
https://nucleus.design/docs/
```

Including a hyperlink

```
[Nucleus documentation](https://nucleus.design/docs/)
```

Adding text to the link will replace the URL with the text

### Images

There are two ways to add images to your document.

```
![Alt text](https://link.to/image)
```

Adding images using the markdown method will render them 100% or full width of the container.

### Table

```
| Table heading | Table heading |
| :--- | :--- |
| Scenester mlkshk trust fund | Kale chips yr sriracha distillery |
| Edison bulb pickled | Selfies listicle waistcoat |
```

Separate each of the headings with `| :--- |` rather than `| -------------- |`

## Adding a new file

When adding a new file you must also add a reference to it in `sidebars.js` with the exception of any Components or Page types. This allows us to influence the order of the pages in the navigation.

### Example of `sidebars.js`

```
module.exports = {
  someSidebar: {

    ...

    'Patterns': [
      'patterns/journeys',
      'patterns/asking-for-information',
      'patterns/experiences',
      'patterns/loading',
      'patterns/messaging',
    ],
    'Page types': aToZ('page-types'),
    'Community': [
      'community/contribute-to-nucleus',
      'community/vanilla-first',
      'community/contribute-to-documentation',
      'community/events',
      'community/releases',
    ],
  }
};
```
