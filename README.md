# Loon-Config

Loon / Egern 代理配置仓库。

- **结构风格**参考 [sooyaaabo/LoonLab](https://github.com/sooyaaabo/LoonLab)（分区 `.lcf`、按地区旗帜分组、远程规则/插件）。
- **分流策略**参考 [IBL3ND/Egern](https://github.com/IBL3ND/Egern)：DNS 上游、GeoIP/ASN 数据源、国内直连规则集（ChinaMax / ChinaIPs）、LAN 域间路由。

## 配置文件

| 客户端 | 文件 | 说明 |
|---|---|---|
| Loon | `Loon_Config.lcf` | 主配置（插件见 `Loon Plugin/`） |
| Egern | `Egern_Config.yaml` | 主配置，已内置 `Egern Plugin/` 去广告模块；9 个小组件内联在 `scriptings`(generic) + 顶层 `widgets`（不走 modules） |

## 订阅链接

Loon：
```
https://raw.githubusercontent.com/yaaaaaaakkkkkke/Loon-Config/main/Loon_Config.lcf
```

Egern：
```
https://raw.githubusercontent.com/yaaaaaaakkkkkke/Loon-Config/main/Egern_Config.yaml
```

## 使用说明

1. Loon → 配置 → 使用上方链接导入；Egern → 配置 → 使用 URL 导入。
2. 订阅链接不入库，本机填写：
   - Egern：工具 → 策略组 → 「机场订阅」→ 订阅链接，把占位地址换成自己的订阅；节点自动进入 手动选择 → 6 个地区分组。
   - Loon：`[Remote Filter]` 按地区（香港/台湾/日本/韩国/新加坡/美国）自动分组节点。
3. 和风天气小组件的 API Key 同样不入库：Egern → 配置里 `widgets` 的 `qweather`（或 `scriptings` 的 generic 脚本 `qweather`）→ env 填 `KEY`（`API_HOST`/`LOCATION` 已填好，地点改 `LOCATION`）。
4. 图标库来自 [sooyaaabo/IconLibrary](https://github.com/sooyaaabo/IconLibrary)。
5. `[MITM]` 不内置证书，按需自行配置 hostname 与证书。

> 仅供学习参考，规则与脚本版权归原作者。
