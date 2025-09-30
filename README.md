
# Draft Creator for Book Report

## How to initialize this app

<https://vite.dev/guide/#scaffolding-your-first-vite-project>

```console
❯ npm create vite@latest draft-creator-for-book-report -- --template react-ts
```

<https://mastra.ai/ja/docs/frameworks/web-frameworks/vite-react>

```console
❯ npm install mastra@latest @mastra/core@latest @mastra/libsql@latest @mastra/client-js@latest
❯ npx mastra@latest init --dir . --components agents,tools --example --llm google
```

Add the following line to tsconfig.json

```json
{
  ...
  "exclude": ["dist", ".mastra"]
}
```

Add the following line to package.json

```json
{
  "scripts": {
    ...
    "dev:mastra": "mastra dev --dir mastra",
    "build:mastra": "mastra build --dir mastra"
  }
}
```

Add some files

- `lib/mastra.ts`
- `app/routes.ts`

<https://reactrouter.com/upgrading/component-routes>

```
❯ npm install -D @react-router/dev
❯ npm install @react-router/node
```

Changed vite.config.ts

```diff
-import react from '@vitejs/plugin-react'
+import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";


export default defineConfig({
  plugins: [
-    react()
+    reactRouter()
  ],
});
```

Add `react-router.config.ts`.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  appDirectory: "app",
  ssr: false,
} satisfies Config;
```
