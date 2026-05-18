# AI Prompt Discovery Platform — PromptVerse

Build a premium, Pinterest-inspired AI content discovery platform with a futuristic dark aesthetic, masonry grid layout, infinite scroll, detail modals, search/filtering, creator profiles, and more.

## Approach: Frontend-First with Mock Data

> [!IMPORTANT]
> **Full-stack scope vs. realistic delivery:** The prompt requests a massive full-stack system (Prisma, PostgreSQL, Redis, Clerk, UploadThing, etc.). Building all of this end-to-end would take weeks. Instead, I'll deliver a **fully functional, production-quality frontend** with:
> - All UI features working with rich mock data
> - Proper Next.js API routes structured for easy backend integration
> - Database schema defined in Prisma (ready to connect)
> - Authentication UI scaffolded (ready for Clerk integration)
> - The entire app will be **runnable and visually stunning** immediately

## Tech Stack

| Technology | Purpose |
|---|---|
| **Next.js 15** (App Router) | Framework |
| **React 19 + TypeScript** | UI + Type safety |
| **Tailwind CSS v4** | Styling (dark mode, glassmorphism) |
| **Framer Motion** | Animations |
| **Prisma** | ORM schema definition |
| **Lucide React** | Icons |

## Proposed Changes

### Phase 1: Project Scaffold

#### [NEW] Next.js 15 project initialization
- `npx -y create-next-app@latest ./ --ts --tailwind --app --src-dir --use-npm --yes`
- Install additional deps: `framer-motion`, `lucide-react`, `prisma`

---

### Phase 2: Design System & Layout

#### [NEW] `src/app/globals.css`
- Dark mode color palette (black, slate, violet, indigo, electric blue)
- Glassmorphism utilities
- Custom scrollbar styling
- Neon gradient accent classes
- Animation keyframes

#### [NEW] `src/app/layout.tsx`
- Root layout with dark theme
- Google Font (Inter / Space Grotesk)
- Global navigation bar
- Mobile bottom nav

#### [NEW] `src/components/layout/Navbar.tsx`
- Search bar with AI-powered search UI
- Logo + brand
- Category tabs
- User avatar/auth buttons
- Glassmorphism nav style

#### [NEW] `src/components/layout/MobileNav.tsx`
- Bottom navigation for mobile
- Home, Search, Upload, Collections, Profile tabs

#### [NEW] `src/components/layout/Sidebar.tsx`
- Desktop sidebar with categories, trending, filters

---

### Phase 3: Core Features — Masonry Grid + Cards

#### [NEW] `src/components/grid/MasonryGrid.tsx`
- CSS columns-based masonry layout
- Responsive breakpoints (1-4 columns)
- Infinite scroll with intersection observer
- Skeleton loader states

#### [NEW] `src/components/cards/MediaCard.tsx`
- Image/video card with:
  - Lazy-loaded thumbnail
  - Title, creator, like count
  - AI model badge (GPT Image, Midjourney, etc.)
  - Media type badge (Image/Video)
  - Hover: zoom, gradient overlay, quick action buttons
  - Save/Like buttons

#### [NEW] `src/components/cards/SkeletonCard.tsx`
- Animated skeleton loader matching card dimensions

---

### Phase 4: Detail Modal

#### [NEW] `src/components/modal/DetailModal.tsx`
- Full-screen immersive modal with backdrop blur
- Framer Motion entrance/exit animation
- Two-panel layout (media left, info right)
- Close on Escape / click outside

#### [NEW] `src/components/modal/PromptSection.tsx`
- Syntax-highlighted prompt display
- Expand/collapse
- Copy prompt button with toast feedback
- "Remix Prompt" button

#### [NEW] `src/components/modal/ModelRecommendation.tsx`
- Conditional display (image models vs video models)
- Quality score, style compatibility
- Model logos/badges

#### [NEW] `src/components/modal/MediaViewer.tsx`
- HD image/video preview
- Video autoplay
- Download & share buttons

#### [NEW] `src/components/modal/MetadataPanel.tsx`
- Resolution, aspect ratio, tags, creation date, views, likes
- CTA buttons: Generate Similar, Remix, Save, Follow

---

### Phase 5: Search & Filtering

#### [NEW] `src/components/search/SearchOverlay.tsx`
- Full-screen search overlay
- Semantic search UI
- Recent searches
- Trending prompts
- Autocomplete suggestions

#### [NEW] `src/components/filters/FilterBar.tsx`
- AI model filter chips
- Style filter (Cinematic, Anime, Realistic, etc.)
- Aspect ratio filter
- Media type toggle (Images/Videos/All)
- Sort options

---

### Phase 6: Pages

#### [NEW] `src/app/page.tsx`
- Homepage with hero section
- Trending categories
- Masonry grid with infinite scroll
- Filter bar

#### [NEW] `src/app/explore/page.tsx`
- Explore/discover page
- Category-based browsing
- Trending today section

#### [NEW] `src/app/profile/[id]/page.tsx`
- Creator profile page
- Masonry gallery of their work
- Stats (followers, views, likes)
- Collections
- AI models used

#### [NEW] `src/app/collections/page.tsx`
- User's saved collections/boards
- Grid of collection covers

---

### Phase 7: Data & Types

#### [NEW] `src/lib/types.ts`
- TypeScript interfaces for Post, User, Prompt, AIModel, Collection, Tag, etc.

#### [NEW] `src/lib/mock-data.ts`
- 30+ rich mock posts with:
  - Real AI prompt text
  - Model recommendations
  - Tags, metadata
  - Varied aspect ratios
  - Mix of image and video types
- Mock users/creators
- Mock collections

#### [NEW] `src/lib/utils.ts`
- Helper functions (formatDate, formatNumber, cn utility)

#### [NEW] `prisma/schema.prisma`
- Full database schema for: User, Post, Prompt, AIModel, Collection, Like, Comment, Tag, SavedPost, Follower

---

### Phase 8: Additional Features

#### [NEW] `src/components/ui/Toast.tsx`
- Toast notification system for copy/save feedback

#### [NEW] `src/components/ui/Badge.tsx`
- Reusable badge component for model/type indicators

#### [NEW] `src/components/ui/Button.tsx`
- Styled button variants (primary, ghost, outline, neon)

#### [NEW] `src/components/trending/TrendingSection.tsx`
- Trending prompts carousel
- Featured creators

#### [NEW] `src/components/auth/AuthModal.tsx`
- Sign in/sign up modal UI (scaffold for Clerk)

---

### Phase 9: Mobile & Polish

- Fully responsive design (mobile-first)
- Bottom navigation on mobile
- Swipe-friendly media viewer
- Touch-optimized interactions
- Performance optimization (lazy loading, virtualized grid)

## Design Specifications

### Color Palette
| Role | Color |
|---|---|
| Background | `#0a0a0f` (near black) |
| Surface | `#12121a` |
| Card | `#1a1a2e` with glassmorphism |
| Primary | `#7c3aed` (violet-600) |
| Secondary | `#6366f1` (indigo-500) |
| Accent | `#06b6d4` (cyan-500) / electric blue |
| Neon glow | `#a855f7` → `#3b82f6` gradient |
| Text primary | `#f8fafc` |
| Text secondary | `#94a3b8` |

### Typography
- Headings: **Space Grotesk** (futuristic, geometric)
- Body: **Inter** (clean, readable)

### Visual Effects
- Glassmorphism: `backdrop-blur-xl bg-white/5 border border-white/10`
- Neon accents: Gradient borders and glows
- Smooth transitions: 300ms ease
- Card hover: scale(1.02) + gradient overlay
- Modal: backdrop-blur + slide-up animation

## Verification Plan

### Automated
- `npm run build` — ensure no TypeScript/build errors
- `npm run dev` — verify dev server starts

### Visual (Browser)
- Homepage renders masonry grid with cards
- Clicking a card opens detail modal
- Copy prompt button works
- Search overlay opens/closes
- Filters work
- Mobile responsive layout
- Animations are smooth
- All hover effects work

## Open Questions

> [!NOTE]
> **Mock images:** Since we don't have a real media storage backend, I'll use high-quality placeholder images from `picsum.photos` and `placeholder.co` to simulate the AI-generated content. The grid will look realistic and beautiful with varied image sizes.

> [!NOTE]
> **Video content:** Video cards will show a play button overlay on thumbnails. Full video playback will be simulated in the detail modal.

> [!NOTE]
> **Authentication:** The auth UI will be scaffolded but not connected to a real auth provider. Login/signup modals will be present for visual completeness.
