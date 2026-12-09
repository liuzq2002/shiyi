# Shiyi · GOODBYEADS Supplement Rules

> This repository is a **supplement** to [GOODBYEADS](https://github.com/8680/GOODBYEADS), not a replacement.
> It only carries what upstream misses: upstream provides breadth, this repo provides the delta and false-positive fixes.

[中文](README.md)

---

## Relationship to upstream

| | GOODBYEADS | This repo |
|---|---|---|
| Role | Full baseline | Delta supplement |
| Size | 120k+ domains | 1083 block + 119 allow |
| Updates | Maintained upstream | Driven by false-positive reports |
| Usage | **Must stay enabled** | Stacked on top |

**Keep GOODBYEADS enabled.** This repo alone will not cover common ad domains.

---

## Files

| File | Purpose | Count |
|---|---|---|
| `shiyi-block.txt` | Block rules (`\|\|` prefix) | 1083 |
| `shiyi-allow.txt` | Allow rules (`@@` prefix) | 119 |

AdGuard / ABP syntax.

### Inclusion rules

1. **Delta only** — entries identical to upstream are removed
2. **Forced blocking** — block rules carry `$important`
3. **False positives first** — domains with confirmed breakage are allowed
4. **Explicit comments** — each comment states block or allow

---

## Direct links

**Block rules**

| Type | URL |
|---|---|
| Direct | `https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |
| Accelerated (ghfast) | `https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |
| Fallback (gh-proxy) | `https://gh-proxy.com/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt` |

**Allow rules**

| Type | URL |
|---|---|
| Direct | `https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |
| Accelerated (ghfast) | `https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |
| Fallback (gh-proxy) | `https://gh-proxy.com/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt` |

---

## Usage

```yaml
filters:
  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/8680/GOODBYEADS/master/data/rules/dns.txt
    name: GOODBYEADS            # baseline, keep enabled

  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-block.txt
    name: Shiyi block

whitelist_filters:
  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/8680/GOODBYEADS/master/data/rules/allow.txt
    name: GOODBYEADS allow

  - enabled: true
    url: https://ghfast.top/https://raw.githubusercontent.com/liuzq2002/shiyi/main/shiyi-allow.txt
    name: Shiyi allow
```

---

## Conventions

```text
||ads.example.com^$important     # block
@@||example.com^$important       # allow
```

An `@@` rule without `$important` cannot override an `$important` block rule.

---

## Priority

**Allow wins.** When a domain or its parent matches both files, `allow` takes precedence:

- allow rules carry `$important`, overriding `$important` block rules
- to allow a parent but still block a subdomain, use `$denyallow`:
  `@@||m.sm.cn^$important,denyallow=dns.m.sm.cn` + `||dns.m.sm.cn^$important`
- without `denyallow`, the parent allow overrides the subdomain block and the block rule is dead weight

---

## False positives

```text
@@||example.com^$important
@@||example.com/path/*$important
```

---

## Updating

- Recompute the delta when upstream changes
- Date-stamped releases (`rules-YYYYMMDD.txt`) or `main`
- Manual refresh, or CI diffing upstream daily

---

## Limitations

- Domain level only; in-feed first-party ads cannot be blocked
- Wildcards cannot be deduplicated precisely
- Depends on upstream staying alive