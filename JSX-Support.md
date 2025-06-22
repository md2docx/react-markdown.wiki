# 🧠 JSX-Aware Parsing

You can pass JSX structures with embedded Markdown strings:

```tsx
<Md>
  <section>
    {"# Title\n\nThis is some **bold** text"}
  </section>
</Md>
```

- Each markdown string is parsed separately.
- `astRef.current` is an array: one node per Markdown string.
