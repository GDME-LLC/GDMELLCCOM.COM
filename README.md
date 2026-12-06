# GDMELLCCOM.COM

Professional portfolio website for Gabrial McCauley and GDME LLC.

## Overview

A modern, responsive, high-performance static portfolio showcasing residential services and technical software engineering projects across digital products, web development, and 3D CAD tooling.

## Featured Technical Work

- **[Obra Lingua](https://obra-lingua--vast-box-490218-s7.us-central1.hosted.app)**: Production Android 16 (API 36) TWA and progressive web app for residential construction and trade walkthroughs. Powered by single-pass Gemini 3.8 Flash, a 54-concept trade glossary, and Firebase App Hosting / Firestore, delivering two-way voice translation across 22 regional dialects in 12 languages with instant zero-install **Lingua Link** QR browser pairing, echo-guarded Push-to-Talk & Hands-Free modes, and bilingual photo recaps.
  - [Google Play Store (`com.obralingua.myapp`)](https://play.google.com/store/apps/details?id=com.obralingua.myapp)
  - [Live Web App](https://obra-lingua--vast-box-490218-s7.us-central1.hosted.app)
- **[Blender Studio](https://github.com/GDME-LLC/BlenderStudio)**: Flagship native Pages plugin for OrcaSlicer connecting directly to Blender 5.2 LTS via a persistent TCP socket bridge (`:9999`). Includes live procedural generation, multi-angle EEVEE diagnostic renders, one-click Send to Plate, watertight mesh bisecting, and a multi-modal AI CAD copilot powered by Gemini 3.8 and local Ollama models.
  - [Orca Cloud Hub Listing](https://cloud.orcaslicer.com/app/plugins/shared-plugins/461ebb05-bc36-4247-bb6d-a8e92c32354b)
  - [GitHub Releases](https://github.com/GDME-LLC/BlenderStudio/releases)
- **Quixtikr**: E-commerce storefront and retail brand web application.
- **Ars Gratia**: AI cinema and filmmaker platform with Supabase auth, Cloudflare turnstile protection, Google OAuth, and Mux video streaming.
- **ASITM**: Modern lead-generation web application for regional painting contractors.

## Site Structure

- `index.html` — Semantic HTML5 structure with responsive header drawer, hero, property services video showcase, technical capabilities, featured portfolio grid, and contact section.
- `styles.css` — Shared design tokens, editorial typography (`Fraunces`, `Source Sans 3`, `DM Mono`), warm-charcoal architectural surfaces, button system, uncropped featured banners, and progressive-enhancement reveal rules.
- `desktop.css` — Dedicated desktop optimization (`min-width: 900px`) with wide editorial grid proportions, 2×2 feature blocks, and asymmetric hero split.
- `mobile.css` — Dedicated mobile optimization (`max-width: 899px`) with collapsible navigation drawer, thumb-friendly full-width CTAs, and single-column card cadence.
- `media/` — High-resolution brand assets, video showcases, and project media.
  - `media/brand-logo-web.png` — Trimmed web-optimized header signature logo.
  - `media/certifications/` — Verified Buildertrend Learning Academy Admin Certification PDF and PNG preview featured in Residential Services.
  - `media/obra_lingua/` — Obra Lingua Play Store feature graphic and app icon.
  - `media/blender_studio/` — Blender Studio banner, diagnostic view showcases, and icons.

## Local Development

Serve locally using any standard static file server:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```
