# 🚨 HostelSOS

An anonymous hostel complaint management system where students report issues securely and wardens manage and track them.

**Tech:** React, Vite, Supabase (Auth, Postgres, Realtime), JavaScript

## Features
- Secure student signup/login with Supabase Auth
- Submit complaints by category, with the reporter's identity hidden from wardens
- Separate Student and Warden interfaces
- Wardens update status: Pending → In Progress → Resolved
- Real-time updates via Supabase Realtime
- Row Level Security so students only see their own complaints

## Setup
1. `npm install`
2. Create a Supabase project and run `supabase/schema.sql` in the SQL editor
3. Copy `.env.example` to `.env` and add your Supabase URL and anon key
4. `npm run dev`
5. To create a warden: `update profiles set role = 'warden' where id = '<user-uuid>';`
