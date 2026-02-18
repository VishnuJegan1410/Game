<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# VISHNU Game Center 🎮

A premium gaming platform featuring 8 exciting games with AI-powered features, built with React, TypeScript, and Vite.

## 🚀 Live Demo

Visit the live application: **[VISHNU Game Center](https://YOUR_GITHUB_USERNAME.github.io/vishnugamecenterapp)**

## 🎯 Features

- 8 Different Games (Tic-Tac-Toe, Memory Match, Snake, 2048, and more)
- AI-Powered Game Assistance
- QR Code Generation & Scanning
- Premium Dark Theme with Neon Aesthetics
- Responsive Design
- Smooth Animations & Effects

## 🛠️ Run Locally

**Prerequisites:** Node.js (v18 or higher)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/vishnugamecenterapp.git
   cd vishnugamecenterapp
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   - Create a `.env.local` file in the root directory
   - Add your Gemini API key:
     ```
     GEMINI_API_KEY=your_api_key_here
     ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```

5. **Open your browser:**
   - Navigate to `http://localhost:3000`

## 📦 Build for Production

```bash
npm run build
```

The production-ready files will be in the `dist` folder.

## 🚀 Deploy to GitHub Pages

### Initial Setup

1. **Create a new GitHub repository:**
   - Go to [GitHub](https://github.com/new)
   - Name it `vishnugamecenterapp`
   - Choose Public (required for free GitHub Pages)
   - Don't initialize with README

2. **Initialize Git and push:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: VISHNU Game Center"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/vishnugamecenterapp.git
   git push -u origin main
   ```

3. **Add your API key as a GitHub Secret:**
   - Go to your repository Settings → Secrets and variables → Actions
   - Click "New repository secret"
   - Name: `GEMINI_API_KEY`
   - Value: Your Gemini API key
   - Click "Add secret"

4. **Enable GitHub Pages:**
   - Go to Settings → Pages
   - Source: GitHub Actions
   - The workflow will automatically deploy on every push to main

### Deploy Updates

Simply push to the main branch:
```bash
git add .
git commit -m "Your update message"
git push
```

The GitHub Actions workflow will automatically build and deploy your changes.

### Alternative: Manual Deployment

You can also deploy manually using:
```bash
npm run deploy
```

## 🔧 Technologies Used

- **React 19** - UI Framework
- **TypeScript** - Type Safety
- **Vite** - Build Tool
- **Tailwind CSS** - Styling
- **Google Gemini AI** - AI Features
- **Lucide React** - Icons
- **HTML5 QR Code** - QR Scanning
- **Canvas Confetti** - Celebrations

## 📝 License

This project was created with AI Studio.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

<div align="center">
Made with ❤️ and AI
</div>

