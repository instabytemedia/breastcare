# BreastCare

> Empowering Women's Health

BreastCare is a personalized breast health app designed for women with smaller breast sizes, providing tailored advice on bra fitting, breast exercises, and overall wellness. The app offers a community feature to connect with experts and like-minded women. By focusing on this specific demographic, BreastCare fills a gap in the market and caters to the unique needs of its users.

## Features

- Bra size calculator
- Breast exercise routines
- Community forum

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth
- **Styling:** Tailwind CSS
- **Language:** TypeScript

## Getting Started

1. Clone this repository
2. Copy `.env.example` to `.env.local` and fill in your credentials
3. Run `npm install`
4. Run `npm run dev`

## Project Structure

```
├── app/                  # Next.js App Router pages
├── components/           # React components
├── lib/                  # Utilities and helpers
├── supabase/            # Database schema
└── INSTRUCTIONS.md      # Detailed build guide for AI assistants
```

## Database

This project uses 2 main entities:
- **User**: A registered user of the platform
- **BraRecommendation**: A personalized bra recommendation for a user

## Build Instructions

For detailed step-by-step build instructions, see [`INSTRUCTIONS.md`](./INSTRUCTIONS.md).

This file contains comprehensive guidance for building this project with AI coding assistants like Claude Code, Cursor, or Windsurf.

---

*Generated with [Claudery](https://claudery.io) - AI-powered blueprint generator*
