# 拾遗 · GOODBYEADS 补充规则集

> 本仓库是 [GOODBYEADS](https://github.com/8680/GOODBYEADS) 的**补充集**，不是替代品。
> 只收录上游没有的条目：上游负责广度，本仓库负责差异与误杀修复。

[English](README.en.md) · [模块主页](https://github.com/liuzq2002/Adguard-Home-For-Magisk-Mod)

---

## 和上游的关系

| | GOODBYEADS | 本仓库 |
|---|---|---|
| 定位 | 全量拦截基础 | 补充差异 |
| 内容 | 12 万+ 域名 | 拦截 1083 + 放行 119 |
| 更新 | 上游维护 | 按误杀反馈与应用适配 |
| 用法 | **必须保持启用** | 叠加在上游之上 |

**重要：请保留 GOODBYEADS 启用。** 本仓库只包含"上游拦不到的"和"上游误杀的"，单独使用无法覆盖常见广告域名。

---

## 文件

| 文件 | 作用 | 条数 |
|---|---|---|
| `shiyi-block.txt` | 拦截规则（`\|\|` 开头） | 1083 |
| `shiyi-allow.txt` | 放行规则（`@@` 开头） | 119 |

均为 **AdGuard / ABP 语法**。

### 收录原则

1. **只补差**：与上游完全相同的条目一律剔除，避免重复加载
2. **强制拦截**：拦截规则统一带 `$important`
3. **误杀优先**：有真实误杀证据的域名，优先放行
4. **注释明确**：每条规则上方注明「拦截规则」或「放行规则」

---

## 直达链接

**拦截规则**

| 类型 | 地址 |
|---|---|
| 标准 | `https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |
| 加速（ghfast） | `https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |
| 备用（gh-proxy） | `https://gh-proxy.com/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |

**放行规则**

| 类型 | 地址 |
|---|---|
| 标准 | `https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |
| 加速（ghfast） | `https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |
| 备用（gh-proxy） | `https://gh-proxy.com/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |

---

## 使用

在 AdGuard Home 里**同时**保留上游与本仓库：

```yaml
filters:
  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/8680/GOODBYEADS/master/data/rules/dns.txt
    name: GOODBYEADS              # 基础，必须启用

  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt
    name: 拾遗-拦截     # 本仓库

whitelist_filters:
  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/8680/GOODBYEADS/master/data/rules/allow.txt
    name: GOODBYEADS 放行

  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt
    name: 拾遗-放行     # 本仓库
```

> 国内直连 `raw.githubusercontent.com` 不稳定，可加 `ghfast.top/` 前缀。

---

## 规则约定

**拦截**

```text
||ads.example.com^$important
```

**放行**

```text
@@||example.com^$important
```

`@@` 不带 `$important` 时，无法覆盖带 `$important` 的拦截规则。

---

## 优先级约定

**放行优先。** 同一域名或父域同时命中拦截与放行时，以 `allow` 为准：

- 放行规则统一带 `$important`，可以压过带 `$important` 的拦截
- 需要"父域放行、子域仍拦"时，用 `$denyallow` 挖洞，两者同时生效：
  `@@||m.sm.cn^$important,denyallow=dns.m.sm.cn` + `||dns.m.sm.cn^$important`
- 若不用 `denyallow`，父域放行会整片压过子域拦截，此时应删除无效的拦截规则

---

## 误杀怎么自救

```text
@@||example.com^$important
```

更精确：

```text
@@||example.com/path/*$important
```

也可以在 AdGuard Home 的查询日志里找到被拦域名，直接加进「自定义过滤规则」。

---

## 更新策略

- 上游规则更新后，本仓库重新做一次差集
- 建议按日期发布（`rules-YYYYMMDD.txt`），也可直接用 `main`
- 客户端可手动检查，或交给 CI 每日拉取上游并 diff

---

## 已知限制

- 只覆盖域名层，无法处理同域名下发的内容广告
- 含通配符 `*` 的规则无法与上游精确去重
- 上游若停更，本仓库也会逐步失效（补充集依赖基础集）