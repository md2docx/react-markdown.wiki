# 🧩 Plugin Support

Compatible with any `remark` or `rehype` plugin:

```tsx
import remarkGfm from "remark-gfm";
import rehypeSlug from "rehype-slug";

<Md
  remarkPlugins={[remarkGfm]}
  rehypePlugins={[rehypeSlug]}>
  {markdown}
</Md>
```

Uses the Unified processing pipeline internally.
