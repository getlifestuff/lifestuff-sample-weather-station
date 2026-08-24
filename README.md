# Weather Station — LifeStuff sample widget

Reads a weather station on your LAN — demonstrates RFC1918 network permissions, a settings-supplied token, and custom request headers.

A **sample widget** for [LifeStuff](https://getlifestuff.com). Widgets are self-contained
HTML/CSS/JS that run sandboxed on the LifeStuff wall.

## Files
- `index.html` — the widget (entry point)
- `manifest.json` — id, sizes, permissions
- `settings.schema.json` — user-configurable settings

## Permissions
- `network:192.168.0.0/16`
- `network:10.0.0.0/8`
- `network:172.16.0.0/12`
- `storage:512KB`

## Install
In LifeStuff: **Settings → Widgets → enable Developer mode → Install from GitHub URL**, then paste:

```
github.com/getlifestuff/lifestuff-sample-weather-station
```

LifeStuff downloads the `main` branch archive on demand.

## License
MIT — © 2026 Inflect LLC. Use these as a starting point for your own widgets.
