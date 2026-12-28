# Weather — Novi Iskar, 28 Dec 2026

Generated 2026-12-28 21:54 Europe/Sofia; the forecast is as of 21:45 local (open-meteo current block) and cross-checked against wttr.in.

**Temperature today.** High 3.3 °C / low 0.1 °C, 1.8 °C (feels like -2.4 °C) at 21:45, peak in the 14:00–16:00 hours, with apparent temperatures bottoming at -3.3 °C overnight (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min&timezone=Europe%2FSofia
https://wttr.in/42.7382,23.5975?format=j1

**Conditions.** Partly cloudy at 21:45 (76% cloud cover, 85% humidity, no precipitation), with a WNW wind at 13.3 km/h gusting to 29.2 km/h and a sea-level pressure of 1018.4 hPa (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,cloud_cover,pressure_msl,wind_speed_10m,wind_gusts_10m&timezone=Europe%2FSofia

**Precipitation.** Only 0.2 mm today, both hours in the evening (0.1 mm at 17:00 and 0.1 mm at 18:00, probability up to 23%); tomorrow is dry (0.0 mm, 0% probability) and warmer, high 6.8 °C / low 1.1 °C (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=precipitation_sum,precipitation_probability_max,weathercode&timezone=Europe%2FSofia
https://wttr.in/42.7382,23.5975?format=j1

**Air & daylight.** US AQI 72 (moderate) at 21:00, with PM2.5 21.1 µg/m³, PM10 23.6 µg/m³, ozone 50.0 µg/m³ and nitrogen dioxide 8.7 µg/m³; daylight lasts 9 h 03 min, sunrise 07:55 and sunset 16:58, with a maximum UV index of 1.85 (as of 21:00 local).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&timezone=Europe%2FSofia&current=us_aqi,pm2_5,pm10,ozone,nitrogen_dioxide
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=sunrise,sunset,daylight_duration,uv_index_max&timezone=Europe%2FSofia

Flags:
- Today's high 3.3 °C (open-meteo) vs 5 °C (wttr.in) and low 0.1 °C vs -1 °C; wttr.in resolved Novi Iskar to 42.814, 23.358, west of the 42.7382, 23.5975 point used for open-meteo.
- Evening rain is a single-provider signal: open-meteo daily code 61 with 0.2 mm vs wttr.in 0.0 mm in every hourly slot.
- Sunrise/sunset differ by 1–2 minutes between open-meteo (07:55 / 16:58) and wttr.in (07:56 / 17:00).
