# 来源与说明

本配置由既有个人 V6 配置整理而来，包含社区规则的引用、筛选和改写。以下列出可追溯的主要来源，不宣称全部内容原创，也不为第三方内容重新授予统一许可证。第三方内容的许可和使用条件以相应仓库说明为准；本包未附加覆盖整个合集的 MIT/其他许可证。

## 分流与配置参考

- [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)：33 个 Shadowrocket 远程分流规则集。文件中保留原始引用地址，不打包复制这些远程列表。
- [iab0x00 / ProxyRules](https://github.com/iab0x00/ProxyRules)：远程 AI 规则 `Rule/AI.txt`。
- [Johnshall / Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever)：早期基础分流配置的参考来源。
- [LOWERTOP / Shadowrocket](https://github.com/LOWERTOP/Shadowrocket)：配置功能和导入方式的社区文档；非 Shadowrocket 官方项目。

## 广告接口与改写参考

- [ddgksf2013 / Rewrite / AdBlock](https://github.com/ddgksf2013/Rewrite/tree/master/AdBlock)：此前核对过的菜鸟、高德、Reddit 等广告接口规则。
- [ddgksf2013 / Scripts](https://github.com/ddgksf2013/Scripts)：此前菜鸟、高德、Reddit 等响应处理参考。
- 既有 V6 的部分其他广告规则来自早期导入的精简模块与规则合集，现有来源记录未保留每条规则的原始公开仓库与精确提交号。本次保留其行为，未将来源不完整的部分重新标为原创。
- 本次四条高优先级域名规则依据脱敏代理日志排查整理；不随公开包分发日志、截图、设备信息或账号信息。

`[Body Rewrite]` 使用内联 jq 表达式；本配置没有 `[Script]` 段，也不引用上述来源中的远程 JavaScript。上游原规则与当前收窄后的表达式可能不同。

## 维护状态

2026-11-30 查询时，blackmatrix7 仓库显示已于 2026-11-28 归档；本次 33 个对应文件链接仍可读取。归档不等于链接立即失效，但不应承诺其会持续更新。若未来更换来源，应检查规则格式和覆盖范围后再发布新版本。
