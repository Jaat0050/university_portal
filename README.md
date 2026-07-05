# University Examination Results & Administration Portal

A modern, responsive, and lightweight web-based portal for managing and publishing university examination results. This project uses a serverless architecture, integrating a high-performance **HTML5/CSS3/Vanilla JavaScript** frontend with a **Supabase** backend for seamless database operations.

---

## 🌟 Key Features

### 1. Student Search & Result View (`/results`)
* **Minimalist Search Interface**: A beautifully designed search box for students to input their enrollment/roll numbers.
* **Official Grade Sheets**: Displays comprehensive student academic information, including grades, total/obtained marks, percentage, SGPA, and status badges.
* **Print-Ready Transcripts**: Custom CSS print stylesheets optimized for printing clean, official physical grade sheets or saving them as PDFs.
* **Dynamic Animations**: Smooth transitions, loading states, and form error indicators.

### 2. Admin Management Dashboard (`/add_student_data`)
* **Full CRUD Operations**: Create, read, update, and delete student records directly from a user-friendly UI.
* **Live Record Table**: Displays recently added and modified student records in real time.
* **Data Validation**: Client-side validation for marks, dates, SGPAs, and enrollment numbers to prevent bad writes.
* **Interactive Modals**: Seamless editing flow utilizing interactive modals without page refreshes.

### 3. Serverless Integration (`config.js`)
* Centralized, project-wide configuration for Supabase credentials.
* Zero-dependency API communication using native JavaScript `fetch` calls.

---

## 📂 Project Structure

```bash
university_portal/
├── config.js                 # Central Supabase API configuration file
├── README.md                 # Project documentation
├── add_student_data/         # Admin Management Application
│   └── index.html            # Admin dashboard interface and logic
└── results/                  # Student Search & Transcript Portal
    ├── index.html            # Search & result page markup/script
    ├── style.css             # Search page & print styles
    └── assets/               # Image assets and illustrations
        ├── bg_illustration.png
        └── header_banner.png
```

---

## ⚡ Setup & Installation

### Step 1: Configure Supabase Database
To run this application, you need a free Supabase project.

1. Go to [Supabase](https://supabase.com/) and create a new project.
2. Open the **SQL Editor** from your project dashboard and run the following script to create the `students` table:

```sql
-- Create the students table
create table students (
  id uuid default gen_random_uuid() primary key,
  roll_no text unique not null,
  student_name text not null,
  father_name text not null,
  mother_name text not null,
  dob date not null,
  course_name text not null,
  session_year text not null,
  semester text not null,
  total_marks integer not null,
  obtained_marks integer not null,
  sgpa numeric(3, 2) not null,
  result_status text not null default 'PASS',
  university_name text not null default 'Global Tech University',
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- Create a search index on roll_no for lightning-fast queries
create index idx_students_roll_no on students(roll_no);
```

3. **Configure Row Level Security (RLS)**:
   By default, newly created tables in Supabase block all traffic. To allow your client-side code to query and update student data:
   * Go to **Database** -> **Policies** on your Supabase dashboard.
   * Enable RLS on the `students` table.
   * Create a **Select Policy**: Allow read access to all users (public).
   * Create **Insert/Update/Delete Policies**: For testing purposes, you can configure these to allow operations with the `anon` key, or restrict access based on authenticated roles.

### Step 2: Configure your API Credentials
1. In the Supabase dashboard, go to **Project Settings** -> **API**.
2. Copy your **Project URL** and your **anon/public API key**.
3. Open [config.js](file:///Users/mukund/Documents/Freelance/university_portal/config.js) in your text editor and update the fields:

```javascript
const SUPABASE_CONFIG = {
    URL: "YOUR_SUPABASE_PROJECT_URL",
    ANON_KEY: "YOUR_SUPABASE_ANON_KEY"
};
```

### Step 3: Run the Portal Locally
Since the portal is built using standard static web assets, you do not need complex build steps or installations:
* Open `results/index.html` in any web browser to access the results search portal.
* Open `add_student_data/index.html` to manage student records.
* For optimal security and to prevent cross-origin issues during database fetching, use a local server extension (e.g., Live Server in VS Code, or python: `python3 -m http.server 8000`).

---

## 🛠️ Built With
* **HTML5** & **CSS3** (incorporating Google Fonts: Outfit and Inter).
* **Vanilla ES6+ JavaScript** (No external frameworks, libraries, or heavy packages).
* **Supabase REST API** (PostgreSQL backend).
