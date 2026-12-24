# entheo-temple-games

A proposal for a recurring games meetup at Entheo Temple, served by GitHub Pages at `catterwaul.github.io/entheo-temple-games/`.

## Editing the text

All of the page's words live in Markdown files. GitHub Pages builds them into the page automatically after every commit, so there's nothing to install or run.

- **`intro.md`**: the opening matter for the ministers.
- **`_events/`**: one file per event. The top of each file, between the `---` lines, holds the event's title, its order on the page, and its image. Everything below that is the event's description, written the way it would appear on Heylo: each line break you type shows up on the page.

To add an event, copy one of the files in `_events/`, give it the next `order` number, and change its contents. Images go in `images/`.

`index.html` is only the template that lays the page out; you shouldn't need to touch it.
