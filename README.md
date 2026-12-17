# dexterPortFolio

A hand-coded personal portfolio landing page from 2015, themed around the cartoon character Dexter and built with plain HTML and CSS.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-ready-777BB4?logo=php&logoColor=white)

## Overview

This was an early attempt at a personal portfolio site. It was written from scratch with no CSS framework, using custom web fonts and illustrated artwork. The February 2015 commits finish the front end to match the planned design. The page is saved as `index.php` so that a PHP backend (for example, for the contact form) could be added later, but it has no PHP logic yet.

## Features

- Hero section with name, tagline, illustrated character artwork and a navigation bar (Home, Projects, Academics, Resume, About)
- Project showcase with five hoverable project panels, plus a call-to-action block
- Contact section with a name / email / message form (front end only)
- Custom typography loaded with `@font-face`, and hover effects in pure CSS

## Tech Stack

| Area | Technology |
|---|---|
| Markup | HTML5 (served as `index.php`) |
| Styling | Hand-written CSS3, `@font-face` web fonts |
| Hosting | Any PHP-capable web server (e.g. Apache / XAMPP) |

## Project Structure

```
index.php     page markup
style.css     layout, typography, hover effects
fonts/        custom display fonts
images/       character artwork and UI graphics
```

## Getting Started

Copy the folder into your web server's document root (for example `xampp/htdocs/dexterPortFolio`) and open `http://localhost/dexterPortFolio/`. You can also run `php -S localhost:8000` inside the folder.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
