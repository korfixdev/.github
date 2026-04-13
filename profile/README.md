# Korfix

**AI-based ERP platform for small and medium business.**

Korfix is an ERP platform with native AI-agent integration — miniapps, automations, and reports are created through dialogue with an assistant rather than by hand.

## Public repositories

- 📘 **[docs](https://github.com/korfixdev/docs)** — platform documentation
- 🔌 **[devkit](https://github.com/korfixdev/devkit)** — Claude Code plugin for miniapp development
- 🤖 **[assistant](https://github.com/korfixdev/assistant)** — Claude Code plugin for business data queries via MCP

## Quick start

In Claude Code, type `/plugin` → **Add marketplace** → paste `korfixdev/marketplace`. Then install the plugin you need:

- **For miniapp developers:** `korfix-devkit`
- **For business users** (queries, reports, records): `korfix-assistant`

Or via commands (older Claude Code versions):
```
/plugin marketplace add korfixdev/marketplace
/plugin install korfix-devkit@korfixdev      # for development
/plugin install korfix-assistant@korfixdev   # for business queries
```

Each plugin contains agents, skills, and documentation. After installation and setting up `KORFIX_TOKEN`, Claude Code can work with the platform autonomously.

> After install, run `/reload-plugins` (or restart Claude Code) to activate plugins in the current session.

For other AI clients (Codex, Cursor, Claude Desktop) — connect the MCP directly without a plugin.

## Websites

- [korfix.ru](https://korfix.ru) — product
- [docs.korfix.info](https://docs.korfix.info) — documentation
- [panel.korfix.ru](https://panel.korfix.ru) — live instance

## Contact

info@korfix.ru

---

## Korfix — на русском

**AI-платформа управления бизнесом для малого и среднего бизнеса.**

Korfix — платформа ERP с нативной интеграцией AI-агентов: миниапы, автоматизации и отчёты создаются в диалоге с ассистентом, а не руками.

### Публичные репозитории

- 📘 **[docs](https://github.com/korfixdev/docs)** — документация платформы
- 🔌 **[devkit](https://github.com/korfixdev/devkit)** — Claude Code plugin для разработки миниапов
- 🤖 **[assistant](https://github.com/korfixdev/assistant)** — Claude Code plugin для бизнес-запросов через MCP

### Быстрый старт

В Claude Code набери `/plugin` → **Add marketplace** → вставь `korfixdev/marketplace`. Потом установи нужный плагин:

- **Разработчикам миниапов:** `korfix-devkit`
- **Бизнес-пользователям** (запросы, отчёты, записи): `korfix-assistant`

Или командой (старые версии Claude Code):
```
/plugin marketplace add korfixdev/marketplace
/plugin install korfix-devkit@korfixdev
/plugin install korfix-assistant@korfixdev
```

> После установки — выполни `/reload-plugins` (или перезапусти Claude Code), чтобы плагины активировались в текущей сессии.

Для других AI-клиентов (Codex, Cursor, Claude Desktop) — подключай MCP напрямую без плагина.

### Сайты

- [korfix.ru](https://korfix.ru) — продукт
- [docs.korfix.info](https://docs.korfix.info) — документация
- [panel.korfix.ru](https://panel.korfix.ru) — рабочий инстанс

### Контакт

info@korfix.ru
