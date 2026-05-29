# Next.js Error Boundary Demo

A small Next.js project demonstrating route-level error boundaries using `error.tsx` in the App Router.

## Purpose

This project shows how individual routes can handle unexpected errors without breaking the entire application.

It includes error boundaries for:

- `/profile`
- `/onboarding`

## Tech Stack

- Next.js
- React
- TypeScript
- App Router
- Tailwind CSS

## Project Structure

```text
app
├── profile
│   ├── page.tsx
│   └── error.tsx
├── onboarding
│   ├── page.tsx
│   └── error.tsx

How It Works
Each route intentionally throws an error in page.tsx.
The matching error.tsx file catches the error and displays a user-friendly fallback UI with a retry button.

Run Locally

npm install
npm run dev
Open:
http://localhost:3000/profile
http://localhost:3000/onboarding

Why This Matters

Route-level error boundaries improve reliability and user experience by preventing one broken route from affecting the whole application.

Author

Kingsley
AI Master's Student | NLP & Generative AI | Open Source Contributor