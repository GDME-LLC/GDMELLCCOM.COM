# GDMELLCCOM.COM

Professional portfolio website for Gabrial McCauley and GDME LLC.

## Overview

A modern, responsive, high-performance static portfolio showcasing residential services and technical software engineering projects across digital products, web development, and 3D CAD tooling.

## Featured Technical Work

- **[Blender Studio](https://github.com/GDME-LLC/BlenderStudio)**: Flagship native Pages plugin for OrcaSlicer connecting directly to Blender 5.2 LTS via a persistent TCP socket bridge (`:9999`). Includes live procedural generation, multi-angle EEVEE diagnostic renders, one-click Send to Plate, watertight mesh bisecting, and a multi-modal AI CAD copilot powered by Gemini 3.8 and local Ollama models.
  - [Orca Cloud Hub Listing](https://cloud.orcaslicer.com/app/plugins/shared-plugins/461ebb05-bc36-4247-bb6d-a8e92c32354b)
  - [GitHub Releases](https://github.com/GDME-LLC/BlenderStudio/releases)
- **Quixtikr**: E-commerce storefront and retail brand web application.
- **Ars Gratia**: AI cinema and filmmaker platform with Supabase auth, Cloudflare turnstile protection, Google OAuth, and Mux video streaming.
- **ASITM**: Modern lead-generation web application for regional painting contractors.

## Site Structure

- `index.html` — Semantic HTML5 structure with responsive hero, residential service video showcase, technical services, and featured portfolio grid.
- `styles.css` — Custom dark-theme styling, CSS grid/flexbox layouts, responsive breakpoints, smooth animations, and typography.
- `media/` — High-resolution brand assets, video showcases, and project media.
  - `media/blender_studio/` — Blender Studio banner, diagnostic view showcases, and icons.

## Local Development

Serve locally using any standard static file server:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```
