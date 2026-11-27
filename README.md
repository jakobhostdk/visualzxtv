# visualzxtv

Phosphor-lab CRT television receiver — the thing a ZX Spectrum's ULA
would actually plug into. Beige plastic cabinet, chunky knobs you
drag to twist, five channels (Spectrum / static / colour bars / test
card), and a Degauss button for that satisfying hue warp.

Subscribes to the **ZX bus** — the ULA page's `ula.border` events
tint the picture in real time; `kbd.press` of a digit switches the
channel; `0` toggles power. Sends `tv.channel`, `tv.power`,
`tv.degauss` back.

Companion component. Appears in
[visualzx](https://visualzx.traeck.it) under the TV slot.

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualzxtv.traeck.it](https://visualzxtv.traeck.it).
