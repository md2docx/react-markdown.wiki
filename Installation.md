# 🚀 Installation

Install via your package manager of choice:

```bash
npm install @m2d/react-markdown
# or
pnpm add @m2d/react-markdown
# or
yarn add @m2d/react-markdown
```

## SSR vs Client

### ✅ Server-Safe (Default)

```tsx
import { Md } from "@m2d/react-markdown";
```

### 🔁 Client-Side Rendering

```tsx
import { Md } from "@m2d/react-markdown/client";
```

Use the client version if using dynamic JSX evaluation or `useId`.
