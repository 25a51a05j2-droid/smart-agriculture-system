import { useEffect, useState } from "react";
import Navbar from "@/components/Navbar";
import Footer from "@/components/Footer";
import { Toaster } from "@/components/ui";
import Home from "@/pages/Home";
import CropDisease from "@/pages/CropDisease";
import Advisory from "@/pages/Advisory";
import SoilHealth from "@/pages/SoilHealth";
import Dashboard from "@/pages/Dashboard";
import type { PageKey } from "@/lib/types";

function pageFromHash(): PageKey {
  const hash = window.location.hash
    .replace("#/", "")
    .replace("#", "");

  switch (hash) {
    case "crop":
      return "crop";
    case "advisory":
      return "advisory";
    case "soil":
      return "soil";
    case "dashboard":
      return "dashboard";
    default:
      return "home";
  }
}

export default function App() {
  const [page, setPage] = useState<PageKey>(pageFromHash);

  useEffect(() => {
    const handleHashChange = () => {
      setPage(pageFromHash());
    };

    window.addEventListener("hashchange", handleHashChange);

    return () => {
      window.removeEventListener("hashchange", handleHashChange);
    };
  }, []);

  const navigate = (nextPage: PageKey) => {
    window.location.hash = `/${nextPage}`;
    setPage(nextPage);

    window.scrollTo({
      top: 0,
      behavior: "smooth",
    });
  };

  const renderPage = () => {
    switch (page) {
      case "crop":
        return <CropDisease />;

      case "advisory":
        return <Advisory />;

      case "soil":
        return <SoilHealth />;

      case "dashboard":
        return <Dashboard onNavigate={navigate} />;

      case "home":
      default:
        return <Home onNavigate={navigate} />;
    }
  };

  return (
    <div className="min-h-screen flex flex-col bg-white">
      <Navbar
        current={page}
        onNavigate={navigate}
      />

      <main className="flex-1">
        {renderPage()}
      </main>

      <Footer
        onNavigate={navigate}
      />

      <Toaster />
    </div>
  );
}
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
import { useState } from 'react';
import {
  Sprout,
  Leaf,
  CloudSun,
  FlaskConical,
  LayoutDashboard,
  Menu,
  X,
} from 'lucide-react';
import type { PageKey } from '@/lib/types';

const LINKS: { key: PageKey; label: string; icon: typeof Leaf }[] = [
  { key: 'home', label: 'Home', icon: Sprout },
  { key: 'crop', label: 'Crop Disease', icon: Leaf },
  { key: 'advisory', label: 'Farm Advisory', icon: CloudSun },
  { key: 'soil', label: 'Soil Health', icon: FlaskConical },
  { key: 'dashboard', label: 'Dashboard', icon: LayoutDashboard },
];

export default function Navbar({
  current,
  onNavigate,
}: {
  current: PageKey;
  onNavigate: (p: PageKey) => void;
}) {
  const [open, setOpen] = useState(false);

  const go = (p: PageKey) => {
    onNavigate(p);
    setOpen(false);
  };

  return (
    <header className="sticky top-0 z-40 bg-cream/85 backdrop-blur-md border-b border-ag-100">
      <nav className="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <button
          onClick={() => go('home')}
          className="flex items-center gap-2.5 group"
          aria-label="Smart Agriculture home"
        >
          <span className="grid place-items-center w-9 h-9 rounded-xl bg-ag-600 text-white shadow-soft group-hover:bg-ag-700 transition-colors">
            <Sprout className="w-5 h-5" />
          </span>
          <span className="font-display font-bold text-ag-950 leading-tight text-left">
            Smart Agriculture
            <span className="block text-[11px] font-medium text-ag-600">
              Crop & Farm Advisory
            </span>
          </span>
        </button>

        <div className="hidden md:flex items-center gap-1">
          {LINKS.map((l) => {
            const Icon = l.icon;
            const active = current === l.key;
            return (
              <button
                key={l.key}
                onClick={() => go(l.key)}
                className={`flex items-center gap-2 rounded-lg px-3.5 py-2 text-sm font-semibold transition-colors ${
                  active
                    ? 'bg-ag-600 text-white shadow-soft'
                    : 'text-ag-700 hover:bg-ag-100'
                }`}
              >
                <Icon className="w-4 h-4" />
                {l.label}
              </button>
            );
          })}
        </div>

        <button
          onClick={() => setOpen((o) => !o)}
          className="md:hidden grid place-items-center w-10 h-10 rounded-lg text-ag-700 hover:bg-ag-100"
          aria-label="Toggle menu"
        >
          {open ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
        </button>
      </nav>

      {open && (
        <div className="md:hidden border-t border-ag-100 bg-cream animate-fade-up">
          <div className="px-4 py-3 flex flex-col gap-1">
            {LINKS.map((l) => {
              const Icon = l.icon;
              const active = current === l.key;
              return (
                <button
                  key={l.key}
                  onClick={() => go(l.key)}
                  className={`flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-semibold transition-colors ${
                    active ? 'bg-ag-600 text-white' : 'text-ag-700 hover:bg-ag-100'
                  }`}
                >
                  <Icon className="w-4 h-4" />
                  {l.label}
                </button>
              );
            })}
          </div>
        </div>
      )}
    </header>
  );
}
import { Sprout, Github, Heart } from 'lucide-react';
import type { PageKey } from '@/lib/types';

export default function Footer({
  onNavigate,
}: {
  onNavigate: (p: PageKey) => void;
}) {
  return (
    <footer className="mt-20 border-t border-ag-100 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid gap-8 md:grid-cols-3">
        <div>
          <div className="flex items-center gap-2.5">
            <span className="grid place-items-center w-9 h-9 rounded-xl bg-ag-600 text-white">
              <Sprout className="w-5 h-5" />
            </span>
            <span className="font-display font-bold text-ag-950">
              Smart Agriculture
            </span>
          </div>
          <p className="mt-3 text-sm text-ag-700 max-w-xs">
            A farmer-friendly system for crop disease detection, weather
            advisory, and soil health — built as a hackathon prototype.
          </p>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            Pages
          </h4>
          <ul className="mt-3 space-y-2 text-sm">
            {[
              ['home', 'Home'],
              ['crop', 'Crop Disease Detection'],
              ['advisory', 'Farm Advisory'],
              ['soil', 'Soil Health'],
              ['dashboard', 'Farmer Dashboard'],
            ].map(([k, label]) => (
              <li key={k}>
                <button
                  onClick={() => onNavigate(k as PageKey)}
                  className="text-ag-700 hover:text-ag-600 hover:underline"
                >
                  {label}
                </button>
              </li>
            ))}
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            About this prototype
          </h4>
          <p className="mt-3 text-sm text-ag-700">
            Disease detection and weather data use clearly-labelled demo
            results. The API structure is ready for a real AI model and live
            weather service to be connected later.
          </p>
          <div className="mt-4 flex items-center gap-2 text-xs text-ag-600">
            <Github className="w-4 h-4" />
            <span>Hackathon project</span>
          </div>
        </div>
      </div>
      <div className="border-t border-ag-100 py-4 text-center text-xs text-ag-600 flex items-center justify-center gap-1.5">
        Built with <Heart className="w-3.5 h-3.5 text-ag-500" /> for farmers
      </div>
    </footer>
  );
}
import { Sprout, Github, Heart } from 'lucide-react';
import type { PageKey } from '@/lib/types';

export default function Footer({
  onNavigate,
}: {
  onNavigate: (p: PageKey) => void;
}) {
  return (
    <footer className="mt-20 border-t border-ag-100 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid gap-8 md:grid-cols-3">
        <div>
          <div className="flex items-center gap-2.5">
            <span className="grid place-items-center w-9 h-9 rounded-xl bg-ag-600 text-white">
              <Sprout className="w-5 h-5" />
            </span>
            <span className="font-display font-bold text-ag-950">
              Smart Agriculture
            </span>
          </div>
          <p className="mt-3 text-sm text-ag-700 max-w-xs">
            A farmer-friendly system for crop disease detection, weather
            advisory, and soil health — built as a hackathon prototype.
          </p>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            Pages
          </h4>
          <ul className="mt-3 space-y-2 text-sm">
            {[
              ['home', 'Home'],
              ['crop', 'Crop Disease Detection'],
              ['advisory', 'Farm Advisory'],
              ['soil', 'Soil Health'],
              ['dashboard', 'Farmer Dashboard'],
            ].map(([k, label]) => (
              <li key={k}>
                <button
                  onClick={() => onNavigate(k as PageKey)}
                  className="text-ag-700 hover:text-ag-600 hover:underline"
                >
                  {label}
                </button>
              </li>
            ))}
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            About this prototype
          </h4>
          <p className="mt-3 text-sm text-ag-700">
            Disease detection and weather data use clearly-labelled demo
            results. The API structure is ready for a real AI model and live
            weather service to be connected later.
          </p>
          <div className="mt-4 flex items-center gap-2 text-xs text-ag-600">
            <Github className="w-4 h-4" />
            <span>Hackathon project</span>
          </div>
        </div>
      </div>
      <div className="border-t border-ag-100 py-4 text-center text-xs text-ag-600 flex items-center justify-center gap-1.5">
        Built with <Heart className="w-3.5 h-3.5 text-ag-500" /> for farmers
      </div>
    </footer>
  );
}
import { Sprout, Github, Heart } from 'lucide-react';
import type { PageKey } from '@/lib/types';

export default function Footer({
  onNavigate,
}: {
  onNavigate: (p: PageKey) => void;
}) {
  return (
    <footer className="mt-20 border-t border-ag-100 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid gap-8 md:grid-cols-3">
        <div>
          <div className="flex items-center gap-2.5">
            <span className="grid place-items-center w-9 h-9 rounded-xl bg-ag-600 text-white">
              <Sprout className="w-5 h-5" />
            </span>
            <span className="font-display font-bold text-ag-950">
              Smart Agriculture
            </span>
          </div>
          <p className="mt-3 text-sm text-ag-700 max-w-xs">
            A farmer-friendly system for crop disease detection, weather
            advisory, and soil health — built as a hackathon prototype.
          </p>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            Pages
          </h4>
          <ul className="mt-3 space-y-2 text-sm">
            {[
              ['home', 'Home'],
              ['crop', 'Crop Disease Detection'],
              ['advisory', 'Farm Advisory'],
              ['soil', 'Soil Health'],
              ['dashboard', 'Farmer Dashboard'],
            ].map(([k, label]) => (
              <li key={k}>
                <button
                  onClick={() => onNavigate(k as PageKey)}
                  className="text-ag-700 hover:text-ag-600 hover:underline"
                >
                  {label}
                </button>
              </li>
            ))}
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            About this prototype
          </h4>
          <p className="mt-3 text-sm text-ag-700">
            Disease detection and weather data use clearly-labelled demo
            results. The API structure is ready for a real AI model and live
            weather service to be connected later.
          </p>
          <div className="mt-4 flex items-center gap-2 text-xs text-ag-600">
            <Github className="w-4 h-4" />
            <span>Hackathon project</span>
          </div>
        </div>
      </div>
      <div className="border-t border-ag-100 py-4 text-center text-xs text-ag-600 flex items-center justify-center gap-1.5">
        Built with <Heart className="w-3.5 h-3.5 text-ag-500" /> for farmers
      </div>
    </footer>
  );
}
import { Sprout, Github, Heart } from 'lucide-react';
import type { PageKey } from '@/lib/types';

export default function Footer({
  onNavigate,
}: {
  onNavigate: (p: PageKey) => void;
}) {
  return (
    <footer className="mt-20 border-t border-ag-100 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid gap-8 md:grid-cols-3">
        <div>
          <div className="flex items-center gap-2.5">
            <span className="grid place-items-center w-9 h-9 rounded-xl bg-ag-600 text-white">
              <Sprout className="w-5 h-5" />
            </span>
            <span className="font-display font-bold text-ag-950">
              Smart Agriculture
            </span>
          </div>
          <p className="mt-3 text-sm text-ag-700 max-w-xs">
            A farmer-friendly system for crop disease detection, weather
            advisory, and soil health — built as a hackathon prototype.
          </p>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            Pages
          </h4>
          <ul className="mt-3 space-y-2 text-sm">
            {[
              ['home', 'Home'],
              ['crop', 'Crop Disease Detection'],
              ['advisory', 'Farm Advisory'],
              ['soil', 'Soil Health'],
              ['dashboard', 'Farmer Dashboard'],
            ].map(([k, label]) => (
              <li key={k}>
                <button
                  onClick={() => onNavigate(k as PageKey)}
                  className="text-ag-700 hover:text-ag-600 hover:underline"
                >
                  {label}
                </button>
              </li>
            ))}
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold text-ag-900 uppercase tracking-wider">
            About this prototype
          </h4>
          <p className="mt-3 text-sm text-ag-700">
            Disease detection and weather data use clearly-labelled demo
            results. The API structure is ready for a real AI model and live
            weather service to be connected later.
          </p>
          <div className="mt-4 flex items-center gap-2 text-xs text-ag-600">
            <Github className="w-4 h-4" />
            <span>Hackathon project</span>
          </div>
        </div>
      </div>
      <div className="border-t border-ag-100 py-4 text-center text-xs text-ag-600 flex items-center justify-center gap-1.5">
        Built with <Heart className="w-3.5 h-3.5 text-ag-500" /> for farmers
      </div>
    </footer>
  );
}
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  html {
    scroll-behavior: smooth;
  }
  body {
    @apply bg-cream text-ag-950 font-sans antialiased;
  }
  h1, h2, h3, h4 {
    @apply font-display tracking-tight;
  }
}

@layer components {
  .btn {
    @apply inline-flex items-center justify-center gap-2 rounded-xl font-semibold transition-all duration-200 focus:outline-none focus-visible:ring-2 focus-visible:ring-ag-500 focus-visible:ring-offset-2 focus-visible:ring-offset-cream disabled:opacity-50 disabled:cursor-not-allowed;
  }
  .btn-primary {
    @apply btn bg-ag-600 text-white px-5 py-3 hover:bg-ag-700 active:scale-[0.98] shadow-soft;
  }
  .btn-secondary {
    @apply btn bg-white text-ag-700 border border-ag-200 px-5 py-3 hover:bg-ag-50 hover:border-ag-300 active:scale-[0.98];
  }
  .btn-ghost {
    @apply btn text-ag-700 px-4 py-2 hover:bg-ag-100;
  }
  .card {
    @apply bg-white rounded-2xl shadow-card border border-ag-100/70;
  }
  .input {
    @apply w-full rounded-xl border border-ag-200 bg-white px-4 py-3 text-ag-950 placeholder:text-ag-400 focus:outline-none focus:ring-2 focus:ring-ag-500 focus:border-ag-500 transition;
  }
  .label {
    @apply block text-sm font-semibold text-ag-800 mb-1.5;
  }
  .chip {
    @apply inline-flex items-center gap-1.5 rounded-full px-3 py-1 text-xs font-semibold;
  }
}

/* shimmering loading bar */
.shimmer-bg {
  background: linear-gradient(90deg, #e3f5e3 0%, #c7ebc7 50%, #e3f5e3 100%);
  background-size: 200% 100%;
}
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#43a043" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/><path d="M2 21c0-3 1.85-5.36 5.08-6"/></svg>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#43a043" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/><path d="M2 21c0-3 1.85-5.36 5.08-6"/></svg>
