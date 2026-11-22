# Afsoon Multimedia

A dynamic, fully admin-managed website for **Afsoon Multimedia**, a premium wedding and portrait photography studio in Dhaka, Bangladesh. Every page, album, service, package and setting can be updated from a secure back-office without touching code.

| | |
|---|---|
| **Website** | https://afsoonmultimedia.com |

---

## Features

### Public website
- Responsive, mobile-first design (black and white editorial theme)
- Home, About, Services, Packages, Albums, Blog, Videos, Contact and Book pages
- Album listing with category filter, in-card image slider and detail gallery
- Blog with categories and detail pages
- YouTube video gallery with cached thumbnails
- Online booking form with confirmation email
- Client review submission (approved before publishing)
- Contact form with AJAX submit
- SEO basics: per-page titles, sitemap and robots.txt
- Floating WhatsApp button and scroll-to-top

### Content management
- Role-based staff access
- Manage albums, services, packages, blogs, videos, team and testimonials
- Bookings manager with status workflow (New, Contacted, Confirmed, In Progress, Completed, Cancelled)
- Contact messages inbox
- Editable email templates for booking notifications
- Editable page content and site settings
- Show or hide the Packages page from the website

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x (plain PHP, MVC-style structure) |
| Database | MySQL / MariaDB (PDO) |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Email | PHPMailer (SMTP) |
| Hosting | Hostinger (Apache) |

---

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
