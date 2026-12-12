# Changelog

## 0.4.0

- **Telegram reminders.** New automation blueprint (`blueprints/automation/cute-plant-card/watering_reminder.yaml`): a daily message while a plant needs water, worked out like the card's countdown (season, heat and cold, air humidity, rain, soil moisture). Buttons: ✅ Watered logs the watering, 💧 Still has water puts the reminder off.
- **"Still has water".** New `snooze_entity` (an `input_datetime`) and `snooze_days` (default 2). A 💧 button in the watering question puts watering off while the saucer or reservoir still has water, and the card says "Still has water: check again in 2 days". It beats a dry soil reading. `tap_action` / `hold_action` can be `snooze`. The blueprint shares the same helper.

## 0.3.0

- **Seasons.** Waterings space out through autumn and winter: the interval is the summer figure, stretched up to `winter_factor` (default ×1.8) in midwinter. Follows the Home Assistant location: flipped in the southern hemisphere, none near the equator. `winter_factor: 1` turns it off.
- **Palms** follow potted-palm care: every 3 days in summer (was 6) and a stronger winter slowdown (×2.5), so about once a week in midwinter.
- **Air humidity.** Dry air (under 35 %) waters 10 % more often, humid air (over 70 %) 10 % less. From a humidity sensor chip, or outdoors from the weather entity.
- **Soil moisture has the last word.** With a soil moisture sensor, dry soil means "water now" whatever the countdown says, and moist soil makes an overdue plant wait. Thresholds per plant type (a cactus is fine at 12 %, a fern isn't), adjustable with `moisture_dry` and `moisture_wet`. The moisture chip turns red at the plant's own dry level.
- The tooltip says why the interval changed, such as "(cool season, dry air)".

## 0.2.3

- Halfway to watering the plant still has all its leaves: they start falling once it is 60 % dry (was 40 %), and the falling-leaf animation starts with the first one.

## 0.2.2

- The logo now shows at the top of the README inside HACS (plain image instead of `<picture>`, which HACS doesn't render).

## 0.2.1

- Typing a species in the visual editor no longer spends the Perenual quota on every keystroke: the lookup waits until typing stops, and other edits keep the species data.
- Fixing a wrong Perenual API key takes effect straight away instead of showing "no data" until the next day. The cache key holds a hash of the API key, never the key itself.
- Rain `binary_sensor`: a Home Assistant restart no longer counts as rain. Rain this browser saw is remembered.
- Monstera holes are cut into the leaves, so they look right on transparent and blurred themes. Two cuts per side.
- `hot_temperature` and `cold_temperature` work when written as quoted numbers in YAML.
- A watering time in the future (clock skew) counts as now: no more "8d" on a 7-day plant.
- Screen readers: the plant is a single button, and ✓ / ✕ have names.
- Faster with `device_id` / `plant_entity` on large installs: the entity registry is no longer scanned on every update.
- Minimum Home Assistant version is now 2024.11, the first with the 3 × 2 default size.

## 0.2.0

- Sensor readings are now chips in the top row, styled like the days chip, between the badges and the countdown. They never overlap: chips that don't fit are left out (hover the card or open the sensor to see them), and the plant moves down to make room. Out-of-range values turn red.
- Long plant names wrap onto up to three lines instead of being cut, and the plant drawing shrinks to make room.
- Visual editor: switches that are on by default (show name, light needs, confirm, sensor chips) now show as on. Default values are left out of the YAML.

## 0.1.2

- Rain no longer piles up clouds: while it rains the plant gets rain drops, the chip turns blue and there are no extra clouds under the corner badges. The rain badge now only means "it has rained since the last watering".
- The scorching sun sits behind the plant, top centre, instead of under the chip.

## 0.1.1

- Fix: the "Watered it?" box stayed on screen after answering (its `display:flex` beat the `hidden` attribute).

## 0.1.0

- First release: ten plant types, six moods (including scorched), plant-sensor bubbles, rain and temperature aware watering, Perenual species lookup, visual editor (en/es).
