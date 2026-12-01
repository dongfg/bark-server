# Bark Worker

本仓库归档了 Cloudflare Worker `bark` 的 D1 版本，源码来自 [cwxiaos/bark-worker](https://github.com/cwxiaos/bark-worker/)。归档时线上部署版本为 `08e0d694-0a65-4fa0-a8b0-861c498905e8`。原有自定义域名和 D1 绑定记录在 `wrangler.jsonc`，D1 数据未随源码归档。 [上游中文文档](https://github.com/cwxiaos/bark-worker/blob/master/README.zh.md)

## 从零部署

### 1. 登录 Cloudflare 并创建 D1

准备 Cloudflare 账号和带 npm 的 Node.js。在仓库根目录运行以下命令。已有 Wrangler 登录会话时可跳过 `login`。

```sh
npx wrangler login
npx wrangler whoami
npx wrangler d1 create bark-db
```

在 `wrangler.jsonc` 中用新库的信息替换现有的 `d1_databases`。绑定名必须是 `database`，代码通过 `env.database` 访问它。 [Cloudflare D1 文档](https://developers.cloudflare.com/d1/get-started/)

```json
"d1_databases": [
  {
    "binding": "database",
    "database_name": "bark-db",
    "database_id": "<创建命令返回的 UUID>"
  }
]
```

Worker 在处理请求时会尝试建表。如果要在开放访问前完成初始化，可用下面的 SQL 预建三张表。新库为空，Bark 客户端需要向新地址注册设备。

```sh
npx wrangler d1 execute bark-db --remote --command 'CREATE TABLE IF NOT EXISTS `devices` (`id` INTEGER PRIMARY KEY, `key` VARCHAR(255) NOT NULL, `token` VARCHAR(255) NOT NULL, UNIQUE (`key`)); CREATE TABLE IF NOT EXISTS `authorization` (`id` INTEGER PRIMARY KEY, `token` VARCHAR(255) NOT NULL, `time` VARCHAR(255) NOT NULL); CREATE TABLE IF NOT EXISTS `sessions` (`id` VARCHAR(64) PRIMARY KEY, `device_key` VARCHAR(255), `initialized` INTEGER DEFAULT 0, `created_at` INTEGER NOT NULL, `last_seen` INTEGER NOT NULL);'
```

### 2. 选择访问地址

在 `wrangler.jsonc` 中给 `name` 取一个账号内尚未使用的名字，以免覆盖现有 Worker。直接使用 `workers.dev` 时，保留 `"workers_dev": true` 并删除归档配置里的 `routes`。如果要使用自定义域名，把 `routes` 替换为类似下面的配置，填写同一 Cloudflare 账号下的域名。 [Cloudflare 自定义域名文档](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)

```json
"routes": [
  { "pattern": "bark.example.com", "custom_domain": true }
]
```

### 3. 配置环境变量

下面是当前归档源码实际读取的环境变量。普通变量放在 `wrangler.jsonc` 的顶层 `vars` 中，`BASIC_AUTH` 用 Cloudflare Secret。 [Cloudflare Secrets 文档](https://developers.cloudflare.com/workers/configuration/secrets/)

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `ALLOW_NEW_DEVICE` | `true` | 允许新设备注册。空库首次注册时保持开启，注册完成后可设为 `false`。 |
| `ALLOW_QUERY_NUMS` | `true` | 在 `/info` 中查询并返回设备数量。设为 `false` 后跳过数量查询。 |
| `ROOT_PATH` | `/` | Bark 服务路径前缀，例如 `/bark/`。客户端的服务器地址也要包含该前缀。 |
| `BASIC_AUTH` | 未设置 | 值为明文 `用户名:密码`，客户端用 HTTP Basic 认证发送。保护 `/info`、MCP 和推送路径。`/register`、`/ping` 和 `/healthz` 可直接访问。 |

普通变量示例。布尔开关用 JSON 布尔值，字符串 `"false"` 也会被源码识别为关闭。

```json
"vars": {
  "ALLOW_NEW_DEVICE": true,
  "ALLOW_QUERY_NUMS": false,
  "ROOT_PATH": "/"
}
```

APNs 签名使用 `src/worker.js` 内嵌的 `TOKEN_KEY`、`TEAM_ID` 和 `AUTH_KEY_ID`，推送主题是 `me.fin.bark`。使用这份归档部署时，Wrangler 无需额外注入 APNs 环境变量。推送测试依赖这组签名凭据仍然有效。

### 4. 部署并验证

```sh
npx wrangler deploy --dry-run
npx wrangler deploy
```

如果希望首次上线时就启用 Basic Auth，把 `BASIC_AUTH=用户名:密码` 写入本地的 `.env.production`，然后将正式部署命令改为 `npx wrangler deploy --secrets-file .env.production`。`.env.production` 已被 Git 忽略。对已部署的 Worker，也可以使用 `npx wrangler secret put BASIC_AUTH` 交互设置。

把下面的地址换成实际部署地址。如果配置了路径前缀，例如 `/bark/`，测试路径也要改为 `/bark/ping` 等。

```sh
curl https://bark.example.com/ping
curl https://bark.example.com/healthz
curl https://bark.example.com/info
```

`/ping` 应返回含 `pong` 的 JSON，`/healthz` 应返回 `ok`。启用 `BASIC_AUTH` 后，用 `curl -u 用户名 https://bark.example.com/info` 并按提示输入密码。空库开启 `ALLOW_QUERY_NUMS` 时，`/info` 应返回 `devices: 0`。最后在 Bark App 添加这个服务器，完成设备注册并从 App 发送测试推送，验证 D1 和 APNs 链路。

## MQTT 转发（可选）

收到有效设备的 Bark 推送后，Worker 会在后台通过 EMQX Cloud 的 HTTPS 发布 API 转发，APNs 仍按原流程发送。普通推送和 MCP 推送都适用。删除通知和清理后没有正文的消息会跳过。转发失败最多写 Worker 日志，无重试。 [EMQX 发布 API](https://docs.emqx.com/zh/cloud/latest/api/publish_v5.html)

| 环境变量 | 配置 |
| --- | --- |
| `EMQX_PUBLISH_URL` | 完整 HTTPS 发布地址，例如 `https://<EMQX API 主机>/api/v5/publish`。以 EMQX 控制台给出的部署 API 地址为准，末尾追加 `/publish`。 |
| `MQTT_TOPIC` | 设备订阅的确切 Topic，大小写必须一致，不能包含 `+` 或 `#`。 |
| `EMQX_APP_ID` | EMQX 部署 API 的 App ID。 |
| `EMQX_APP_SECRET` | 对应的 App Secret。 |

四项都设置才启用转发。地址和 Topic 可放进 `wrangler.jsonc` 的 `vars`。在 EMQX 控制台创建有消息发布权限的部署 API 凭据，并用 Wrangler Secret 保存，两条命令都交互输入对应值。首次部署也可以按上面的 `--secrets-file` 方式提供凭据。

```sh
npx wrangler secret put EMQX_APP_ID
npx wrangler secret put EMQX_APP_SECRET
```

发送格式为 UTF-8 纯文本，第一行是 `v1`，第二行是标题，第三行起是正文。标题取 Bark 的 `title`，空标题使用 `Bark`。正文先放 `subtitle`，再用 LF 接上 `body`；`body` 为空时使用原始 `markdown` 文本。转发会规范化换行并清理控制字符，标题和正文分别按完整 UTF-8 字符截到 80 和 480 字节，整条最多 564 字节。

设备使用 MQTT 3.1.1，以 QoS 1 订阅上述 Topic。Worker 以 QoS 1 发布并关闭 Retain。QoS 1 可能重复投递，设备离线期间能否收到消息取决于 MQTT 会话是否持久化。若设备重连使用干净会话，离线期间的通知不会补发。

## 来源与许可证

`src/worker.js` 基于上游 [cwxiaos/bark-worker 的 main.js](https://github.com/cwxiaos/bark-worker/blob/master/main.js)。本项目按 GNU General Public License v3.0 发布，完整条款见 [LICENSE](LICENSE)。

本仓库于 2026-12-01 修改了 Worker，加入通过 EMQX HTTP API 异步转发 Bark 通知的功能。
