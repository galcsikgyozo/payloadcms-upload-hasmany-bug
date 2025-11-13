# PayloadCMS Upload field `hasMany` bug

This repository captures a minimal reproduction of an issue we are seeing with PayloadCMS `v3.63.0` when using an `upload` field configured with `hasMany: true`. The same configuration works when the field type is changed to `relationship`, which led us to believe the problem is isolated to the `upload` implementation.

## Issue Overview

- **What should happen:** It should be possible to append files to a `hasMany` upload field over multiple save operations.
- **What actually happens:** The first save (with one or more files) succeeds. Any subsequent attempt to add additional files fails and the document cannot be saved. Switching the field to a plain `relationship` (still `hasMany: true`) resolves the problem immediately.

## Environment

```
Binaries:
  Node: 24.11.1
  npm: 11.6.2
  Yarn: 1.22.22
  pnpm: 10.7.0
Relevant Packages:
  payload: 3.63.0
  next: 15.4.7
  @payloadcms/db-postgres: 3.63.0
  @payloadcms/drizzle: 3.63.0
  @payloadcms/graphql: 3.63.0
  @payloadcms/next/utilities: 3.63.0
  @payloadcms/richtext-lexical: 3.63.0
  @payloadcms/translations: 3.63.0
  @payloadcms/ui/shared: 3.63.0
  react: 19.1.0
  react-dom: 19.1.0
```

## Repository Contents

The only application changes required to surface the bug live in `src/collections/Pages.ts`, where the `gallery` field is defined as an `upload` with `hasMany: true`. You can see those changes in the latest commit.

```ts
{
  name: 'gallery',
  type: 'upload',
  relationTo: 'media',
  hasMany: true,
}
```

## Reproduction Steps

This repository is ready to share with the PayloadCMS team. Point it at any Postgres database, follow the reproduction steps, and the bug should appear immediately.

1. Create a new admin user and log in.
2. Navigate to the `Pages` collection and add a new page.
3. In the `gallery` field, upload one or more files. Save the document — this succeeds.
4. Edit the same page again. Try to add another file to `gallery` (while leaving the existing entries intact).
5. Payload now throws an error instead of accepting the additional upload.

> **Note:** If you edit `Pages.ts` to change the field to a plain `relationship` (still `hasMany: true`), repeating the steps above works without issue.

## Expected Behaviour

Multiple upload operations against the same document should merge cleanly — previously uploaded files must remain attached, and new ones should be added without triggering a server error.

## Actual Behaviour

The second upload attempt consistently fails with a 500 response from the API, leaving the document unchanged.

## Error Output

- The admin UI shows the red Next.js toast “Issue” with the following:

```
Error: An empty string ("") was passed to the src attribute. This may cause the browser to download the whole page again over the network. To fix this, either do not render the element at all or pass null to src instead of an empty string.
    at createConsoleError (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/next-devtools/shared/console-error.js:23:71)
    at handleConsoleError (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/next-devtools/userspace/app/errors/use-error-handler.js:45:54)
    at console.error (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/next-devtools/userspace/app/errors/intercept-console-error.js:50:57)
    at setProp (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:17785:25)
    at updateProperties (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:18880:19)
    at commitUpdate (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:19901:7)
    at runWithFiberInDEV (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:873:30)
    at commitHostUpdate (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:12682:9)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13808:13)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:14043:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:14043:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:14043:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:14043:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:14043:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13791:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
    at commitMutationEffectsOnFiber (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13575:11)
    at recursivelyTraverseMutationEffects (webpack-internal:///(app-pages-browser)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/react-dom/cjs/react-dom-client.development.js:13563:11)
```

- The failing network request is `POST /api/media` and it responds with **HTTP 500**.
- The server console surfaces the matching 500 error for that request (the log includes the stack trace for the failing `gallery` field update). Terminal output:

```bash
[17:34:27] ERROR: Failed query: select count(*) from "media" where "media"."id" in ($1, $2)
params: [object Object],1
  err: {
    "type": "DrizzleQueryError",
    "message": "Failed query: select count(*) from \"media\" where \"media\".\"id\" in ($1, $2)\nparams: [object Object],1: invalid input syntax for type integer: \"{\"relationTo\":\"media\",\"value\":\"2\"}\"",
    "stack":
        Error: Failed query: select count(*) from "media" where "media"."id" in ($1, $2)
        params: [object Object],1
            at NodePgPreparedQuery.queryWithCache (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/drizzle-orm@0.44.6_@types+pg@8.10.2_pg@8.16.3/node_modules/drizzle-orm/pg-core/session.js:41:15)
            at process.processTicksAndRejections (node:internal/process/task_queues:103:5)
            at async file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/drizzle-orm@0.44.6_@types+pg@8.10.2_pg@8.16.3/node_modules/drizzle-orm/node-postgres/session.js:117:22
            at async Object.countDistinct (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/@payloadcms+drizzle@3.63.0_@types+pg@8.10.2_payload@3.63.0_graphql@16.12.0_typescript@5.7.3__pg@8.16.3/node_modules/@payloadcms/drizzle/dist/postgres/countDistinct.js:5:29)
            at async find (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/@payloadcms+drizzle@3.63.0_@types+pg@8.10.2_payload@3.63.0_graphql@16.12.0_typescript@5.7.3__pg@8.16.3/node_modules/@payloadcms/drizzle/dist/find/findMany.js:101:21)
            at async findOperation (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/collections/operations/find.js:131:22)
            at async findHandler (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/collections/endpoints/find.js:9:20)
            at async handleEndpoints (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/utilities/handleEndpoints.js:189:26)
            at async handleEndpoints (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/utilities/handleEndpoints.js:87:26)
            at async eval (webpack-internal:///(rsc)/./node_modules/.pnpm/@payloadcms+next@3.63.0_@types+react@19.1.8_graphql@16.12.0_monaco-editor@0.54.0_next@1_586d12eb154d67305d3c15ed71b4ae01/node_modules/@payloadcms/next/dist/routes/rest/index.js:30:20)
            at async AppRouteRouteModule.do (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:5:38782)
            at async AppRouteRouteModule.handle (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:5:45984)
            at async responseGenerator (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:206:38)
            at async AppRouteRouteModule.handleResponse (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:1:183692)
            at async handleResponse (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:268:32)
            at async handler (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:320:13)
            at async doRender (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1592:34)
            at async DevServer.renderToResponseWithComponentsImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1934:13)
            at async DevServer.renderPageComponent (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:2400:24)
            at async DevServer.renderToResponseImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:2440:32)
            at async DevServer.pipeImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1035:25)
            at async NextNodeServer.handleCatchallRenderRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/next-server.js:393:17)
            at async DevServer.handleRequestImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:925:17)
            at async /Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/dev/next-dev-server.js:398:20
            at async Span.traceAsyncFn (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/trace/trace.js:157:20)
            at async DevServer.handleRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/dev/next-dev-server.js:394:24)
            at async invokeRender (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:239:21)
            at async handleRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:436:24)
            at async requestHandlerImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:464:13)
            at async Server.requestListener (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/start-server.js:218:13)
        caused by: error: invalid input syntax for type integer: "{"relationTo":"media","value":"2"}"
            at /Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/pg-pool@3.10.1_pg@8.16.3/node_modules/pg-pool/index.js:45:11
            at process.processTicksAndRejections (node:internal/process/task_queues:103:5)
            at async file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/drizzle-orm@0.44.6_@types+pg@8.10.2_pg@8.16.3/node_modules/drizzle-orm/node-postgres/session.js:124:18
            at async NodePgPreparedQuery.queryWithCache (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/drizzle-orm@0.44.6_@types+pg@8.10.2_pg@8.16.3/node_modules/drizzle-orm/pg-core/session.js:39:16)
            at async file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/drizzle-orm@0.44.6_@types+pg@8.10.2_pg@8.16.3/node_modules/drizzle-orm/node-postgres/session.js:117:22
            at async Object.countDistinct (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/@payloadcms+drizzle@3.63.0_@types+pg@8.10.2_payload@3.63.0_graphql@16.12.0_typescript@5.7.3__pg@8.16.3/node_modules/@payloadcms/drizzle/dist/postgres/countDistinct.js:5:29)
            at async find (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/@payloadcms+drizzle@3.63.0_@types+pg@8.10.2_payload@3.63.0_graphql@16.12.0_typescript@5.7.3__pg@8.16.3/node_modules/@payloadcms/drizzle/dist/find/findMany.js:101:21)
            at async findOperation (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/collections/operations/find.js:131:22)
            at async findHandler (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/collections/endpoints/find.js:9:20)
            at async handleEndpoints (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/utilities/handleEndpoints.js:189:26)
            at async handleEndpoints (file:///Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/payload@3.63.0_graphql@16.12.0_typescript@5.7.3/node_modules/payload/dist/utilities/handleEndpoints.js:87:26)
            at async eval (webpack-internal:///(rsc)/./node_modules/.pnpm/@payloadcms+next@3.63.0_@types+react@19.1.8_graphql@16.12.0_monaco-editor@0.54.0_next@1_586d12eb154d67305d3c15ed71b4ae01/node_modules/@payloadcms/next/dist/routes/rest/index.js:30:20)
            at async AppRouteRouteModule.do (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:5:38782)
            at async AppRouteRouteModule.handle (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:5:45984)
            at async responseGenerator (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:206:38)
            at async AppRouteRouteModule.handleResponse (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/compiled/next-server/app-route.runtime.dev.js:1:183692)
            at async handleResponse (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:268:32)
            at async handler (webpack-internal:///(rsc)/./node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/build/webpack/loaders/next-app-loader/index.js?name=app%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&page=%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute&appPaths=&pagePath=private-next-app-dir%2F(payload)%2Fapi%2F%5B...slug%5D%2Froute.ts&appDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug%2Fsrc%2Fapp&pageExtensions=tsx&pageExtensions=ts&pageExtensions=jsx&pageExtensions=js&rootDir=%2FUsers%2Fgyozo%2FDownloads%2Fpayloadcms-upload-hasmany-bug&isDev=true&tsconfigPath=tsconfig.json&basePath=&assetPrefix=&nextConfigOutput=&preferredRegion=&middlewareConfig=e30%3D&isGlobalNotFoundEnabled=!:320:13)
            at async doRender (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1592:34)
            at async DevServer.renderToResponseWithComponentsImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1934:13)
            at async DevServer.renderPageComponent (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:2400:24)
            at async DevServer.renderToResponseImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:2440:32)
            at async DevServer.pipeImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:1035:25)
            at async NextNodeServer.handleCatchallRenderRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/next-server.js:393:17)
            at async DevServer.handleRequestImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/base-server.js:925:17)
            at async /Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/dev/next-dev-server.js:398:20
            at async Span.traceAsyncFn (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/trace/trace.js:157:20)
            at async DevServer.handleRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/dev/next-dev-server.js:394:24)
            at async invokeRender (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:239:21)
            at async handleRequest (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:436:24)
            at async requestHandlerImpl (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/router-server.js:464:13)
            at async Server.requestListener (/Users/gyozo/Downloads/payloadcms-upload-hasmany-bug/node_modules/.pnpm/next@15.4.7_@babel+core@7.28.5_@playwright+test@1.56.1_react-dom@19.1.0_react@19.1.0__react@19.1.0_sass@1.77.4/node_modules/next/dist/server/lib/start-server.js:218:13)
    "query": "select count(*) from \"media\" where \"media\".\"id\" in ($1, $2)",
    "params": [
      {
        "relationTo": "media",
        "value": "2"
      },
      "1"
    ]
  }
POST /api/media 500 in 18ms
```
