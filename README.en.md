# qc-meteo — Free China Weather, Real-Time Warnings, NWP & ERA5 API / CLI / Agent Skill / Remote MCP

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](#)
[![中文文档](https://img.shields.io/badge/Docs-%E4%B8%AD%E6%96%87-blue.svg)](./README.md)

**Qingchuan Meteo ([meteo.weishenai.cn](https://meteo.weishenai.cn/weather-api/?from=github-en))** is a free, developer-friendly & AI-native weather data platform providing REST APIs, a zero-dependency Python CLI (`qc-meteo`), an AI Agent `SKILL.md`, and a Streamable HTTP **Remote MCP Server** (`https://meteo.weishenai.cn/api/mcp`).

## Highlights

- **China 3,577-City Fuzzy Search & Commercial-Grade Weather API**: Supports Chinese names, province+city combos, pinyin, 6-digit GB/T 2260 `adcode`, and suffix disambiguation. Returns real-time weather, Steadman feels-like temperature, Beaufort wind scale, 7–14 day daily forecasts (with sunrise/sunset), 24–72h hourly forecasts, 5 life indices, and active meteorological warnings.
- **Nationwide China Real-Time Meteorological Warnings API**: Syncs 1,100+ active county/city/province warnings every 5 minutes from NMC (`nmc.cn`) with automatic WMO SWIC CMA CAP RSS fallback, including full warning text and defense guides.
- **4 Global NWP Models Side-by-Side**: ECMWF IFS (`0.25°`), ECMWF AIFS AI model (`0.25°`), NOAA GFS (`0.25°`), and CMA GRAPES (`0.125°`), including 100m wind speed and GHI/DNI/DHI solar radiation.
- **51-Member ECMWF IFS Ensemble Forecast (China Domain)**: Direct ECMWF Open Data quantiles (`mean`, `p10`, `p50`, `p90`, `min`, `max`).
- **ERA5 Historical Reanalysis Archive**: Hourly global historical data from 1940 to present.
- **AI-Native**: Works out of the box with Claude Code, Cursor, Antigravity, OpenClaw, Windsurf, Cline, Dify, and Coze via `SKILL.md` + CLI or Remote MCP (7 tools).

## Quick Start

```bash
# Install CLI + Agent Skill (zero third-party dependencies)
curl -fsSL "https://meteo.weishenai.cn/api/v1/cli/install.sh" | sh

# Or install via pip
pip install "git+https://github.com/xiaoguo123456/qc-meteo.git"

# Register for a free personal token at https://meteo.weishenai.cn/#api-ai
qc-meteo auth login --token "qc_live_YOUR_TOKEN"

# Query city weather, warnings, NWP forecast, or ERA5 history
qc-meteo cities beijing
qc-meteo weather --city 北京 --format text
qc-meteo warnings --level orange --limit 10
qc-meteo forecast --city 上海 --model ifs,aifs,gfs,grapes --days 7
```

## Remote MCP Server (Zero Local Setup)

```json
{
  "mcpServers": {
    "qingchuan-meteo": {
      "url": "https://meteo.weishenai.cn/api/mcp",
      "headers": {
        "Authorization": "Bearer qc_live_YOUR_TOKEN"
      }
    }
  }
}
```

Tools included: `search_china_cities`, `get_city_weather`, `get_weather_warnings`, `get_weather_forecast`, `compare_nwp_models`, `search_station`, `list_meteo_catalog`.

## License

MIT
