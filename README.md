# pizzamart

Static pizza-ordering page packaged as a NetBeans web project. The source consists of `web/index.html`, CSS files and images; there is no Java source and no server-side ordering logic.

## What it does

- `web/index.html` presents a "Pizza Mart" navbar and menu cards for Margherita, Pepperoni, Quattro Stagioni, Spicy Monkey and drinks. Most cards have a front face with a description and a back face with small, medium and large prices; one card showing a Dash logo has only a front face.
- `css/rotating-card.css` implements the card-flip effect with CSS 3D transforms.
- Inline jQuery defines an `order` object of counters and an `update(order)` function. The function binds click handlers with selectors such as `$('marS')` instead of class selectors such as `$('.marS')`, and the anchor elements only call `update(order)` without matching the selectors. The counters therefore do not update as intended, and no order total or order panel is implemented.
- The page loads jQuery 3.1.1, Bootstrap 3.3.7 and Font Awesome 4.5.0 from CDNs. One card image is loaded from `dash.org`.
- `build/web` is stale generated NetBeans output. Its `index.html` differs from `web/index.html` and shows a simpler list layout without the cards.

## Layout

- `web/index.html` - the menu page, styles and inline JavaScript.
- `css/` - `bootstrap.css` and `rotating-card.css`.
- `img/` - pizza, drink and background images.
- `build.xml` - Ant build file importing `nbproject/build-impl.xml`.
- `nbproject/` - NetBeans project configuration, including `project.properties` and `private/private.properties`.
- `src/conf/MANIFEST.MF` - manifest used when packaging.
- `build/web/` - generated web output, including `WEB-INF/glassfish-web.xml`.

## Requirements

- NetBeans 8.2 with the Java web project support.
- Ant 1.6.5 or newer (minimum version declared in `nbproject/project.xml`).
- GlassFish Server, configured as `gfv3ee6` in `nbproject/project.properties`. Java source and target levels are 1.8, although the project contains no Java files.
- The `nbproject/private/private.properties` file contains absolute Windows paths for the original machine's NetBeans and GlassFish installations. It must be regenerated or edited before building or deploying elsewhere.

## Build / Run

From the project root, with Ant and a configured GlassFish installation:

```sh
ant dist
```

This builds `dist/pizzamart.war` through the `dist` target in `nbproject/build-impl.xml`. `ant run` deploys the WAR to the configured GlassFish server and opens a browser. Because the application is entirely static, `web/index.html` can also be opened directly in a browser; its `../css` and `../img` paths assume the page remains under `web/`.

## Tests

No test sources or test classes are included. `build-impl.xml` defines test targets, but there is nothing for them to run.

## Status / Notes

The last commit is 2017-03-15, with the message "javascript counter is working, needs another function to display results in Order panel". The current `web/index.html` selector code does not match that description, and the order display was not completed. No license file is present.
