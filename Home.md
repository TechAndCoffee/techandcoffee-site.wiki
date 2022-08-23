Welcome to the documentation for the [Tech and Coffee website](https://techandcoffee.info). Here you can find information about how the site is built and how you can work with it.

## General information

This website is built using the following stack:

- [Astro static site generator](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com)
- [Netlify](https://netlify.com)

Most [content](../Content) on the website is written in [Markdown](https://www.markdownguide.org/), but we also make use of some [Typescript](https://www.typescriptlang.org/)-based templating to make the magic happen. Templating is split into two component parts:

- [Templates](../Templates) - templates shape the core information on the website and automate the process of creating new pages
- [Components](../Components) – components are reusable snippets of code that can generate HTML with [JSON data](../Site-data) or simple text

This site is deployed by Netlify whenever a new commit is pushed. The badge on the repository README shows the build status.

[![Netlify Status](https://api.netlify.com/api/v1/badges/10aef63a-0f78-4967-95cf-1e9c221121b8/deploy-status)](https://app.netlify.com/sites/transcendent-mochi-2cb59b/deploys)