# Copilot / AI Agent Instructions

Purpose: quick, actionable guidance so an AI coding agent can be productive immediately in this repo.

- **Quick start**
  - Install deps: `npm install`
  - Dev (frontend): `npm run dev`
  - Upload server (separate process): `npm run server`
  - Run both locally: `npm run dev:all`
  - Env: code reads `process.env.API_KEY` for the Google GenAI client (README mentions `GEMINI_API_KEY` — prefer `API_KEY` or update the code in [services/geminiService.ts](services/geminiService.ts)).

- **Big-picture architecture**
  - Frontend: Vite + React + TypeScript. 3D scene rendered with `react-three-fiber` and helpers from `@react-three/drei`. Entry: [App.tsx](App.tsx).
  - Visual core: the tree and particle system live in [components/LuxuryTree.tsx](components/LuxuryTree.tsx). Heavy use of buffer attributes, `useFrame`, and manual geometry updates — changes must respect typed Float32Array layouts.
  - Input/gestures: [components/HandController.tsx](components/HandController.tsx) uses MediaPipe via CDN. It requires camera permission and runs in the browser (secure origin). It emits gestures that call callbacks provided by `App.tsx`.
  - UI & uploads: [components/OverlayUI.tsx](components/OverlayUI.tsx) handles file selection and uploads via `POST /api/upload` (FormData key `file`). The upload server is the Express app at [server/index.js](server/index.js).
  - Server: simple Express + `multer` static file server. Endpoints: `POST /api/upload`, `GET /api/pictures`, `POST /api/pictures/clear`. Uploaded files are served under `/uploads` and are ephemeral — the server clears `uploads/` on start.
  - AI integration: [services/geminiService.ts](services/geminiService.ts) wraps `@google/genai` to generate text.

- **Data flow & runtime patterns**
  - Uploaded images -> stored in `uploads/` -> served at `/uploads/<file>` -> frontend fetches `GET /api/pictures` on load and stores URLs in `photos` state in `App.tsx`.
  - `App.tsx` passes `photos` to `LuxuryTree`, which maps them into `PhotoOrnament` components. Clicking/pinching focuses a photo (via `focusedPhoto` state) and dispatches a `dismiss-photo` event to unfocus.
  - Mutable patterns: `App.tsx` uses a `photosRef` to read the latest photos in gesture handlers (important — prefer refs for tightly-coupled real-time gesture logic).

- **Project-specific conventions & gotchas**
  - Three.js JSX augmentation: several components add a global JSX augmentation so Three.js intrinsic elements work in TSX. Follow the same pattern when adding new three-fiber components (see top of [LuxuryTree.tsx](components/LuxuryTree.tsx) and [App.tsx](App.tsx)).
  - Buffer attributes: when you change buffer sizes or counts (in `constants.ts`), update all buffer attributes that depend on them. Runtime mismatches cause silent rendering issues or exceptions.
  - Uploads are ephemeral: the server clears `uploads/` on start. Tests that rely on persisted uploads will break.
  - MediaPipe dependency is loaded from CDN in `HandController.tsx`; offline or blocked CDN will disable hand gestures. Camera usage requires a secure context (localhost works).
  - Env var mismatch: README suggests `GEMINI_API_KEY`, but `services/geminiService.ts` uses `process.env.API_KEY`. Prefer `API_KEY` unless you update the service.

- **Where to look for examples**
  - Render loop and geometry updates: [components/LuxuryTree.tsx](components/LuxuryTree.tsx)
  - Gesture detection and debounce heuristics: [components/HandController.tsx](components/HandController.tsx)
  - Upload form + fallback behavior: [components/OverlayUI.tsx](components/OverlayUI.tsx)
  - Server routes and file serving: [server/index.js](server/index.js)
  - AI call example: [services/geminiService.ts](services/geminiService.ts)

- **Development & debugging tips**
  - Start frontend + server with `npm run dev:all`. Check browser console logs — components use `console.log` extensively for runtime diagnostics.
  - If making changes to buffer counts/constants, reload the page fully (hard refresh). Use small changes and verify in dev console for geometry attribute sizes.
  - When testing hand gestures, ensure camera permission and run on `localhost` or HTTPS.

- **When editing AI integration**
  - Keep the GoogleGenAI client initialization pattern used in [services/geminiService.ts](services/geminiService.ts). The module expects `{ apiKey: process.env.API_KEY }` and returns `.text` on `generateContent` responses.

If anything in this guide is unclear or missing, tell me what you want expanded (examples, scripts, or more file links) and I will update the file.
