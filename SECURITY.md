# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report them privately through GitHub: go to the **Security** tab of this repo and click **Report a vulnerability** ([direct link](https://github.com/nicedreamzapp/the-farmstand-3d/security/advisories/new)). Only the maintainer sees the report.

Helpful details: what you found, how to reproduce it, your browser and device, and the build number from `version.txt`.

I aim to reply within 3 days and to ship a fix or a clear plan within 30 days, depending on severity. You will be credited in the advisory unless you ask not to be.

## Supported versions

Fixes go into the live build, which is the `index.html` on `main`. Please reload the page before reporting if your tab is on an older build.

## What matters most here

The parts where a mistake could hurt someone:

- the vendor links in the `vendors` array in `index.html`, since a changed link would send visitors to the wrong shop
- A-Frame and the Three.js `CSS3DRenderer`, which load from cdn.jsdelivr.net every time the page opens
- the mobile diagnostics in `index.html` that post to `debug_log.php` on the live server
