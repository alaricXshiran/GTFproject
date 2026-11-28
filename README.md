<!-- README for GTFproject: shown on the repo's GitHub page -->
# Garbage Spotting & Collecting System

A community web platform for keeping a city clean. Residents report garbage spots with a photo and their location on a map, and collection staff use the reported locations to plan cleanups.

> Built in 2023 with PHP and MySQL.

## Features

**Residents**
- Register and log in
- Report a garbage spot with a photo, map location (Google Maps), severity rating and description
- See and delete their own reports

**Collection staff**
- Separate staff login
- View all reported spots on a map to plan collection routes
- Red-flag urgent reports and remove ones that have been cleaned up

**Admins**
- Register staff accounts
- Publish articles and upload documents for the community
- Manage reports and uploaded files

## Tech stack

PHP · MySQL · HTML / CSS · JavaScript · Google Maps JavaScript API

## Project structure

```
GTFproject/
├── DATABASE/gtf.sql      # Database tables (users, staff, admins, reports, files)
├── index.php, log.php    # Resident register / login
├── upload.php            # Report a garbage spot
├── staff*.php, redflag.php   # Staff pages
├── admin*.php            # Admin pages
├── dbconn.php            # Database connection
├── img/, icons/          # Images
└── home.css              # Styles
```

## Run locally

You need [XAMPP](https://www.apachefriends.org/) (Apache + MySQL).

1. Copy this folder into `C:\xampp\htdocs\GTFproject`
2. Start **Apache** and **MySQL** in the XAMPP Control Panel
3. Open [phpMyAdmin](http://localhost/phpmyadmin), create a database, and import `DATABASE/gtf.sql`
4. Check the database name and login in `dbconn.php`
5. Open [http://localhost/GTFproject](http://localhost/GTFproject)

For the map to load, put your own Google Maps API key in the map script tag.

## If I built it again today

This was an early project. Today I would use prepared statements for every SQL query, hash passwords, keep the API key in a config file outside the repo, and add a single shared layout instead of repeating HTML across pages.
