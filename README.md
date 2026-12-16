<div align="center">

# Gelato Lab
### Interactive 3D Gelateria · AI Concierge

An immersive gelato storefront with a Three.js tasting studio, Firebase-backed tasting box and orders, and a Gemini-powered concierge.

[![Repository](https://img.shields.io/badge/GitHub-Source-181717?style=for-the-badge&logo=github)](https://github.com/mohamed-aziz-maghraoui/gelato-lab)
[![Three.js](https://img.shields.io/badge/Three.js-3D%20Web-000000?style=for-the-badge&logo=threedotjs)](https://threejs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)

</div>

## Overview

Gelato Lab is an interactive gelateria experience. Visitors can explore flavour collections, open a 3D studio, build a tasting box, submit tasting orders, and chat with an AI concierge.

## Features

- Interactive flavour carousel and 3D gelato studio.
- Custom Three.js models and procedural textures.
- Ingredients and allergen information modal.
- Tasting box with add, edit, and remove actions.
- Guest and signed-in user flows.
- Google authentication and Firestore-backed tasting box and order data.
- Live order-status updates and concierge message subscriptions.
- Gemini-powered concierge with separate chat modes.
- Google Search and Google Maps grounding modes, with source links returned by the server.
- Express API endpoint for concierge requests.

## Tech Stack

- React 19, TypeScript, Vite
- Three.js
- Node.js, Express
- Firebase Authentication, Cloud Firestore
- Google GenAI SDK (Gemini)
- Tailwind CSS 4, Motion
- Automated carousel tests

## Run Locally

Requirements: Node.js and npm.

\`\`\`bash
git clone https://github.com/mohamed-aziz-maghraoui/gelato-lab.git
cd gelato-lab
npm install
\`\`\`

Configure the server-side Gemini key in your local environment:

\`\`\`env
GEMINI_API_KEY=your_gemini_api_key
\`\`\`

Start the application:

\`\`\`bash
npm run dev
\`\`\`

Build the frontend:

\`\`\`bash
npm run build
\`\`\`

## Project Structure

\`\`\`text
src/
  components/  # 3D studio, flavour carousel, concierge and tasting box
  data/        # Flavour and product data
  lib/         # Firebase, order status and data helpers
  three/       # Three.js models and procedural textures
server.ts      # Express + Gemini concierge API
tests/         # Carousel tests
\`\`\`

## Security Notes

- Keep GEMINI_API_KEY on the server; never expose it in browser code.
- Review Firebase Authentication and Firestore security rules before deployment.
- Use environment-specific Firebase configuration.

[View source code](https://github.com/mohamed-aziz-maghraoui/gelato-lab)
