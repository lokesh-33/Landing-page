# Professional Landing Page

A modern, responsive landing page built with **Next.js** and **Tailwind CSS** for the Sammunat LLC internship assignment.

## 🚀 Features

- ✨ Modern, clean design with smooth animations
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Built with Next.js 16 and React
- 🎨 Styled with Tailwind CSS
- 🔥 Fast page loads and optimized performance
- 🌐 SEO-friendly
- 📧 Contact form section
- 🎯 Multiple sections: Hero, Features, About, Contact

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v18.17 or higher)
- npm (comes with Node.js)

## 🛠️ Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd landingpage
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## 💻 Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the landing page.

The page will automatically reload when you make changes to the code.

## 🏗️ Build for Production

Create an optimized production build:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## 🚀 Deployment Options

### Option 1: Vercel (Recommended - Easiest)

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Deploy:**
   ```bash
   vercel
   ```

3. Follow the prompts and your site will be live in seconds!

**OR** Deploy via [Vercel Dashboard](https://vercel.com):
- Push your code to GitHub
- Import your repository in Vercel
- Vercel will automatically detect Next.js and deploy

### Option 2: Netlify

1. **Install Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   ```

2. **Build and deploy:**
   ```bash
   npm run build
   netlify deploy --prod
   ```

**OR** Deploy via [Netlify Dashboard](https://netlify.com):
- Push code to GitHub
- Connect repository in Netlify
- Set build command: `npm run build`
- Set publish directory: `.next`

### Option 3: GitHub Pages (with GitHub Actions)

Create `.github/workflows/deploy.yml` and push to GitHub.

### Option 4: Other Platforms

The project can also be deployed on:
- AWS Amplify
- Railway
- Render
- DigitalOcean App Platform
- Heroku

## 📁 Project Structure

```
landingpage/
├── src/
│   └── app/
│       ├── layout.js       # Root layout with metadata
│       ├── page.js         # Main landing page
│       └── globals.css     # Global styles
├── public/                 # Static assets
├── .github/                # GitHub configuration
├── package.json            # Dependencies and scripts
└── README.md              # This file
```

## 🎨 Customization

### Update Content

Edit `src/app/page.js` to customize:
- Brand name ("YourBrand")
- Hero section text
- Features
- About section content
- Contact form

### Update Styles

The project uses Tailwind CSS. Modify classes directly in components or update `tailwind.config.js` for theme changes.

### Update Metadata

Edit `src/app/layout.js` to change:
- Page title
- Description
- Other SEO metadata

## 📦 Technologies Used

- **Next.js 16** - React framework
- **React 19** - UI library
- **Tailwind CSS** - Utility-first CSS
- **JavaScript (ES6+)** - Programming language

## 🎯 Assignment Completion Checklist

- ✅ Built with Next.js
- ✅ Responsive design
- ✅ Modern UI/UX
- ✅ Multiple sections (Hero, Features, About, Contact)
- ✅ Ready for deployment
- ✅ Clean, maintainable code
- ✅ Fast performance
- ✅ SEO optimized

## 📝 Notes

- This project was created for the Sammunat LLC Web Development internship assignment
- Submission deadline: Within one week (earlier submissions prioritized)
- The landing page is production-ready and can be deployed immediately

## 🤝 Support

For any questions or issues, please refer to:
- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

---

**Built with ❤️ using Next.js and Tailwind CSS**

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
