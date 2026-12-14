# Neumorphic analog clock

The analog hands, digital time and date follow the device clock and local time zone. The display updates once per second.

## Run

Open `index.html` directly in a modern browser. The HTML, CSS and clock image are self-contained. No package installation or build is needed.

## Themes

The switch shows the active theme with a sliding indicator and an underlined label. Click it or focus it and press Space or Enter. The default is dark.

With browser storage enabled, the selection survives reloads and syncs between tabs on the same origin. Clearing the saved theme resets other open tabs to dark. With storage disabled, the switch still works for the current page.

For a local cross-tab check, run `python3 -m http.server 8000` and open [the clock](http://localhost:8000) in two tabs. Toggle the theme in either tab and confirm that both update while the seconds advance.

[Original project](https://madhurgupta.web.app/project/analog-clock)
