# Tempest weather widget for Omalauncher

An Omalauncher widget (`.owl`) showing live readings from your own [Tempest](https://tempestwx.com) weather station via WeatherFlow's API, plus the station's forecast.

**Tile:** current temperature, conditions, high/low, feels-like and dew point, wind, humidity, pressure trend, rain today — plus UV and lightning on taller tiles.

**Full screen (tap the tile):** every reading (wind, gust, humidity, dew point, pressure, UV, solar, brightness, rain today/yesterday, lightning, sunrise/sunset), a 24-hour forecast strip, and a multi-day forecast with temperature range bars. Switch imperial/metric units and pick between stations if your account has more than one.

## Setup

1. Copy `30-tempest.owl` into your Omalauncher widgets.
2. Create a personal access token at tempestwx.com › Settings › Data Authorizations.
3. Tap the widget and paste the token. It's stored encrypted on the phone and only sent to WeatherFlow.

## License

MIT
