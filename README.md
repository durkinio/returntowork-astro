# Return to Work - Astro Website

This is the Astro conversion of the Return to Work website, originally built with Carrd.

## 🚀 Tech Stack

- **Astro** - Static site framework
- **Tailwind CSS** - Utility-first CSS framework
- **Preline UI** - Tailwind component library
- **Netlify** - Hosting platform

## 📦 Installation

```bash
npm install
```

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |

## 🚀 Deployment

This site is configured for deployment on Netlify. Simply connect your repository to Netlify and it will automatically deploy when you push to your main branch.

The build settings are configured in `netlify.toml`.

## 📝 Project Structure

```text
/
├── public/           # Static assets (images, favicon, etc.)
├── src/
│   ├── components/   # Reusable Astro components
│   ├── layouts/      # Page layouts
│   └── pages/        # Pages (routes)
│       └── index.astro
├── astro.config.mjs  # Astro configuration
├── tailwind.config.mjs # Tailwind configuration
└── package.json
```