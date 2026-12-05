# Weather — Novi Iskar, 5 Dec 2026

Generated 2026-12-05 22:40 Europe/Sofia — a Saturday-evening brief, so the temperature and precipitation lines report the day that has run plus the overnight direction; the forecast block is the 22:30 local current reading (open-meteo), cross-checked against wttr.in and the open-meteo air-quality API (22:00 block).

**Temperature today.** High -2.9 °C / low -7.8 °C, -5.2 °C (feels like -8.7 °C) at 22:30, the peak having sat at -2.9 °C in the 15:00–16:00 hours and the floor of -7.8 °C banked around 06:00 before sunrise; the overnight floor drops again to -8.4 °C by 08:00 tomorrow and Sunday runs -8.5 °C to -1.6 °C (as of 22:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min&timezone=Europe%2FSofia&forecast_days=3
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=temperature_2m,apparent_temperature&timezone=Europe%2FSofia&forecast_days=2
https://wttr.in/Novi+Iskar?2nqT

**Conditions.** Partly cloudy now with 81% cloud, 91% humidity and a light 3.7 km/h west-north-west wind under a high 1035.1 hPa sea-level pressure; the sky clears through the night and early morning — cloud cover falls to 23% by 05:00 tomorrow — before rebuilding to about 80% by midday (as of 22:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,wind_speed_10m,wind_direction_10m,pressure_msl&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=cloud_cover&timezone=Europe%2FSofia&forecast_days=2
https://wttr.in/Novi+Iskar?2nqT

**Precipitation.** Nothing measurable has fallen — 0.0 mm in every hourly slot today and a 3% maximum probability that never materialised — and both following days stay dry at 0.0 mm with a 5% peak probability tomorrow and 0% on Monday; the story for the next 24 hours is the floor, not the sky, as tomorrow's minimum falls from -7.8 °C to -8.5 °C (as of 22:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=precipitation_sum,precipitation_probability_max&timezone=Europe%2FSofia&forecast_days=3
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=precipitation,precipitation_probability&timezone=Europe%2FSofia&forecast_days=3

**Air & daylight.** US AQI 104 (unhealthy for sensitive groups) and European AQI 73 on PM2.5 of 75.2 µg/m³, PM10 of 78.8 µg/m³, ozone 30.0, NO₂ 21.6, SO₂ 11.5 and CO 396 µg/m³; 9h11m of daylight between 07:40 and 16:51, max UV index 2.3 (as of 22:00 local (air-quality block), 22:30 (daylight)).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&current=us_aqi,european_aqi,pm2_5,pm10,ozone,nitrogen_dioxide,sulphur_dioxide,carbon_monoxide&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=sunrise,sunset,daylight_duration,uv_index_max&timezone=Europe%2FSofia

Flags:
- The two providers are not measuring the same ground: wttr.in geocodes Novi Iskar to 42.8144/23.3583 (nearest area reported as Kurilo) while every open-meteo call here uses the 42.7382/23.5975 grid point, about 21 km apart, and each cross-check above is between those two nodes.
- The live reading agrees between providers (-5.2 °C open-meteo vs -5 °C wttr.in), but tomorrow's low does not: open-meteo's daily minimum for 6 December is -8.5 °C while wttr.in's daily block says -9 °C — a 0.5 °C gap between two grid points about 21 km apart.
- Apparent temperature never got above -6.6 °C today and the overnight low sits under a light wind at -8.4 °C by 08:00 — the felt cold, not the thermometer, is what makes an untreated side street slippery at dawn.
- The two providers do not describe the same sky at the same moment: open-meteo current weather code 2 (partly cloudy) with 81% cloud cover against wttr.in 'Light freezing rain' at 10 km visibility and 74% cloud — and the air-quality API's PM2.5 of 75.2 µg/m³ is consistent with moisture-laden air holding particulate near the ground.
- Pressure quoted is mean sea level (1035.1 hPa); it is not comparable with a station reading at Novi Iskar's elevation.
- open-meteo and wttr.in disagree on whether anything is falling at all: open-meteo reports 0.0 mm with a 0-3% probability, while wttr.in labels the current hour 'Light freezing rain' and tonight 'Light snow' at a 26% probability — with 0.0 mm accumulated in both. Read wttr's label as a precipitation-type classifier near the freezing level, not as measurable accumulation.
- This is the worst evening reading in the window: PM2.5 of 75.2 µg/m³ is roughly 35% above the WHO 24-hour guideline of 15 µg/m³ on its own and pushes the composite US AQI into 'unhealthy for sensitive groups' at 104, against 55.5 µg/m³ and AQI 67 at the same hour on 3 December.
- The composite and its constituents still do not agree — PM2.5 at 75.2 µg/m³ sits in a band well above 'moderate' by itself, because open-meteo computes the index from an averaged series while the constituent is an instantaneous value. Read the particulate number, not the AQI headline.
- Ozone is low (30.0 µg/m³) while PM and CO are lifted, with NO₂ down to 21.6 — the evening heating-plus-inversion signature rather than photochemical smog, and worse at ground level than a daytime reading would suggest.
- Provider disagreement tonight — precipitation type (freezing rain vs dry), tomorrow's low (0.5 °C) and visibility (10 km vs 2 km under Sunday's 'smoky haze') — is at least partly a grid difference, not a model disagreement.
