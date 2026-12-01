# Weather — Novi Iskar, 1 Dec 2026

Generated 2026-12-01 03:18 Europe/Sofia from an open-meteo run whose current block is stamped 02:30 local and an air-quality block stamped 02:00, cross-checked against wttr.in's reading of the same air and against the open-meteo air-quality API; a pre-dawn run, so everything below is today's forecast rather than today's weather.

**Temperature today.** High -2.3 °C / low -12.3 °C, with -8.7 °C (feels like -12.9 °C) at the 02:30 reference and the peak sitting in the 14:00 hour; the whole day stays below zero, the overnight floor around 07:00-08:00 is near -11 °C, and tomorrow is colder still at night (-13.3 °C) for a barely higher -1.6 °C high (as of 02:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,wind_speed_10m,wind_gusts_10m&daily=temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min,precipitation_sum,precipitation_probability_max,precipitation_hours,weather_code,wind_speed_10m_max,wind_gusts_10m_max,sunrise,sunset,daylight_duration,uv_index_max&hourly=temperature_2m,precipitation,precipitation_probability,weather_code&timezone=Europe%2FSofia&forecast_days=3
https://wttr.in/Novi+Iskar?2nqT

**Conditions.** Mainly clear at 02:30 - WMO code 1, 22 % cloud cover, 81 % humidity, a 5.2 km/h wind with 12.6 km/h gusts - and the hourly series then holds WMO code 0 (clear) unbroken from 04:00 to 16:00, with the daily code 2 (partly cloudy) only for the record and the cloud returning after 23:00; wttr.in has partly cloud now, sunny at midday, a 5 km/h wind and 10 km visibility, and calls tonight's window smoky haze on 4 km (as of 02:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,wind_speed_10m,wind_gusts_10m&daily=temperature_2m_max,temperature_2m_min,weather_code,sunrise,sunset&hourly=temperature_2m,precipitation,precipitation_probability,weather_code&timezone=Europe%2FSofia&forecast_days=3
https://wttr.in/Novi+Iskar?2nqT

**Precipitation.** Nothing falls - today's daily sum is 0.0 mm over 0.0 precipitation hours with a maximum hourly probability of 0 %, and tomorrow is identical at 0.0 mm and 0 % - so the water story is ice: with the afternoon peak at -2.3 °C today and -1.6 °C tomorrow, no surface thaws, and the wind stays light at 6.6 km/h maximum (16.9 km/h gusts) all day (as of 02:30 local).
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=precipitation_sum,precipitation_probability_max,precipitation_hours,wind_speed_10m_max,wind_gusts_10m_max&hourly=precipitation,precipitation_probability&timezone=Europe%2FSofia&forecast_days=3
https://wttr.in/Novi+Iskar?2nqT

**Air & daylight.** US AQI 40 (european_aqi 24) at 02:00 with PM10 8.5 and PM2.5 7.0 µg/m³, ozone 62, NO2 3.8, SO2 1.6 and dust 0 - but the hourly index climbs all day to 51 by 22:00 as PM2.5 roughly triples to about 19 µg/m³ in the evening, crossing from good into moderate after 20:00; the sun gives 9 h 16 min of daylight between 07:36 and 16:52 with a maximum UV index of 2.35 (as of 02:00 local).
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=42.7382&longitude=23.5975&current=european_aqi,us_aqi,pm10,pm2_5,carbon_monoxide,nitrogen_dioxide,ozone,sulphur_dioxide,dust&hourly=us_aqi,pm2_5&timezone=Europe%2FSofia&forecast_days=2
https://api.open-meteo.com/v1/forecast?latitude=42.7382&longitude=23.5975&daily=sunrise,sunset,daylight_duration,uv_index_max&timezone=Europe%2FSofia&forecast_days=3

Flags:
- Today's high is -2.3 °C on open-meteo against roughly -6 °C in wttr.in's midday slot, and the two providers disagree now as well: -8.7 °C (feels -12.9 °C) versus -10 °C (feels -13 °C) - the same air, two numbers, and the gap is larger than the afternoon thaw.
- open-meteo's daily low of -12.3 °C is not reachable in the hourly array, whose coldest hour today is -12.1 °C at 22:00-23:00; the daily figure is taken from finer 15-minute data, so the -12 °C is quoted as an overnight floor and not as an hourly value.
- The 10 km to 4 km visibility drop and the 'smoky haze' label are wttr.in only - open-meteo reports no visibility in the block used, so the two are not a contradiction to resolve, just one provider's night-time inversion reading.
- Both providers agree on dry for once: wttr.in prints 0.0 mm with 6 % and 13 % hourly probability for today's noon and night slots, and 4 % and 5 % for tomorrow.
- The AQI path and the evening PM2.5 peak are model fields from the air-quality API (CAMS), not a station measurement for Novi Iskar, and they are the one number here with no wttr.in cross-check.
