<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0d1117,50:161b22,100:1f6feb&amp;height=220&amp;section=header&amp;text=ATLAS%20Logo%20Creator&amp;fontSize=42&amp;fontColor=ffffff&amp;fontAlignY=35&amp;desc=AI-Powered%20Logo%20Generator&amp;descSize=18&amp;descColor=58a6ff&amp;descAlignY=55" width="100%" />
</p>

<p align="center">
  <a href="https://atlasmedya.net">
    <img src="https://img.shields.io/badge/atlasmedya.net-0d1117?style=for-the-badge&amp;logo=google-chrome&amp;logoColor=58a6ff" alt="Website" />
  </a>
  <a href="https://twitter.com/Atlasxdev">
    <img src="https://img.shields.io/badge/@Atlasxdev-0d1117?style=for-the-badge&amp;logo=x&amp;logoColor=ffffff" alt="Twitter" />
  </a>
  <a href="https://github.com/ATLASxDevx">
    <img src="https://img.shields.io/badge/ATLASxDevx-0d1117?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff" alt="GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-0d1117?style=flat-square&amp;logo=next.js&amp;logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&amp;logo=typescript&amp;logoColor=3178c6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0d1117?style=flat-square&amp;logo=tailwindcss&amp;logoColor=06b6d4" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Together_AI-0d1117?style=flat-square&amp;logo=openai&amp;logoColor=58a6ff" alt="Together AI" />
</p>

---

<p align="center">
  An open source AI logo generator — create professional logos in seconds with customizable styles.<br/>
  <strong>Forked &amp; customized by <a href="https://github.com/ATLASxDevx">ATLAS</a></strong>
</p>

---

## What's Changed

This fork includes the following customizations on top of the original project:

- **Turkish localization** — full Türkçe language support
- **Additional styles** — new logo style options
- **Improved UI** — refined interface and user experience enhancements

## Tech Stack

| Technology | Purpose |
|---|---|
| [Flux Pro 1.1](https://togetherai.link/flux-playground) on [Together AI](https://togetherai.link/) | Logo generation |
| [Next.js](https://nextjs.org/) + TypeScript | App framework |
| [Shadcn](https://ui.shadcn.com/) + [Tailwind CSS](https://tailwindcss.com/) | UI components &amp; styling |
| [Upstash Redis](https://upstash.com/) | Rate limiting |
| [Clerk](https://clerk.com/) | Authentication |
| [Plausible](https://plausible.io/) + [Helicone](https://helicone.ai/) | Analytics &amp; observability |

## Cloning & Running

1. Clone the repo:
   ```bash
   git clone https://github.com/ATLASxDevx/logocreator
   ```
2. Create a `.env` file and add your [Together AI API key](https://api.together.xyz/settings/api-keys):
   ```
   TOGETHER_API_KEY=your_key_here
   ```
3. Install dependencies and run:
   ```bash
   npm install
   npm run dev
   ```

---

## Türkçe Kurulum

Bu proje, yapay zeka destekli bir logo oluşturma aracıdır. Saniyeler içinde profesyonel logolar tasarlayabilirsiniz.

### Gereksinimler

- Node.js 18+
- npm veya yarn
- [Together AI](https://api.together.xyz/settings/api-keys) API anahtarı

### Kurulum Adımları

1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/ATLASxDevx/logocreator
   cd logocreator
   ```
2. Bağımlılıkları yükleyin:
   ```bash
   npm install
   ```
3. `.env` dosyası oluşturun ve API anahtarınızı ekleyin:
   ```
   TOGETHER_API_KEY=api_anahtariniz
   ```
4. Geliştirme sunucusunu başlatın:
   ```bash
   npm run dev
   ```
5. Tarayıcınızda [http://localhost:3000](http://localhost:3000) adresine gidin.

### Ortam Değişkenleri

| Değişken | Açıklama |
|---|---|
| `TOGETHER_API_KEY` | Together AI API anahtarı (zorunlu) |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis URL (opsiyonel) |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis token (opsiyonel) |

---

## Future Tasks

- [ ] Create a dashboard with a user's logo history
- [ ] Support SVG exports instead of just PNG
- [ ] Add support for additional styles
- [ ] Add a dropdown for image size (can do up to 1440x1440)
- [ ] Show approximate price when using your own Together AI key
- [ ] Allow the ability to upload a reference logo (use vision model to read it)
- [ ] Redesign popular brand's logos with the logo maker and showcase them

---

## Credits

> Built on top of [Nutlope/logocreator](https://github.com/Nutlope/logocreator) by [Hassan El Mghari](https://github.com/Nutlope).
> Thank you for making this project open source.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0d1117,50:161b22,100:1f6feb&amp;height=120&amp;section=footer" width="100%" />
</p>

<p align="center">
  <sub>Made with care by <a href="https://atlasmedya.net">ATLAS</a> | <a href="https://github.com/ATLASxDevx">@ATLASxDevx</a></sub>
</p>
