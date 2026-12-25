# 🌶️ Chaska

A scroll-animated website for a pure vegetarian Indian restaurant in Bodakdev, Ahmedabad.

> **Demo project:** the phone number, email, address and domain are placeholders.

## ✨ Features

- **Scroll-controlled video intro** that walks you into the restaurant
- **Cheese aloo paratha breakdown**, where the plate and sides separate as you scroll
- **Flying chillies** across the screen when you reach the footer
- **Glass navbar** with a sliding highlight and scroll progress line
- **Image reveals** (wipe and other scroll effects)
- **Thali wheel**, filterable menu and photo viewer
- **Table request form** that prepares a WhatsApp or email message
- **Responsive** layout with a Call / Book bar on mobile
- **Reduced-motion support** for people who turn animations off
- **SEO basics:** meta tags, structured data, sitemap and robots.txt

## 🛠️ Built with

HTML, CSS and vanilla JavaScript. No frameworks and no build step. Fonts are Fraunces and Figtree from Google Fonts.

## 🚀 Run locally

```bash
git clone https://github.com/<your-username>/chaska-website.git
cd chaska-website
python -m http.server 8000
```

Then open `http://localhost:8000`.

## 📁 Structure

```
├── index.html      # main page (styles and scripts included)
├── motion.html     # extra motion page
├── img/            # images and videos
├── sitemap.xml
├── robots.txt
└── llms.txt
```

## ⚙️ Customise

1. Set `PHONE`, `WHATSAPP` and `EMAIL` in the script inside `index.html`.
2. Replace the same placeholder details where they appear in the page text and links.
3. Replace `www.chaska.example` with your domain.
4. Swap the images in `img/` with your own, keeping the same file names.

## 📌 Note

The table request form has no backend. It only prepares a message for the visitor to send.
