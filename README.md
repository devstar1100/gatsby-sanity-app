# Gatsby + Sanity App

This repo contains a Gatsby v5 site that pulls content from a Sanity v2 Studio. Use this README for repo-level setup; each package also has its own README for starter details.

## Project structure
- `web`: Gatsby site using `gatsby-source-sanity`, Sass, and styled-components.
- `sanity-v2-project`: Sanity Studio v2 with custom schemas plus mux/time plugins.

## Prerequisites
- Node.js 18+ and npm.
- Sanity CLI (`npm install -g @sanity/cli`) if you want to run studio commands locally.

## Setup
1) Install dependencies  
   - `cd web && npm install`  
   - `cd sanity-v2-project && npm install`

2) Configure Gatsby environment  
   Create `web/.env` with:
   ```
   SANITY_PROJECT_ID=<your-sanity-project-id>
   SANITY_DATASET=<your-dataset>
   SANITY_READ_TOKEN=<optional-read-token-if-dataset-is-private>
   ```
   If unset, the site defaults to project `k8g1t4dz` and dataset `production`.

3) (Optional) Log in to Sanity  
   `sanity login` and `sanity deploy` as needed for your project.

## Development
- Start Sanity Studio: `cd sanity-v2-project && npm run dev` (http://localhost:3333 by default). Publish changes so Gatsby can read them.
- Start Gatsby site: `cd web && npm run develop` (http://localhost:8000 with GraphiQL at `/___graphql`). Ensure the `SANITY_*` env vars point to the dataset you want to preview.

## Build & deploy
- Gatsby: `cd web && npm run build` (outputs to `public/`), then preview with `npm run serve` or deploy to your static host of choice. Set the same `SANITY_*` env vars in your hosting provider.
- Sanity Studio: `cd sanity-v2-project && npm run build` then `npm run deploy` to push the studio; run `npm run graphql deploy` if you expose the GraphQL API.

## Helpful extras
- Clear Gatsby cache if data looks stale: `cd web && npm run clean`.
- See `web/README.md` and `sanity-v2-project/README.md` for the starter docs included with each package.
