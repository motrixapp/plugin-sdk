# 原生 HLS 解析器结果

[English](hls-resolvers.md) | 简体中文

此契约与 [Motrix #2583](https://github.com/agalwood/Motrix/issues/2583) 一同提出，
需要对应的宿主实现。Motrix 2.5.1 及更早版本会忽略 HLS 结果；仅安装 SDK 类型不会
增加宿主支持。分发前，将 `engines.motrix` 最低版本设为包含此实现的首个版本。
Desktop 和 Server 使用进程生命周期的 media coordinator，browser bridge 或
remote Extension 关闭时仍可用。显式 yt-dlp 质量、手动提取和 per-task proxy
选择保留原有提取路径；自动 HLS 交接只接受一个 URL。

## 注册解析器

声明 `site-resolver` 分类、必需权限 `http`，以及名称严格为 `<pluginId>.resolve`
的 public command。参数为 `{ url: string, cookies?: string }`。宿主先尝试 builtin，
再按插件 id 尝试符合条件且已启用的插件。不支持的 URL 返回 `null`。

```ts
import { commands, http, type HlsResolverResult } from 'motrix:plugin-api'

commands.register<{ url: string; cookies?: string }, HlsResolverResult | null>(
  'example.hls.resolve',
  async ({ url }) => {
    const response = await http.request({ url, responseType: 'json' })
    const wrapper = response.body as { playlist: string; baseUrl: string }
    return {
      kind: 'hls',
      playlist: wrapper.playlist,
      baseUrl: wrapper.baseUrl,
      container: 'mp4',
    }
  }
)
```

示例使用合成 JSON 包装。实际解析器应验证并解码来源特定的包装，不下载分片。
在 `contributes.commands` 声明 public command，其 `argsSchema` 接受 `url` 和可选
`cookies`。`hostPermissions` 必须覆盖页面、清单 base URL、所有分片、初始化分片
及 AES-128 密钥 URL。插件结果不能覆盖此策略。

## 结果字段

| 字段 | 含义 |
| --- | --- |
| `kind` | 固定为 `"hls"`。 |
| `playlist` | 已解码 media playlist，以 `#EXTM3U` 开始，包含 `#EXT-X-ENDLIST`；最多 5 Mi 字符。 |
| `baseUrl` | 解析相对引用的绝对 HTTP(S) URL；宿主不请求它。 |
| `audio` | 可选独立音频 `{ playlist, baseUrl }`，遵循相同规则。 |
| `headers` | 分片和初始化分片的显式请求头。 |
| `keyHeaders` | AES-128 密钥请求头，默认使用 `headers`。 |
| `expiresAt` | 可选正整数 Unix 毫秒时间；过期后拒绝新请求、重试和 Resume。 |
| `container` | `mp4`（默认）、`mkv` 或 `ts`。 |
| `title` | 输出文件名提示，由宿主清理并检查重名。 |

两个清单都必须为完整 VOD media playlist。插件应先解析 master 并选择 rendition。
拒绝直播及不支持的加密。标准 HLS byte range 和 AES-128 密钥由原生 parser 和
downloader 处理。无效或越权结果在创建任务前报错。

验证请求头名称和值，每个 map 最多 64 项。宿主移除连接/代理相关头、`Host`、
`Content-Length` 和 `Range`；清单 byte range 提供 Range。显式 Cookie 和
Authorization 仅在插件 host policy 范围内使用，请缩小权限范围。传给解析器的
浏览器 cookies 不会自动转发给媒体或密钥 URL。

拒绝插件解析的分片和密钥重定向；应提供最终 URL，防止引擎绕过逐跳权限检查。
分片要求引擎报告 `HttpRedirectPolicyV1`；旧版系统引擎在提交前失败。
过期检查发生在请求前，已接受请求可在过期后完成。不自动刷新凭证。来源授权失败
在有限重试后成为原生任务错误；需要重新解析和提交来源以获得新输入。

## 生命周期与恢复

Motrix 创建一个原生 HLS parent task。coordinator 管理下载、进度、速度、队列、
有限重试、解密和 FFmpeg 完成处理。Pause 冻结调度并暂停引擎传输；Resume 在同一
运行中的宿主内继续下载。

解码清单和逐文件进度保存在宿主媒体 metadata 中。请求头、密钥和权限上下文不是
可持久重放的配方。与现有媒体任务一致，重启后未完成任务转为 Error，不自动恢复
或重放凭证；需要重新解析和提交页面。已完成输出仍可使用。此契约不修改
`beforeCreate.update()`，也不允许插件调用 extension 专用的 `download/submit`。
