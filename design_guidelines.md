# MindFlow - AI Journal Design Guidelines

## Design Approach
**Reference-Based Approach**: Inspired by modern productivity tools (Notion, Linear) with dark-themed aesthetics and calm, focused interfaces. Emphasis on minimalism, generous whitespace, and smooth user experience.

## Core Aesthetic
- **Dark theme** with gradient backgrounds to create visual separation between sidebar and main content
- Clean, minimalist design with soft shadows and rounded elements
- Calm, focused atmosphere optimized for reflection and writing
- Desktop-first layout (1440px width)

## Typography
- **Primary Font**: Inter or SF Pro (sans-serif)
- **Hierarchy**:
  - Page titles: 32px, semibold
  - Section headers: 24px, medium
  - Body text: 16px, regular
  - Labels/metadata: 14px, regular
  - Small text/captions: 12px, regular
- **Text Colors**: Slate gray (#334155) for primary text, lighter variations for secondary content

## Color System
- **Primary**: Lavender (#8A7BE9) - used for CTAs, active states, and key interactive elements
- **Accent**: Sky Blue (#CFE8FF) - used for highlights, hover states, and secondary actions
- **Background**: Dark theme with gradient backgrounds separating sidebar from main content area
- **Mood Chart**: Lavender accent for data visualization

## Layout & Spacing
- **Spacing Scale**: Use Tailwind units of 2, 4, 6, and 8 (p-2, p-4, p-6, p-8, etc.)
- **Card Padding**: p-6 to p-8
- **Section Spacing**: py-8 to py-12
- **Border Radius**: 8-12px for cards, inputs, and buttons
- **Shadows**: Subtle, soft shadows for depth (avoid harsh shadows)

## Component Library

### Navigation
- **Fixed left sidebar** with gradient background separation
- Icons + labels for: Dashboard, Journal, Mood Analytics, Settings
- Active state: lavender highlight
- Maintains fixed position across all screens

### Dashboard Components
- Welcome header with today's date
- Today's mood display (emoji + label)
- AI summary card (1-2 sentences)
- Weekly mood trend line chart
- Floating "+ New Entry" button (top-right, lavender background)

### Journal Entry Screen (Critical Integration)
- **Large centered text editor** with placeholder "Write about your day…"
- **Integrated mood selector**: 6 emoji cards in horizontal grid (Happy, Sad, Angry, Anxious, Neutral, Excited)
- **Energy level slider bar**: Horizontal slider beneath mood selector
- Auto-summary toggle switch
- Voice note recording option (secondary action)
- Save button (bottom-right, lavender)
- **AI summary panel**: Right-side panel showing auto-generated summary and suggested actions after save

### Mood Selector (Inline Component)
- 6 emoji cards: Happy 😊, Sad 😢, Angry 😠, Anxious 😰, Neutral 😐, Excited 🤩
- Grid layout with selectable cards
- Selected state: lavender border/background
- Clean, rounded card design (12px radius)

### Energy Level Bar
- Horizontal slider component
- Scale from "Low Energy" to "High Energy"
- Lavender accent for active slider position
- Minimal, clean aesthetic

### Journal Timeline
- Vertical list of entry cards
- Each card includes: date, mood emoji, one-line summary, keyword chips
- Keyword chips: small rounded pills with sky blue background
- Hover actions: Edit and Delete icons
- Empty state: soft illustration with encouraging message

### Analytics Page
- Weekly/Monthly toggle switch
- Mood sparkline chart (lavender line)
- Keyword frequency visualization (bar or bubble chart)
- "AI Insights" card with suggested actions
- Minimalist cards with subtle borders

### Settings Page
- Profile information section
- Toggle: "Local-only mode" vs "Cloud backup"
- Daily reminder toggle
- Export data button (JSON format)
- "Re-run AI processing" action button

## Card Design Pattern
- Rounded rectangles (8-12px radius)
- Subtle border or soft shadow
- Adequate padding (p-6 or p-8)
- Dark background with slight contrast from main background
- Gradient or subtle texture allowed

## Interactive States
- **Hover**: Slight elevation, lavender accent glow
- **Active/Selected**: Lavender border or background
- **Disabled**: Reduced opacity (40-50%)
- **Focus**: Lavender outline ring

## Data Visualization
- Clean, minimalist charts
- Lavender as primary chart color
- Sky blue for secondary data series
- Smooth curves and rounded corners
- Clear axis labels and legends

## Iconography
- Use Heroicons (outline style for sidebar, solid for actions)
- Consistent 20-24px size for navigation
- 16-20px for inline actions
- Minimal, clean aesthetic matching overall design

## Grid & Alignment
- Consistent grid system with proper alignment
- All UI elements aligned to 4px or 8px grid
- Maintain visual rhythm throughout screens

## Special Features
- **Gradient backgrounds**: Subtle gradients to separate sidebar from main content
- **Confirmation toasts**: Small, elegant notifications after actions
- **Smooth transitions**: Fade-ins and subtle animations for state changes (keep minimal)
- **Empty states**: Soft illustrations with encouraging copy

## Images
No hero images required. Focus on functional UI elements, data visualizations, and emoji-based mood indicators. Use subtle illustrations only for empty states.