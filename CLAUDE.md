# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML e-commerce mockup for **福祉用具センター オンラインショップ** (Fukushi Yoegu Center Online Shop), operated by Social Welfare Corporation Yokohama Welfare Service Association. The entire application is contained in a single HTML file with inline CSS and JavaScript.

## Development Commands

**No build process required.** This is a static HTML file that can be:
- Opened directly in any modern browser
- Served via any local web server (e.g., `python -m http.server` or Live Server VS Code extension)

## Architecture

### Single-File Structure
All code resides in `ec-mock-complete.html` (~1,900 lines):
- **Lines 1-1293**: Inline CSS with design tokens and component styles
- **Lines 1294-1852**: HTML structure (header, navigation, hero, product sections, footer)
- **Lines 1854-1911**: Inline JavaScript for interactions

### CSS Design System
Uses CSS custom properties for consistent theming:
- **Primary color**: `#2E7D32` (corporate green)
- **Accent color**: `#FF6F00` (warm orange for CTAs)
- **Typography**: Noto Sans JP (Google Fonts)
- **Spacing scale**: xs (0.5rem) to 2xl (4rem)
- **Shadow levels**: sm, md, lg, xl

### JavaScript Features
- Smooth scrolling for anchor links
- Add-to-cart button animation with visual feedback
- Intersection Observer for scroll-based fade-in animations on cards

### Browser APIs Used
- Intersection Observer API
- DOM manipulation (querySelector, classList)
- Event delegation

## Language

All content is in Japanese (lang="ja"). Maintain Japanese text when editing content sections.
