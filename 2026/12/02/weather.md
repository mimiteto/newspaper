# Weather — Novi Iskar, 2 Dec 2026

Generated 2026-12-02 07:50 Europe/Sofia; the forecast is as of the 07:45 local current block (open-meteo) and cross-checked against wttr.in and the open-meteo air-quality API.

**Temperature today.** High -1.9 °C / low -14.4 °C, -14.4 °C (feels like -18.4 °C) at 07:45 local, with the peak sitting in the 14:00-15:00 hours at -2.8 to -2.0 °C (as of 07:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=temperature_2m,apparent_temperature&timezone=Europe%2FSofia&forecast_days=2

**Conditions.** Fog now with 99% humidity and a near-calm 2.9 km/h west wind, thinning to partly cloudy from mid-morning, and it stays dry and almost windless all day at a 5.2 km/h maximum (as of 07:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,wind_speed_10m,wind_direction_10m&timezone=Europe%2FSofia
https://wttr.in/Novi+Iskar?2nqT

**Precipitation.** Nothing falls today - 0.0 mm with 0% hourly probability in every slot - and tomorrow is the same dry, with the floor instead lifting from -14.4 °C to -8.7 °C for a milder night (as of 07:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=precipitation_sum,precipitation_probability_max&timezone=Europe%2FSofia&forecast_days=3
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=precipitation,precipitation_probability&timezone=Europe%2FSofia&forecast_days=2

**Air & daylight.** US AQI 54 (moderate) on PM2.5 of 7.9 µg/m³ and PM10 of 8.6 µg/m³ with ozone at 70 µg/m³; 9h15m of daylight between 07:37 and 16:52, max UV index 2.5 (as of 07:00 local).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&current=us_aqi,pm2_5,pm10,ozone,nitrogen_dioxide,sulphur_dioxide,carbon_monoxide,european_aqi&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=sunrise,sunset,daylight_duration,uv_index_max&timezone=Europe%2FSofia

Flags:
- The two providers are not measuring the same ground: wttr.in geocodes Novi Iskar to 42.8144/23.3583 while the open-meteo calls use the 42.7382/23.5975 grid point, and every cross-check above is between those two nodes.
- Overnight min equals the current reading: the cold is not a morning leftover, it is already the coldest the day will see only after sunset drops back toward -7.5 °C.
- Sky state disagrees between providers at the same moment: open-meteo current weather code 45 (fog) vs wttr.in 'Partly Cloudy', and wttr.in turns to 'Smoky haze' overnight while open-meteo keeps it partly cloudy.
- With 99% relative humidity at -14 °C the fog is ice fog; assume black ice on untreated surfaces through the morning commute even though precipitation is zero.
- The air-quality block is stamped an hour behind the forecast block (07:00 vs 07:45) and CO at 164 µg/m³ is the one constituent lifted by a temperature inversion under near-calm wind.
- Provider disagreement on sky state and on the daily high is at least partly a ~18 km grid difference, not a model disagreement.
