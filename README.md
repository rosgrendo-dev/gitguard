# GitGuard: check a GitHub repo before you download it

**👉 [www.gitguard.es](https://www.gitguard.es)** · free · no sign-up · paste a link, get a verdict

[![GitGuard, a security scanner for GitHub repositories](https://www.gitguard.es/opengraph-image)](https://www.gitguard.es)

Some repositories imitate popular tools and ship malware in a ZIP, a script or an install hook. GitGuard reads the repository for you **before** you clone or run it, and explains what it found in plain language.

## How to use it

1. Open [www.gitguard.es](https://www.gitguard.es)
2. Paste any GitHub repository link
3. Read the verdict: **Safe** (75–100), **Caution** (40–74) or **Dangerous** (0–39)

## What it looks for

- Real file type by its bytes: disguised executables and double extensions
- Invisible Unicode characters
- Content hidden in Base64 or hex
- Code that runs on its own: npm, pip, VS Code, CI and AI agent hooks
- 300+ signatures for password and wallet stealers, backdoors, miners and ransomware

The repository is downloaded into memory and nothing in it is executed. The score comes from the rule engine. AI writes the summary and takes a second look at suspicious signals: it can raise a verdict to Caution, but it cannot remove a detection.

## Privacy

No accounts. Analyzed URLs are not saved to a database. Results are cached in server memory for up to 10 minutes.

## Limits

- It is not a sandbox: compiled binaries are flagged, not disassembled or run.
- Very large repositories may get a partial scan, and the report says so.
- **Safe** means nothing was detected. It is not a guarantee.

## Feedback

Found a false positive or something it missed? [Open an issue](https://github.com/rosgrendo-dev/gitguard/issues) with the repository link and what you expected. Please do not attach malware samples.

This repository is the project's public page and issue tracker. The source code is not published here.

---

## En español

**GitGuard** analiza cualquier repositorio de GitHub antes de que descargues nada: pega el enlace en **[www.gitguard.es](https://www.gitguard.es)** y en unos segundos sabrás si es seguro, requiere precaución o es peligroso. Gratis, sin registro y con la web en 9 idiomas.

¿Un falso positivo o algo que no ha detectado? [Abre un issue](https://github.com/rosgrendo-dev/gitguard/issues).
