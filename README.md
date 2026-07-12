# IEEE Student Branch - Velammal Institute of Technology

Official website and administrative portal for the IEEE Student Branch at Velammal Institute of Technology. Built with Next.js (App Router), TypeScript, CSS Modules, and Supabase.

## 🚀 Features

- **Dynamic Public Website:** Showcases upcoming events, past glimpses, society chapters, and office bearers.
- **Member Authentication:** Registration and Google OAuth sign-in powered by Supabase Auth.
- **Admin Dashboard:** Fully secure administration portal to manage:
  - Active Members & Registered Accounts
  - Upcoming and Past Events
  - Office Bearers & Staff Coordinators
  - Societies & Society Members
- **Robust Security:** Row Level Security (RLS) protects the database at the Postgres level. Custom Postgres triggers prevent privilege escalation.
- **Responsive Design:** Premium UI/UX featuring custom styling and glassmorphism components.

## 🛠 Tech Stack

- **Frontend:** [Next.js 14+](https://nextjs.org/) (React, TypeScript)
- **Styling:** CSS Modules
- **Backend & Database:** [Supabase](https://supabase.com/) (PostgreSQL, Auth, Storage)
- **Deployment:** Vercel

## ⚙️ Getting Started

### 1. Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (v18+) installed.

### 2. Clone and Install
```bash
git clone https://github.com/your-username/ieee-sb-vit.git
cd ieee-sb-vit
npm install
```

### 3. Environment Variables
Create a `.env.local` file in the root directory and add your Supabase keys:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

### 4. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the website.

## 🔒 Security Configuration
The database uses Row Level Security (RLS) to ensure that only authenticated Admins can manipulate data. It uses a custom `is_admin()` SQL function alongside a `BEFORE UPDATE` Postgres trigger to protect against unauthorized privilege escalation.

## 📄 License
This project is proprietary and intended for the Velammal Institute of Technology IEEE Student Branch.
