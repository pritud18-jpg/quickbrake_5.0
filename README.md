# Quick Brake Auto - Mobile Mechanic Web Application

This is a premium, high-end mobile mechanic web application built on React, TanStack Start (Router & Query), and Tailwind CSS. The project uses the `@lovable.dev/vite-tanstack-config` wrapper and Nitro for fast server-side rendering (SSR) and seamless serverless compilation.

## Key Features
- **Modern UI/UX**: Slate-black (#0F1115) and brand accent red (#E31E24) theme, responsive layouts, blurred hero background car image with subtle contrast overlays.
- **Custom Lead Capture Form**: 100% custom HTML/React booking form collecting Customer Name, Phone, Vehicle Details, Service Requested, and Date/Time slots.
- **Roadside Care Banner**: Tap-to-call link notice positioned for immediate roadside dispatch.
- **EmailJS Integration**: Fully configured using `@emailjs/browser` with global initialization and parameters mapped to email templates.
- **Vercel Deployments**: Formatted dynamically using Nitro's `vercel` preset to compile serverless functions and static assets directly into the `.vercel/output` format.

---

## Local Development Setup

### 1. Installation
Install the project dependencies using npm:
```bash
npm install
```

### 2. Run Development Server
Start the Vite development server locally:
```bash
npm run dev
```
The local site will be available at [http://localhost:8080/](http://localhost:8080/).

### 3. Production Build
Compile the production assets:
```bash
npm run build
```
This command triggers the client, SSR, and Nitro build processes, generating Vercel-compatible outputs inside `.vercel/output`.

---

## Vercel Deployment Instructions
To deploy the application to Vercel, connect your Git repository and configure the project build settings as follows:

1. **Framework Preset**: Select **"Other"** (or **"Vite"** with overrides).
2. **Build Command**: Set exactly to `npm run build` (so that Vite compiles through the TanStack wrapper and Nitro).
3. **Output Directory**: Set to `.vercel/output` (Nitro output layout format).
4. **Environment Variables**: Add your production keys as needed.
