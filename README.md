# Top Fits

A modern, animated landing page built with Next.js 15, featuring smooth scroll animations and interactive UI components.

## About

Top Fits is a contemporary web application showcasing advanced web development techniques with a focus on user experience. The project features smooth animations powered by GSAP and Lenis, responsive design with Tailwind CSS, and a modular component architecture. Built with the latest React 19 and Next.js 15, it demonstrates modern best practices in web development including server components, optimized fonts, and performant animations.

## Features

- ⚡ **Next.js 15** - Built with the latest App Router
- 🎨 **Modern UI** - Radix UI components with Tailwind CSS
- ✨ **Smooth Animations** - GSAP and Lenis for fluid scroll experiences
- 🎯 **Interactive Sections** - Hero, Advantages, Client testimonials, Step guides, and CTA sections
- 📱 **Responsive Design** - Mobile-first approach with Tailwind CSS
- 🚀 **Performance Optimized** - Turbopack for fast development builds
- 🎭 **Custom Components** - Gradient buttons, loaders, icons, and more

## Tech Stack

- **Framework:** Next.js 15.4.6
- **UI Library:** React 19.1.0
- **Styling:** Tailwind CSS 4
- **Animations:** GSAP, Lenis
- **Components:** Radix UI (Avatar, Dropdown Menu)
- **Icons:** Lucide React
- **Slider:** Swiper
- **TypeScript:** Full type safety

## Getting Started

### Prerequisites

- Node.js 20 or higher
- npm, yarn, pnpm, or bun

### Installation

```bash
# Clone the repository
git clone https://github.com/spence709/top-fits.git

# Navigate to the project directory
cd top-fits

# Install dependencies
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

The app will automatically redirect from the root to `/home`.

### Build

Create a production build:

```bash
npm run build
```

### Start Production Server

```bash
npm start
```

### Lint

Run the linter:

```bash
npm run lint
```

## Project Structure

```
top-fits/
├── app/                    # Next.js App Router
│   ├── (public)/          # Public routes group
│   │   └── home/          # Home page with sections
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Root page (redirects to /home)
├── components/            # Reusable components
│   ├── custom/           # Custom components (buttons, icons, etc.)
│   ├── layout/           # Layout components
│   └── ui/               # UI primitives
├── constants/            # Application constants
├── lib/                  # Utility libraries
└── public/              # Static assets
```

## Key Sections

The home page includes:

- **Hero Section** - Eye-catching introduction
- **Advantage Section** - Key benefits and features
- **Support Section** - Customer support information
- **Client Section** - Client testimonials
- **Step Section** - Process walkthrough
- **Guide Steps** - Detailed guidance
- **Why Our Links** - Value propositions
- **CTA Section** - Call-to-action
- **Goodbye Slider** - Interactive closing section

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is private and proprietary.

## Repository

[https://github.com/spence709/top-fits](https://github.com/spence709/top-fits)
