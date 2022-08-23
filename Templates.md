Tech and Coffee is mostly written in simple Markdown, but it does contain a few bits of templating to keep everything in line. Here's a rundown of how it all hangs together.

Astro templates form the foundation of the content on the website. Unless you want to change the fundamental design of the site, you shouldn't need to edit these. It's still good to know what goes into them, though!

## The Base template

The Base template (`src/layouts/Base.astro`) contains the root HTML document that renders on each page of the site. This contains:

- The `<head>` tags
- The `<body>` tags
- The `<header>` tag and enclosed `<nav>` bar

Navigation links are automatically built from a [data file](./Site-data#navigation-links).

## The Post template

The Post template (`src/layouts/Post.astro`) contains a few bits of formatting that apply to each page. It renders the following:

- The `<main>` tags
- The `<article>` tags
- The `<h1>` title of each page.

The content of our Markdown files is inserted where the `<slot />` directive appears. The `{content.title}` in the header tag is rendered from the frontmatter of the Markdown file.