# qc-meteo · 晴川观象开放气象 API & Agent CLI

![晴川观象 · 数值天气预报 API](./assets/cover-16x9.jpg)

**晴川观象（[meteo.weishenai.cn](https://meteo.weishenai.cn/#api-playground)）** 是一套面向开发者、AI Agent 与新能源/气象分析场景的**免费不限额**气象数据开放平台，同时提供：

- **商业级城市天气 API（GeoAPI + 天气预报）**：内置全国 **3,577 个省/市/区县** 离线地理库，支持模糊搜索、重名消歧（`朝阳市` vs `朝阳区`）、拼音与 6 位国标 `adcode`；一次返回实时天气（中文现象、体感温度、中文风向与蒲福风级）、未来 7–14 天逐日（含日出/日落）、未来 24–72 小时逐时预报以及 5 项生活指数。
- **4 大全球数值天气预报模型同台对比**：ECMWF IFS（0.25°）、ECMWF AIFS（AI 大模型 0.25°）、NOAA GFS（0.25°）、CMA GRAPES（中国气象局 0.125°），支持 10m/80m/100m 风速、GHI/DNI/DHI 辐射、高/中/低/总云量等 20+ 要素，最长 16 天逐时预报 + 最多 92 天过去回溯。
- **ERA5 历史气象再分析**：1940 年至今（约 5 天延迟），按城市或任意经纬度秒级拉取逐小时历史数据。
- **ECMWF 51 成员集合预报（覆盖中国全境）**：自主解析 ECMWF Open Data（CC-BY-4.0），返回 51 成员原始数据与 `mean / p10 / p50 / p90 / min / max` 分位统计。
- **Agent-Native CLI (`qc-meteo`) + `SKILL.md`**：零第三方依赖单文件 Python CLI，复制一句话即可让 Claude Code / Cursor / Codex / Antigravity 自动安装并用自然语言查天气、对比模型、导 CSV。

---

## 在线效果预览

| 商业级城市天气（3,577 城模糊搜索） | 4 大数值天气预报模型同台对比 |
| :---: | :---: |
| ![城市天气](./assets/shot-weather.png) | ![数值预报](./assets/shot-forecast.png) |

| ECMWF 51 成员集合预报（中国区） | 一句话接入 AI 助手（CLI + SKILL.md） |
| :---: | :---: |
| ![集合预报](./assets/shot-ensemble.png) | ![AI 接入](./assets/shot-ai.png) |

---

## 快速开始

### 1. 免费获取专属 API Token
打开 [晴川观象 · 气象 API](https://meteo.weishenai.cn/#api-ai)，注册/登录后系统自动分配唯一专属 Token（`qc_live_...`），**不限调用次数**。

### 2. REST API 直接调用

```bash
# 1）全国 3,577 个省市区县模糊搜索（免 Token 公开）
curl -sS "https://meteo.weishenai.cn/api/v1/meteo/cities?q=朝阳"

# 2）商业级城市天气（支持 city 模糊名 / adcode / 经纬度）
curl -sS "https://meteo.weishenai.cn/api/v1/meteo/weather?city=北京&days=7&hours=24" \
  -H "Authorization: Bearer qc_live_YOUR_TOKEN"

# 3）4 大数值天气预报模型对比（同样支持 city / adcode / 经纬度）
curl -sS "https://meteo.weishenai.cn/api/v1/meteo/forecast?city=江苏南通&models=ifs,aifs,gfs,grapes&hourly=temperature_2m,wind_speed_100m,shortwave_radiation&forecast_days=7" \
  -H "Authorization: Bearer qc_live_YOUR_TOKEN"

# 4）ERA5 历史气象再分析
curl -sS "https://meteo.weishenai.cn/api/v1/meteo/archive?city=上海&start_date=2026-12-01&end_date=2026-12-05&hourly=temperature_2m,shortwave_radiation" \
  -H "Authorization: Bearer qc_live_YOUR_TOKEN"

# 5）ECMWF 51 成员集合预报（中国区 15°-55°N, 70°-138°E）
curl -sS "https://meteo.weishenai.cn/api/v1/meteo/ensemble?city=河北张北&hourly=temperature_2m,wind_speed_100m&forecast_days=7" \
  -H "Authorization: Bearer qc_live_YOUR_TOKEN"
```

### 3. 安装 `qc-meteo` CLI（零第三方依赖）

```bash
curl -fsSL "https://meteo.weishenai.cn/api/v1/cli/install.sh" | sh
qc-meteo auth login --token "qc_live_YOUR_TOKEN"

# 查城市天气
qc-meteo weather --city 北京 --format text

# 查多模型数值预报并导出 CSV
qc-meteo forecast --city 江苏南通 --model ifs,gfs --preset wind_power --days 7 --format csv -o nantong.csv

# 查 51 成员集合预报
qc-meteo ensemble --city 河北张北 --days 7 --format json
```

### 4. 一句话接入 AI Agent（Claude Code / Cursor / Antigravity / Codex）
把 [`SKILL.md`](./SKILL.md) 装到 `~/.agents/skills/qingchuan-meteo/SKILL.md` 或直接访问 [AI 接入页](https://meteo.weishenai.cn/#api-ai) 点击「复制发给 AI」，之后直接用自然语言提问即可：
- “帮我查北京未来 7 天天气和穿衣建议”
- “对比张北风电未来 72 小时 ECMWF IFS、AIFS 和 GFS 的 100 米风速分歧”
- “拉取酒泉上个月的 ERA5 逐小时辐照数据导出为 CSV”

---

## 接口一览

| 接口 | 鉴权 | 核心能力 |
| :--- | :---: | :--- |
| `GET /api/v1/meteo/cities` | 公开 | 全国 3,577 省/市/区县商业级模糊搜索（支持重名消歧、拼音、`adcode`） |
| `GET /api/v1/meteo/weather` | Token | 商业级城市天气（实况 + 7–14 天 + 24–72 小时 + 5 项生活指数） |
| `GET /api/v1/meteo/forecast` | Token | 4 大全球 NWP 模型（IFS / AIFS / GFS / GRAPES）最长 16 天预报 + 92 天回溯 |
| `GET /api/v1/meteo/archive` | Token | 1940 年至今 ERA5 历史再分析逐小时数据 |
| `GET /api/v1/meteo/ensemble` | Token | 自主直连 ECMWF Open Data 51 成员集合预报（含 P10/P50/P90/极值） |
| `GET /api/v1/meteo/compare` | Token | 多模型横向分歧分析 |
| `GET /api/v1/meteo/elevation` | Token | 90m DEM 海拔高程查询 |

## License

MIT
