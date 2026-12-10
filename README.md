# What should I wear? 👕🌦️

A simple, picture-based web app that helps a young child choose what to wear each day, based on the weather. One question per screen, big pictures and a spoken voice.

**Languages:** English · Français · Português (Portugal), with an *Automatic* option that follows the device language.

## How it works

0. **First launch:** a short welcome in three pictures explains the app, then you create a profile: a first name (optional), a character and a skin tone. Several users can share one device. When there is more than one, the app asks **Who is dressing today?** at startup, and a name button at the top switches user. Users can be edited, added or deleted in ⚙️ Settings, which also has **How it works** to show the welcome again.
1. **Home screen:** your character says hello, with two big buttons, **Today** and **Tomorrow**. Tap one to load that day's weather.
2. **Weather screen:** shows the sky, the temperature and a face that matches it. Tap **See my outfit**, or **Home** to go back.
3. **Today's outfit:** all the clothes for the day at a glance, and read aloud.
4. **Dressing:** one item at a time, with a big **I put it on** button. A character on the screen puts on each piece as it is tapped, with a different little movement for tops, trousers and shoes, hats and accessories. It breathes and blinks while it waits, and waves when tapped. The finished outfit is shown with a 🎉 at the end.

The background is animated and matches the weather (sun, clouds, rain or snow). It stays still if the device has *Reduce Motion* turned on.

## Features

- **Live weather** from [Open-Meteo](https://open-meteo.com/) (free, no API key), using the device's approximate location.
- **Tomorrow:** uses the forecast's daytime "feels like" high.
- **Thermometer fallback:** if the weather can't load (location blocked, no internet), a coloured thermometer scale appears so a grown-up can choose the temperature and the sky by hand. A message explains why the weather didn't load, with a button to try again.
- **Grown-up override:** to correct the forecast, press and hold **Today** or **Tomorrow** on the home screen, or the title or picture on the weather screen, for about 1.5 seconds. The thermometer opens.
- **Voice:** spoken instructions use the device's built-in voices. The app prefers natural-sounding ones and, for Portuguese, only Portugal voices. The voice stops whenever the screen changes.
- **Settings (⚙️ at the top right):** language (or *Automatic*, which follows the device), °C or °F, voice on or off, a list of voices to pick from, and the list of users. The app remembers these on the device.
- **No selecting or copying:** pressing and holding never selects text or pictures.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `privacy.html` | Privacy policy (English and French) |
| `apple-touch-icon.png` | The icon shown when the app is added to the Home Screen |
| `README.md` | This file |

## Put it online with GitHub Pages

1. Keep `index.html` at the top level of the repository.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. After about a minute, open `https://YOUR-NAME.github.io/REPO-NAME/`.

Location needs a secure page (https), so use the Pages link rather than a local file. To open it like an app on an iPhone or iPad, tap **Share → Add to Home Screen**. It then appears with the icon from `apple-touch-icon.png` and the name "What to wear", and opens full screen. Keep that file next to `index.html`.

## How the outfit is chosen

Temperatures are "feels like" values in °C. The thermometer works in steps of 5° (30° down to -5°). Hot is 25° and above, nice is 13° to 24°, and cold is below 13°.

| Situation | Clothes |
|---|---|
| Sunny or cloudy, 20° and above | T-shirt |
| Sunny or cloudy, below 20° | Sweatshirt (long-sleeve top); below 13°, add the thick fleece sweater |
| Rain below 20°, or snow | Sweatshirt; below 13°, add the thick fleece sweater |
| Rain, 20° and above | T-shirt |
| Hot (25° and above) | Shorts, sandals |
| Nice (13° to 24°) | Long trousers, sneakers and socks |
| Cold (below 13°) | Trousers, boots and warm socks, padded coat, scarf, gloves, warm hat |
| 5° and below | Warm trousers |
| Sunny | Sunglasses from 25°; sun cap above 15° |
| Rain below 20° | Rain boots, waterproof raincoat (a waterproof padded coat when cold), umbrella |
| Rain, 20° and above | Waterproof windproof jacket only; choose shorts or light summer pants; from 25°, choose sandals or sneakers and socks |
| Cloudy, 20° and above | Choose shorts or light summer pants |
| Snow (only below 5°) | Snow boots, padded coat, scarf, gloves, warm hat |
| Snow, 0° and below | Snow jacket instead of the padded coat |

The **Snow** picture is hidden at 5° and above. If the live forecast says snow at 5° or above, the app treats it as rain.

To change these rules, edit the `outfit()` function in `index.html`. Clothing names are in the `T` translation block, and the thermometer steps and faces are in `TEMPS`.

## Privacy

If you tap **Today** or **Tomorrow**, the device asks for permission to use its location. The app sends approximate coordinates (rounded to about 1 km) to Open-Meteo to get the weather, and nothing is stored on a server. Language, unit, mute and voice choices, and the first names and characters of the users, stay on the device. There are no accounts, ads, analytics or tracking. The full policy is in [privacy.html](privacy.html). Fill in your contact details there before publishing.

## Credits

Weather data: [Open-Meteo](https://open-meteo.com/). Most pictures are the device's emoji. The sweater, sweatshirt, padded coat, beanie, summer pants, rain jacket, snow jacket and the characters are drawn as SVG inside the page.
