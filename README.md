# EchoChamber

A playful, lightweight micro-blog app with a dark, blocky UI. Create, view, edit, and delete short posts — all in a clean Express + EJS stack.


## ✨ Highlights
- Distinctive pixel-styled UI: crisp fonts, square buttons, dark grey theme
- Simple CRUD for posts (Create, Read, Update, Delete)
- Zero database setup — in-memory data for easy demos
- Clean routes and minimal footprint
- Fully responsive styling


## 🖥️ Tech Stack
- Node.js + Express
- EJS templates
- Vanilla CSS (custom theme in `public/style.css`)
- method-override for RESTful forms


## 🚀 Quick Start
```bash
# 1) Install dependencies
npm install

# 2) Start the server
node index.js
# or
npm start

# 3) Open in your browser
http://localhost:8080/posts
```


## 📁 Project Structure
```
REST_CLASS/
├─ index.js                 # Express app and routes
├─ package.json
├─ public/
│  └─ style.css            # Dark theme and UI styles
├─ views/
│  ├─ index.ejs            # List all posts
│  ├─ show.ejs             # Single post view
│  ├─ new.ejs              # Create post form
│  └─ edit.ejs             # Edit post form
└─ README.md               # You are here
```


## 🧭 Routes
- GET `/posts` — list all posts
- GET `/posts/new` — new post form
- POST `/posts` — create post
- GET `/posts/:id` — show a post
- GET `/posts/:id/edit` — edit form
- PATCH `/posts/:id` — update post
- DELETE `/posts/:id` — delete post

Note: Forms use `_method` query param with `method-override` to simulate PATCH/DELETE.


## 🧪 Sample Data
On server start, a few demo posts are seeded in memory so you can click around immediately.


## 🎨 Theming & UI
- Fonts: `Press Start 2P` (headings/buttons) + `VT323` (body)
- Palette: dark greys with bright green accents
- Buttons: square, chunky, bracketed labels like `[VIEW]`, `[EDIT]`
- Effects: layered borders, subtle lift on hover, pixel-corner details

To adjust the look-and-feel, edit `public/style.css`. A few handy hooks:
- Header/title: `.header`, `.header h1`, `.header p`
- Post cards: `.post`, `.post .user`, `.post .content`
- Buttons: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-success`, `.btn-danger`
- Forms: `.form-container`, `.form-group`, `.form-control`


## 🛠️ Customization
- Change app title: update the header in `views/index.ejs` (currently `ECHOCHAMBER`)
- Rename the app throughout: search/replace in `views/*.ejs` and this README
- Change port: modify `port` in `index.js` (default `8080`)


## ⚠️ Notes
- Posts are stored in memory. Restarting the server resets data. For persistence, wire up a DB and replace the `posts` array in `index.js` with proper models.
- The UI is intentionally stylized; tweak `style.css` for accessibility preferences (contrast/size).


## 📸 Screens (what you’ll see)
- Posts grid with blocky cards and `[VIEW] [EDIT] [DELETE]`
- New/Edit forms with pixel fonts and green accents
- Dark, textured background with subtle gradients


## 🤝 Acknowledgements
- Fonts: Google Fonts (`Press Start 2P`, `VT323`)


## 📜 License
MIT — free to use, modify, and share.
