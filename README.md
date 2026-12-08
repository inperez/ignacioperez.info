# ignacioperez.info

Single-page site. The figure in the middle is a clock: the central mass is the
year, and five bodies around it carry month, day, hour, minute and second. Sizes
come from the current values, angles from the current time, read in the
visitor's own timezone. No two visitors see the same drawing.

## Structure

    index.html                        the whole site, no build step
    fonts/                            Fragment Mono, self-hosted (SIL OFL 1.1)
    .nojekyll                         tells GitHub Pages to serve files as-is

## Deploying on GitHub Pages

Push to a repository, then Settings > Pages > Build and deployment, source
"Deploy from a branch", branch `main`, folder `/ (root)`. Nothing to compile.

## Hidden controls

Konami code (up up down down left right left right B A) opens a test panel:
sliders scrub any date and time to preview the figure it produces, and the
orbit mode can be switched between rings, hybrid and planetary.

From the console:

    setMode('day' | 'night' | 'auto')     force the palette
    setOrbit('rings' | 'hybrid' | 'planetary')
    __clock.setSim(new Date(2100, 11, 31))
    __clock.clearSim()

## Tuning

All at the top of the script in `index.html`:

    FILL        overall size of the system on screen (1.15)
    W_BIAS      how much screen width drives that size (0.62)
    SZ          per body, [base, span] in units
    HOUR_12     hour body on a 12h dial rather than 24h
    LIVELY      false = true clock rates, so angles match the time

Orbit radii are the `@keyframes br-*` rules; blob fusion is the `U * 1.5`
factor in `setBlur()`; grain strength is `--grain` on each theme.

## Contact

The address is not written in the markup. It is assembled from two base64
fragments when the Contact link is used, which defeats scrapers that read HTML
but not ones that execute JavaScript.
