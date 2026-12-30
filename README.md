# 精选 App 去广告合集（Quantumult X 独立版）

这是与 Loon 版分开的 QX 配置片段和本地脚本包。本次只读取 Loon 源文件生成新文件，没有改写或发布 Loon 版。

## 文件

- `精选App去广告合集-QuantumultX.conf`：QX 配置片段，含 `32` 个 App 分组、`[filter_local]`、`[rewrite_local]`、`[mitm]`。
- `Scripts/`：QX 本地脚本副本及 mock JSON 响应脚本；共 76 个 JS 文件。
- `参数开关清单.csv`：逐项列出 349 个 Loon switch 及 QX 全开值。
- `SOURCES.md`：上游 JS 文件与来源 URL 对照。
- `精选App去广告合集-QuantumultX.zip`：上述文件的便携包。

## 所有开关默认打开

源配置中的 **349 个布尔开关**均在 QX 版本中设为 `true`，包括源 Loon 默认关闭的项目。QX 没有 Loon 的 `[Argument]` 面板，所以参数化 App 的本地脚本副本会在启动时注入对应 App 的全 `true` 参数对象；QX 规则本身也没有设置为禁用。此版本不是 QX 内逐项可切换的开关面板。

## 安装

1. 解压 ZIP，将 `Scripts/` 中全部 `.js` 文件复制到 `On My iPhone → Quantumult X → Scripts`（或 iCloud Drive 下的 Quantumult X/Scripts）。
2. 把 `.conf` 中的 `[filter_local]`、`[rewrite_local]`、`[mitm]` 段合并到你现有的 QX 配置中；不要用这个片段替换整份配置，因为它不含你的代理节点和全局路由。
3. 按 QX 提示启用 MITM，并安装/信任证书。

## 兼容性边界

- Loon `REJECT-NO-DROP` 没有完全等价的 QX 动作，转换为 QX `reject`。
- 原配置的 46 个 JSON mock 响应已用 QX `script-echo-response` 本地脚本生成，保留原 JSON、HTTP 状态码和 `Content-Type`。
- Loon 的 `binary-body-mode=true` 在 QX 没有直接对应选项；相关脚本请求已转换为 QX body 脚本入口，需要设备上重点验证。源配置共有 8 条此类标注。
- 88 条复合 `AND` 过滤规则保留原条件表达式并转换最终拦截策略；官方样例未列出这类复合条件，建议在 QX 中检查解析结果。
- JS 为本次生成时的本地快照，不会随上游自动更新。没有在设备上逐个启动 32 个 App 做运行时效果测试。

## 来源与语法依据

上游作者、原插件和频道来源见原 Loon 项目 README：<https://github.com/jimmyfine/loon-selected-app-adblock>；本包中每个 JS 的直接地址见 `SOURCES.md`。

- [Quantumult X 官方配置样例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)
- [Quantumult X 官方 Rewrite 示例](https://github.com/crossutility/Quantumult-X/blob/master/rewrite.md)
- [QX 官方 script-echo-response 样例](https://github.com/crossutility/Quantumult-X/blob/master/sample-echo-response.js)
