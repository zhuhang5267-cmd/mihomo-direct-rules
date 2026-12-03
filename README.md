# Mihomo Direct Rules

A small Mihomo `classical` rule-provider list for domains that should connect directly (`DIRECT`).

## Rules

- `rules/direct.yaml` — exact/custom direct-match rules.

## Format

`rules/direct.yaml` is a Mihomo YAML rule-provider file:

```yaml
payload:
  - 'DOMAIN,example.com'
```

Keep each rule as a payload entry without the final policy; the Mihomo config binds this provider to `DIRECT` using a `RULE-SET` rule.

## Updating

Edit `rules/direct.yaml` and commit/push the change. Mihomo fetches the raw file according to the provider's configured interval; it can also be refreshed manually from the Mihomo rule-provider controls.

This repository is public so Mihomo can fetch the raw file without credentials. Do not put secrets, tokens, private URLs, or personal data here.
