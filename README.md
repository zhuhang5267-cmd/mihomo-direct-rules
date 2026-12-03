# Mihomo 自定义规则

这是一个供 Mihomo 使用的自定义规则集，用于集中维护需要直连、走 AI 专用或走国内直连的域名规则。

## 规则文件

- `rules/direct.yaml`：直连规则，绑定到 `DIRECT`。
- `rules/ai.yaml`：AI 相关规则，绑定到 `AI 专用`。
- `rules/domestic.yaml`：国内直连规则，绑定到 `国内直连`。

## 文件格式

这些文件都是 Mihomo YAML 规则集文件。例如：

```yaml
payload:
  - 'DOMAIN,example.com'
  - 'DOMAIN-SUFFIX,example.org'
  - 'DOMAIN-KEYWORD,example'
```

规则文件只保存匹配条件，不写最终出口策略；由 Box/Mihomo 配置中的 `RULE-SET` 规则绑定对应策略组。

## 如何更新

修改对应的 YAML 文件后，提交并推送到 GitHub。Box/Mihomo 会按照 `config.yaml` 中配置的更新间隔获取 GitHub Raw 文件；也可以在面板的规则集页面手动更新。

本仓库为公开仓库，Mihomo 无需认证即可读取 Raw 文件。请勿在此提交密码、访问令牌、私有链接或个人数据。
