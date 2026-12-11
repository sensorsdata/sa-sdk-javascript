# Auth Token 插件

该插件为 Web SDK 的常规单条上报请求，在默认 `server_url` 上添加 `auth_token` 查询参数。每次发送时根据当前客户端时间计算 token，支持 AJAX、Beacon、Image 发送方式，以及字符串或数组形式的默认 `server_url`。

## 使用方式

```javascript
import sensors from './dist/web/sensorsdata.es6.js';
import authToken from './dist/web/plugin/auth-token/index.es6.js';

sensors.use(authToken);
sensors.init({
  server_url: 'https://example.com/sa?project=default'
});
```

插件会保留 `server_url` 中已有的查询参数；若原 URL 已含 `auth_token`，会在每次发送前替换为当前时间片的值。

## ⚠️ 注意

- 本插件只处理使用默认 `server_url` 的常规单条上报请求。
- 请求级 `$option.server_url` 和 `custom-events-sender`、`batch-sender`、IndexedDB、`debug-sender` 等独立发送路径不由本插件处理。
- `custom-events-sender` 的自定义 URL 不保证带 token；但它也使用共享的 `AjaxSend`，所以 403 会按 `sendSuccess` 终态处理。这是共享 `AjaxSend.prototype.start` 改写的副作用。
- JS Bridge 将事件交给原生 SDK 发送时，由原生 SDK 负责上报请求中的 `auth_token`。
- `AjaxSend` 请求返回 403 时，本插件将其按 `sendSuccess` 终态处理，不触发 `sendFail`。
