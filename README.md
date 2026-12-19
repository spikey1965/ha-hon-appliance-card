# hOn Washer & Dryer Card for Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/docs/faq/custom_repositories/) [![Validate](https://github.com/spikey1965/ha-hon-appliance-card/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/spikey1965/ha-hon-appliance-card/actions/workflows/validate.yml) [![Release](https://img.shields.io/github/v/release/spikey1965/ha-hon-appliance-card)](https://github.com/spikey1965/ha-hon-appliance-card/releases/latest) [![Downloads](https://img.shields.io/github/downloads/spikey1965/ha-hon-appliance-card/total)](https://github.com/spikey1965/ha-hon-appliance-card/releases) [![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bobgreggr)

Dashboard cards for washing machines and tumble dryers in the hOn app (Haier, Candy, Hoover), for Samsung machines through SmartThings or LocalThings ([see below](#samsung-smartthings)), and with the hon-revived integration ([see below](#hon-revived)). The machine looks like the real thing: the time left on its own display, a progress ring round the door, laundry spinning in the drum, and buttons to pause it or start a programme without walking to the utility room.

**📖 [Step-by-step guide and live demo](https://mymediabuild.uk/home-assistant-washer-dryer-card/)** · **☕ [Buy me a coffee](https://buymeacoffee.com/bobgreggr)**

> Version 3 of this card is free on [my website](https://mymediabuild.uk/home-assistant-washer-dryer-card/). It adds cycle details, every washing function, and the drying options when you press Start.

![Washer and dryer card demo](images/demo.gif)

## What it does

- **The machine's own display:** the time left counts down every second, with the percentage done underneath. Before a cycle it shows the programme's length and "Ready", like the machine.
- **A progress ring round the door:** blue for the washer, orange for the dryer, light blue while the dryer cools down, green when it's finished.
- **A drum that turns while it runs**, with water in the washer and a warm glow in the dryer. The current phase (Washing, Rinse, Spin, Drying, Cooldown) sits on the glass.
- The programme, temperature and spin speed or dry level, and the finish time. When idle, the total number of cycles.
- Door and Remote Control icons.
- **Pause, Resume, Standby and Off buttons**, shown when the machine's Remote Control is on. Standby and Off cancel the cycle, so they ask first.
- **A programmes card:** your favourite programmes as buttons, plus a searchable list of the rest. Tap one, confirm, and it starts.
- **8 languages:** English, Deutsch, Français, Italiano, Español, Nederlands, Polski and Português, following Home Assistant's language ([see below](#languages)).

Both cards are in one file, with the pictures built in.

| Running | Finished / cooling down |
|---|---|
| ![Running](images/running.webp) | ![Finished](images/finished.webp) |

| Start a programme | Standby confirm |
|---|---|
| ![Programmes](images/programmes.webp) | ![Standby](images/standby.webp) |

## Requirements

- Your washer and/or dryer added to the **hOn** app on your phone.
- The hOn custom integration. **[gvigroux/hon](https://github.com/gvigroux/hon)** is the actively maintained fork. The older Andre0512 version no longer logs in. Install it from **Settings → Marketplace** (before 2026.11, add it in HACS under **⋮ → Custom repositories**), restart Home Assistant, then add **hOn** under **Settings → Devices & services**.
- **Remote Control** switched on at the machine if you want to start, pause or stop it from Home Assistant. Without it the card still shows everything; it just can't send commands.

## Install

### Marketplace (recommended)

1. In **Settings → Marketplace**, search for **hOn Washer & Dryer Card**.
2. Open it, click **Install**, and reload your browser.

The first time you use Marketplace, tick **I understand the risks and agree** and click **Continue**.

On a version older than 2026.11, Marketplace is still called HACS. Use **Download** in place of Install.

### Manual

1. Download `hon-appliance-card.js` from the [latest release](../../releases/latest).
2. Copy it to `config/www/hon-appliance-card.js`.
3. Go to **Settings → Dashboards → ⋮ → Resources**, add `/local/hon-appliance-card.js?v=2.6.0` as a **JavaScript module**, then reload your browser.

## Use

This puts each machine above its programme buttons, washer on the left and dryer on the right:

```yaml
type: grid
columns: 2
square: false
cards:
  - type: vertical-stack
    cards:
      - type: custom:hon-appliance-card
        appliance: washer
        max_width: 380px
      - type: custom:hon-programmes-card
        appliance: washer
  - type: vertical-stack
    cards:
      - type: custom:hon-appliance-card
        appliance: dryer
        max_width: 380px
      - type: custom:hon-programmes-card
        appliance: dryer
```

The cards look for entities starting `washing_machine` and `tumble_dryer`, which is what the hOn integration creates if your machines are called "Washing machine" and "Tumble dryer" in the hOn app. If yours are different, find your machine's power sensor under **Settings → Entities** (it ends in `_status`, for example `binary_sensor.hoover_washer_status`) and add the start of its name:

```yaml
type: custom:hon-appliance-card
appliance: washer
entity: hoover_washer
```

### Options

| Option | Card | What it does |
|---|---|---|
| `appliance` | both | `washer` or `dryer` (required) |
| `integration` | both | `hon` (default), `smartthings` or `localthings` for Samsung machines, or `hon-revived` |
| `entity` | both | Start of your entity IDs. Default `washing_machine` / `tumble_dryer` (SmartThings: `washer` / `dryer`; LocalThings: found automatically) |
| `device` | both | LocalThings only: the machine's device name or id, if you have more than one washer or dryer |
| `name` | both | Card title. Default Washer / Dryer |
| `colour` | both | Accent colour, e.g. `"#4fb3ff"` |
| `max_width` | appliance | How wide the machine can get, e.g. `380px` |
| `rows` | appliance | Which lines show in the box under the drum, e.g. `[status, ends]`. Choose from `programme`, `temp_spin`, `dry_level`, `status` and `ends` (Cycles when it's off). Default: all of them |
| `style` | appliance | `photo` (default, H-WASH 500 / H-DRY 500 style illustrations) or `drawn` (a simple drawing that suits any front loader) |
| `finish` | appliance | Colour of the built-in machines: `white` (default), `graphite` or `black` |
| `images` | appliance | Folder with your own pictures, e.g. `/local/myimg/` (see [Your own pictures](#your-own-pictures)) |
| `always_animate` | appliance | `true` keeps the drum moving during a cycle even when the device asks for reduced motion (Android's *Remove animations*, for example). Default `false` |
| `compact` | programmes | `true` for smaller buttons, so more fit side by side |
| `columns` | programmes | A fixed number of button columns, `1` to `6`. Default: as many as fit |
| `favourites` | programmes | Programme buttons to show, as hOn programme keys such as `iot_wash_cotton` |
| `programmes` | programmes | Full list for the "All programmes" search |
| `names` | both | Your own programme names (see [Your own programme names](#your-own-programme-names)) |
| `language` | both | `en`, `de`, `fr`, `it`, `es`, `nl`, `pl` or `pt`. Default: Home Assistant's language, else English (see [Languages](#languages)) |

### Washer and dryer side by side

In a half-width card the box under the drum grows to fit its lines. To keep it small, pick fewer lines with `rows`:

```yaml
type: grid
columns: 2
square: false
cards:
  - type: custom:hon-appliance-card
    appliance: washer
    rows: [status, ends]
  - type: custom:hon-appliance-card
    appliance: dryer
    rows: [status, ends]
```

### Machine colour

For a dark machine, add `finish: graphite` or `finish: black` to the appliance card. The door ring, knob and glass stay silver and dark, like the real thing.

```yaml
type: custom:hon-appliance-card
appliance: washer
finish: graphite
```

![White, graphite and black finishes](images/finishes.webp)

### Your own pictures

You can swap the built-in machines for your own. Put the files in a folder under `config/www/`, for example `config/www/myimg/`, and point the card at it:

```yaml
type: custom:hon-appliance-card
appliance: washer
images: /local/myimg/
```

The card looks for these names in that folder:

- `washer.svg` (washer card) and `dryer.svg` (dryer card): the machine, front on
- `laundry-drum.webp`: the clothes that turn behind the glass

Include all three, because the card takes every picture from that folder once `images` is set.

To make the progress ring, display and icons line up, draw your machine the same way as the built-in ones: 600 × 850 (portrait), door centre at 298, 352, glass about 372 across (washer) or 384 (dryer), and the display at the top right, about 374, 10 to 565, 74. Your own pictures replace `finish`.

### Languages

The cards follow the language set in your Home Assistant profile: English, German, French, Italian, Spanish, Dutch, Polish or Portuguese. Any other language shows English. To pick one for a card, whatever Home Assistant is set to, add `language`:

```yaml
type: custom:hon-appliance-card
appliance: washer
language: de
```

Everything the card writes is translated: buttons, status, phases, dry levels, the questions and messages, and the common programme names (Cotton, Mixed, Synthetics, Wool, Rapid …). Rarer programmes keep the card's English name; use `names` below for those. If you leave out `name`, the title is translated too (Waschmaschine, Lave-linge …). If you spot a wrong word, please open an issue.

### Your own programme names

The hOn integration doesn't pass on the names from the hOn app, only programme keys such as `iot_wash_cotton`, so the card makes its own names from those (in your language for common programmes, English for the rest). To use the names you know, for example in your own language or the ones you saved in the app, add `names`. Give each programme by its key or by the name the card shows now (English or translated):

```yaml
type: custom:hon-programmes-card
appliance: washer
names:
  iot_wash_cotton: Baumwolle
  Mixed: Mischwäsche
  "Rapid 30'": "Schnell 30'"
```

Your names are used on the buttons, in the search, in the "Start …?" question, and on the Programme line of the appliance card. Add the same `names` to the appliance card if you want it there too.

### Finding your programme keys

The programmes card starts a cycle with the `hon.start_program` action, using the programme's default temperature and spin. To see which keys your machine accepts, go to **Developer tools → Actions**, pick **hon.start_program**, choose your machine and enter a made-up programme such as `test`. The error lists every programme it accepts. Put the ones you use most in `favourites`.

### Samsung (SmartThings)

Samsung washers and dryers work with Home Assistant's built-in **SmartThings** integration. Add `integration: smartthings` to the appliance card, and `entity` with the start of your entity IDs if your machine isn't called "Washer" or "Dryer" in SmartThings:

```yaml
type: custom:hon-appliance-card
appliance: washer
integration: smartthings
entity: samsung_washer      # if your sensor is sensor.samsung_washer_machine_state
```

The card reads these entities (shown for `entity: washer`):

| Entity | Used for |
|---|---|
| `sensor.washer_machine_state` | Running, paused or stopped (required) |
| `sensor.washer_job_state` | The phase: Washing, Rinse, Spin, Drying, Cooldown, Finished |
| `sensor.washer_completion_time` | The countdown and the finish time |
| `sensor.washer_progress` | The progress ring |
| `binary_sensor.washer_remote_control` | The Remote Control icon, and whether the buttons show |
| `select.washer` | Start, Pause, Resume and Stop |
| `switch.washer` | Off |
| `select.washer_water_temperature`, `select.washer_spin_level` | Temperature and spin (washers) |

What's different from hOn:

- **Start** replaces the programmes card. SmartThings doesn't tell Home Assistant which programmes the machine has, so choose one on the machine, switch on Remote Control (Smart Control), and press **Start** on the card. The programmes card shows a short note instead of buttons.
- **Stop** cancels the cycle (like Standby on hOn). **Off** appears if the machine has a power switch entity.
- No programme name, dry level or cycle count, because the integration doesn't expose them.

### hon-revived

If you use the **[hon-revived](https://github.com/mmalolepszy/hon-revived)** integration instead of gvigroux/hon, add `integration: hon-revived` to both cards, and `entity` with the start of your entity IDs (if your sensor is `sensor.hw_411amc_1_80_machine_status`, that's `hw_411amc_1_80`):

```yaml
type: custom:hon-appliance-card
appliance: washer
integration: hon-revived
entity: hw_411amc_1_80
```

```yaml
type: custom:hon-programmes-card
appliance: washer
integration: hon-revived
entity: hw_411amc_1_80
```

- The appliance card shows the status, phase, time left, programme, temperature and spin (or dry level), and **Finished** at the end of a cycle.
- The programmes card lists the programmes from `select.<entity>_program`. Tap one, check the settings it shows, and press **Start**. Switch on Remote Control at the machine first.
- No Pause / Resume buttons yet: resuming isn't reliable in hon-revived at the moment.
- Tested on washers so far. If you try it on a dryer, an issue with how it went is very welcome.

### Samsung (LocalThings)

[LocalThings](https://github.com/mbillow/localthings) talks to Samsung washers and dryers on your home network, with no cloud account. Add `integration: localthings` to both cards:

```yaml
type: custom:hon-appliance-card
appliance: washer
integration: localthings
```

```yaml
type: custom:hon-programmes-card
appliance: washer
integration: localthings
```

The card finds the machine on its own: the first LocalThings device with a washer cycle (or wash temperature) for `appliance: washer`, and with a dryer cycle (or dry level) for `appliance: dryer`. It looks entities up by what they are, not by name, so it works whatever language Home Assistant named them in. With more than one washer or dryer, pick one with `device: <its name in Home Assistant>`, or `entity:` with one of its entity IDs or the start of one.

It uses these LocalThings entities: Machine state, Progress (the phase), Progress percent, Completion time and Estimated finish, Smart Control, Power, the Start, Pause and Stop buttons, Cycle, Wash temperature and Spin speed (washers) or Dry level (dryers).

- The programmes card works, because LocalThings lists the machine's own cycles. With no `favourites` it shows every cycle as a button. To show only some, set `favourites` to the cycle values from the Cycle entity's list (under **Developer tools → States**); the rest go behind "All programmes". Tapping one sets the cycle and presses Start, using that cycle's default temperature, spin and options.
- **Smart Control** (Remote Control) must be on at the machine. LocalThings refuses commands without it, and the card hides its buttons.
- **Off** shows only when LocalThings gives the machine a power switch. Some only report power, read-only.
- No door sensor or cycle count. The door icon shows locked while a cycle runs, and unlocked when it's paused or finished.

## Support and requests

I build and look after this card in my spare time.

- If you find a bug, [open an issue](../../issues/new/choose) and fill in the form. A screenshot and the entity list help a lot.
- I don't add other brands, integrations or languages myself, but pull requests for them are very welcome.
- There are sister cards for [Candy Simply-Fi](https://github.com/spikey1965/ha-candy-appliance-card), [Miele](https://github.com/spikey1965/ha-miele-appliance-card) and [GE Appliances](https://github.com/spikey1965/ha-ge-appliance-card).
- If you like the card, a star on GitHub helps other people find it, and you can [buy me a coffee](https://buymeacoffee.com/bobgreggr). There are more free Home Assistant cards and guides at [mymediabuild.uk](https://mymediabuild.uk).

## Thanks

Thanks to gvigroux for keeping the hOn integration working, to Andre0512 for the original, to [@nielsnl-nielsnl-nl](https://github.com/nielsnl-nielsnl-nl) for the Samsung SmartThings support, to mmalolepszy for hon-revived, to [@sjonez](https://github.com/sjonez) for testing the hon-revived support, to [@diogocaseca](https://github.com/diogocaseca) for the Samsung LocalThings support (ported from their fork), and to mbillow for LocalThings.

More free Home Assistant cards and guides at [mymediabuild.uk](https://mymediabuild.uk), including a [step-by-step guide to this card](https://mymediabuild.uk/home-assistant-washer-dryer-card/) with a live demo. If you find it useful, you can [buy me a coffee](https://buymeacoffee.com/bobgreggr) (no pressure).

## Licence

GPL-3.0-or-later, see [LICENSE](LICENSE). Copyright (C) 2026 My Media Build. Up to and including v2.5.0 it was released under the MIT licence. Code contributed while it was MIT, including other people's pull requests, stays under that licence; its notice is in [NOTICE.md](NOTICE.md). Not affiliated with or endorsed by Haier, Candy, Hoover, Samsung or the LocalThings project.
