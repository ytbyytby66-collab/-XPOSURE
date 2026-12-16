# ÆXPOSURE

AI image enhancer starter built with React + Vite + Netlify Functions + Replicate.

## Included
- Responsive ÆXPOSURE interface using the saved visual direction:
  Pistachio `#B9C255`, Frost `#E6F1FA`, Iced Denim `#5798D7`.
- Upload, image preview, five selectable style presets, AI enhancement,
  progress polling, before/after comparison and result link.
- Replicate token stays server-side in a Netlify Function.
- Images are resized/compressed in the browser before being sent to the function.

## Run locally
1. Install Node.js (LTS).
2. Run `npm install`.
3. Install Netlify CLI: `npm install -g netlify-cli`.
4. Create a local `.env` file based on `.env.example` and add your Replicate token.
5. Run `netlify dev`.

The app calls `/.netlify/functions/enhance` and
`/.netlify/functions/prediction?id=...`; use `netlify dev` so Functions work locally.

## Deploy to Netlify
1. Upload this project to a private Git repository.
2. In Netlify, choose **Add new site → Import an existing project** and connect the repository.
3. Build command: `npm run build`; publish directory: `dist`.
4. In **Site configuration → Environment variables**, add:
   - `REPLICATE_API_TOKEN` = your private Replicate API token
   - `REPLICATE_MODEL` = `nightmareai/real-esrgan` (optional)
5. Trigger a new deploy after setting environment variables.

Never put the Replicate token in `src/`, frontend variables such as `VITE_*`, or public Git commits.

## AI model and style presets
The initial integration uses the public Replicate model `nightmareai/real-esrgan`.
The five style choices are currently **presets over the same model**, not five separate
trained AI models. The preset values adjust available controls (scale and face enhancement)
where supported. They are starting points for later model/pipeline tuning, especially for
the more stylized modes (Smooth Detail Smudge, JJ HD, 2D–3D Detail, Face Focus).

Check the selected model's current API input schema on Replicate before changing model
or its input fields. The function uses `image`, `scale`, and `face_enhance`.

## Important before public launch
This is a development-ready starter, not a finished public production service.
Replicate charges according to model usage. Add persistent rate limiting, abuse protection,
usage budgets, and a privacy/retention policy before opening it publicly. The included
browser-side compression and explicit Enhance action reduce unnecessary requests but
are not a substitute for server-side rate limiting. Do not promise unlimited free use.
Replicate output URLs may be temporary; download/store results in your own storage if
you need permanent user galleries.

## Main files
- `src/App.jsx` — app UI and client-side workflow
- `src/styles.css` — visual styling
- `netlify/functions/enhance.mjs` — creates Replicate predictions
- `netlify/functions/prediction.mjs` — checks prediction status
