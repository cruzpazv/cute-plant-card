<p align="center">
  <img src="https://raw.githubusercontent.com/cruzpazv/cute-plant-card/main/brand/icon.png" alt="Cute Plant Card" width="160">
</p>

# Cute Plant Card

[![HACS](https://img.shields.io/badge/HACS-Custom-orange)](https://hacs.xyz/docs/faq/custom_repositories)
[![Release](https://img.shields.io/github/v/release/cruzpazv/cute-plant-card?label=release)](https://github.com/cruzpazv/cute-plant-card/releases)
[![HACS validation](https://img.shields.io/github/actions/workflow/status/cruzpazv/cute-plant-card/hacs.yml?branch=main&label=HACS%20validation&logo=github)](https://github.com/cruzpazv/cute-plant-card/actions/workflows/hacs.yml)
[![Tests](https://img.shields.io/github/actions/workflow/status/cruzpazv/cute-plant-card/tests.yml?branch=main&label=Tests&logo=github)](https://github.com/cruzpazv/cute-plant-card/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/cruzpazv/cute-plant-card?color=yellow)](LICENSE)
[![Version](https://img.shields.io/github/package-json/v/cruzpazv/cute-plant-card?label=VERSION&color=blue)](dist/cute-plant-card.js)
[![Home Assistant](https://img.shields.io/badge/dynamic/json?label=HOME%20ASSISTANT&color=41BDF5&prefix=%3E%3D&url=https%3A%2F%2Fraw.githubusercontent.com%2Fcruzpazv%2Fcute-plant-card%2Fmain%2Fhacs.json&query=%24.homeassistant)](https://www.home-assistant.io/)

A tiny Home Assistant card with a potted plant that has a face. Right after you water it the plant stands tall, green and smiling. As the days pass it fades, its leaves droop and fall, and when it's time to water it looks sad and cries a little.

It takes the default size of a 3 × 2 tile in the sections view. Tap the card to log a watering; hold it to open the entity's more-info dialog.

![All plant types in every state](https://raw.githubusercontent.com/cruzpazv/cute-plant-card/main/images/preview-light.png)

## Features

- **10 plant types**, each drawn differently: generic, monstera, palm, pothos/trailing, fern, snake plant, succulent, cactus, herb, and flowering. In `auto` mode the type is guessed from the card name or the Perenual species (for example "Monstera Salón" draws a monstera and "Albahaca" draws a herb).
- **6 moods**: happy (with sparkles right after watering), fine, tired (sweating, with a leaf falling), sad (crying, leaves on the floor), scorched (✕ ✕ eyes and an O mouth under a blazing sun, when it is hot and the plant needs water), and asleep (no watering logged yet).
- **Sensor chips.** Readings from a plant probe (such as a Mi Flora) show as small chips in the top row, styled like the days chip: soil moisture, temperature, air humidity, light, conductivity, battery, and any other numeric sensor. Chips never overlap: the ones that don't fit are left out, and the plant moves down to make room. A chip turns red when its value is out of range. Tap a chip to open that sensor.
- **Rain-aware for outdoor plants.** Rain since the last watering resets the countdown, and while the weather entity reports rain the card says there's no need to water.
- **Season, temperature and humidity aware.** Waterings space out through autumn and winter (following your hemisphere), get closer in hot weather and dry air, and further apart in cold weather and humid air.
- **Soil moisture sensors have the last word.** With a soil probe, dry soil means "water now" whatever the countdown says, and moist soil makes an overdue plant wait. What counts as dry depends on the plant type: 12 % is thirsty for a fern but fine for a cactus.
- **Telegram reminders** with an automation blueprint: a daily message while a plant needs water, with ✅ Watered and 💧 Still has water buttons.
- **Perenual** (optional): looks up the species' watering frequency and light needs, and caches the result for 30 days.
- Visual editor, English and Spanish UI, light and dark themes, and `prefers-reduced-motion`.

## Installation

### HACS

1. HACS → ⋮ → *Custom repositories* → add `https://github.com/cruzpazv/cute-plant-card` as type **Dashboard**.
2. Install **Cute Plant Card** and reload the browser.

### Manual

Copy `dist/cute-plant-card.js` to `config/www/`, then add it as a dashboard resource: `/local/cute-plant-card.js`, type *JavaScript module*.

## What you need in Home Assistant

You need one entity per plant (or per group of plants) that records when it was last watered. The simplest is an `input_button` (Settings → Helpers → Button): pressing it stores the current time. An `input_datetime` or a `button` also works.

## Configuration

```yaml
type: custom:cute-plant-card
entity: input_button.regar_monstera
name: Monstera Salón
```

| Option | Default | Description |
|---|---|---|
| `entity` | **required** | `input_button`, `button`, `input_datetime` or timestamp `sensor`: the last watering. Tapping the card presses or sets it. |
| `name` | friendly name | Text under the plant. Long names wrap onto up to three lines and the plant shrinks to fit. |
| `species` | `auto` | `auto`, `generic`, `monstera`, `palm`, `pothos`, `fern`, `snake`, `succulent`, `cactus`, `herb`, `flower`. |
| `interval` | from species | Days between waterings. If it's not set, the card uses Perenual, then the plant type's default. |
| `outdoor` | `false` | When `true`, rain counts as watering. |
| `rain_entity` | | Last rain: an `input_datetime`, a timestamp `sensor`, or a rain `binary_sensor` (on = raining; when it turns off, the time it stopped counts, but a Home Assistant restart doesn't). Used only when `outdoor` is `true`. |
| `weather_entity` | | Its `temperature` attribute adjusts the interval, and a rainy state (when `outdoor` is `true`) shows "no need to water". |
| `temperature_entity` | | A temperature sensor; takes priority over the weather entity's temperature. |
| `hot_temperature` | `28` | At or above this temperature the interval is multiplied by ×0.75; at 5° above it, by ×0.6. |
| `cold_temperature` | `12` | At or below this temperature the interval is multiplied by ×1.3. |
| `winter_factor` | per species | How much longer to wait between waterings in midwinter (see [How the countdown works](#how-the-countdown-works)): ×1.8, palms ×2.5. `1` keeps the same interval all year. |
| `days_entity` | | A sensor whose state is the number of days left. If it's set, the card shows that value instead of calculating its own. |
| `perenual_api_key` | | Free key from [perenual.com/docs/api](https://perenual.com/docs/api). |
| `perenual_query` | | Name to search for, such as `monstera deliciosa`. The card uses the first result. |
| `perenual_id` | | Exact species ID; skips the search. |
| `leaf_color`, `pot_color`, `flower_color` | per species | Hex string (`"#7cc47f"`) or `[r, g, b]`. |
| `device_id` | | A plant sensor device. Each of its sensors becomes a chip (diagnostic ones are skipped, except battery). |
| `plant_entity` | | A `plant.*` entity. Uses its device's sensors, or its `moisture`, `temperature`, `conductivity`, `brightness` and `battery` attributes. |
| `sensors` | | A list of sensor entity IDs to show as chips, in addition to the above. |
| `show_bubbles` | `true` | Sensor chips in the top row. |
| `max_bubbles` | `4` | Most chips to show. On narrow cards fewer fit; hover the card to see every reading. |
| `moisture_dry` | per species | With a soil moisture sensor: below this % it's time to water, whatever the countdown says. Its chip turns red too. |
| `moisture_wet` | per species | At or above this %, an overdue plant waits: "Soil still moist", 1 day left. |
| `show_name` | `true` | |
| `show_light` | `true` | Light-needs badge: ☀ full sun, ⛅ part shade, ☁ shade. |
| `confirm` | `true` | Ask "Watered it?" before logging. |
| `snooze_entity` | | An `input_datetime` (date and time) for "still has water": adds a 💧 button to the watering question that puts watering off while the saucer or reservoir still has water. The [Telegram reminder](#telegram-reminders) uses the same helper. |
| `snooze_days` | `2` | Days that 💧 puts watering off. `tap_action` / `hold_action` can also be `snooze`. |
| `tap_action` | `water` | Any standard action; `water` is the built-in behaviour. |
| `hold_action` | `more-info` | Any standard action, or `water`. |

### Examples

An outdoor balcony that counts rain and heat:

```yaml
type: custom:cute-plant-card
entity: input_button.regar_plantas_balcon
name: Plantas balcón
outdoor: true
rain_entity: input_datetime.ultima_lluvia
weather_entity: weather.forecast_home
interval: 3
```

Keeping an existing "days left" template sensor:

```yaml
type: custom:cute-plant-card
entity: input_button.regar_plantas_balcon
name: Plantas balcón
outdoor: true
rain_entity: input_datetime.ultima_lluvia
days_entity: sensor.balcon_riego
```

With a Mi Flora sensor. Its readings show as chips, and its temperature also drives the heat adjustment when no weather entity is set:

```yaml
type: custom:cute-plant-card
entity: input_button.regar_monstera
name: Monstera Salón
device_id: 1a2b3c4d5e6f7a8b9c0d
max_bubbles: 4
```

Using species data from Perenual:

```yaml
type: custom:cute-plant-card
entity: input_button.regar_palmera
name: Palmera Dormitorio
perenual_api_key: sk-xxxx
perenual_query: chamaedorea elegans
```

## Perenual notes

- The request goes from your browser straight to perenual.com, and the API allows cross-origin calls. The API key is stored in the dashboard config, so anyone who can edit the dashboard can see it.
- Every species is fetched once and cached in the browser's `localStorage` for 30 days, so a dashboard full of plants won't use up the free daily quota. Failed lookups are retried the next day.
- The free plan doesn't include details for every species. When a species has no data, the card falls back to `interval` and the plant type's defaults; hover over the card to see the reason.

## How the countdown works

```
interval   = interval option, else Perenual, else plant-type default   (the summer figure)
             × 0.75 or 0.6 if hot, × 1.3 if cold
             × season: 1 in summer … winter_factor (1.8, palms 2.5) in midwinter
             × 0.9 in dry air (under 35 %), × 1.1 in humid air (over 70 %)
last       = most recent of: last watering, last rain (outdoors only)
days left  = ceil(interval − days since last)
then       a soil moisture sensor, if there is one, has the last word (see below)
```

**Season.** The curve stays flat through late spring and summer and climbs through autumn: about ×1.2 in mid-April and mid-October, ×1.45 in mid-March and mid-November, and `winter_factor` in mid-January. It follows your Home Assistant location: flipped in the southern hemisphere, weaker in the tropics (none within 10° of the equator, full from 35°). A monstera at 7 days in summer waits about 13 in midwinter. A potted palm, which dries out fast in summer and slows right down in winter, goes from every 3 days to about every 7–8.

**Air humidity** comes from a humidity sensor chip, else (outdoors only) the weather entity's `humidity`.

**Soil moisture.** With a soil moisture sensor (a chip of that type, or a `plant` entity's `moisture`), below `moisture_dry` the plant needs water now ("Dry soil"), and at or above `moisture_wet` an overdue countdown waits ("Soil still moist", 1 day left). In between, the countdown decides. While it rains outdoors, the soil reading is ignored. Defaults per plant type, in % as a Mi Flora reads it:

| Type | Dry below | Moist from |
|---|---|---|
| cactus | 7 | 30 |
| succulent, snake | 10 | 35 |
| pothos | 15 | 45 |
| generic, monstera, palm | 20 | 50 |
| herb, flower | 25 | 55 |
| fern | 30 | 60 |

The tooltip says why the interval changed, for example "Every 13 days (cool season, dry air)".

How healthy the plant looks is the fraction of the interval that's left. When there's 1 day left the chip turns amber; at 0 days it turns red and the plant looks sad. If the plant needs water and the temperature is at or above `hot_temperature`, it looks scorched instead.

The temperature comes from `temperature_entity`, else the weather entity, else a temperature sensor chip.

## Telegram reminders

A dashboard card only runs while a dashboard is open, so it can't send reminders itself. The repository ships an automation blueprint that works out the same countdown inside Home Assistant (season, heat and cold, air humidity, rain, soil moisture, "still has water") and sends a Telegram message every day at a set time while the plant needs water.

[![Import the blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcruzpazv%2Fcute-plant-card%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcute-plant-card%2Fwatering_reminder.yaml)

**Before you start:** the Telegram integration has to be set up, with a bot that can write to your chat or channel ([Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/)). For a channel, add the bot as an administrator, and add the channel to the integration's allowed chats so the buttons work.

To find a chat ID, send the bot a message (for a channel, post something in it) and open `https://api.telegram.org/bot<token>/getUpdates` in a browser: it's the `chat.id` in the reply. Chat IDs of people are positive numbers; group and channel IDs are negative, and channel IDs start with `-100`.

1. For each plant, create an **input_datetime** helper with date and time (Settings → Devices & services → Helpers), such as `input_datetime.monstera_still_has_water`, and give it to the card as `snooze_entity`.
2. Import the blueprint and create one automation per plant. Give it the card's watering entity, the same interval (the plant type's summer figure: generic and monstera 7, palm 3, fern and herb 3, flower 4, snake and succulent 14, cactus 21), the same winter factor, the sensors you use, and the helper.
3. Set the Telegram chat or channel ID to get the buttons (it goes through `telegram_bot`). Without one, it can send a plain message through a notify entity.

The message reads like "🪴 The monstera: time to water (2 days late)." with two buttons:

- **✅ Watered** logs the watering, as tapping the card does.
- **💧 Still has water (+2 d)** puts the reminder off: it sets the helper to two days from now, and the card shows "Still has water: check again in 2 days" until then.

The message changes to say what was done. While it's put off, the soil sensor doesn't ask for water either, because the water left in the saucer is what the plant is drinking.

## Development

`dist/cute-plant-card.js` is the source; there's no build step and no dependencies.

- `node --test "tests/*.test.mjs"` runs the test suite (Node 22+). It loads the card into a small fake browser and checks the drawing in every state, the countdown with rain and heat, the sensor chips, tap and hold, Perenual with a mocked API, and that English and Spanish stay in sync.

- `docs/demo.html` is a live demo that runs against a fake Home Assistant, with a slider to make days pass. Open it directly from disk.
- `node docs/render-brand.mjs` redraws the icon, logo and social preview from the card's own renderer.
- `node docs/render-preview.mjs` regenerates `images/preview-*.svg` (and the `.png` files, if `rsvg-convert` is installed).

---

### En español

Tarjeta con una planta cuqui en su maceta: recién regada está verde, erguida y contenta. Con los días se va apagando, se le caen las hojas, y cuando toca regar pone cara triste; si además hace mucho calor, ojos ✕ ✕, boca en O y un sol. Los sensores de la planta (humedad, temperatura, luz…) salen como chips en la fila de arriba. Tiene 10 tipos de planta y tiene en cuenta la lluvia (en exterior), la temperatura, la época del año (en otoño e invierno se riega menos, según tu hemisferio) y la humedad del aire. Si tienes sensor de humedad de la tierra, manda la tierra: seca = toca regar, húmeda = espera. Con el blueprint incluido te avisa por Telegram cuando toca regar, con botones «✅ Regada» y «💧 Aún tiene agua», que aplaza el aviso unos días (`snooze_entity`). Con Perenual (opcional) saca cada cuánto hay que regar la especie y cuánta luz necesita. El editor visual está en castellano. Tamaño por defecto: 3 × 2. Toca para registrar un riego; mantén pulsado para ver la entidad.

## License

MIT
