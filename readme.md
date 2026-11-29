![My API website preview](https://api.namitoyokota.com/assets/og-images/api.png)

# api.namitoyokota.com

-   **Deployment**: [GitHub](https://github.com)
-   **Format**: [JSON](https://www.json.org/json-en.html)
-   **Documentation**: [Markdown](https://commonmark.org/)

## Endpoints

-   [https://api.namitoyokota.com/bookmarks.json](./bookmarks.json) - List of useful links.
-   [https://api.namitoyokota.com/images.json](./images.json) - List of images for the photography portfolio.
-   [https://api.namitoyokota.com/notes.json](./notes.json) - List of notes in markdown.
-   [https://api.namitoyokota.com/projects.json](./projects.json) - List of side projects.
-   [https://api.namitoyokota.com/socials.json](./socials.json) - List of social medias.
-   [https://api.namitoyokota.com/sounds.json](./sounds.json) - List of sound effects.
-   [https://api.namitoyokota.com/utils.json](./utils.json) - Utility object data like logos, meta images, and loading icons.

## Projects

-   [https://api.namitoyokota.com/projects/workout/index.html](./projects/workout/index.html) - Workout exercise list.
-   [https://api.namitoyokota.com/projects/decision-making-seesaw/index.html](./projects/decision-making-seesaw/index.html) - Help comparing 2 ideas.
-   [https://api.namitoyokota.com/projects/every-day-calendar/index.html](./projects/every-day-calendar/index.html) - Digital version of the Everyday Goal Calendar.
-   [https://api.namitoyokota.com/projects/application-lead-roadmap/index.html](./projects/application-lead-roadmap/index.html) - Personal roadmap from senior frontend engineer to application lead.

## Resources

-   Sounds: [Submit](https://opengameart.org/content/menu-selection-click), [Complete](https://opengameart.org/content/completion-sound)
-   Icons: [Vecteezy](https://www.vecteezy.com/)
-   Mockups: [Screely](https://screely.app/)

## Contribution Guides

### Getting Statistics

Create a new file within the root directory with the name `.env` and fill in the below information:

```
EMAIL="Namito.Yokota@ncontracts.com"
TOKEN=""
ORGANIZATION="venminder"
CREATOR_ID=""
```

### Blug Images

```shell
$ convert -blur 0x500 ./image.jpg ../images-compressed/image.jpg
$ for FILE in *; do convert -blur 0x500 ./$FILE ../images-compressed/$FILE; done
```

### Compress Images

```shell
$ optimizt /path_to_image.jpg
```

### Convert JPG to WEBP

```$
$ cwebp -q 50 ./image.jpg -o ./image.webp
$ for FILE in *; do cwebp -q 50 ./$FILE -o ${FILE%%.*}.webp; done
```
