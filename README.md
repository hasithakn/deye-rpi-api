# deye-rpi-api

Tiny API for a Deye hybrid inverter. A single poller calls Deye Cloud
`/v1.0/device/latest` every 5 minutes and caches one snapshot in memory;
clients only read that snapshot, so client traffic never reaches Deye Cloud.

All endpoints need the header `X-API-Key` (except `/healthz`) and come from the **same** 5-minute
snapshot - more endpoints never mean more Deye Cloud calls.

| Endpoint | For | Returns |
|---|---|---|
| `GET /api/display` | ESP32 display | small fixed payload - **shape never changes** |
| `GET /api/live` | phone, dashboards, Home Assistant | power now, battery, today/lifetime totals |
| `GET /api/raw` | anything else, debugging | every value Deye returned, with units |

```
GET /api/display
→ {"soc":58,"today_kwh":4.8,"grid":true,"age_s":120,"stale":false}

GET /api/live
→ {"soc":35,"battery_w":13,"battery_v":52.71,"battery_temp_c":26.6,
   "solar_w":2,"load_w":560,"grid_w":580,"grid":true,"inverter_temp_c":36,
   "today":{"solar_kwh":0,"load_kwh":0.2,"bought_kwh":0.2,"sold_kwh":0,"charged_kwh":0,"discharged_kwh":0},
   "total":{"solar_kwh":528.7,"load_kwh":453,"bought_kwh":35.4,"sold_kwh":0.8,"charged_kwh":354,"discharged_kwh":314.6},
   "age_s":120,"stale":false}

GET /api/raw
→ {"collection_time":1796239372,"age_s":120,"stale":false,
   "data":{"SOC":{"value":35,"unit":"%"},"BatteryPower":{"value":13,"unit":"W"},"GridRelayStatus":{"value":"Pull-in","unit":""}, ...}}
```

`/api/display` fields:

| Field | Deye key |
|---|---|
| `soc` | `SOC` |
| `today_kwh` | `PVDailyPowerGenerationActive` (fallback `DailyActiveProduction`) |
| `grid` | `GridVoltageL1L2 > 150` and `GridFrequency > 45` |
| `age_s` | now − `collectionTime`; `stale` when > `STALE_SECONDS` |

`/api/live` fields:

| Field | Deye key |
|---|---|
| `solar_w`, `load_w`, `grid_w` | `TotalDCInputPower`, `TotalConsumptionPower`, `TotalGridPower` (+ buying, − selling) |
| `battery_w` | `BatteryPower` (Deye sign: + discharging, − charging) |
| `battery_v`, `battery_temp_c`, `inverter_temp_c` | `BatteryVoltage`, `BMSTemperature`, `DC Temperature` |
| `today.*` | `PVDailyPowerGenerationActive`, `DailyConsumption`, `DailyEnergyPurchased`, `DailyGridFeedIn`, `DailyChargingEnergy`, `DailyDischargingEnergy` |
| `total.*` | `PVCumulativePowerGenerationActive`, `CumulativeConsumption`, `CumulativeEnergyPurchased`, `CumulativeGridFeedIn`, `TotalChargeEnergy`, `TotalDischargeEnergy` |

`GET /healthz` is unauthenticated and used by the Docker healthcheck.

## Run on the Pi

```bash
curl -fsSL https://get.docker.com | sh && sudo usermod -aG docker $USER   # once, then re-login
git clone https://github.com/hasithakn/deye-rpi-api.git && cd deye-rpi-api
cp .env.example .env && nano .env

docker compose up -d --build

curl -H "X-API-Key: $API_KEY" localhost:8090/api/display
curl -H "X-API-Key: $API_KEY" localhost:8090/api/live
docker compose logs -f deye-api
```

Update: `git pull && docker compose up -d --build`

## Behaviour

- Token is kept in memory; a new one is obtained on start, ~1 day before expiry,
  or when Deye rejects it (at most one login per poll).
- On errors the last snapshot is kept and polling backs off 5 → 10 → 20 … 60 min;
  HTTP 429 waits 60 min.
- Each poll adds 0–30 s of jitter.

## Cloudflare

Uses an existing `cloudflared` tunnel (e.g. one running with `network_mode: host`):

1. Zero Trust → Networks → Tunnels → your tunnel → Public hostname → add
   `deye.<your-domain>` → service `http://localhost:8090`.
2. Optional: WAF rate-limit rule on `/api/*`, Cloudflare Access for a second auth layer.
