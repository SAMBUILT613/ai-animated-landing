# AI-Powered Animated Landing Page

A single-page website combining motion-driven design with a live AI chat assistant.

## Features
- **Particle Background**: High-performance canvas-based particle system.
- **Scroll Reveals**: Smooth scroll-triggered animations for content sections.
- **AI Chat Assistant**: Integrated chat panel powered by Anthropic's Claude API.
- **Secure Backend**: Serverless function architecture to protect API keys.
- **Responsive**: Fully optimized for mobile and desktop viewports.

## Tech Stack
- **Frontend**: Vanilla HTML, CSS, and JavaScript.
- **Backend**: Netlify Functions (Node.js).
- **AI**: Anthropic API (Claude 3 Sonnet).
- **Hosting**: Netlify.

## Setup Instructions
1. Clone this repository.
2. Install dependencies for the serverless function:
   ```bash
   cd netlify/functions
   npm install
   ```
3. Set your `ANTHROPIC_API_KEY` in your Netlify dashboard environment variables.
4. Deploy to Netlify.

## Project Structure
- `index.html`: Page structure and content.
- `style.css`: Visual styles and animations.
- `script.js`: Particle system, scroll logic, and chat frontend.
- `netlify/functions/chat.js`: Serverless function for AI communication.
- `netlify.toml`: Netlify configuration file.
