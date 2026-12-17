# kufef design notes

These design notes explain why kufef keeps its unit stats report sorted, small and free of runtime dependencies.

Goal: unit stats for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
