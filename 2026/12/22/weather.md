# Weather — Novi Iskar, 22 Dec 2026

Generated 2026-12-22 23:21 Europe/Sofia; the forecast is as of 23:00 local (open-meteo current block) and cross-checked against wttr.in.

**Temperature today.** High 9.6 °C / low 4.9 °C, 4.9 °C at 23:00 (feels like 2.7 °C), peak in the 14:00 hour (as of 23:00 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=temperature_2m,apparent_temperature&timezone=Europe%2FSofia&forecast_days=1

**Conditions.** Light rain in the first hours of the day (0.3 mm by 01:00), then overcast; at 23:00 it is 4.9 °C with 93% humidity and a light 5.4 km/h wind (as of 23:00 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max,sunrise,sunset,uv_index_max,weather_code&hourly=precipitation,precipitation_probability&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,relative_humidity_2m&timezone=Europe%2FSofia&forecast_days=2

**Precipitation.** Only 0.3 mm today, all of it by 01:00 on a 75% overnight probability; tomorrow is cooler (high 8.2 °C / low 3.7 °C) with 0.6 mm expected, falling late in the evening (0.3 mm at 22:00 and 23:00 as probability climbs to 33%) (as of 23:00 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max,sunrise,sunset,uv_index_max,weather_code&hourly=precipitation,precipitation_probability&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,relative_humidity_2m&timezone=Europe%2FSofia&forecast_days=2

**Air & daylight.** US AQI 54 (moderate) with PM2.5 at 13.7 µg/m³; daylight 9 h 02 min, sunrise 07:53, sunset 16:55; max UV 1.35 (as of 23:00 local).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&current=us_aqi,pm2_5,pm10,ozone,nitrogen_dioxide&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max,sunrise,sunset,uv_index_max,weather_code&hourly=precipitation,precipitation_probability&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,relative_humidity_2m&timezone=Europe%2FSofia&forecast_days=2

Flags:
- wttr.in resolves „Novi Iskar“ to a point in central Sofia (42.81, 23.36) and reports mist with a 6 °C noon / 3 °C night versus open-meteo's 9.6 °C / 4.9 °C — a site and provider difference, not a data error.
- Tomorrow's 0.6 mm is a single-provider signal: open-meteo daily code 61 versus wttr.in 0.0 mm in every hourly slot.
