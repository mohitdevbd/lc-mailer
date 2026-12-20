# LC Mailer

![React](https://img.shields.io/badge/React-BBFF39?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-151815?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-151815?style=flat-square) ![Email drafting](https://img.shields.io/badge/Email%20drafting-151815?style=flat-square)

Draft letter of credit amendment emails from reusable correction templates, then review and copy the wording.

[**Live preview ↗**](https://mohitdevbd.github.io/mohitdevbd/lc-mailer/) &nbsp; · &nbsp; [**Case study**](https://mohitdevbd.github.io/mohitdevbd/lc-mailer/case/) &nbsp; · &nbsp; [All projects](https://mohitdevbd.github.io/mohitdevbd/)

[![LC Mailer — desktop and mobile screenshots](https://raw.githubusercontent.com/mohitdevbd/mohitdevbd/47fb55887fa94fe7d5e511b644cbcfc7dd968c1a/docs/screens/lc-mailer.jpg)](https://mohitdevbd.github.io/mohitdevbd/lc-mailer/)

## Case study · Keeping amendment requests consistent

**The challenge**  
An export coordinator needs to correct several terms without losing the LC reference while copying text from an old email.

**Design decisions**  
I separated the reference from the correction presets. The draft generator combines those inputs, and the preview leaves the final wording in the coordinator’s hands.

**What you can verify**  
Enter SAMPLE-LC-001, select a correction and revise one field. Check that the copied draft still carries the right reference. Sending stays outside the app.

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
