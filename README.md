<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5e3c,50:c2a27c,100:e8d8c3&height=170&section=header&text=Dadap%20Batik&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Try%20on%20handmade%20batik%20before%20it%20is%20even%20sewn%20%E2%9C%A8&descAlignY=60&descSize=16" />
</p>

<p align="center">
  <a href="https://dadapbatik.com"><img src="https://img.shields.io/badge/Live-dadapbatik.com-8b5e3c?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Gemini-API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
</p>

---

## 🧵 The story

Dadap Batik is a local batik SME. Showing a new motif to buyers used to mean sewing a shirt, finding a model, and doing a photoshoot. That takes days and costs money for every single motif.

So we asked: **what if buyers could see the batik on a person before it is even sewn?**

This repo is the company website, with a **GenAI virtual try-on** at its heart. Pick a motif, pick a body type and sleeve, and Gemini puts the batik onto a model in seconds. 👘

> Built during the **Bakti BCA Champions** program (Apr – Jul 2026).

## 📈 Impact

- 🌐 **200+ visitors** on dadapbatik.com
- 🌏 Helped the business win its **first 3 international customers** (Malaysia & Singapore)
- 📸 **No photoshoot needed** to show a new motif on a person

---

## ✨ Features

| | Page | What it does |
|:-:|---|---|
| 👘 | **Try On** | Choose gender, sleeve type, height & weight, and a motif. Gemini generates a realistic mockup of the batik on a model |
| 📏 | **Size helper** | Height and weight give a BMI-based size (S / M / L), which also picks the matching base model |
| 🛍️ | **Catalog** | Products from Supabase, filterable by technique (Tulis, Cap, Kombinasi, Fashion), with a detail modal for each motif's philosophy |
| 🎨 | **Process** | Step-by-step look at how batik is made, and how Tulis compares with Cap |
| 📖 | **Our Story** | The brand's timeline, stats, and heritage |
| 📍 | **Contact** | Contact form, workshop info, and an interactive map (Leaflet) |

## 🪄 How the try-on works

```mermaid
flowchart LR
    A[👤 User picks<br/>gender, sleeve,<br/>height & weight, motif] --> B[📏 BMI → size S/M/L<br/>→ base model image]
    B --> C[⚛️ React frontend<br/>sends motif + model URLs]
    C --> D[🛡️ Next.js API route<br/>/api/try-on<br/>CORS + rate limit]
    D --> E[✨ Gemini image model<br/>2 images + 1 prompt]
    E --> F[🖼️ Batik mockup<br/>shown to user]
```

1. The user's height and weight give a size, which picks one of the pre-made base models (`gender_size_sleeve`).
2. The frontend sends the **motif image** and the **base model image** to the backend.
3. The backend calls Gemini with both images and a prompt that keeps the motif's colors and the model's body unchanged.
4. The generated mockup comes back as an image and is shown on the page.

🔐 The Gemini API key **never reaches the browser**. It lives only on the server, and the endpoint is protected by a CORS allowlist and an IP rate limit (5 per minute, 50 per day).

---

## 🧩 Project family

| Repo | Role |
|---|---|
| **dadap-batik** (this repo) | Public website + try-on UI (React, Vite) |
| [dadap-batik-backend](https://github.com/dindawijayanto/dadap-batik-backend) | Try-on API that talks to Gemini (Next.js route handler) |
| [dadap-batik-crm](https://github.com/dindawijayanto/dadap-batik-crm) | Admin CRM for the owner: login, product management, dashboard |

## 🛠️ Tech stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,nextjs,supabase,vercel" />
</p>

- **Frontend:** React 19, Vite, Tailwind CSS, React Router, Zustand, Lucide icons, React Leaflet
- **AI:** Google Gemini image generation (via the backend)
- **Data:** Supabase (products and images)
- **Deploy:** Vercel, Google Analytics for page tracking

---

## 🚀 Run it locally

```bash
git clone https://github.com/dindawijayanto/dadap-batik.git
cd dadap-batik
npm install
```

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_BASE_URL=http://localhost:3001   # dadap-batik-backend
VITE_GA_ID=your_google_analytics_id       # optional
```

Then start the dev server:

```bash
npm run dev
```

For the try-on to work, also run [dadap-batik-backend](https://github.com/dindawijayanto/dadap-batik-backend) on port 3001 with your own `GEMINI_API_KEY`.

## 📁 Folder structure

```
src/
├── components/    # Navbar, Footer, product cards, shared sections & UI
├── layouts/       # MainLayout
├── pages/         # Home, Catalog, OurStory, Process, Contact, TryOn
├── routes/        # App routes + page tracking
├── store/         # Zustand store for the try-on flow
└── utils/         # Supabase client and try-on API call
```

---

<p align="center">
  Made with 🤎 by <a href="https://github.com/dindawijayanto">Dinda</a> for a local batik maker in Indonesia
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:e8d8c3,50:c2a27c,100:8b5e3c&height=90&section=footer" />
</p>
