# qc-meteo · 晴川观象免费开放气象 API / Agent Skill / Remote MCP

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](#)
[![Remote MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-165DFF.svg)](https://meteo.weishenai.cn/ai-skill/?from=github)
[![English README](https://img.shields.io/badge/Docs-English-informational.svg)](./README.en.md)

![晴川观象 · 免费城市天气、全国实时预警与数值天气预报 API](./assets/weather-warnings-cover.jpg)

**晴川观象（[meteo.weishenai.cn](https://meteo.weishenai.cn/weather-api/?from=github)）** 是一套面向开发者、AI Agent 与气象/新能源场景的**免费开放气象平台**，一套 Token 同时提供 **REST API**、**零依赖命令行 CLI（`qc-meteo`）**、**AI Agent `SKILL.md`** 与 **Remote MCP Server（7 个内置 Tool）**：

- **商业级中国城市天气 API**：内置全国 **3,577 个省/市/区县** 离线地理库，支持简称、省+市组合、拼音、6 位国标 `adcode` 与同名消歧（`朝阳市` vs `朝阳区`）；单次请求返回实况中文天气、Steadman 体感温度、中文风向与蒲福风力等级、7–14 天日预报（含日出/日落）、24–72 小时逐时预报、5 项生活指数，并**自动附带当前生效预警**。
- **全国实时气象灾害预警 API**：每 5 分钟同步中央气象台（`nmc.cn`）全国 1,100+ 条省/市/县三级实时预警（WMO SWIC CMA CAP 自动容灾兜底），支持按城市、`adcode`、省份、预警等级（红/橙/黄/蓝）与灾种（暴雨、台风、寒潮、大风、大雾、道路结冰等）过滤，返回完整正文与防御指南。
- **4 大全球数值天气预报模型同台对比**：ECMWF IFS（0.25°）、ECMWF AIFS AI 大模型（0.25°）、NOAA GFS（0.25°）、中国 CMA GRAPES（0.125°），涵盖 10m/80m/100m 风速、GHI/DNI/DHI 太阳辐射、高中低云量等 20+ 要素，最长 14–16 天逐时预报。
- **ECMWF 51 成员集合预报（中国全境）**：自主直读 ECMWF Open Data（CC-BY-4.0），直接返回 `mean / p10 / p50 / p90 / min / max` 分位数统计。
- **ERA5 历史气象再分析**：1940 年至今逐小时历史气象数据，国内直连无需 CDS 排队。
- **AI 原生接入（CLI + `SKILL.md` + Remote MCP）**：适配 Claude Code、Cursor、Antigravity、OpenClaw、Windsurf、Cline、Dify、Coze。

---

## 在线效果预览

| 商业级城市天气 + 实时预警（3,577 城） | 4 大数值天气预报模型同台对比 |
| :---: | :---: |
| ![城市天气](./assets/shot-weather.png) | ![数值预报](./assets/shot-forecast.png) |

| ECMWF 51 成员集合预报（中国区） | 一句话接入 AI 助手（CLI + SKILL.md + MCP） |
| :---: | :---: |
| ![集合预报](./assets/shot-ensemble.png) | ![AI 接入](./assets/shot-ai.png) |

---

## 快速开始

### 1. 免费领取专属 API Token
访问 [晴川观象 · AI 接入页](https://meteo.weishenai.cn/#api-ai?from=github)，邮箱注册/登录后系统自动发放个人专属 Token（`qc_live_...`），免企业审核，即领即用。

### 2. 安装 `qc-meteo` CLI（零第三方依赖）

```bash
# 方式 A：一键安装脚本（同时写入 ~/.agents/skills/qingchuan-meteo/SKILL.md）
curl -fsSL "https://meteo.weishenai.cn/api/v1/cli/install.sh" | sh

# 方式 B：通过 pip 直接从 GitHub 安装
pip install "git+https://github.com/xiaoguo123456/qc-meteo.git"

# 登录保存 Token
qc-meteo auth login --token "qc_live_YOUR_TOKEN"
```

常用命令：

```bash
# 1）模糊搜索中国省市区县
qc-meteo cities 朝阳

# 2）查询商业级城市天气（含实时、7天、24h、生活指数与生效预警）
qc-meteo weather --city 北京 --format text

# 3）查询全国或指定城市/省份/级别实时气象预警
qc-meteo warnings --level orange --limit 20
qc-meteo warnings --city 武汉 --detail

# 4）4 大数值预报模型 100m 风速与辐照度对比并导出 CSV
qc-meteo forecast --city 江苏南通 --model ifs,aifs,gfs,grapes --preset wind_power --days 7 --format csv -o nantong.csv

# 5）查询中国区 ECMWF 51 成员集合预报
qc-meteo ensemble --city 河北张北 --days 7 --format json

# 6）下载 ERA5 历史逐小时气象数据
qc-meteo archive --city 甘肃酒泉 --start 2025-01-01 --end 2025-01-31 --hourly temperature_2m,wind_speed_100m,shortwave_radiation --format csv -o era5.csv
```

### 3. 零安装 Remote MCP Server（Cursor / Claude Desktop / Dify / Coze）

将 [`mcp.json`](./mcp.json) 填入你的 MCP 客户端配置：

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

内置 7 个 MCP Tools：`search_china_cities`、`get_city_weather`、`get_weather_warnings`、`get_weather_forecast`、`compare_nwp_models`、`search_station`、`list_meteo_catalog`。

### 4. Agent Skill（Claude Code / OpenClaw / Antigravity / Codex）

仓库同时在根目录 `./SKILL.md` 和 `./skills/qingchuan-meteo/SKILL.md` 提供标准 Skill 定义，支持直接安装或让 Agent 读取 `https://meteo.weishenai.cn/api/v1/cli/SKILL.md`。

---

## REST API 接口一览

| 接口 | 鉴权 | 核心能力 |
| :--- | :---: | :--- |
| `GET /api/v1/meteo/cities` | 公开 | 全国 3,577 省/市/区县模糊搜索（简称、拼音、6 位 `adcode`、重名消歧） |
| `GET /api/v1/meteo/weather` | Token | 商业级城市天气（实况 + 体感 + 7–14 天 + 24–72 小时 + 生活指数 + 实时预警） |
| `GET /api/v1/meteo/warnings` | Token | 全国省/市/县三级实时气象灾害预警（每 5 分钟同步中央气象台 + 详情与防御指南） |
| `GET /api/v1/meteo/forecast` | Token | 4 大全球 NWP 模型（ECMWF IFS / AIFS / GFS / GRAPES）逐时预报 |
| `GET /api/v1/meteo/compare` | Token | 多模型横向对比与最大分歧分析 |
| `GET /api/v1/meteo/ensemble` | Token | 中国区 ECMWF 51 成员集合预报（`mean / p10 / p50 / p90 / min / max`） |
| `GET /api/v1/meteo/archive` | Token | 1940 年至今 ERA5 逐时历史气象再分析 |
| `GET /api/v1/meteo/elevation` | Token | 高精度海拔高程查询 |
| `POST /api/mcp` | Token | Streamable HTTP Remote MCP Server（7 个面向 LLM 优化的气象工具） |

## 相关页面

- [免费中国城市天气 API 专题](https://meteo.weishenai.cn/weather-api/?from=github)
- [全国气象灾害预警 API 专题](https://meteo.weishenai.cn/warnings/?from=github)
- [数值天气预报与 ERA5 历史数据专题](https://meteo.weishenai.cn/nwp-api/?from=github)
- [AI Agent Skill 与 Remote MCP 接入](https://meteo.weishenai.cn/ai-skill/?from=github)
- [新能源功率预测、葵花-9 卫星云图与电力现货](https://meteo.weishenai.cn/power-forecast/?from=github)

## License

MIT
