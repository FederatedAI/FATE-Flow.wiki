### Serving 地址获取逻辑

优先级从高到低依次为：

1. 请求时的 `servings` 参数

2. `conf/service_conf.yaml` 配置了 `use_registry` 时，从相应的数据库拿

3. `conf/service_conf.yaml` 里的 `servings` 字段