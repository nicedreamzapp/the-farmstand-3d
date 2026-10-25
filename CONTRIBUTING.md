# Contributing

Thanks for taking a look. The whole marketplace is one `index.html`, and the copy in this repo is
the one serving live, so a bug report from your phone or browser is useful even if you never send
code.

## Reporting a problem

Open an [issue](https://github.com/nicedreamzapp/the-farmstand-3d/issues/new/choose). The things
that make it quick to fix:

- your device, OS and browser (with version), or the VR headset you used
- how you were moving: joystick, WASD and mouse, click-to-walk, the guided tour or the directory
- the build number from `version.txt` (it is also `MK_BUILD` in `index.html`)
- a screenshot or screen recording, and any errors from the browser console

## Running it locally

```bash
git clone https://github.com/nicedreamzapp/the-farmstand-3d.git
cd the-farmstand-3d
python3 -m http.server 8000
# open http://localhost:8000
```

You need an internet connection, because A-Frame and a Three.js add-on load from jsDelivr. For VR,
serve it over HTTPS. On phones the page posts diagnostics to `debug_log.php`, which is not in this
repo, so those requests fail quietly when you run it yourself.

## Tests

There are no automated tests. Before sending a change, check it by hand on a desktop browser and on
a phone: walk with WASD and the joystick, click a booth, run the guided tour, find a golden jar,
and rotate or resize the screen.

## Pull requests

Small and focused is easiest to review. For big changes, open an issue first so we can talk it
through. Say which devices and browsers you tested on.

Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).
