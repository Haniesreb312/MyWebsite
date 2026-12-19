# Hani Esreb — Personal portfolio

A responsive project portfolio built with React, TypeScript, Vite and CSS. It presents my work in data engineering, software development and applied AI.

**[Visit the portfolio](https://www.haniesreb.com/)**

## Highlights

- Filterable project gallery with keyboard-accessible case study dialogs.
- Real QuantScope dashboard screenshot and explicit architecture summaries for other projects.
- Persistent light/dark theme, responsive navigation and reduced-motion support.
- Project source and demo links, education, technical toolkit and contact information.
- No client-side API keys, backend or tracking required.

## Local development

Use Node.js 22+ and npm.

```sh
npm ci
npm run dev
npm run lint
npm run build
npm run preview
```

Project information is in `src/projects.ts`; the main layout and contact links are in `src/App.tsx`. Design tokens and responsive styles live in `src/style.css`.

## Deployment

Deploy the generated `dist/` directory on a static host. Netlify configuration is included. The custom domain and production deployment must be managed through the existing hosting provider. Dependencies and generated builds are ignored by Git.

## Attribution and notes

The original portrait is reused from this repository. QuantScope's screenshot comes from the v0.1.0 release and depicts synthetic demonstration data. Architecture illustrations describe project data flow; they are not screenshots. The contact links open the visitor's email client or external profile.

The previous public resume is retained for compatibility; it is not promoted in the redesigned UI because its currency has not been confirmed.
