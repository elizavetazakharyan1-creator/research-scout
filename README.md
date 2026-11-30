# Research Scout

**Discover the research behind every idea.**

Research Scout is an academic research platform designed to help university students and researchers discover, explore, organize, and understand scientific literature.

## Live Application

[Open Research Scout](https://ais-dev-alnlycwkuilc3jflgw4i72-914434437211.europe-west2.run.app)

## Problem

Finding relevant academic papers, understanding research topics, and identifying connections between studies can be time-consuming and difficult for students and researchers.

Research Scout aims to make this process more accessible and organized.

## Main Features

- **Academic Search:** Discover scientific papers using live OpenAlex data.
- **Research Filters:** Explore results by relevant criteria.
- **Paper Details:** View publication information, abstracts, and research metadata.
- **Citation Network:** Explore relationships between papers using OpenAlex citation data.
- **My Research:** Organize saved papers and research projects.
- **Research Notes:** Keep notes while exploring academic literature.
- **AI Research Assistant:** AI-assisted research features designed to support paper analysis and understanding. Availability depends on valid API configuration.

## Data Source

Research Scout uses the [OpenAlex API](https://openalex.org/) to retrieve academic works, publication metadata, abstracts, and citation relationships.

## Technology Stack

- React
- TypeScript
- TanStack Start and TanStack Router
- Vite
- Tailwind CSS
- Drizzle ORM
- OpenAlex API
- Google Gemini API (AI integration)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/elizavetazakharyan1-creator/research-scout.git
cd research-scout
```

Install dependencies:

```bash
npm install
```

Configure the required environment variables using `.env.example` as a reference. Never commit API keys or `.env` files.

Start the development server:

```bash
npm run dev
```

## Project Status

Research Scout is a student-developed project. Its core research discovery and citation exploration features use live academic data. Some AI and account-related features may require additional configuration and testing.

## Author

Developed as an academic project at Business and Technology University (BTU).
