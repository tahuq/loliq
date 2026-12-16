# loliq FAQ

Frequently asked questions about loliq, the TypeScript helper for heading guard on HTML pages, with short direct answers.

**Does loliq modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one page at a time where the format allows, so memory stays roughly flat.

**Why only heading guard?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

