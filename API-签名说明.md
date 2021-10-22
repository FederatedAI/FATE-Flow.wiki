Flow HTTP API 在 1.7.0 新增了签名鉴权，如果在配置文件里设置了 `http_app_key` 和 `http_secret_key`，则所有发送到 Flow 的请求都需要增加以下 header

`TIMESTAMP`：Unix timestamp，单位毫秒，如 `1634890066095` 表示 `2021-10-22 16:07:46 GMT+0800`，注意该时间与服务器当前时间的差距不能超过 60 秒

`NONCE`：随机字符串，可以使用 UUID，如 `782d733e-330f-11ec-8be9-a0369fa972af`

`APP_KEY`：需与 Flow 配置文件中的 `http_app_key` 一致

`SIGNATURE`：基于 Flow 配置文件中的 `http_secret_key` 和请求参数生成的签名，生成方法如下