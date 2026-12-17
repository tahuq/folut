# folut design notes

These design notes explain why folut keeps its plural audit report sorted, small and free of runtime dependencies.

Goal: plural audit for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Sorting order depends on locale, not on code point order, so this case is handled explicitly.
