# Quiz Bot UI

A **React + Vite** web application for managing article links for the Quiz Bot.  
The UI allows admins to curate articles and review user suggestions, while non-admin users can submit article suggestions.

---

## Features

- **Google Authentication**
  - Admins log in via Google Auth to manage articles.
  - Non-admin users can log in and suggest new articles.

- **Two-column Dashboard**
  - **Left Column** → Admin-added articles.
  - **Right Column** → User-suggested articles with `pending` / `reviewed` status.

- **Article Workflow**
  - Users can suggest article links.
  - Admins review suggestions and mark them as `reviewed`.
  - Reviewed suggestions join the daily quiz cycle, alternating with admin articles.

- **Supabase Integration**
  - Centralized database shared with the Quiz Bot.
  - Tables: `articles`, `users`.

---

## Tech Stack

- **Frontend**: React + Vite  
- **Auth**: Google Auth (OAuth2)  
- **Database**: Supabase (PostgreSQL)  
- **Deployment**: Vercel / Netlify  

---

## Installation & Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-org/quiz-bot-ui.git
   cd quiz-bot-ui

