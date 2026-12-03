# Mihomo 直连规则

这是一个供 Mihomo 使用的自定义规则集，用于集中维护需要直连（`DIRECT`）的域名。

## 规则文件

- `rules/direct.yaml`：自定义直连规则清单。

## 文件格式

`rules/direct.yaml` 是 Mihomo YAML 规则集文件，示例：

```yaml
payload:
  - 'DOMAIN,example.com'
```

每条规则只写匹配条件，不在清单中附加出口策略；由 Mihomo 配置中的 `RULE-SET` 规则将该规则集指定为 `DIRECT`。

## 如何更新

编辑 `rules/direct.yaml`，提交并推送到 GitHub。Mihomo 会按照配置的更新间隔获取 Raw 文件；也可以在 Mihomo 的规则集管理界面手动更新。

本仓库为公开仓库，Mihomo 无需认证即可读取 Raw 文件。请勿在此提交密码、访问令牌、私有链接或个人数据。
