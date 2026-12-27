# egern-115-direct

115 网盘 / 115 秒传直连规则集，用于 Egern / Surge。

## 规则集地址

```
https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-115-direct@main/direct.list
```

备用：

```
https://raw.githubusercontent.com/deli99886-glitch/egern-115-direct/main/direct.list
```

## 用法（Egern）

```yaml
rule_set:
  - name: 115_direct
    url: https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-115-direct@main/direct.list
    policy: DIRECT
```

条目不含策略列，策略在引用处指定。

## 覆盖范围

115.com / 115cdn.* / 115cloud.* / 115img / 115meta / 115vod / 116cd.* / anxia.com / sq.cc，另加 115 秒传用到的阿里云 OSS 上传域名 `fhnfile.oss-cn-shenzhen.aliyuncs.com`。共 15 条，AliDNS DoH 全部可解析。

来源：外站抄的 14 条 + blackmatrix7/ios_rule_script `115` 表的 OSS 域名。
