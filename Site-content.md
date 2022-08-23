Tech and Coffee is mostly written in simple Markdown, but it does contain a few bits of templating to keep everything in line. Here's a rundown of how it all hangs together.

## Templates

Astro templates form the foundation of the content on the website. Unless you want to change the fundamental design of the site, you shouldn't need to edit these. It's still good to know what goes into them, though!

### The Base template

The Base template (`src/layouts/Base.astro`) contains the root HTML document that renders on each page of the site. This contains:

- The `<head>` tags
- The `<body`> tags
- The `<header>` tag and enclosed `<nav>` bar

The navigation links for the site are currently hardcoded in this file in a list.

### The Post template

The Post template (`src/layouts/Post.astro`) contains a few bits of formatting that apply to each page. It renders the following:

- The `<main>` tags
- The `<article>` tags
- The `<h1>` title of each page.

The content of our Markdown files is inserted where the `<slot />` directive appears. The `{content.title}` in the header tag is rendered from the frontmatter of the Markdown file.

## Components

To make reusable, advanced elements in Astro you can create components. We only use a few for our site, but here are some notes about how they work.

### Credit component

The `Credit` component (`src/components/Credit.astro`) is used to render a nice little shoutout message on the site. You can call it in a `.mdx` file like so:

```jsx
import Credit from "../components/Credit.astro";

<Credit>
The Tech and Coffee logo was created by Joey Esquivel.
</Credit>
```

This renders the following:

![Screen Shot 2022-08-23 at 23 31 48](https://user-images.githubusercontent.com/29224057/186270201-9b5b8e71-a41c-4ae6-80a0-c3646531d667.png)

> **Tip**: The content inside the `<Credit>` tags can be formatted as Markdown

### Photo album component

The `PhotoAlbum` component (`src/components/PhotoAlbum.astro`) can be used to create a responsive grid of photos from a JSON file.

For example: you can loop through a JSON file of photos and generate a 2 column grid like so:

```jsx
import PhotoAlbum from "../components/PhotoAlbum.astro";
import mediaPhotos from "../data/photos.json";

<PhotoAlbum entries={mediaPhotos.photos} />
```

This renders the following:

![Screen Shot 2022-08-24 at 00 02 08](https://user-images.githubusercontent.com/29224057/186274222-9b106c19-353a-4d8e-aa6d-a9f887de795d.png)

See the [Photo data documentation](./Site-data#photos) for more information.

### Link list component

The `LinkList` component (`src/components/LinkList.astro`) generates a responsive list of links from a JSON file. Each list item can contain several links.

For example: you can loop through a JSON file containing links and generate a list like so:

```jsx
import hangoutsList from "../data/hangouts.json";
import LinkList from "../components/LinkList.astro";

<LinkList list={hangoutsList.links}></LinkList>
```

This renders the following:

![Screen Shot 2022-08-24 at 00 04 33](https://user-images.githubusercontent.com/29224057/186274527-2e4001b0-6a97-40f2-a259-b7aa92329194.png)

See the [link data documentation](Site-data#links) for more information.