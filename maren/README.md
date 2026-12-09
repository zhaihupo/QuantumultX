# Maren 分流规则（多源分层版 v2）

借鉴 [deezertidal/QuantumultX-Rewrite](https://github.com/deezertidal/QuantumultX-Rewrite)、
[KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX)、
[Orz-3/QuantumultX](https://github.com/Orz-3/QuantumultX) 和 [墨鱼 ddgksf2013](https://ddgksf2013.top)
的分流架构重写。回归多源分层，每个源用 `force-policy` 指定策略，不再写死策略到每行。

## 为什么改版

v1 单文件版把 14 个源硬合并、策略写死在每行，导致两个问题：
- 白名单里的 Google 域名固定走 direct → Google 打不开
- 策略组写死具体节点名，订阅更新后节点失效 → 组选不出节点

v2 回归参考源的成熟做法：**分层独立 + force-policy + 动态策略组**。

## 分层结构（从上到下，命中即停）

| 层 | 文件 | 策略 | 说明 |
|---|---|---|---|
| ① | `01-whitelist.list` | direct | 修正误杀，已剔除 Google 系（避免误走直连） |
| ② | `02-adblock-ADLite.list` | reject | deezertidal ADLite 轻量广告库 5.7 万条 |
| ③ | `03-wechat-direct.list` | direct | 微信/QQ 直连 |
| ④ | `04-gemini.list` | Gemini | Gemini 系 |
| ⑤ | `05-googlevoice.list` | 美国节点 | Google Voice |
| ⑥ | `06-google.list` | Google日本 | Google 全系 → 日本家宽 |
| ⑦ | `07-ai.list` | AI | AI 服务（ChatGPT/Claude 等） |
| ⑧ | `08-spotify.list` | Spotify | Spotify |
| ⑨ | `09-streaming.list` | 国际媒体 | 国际流媒体 |
| ⑩ | `10-bilibili.list` | 哔哩哔哩 | B站 |
| ⑪ | `11-cn-ip.list` | direct | 国内 IP 段直连（1 万条 CIDR） |
| ⑫ | `12-global.list` | 全球加速 | 剩余海外域名兜底（4.7 万条） |

## 订阅方式

### 方式 A：直接复制配置片段

把下面这段加进你的 `[filter_remote]`（策略和图标按需微调）：

```
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/01-whitelist.list, tag=白名单修正, force-policy=direct, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/02-adblock-ADLite.list, tag=广告拦截, force-policy=reject, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/03-wechat-direct.list, tag=微信直连, force-policy=direct, update-interval=86400, opt-parser=false, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/04-gemini.list, tag=Gemini, force-policy=Gemini, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/05-googlevoice.list, tag=GoogleVoice, force-policy=美国节点, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/06-google.list, tag=Google, force-policy=Google日本, update-interval=86400, opt-parser=false, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/07-ai.list, tag=AI, force-policy=AI, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/08-spotify.list, tag=Spotify, force-policy=Spotify, update-interval=86400, opt-parser=false, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/09-streaming.list, tag=国际媒体, force-policy=国际媒体, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/10-bilibili.list, tag=哔哩哔哩, force-policy=哔哩哔哩, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/11-cn-ip.list, tag=国内IP, force-policy=direct, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules/12-global.list, tag=Global, force-policy=全球加速, update-interval=86400, opt-parser=true, enabled=true
```

### 方式 B：订阅完整配置

根目录的 `quantumult_maren_v21.conf` 是完整配置，直接整份导入。

## 策略组要求

`force-policy` 指向的策略组必须在你的 `[policy]` 中存在：
`direct`、`reject`、`Gemini`、`美国节点`、`Google日本`、`AI`、`Spotify`、`国际媒体`、
`哔哩哔哩`、`全球加速`。

其中 `Google日本`、`AI` 用**动态组**（正则匹配节点 tag），不要用写死的具体节点名——
订阅更新后节点名会变，写死会失效。参考：

```
url-latency-benchmark=AI日本家宽, server-tag-regex=(?=.*(日本|JP|(?i)Japan))(?=.*(家宽|住宅|(?i)Residential|家庭|宽带))^((?!(港|台|韩|新|美)).)*$, check-interval=86400, tolerance=200
static=Google日本, AI日本家宽, 主力节点, 日本节点, direct
```

## 敏感信息

节点订阅、MITM 证书等敏感信息**不在此仓库**，保留在你本地配置里。

## 来源

- 广告：deezertidal ADLite
- 国内 IP：deezertidal IPs-CN
- Global 兜底：deezertidal Global
- Google/AI/Gemini/流媒体：blackmatrix7 + ddgksf2013（原配置同源）
- 架构参考：KOP-XIAO / Orz-3 / 墨鱼
