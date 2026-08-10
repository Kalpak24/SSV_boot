# Shri Saraswati Vidyalaya (SSV) School Website

A modern, responsive, and lightweight portal for **Shri Saraswati Vidyalaya**, built using HTML5, CSS3, and Bootstrap 5. This project serves as a digital information hub for students, parents, and teachers to access class details, notice boards, and school contacts.

---

## 📸 UI Gallery & Screenshots

### 1. Home Page (Main Portal)
The homepage features a responsive navigation bar, a welcoming carousel showcasing campus ground and activities, academic highlights (Digital Classrooms, Quality Teaching, Sports), staff member listing, and contact details.
![SSV Home Page](screenshots/homepage.png)

### 2. Class-specific Portal (Class 12th Example)
Dedicated space for each standard (Class 5th through 12th) showcasing their class teacher, curriculum structure, student count, and general student lifecycle information.
![SSV Class 12th Page](screenshots/standard_12th.png)

### 3. Notice & Announcements (Exam Notice Example)
A custom board for exam schedules, timetables, sports, and other urgent updates.
![SSV Exam Notice](screenshots/exam_notice.png)

---

## ✨ Features

- **Responsive Navigation**: Access sections quickly via sticky dropdowns for school standards and notice boards.
- **Dynamic Slideshows**: Beautifully styled image carousels showcasing the school ground, events, and sports activities.
- **Class Portals (5th to 12th)**: Separate pages tailored for each educational grade.
- **Central Notice Board**: Sections dedicated to Exams, Timetables, Sports events, and other notifications.
- **Google Maps Integration**: Direct links to the physical location of the school.
- **Click-to-Call Functionality**: Directly contact Principal, Vice Principal, and Clerks from mobile devices.

---

## 🛠️ Technology Stack

- **Structure**: HTML5 (Semantic elements)
- **Styling & Components**: Bootstrap 5 (CDN)
- **Icons & Media**: Local JPG/PNG assets, SVG placeholders

---

## 🚀 Local Installation & Run Guide

To run this project locally, you can serve the files using a simple local web server. Since the links use root-relative paths (e.g. `/standard/5.html` and `/index.html`), opening files directly via the `file://` protocol in the browser might cause navigation issues.

### Option 1: Run with Python (Recommended)
If you have Python installed:
1. Open terminal/PowerShell in the project root directory.
2. Run the HTTP server:
   ```bash
   python -m http.server 8000
   ```
3. Open your browser and navigate to `http://127.0.0.1:8000/index.html`

### Option 2: Run with Node.js `http-server`
If you have Node.js installed:
1. Install and run `http-server`:
   ```bash
   npx http-server -p 8000
   ```
2. Navigate to `http://127.0.0.1:8000/index.html`

---

## 🔒 Configuration, Security & Customization

This repository is **completely sanitized** and contains **no hardcoded API keys or sensitive credentials**, making it secure to push directly to GitHub. 

However, if you want to customize contact details, maps, or external integrations, follow the instructions below:

### 1. Modifying School Contact Numbers & Map Locations
You can update contact details or integrate custom Google Maps in `index.html` around line 280:
```html
<!-- index.html lines 280-295 -->
<div style="background-color: #CBF1F5;" class="card text-center">
    <div class="card-header">
        <h3>Contact Us</h3>
        Shri Saraswati Vidyalaya, Deulgaon Sakarsha, Mehkar, Buldhana, Maharashtra, 443304<br>
        
        <!-- REPLACE the google maps link below with your school maps share link -->
        <a href="https://www.google.com/maps/@20.428027,76.6794223,145m/data=!3m1!1e3?entry=ttu">Google Map</a><br>
        
        <!-- REPLACE the phone numbers below with actual school numbers -->
        Principal :- <a href="tel:+918766769008">+91 8766769008</a><br>
        Vice Principal :- <a href="tel:+918766769008">+91 8766769008</a><br>
        Clerk :- <a href="tel:+918766769008">+91 8766769008</a>
    </div>
</div>
```

### 2. Integrating Google Maps Embed API (Optional Key Needed)
If you wish to embed an interactive Google Maps iframe directly into the page (which requires a Google Maps Embed API key), replace the simple map link with the following structure:
1. Get a Google Maps Embed API Key from the Google Cloud Console.
2. Embed the iframe:
   ```html
   <iframe
     width="600"
     height="450"
     style="border:0"
     loading="lazy"
     allowfullscreen
     referrerpolicy="no-referrer-when-downgrade"
     src="https://www.google.com/embed/v1/place?key=YOUR_API_KEY_HERE&q=Shri+Saraswati+Vidyalaya,Deulgaon+Sakarsha">
   </iframe>
   ```
   > ⚠️ **Warning**: Never commit your raw `YOUR_API_KEY_HERE` directly to public GitHub repositories. Use config files or replace it with env variables if rendering through a backend template engine.

---

## 📂 Project Structure
```text
SSV_boot/
├── index.html            # Main Landing Page
├── README.md             # Project Documentation (This file)
├── screenshots/          # Showcase images of the application UI
│   ├── homepage.png
│   ├── standard_12th.png
│   └── exam_notice.png
├── notice/               # Notice board modules
│   ├── exam.html
│   ├── timetable.html
│   ├── sport.html
│   └── other.html
├── standard/             # Portals for grade standards 5th to 12th
│   ├── 5.html
│   ├── ...
│   ├── 12.html
│   └── 5 data/           # Asset images specific to standard class portals
└── img/                  # Common visual assets (Classrooms, grounds, staff profiles)
    ├── Ground/
    ├── feature/
    └── vector/
```
