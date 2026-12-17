# 🌐 Ronald Amancio – Portfolio Website

Welcome to my personal portfolio website repository.

This project showcases my experience, technical skills, and selected projects as a Full Stack .NET Developer.

🔗 **Live Website:**  
https://ronald-amancio.github.io/PortFolio/

---

## 🚀 About This Portfolio

This website was built to:

- Present my professional background
- Showcase real-world projects
- Highlight technical skills
- Provide direct contact access
- Offer downloadable CV

It is fully responsive and includes:

- 📱 Mobile-first, recruiter-friendly presentation
- 🗂 Filterable project gallery with expandable project coverage
- 🖼 Accessible project detail dialogs and demo links
- 💼 Verified professional experience and technical capabilities
- ⬆ Smooth navigation and back-to-top control
- 📄 Direct CV download
- 📅 Contact form and meeting scheduling

---

## 🛠 Tech Stack

This portfolio is built using:

- **HTML5**
- **CSS3 (Flexbox & Grid)**
- **Vanilla JavaScript**
- **Git & GitHub Pages** (Deployment)

No frameworks were used — built from scratch for performance and control.

---

## 📂 Project Structure

```text
PortFolio/
├── index.html
├── thankyou.html
├── src/
│   ├── css/style.css
│   └── js/script.js
└── resources/
    ├── files/
    └── images/
```
# Portfolio AI Assistant

The portfolio includes a lightweight, privacy-first chat assistant. It answers from the approved portfolio knowledge in `src/js/script.js`, including Ronald's CV themes, experience, skills, project summaries, availability, and contact paths.

## Conversation behavior

- Opens as a responsive desktop panel or phone-sized chat view.
- Supports greeting language such as “Hi”, “Hello”, “Good morning”, “Good afternoon”, “Good evening”, and “Thank you”.
- Uses friendly, concise replies and redirects questions outside the approved portfolio scope.
- Detects common offensive language and responds calmly without repeating or escalating abusive wording.
- Keeps the user experience functional without exposing an API key in GitHub Pages.

## Production AI upgrade

The current implementation is a deterministic portfolio assistant, so it works on static GitHub Pages with no external service dependency. A future free-tier model can be connected through a small serverless proxy (for example, a Cloudflare Worker or Vercel Function). The browser should call that proxy rather than calling a model provider directly; API keys must remain server-side. The proxy should preserve the same knowledge boundary, safety redirect, rate limiting, and fallback reply.
