# Maren 分流规则（优化分类版）

由 v17 配置的 14 个远程规则源合并、分类、去重、格式统一而来。

## 数据

| 项目 | 数值 |
|---|---|
| 原始规则 | ~223,000 条（AdRules 广告源为主） |
| 精简后 | 2,749 条（降 98.8%） |
| 文件大小 | 103 KB |
| 更新 | 2026-12-09 |

## 分层（从上到下，命中即停）

1. **白名单修正** direct — 防误杀，最高优先
2. **广告拦截** reject — AWAvenue 精华 996 条
3. **即时通讯** X / Telegram / 微信直连
4. **AI / Google** Gemini / Google Voice / Google日本 / AI
5. **流媒体** Spotify / 国际媒体 / 哔哩哔哩
6. **通用海外兜底** 全球加速

国内直连由配置内 `geoip, cn, direct` 兜底（原 ASN.China 源用 QX 不支持的 IP-ASN 格式，已去除）。

## 订阅方式

在 Quantumult X 的 `[filter_remote]` 中加入：

```
https://raw.githubusercontent.com/zhaihupo/QuantumultX/master/maren/rules.conf, tag=Maren规则, force-policy=direct, update-interval=86400, opt-parser=true, enabled=true
```

**重要**：每条规则自带策略列（direct/reject/X/Telegram/Gemini/Google日本/AI/Spotify/国际媒体/哔哩哔哩/全球加速），这些策略组需在你的 `[policy]` 中存在。`force-policy=direct` 只是兜底默认值，规则内的策略列优先。

## 注意

- 策略组名称必须与你的配置一致（`Google日本`、`AI`、`全球加速` 等）
- 节点订阅、MITM 证书等敏感信息不在此文件中，请继续保留在你的本地配置里
