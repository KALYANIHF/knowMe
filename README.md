# Portfolio Website

A modern, responsive portfolio website for a senior software engineer built with React, TypeScript, and Tailwind CSS.

## Features

- 🌙 Dark/Light mode toggle with system preference detection
- 📱 Fully responsive design
- ⚡ Fast and optimized with Vite
- 🎨 Modern UI with shadcn/ui components
- 🎯 TypeScript for type safety
- 🎨 Tailwind CSS for styling
- 🚀 Smooth animations and transitions

## Tech Stack

- **Frontend**: React 18, TypeScript
- **Styling**: Tailwind CSS v4
- **Build Tool**: Vite
- **UI Components**: shadcn/ui
- **Icons**: Lucide React
- **Deployment**: Ready for Vercel, Netlify, or any static hosting

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd portfolio-website
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript type checking

## Customization

### Personal Information

Update the personal information in the following components:

- `components/Hero.tsx` - Name, title, and bio
- `components/Experience.tsx` - Work experience
- `components/Projects.tsx` - Project showcase
- `components/Contact.tsx` - Contact information

### Styling

- Colors and theme variables are defined in `styles/globals.css`
- Component styles use Tailwind CSS classes
- Dark/light mode is handled automatically

### Skills

Update the skills array in `components/Skills.tsx` to match your expertise.

## Deployment

### Vercel

1. Connect your GitHub repository to Vercel
2. Deploy automatically on every push to main

### Netlify

1. Connect your GitHub repository to Netlify
2. Build command: `npm run build`
3. Publish directory: `dist`

### Manual Build

```bash
npm run build
```

The built files will be in the `dist` directory.

## License

MIT License - feel free to use this template for your own portfolio!

## Contributing

Feel free to submit issues and enhancement requests!
