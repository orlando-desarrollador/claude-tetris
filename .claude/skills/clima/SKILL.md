---
name: clima
description: Consulta la temperatura y el estado del clima actual en Campolide, Lisboa, Portugal (o en otra localidad que se indique). Usar cuando se pregunte por el clima, el tiempo o la temperatura.
argument-hint: "[localidad]"
---

# Clima actual

Localidad pedida (puede venir vacía): $ARGUMENTS

## 1. Coordenadas

- Sin localidad: usar Campolide, Lisboa, Portugal (`latitude=38.733`, `longitude=-9.166`).
- Con localidad: buscar sus coordenadas con la API de geocodificación y usar el resultado que corresponda a la ciudad y país pedidos. Si hay varios candidatos posibles, preguntar cuál es.

```bash
curl -s --max-time 20 -G "https://geocoding-api.open-meteo.com/v1/search" \
  --data-urlencode "name=NOMBRE_DE_LA_LOCALIDAD" -d count=5 -d language=es
```

## 2. Consulta

Sustituir `LAT` y `LON`:

```bash
curl -s --max-time 20 "https://api.open-meteo.com/v1/forecast?latitude=LAT&longitude=LON&current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m,is_day&timezone=auto"
```

En PowerShell usar `curl.exe` en lugar de `curl`.

## 3. Estado del cielo (`weather_code`, códigos WMO)

| Código | Estado |
| --- | --- |
| 0 | Despejado |
| 1 | Mayormente despejado |
| 2 | Parcialmente nublado |
| 3 | Cubierto |
| 45, 48 | Niebla |
| 51, 53, 55 | Llovizna |
| 56, 57 | Llovizna helada |
| 61, 63, 65 | Lluvia (ligera, moderada, fuerte) |
| 66, 67 | Lluvia helada |
| 71, 73, 75, 77 | Nieve |
| 80, 81, 82 | Chubascos |
| 85, 86 | Chubascos de nieve |
| 95 | Tormenta |
| 96, 99 | Tormenta con granizo |

## 4. Respuesta

Responder en español y de forma breve, con:

- Localidad y hora del dato (`current.time`, hora local)
- Temperatura y sensación térmica
- Estado del cielo y precipitación
- Humedad y viento

Si la consulta falla o no devuelve datos, decirlo; no inventar valores.
