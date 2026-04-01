# World Clock

A minimal, dark-themed world clock that lets you monitor multiple timezones side-by-side in your browser. No install required — just open `index.html`.

![World Clock with 4 timezones](screenshot.png)

## Usage

Open `index.html` in any modern browser. That's it — no server, no build step.

### Adding a timezone

Click the **+** button in the bottom-right corner. A search picker appears — type a timezone name, city, region, or abbreviation (e.g. `Tokyo`, `IST`, `Eastern`, `Europe/Paris`) and click a result to add it as a new pane.

### Removing a timezone

Hover over any pane and click the **×** button that appears in its top-right corner.

### Focusing a pane

Click any pane to expand it to full screen so the clock is easier to read. Click it again (or click another pane) to return to the grid view.

### UTC epoch timestamp

The UTC pane displays the current Unix epoch timestamp beneath the clock. Click the copy icon next to it to copy the value to your clipboard.

## Features

- Up to **6 timezone panes** displayed simultaneously in a responsive grid
- Live **second-by-second** updates
- **Search** by IANA timezone ID, city name, region, or common abbreviation (PST, JST, IST, etc.)
- Each pane gets a distinct accent color for easy identification
- Click any pane to **focus** it full-screen
- UTC pane shows the **Unix epoch** with a one-click copy button
- Works entirely offline — no backend or network requests needed
