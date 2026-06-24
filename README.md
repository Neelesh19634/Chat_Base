# Chatbase

Chatbase is a Next.js application for connecting a Notion workspace, fetching accessible Notion content, and preparing that content as a data source for a chatbot workflow. The UI is centered on a simple “Data Sources” dashboard with a Notion connection panel, source summary, and supporting legal pages.

## Overview

The project uses the Next.js App Router with TypeScript and Tailwind CSS. It includes client-side OAuth initiation for Notion, server routes that exchange the authorization code for a token and query Notion data, and a lightweight dashboard for reviewing connected content.

## Features

- Notion OAuth connection flow from the dashboard.
- Server-side token exchange via `/api/generateToken`.
- Server-side Notion search via `/api/getData`.
- Data-source dashboard with a source counter and chatbot creation action.
- Shared navigation and standalone Privacy Policy and Terms pages.

## Tech Stack

- Next.js 14 App Router
- React 18
- TypeScript
- Tailwind CSS
- Notion API

## Project Structure

```text
app/
	api/
		generateToken/route.ts   # Exchanges Notion authorization code for an access token
		getData/route.ts         # Searches accessible pages and databases in Notion
	components/
		ConnectNotion.tsx        # Client component that starts and handles the Notion flow
		Navbar.tsx                # Top navigation used across the app
	privacy/page.tsx            # Privacy Policy page
	terms/page.tsx              # Terms of Service page
	globals.css                 # Global Tailwind and base styling
	layout.tsx                  # Root layout and metadata
	page.tsx                    # Main data-sources dashboard
public/assets/                # Static assets, including the logo
```

## Requirements

- Node.js 18 or later
- pnpm, npm, yarn, or bun
- A Notion integration with OAuth credentials

## Environment Variables

Create a local environment file such as `.env.local` and provide the following values:

```bash
NEXT_PUBLIC_NOTION_AUTH_URL=
NOTION_OAUTH_CLIENT_ID=
NOTION_OAUTH_CLIENT_SECRET=
NOTION_REDIRECT_URI=
```

Notes:

- `NEXT_PUBLIC_NOTION_AUTH_URL` is used by the client to open the Notion authorization flow.
- `NOTION_OAUTH_CLIENT_ID` and `NOTION_OAUTH_CLIENT_SECRET` are used by the token exchange route.
- `NOTION_REDIRECT_URI` must match the redirect URI configured in Notion.

## Getting Started

Install dependencies:

```bash
pnpm install
```

Run the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `pnpm dev` starts the development server.
- `pnpm build` builds the app for production.
- `pnpm start` starts the production server.
- `pnpm lint` runs the Next.js lint command.

## API Routes

- `POST /api/generateToken` expects a JSON body with `code` and returns the Notion OAuth token response.
- `POST /api/getData` expects a JSON body with `access_token` and returns the result of a Notion search request.

## Notes

- The app stores Notion response data in `localStorage` to preserve the connected workspace state between refreshes.
- The dashboard currently focuses on Notion as the connected source.
- This README is intentionally aligned with the current codebase rather than a generic create-next-app template.
