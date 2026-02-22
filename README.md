# 🎬 Insomnia Meter

> *"You talkin' to me?"*

A neo-noir web experience inspired by **Taxi Driver (1976)**. Pure vanilla HTML, CSS, and JavaScript — no frameworks, no build steps, no nonsense.

<br>

## 🌃 Preview

🔗 **Live**: [music.351419564.xyz](https://music.351419564.xyz)

Full-screen cinematic video player with a single-interaction state machine:

- **Idle** — Blurred, muted, waiting.
- **Active** — Click `[ START THE METER ]` to unmute, unblur, and immerse.

<br>

## 📁 Structure

```
.
├── public/
│   └── index.html          # Single-file application (HTML + CSS + JS)
└── .github/
    └── workflows/
        └── deploy.yml      # CI/CD → Cloudflare Pages
```

<br>

## 🚀 Deploy

Automated via **GitHub Actions** → **Cloudflare Pages**.

Every push to `main` triggers a deployment. Two secrets required:

| Secret | Description |
|:---|:---|
| `CLOUDFLARE_ACCOUNT_ID` | Your Cloudflare account ID |
| `CLOUDFLARE_API_TOKEN` | API token with Pages edit permissions |

<br>

## 🛠 Tech

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=fff)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=fff)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflare&logoColor=fff)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=fff)

<br>

## 📄 License

MIT

<br>

<div align="center">
  <sub>Taxi Driver (1976) // Bernard Herrmann</sub>
</div>
