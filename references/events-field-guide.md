# 记录字段规范（events.jsonl）

一行一条 JSON，追加写入，不覆盖、不删改历史行。所有事件必含 `ts` 和 `type`。

## 通用字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `ts` | string | ISO 8601 带时区，如 `2026-12-15T09:30:00+08:00`。缺省用当前时间 |
| `type` | string | 事件类型，见下表 |
| `raw` | string | 可选，用户原话，便于回溯 |

## 事件类型

### feed 喂养
| 字段 | 类型 | 说明 |
|---|---|---|
| `method` | string | `breast`(母乳) / `formula`(配方) / `solid`(辅食) / `mixed`(混合) |
| `amount_ml` | number | 奶量（毫升），亲喂无此字段 |
| `duration_min` | number | 亲喂/辅食时长（分钟） |
| `side` | string | 亲喂侧：`L` / `R` |

### sleep 睡眠
| 字段 | 类型 | 说明 |
|---|---|---|
| `start` | string | 入睡时间，ISO 8601 |
| `end` | string | 醒来时间，ISO 8601（未醒可省略） |
| `duration_min` | number | 时长（分钟） |
| `quality` | string | `good` / `poor`（用户说了才记） |

### diaper 尿布
| 字段 | 类型 | 说明 |
|---|---|---|
| `kind` | string | `pee`(尿) / `poo`(便) / `both` |
| `color` | string | 颜色，如 `yellow` / `green` / `brown` |
| `texture` | string | 质地，如 `soft` / `watery` / `hard` |

### growth 生长
| 字段 | 类型 | 说明 |
|---|---|---|
| `weight_kg` | number | 体重（kg） |
| `height_cm` | number | 身长/身高（cm） |
| `head_cm` | number | 头围（cm） |

### temp 体温
| 字段 | 类型 | 说明 |
|---|---|---|
| `celsius` | number | 体温（摄氏度） |
| `method` | string | `axial`(腋下) / `rectal`(肛温) / `ear`(耳温) |

### med 用药
| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 药名/补充剂名 |
| `dose` | number | 剂量数值 |
| `unit` | string | 单位，如 `ml` / `滴` / `mg` |

### vaccine 疫苗
| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 疫苗名称 |
| `dose` | number | 第几针 |
| `site` | string | 接种部位 |

### note 其他
| 字段 | 类型 | 说明 |
|---|---|---|
| `text` | string | 自由文本 |

## 解析约定

- 数字优先："喝了一百二" / "120" → `amount_ml: 120`
- 时长："一个半小时" → `duration_min: 90`；"1小时20分" → `80`
- 时间词："刚/刚才" → 当前时间；"早上/昨晚8点" → 当日对应时刻（晚于当前则算前一天）
- 缺失关键数值：问一句补全；补不到就写 `note` 存原话，不编数字
- 一句话多个事件：拆成多行分别写
- 时间用带时区的 ISO 8601（默认 `Asia/Shanghai`，按实际所在地）
