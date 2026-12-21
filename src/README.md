# Source Files 📁

This folder contains the files that make up the CV portfolio website.

## `index.html`

`index.html` is the main HTML document for the site. It defines the visible content and structure, including the navigation, introduction, profile summary, career experience, technical skills, education, and contact details.

The page also links the content to `styles.css` and provides semantic elements and accessibility labels. It is the entry page for the Azure Storage static website.

## `styles.css`

`styles.css` controls the website's visual presentation. It defines the colour palette, typography, spacing, layout, navigation, profile card, experience sections, hover effects, and responsive behaviour.

It uses CSS Grid and media queries to adapt the layout for smaller screens. The stylesheet is applied by the `<link>` element in `index.html`.

## How they work together ⛓️

Browsers load `index.html` as the main page. The HTML provides the content and structure, while `styles.css` makes that content clear and consistent across desktop and mobile devices. Together, these two files form the static website uploaded to the Azure Storage `$web` container.