Welcome to the documentation for the [Tech and Coffee website](https://techandcoffee.info). Here you can find information about how the site is built and how you can work with it.

## General information

This website is built using the following stack:

- [Astro static site generator](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com)
- [Netlify](https://netlify.com)

Most [content](../Content) on the website is written in [Markdown](https://www.markdownguide.org/), but we also make use of some [Typescript](https://www.typescriptlang.org/)-based templating to make the magic happen. Templating is split into two component parts:

- [Templates](../Templates) - templates shape the core information on the website and automate the process of creating new pages
- [Components](../Components) – components are reusable snippets of code that can generate HTML with [JSON data](../Site-data) or simple text