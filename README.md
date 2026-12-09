# HomePageCCE — 3D Interactive Web Portal

<div align="center">

**Interactive 3D web portal built with React, Three.js, React Three Fiber, Framer Motion, and Tailwind CSS.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-harshpandhe.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://harshpandhe.netlify.app/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-R3F-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

</div>

---

## Overview

**HomePageCCE** is an interactive 3D web homepage and showcase portal featuring Three.js / React Three Fiber 3D scenes, vertical timelines, tilt cards, Framer Motion transitions, and EmailJS contact integration.

- **Live Deployment:** [harshpandhe.netlify.app](https://harshpandhe.netlify.app/)

## Architecture

```mermaid
flowchart LR
  User["Browser Client"] --> Vite["Vite + React 18 SPA"]
  Vite --> R3F["React Three Fiber + Three.js 3D Scenes"]
  Vite --> Motion["Framer Motion + Tailwind UI"]
  Vite --> Mail["EmailJS Contact Form"]
```

## Local Setup

```bash
npm install
cp .env.example .env   # fill in EmailJS keys if testing contact form
npm run dev
```

## License

MIT License — see [LICENSE](./LICENSE).

## Contact

- **Author:** [Harsh Pandhe](https://github.com/harsh-pandhe) · [harshpandhe.com](https://harshpandhe.com)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
