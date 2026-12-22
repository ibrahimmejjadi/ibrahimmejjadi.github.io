# 🖥️ Ibrahim MEJJADI: Portfolio

A dark, terminal-themed personal portfolio built with vanilla HTML, CSS, and JavaScript: no frameworks, no build tools, just raw code and a gold-on-black aesthetic that matches the "student turning into engineer" story.

---

## 👀 How to Open It

**Option 1: Just visit it (fastest):**
```
https://ibrahimmejjadi.github.io/
```
[🚀 **Open the portfolio**](https://ibrahimmejjadi.github.io/)

No download, no setup, it's live.

**Option 2: Run it locally:**
```bash
git clone https://github.com/ibrahimmejjadi/ibrahimmejjadi.github.io.git
cd ibrahimmejjadi.github.io
start index.html        # Windows (macOS: open, Linux: xdg-open)
```
No build step, no `npm install`. Just open the file directly: double-click it, or use the VS Code "Live Server" extension for auto-reload while editing.

---

## 🧭 Sections

```
Home          → intro, tagline, blinking cursor, and a stats strip
Projects      → 7 cards: Danger Maze, Food Collector, File Organizer,
                Julia Chatbot, Quiz Web App, TCP Access Control,
                Presentation Hub (built with AI)
Skills        → grid of core skills
Certificates  → IELTS, Game Code Arena Hackathon, Python Pro (1st and 2nd year),
                Audio-Visual Workshop
Experience    → Hercules Group MA (2 roles), MindCraft
Education     → CMC Tangier, Baccalaureate
Languages     → Arabic, English, French, Dutch
Contact       → GitHub, LinkedIn, Email: one click away
```

Navigation is sticky at the top and smooth-scrolls to its sections: click `PROJECTS` in the nav bar and watch the page glide down instead of jump.

---

## 🎨 Design System

| Element | Value | Why |
|---|---|---|
| Background | `#080810` | Near-black, easier on the eyes than pure black, keeps the gold accent readable |
| Accent | `#c9a84c` | Gold, used sparingly (tag lines, borders, hover states) so it stays an *accent*, not a dominant color |
| Font | `Courier New` (monospace) | Reinforces the "terminal / infrastructure student" identity |
| Animations | `fadeUp`, `blink`, `slideIn` | Subtle entrance motion: sections fade up on load, the cursor blinks like a real terminal, the divider line draws itself in |

---

## 🛠️ Built With

- HTML5: semantic structure
- CSS3: Grid layout for project/skill cards, custom `@keyframes` animations, no framework
- Vanilla JavaScript: a canvas grid in the background that lights up around the cursor, and smooth scrolling via `scrollIntoView()`
- Font Awesome: icon set for GitHub / LinkedIn / Email contact links

---

## 👤 Author

**Ibrahim Mejjadi**: Systems & Networks Student, CMC Tangier
🔗 LinkedIn: [linkedin.com/in/ibrahimmejjadi](https://linkedin.com/in/ibrahimmejjadi)
📧 Email: ibrahim.mejjadi@gmail.com
