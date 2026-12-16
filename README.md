# Travel journal

A travel journal that combines interactive maps, photo imports and AI-assisted captions in a Next.js application.

The [journal page](src/app/page.js) combines maps and photographs. The [API routes](src/app/api) cover photo imports, captions, destination details and trip summaries.

## Local development

Configure development accounts for Firebase and Google OAuth. AI features use a server-side model key. Test with sample images that contain no private location metadata.

```sh
npm ci
npm run dev
```

Open [the local app](http://localhost:3000). Run `npm run build` to check the production build.


The optional storage configuration script reads `FIREBASE_STORAGE_BUCKET`, `FIREBASE_CLI_CLIENT_ID` and `FIREBASE_CLI_CLIENT_SECRET` from its process environment.
