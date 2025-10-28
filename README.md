# Oak Drive Shopify Theme

Professional development environment for the Oak Drive Shopify store theme.

## Setup

This repository contains the Dawn theme customized for Oak Drive, pulled from the Shopify store's development theme "Copy of Dawn" (#141003751526).

## Development Workflow

### Prerequisites
- Shopify CLI installed (`npm install -g @shopify/cli`)
- Git for version control
- Access to the Oak Drive Shopify store (xvgtcv-1a.myshopify.com)

### Local Development

1. **Start development server:**
   ```bash
   shopify theme dev
   ```
   This will:
   - Upload your local theme as a development theme
   - Provide live preview URLs
   - Enable real-time syncing of changes

2. **Pull latest changes from Shopify:**
   ```bash
   shopify theme pull --theme "141003751526"
   ```

3. **Push changes to development theme:**
   ```bash
   shopify theme push --theme "141003751526"
   ```

### Theme Structure

- `assets/` - CSS, JavaScript, images, and other static files
- `config/` - Theme settings and configuration
- `layout/` - Theme layout templates
- `locales/` - Translation files
- `sections/` - Reusable theme sections
- `snippets/` - Reusable code snippets
- `templates/` - Page templates

### Version Control

- Main branch: `main`
- Development theme: "Copy of Dawn" (#141003751526)
- Live theme: "Dawn" (#139200004198)

### Deployment Process

1. Develop locally using `shopify theme dev`
2. Test changes on development theme
3. Commit changes to Git
4. When ready, push to live theme:
   ```bash
   shopify theme push --theme "139200004198" --live
   ```

## Store Information

- Store URL: xvgtcv-1a.myshopify.com
- Development Theme: Copy of Dawn (#141003751526)
- Live Theme: Dawn (#139200004198)
