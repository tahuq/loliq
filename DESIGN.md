# loliq design notes

These design notes explain why loliq keeps its heading guard report sorted, small and free of runtime dependencies.

Goal: heading guard for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
