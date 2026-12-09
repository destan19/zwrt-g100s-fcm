# 终端品牌与系统识别

当前暂时关闭识别入口：`src/fwx_client_identity.h` 中的 `CLIENT_IDENTITY_ENABLED` 为 `0`，不触发品牌、系统识别及其额外 DPI 路径。代码、终端字段和 proc 输出保留，后续继续开发时可将该宏改为 `1` 并重新编译模块。以下说明描述启用后的行为。

`fwx` 在网关和旁路模式下，被动识别 LAN 终端上行流量中的品牌与系统。识别从内核终端记录创建时开始，持续 180 秒；它不是 Wi-Fi 关联时间。品牌、系统分别首次命中后固定，两者都已识别时停止额外识别。到期后未知结果不再补充；IP 变化、普通流量或活跃状态变化不会重新计时。终端记录过期删除后重新创建、模块重新加载均重新开始，不持久化结果。

实现文件为 `src/fwx_client_identity.c/.h`，终端结构通过 `struct client_identity identity` 保存补充属性，规则表为 `client_brand_rules`，内部相关命名不使用 `fwx` 前缀。

## 品牌规则

静态规则位于 `src/fwx_client_identity.c` 的 `client_brand_rules`，格式为：

```c
{ "Apple", CLIENT_IDENTITY_MATCH_UA, "iPhone" },
```

每个品牌只能有一条规则，且只有一个匹配类型和一个非空特征字符串。修改后需要重新编译模块，不新增 UCI、ubus 或字符设备配置接口。初始规则只使用 UA，覆盖 Apple、Honor、Huawei、Redmi、Xiaomi、OnePlus、Realme、OPPO、iQOO、Vivo、Samsung、Google 的部分明确标识，不保证所有机型或 App 均携带这些标识。例如 Apple 的初始规则只匹配 `iPhone`，Google 规则匹配 `Pixel `，不会根据 `AppleWebKit` 或 Google 浏览器名称推断品牌。子品牌规则排在集团品牌前；同包匹配多条时第一条生效，之后不覆盖。

| 类型 | 数据来源 | 匹配方式 |
| --- | --- | --- |
| `CLIENT_IDENTITY_MATCH_UA` | 明文 HTTP User-Agent | 大小写敏感的字符串包含 |
| `CLIENT_IDENTITY_MATCH_URI` | 明文 HTTP 请求目标 | 大小写敏感的字符串包含，保留原始查询参数，不做 URL 解码，不含方法、HTTP 版本和请求正文 |
| `CLIENT_IDENTITY_MATCH_HOST` | HTTP Host 或 TLS ClientHello SNI | 完整域名匹配，大小写不敏感；HTTP Host 去除数字端口，域名去除末尾的点；规则填写不带端口和末尾点的域名 |

例如可将某品牌的唯一规则替换为以下一种形式；占位内容需要用实机样本替换，不应直接启用：

```c
{ "Example", CLIENT_IDENTITY_MATCH_URI, "/vendor-specific/check" },
/* Or: { "Example", CLIENT_IDENTITY_MATCH_HOST, "device.example.invalid" }, */
```

不读取 DNS 查询域名。UA、URI、Host 都是可由软件构造的信息，首次命中和上线窗口仅限制识别时机，不能保证判断准确。公共服务域名、跨品牌 App 标识不宜作为品牌特征。

## 系统与型号

系统仅根据明文 HTTP UA 中硬编码的特征识别，输出 `android`、`ios`、`windows`、`macos`、`chromeos`、`linux`。iPhone/iPad/iPod 优先于 Mac 标识，Android、ChromeOS 优先于 Linux；Windows Phone 优先于其兼容性标识。系统与品牌独立，不由品牌或域名推断系统，也不解析系统版本。

`model` 仅预留 64 字节字段，初始化为空，不包含型号解析、规则或代号映射，留待后续抓包分析后实现。

## 读取结果

```sh
cat /proc/net/af_client_identity
```

文件权限为 `0440`，首行为字段名，每个终端一行，以制表符分隔：

```text
mac	brand	model	os	brand_source	window_remaining
```

品牌、系统未知时输出 `unknown`；型号为空，因此相邻制表符表示空字段。`brand_source` 为 `ua`、`uri`、`http_host`、`tls_sni` 或 `none`。`window_remaining` 是向上取整的窗口剩余秒数，到期为 0，即使已识别完成也显示窗口本身剩余时间。输出不包含原始 UA、URI 或访问域名。

现有 `/proc/net/af_client` 格式不变。本次不接入 fwxd、LuCI 或云上报，不同步修改 `fwx-pro`。

## 解析范围与人工检查

识别复用 HTTP/TLS DPI，每包最多解析一次；设备识别只处理每条连接前 64 包中的 TCP 请求，单包 DPI 载荷最多 4096 字节。应用已识别、审计关闭或记录白名单不影响窗口内的设备识别。没有连接计数扩展时，网关模式沿用原行为跳过 DPI。

HTTP 仅解析有完整请求行的 HTTP/1.0、HTTP/1.1 报文及其中完整的头部行，支持 GET、POST、HEAD、PUT、DELETE、OPTIONS、PATCH、CONNECT、TRACE。不扫描正文补找字段。HTTP 原有 URL 字段仍包含版本尾部，设备 URI 使用独立切片。

TLS 仅解析当前报文中完整且长度有效的 ClientHello 记录和 SNI 扩展；不跨 TCP 报文或 TLS 记录重组。HTTPS UA、URI、HTTP/2、QUIC 和 ECH 隐藏的真实域名不可读取。不支持的分片、IPv6 扩展头或不可见字段不识别；不主动关闭加速，因此绕过 Hook 的流量也不会被识别。解析失败只跳过 DPI，不主动改变转发结果。

开发阶段仅做语法及静态检查，人工接入重点检查：

- UA、URI、HTTP Host、TLS SNI 各自匹配；DNS、响应正文和通用浏览器名称不误触发。
- 品牌首次命中后不覆盖，系统可独立补充，型号保持为空。
- 180 秒边界、持续流量、IP 变化和记录删除重建行为。
- 应用已经识别、审计关闭及记录白名单时仍可识别。
- 超长、不完整、畸形和非线性报文，以及并发读取结果和终端记录删除重建。
- 既有终端列表、应用过滤、统计和模块卸载行为。
