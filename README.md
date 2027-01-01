# Loon-Config

Loon / Egern 代理配置仓库。

- **结构风格**参考 [sooyaaabo/LoonLab](https://github.com/sooyaaabo/LoonLab)（分区 `.lcf`、按地区旗帜分组、远程规则/插件）。
- **分流策略**参考 [IBL3ND/Egern](https://github.com/IBL3ND/Egern)：DNS 上游、GeoIP/ASN 数据源、国内直连规则集、LAN 域间路由。

## 配置文件

| 客户端 | 文件 | 说明 |
|---|---|---|
| Loon | `Loon_Config.lcf` | 主配置（插件见 `Loon Plugin/`） |
| Egern | `Egern_Config.yaml` | IBL3ND-DNS 收敛版：只留 6 个地区组 + PROXY / AiTk节点 / 机场订阅 / 手动选择（+ 7 个隐藏应用组）；规则集沿用 IBL3ND；`Egern Plugin/` 去广告模块 + Sub-Store/BoxJs/ScriptHub 以 URL 引用；7 个小组件内联在 `scriptings(generic)` + 顶层 `widgets`（不走 modules，否则会留在「模块」分类） |
| Egern | `Egern_Hybrid.yaml` | 手自一体版（参考 jadkg/egern 手自一体元旦特别版）：订阅外部组 + 6 地区 `*智能`(smart) / `*手动`(select) 双套 + 隐藏条件组（离开 OpenWRT_5G 才切代理）；应用分流组按服务细分；规则集来自 Valiumlove MultiClientProxyCore；尾部脚本/小组件/模块沿用 `Egern_Config.yaml` |

## 订阅链接

Loon：
```
https://raw.githubusercontent.com/yaaaaaaakkkkkke/Loon-Config/main/Loon_Config.lcf
```

Egern：
```
https://raw.githubusercontent.com/yaaaaaaakkkkkke/Loon-Config/main/Egern_Config.yaml
```

Egern 手自一体版：
```
https://raw.githubusercontent.com/yaaaaaaakkkkkke/Loon-Config/main/Egern_Hybrid.yaml
```

## 使用说明

1. Loon → 配置 → 使用上方链接导入；Egern → 配置 → 使用 URL 导入。
2. 订阅链接不入库，本机填写：
   - Egern：添加订阅后节点落到「机场订阅」（external 组，`default_subscription_group` 必须指向 external 组）；占位 URL 换成自己的订阅即可，6 个地区组按节点名自动筛选。
   - Loon：`[Remote Filter]` 按地区（香港/台湾/日本/韩国/新加坡/美国）自动分组节点。
3. 小组件参数在配置里改：`widgets` 的 `weathercn` → `env.CITY`（默认 上海）、`oil-widget` → `env.OIL_REGION`（默认 上海）。
4. `PingMe` / `WeTalk` / `Siri.LLM` 使用官方 Egern 模块（已启用）；`AppleWeatherEnhancer` 仍是 Loon 脚本转的、未适配，默认 `enabled: false`。
5. 图标库来自 [sooyaaabo/IconLibrary](https://github.com/sooyaaabo/IconLibrary)。
6. `[MITM]` 不内置证书，按需自行配置 hostname 与证书。

> 仅供学习参考，规则与脚本版权归原作者。
