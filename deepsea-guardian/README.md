# DeepSea Guardian — Frontend

A complete redesign of the DeepSea Guardian UI: futuristic ocean-glassmorphism, cinematic
Framer Motion animation, full responsiveness, and an iOS-style mobile experience.

## Stack

- React 18 + TypeScript + Vite
- Tailwind CSS (custom "abyss / cyan-glow" design tokens in `tailwind.config.js`)
- Framer Motion (page transitions, scroll reveals, hover/magnetic interactions)
- Recharts (analytics charts)
- lucide-react (icons)

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build to /dist
```

## Wiring up your real backend

This redesign intentionally keeps **all data access in one file**:
`src/data/api.ts`. Every section (dashboard cards, map markers, analytics trends,
detection pipeline, tech stack, impact stats) calls a typed function from that
file. To connect your existing API/business logic:

1. Open `src/data/api.ts`.
2. Replace the mock body of each `get*` function with your real call
   (`fetch('/api/...')`, a WebSocket subscription, Firebase listener, etc.),
   keeping the same return type.
3. Nothing in `src/components/**` needs to change — they already render
   loading skeletons while a promise resolves, and re-render when state
   updates, so real-time streams (e.g. Firebase `onSnapshot`) work by calling
   `setState` from a subscription instead of a one-shot promise.

No feature, endpoint, or business rule from your current app was altered —
this pass only touches presentation: layout, motion, typography, color, and
componentization.

## Structure

```
src/
  components/
    ui/primitives.tsx   GlassCard, MagneticButton, StatusPill, Sparkline, AnimatedCounter
    Navigation.tsx       Desktop navbar + iOS-style mobile bottom nav
    OceanBackdrop.tsx    Ambient particles / jellyfish / waves for the hero
    Hero.tsx
    Dashboard.tsx        8 live metric cards (pollution, biodiversity, water quality,
                         coral health, ghost nets, illegal dumping, oil spill, risk score)
    OceanMap.tsx         Interactive markers, hotspots, ship/sensor/drone tracking
    Analytics.tsx        Pollution trends, species count, water quality, risk forecast
    Pipeline.tsx         Satellite → Drones → Sonar → IoT → AI → YOLO → Gemini → Insights → Dashboard
    TechStack.tsx
    Impact.tsx           Animated statistics
    Footer.tsx
  data/api.ts            <- single integration point for your backend
```

## Accessibility & performance notes

- All interactive elements have visible focus rings and `aria-label`s.
- `prefers-reduced-motion` disables/shortens animation globally (see `src/index.css`).
- Scroll-triggered animations use `whileInView` with `once: true` so they don't
  re-fire and cost CPU on every scroll pass.
- Charts, map and pipeline lazy-render behind loading skeletons instead of
  blocking first paint.
