<div align="center">

# 🌿 The Detox Club
### Full-Stack Wellness Cafe Website + Owner Dashboard


[![Live Site](https://img.shields.io/badge/🌐_Live_Site-the--detoxclub.netlify.app-4ade80?style=for-the-badge)](https://the-detoxclub.netlify.app/)
[![Built with Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>


---


## 📸 Preview

> A complete digital system for a wellness cafe — not just a website, but a full business operation.

| Customer View | Owner Dashboard |
|---|---|
| Menu, events & reservations | Admin panel to manage everything |

---


## ✨ Features

### 🧘 Customer-Facing Site
- **Menu Showcase** — Beautiful, categorized menu with images
- **Event Listings** — Upcoming wellness events & workshops
- **Reservation System** — Book a table directly from the site
- **Community Wall** — A space for community engagement

### 🛠️ Owner Dashboard (Private)
- Manage menu items (add, edit, delete)
- Update events and gallery
- View and manage reservations
- Real-time updates powered by Firebase

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 14, React, TypeScript |
| **Styling** | Tailwind CSS, Framer Motion |
| **Backend / DB** | Firebase, Firestore |
| **Media** | Cloudinary |
| **Deployment** | Netlify |

---


## 🏗️ Project Structure


```
the-detoxclub/
├── app/
│   ├── (customer)/       # Public-facing pages
│   │   ├── page.tsx      # Homepage
│   │   ├── menu/         # Menu showcase
│   │   ├── events/       # Events listing
│   │   └── reserve/      # Reservation form
│   ├── (dashboard)/      # Owner admin panel
│   │   ├── dashboard/
│   │   ├── menu/
│   │   └── reservations/
├── components/           # Reusable UI components
├── lib/
│   └── firebase.ts       # Firebase config & helpers
└── public/               # Static assets
```

---

## 🧑‍💻 Getting Started

### Prerequisites
- Node.js 18+
- A Firebase project (Firestore enabled)

### Installation

```bash
# Clone the repo
git clone https://github.com/nishancreates/detox-club.git
cd the-detoxclub

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# → Fill in your Firebase config in .env.local

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the customer site.

---

## 🔐 Environment Variables

Create a `.env.local` file with the following:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
```

---

## 🌍 Deployment

This project is deployed on **Netlify**. To deploy your own:

1. Push your code to GitHub
2. Connect the repo to [Netlify](https://netlify.com)
3. Add your environment variables in Netlify dashboard
4. Deploy!

---

## 💡 What I Learned

- Building **dual-audience systems** — one codebase, two experiences (customer + admin)
- Real-time data with **Firestore** — live reservation updates without page refresh
- **Framer Motion** animations for smooth, premium-feeling UI
- Deploying **Next.js** apps on Netlify with proper environment config

---

## 📬 Contact

Built by **Nishan Kumar Rokaya** — a BSc CSIT student from Nepal 🇳🇵

[![Portfolio](https://img.shields.io/badge/Portfolio-nishancreates.vercel.app-000?style=for-the-badge&logo=vercel)](https://nishancreates.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nishan_Kumar_Rokaya-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/nishan-kumar-rokaya/)
[![GitHub](https://img.shields.io/badge/GitHub-nishancreates-181717?style=for-the-badge&logo=github)](https://github.com/nishancreates)

---

<div align="center">

⭐ **If you found this project useful or inspiring, please give it a star!** ⭐

*It helps other developers find this project and motivates me to build more.*

</div>
