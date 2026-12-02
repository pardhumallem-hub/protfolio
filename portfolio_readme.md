# 🌌 3D Interactive Developer Portfolio (`DevOS`)

An interactive, single-file 3D developer portfolio built for job search showcases. It features a procedural 60fps Milky Way night sky backdrop, a choreographed 3D MacBook Pro lid-opening and rotation sequence, and a full macOS-inspired interactive portfolio operating system (`DevOS`).

---

## ✨ Key Features

- **Procedural Cosmic Milky Way Backdrop (`<canvas>`)**
  - Offscreen-cached galactic nebula clouds and stardust bands for smooth 60fps rendering.
  - Multi-depth twinkling stars with subtle diffraction cross-flares and mouse-driven parallax.
- **3D CSS Transform MacBook Pro Choreography**
  - **Closed State (`state-closed`)**: Starts flat and closed in Space Black aluminum with a custom geometric developer emblem.
  - **3/4 Isometric Showcase (`state-angle`)**: Smoothly unlatches and rotates into an angled showcase perspective revealing the metallic ribbon wallpaper and sleek laptop base chassis.
  - **Centered Interactive Workspace (`state-center` & `state-expanded`)**: Transitions into a clean front-facing display with camera controls (`Replay Intro`, `3/4 View`, `Center View`, and `Expand`).
- **Interactive Portfolio OS (`DevOS`)**
  - **Overview (`Home`)**: Role status badge, academic highlights, bio, and live JSON profile terminal.
  - **Featured Projects (`Projects`)**: Detailed cards and architecture inspection modals for *Solace AI*, *GazeGuard*, and *PolicyLens NLP*.
  - **Technical Stack (`Skills`)**: Categorized skills across Mobile/Frontend, Backend/Databases, AI/Data Science, and Cloud/DevOps.
  - **Contact & Resume (`Contact` & `Resume.pdf`)**: One-click email copy, interactive message form, floating glass macOS dock, and downloadable resume modal.

---

## 🛠️ Tech Stack

- **Structure & Styling**: Semantic HTML5, Tailwind CSS (via CDN), Custom CSS 3D Transforms (`perspective`, `preserve-3d`, `cubic-bezier` transitions)
- **Graphics & Animation**: HTML5 2D Canvas API (Procedural Nebula & Starfield), Inline SVG
- **Icons & Typography**: Lucide Icons, Google Fonts (`Inter` & `JetBrains Mono`)
- **Architecture**: Zero-dependency, self-contained single-file architecture (`index.html`)

---

## 🚀 Getting Started

Because the entire application is self-contained in a single `index.html` file with no build step required:

1. **Clone or Download** the repository containing `index.html`.
2. **Run Locally**:
   - Double-click `index.html` to open it directly in any modern browser (Chrome, Edge, Safari, Firefox), **or**
   - Serve it with a local development server:
     ```bash
     npx serve .
     ```
3. **Deploy**: Upload `index.html` to GitHub Pages, Vercel, Netlify, or Cloudflare Pages for instant live hosting.

---

## 🎨 Customization Guide

- **Personal Info & Bio**: Update the name, CGPA, role title, and email address inside `#tab-home`, `#tab-contact`, and `#resumeModal` in `index.html`.
- **Projects**: Edit the project cards in `#tab-projects` and update the corresponding `projectData` dictionary in the `<script>` section to customize modal bullet points and tech tags.
- **Links**: Replace the `#github` and `#linkedin` anchor handlers in `#tab-contact` with your live profile URLs.

---

## 📄 License

Free to customize and use for your personal developer portfolio and job search.