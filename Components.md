To make reusable, advanced elements in Astro you can create components. We only use a few for our site, but here are some notes about how they work.

## Credit component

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

## Photo album component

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

## Link list component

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