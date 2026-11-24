# Cohub App 开发接入

官方文档：[App 开发](https://cohub.live/zh/docs/developers/apps) · [SDK](https://cohub.live/zh/docs/developers/sdk) · [Apps 发布](https://cohub.live/zh/docs/create/apps)
源码查证（只读 Space `cf327f11-5065-4f3a-bfe5-cdb0a70f3377`）：`docs/product/zh/developers/apps.md`、`sdk.md`、`packages/sdk/src/`、`cohub-apps/`。

## 承载形态

- **file App**：独立 HTML（`--file`）
- **directory App**：含 `index.html` 的前端构建目录（`--dir`）
- **port App**：Cohub Sandbox 暴露端口的在线服务（非本机 localhost）

## 结构化访客授权（SDK）

通过用户操作触发 `client.auth.authorize({ target, scopes, reason, fallback })`：
- `target`：`{ kind: "account" }`、`{ kind: "space", spaceId }` 或 `{ kind: "pick-space" }`
- `fallback`：固定目标用 `"none"`，允许回退用 `"allow"`
- 检查 `consent.status === "granted"` 后，后续操作必须使用实际返回的 `consent.target.spaceId`。
- `generation.create` 与账号级 scopes 走访客授权，不能放进发布时的 `appScopes`；生成还需 `taskrun.view` 读取结果。

## App Actions

- 目录结构：directory App 内 `.cohub/actions/<action>.ts|js|sh`，前端调用 `client.app.actions.run({ action, input })`，通过返回的 Task Run 查结果。
- Action 在 App home Space Sandbox 以 **App owner** 身份运行（平台成本归 owner，与访客余额/App credits 分离）。
- `.cohub/` 会打进可下载发布产物，**勿放密钥**；私有逻辑留在 home Space 由薄 Action 调用。Action 不可嵌套调用另一个 Action；TS 走 Node 原生类型剥离。

## 商业化与 402 计费码

- 访客购买商品由用户动作触发 `client.app.commerce.purchase({ productKey })`，返回后查 `getCheckoutState()` / `getOrder()` 确认权益。
- CLI / API 402 错误按实际字段区分（`--json` 时响应体在 stderr）：
  - `billing_credit_limit_exceeded`：余额不足
  - `feature_not_entitled`：缺少套餐/功能权益
  - `billing.status === "allowed_with_debt"`：已放行但有欠费提醒（非失败）
  - `status: "insufficient"`：访客缺少该 App 的 Space credits（区别于平台余额）
