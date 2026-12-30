# Afsoon Multimedia

A dynamic, fully admin-managed website for **Afsoon Multimedia**, a premium wedding and portrait photography studio in Dhaka, Bangladesh. Every page, album, service, package, and setting can be updated from a secure back-office without touching code.

**Website:** https://afsoonmultimedia.com

## Features

### Public Website
- Responsive, mobile-first design (black and white editorial theme)
- Home, About, Services, Packages, Albums, Blog, Videos, Contact, and Book pages
- Album listing with category filter, in-card image slider, and detail gallery
- Blog with categories and detail pages
- YouTube video gallery with cached thumbnails
- Online booking form with confirmation email
- Client review submission (approved before publishing)
- Contact form with AJAX submit
- SEO basics: per-page titles, sitemap, and robots.txt
- Floating WhatsApp button and scroll-to-top

### Content Management
- Role-based staff access
- Manage albums, services, packages, blogs, videos, team, and testimonials
- Bookings manager with status workflow (New, Contacted, Confirmed, In Progress, Completed, Cancelled)
- Contact messages inbox
- Editable email templates for booking notifications
- Editable page content and site settings
- Show or hide the Packages page from the website

### Companion Android App
A Flutter Android app works alongside this website, using Firebase (Auth, Firestore, Cloud Functions) and Cloudinary for image storage.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x (plain PHP, MVC-style structure) |
| Database | MySQL / MariaDB (PDO) |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Email | PHPMailer (SMTP) |
| Hosting | Hostinger (Apache) |

## Project Folder Structure

```
afsoonmultimedia/
├── app/
│   ├── config/          # configuration and database connection
│   ├── core/            # core classes (auth, session, uploader...)
│   ├── helpers/         # helper functions
│   ├── lib/PHPMailer/
│   └── views/           # layouts and page templates
├── admin/               # admin panel pages
├── assets/              # css, js, uploads (album images)
├── database/migrations/ # schema.sql
├── storage/             # backups, cache, logs
├── index.php            # home page
├── album.php / albums.php
├── blog.php / packages.php
├── book.php / contact.php
├── .env                 # never commit this file
├── .htaccess
└── README.md
```

## Local Setup (XAMPP)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Clone the repository into `htdocs`:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/sadekmiadev/afsoonmultimedia.git
   ```
3. Create a database named `afsoonmultimedia_db` in phpMyAdmin and import `database/migrations/schema.sql`.
4. Create a `.env` file in the project root:
   ```env
   APP_NAME="Afsoon Multimedia"
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost/afsoonmultimedia
   APP_TIMEZONE=Asia/Dhaka

   DB_HOST=127.0.0.1
   DB_NAME=afsoonmultimedia_db
   DB_USER=root
   DB_PASS=
   ```
   Add your own mail/SMTP settings in `.env` as needed. Never commit the real `.env` file to GitHub.
5. Open http://localhost/afsoonmultimedia in your browser.
6. Log in to the admin panel from the `/admin` path with your admin account.

## About the Developer

I am **MD Sadek Mia**, a Full Stack Developer & IT Support Specialist based in Dhaka, Bangladesh. I design and build custom web applications for businesses that need a strong online presence.

This website, along with its companion Flutter Android app, was designed and developed by me, including the frontend design, backend logic, database structure, admin panel, and deployment.

**What I do:**
- Build custom web applications from scratch
- Design and develop business websites
- Create secure admin panels and content management systems
- Build Android apps with Flutter and Firebase
- Optimize websites for speed, security, and search engines
- Deploy and maintain websites on production servers

## Get in Touch

- **Website:** https://afsoonmultimedia.com
- **Email:** sadekmiadev@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/sadekmiadev/
- **GitHub:** https://github.com/sadekmiadev
- **Location:** Dhaka, Bangladesh

© 2026 MD Sadek Mia. All rights reserved.
