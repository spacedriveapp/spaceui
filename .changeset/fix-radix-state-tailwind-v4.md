---
'@spacedrive/primitives': patch
---

Replace deprecated `radix-state-*` Tailwind variants with `data-[state=*]:*` selectors in `Switch`, `Checkbox`, and `RadioGroup`. Tailwind v4 dropped the `radix-state-*` variant family; the deprecated variants never matched at runtime, causing every Switch/Checkbox/RadioGroup in consumer apps to render with the unchecked background color even when the underlying `data-state` was `"checked"` or `"on"`. For `Switch`, also adds explicit `data-[state=unchecked]:bg-app-line` and `data-[state=unchecked]:translate-x-0` for parity with the checked state.
