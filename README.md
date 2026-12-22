# ai-dns-sources

Общий публичный список DNS-резолверов и `hosts`/relay-источников, синхронизируемый между:
- **ПК (`Optimize-AiHosts.ps1` v4.0+)** — профили `Gemini` и `Antigravity`;
- **Android (`Gemini DNS Router`)** — профиль `Gemini`.

Raw URL: `https://raw.githubusercontent.com/onyron/ai-dns-sources/main/dns_sources.txt`

## Формат строки

```text
<address> [| <name> [| <flags>]]
```

- Тип определяется автоматически (`https://...` → DoH, `tls://host` или домен → DoT:853, IPv4 → UDP:53, `raw.githubusercontent.com` → GitHub hosts или RelayList для `catalog.txt` / `relays.txt`).
- Поддерживаются явные префиксы: `doh:`, `dot:`, `udp:`, `udp53:`, `github:`, `relaylist:`.
- Флаги:
  - `Both` (по умолчанию) — используется и на ПК, и на Android.
  - `Gemini` (`Gem`) — Android и Gemini-домены на ПК.
  - `Antigravity` (`AG`) — только ПК (CloudCode); Android пропускает.
  - `TrustedCC` (`CC`) — доверенный источник для Antigravity CloudCode.
  - `US` — приоритет US-выходов.

Пустые строки, строки с `#` и inline-комментарии ` # ...` игнорируются.
