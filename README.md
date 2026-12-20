# LC Mailer

![React](https://img.shields.io/badge/React-BBFF39?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-151815?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-151815?style=flat-square) ![Email drafting](https://img.shields.io/badge/Email%20drafting-151815?style=flat-square)

Draft letter of credit amendment emails from reusable correction templates, then review and copy the wording.

## Prepare a correction request

1. Enter `SAMPLE-LC-001` and select a correction preset.
2. Fill in the requested change and check the reference in the draft. Try a second correction to see how the requests fit together.
3. Copy the finished text or save a template for the next request.

> [!NOTE]
> The editor prepares text only. It sends no email. Use fictional references because draft history can remain in browser storage.

## Run locally

Use Node.js 22.13+ or 24 and npm. From the repository root, run

```bash
npm ci --legacy-peer-deps
npm run dev
```

Open the URL printed in the terminal. Run `npm run build` to create a production build.

## Explore the code

- [Correction templates](./src/data/correctionTemplates.ts)
- [Draft generator](./src/services/draftGenerator.ts)

---

[More projects by Mohit](https://github.com/mohitdevbd?tab=repositories)
