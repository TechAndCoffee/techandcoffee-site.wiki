Tech and Coffee is mostly written in pure markdown, but to facilitate the automatic generation of components we store some information as JSON files. Here is a breakdown of the different file structures.

## Photos

A photo object contains the following fields:

| Field          | Data type | Required? | Description                                                 |
|----------------|-----------|-----------|-------------------------------------------------------------|
| `url`          | String    | Yes       | The relative URL of the photo                               |
| `title`        | String    | No        | The title of the image                                      |
| `description`  | String    | No        | A description of the image, placed in the `alt` tag         |
| `inverted`     | Boolean   | No        | Whether the image is inverted or not. Defaults to `false`   |
| `download_url` | String    | No        | The download link for the file. Defaults to the `url` value |

A minimal example might look like this:

```json
{
   "photos": [
      {
         "url": "/images/tac_logo_hires.webp",
         "title": "Tech and Coffee logo (hi res)",
         "description": "A high resolution render of the TAC logo",
         "inverted": false,
         "download_url": "https://photos.app.goo.gl/NFN8N8ypgbFMZuMp9"
      },
      {
         "url": "/images/tac_logo_standard.webp"
      }
   ]
}
```

You can use photo files to populate the [PhotoAlbum](./Site-content#photo-album-component) component.

## Links

Each object in a link file contains the following fields:

| Field         | Data type | Required? | Description                                   |
|---------------|-----------|-----------|-----------------------------------------------|
| `name`        | String    | Yes       | The name of th object.                        |
| `icon`        | String    | No        | A link to the icon associated with the object |
| `description` | String    | No        | A description of the objedct                  |
| `links`       | Array     | Yes       | An array of link objects                      |

A link object contains the following fields:

| Field  | Data type | Required? | Description                 |
|--------|-----------|-----------|-----------------------------|
| `name` | String    | Yes       | The name of the link object |
| `url`  | String    | Yes       | The URL of the link object  |

An example file might look like this:

```json
{
   "people": [
      {
         "name": "Bob Bobson",
         "icon": "/icons/bob.webp",
         "description": "A cool dude",
         "links": [
            {
               "name": "Website",
               "url": "https://techandcoffee.info"
            },
            {
               "name": "Twitter",
               "url": "https://twitter.com/bobbobsoniscool"
            }
         ]
      }
   ]
}
```

You can use link objects to populate the [LinkList](./Site-content#link-list-component) components.

## Navigation links

Navigation links form the routes listed on the top nav bar. If you don't add your new page here, users won't be able to find it easily!

The navigation link object contains the following fields:

| Field   | Data type | Required? | Description                              |
|---------|-----------|-----------|------------------------------------------|
| `name`  | String    | Yes       | The name of the page                     |
| `route` | String    | Yes       | The relative of the page (e.g. `/about`) |


An example file might look like this:

```json
[
   {
      "name": "Home",
      "route": "/"
   },
   {
      "name": "About",
      "route": "/about"
   }
]
```