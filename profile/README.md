<div align="center">

<img src="https://raw.githubusercontent.com/botlens/botlens/main/docs/icon.svg" alt="BotLens logo" width="88" height="88">

## BotLens

**See which AI crawlers read your site, what they cost you, and which ones send visitors back**

Point BotLens at your server logs and get every AI crawler, its bandwidth bill, the traffic each AI company sends back, fake bots and robots.txt gaps.<br>
A free, self-hosted alternative to paid AI crawler analytics. Your logs never leave your machine.

**98 AI crawlers** · **Nginx, Apache, Cloudflare, Vercel** · **SSH** · **Dashboard** · **Docker** · **Slack alerts** · **zero dependencies**

[GitHub](https://github.com/botlens/botlens) · [npm](https://www.npmjs.com/package/botlens) · [Docker](https://github.com/botlens/botlens/pkgs/container/botlens)

<img src="https://raw.githubusercontent.com/botlens/botlens/main/docs/dashboard.png" alt="BotLens dashboard: AI crawler requests, bandwidth, cost and visitors from AI, a daily activity chart, and crawlers by purpose" width="100%">

</div>

### 🧰 Projects

**[BotLens](https://github.com/botlens/botlens)**<br>
AI crawler analytics from your server logs. A CLI for one-off reports, a dashboard that tracks all your sites over time (local files or servers over SSH), and a Docker image to run it next to your web server, with alerts when a new AI crawler shows up.

### 🚀 Use it in one minute

| You want                               | Run                                                     |
| -------------------------------------- | ------------------------------------------------------- |
| See which AI bots crawl your site      | `npx botlens access.log`                                |
| Catch fake GPTBots and other impostors | `npx botlens access.log --verify`                       |
| A report with charts to share          | `npx botlens access.log --format html --output report.html` |
| A dashboard for all your sites         | `npx botlens app`                                       |
| Block AI training, stay in AI search   | `npx botlens robots --block training`                   |
| Run it on your server                  | `docker run ghcr.io/botlens/botlens` ([setup](https://github.com/botlens/botlens#run-it-on-a-server-with-docker)) |

### 🤝 Contribute

Log format not recognized? [Open an issue](https://github.com/botlens/botlens/issues/new/choose) with a few sample lines. New AI products, verification sources and connectors are welcome too, see [CONTRIBUTING.md](https://github.com/botlens/botlens/blob/main/CONTRIBUTING.md) and the [roadmap](https://github.com/botlens/botlens/blob/main/ROADMAP.md).

### 💖 Support

BotLens is free and always will be. ⭐ [Star the repo](https://github.com/botlens/botlens) to follow new releases, or [become a sponsor](https://github.com/sponsors/ckgiri) to keep the crawler list current as new AI bots appear.

<sub>Code: MIT</sub>
