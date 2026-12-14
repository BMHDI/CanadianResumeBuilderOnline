# AI Resume Builder (Strapi client)

The React front end of an AI-assisted resume builder, using Strapi as its backend. A later [MERN version](https://github.com/BMHDI/AI_ResumeBuilder_MERN) replaces Strapi with Express and MongoDB.

## Why

Writing a resume from a blank page is hard. This builder walks through it section by section and suggests wording for the job title.

## Features

- Guided forms for personal details, summary, experience, education and skills, with live preview
- AI text suggestions with Google Gemini
- Theme colours, shareable resume page
- Sign-in and a dashboard of saved resumes

## How it works

1. The user signs in with Clerk and creates a resume.
2. Each form step updates a live preview.
3. Gemini suggests summaries for junior, mid-level and senior experience.
4. The client saves each section to Strapi over its REST API.

<!-- ## Screenshots
Add images to docs/screenshots/ and remove this comment.
![Main screen](docs/screenshots/main.png)
-->

## Tech stack

React · Vite · Tailwind CSS · Clerk · Google Gemini · Axios

## Project structure

```text
src/dashboard/   resume list and editor
service/         Strapi and Gemini clients
```

## Getting started

```bash
git clone https://github.com/BMHDI/CanadianResumeBuilderOnline.git
cd CanadianResumeBuilderOnline
npm install
# create .env.local with the variables below
npm run dev
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `VITE_GOOGLE_AI_API_KEY` | Gemini |
| `VITE_BASE_URL` | Strapi address |
| `VITE_STRAPI_API_KEY` | Strapi API token |

Backend: [AI-RESUME-BUILDER-STRAPI-ADMIN](https://github.com/BMHDI/AI-RESUME-BUILDER-STRAPI-ADMIN).
