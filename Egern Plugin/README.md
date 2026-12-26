# Egern 模块

`Loon Plugin/` 对应插件的 Egern 原生 YAML 模块（声明式，尽量零脚本）。
用法：Egern → 模块 → 从 URL 安装，或把 yaml 链接贴进模块列表。

## 模块列表

| 文件 | 名称 | 说明 |
|---|---|---|
| BlockAdvertisers.yaml | 广告平台拦截器 | **依赖**，拦截各广告联盟域名；需排在最前 |
| Block_HTTPDNS.yaml | HTTPDNS拦截器 | **依赖**，拦截常见 HTTPDNS 请求 |
| Remove_ads_by_keli.yaml | 可莉广告过滤器 | 通用广告过滤（规则/重写/Map Local） |
| Beike_remove_ads.yaml | 贝壳找房去广告 | 对应 `Loon Plugin/` 同名插件 |
| DingdongMaicai_remove_ads.yaml | 叮咚买菜去广告 | 对应 `Loon Plugin/` 同名插件 |
| MailMaster_remove_ads.yaml | 网易邮箱大师去广告 | 对应 `Loon Plugin/` 同名插件 |
| PinDuoDuo_remove_ads.yaml | 拼多多去广告 | 含一个响应脚本（Resource/PinDuoDuo_remove_ads.js） |
| smzdm_remove_ads.yaml | 什么值得买去广告 | jq 过滤已内联，不再依赖远程 .jq 文件 |
| XiaomiSpeaker_remove_ads.yaml | 小米音箱去广告 | 对应 `Loon Plugin/` 同名插件 |
| didachuxing.yaml | 滴答出行去广告 | 本仓库维护 |
| gaodeditu.yaml | 高德地图去广告 | 本仓库维护 |
| jingdong.yaml | 京东去广告 | 本仓库维护 |
| taobao.yaml | 淘宝去广告 | 本仓库维护 |
| xianyu.yaml | 闲鱼去广告 | 本仓库维护 |
| xiaoyuan_ai.yaml | 小猿AI去广告 | 本仓库维护 |

## 说明

- 由 Loon `.lpx` 转换的模块：`rules`/`url_rewrites`/`map_locals`/`body_rewrites`/`scriptings`/`mitm` 字段一一对应，
  Loon 的 `request if ... then reject_dict(200) / reject(404) / reject(200) / reject_img(200)` 分别映射为
  `map_locals` 空 JSON 或 `url_rewrites` 的 `http://reject-dict/`、`http://reject/`、`http://reject-200/`、`http://reject-img/`。
- `Block_HTTPDNS` / `BlockAdvertisers` 是依赖类模块，Egern 会先把模块规则按顺序合并，建议在列表里放到最上面。
- 仅去广告类插件被转换；`Loon Plugin/` 里的 `Sub-Store`、`BoxJs`、`ScriptHub`、`Siri 大模型`、`PingMe`、`Apple天气增强`
  属于 Loon 专有脚本/工具插件，未转成 Egern 模块。
- 规则与脚本版权归原作者，仅供学习参考。
