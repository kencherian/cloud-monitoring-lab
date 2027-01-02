# Container & CI Security Hardening Summary

This document records the baseline audit and hardening changes applied to **`kencherian/cloud-monitoring-lab`** as part of a hands-on inspection for **non-root execution** and **pinned image/action references**.

---

## Before vs. After Audit

| Component | Baseline (Before) | Hardened (After) |
| :--- | :--- | :--- |
| **`generator`** | Ran `python:3.12.11-slim` directly via bind mount (`user: "65534:65534"`, `read_only: true`). No `Dockerfile`. Mutable version tag. | Dedicated `generator/Dockerfile` pinned to `@sha256:47ae396f...`, explicit `USER 65534:65534`, `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`. |
| **`prometheus`** | Mutable tag `prom/prometheus:v3.5.0`, no explicit `user:` or capability drop in Compose (image defaulted to `65534:65534`). | Pinned to `@sha256:63805ebb...`, explicit `user: "65534:65534"`, `cap_drop: [ALL]`, `no-new-privileges:true`. |
| **`grafana`** | Mutable tag `grafana/grafana:12.1.0`, no explicit `user:` or capability drop in Compose (image defaulted to `472:0`). | Pinned to `@sha256:6ac590e7...`, explicit `user: "472:0"`, `cap_drop: [ALL]`, `no-new-privileges:true`. |
| **CI/CD** | No `.github/workflows/` pipeline present. | Added `.github/workflows/ci-security.yml` with `permissions: contents: read`, commit-SHA–pinned `actions/checkout`, automated non-root UID check, and `promtool` rule validation. |

---

## Verification Evidence

* **Local Runtime (`docker compose exec <service> id`):**
  * `generator`: `uid=65534(nobody) gid=65534(nogroup)`
  * `prometheus`: `uid=65534(nobody) gid=65534(nobody)`
  * `grafana`: `uid=472(grafana) gid=0(root)` *(standard upstream Grafana image user for volume permissions)*
* **Pinned Immutable Digests:**
  * `python@sha256:47ae396f09c1303b8653019811a8498470603d7ffefc29cb07c88f1f8cb3d19f`
  * `prom/prometheus@sha256:63805ebb8d2b3920190daf1cb14a60871b16fd38bed42b857a3182bc621f4996`
  * `grafana/grafana@sha256:6ac590e7cabc2fbe8d7b8fc1ce9c9f0582177b334e0df9c927ebd9670469440f`
* **GitHub Actions CI (`.github/workflows/ci-security.yml`):**
  * Commit `a6b1f7c` passed the `validate` job in **17s** (21s total duration)[cite: 2].
  * Verified `test "$USER_ID" -ne 0` on the built `generator` image and passed `promtool test rules /etc/prometheus/tests/alerts.test.yml`[cite: 3].
  * `actions/checkout` pinned to full 40-character SHA `11bd71901bbe5b1630ceea73d27597364c9af683` (`v4.2.2`)[cite: 3].

## Known Follow-Ups
* `actions/checkout` v4.2.2 emits a deprecation notice for targeting Node.js 20 while running on Node.js 24[cite: 2, 3]. Updating the pinned SHA to a newer Node.js 24–compatible release will clear the annotation.