<div align="center">
  <br>
  <h1>🇬🇧 Yulia Lingo</h1>
  <p><strong>A Telegram English learning bot — study irregular verbs, build your word list, and translate on the go.</strong></p>
  <p>
    <a href="https://t.me/yulia_lingo_bot">💬 Open Yulia Lingo</a> ·
    <a href="#-commands">🤖 Commands</a> ·
    <a href="https://t.me/zufarexplainedit">💬 Tech chat</a> ·
    <a href="CONTRIBUTING.md">🤝 Contributing</a> ·
    <a href="https://github.com/Sunagatov/Yulia-Lingo/issues">🐛 Issues</a>
  </p>

  [![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)
  [![Docker Pulls](https://img.shields.io/docker/pulls/zufarexplainedit/yulia-lingo-backend.svg)](https://hub.docker.com/r/zufarexplainedit/yulia-lingo-backend/)
  [![GitHub Stars](https://img.shields.io/github/stars/Sunagatov/Yulia-Lingo)](https://github.com/Sunagatov/Yulia-Lingo/stargazers)
  [![GitHub Issues](https://img.shields.io/github/issues/Sunagatov/Yulia-Lingo)](https://github.com/Sunagatov/Yulia-Lingo/issues)
  <p>
    <a href="https://github.com/Sunagatov/Yulia-Lingo/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/Yulia-Lingo?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
    <a href="https://github.com/users/Sunagatov/packages/container/package/yulia-lingo"><img src="https://img.shields.io/badge/GHCR-Linux%20AMD64-2563A5?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Linux AMD64 container packages"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

---

<a name="release-files"></a>

## 📦 Release downloads

[Release notes and files](https://github.com/Sunagatov/Yulia-Lingo/releases/latest) · [Image digests](https://github.com/Sunagatov/Yulia-Lingo/releases/download/v2026.12.15/images.lock.json) · [SHA256SUMS](https://github.com/Sunagatov/Yulia-Lingo/releases/download/v2026.12.15/SHA256SUMS)

[Linux AMD64 image](https://github.com/users/Sunagatov/packages/container/package/yulia-lingo) · [Go binary and resources](https://github.com/Sunagatov/Yulia-Lingo/releases/download/v2026.12.15/yulia-lingo-2026.12.15-linux-amd64.tar.gz)

```sh
docker pull ghcr.io/sunagatov/yulia-lingo:2026.12.15
```

The archive bundles the executable and its resources. Run it from the extraction directory. Configure PostgreSQL and a separate Telegram bot using the [quick start](#-quick-start).

## 💬 Try a short lesson

Open [Yulia Lingo on Telegram](https://t.me/yulia_lingo_bot) and send `/start`. Choose the activity that matches what you want to practise.

| Goal | Command | Try this |
| --- | --- | --- |
| Recall verb forms | `/irregular_verbs` | Answer one prompt before looking up the forms |
| Look up a word | `/translate` | Enter a word from the exercise |
| Review saved vocabulary | `/my_word_list` | Revisit a word you found difficult |

Use `/cancel` to leave the current activity. The [quick start](#-quick-start) is for developers running a separate bot.

---

## 🚀 Quick Start

**📋 Prerequisites:** Go 1.24+ (1.27 in CI), Docker with Compose for PostgreSQL 17, and a Telegram bot token (from [@BotFather](https://t.me/BotFather))

```bash
# 1. 📥 Clone
git clone https://github.com/Sunagatov/Yulia-Lingo.git && cd Yulia-Lingo

# 2. 🔧 Fill in your credentials
cp .env.example .env
# edit TELEGRAM_BOT_TOKEN and POSTGRESQL_PASSWORD in .env
```

---

### Option A — Local Go + infra in Docker *(recommended for development)*

```bash
# Start only PostgreSQL
docker compose up -d postgres
```

Then run the app from the terminal:

```bash
go run ./cmd/app
```

---

### Option B — Everything in Docker

```bash
docker compose --profile bot up -d --build
```

The Compose file is for local development. Keep production configuration outside this repository.

---

**🧪 Run the tests:**
```bash
go test ./...
```

---

## 🤔 What is this?

Yulia Lingo is a Telegram bot that helps you learn English interactively. Practice irregular verbs with quizzes, build a personal vocabulary list, and get instant word translations — all without leaving Telegram.

---

## 🛠️ Tech Stack

| 📂 Category | 🔧 Technology |
|---|---|
| 💻 Language | Go 1.24 minimum · 1.27 in CI and Docker |
| 🗄️ Database | PostgreSQL 17 |
| 🤖 Telegram | go-telegram-bot-api v5 |
| 📝 Logging | `log/slog` |
| 🚢 Deployment | Docker (multi-stage build) |

---

## ✨ Features

| Feature | Description | Spec |
|---|---|---|
| 📖 **Irregular Verbs** | Browsable reference list of 295 verbs organized by letter | [docs/features/irregular-verbs.md](docs/features/irregular-verbs.md) |
| 📝 **My Word List** | Save, browse, filter, and rate your personal vocabulary | [docs/features/my-word-list.md](docs/features/my-word-list.md) |
| 🏷️ **Browse Mode** | Explore words by Category, Letter, POS, Confidence, or Date with smart filters | [My Word List](docs/features/my-word-list.md) |
| 🤖 **AI Categorization** | Auto-categorize words with OpenAI (Azure AI compatible) | - |
| 🔍 **Translate** | Instant word translation with multiple meanings and auto-save | [docs/features/translate.md](docs/features/translate.md) |
| 🌐 **Language** | Switch between English and Russian interface | [docs/features/language.md](docs/features/language.md) |

> Each feature has a comprehensive spec covering user stories, functional requirements, bot flows, data models, security, and acceptance criteria.

---

## 🤖 Commands

| 🎯 Command | 📝 Description |
|---|---|
| `/start` | Welcome message and main menu |
| `/irregular_verbs` | Start irregular verbs practice |
| `/my_word_list` | View and manage your word list |
| `/translate` | Translate a word |
| `/cancel` | Cancel the current operation |

---

## 📁 Project Structure

```
cmd/app/                 # Application entry point
internal/
├── config/             # Environment-based configuration
├── database/           # PostgreSQL connection and pooling
├── logger/             # Structured logging
├── telegram/           # Bot setup and update routing
│   └── handlers/       # Command and callback handlers
├── irregular_verbs/    # Irregular verbs domain
├── my_word_list/       # Personal word list domain
├── translate/          # Translation service
└── util/               # Shared utilities
```

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | ✅ | Token from @BotFather |
| `POSTGRESQL_PASSWORD` | ✅ | Database password |
| `POSTGRESQL_HOST` | ❌ | Defaults to `localhost` |
| `POSTGRESQL_PORT` | ❌ | Defaults to `5432` |
| `POSTGRESQL_USER` | ❌ | Defaults to `postgres` |
| `POSTGRESQL_DATABASE_NAME` | ❌ | Defaults to `yulia_lingo` |
| `LOG_LEVEL` | ❌ | `debug`, `info`, `warn`, `error` |
| `IRREGULAR_VERBS_FILE_PATH` | ❌ | Path to irregular verbs Excel file |
| `OPENAI_API_KEY` | ❌ | OpenAI/Azure AI API key for categorization |
| `OPENAI_API_URL` | ❌ | API endpoint (default: OpenAI, supports Azure AI) |
| `OPENAI_MODEL` | ❌ | Model name (default: `gpt-4o-mini`) |
| `OPENAI_MAX_CALLS_PER_USER_DAY` | ❌ | Daily AI limit per user (default: 50) |
| `OPENAI_MAX_CALLS_PER_USER_HOUR` | ❌ | Hourly AI limit per user (default: 10) |
| `OPENAI_MAX_CALLS_GLOBAL_DAY` | ❌ | Global daily AI limit (default: 500) |

Copy [`.env.example`](.env.example) to `.env` for local use. Keep this file private.

---

## 🤝 Contributing

🎉 Contributions are welcome.

| 🎯 Situation | 🚀 Action |
|---|---|
| 🐛 Found a bug | [Open an issue](https://github.com/Sunagatov/Yulia-Lingo/issues/new) with the `bug` label |
| 💡 Want a feature | [Open a feature request](https://github.com/Sunagatov/Yulia-Lingo/issues/new) |
| 👨‍💻 Ready to code | Browse [open issues](https://github.com/Sunagatov/Yulia-Lingo/issues) and agree on the scope with a maintainer |
| 🔧 Big change | Comment on the issue before writing code — tickets may have hidden constraints |

---

## 📄 License

📜 [CC BY-NC 4.0](LICENSE) — free for educational and personal use with author attribution. Commercial use requires explicit written permission from the author ([zufar.sunagatov@gmail.com](mailto:zufar.sunagatov@gmail.com)).

---

## 📞 Contact

- 💬 **Telegram community:** [Zufar Explained IT](https://t.me/zufarexplained)
- 👤 **Personal Telegram:** [@lucky_1uck](https://t.me/lucky_1uck)
- 📧 **Email:** [zufar.sunagatov@gmail.com](mailto:zufar.sunagatov@gmail.com)
- 🐛 **Issues:** [GitHub Issues](https://github.com/Sunagatov/Yulia-Lingo/issues)

❤️
