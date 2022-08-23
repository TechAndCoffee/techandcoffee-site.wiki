Content written on the Tech & Coffee site is written in an extended Markdown format called MDX. MDX files behave exactly like Markdown files, but they give some additional Javascript-like capabilities.

## Creating new content

To create new content, make a new `.mdx` file with the name of the route you want this to go to. For example, if you want a page to appear at `https://techandcoffee.info/beer` you should create a file called `beer.mdx`.

## Frontmatter

Each MDX page needs to contain YAML-formatted frontmatter at the top of the page. The following fields are required for each page:

- `layout` – a relative link to the [template](./Templates) used to format the page. Use `../layouts/Post.astro` in most cases
- `title` – the title of the page

```yaml
---
layout: ../layouts/Post.astro
title: Hangouts
---
```

## Importing data and components

As mentioned above, MDX enables us to make use of some Javascript-like syntax. This includes the ability to import and use [data](./Site-data) and [components](./Components). To import items, add an import statement under your frontmatter:

```jsx
import hangoutsList from "../data/hangouts.json"
import LinkList from "../components/LinkList.astro";
```

Once you have imported items, you can use them in your content. Components take the form of HTML-like tags and can take data as arguments:

```jsx
<LinkList list={hangoutsList.links}></LinkList>
```