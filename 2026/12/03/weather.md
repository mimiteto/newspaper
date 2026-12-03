# Weather — Novi Iskar, 3 Dec 2026

Generated 2026-12-03 21:45 Europe/Sofia — an evening brief, so the temperature and precipitation lines report the day that has run plus the overnight direction; the forecast block is the 21:45 local current reading (open-meteo), cross-checked against wttr.in and the open-meteo air-quality API (21:00 block).

**Temperature today.** High -2.3 °C / low -10.1 °C, -4.9 °C (feels like -8.6 °C) at 21:45, the peak having sat at -2.3 °C in the 15:00 hour and the day's floor already banked around 05:00 before sunrise; overnight the floor holds near -5.5 °C and tomorrow runs -6.8 °C to -1.2 °C (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min&timezone=Europe%2FSofia&forecast_days=3
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=temperature_2m,apparent_temperature&timezone=Europe%2FSofia&forecast_days=2
https://wttr.in/Novi+Iskar?2nqT

**Conditions.** Mainly clear now with 29% cloud, 86% humidity and a light 4.3 km/h north-north-west wind under a high 1034.9 hPa sea-level pressure, and it stays dry and near-calm through the night with a 5.9 km/h maximum for the day; tomorrow keeps the same dry, partly cloudy shape (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,wind_speed_10m,wind_direction_10m,pressure_msl&timezone=Europe%2FSofia
https://wttr.in/Novi+Iskar?2nqT

**Precipitation.** Nothing fell today - 0.0 mm in every hourly slot at 0% probability - and tomorrow is the same dry at 0.0 mm; the first sign of moisture is Friday evening, when hourly probability climbs to 5% while the daily total is still zero. The overnight story is the floor, not the sky: tomorrow's minimum lifts from -10.1 °C to -6.8 °C (as of 21:45 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=precipitation_sum,precipitation_probability_max&timezone=Europe%2FSofia&forecast_days=3
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&hourly=precipitation,precipitation_probability&timezone=Europe%2FSofia&forecast_days=3

**Air & daylight.** US AQI 67 (moderate) and European AQI 63 on PM2.5 of 55.5 µg/m³, PM10 of 58.7 µg/m³, ozone 34.0, NO₂ 31.7 and CO 427 µg/m³; 9h14m of daylight between 07:38 and 16:52, max UV index 2.5 (as of 21:00 local (air-quality block), 21:45 (daylight)).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&current=us_aqi,european_aqi,pm2_5,pm10,ozone,nitrogen_dioxide,sulphur_dioxide,carbon_monoxide&timezone=Europe%2FSofia
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=sunrise,sunset,daylight_duration,uv_index_max&timezone=Europe%2FSofia

Flags:
- The two providers are not measuring the same ground: wttr.in geocodes Novi Iskar to 42.8144/23.3583 while every open-meteo call here uses the 42.7382/23.5975 grid point, about 21 km apart, and each cross-check above is between those two nodes.
- The live reading agrees between providers (-4.9 °C open-meteo vs -5 °C wttr.in), but the day's high does not: wttr.in shows -1 °C at noon against an open-meteo daily maximum of -2.3 °C, a 1.3 °C gap between two grid points ~21 km apart.
- Apparent temperature never got above -5.7 °C today and the overnight low sits under a clear sky with a 4 km/h wind - assume a frost-bound, slippery start on untreated side streets.
- Sky state disagrees at the same moment: open-meteo current code 1 (mainly clear) and 29% cloud cover against wttr.in 'Smoky haze' with 10 km visibility - and the air-quality API's PM2.5 of 55.5 µg/m³ supports the haze label, not the clear one.
- Pressure quoted is mean sea level (1034.9 hPa); it is not comparable with a station reading at Novi Iskar's elevation.
- Both providers agree on dry: wttr.in shows 0.0 mm with 2-6% probability for tonight and 0.0 mm at 3-7% for Friday.
- The composite index and its main constituent do not agree: PM2.5 of 55.5 µg/m³ is in a band well above 'moderate' on its own, so read the particulate number rather than the AQI 67 headline - open-meteo computes the index from an averaged series while the constituent is an instantaneous value.
- Ozone is low (34.0 µg/m³) while PM and CO are lifted: that is the evening heating-plus-inversion signature, not photochemical smog, and it is worse than the daytime reading would suggest at ground level.
- Provider disagreement on sky state (clear vs smoky haze) and on the daily high (1.3 °C) is at least partly a grid difference, not a model disagreement.
