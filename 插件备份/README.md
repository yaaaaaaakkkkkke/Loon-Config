# 插件备份

2026-12-26 备份自 Loon 当前启用中的外部插件（上游开始加密，留一份明文副本在自己仓库）。
自己写的六个去广告插件在仓库 guanggao/ 目录，不在此重复。

| 文件 | 原始来源 |
|---|---|
| Block_HTTPDNS.lpx | https://hub.kelee.one/plugins/Block_HTTPDNS.lpx |
| BlockAdvertisers.lpx | https://hub.kelee.one/plugins/BlockAdvertisers.lpx |
| Remove_ads_by_keli.lpx | https://hub.kelee.one/plugins/Remove_ads_by_keli.lpx |
| smzdm_remove_ads.lpx | https://hub.kelee.one/plugins/smzdm_remove_ads.lpx |
| MailMaster_remove_ads.lpx | https://hub.kelee.one/plugins/MailMaster_remove_ads.lpx |
| XiaomiSpeaker_remove_ads.lpx | https://hub.kelee.one/plugins/XiaomiSpeaker_remove_ads.lpx |
| AppleWeatherEnhancer.lpx | https://hub.kelee.one/plugins/AppleWeatherEnhancer.lpx |
| PinDuoDuo_remove_ads.lpx | https://hub.kelee.one/plugins/PinDuoDuo_remove_ads.lpx |
| Beike_remove_ads.lpx | https://hub.kelee.one/plugins/Beike_remove_ads.lpx |
| DingdongMaicai_remove_ads.lpx | https://hub.kelee.one/plugins/DingdongMaicai_remove_ads.lpx |
| Sub-Store.plugin | https://raw.githubusercontent.com/sub-store-org/Sub-Store/master/config/Loon.plugin |
| boxjs.rewrite.loon.plugin | https://raw.githubusercontent.com/chavyleung/scripts/master/box/rewrite/boxjs.rewrite.loon.plugin |
| script-hub.beta.loon.plugin | https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub/main/modules/script-hub.beta.loon.plugin |
| Siri.LLM.lpx | https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.lpx |
| PingMe.plugin | https://axhani.pages.dev/refs/heads/main/Loon/Plugin/PingMe.plugin |

说明：
- smzdm 与 PinDuoDuo 插件引用的 jq/js 资源已一并备份到 Resource/，插件内链接已改指本仓库。
- 图标仍引用上游链接，未备份（不影响功能）。
- Sub-Store / BoxJs / Script-Hub / Siri / PingMe 的脚本依赖仍指向各自上游仓库。
- 备份为个人使用，版权归原作者。
