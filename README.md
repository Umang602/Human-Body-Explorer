# 🧬 Human Body Explorer

An interactive educational web application built with **React + Vite** to explore the major organs of the human body. Designed to make human anatomy simple, visual, and engaging.

🔗 **Live Demo:** [Add your Vercel URL here after deployment]  
📁 **Repository:** [Add your GitHub URL here]

---

## ✨ Features

- 🫀 **Organ Explorer** — Detailed pages for 6 major organs with images, functions, diseases, and facts
- 📚 **Extra Theory** — Accordion sections: How It Works, Health Tips, Extra Facts
- 🧠 **AI Anatomy Chatbot** — Floating chat widget powered by Google Gemini AI
- 🧪 **Interactive Quiz** — Difficulty selector, category filter, 20s timer, lives system, performance report
- 📊 **Progress Tracker** — Tracks visited organs with a visual progress bar
- 👤 **User Profile** — Vertical sidebar with Profile, Stats, and Settings tabs
- 🌙 **Dark / Light Mode** — Theme toggle persisted in localStorage
- 🔖 **Bookmarks** — Bookmark organs and view them in your profile stats
- 🔐 **Auth System** — Login, Signup, Forgot Password (localStorage-based)
- 📱 **Responsive Design** — Works on desktop and mobile

---

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| React 19 | UI framework |
| Vite | Build tool & dev server |
| React Router DOM v7 | Client-side routing (HashRouter) |
| Google Gemini API | AI chatbot |
| CSS (custom) | Styling — no UI library |
| localStorage | Auth, progress, bookmarks, theme |

---

## 📸 Screenshots

> Add screenshots of your app here after deployment.

| Home Page | Organ Details | Quiz |
|---|---|---|
| ![Home](screenshots/home.png) | ![Organ](screenshots/organ.png) | ![Quiz](screenshots/quiz.png) |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Human-Body-Explorer.git

# Navigate into the project
cd Human-Body-Explorer

# Install dependencies
npm install

# Create your environment file
cp .env.example .env
# Then add your Gemini API key to .env

# Start the development server
npm run dev
```

### Environment Variables

Create a `.env` file in the root directory:

```env
VITE_GEMINI_KEY=your_gemini_api_key_here
```

Get a free Gemini API key at: https://aistudio.google.com/app/apikey

---

## 🏗️ Build for Production

```bash
npm run build
```

Output will be in the `dist/` folder.

---

## ☁️ Deployment (Vercel)

This project is deployed on **Vercel** for free.

### Steps:
1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com) and sign in with GitHub
3. Click **"Add New Project"** → Import your repository
4. Set the following:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Add Environment Variable:
   - `VITE_GEMINI_KEY` → your Gemini API key
6. Click **Deploy**

Vercel will give you a live URL like `https://human-body-explorer.vercel.app`

---

## 📁 Project Structure

```
src/
├── assets/images/       # Organ images
├── components/          # Navbar, Footer, AiChat, OrganCard, etc.
├── context/             # AuthContext (localStorage auth)
├── data/                # organs.js, chatKnowledge.js
├── pages/               # Home, OrganDetails, Quiz, Profile, Auth pages
├── styles/              # CSS files per component/page
├── utils/               # auth.js helpers
├── App.jsx              # Routes
└── main.jsx             # Entry point
```

---

## 🔮 Future Plans

- Firebase Google Authentication
- Backend API with real database
- More organs and body systems
- Leaderboard for quiz scores

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
