# 🧬 Access AST (MDAST & HAST)

You can pass a ref to extract parsed syntax trees:

```ts
type astRef = {
  current: { mdast: Root; hast: HastRoot }[];
};
```

Useful for:

- DOCX/PDF generation
- Linting or analytics
- Structural validation or transformation
