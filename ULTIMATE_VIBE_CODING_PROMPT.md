# ULTIMATE VIBE CODING PROMPT

## Core Philosophy

**"Compressed Excellence"** - Maximum visual impact with minimum code complexity.

This codebase embodies the principle of **declarative simplicity**: every line serves a visual or performance purpose. There's no abstraction for abstraction's sake—every layer directly contributes to the end-user experience.

### The Three Pillars:
1. **Scroll-Driven Storytelling** - Animations react to user scroll position, creating an immersive narrative flow
2. **GPU-First Performance** - Every animation is offloaded to the compositor layer via transforms and opacity
3. **Data-Content Separation** - Visual structure and actual content are completely decoupled

### The "Vibe" Formula:
```
Smoothness = Lenis(scroll) + GSAP(animations) + Tailwind(styling) + React(structure)
```

---

## Architecture Rules

### 1. Single-Page Section Architecture
```
App.tsx
├── Hero Section (full viewport, parallax layers)
├── Video Showcase Section (immersive media)
├── Collection Section (product grid)
├── Services Section (feature cards)
├── About Section (asymmetric gallery)
├── Testimonials Section (social proof)
├── Contact Section (conversion)
└── Footer (navigation/legal)
```

### 2. Component Independence
- Each section is a self-contained component with its own:
  - Refs for animation targets
  - useEffect for GSAP context setup
  - ScrollTrigger instances with proper cleanup
  - Zero props (pulls from centralized content config)

### 3. Animation Context Pattern
```typescript
useEffect(() => {
  const ctx = gsap.context(() => {
    // All GSAP animations scoped to this section
    ScrollTrigger.create({...});
  }, sectionRef); // Scoping container
  
  return () => ctx.revert(); // Automatic cleanup
}, []);
```

### 4. Dependency Hierarchy
```
React (structure) 
  └── Lenis (smooth scroll foundation)
       └── GSAP + ScrollTrigger (animation engine)
            └── Tailwind (styling)
                 └── Three.js (3D, code-split)
```

---

## Code Structure Template

```
src/
├── main.tsx                 # Entry point
├── App.tsx                  # Section composition only
├── content/
│   └── siteContent.ts       # ALL text, images, links
├── hooks/
│   └── useSmoothScroll.ts   # Lenis + GSAP ticker sync
├── sections/
│   ├── Hero.tsx
│   ├── VideoShowcase.tsx
│   ├── Collection.tsx
│   ├── Services.tsx
│   ├── About.tsx
│   ├── Testimonials.tsx
│   ├── Contact.tsx
│   └── Footer.tsx
├── components/
│   ├── ui/                  # shadcn/ui components
│   └── shared/              # Reusable elements
└── lib/
    └── utils.ts             # cn() and helpers
```

### File Naming Convention:
- Sections: `PascalCase.tsx` (Hero, VideoShowcase)
- Hooks: `camelCase.ts` with `use` prefix
- Content: `camelCase.ts` with clear domain names
- Utilities: `camelCase.ts`

---

## Performance Patterns

### 1. GPU-Accelerated Properties Only
```css
/* ✅ GOOD - Compositor-only properties */
transform: translateY(50%);
opacity: 0.5;

/* ❌ AVOID - Triggers layout/paint */
top: 50%;
height: 100px;
```

### 2. Will-Change Hints
```tsx
<div className="will-change-transform">
  {/* Elements that will be animated */}
</div>
```

### 3. ScrollTrigger Efficiency
```typescript
// Scrub for smooth parallax (no callbacks)
ScrollTrigger.create({
  trigger: ref.current,
  start: "top bottom",
  end: "bottom top",
  scrub: 1.2, // Smooth catch-up
});

// Once-triggered reveals (fire and forget)
ScrollTrigger.create({
  trigger: ref.current,
  start: "top 80%",
  onEnter: () => { /* animate in */ },
  once: true, // No re-triggers
});
```

### 4. Code Splitting for Heavy Dependencies
```typescript
// ✅ Dynamic import for Three.js
const OrbitControls = lazy(() => import('./OrbitControls'));

// Vite will create separate chunks automatically
```

### 5. Image Loading Strategy
```tsx
// Hero image - eager (above the fold)
<img src={heroImage} loading="eager" />

// Below-fold images - lazy
<img src={galleryImage} loading="lazy" />
```

### 6. Lenis + GSAP Ticker Sync
```typescript
const lenis = new Lenis();
gsap.ticker.add((time) => {
  lenis.raf(time * 1000);
});
gsap.ticker.lagSmoothing(0);
```

---

## Component Patterns

### Section Component Template
```tsx
function SectionName() {
  const sectionRef = useRef<HTMLElement>(null);
  const titleRef = useRef<HTMLDivElement>(null);
  const contentRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      // Title reveal
      ScrollTrigger.create({
        trigger: titleRef.current,
        start: "top 85%",
        onEnter: () => {
          gsap.fromTo(titleRef.current,
            { y: 60, opacity: 0 },
            { y: 0, opacity: 1, duration: 1, ease: "power3.out" }
          );
        },
        once: true,
      });

      // Content parallax
      gsap.fromTo(contentRef.current,
        { yPercent: -5 },
        {
          yPercent: 5,
          ease: "none",
          scrollTrigger: {
            trigger: sectionRef.current,
            start: "top bottom",
            end: "bottom top",
            scrub: 1.5,
          },
        }
      );
    }, sectionRef);

    return () => ctx.revert();
  }, []);

  return (
    <section ref={sectionRef} id="section-id" className="relative w-full py-24 md:py-32">
      <div ref={titleRef} className="opacity-0">
        {/* Title content */}
      </div>
      <div ref={contentRef} className="will-change-transform">
        {/* Main content */}
      </div>
    </section>
  );
}
```

### Animation Patterns Library
```typescript
// Reveal from bottom
{ y: 60, opacity: 0 } → { y: 0, opacity: 1, duration: 1, ease: "power3.out" }

// Staggered list reveal
{ y: 80, opacity: 0 } → { y: 0, opacity: 1, stagger: 0.12, ease: "power3.out" }

// Clip-path reveal (cinematic)
{ clipPath: "inset(100% 0% 0% 0%)" } → { clipPath: "inset(0% 0% 0% 0%)", duration: 1.4, ease: "power4.inOut" }

// Scale + rotate for images
{ scale: 1.35, rotate: 3 } → { scale: 1.1, rotate: 0, duration: 1.8, ease: "power3.out" }

// Parallax (always scrubbed)
{ yPercent: -5 } → { yPercent: 5, scrub: 1.5 }
```

---

## State & Data Flow

### 1. Minimal State Philosophy
```typescript
// ❌ AVOID - Overusing state
const [isVisible, setIsVisible] = useState(false);
const [scrollProgress, setScrollProgress] = useState(0);

// ✅ PREFER - Refs + GSAP handles it
const elementRef = useRef(null);
// GSAP/ScrollTrigger manages visibility internally
```

### 2. Centralized Content Configuration
```typescript
// content/siteContent.ts
export const heroContent = {
  backgroundText: "VELVET",
  heroImage: "/hero-car.png",
  overlayText: "Driven by Excellence",
  brandName: "VELVET MOTORS",
  navLinks: [
    { label: "Collection", href: "#collection" },
    { label: "Services", href: "#services" },
  ],
};

export const servicesContent = {
  subtitle: "WHAT WE OFFER",
  title: "Premium Services",
  services: [
    { icon: "wrench", title: "Maintenance", description: "..." },
  ],
};
```

### 3. No Prop Drilling
```typescript
// ❌ AVOID
<Hero content={heroContent} />

// ✅ PREFER - Direct import in component
import { heroContent } from "@/content/siteContent";
```

### 4. UI State via CSS/GSAP
```typescript
// Video player controls visibility
const [showControls, setShowControls] = useState(false);

// Use CSS transitions for simple hover states
className={`transition-opacity duration-300 ${showControls ? 'opacity-100' : 'opacity-0'}`}
```

---

## Code Style Guide

### Tailwind Class Organization
```tsx
// Order: position → display → size → spacing → typography → colors → effects → responsive
className="
  absolute inset-0           // Position
  flex items-center          // Display
  w-full h-screen            // Size
  py-24 px-6                 // Spacing
  text-xl font-bold          // Typography
  text-white bg-forest-dark  // Colors
  opacity-90 shadow-lg       // Effects
  md:py-32 lg:text-2xl       // Responsive
"
```

### GSAP Conventions
```typescript
// Animation targets: always ref.current
gsap.fromTo(elementRef.current, {...}, {...});

// Duration: 0.7-1.8 seconds for reveals
// Stagger: 0.1-0.15 for lists
// Ease: power3.out (smooth), power4.inOut (dramatic)

// Always use context for cleanup
const ctx = gsap.context(() => {}, scopeRef);
return () => ctx.revert();
```

### Naming Conventions
```typescript
// Refs
const sectionRef = useRef<HTMLElement>(null);
const titleRef = useRef<HTMLDivElement>(null);
const cardsRef = useRef<HTMLDivElement>(null);

// ScrollTrigger arrays for batch cleanup
const triggers: ScrollTrigger[] = [];
triggers.push(ScrollTrigger.create({...}));
// Cleanup: triggers.forEach(t => t.kill());

// Content objects
export const heroContent = {...};    // PascalCase section + "Content"
export const siteMetadata = {...};   // Descriptive camelCase
```

### Color Palette (Custom Theme)
```typescript
// tailwind.config.js
colors: {
  'forest-dark': '#0d1310',
  'forest-mid': '#1a2420',
  'off-white': '#f4f4f4',
  'soft-black': '#1a1a1a',
}

// Usage with opacity
className="bg-forest-dark text-white/90 border-white/10"
```

---

## Example Implementation

### Complete Section Example
```tsx
import { useRef, useEffect } from 'react';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { servicesContent } from '@/content/siteContent';

gsap.registerPlugin(ScrollTrigger);

export function Services() {
  const sectionRef = useRef<HTMLElement>(null);
  const headingRef = useRef<HTMLDivElement>(null);
  const cardsRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      // Heading reveal
      ScrollTrigger.create({
        trigger: headingRef.current,
        start: 'top 85%',
        onEnter: () => {
          gsap.fromTo(headingRef.current,
            { y: 60, opacity: 0 },
            { y: 0, opacity: 1, duration: 1, ease: 'power3.out' }
          );
        },
        once: true,
      });

      // Cards stagger reveal
      const cards = cardsRef.current?.querySelectorAll('.service-card');
      if (cards) {
        ScrollTrigger.create({
          trigger: cardsRef.current,
          start: 'top 78%',
          onEnter: () => {
            gsap.fromTo(cards,
              { y: 60, opacity: 0 },
              { y: 0, opacity: 1, duration: 0.9, stagger: 0.12, ease: 'power3.out' }
            );
          },
          once: true,
        });
      }
    }, sectionRef);

    return () => ctx.revert();
  }, []);

  return (
    <section
      ref={sectionRef}
      id="services"
      className="relative w-full py-24 md:py-32 bg-forest-dark"
    >
      <div className="max-w-7xl mx-auto px-6 md:px-12">
        <div className="grid md:grid-cols-2 gap-12 md:gap-16 items-start">
          
          {/* Heading */}
          <div ref={headingRef} className="opacity-0">
            <p className="text-white/50 text-sm font-body uppercase tracking-widest mb-4">
              {servicesContent.subtitle}
            </p>
            <h2 className="text-4xl md:text-5xl lg:text-6xl font-sans font-bold text-white tracking-tight">
              {servicesContent.title}
            </h2>
          </div>

          {/* Cards */}
          <div ref={cardsRef} className="space-y-4">
            {servicesContent.services.map((service, index) => (
              <div
                key={index}
                className="service-card p-6 bg-white/5 backdrop-blur-sm border border-white/10 rounded-xl opacity-0"
              >
                <h3 className="text-xl font-semibold text-white mb-2">
                  {service.title}
                </h3>
                <p className="text-white/70">
                  {service.description}
                </p>
              </div>
            ))}
          </div>

        </div>
      </div>
    </section>
  );
}
```

---

## Secret Sauce: What Makes It Feel Premium

### 1. **Layered Depth Perception**
```tsx
// Background layer (slow parallax)
<div className="absolute inset-0 will-change-transform" style={{ yPercent: progress * 20 }}>
  <h1 className="text-[16vw] text-white/10">VELVET</h1>
</div>

// Midground layer (medium parallax)
<div className="relative z-10 will-change-transform" style={{ yPercent: progress * 50 }}>
  <img src={heroImage} />
</div>

// Foreground layer (fixed or slight counter-parallax)
<nav className="fixed top-0 z-50">...</nav>
```

### 2. **Cinematic Reveal Timing**
```typescript
// Fast start, slow finish for elegance
ease: "power3.out"    // Most reveals
ease: "power4.inOut"  // Clip-path reveals (dramatic)

// Stagger creates rhythm
stagger: 0.12  // Comfortable reading pace
```

### 3. **Opacity as the Ultimate Transition**
```css
/* Everything fades in - never pops */
.element {
  opacity: 0;
  transition: opacity 0.3s ease;
}
.element.visible {
  opacity: 1;
}
```

### 4. **Subtle Interactive Feedback**
```tsx
className="transition-all duration-300 hover:scale-105 hover:shadow-lg active:scale-95"
```

### 5. **Noise Texture for Depth**
```tsx
// SVG noise overlay at ~3% opacity
<div className="absolute inset-0 opacity-[0.03]" style={{
  backgroundImage: `url("data:image/svg+xml,...")`,
}} />
```

### 6. **Video as Hero**
- Full viewport coverage
- Black bars top/bottom for cinematic ratio
- Controls appear on hover, fade on idle
- Auto-pause when out of viewport

---

## Why This Approach Works

### 1. **Zero Layout Thrashing**
All animations use `transform` and `opacity` only, meaning the browser never recalculates layout during animations. This is why scrolling feels "buttery."

### 2. **Predictable Cleanup**
Every `useEffect` returns a cleanup function. GSAP's `context().revert()` kills all ScrollTriggers and animations created within that scope automatically.

### 3. **Scroll as the Timeline**
Instead of time-based animations, scroll position drives animation progress via `scrub`. This makes the experience feel responsive rather than "playing at you."

### 4. **Content Externalization**
All text lives in one file. This means:
- Designers can update copy without touching components
- Localization is trivial
- No hunting through JSX for strings

### 5. **Tailwind's Atomic CSS**
No custom CSS files to maintain. Every style is a utility class, making components self-documenting and easy to modify.

---

## How This Differs from Standard Practices

| Standard Practice | This Codebase |
|-------------------|---------------|
| CSS animations/transitions | GSAP for everything |
| `useState` for visibility | Refs + ScrollTrigger |
| Props for content | Direct imports |
| Page-based routing | Single-page sections |
| CSS-in-JS (styled-components) | Tailwind utilities |
| React Spring/Framer Motion | GSAP + ScrollTrigger |
| Intersection Observer API | ScrollTrigger (more powerful) |
| Manual cleanup | GSAP context auto-cleanup |

---

## Usage Instructions

When using this prompt to guide AI assistants:

1. **Always establish Lenis first** - It's the foundation for smooth scroll
2. **Use GSAP context for all animations** - Ensures proper cleanup
3. **Prefer ScrollTrigger over manual scroll listeners** - More performant
4. **Keep components "dumb"** - Logic in hooks, content in config files
5. **Test on 60fps target** - If animations stutter, check for layout-triggering properties
6. **Lazy load heavy assets** - Three.js, videos, large images

This prompt captures the essence of building performant, visually stunning React applications with a focus on scroll-driven experiences.
