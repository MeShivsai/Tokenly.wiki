<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tokenly</h1>
<p><strong>A local-only, encrypted credential vault for developers, QA engineers and DevOps teams.</strong>
Store PATs, API keys, database passwords and other secrets on your own machine, and copy them without ever putting them on screen.</p>
<blockquote>
<p><strong>Current version:</strong> 1.0.1 · <strong>Platform:</strong> Windows (installers published) · <strong>License:</strong> MIT · <strong>Author:</strong> <a href="https://bitsandbooks.in/">Shivsai Anantwar</a></p>
</blockquote>
<hr>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#why-tokenly-exists">Why Tokenly exists</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#screenshots">Screenshots</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#features">Features</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#using-tokenly">Using Tokenly</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#security-model">Security model</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101">Known limitations (v1.0.1)</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#building-from-source">Building from source</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#roadmap">Roadmap</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#faq">FAQ</a></li>
<li><a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#contributing-and-reporting-security-issues">Contributing and reporting security issues</a></li>
</ol>
<hr>
<h2>Why Tokenly exists</h2>
<p>On most SDLC teams, credentials end up in a Notepad file, a sticky note app or a <code>.txt</code> on the desktop. That file gets opened during screen shares, recorded in sprint demos, and shown during pair programming. Nobody means to leak a production token. It just happens when the secret is sitting in plain text in a window you're likely to share.</p>
<p>Tokenly is built around one rule: <strong>a credential's value should not be visible on screen during normal use.</strong> You copy secrets, you don't read them. Everything stays encrypted on your machine, and nothing is sent anywhere.</p>
<p><strong>Tokenly is:</strong></p>
<ul>
<li>A personal, offline vault for the credentials you use every day at work</li>
<li>Organized for engineering work: Git, Cloud, DB, API and CI/CD categories, plus token expiry tracking</li>
</ul>
<p><strong>Tokenly is not:</strong></p>
<ul>
<li>A team secrets manager (use Vault, AWS Secrets Manager, Doppler, etc. for shared or production secrets)</li>
<li>A browser password manager with autofill</li>
<li>A sync service. There is no cloud, no account and no server.</li>
</ul>
<hr>
<h2>Screenshots</h2>

First-time setup | Lock screen
-- | --
Setup screen | Lock screen


<hr>
<h2>FAQ</h2>
<p><strong>I forgot my master password. What can I do?</strong>
If you have a <code>.tkly</code> export and remember its export password: close Tokenly, delete (or move) <code>~/.tokenly/vault.enc</code>, start Tokenly, create a new vault, and import the export. Without an export, the data can't be recovered. This is the trade-off of zero-knowledge encryption.</p>
<p><strong>Does Tokenly sync between devices?</strong>
No, and that's deliberate. Use export/import to move data between machines.</p>
<p><strong>Does Tokenly connect to the internet?</strong>
No. There is no networking code in the backend and no remote fonts, scripts or analytics in the frontend. You can check this with <code>netstat</code>, Resource Monitor or a firewall while it's running.</p>
<p><strong>Why use this instead of KeePassXC, Bitwarden or 1Password?</strong>
If you already use one of those properly, for work credentials too, keep using it. They're mature and widely reviewed. Tokenly is narrower: a fast, offline workspace for engineering credentials, with dev-oriented categories, token expiry tracking, and a UI where values never appear during screen shares. It's meant to replace the Notepad file, not your password manager.</p>
<p><strong>Can I store production secrets in Tokenly?</strong>
For your own personal access, yes, with a strong master password. Shared production secrets used by services or pipelines belong in a proper secrets manager with access control and audit logs.</p>
<p><strong>I got a "Wrong password or corrupted vault" error, but I'm sure my password is right.</strong>
The file may be damaged (see <a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101">limitations</a>, item 4). Before you delete anything to start over, copy <code>vault.enc</code> somewhere safe. Then create a fresh vault and restore from your latest <code>.tkly</code> export.</p>
<p><strong>Windows says the installer is unrecognized.</strong>
The installers aren't code-signed yet. See <a href="https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#installation">Installation</a>.</p>
<p><strong>How do I reset Tokenly completely?</strong>
Delete <code>~/.tokenly/vault.enc</code>. <strong>This permanently destroys all stored credentials.</strong></p>
<hr>
<h2>Contributing and reporting security issues</h2>
<p><strong>Bugs and feature requests:</strong> open an <a href="https://github.com/MeShivsai/Tokenly/issues">issue</a>. Include your OS, Tokenly version and steps to reproduce. <strong>Never paste real credentials or your <code>vault.enc</code> into an issue.</strong></p>
<p><strong>Pull requests:</strong> welcome. Keep changes focused, explain the reasoning in the PR description, and for anything that touches <code>crypto.rs</code> or <code>vault.rs</code>, describe how you tested it, including failure cases.</p>
<p><strong>Security vulnerabilities:</strong> please <strong>don't open a public issue.</strong> Report privately through the repository's <strong>Security → Report a vulnerability</strong> tab (GitHub private vulnerability reporting). Adversarial review of the encryption, file handling, clipboard behaviour and IPC surface is especially welcome.</p>
<hr>
<h2>License</h2>
<p>MIT © 2026 Shivsai Anantwar. See <a href="https://github.com/MeShivsai/Tokenly/blob/main/LICENSE">LICENSE</a>.</p>
<p>Built by <a href="https://bitsandbooks.in/">Shivsai Anantwar</a> to solve a real problem seen on SDLC teams: credentials exposed during screen shares. If it helps you or your team, ⭐ the repo and share it.</p></body></html><!--EndFragment-->
</body>
</html># Tokenly

**A local-only, encrypted credential vault for developers, QA engineers and DevOps teams.**
Store PATs, API keys, database passwords and other secrets on your own machine, and copy them without ever putting them on screen.

> **Current version:** 1.0.1 · **Platform:** Windows (installers published) · **License:** MIT · **Author:** [[Shivsai Anantwar](https://bitsandbooks.in/)](https://bitsandbooks.in)

---

## Contents

1. [[Why Tokenly exists](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#why-tokenly-exists)](#why-tokenly-exists)
2. [[Screenshots](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#screenshots)](#screenshots)
3. [[Features](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#features)](#features)
4. [[Installation](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#installation)](#installation)
5. [[Using Tokenly](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#using-tokenly)](#using-tokenly)
6. [[Security model](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#security-model)](#security-model)
7. [[Known limitations (v1.0.1)](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101)](#known-limitations-v101)
8. [[Architecture](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#architecture)](#architecture)
9. [[Building from source](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#building-from-source)](#building-from-source)
10. [[Roadmap](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#roadmap)](#roadmap)
11. [[FAQ](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#faq)](#faq)
12. [[Contributing and reporting security issues](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#contributing-and-reporting-security-issues)](#contributing-and-reporting-security-issues)

---

## Why Tokenly exists

On most SDLC teams, credentials end up in a Notepad file, a sticky note app or a `.txt` on the desktop. That file gets opened during screen shares, recorded in sprint demos, and shown during pair programming. Nobody means to leak a production token. It just happens when the secret is sitting in plain text in a window you're likely to share.

Tokenly is built around one rule: **a credential's value should not be visible on screen during normal use.** You copy secrets, you don't read them. Everything stays encrypted on your machine, and nothing is sent anywhere.

**Tokenly is:**
- A personal, offline vault for the credentials you use every day at work
- Organized for engineering work: Git, Cloud, DB, API and CI/CD categories, plus token expiry tracking

**Tokenly is not:**
- A team secrets manager (use Vault, AWS Secrets Manager, Doppler, etc. for shared or production secrets)
- A browser password manager with autofill
- A sync service. There is no cloud, no account and no server.

---

## Screenshots

| First-time setup | Lock screen |
|---|---|
| ![[Setup screen](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Setup%20screen%20with%20warning.png)](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Setup%20screen%20with%20warning.png) | ![[Lock screen](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Lockscreen.png)](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Lockscreen.png) |

**[Dashboard](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Dashboard.png)**

![Dashboard](https://raw.githubusercontent.com/MeShivsai/Tokenly/main/docs/Tokenly%20Dashboard.png)

---

## Features

| Area | What it does |
|---|---|
| **Masked by default** | Secret values show as `••••••••••••` in the table. Copying never puts the value on screen. |
| **Hold to reveal** | Hold the 👁 button to see a value; release (or move the mouse away) to hide it again. |
| **Clipboard auto-clear** | 30 seconds after a copy, Tokenly overwrites the clipboard. See [[limitations](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101)](#known-limitations-v101) for what this does and doesn't cover. |
| **Auto-lock** | Locks after a period without mouse or keyboard activity in the Tokenly window (1–60 minutes, default 2). |
| **Unlock throttling** | After 3 wrong master passwords, the unlock screen locks for 3 minutes. |
| **Categories** | Git, Cloud, DB, API, CI/CD, Other. Each has its own colour tag. |
| **Expiry tracking** | Optional expiry date per credential. Rows get a warning highlight with "Nd left" within 7 days of expiry, and a danger highlight once expired. |
| **Last-copied tracking** | Shows when each secret was last copied ("5m ago", "Never"). |
| **Search** | Filters by name or category as you type. |
| **Encrypted export / import** | Back up the whole vault to a `.tkly` file protected by a separate export password, then restore it on any machine. |
| **Change master password** | Re-encrypts the vault with a new master password. |
| **OS-aware theme** | Light or dark, following your system setting. |
| **Offline** | No network code in the app and no remote resources loaded. |

---

## Installation

### Windows

1. Open the [[Releases](https://github.com/MeShivsai/Tokenly/releases)](https://github.com/MeShivsai/Tokenly/releases) page and download the latest installer:
   - `Tokenly_<version>_x64_en-US.msi` (MSI), or
   - `Tokenly_<version>_x64-setup.exe` (NSIS installer)
2. Run the installer.
3. **Windows SmartScreen warning:** the installers are not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. If you'd rather not trust an unsigned binary, [[build from source](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#building-from-source)](#building-from-source). That's a reasonable choice for a security tool.

### macOS / Linux

No installer is published yet. Tokenly is built on Tauri, which supports both platforms, so you can [[build from source](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#building-from-source)](#building-from-source).

---

## Using Tokenly

### 1. Create your vault (first launch)

Choose a **master password** (minimum 8 characters) and confirm it.

> ⚠️ **There is no password recovery.** The master password is the encryption key for your vault. Tokenly never saves it to disk, and there is no reset, no recovery email and no backdoor. If you forget it, the data cannot be decrypted by anyone, including the developer.

**Choosing a good master password:** the strength meter only measures length. If someone copies your `vault.enc` file, your master password is the only thing protecting it from an offline guessing attack (see [[Security model](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#security-model)](#security-model)). Use a passphrase of four or more random words, or 16+ characters, that you don't use anywhere else.

### 2. Unlock

Enter your master password. After three wrong attempts the screen locks for three minutes.

### 3. Add a credential

Click **+ Add** and fill in:

| Field | Required | Notes |
|---|---|---|
| Name | ✅ | e.g. `GitHub PAT – Prod` (max 100 chars). Also used to spot duplicates on import. |
| Username | — | Optional. Has its own Copy button. |
| Secret / Token / Password | ✅ | Masked while you type. Hold **Show** to check it. |
| Category | — | Git, Cloud, DB, API, CI/CD, Other |
| Notes | — | Shown in plain text under the name in the table, so it's visible on screen shares. Don't put secrets here. |
| Expiry date | — | Enables the expiry warnings. |

### 4. Use a credential

- **Copy**: copies the secret. A toast confirms *"Copied secret. Clears in 30s."*
- **👁 Hold**: shows the value only while the button is held down.
- **✏**: edit.
- **🗑**: delete, after a confirmation. **Deletion is permanent.**

### 5. Lock

Click **🔒 Lock** whenever you step away or start a screen share. Tokenly also locks on its own after the inactivity timeout.

### 6. Settings

| Setting | What it does |
|---|---|
| **Auto-lock timeout** | 1, 2, 5, 10, 15, 30 or 60 minutes. *In v1.0.1 this resets to 2 minutes each time the vault locks.* |
| **Change master password** | Enter your current password, then the new one twice. **Export a backup first** (see [[limitations](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101)](#known-limitations-v101)). |
| **Export vault** | Choose an export password (8+ characters, can differ from your master password) and a save location. Produces `tokenly-export-YYYYMMDD.tkly`. |
| **Import vault** | Pick a `.tkly` file and enter its export password. Credentials whose **name** matches an existing entry (case-insensitive) are skipped. Everything else is added. |
| **About** | Version, vault location and crypto summary. |

### Moving to a new machine

1. Old machine: **Settings → Export vault**
2. Copy the `.tkly` file across (USB, or any channel; the file is encrypted)
3. New machine: install Tokenly, create a vault, then **Settings → Import vault**

### Backups

Tokenly has no automatic backup. **Export to `.tkly` regularly** and keep the file somewhere other than your laptop. The export is encrypted, but its export password is just as unrecoverable as your master password.

---

## Security model

### Cryptography

| Component | Choice |
|---|---|
| Key derivation | **Argon2id** (RustCrypto `argon2` 0.5.3, library defaults: 19 MiB memory, 2 iterations, 1 lane, 32-byte output) |
| Encryption | **AES-256-GCM** (RustCrypto `aes-gcm` 0.10), authenticated, so any modification to the file is detected and decryption fails |
| Salt | 16 random bytes, **regenerated on every write** |
| Nonce | 12 random bytes, **regenerated on every write** |
| RNG | `rand::thread_rng()` (CSPRNG) |

### Vault file format

**Location:** `~/.tokenly/vault.enc`
- Windows: `C:\Users\<you>\.tokenly\vault.enc`
- macOS: `/Users/<you>/.tokenly/vault.enc`

```text
vault.enc  =  Base64( salt[16] ‖ nonce[12] ‖ ciphertext ‖ GCM tag[16] )

key        =  Argon2id(master_password, salt) → 32 bytes
plaintext  =  JSON { "version": 1, "credentials": [ Credential, ... ] }
```

`.tkly` export files use **the exact same format**, keyed with the export password instead of the master password.

Every credential field (name, username, secret, notes, dates) is inside the encrypted JSON. Without the password, the file shows nothing except its approximate size.

### Threat model

| Scenario | Protected? | Why |
|---|---|---|
| Secret visible during a screen share or recording | ✅ Yes | Values are masked and copy-only. Hold-to-reveal is the only way to show one. |
| Someone reads `vault.enc` from disk or a backup | ✅ Yes, *if your master password is strong* | AES-256-GCM with an Argon2id-derived key. A weak password can be brute-forced offline. |
| Someone edits `vault.enc` | ✅ Detected | GCM authentication fails, so the vault won't open. It is not silently altered. |
| Data leaves your machine | ✅ No network path | The app contains no networking code and loads no remote resources. |
| Someone uses your unlocked, unattended laptop | ⚠️ Partially | Auto-lock limits the window. Lock manually when you step away. |
| Malware or a debugger running as your user while Tokenly is unlocked | ❌ No | No local app can defend against this. See limitations below. |
| Clipboard history or clipboard sync tools | ❌ Not in v1.0.1 | See limitations below. |
| You forget your master password | ❌ By design | Zero-knowledge. There is nothing to recover from. |

**Independent review:** Tokenly has **not** had an independent security audit. The crypto uses well-regarded RustCrypto crates and doesn't implement any primitives itself, but the way they're put together hasn't had outside review. Adversarial review is welcome; see [[reporting security issues](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#contributing-and-reporting-security-issues)](#contributing-and-reporting-security-issues).

---

## Known limitations (v1.0.1)

This section is honest on purpose. A security tool that overstates its guarantees is worse than one that states its limits. Each item below is tracked in the [[Roadmap](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#roadmap)](#roadmap).

1. **Secrets are held in the UI process while unlocked.** On unlock, the decrypted credential list is sent to the frontend (the Tauri webview), and the master password stays in frontend memory for the session so it can be passed to the backend with each operation. The Rust backend keeps no key between calls. Locking drops these references, but JavaScript strings can't be explicitly wiped, so they stay in memory until garbage collection clears them.
2. **Unlock throttling exists only in the UI.** The 3-attempt lockout is enforced in the interface and resets if the app restarts. It does nothing against an offline attack on a copied `vault.enc`. There, Argon2id and your password strength are the only defence.
3. **Clipboard clearing is best-effort.**
   - If **Windows Clipboard History (Win + V)** or **cloud clipboard sync** is on, copied secrets stay in that history after Tokenly clears the clipboard. *If you use Tokenly during screen shares, consider turning Clipboard History off.*
   - If you **quit** Tokenly within 30 seconds of copying, the clipboard is not cleared.
   - The clear overwrites whatever is on the clipboard at that moment, even if you've copied something else since.
4. **Vault writes are not atomic.** Every change, including each **Copy** (which updates "last copied"), rewrites the whole `vault.enc` in place. If the write is interrupted (crash, power loss, full disk), the file can be left corrupted, and it will show the same error as a wrong password. **Keep a recent `.tkly` export.**
5. **Changing the master password is not transactional.** The vault is recreated empty under the new password, and credentials are then re-added one at a time. If this is interrupted, credentials can be lost. **Export a backup immediately before changing your password.**
6. **The auto-lock setting is not saved.** It goes back to 2 minutes after every lock.
7. **No Content Security Policy** is set for the webview, and the unused `opener` plugin is still enabled.
8. **No single-instance guard.** If you run two Tokenly windows, changes made in one can overwrite the other's.
9. **Unsigned installers.** Windows SmartScreen will warn on install.
10. **Argon2 parameters are not stored in the file.** They are the library defaults, which match the OWASP minimum for Argon2id. Raising them later needs a file-format version bump (planned).

---

## Architecture

```mermaid
flowchart LR
    subgraph UI["Frontend · React 19 + TypeScript (Tauri webview)"]
        A[App.tsx<br/>setup · lock · session state]
        D[Dashboard.tsx<br/>table · copy · reveal · auto-lock]
        S[Settings.tsx<br/>export · import · change password]
        C[AddCredential.tsx<br/>add / edit modal]
    end

    subgraph BE["Backend · Rust (Tauri 2)"]
        L[lib.rs<br/>9 IPC commands]
        V[vault.rs<br/>file I/O · CRUD · export/import]
        K[crypto.rs<br/>Argon2id · AES-256-GCM]
    end

    F[("~/.tokenly/vault.enc")]
    X[(".tkly export file")]

    A & D & S -->|"invoke(cmd, { password, ... })"| L
    L --> V --> K
    V <--> F
    V <--> X
```

### How a write works

Every mutating command follows the same **read, decrypt, modify, encrypt, write** cycle. There's no in-memory cache in the backend, so each command runs Argon2id **twice** (once to decrypt, once to re-encrypt with a fresh salt).

```mermaid
sequenceDiagram
    participant UI as React UI
    participant R as Rust backend
    participant FS as vault.enc
    UI->>R: add_credential(password, credential)
    R->>FS: read file
    R->>R: Argon2id(password, old salt) → key<br/>AES-GCM decrypt → JSON
    R->>R: push credential
    R->>R: new salt + nonce<br/>Argon2id → key · AES-GCM encrypt
    R->>FS: overwrite file
    R-->>UI: Ok(())
    UI->>UI: update local state
```

### IPC commands

| Command | Arguments | Returns |
|---|---|---|
| `vault_exists` | — | `bool` |
| `init_vault` | `password` | `()` (creates an empty vault, **overwriting any existing one**) |
| `unlock_vault` | `password` | `Credential[]` (fully decrypted) |
| `add_credential` | `password`, `credential` | `()` |
| `update_credential` | `password`, `credential` | `()` (matched by `id`) |
| `delete_credential` | `password`, `credentialId` | `()` |
| `update_last_copied` | `password`, `credentialId`, `timestamp` | `()` |
| `export_vault` | `masterPassword`, `exportPassword`, `exportPath` | `()` |
| `import_vault` | `masterPassword`, `exportPassword`, `importPath` | `{ imported, skipped }` |

### Data model

```ts
interface Credential {
  id: string;                 // crypto.randomUUID()
  name: string;
  username: string | null;
  value: string;              // the secret
  category: string;           // "Git" | "Cloud" | "DB" | "API" | "CI/CD" | "Other"
  notes: string;
  expiry_date: string | null; // YYYY-MM-DD
  created_at: string;         // ISO 8601
  last_copied: string | null; // ISO 8601
}
```

### Tech stack

| Layer | Technology |
|---|---|
| Desktop runtime | Tauri 2 |
| Backend | Rust (edition 2021) |
| Crypto | `aes-gcm` 0.10, `argon2` 0.5, `rand` 0.8 |
| Frontend | React 19, TypeScript 5.8, Vite 7 |
| Styling | Tailwind CSS 4 + custom CSS variables (OS-aware theme) |
| Native dialogs | `tauri-plugin-dialog` (export/import file pickers) |
| Packaging | MSI + NSIS (Windows) |

### Project structure

```text
Tokenly/
├── src/                     # React frontend
│   ├── App.tsx              # Setup + lock screens, session state
│   ├── Dashboard.tsx        # Credential table, copy/reveal, auto-lock
│   ├── AddCredential.tsx    # Add / edit modal
│   ├── Settings.tsx         # Auto-lock, export, import, change password, about
│   ├── types.ts             # Credential type, categories
│   └── App.css              # Theme (light/dark via prefers-color-scheme)
├── src-tauri/               # [Rust](https://rustup.rs/) backend
│   ├── src/
│   │   ├── lib.rs           # Tauri command handlers
│   │   ├── vault.rs         # Vault file I/O, CRUD, export/import
│   │   ├── crypto.rs        # Argon2id + AES-256-GCM
│   │   └── main.rs          # Entry point
│   ├── capabilities/        # Tauri permission set
│   ├── Cargo.toml
│   └── tauri.conf.json
└── docs/                    # Screenshots, beta user guide, feedback form
```

---

## Building from source

### Prerequisites

- [Rust](https://rustup.rs/) (stable)
- [[Node.js](https://nodejs.org/)](https://nodejs.org/) 20.19+ or 22.12+ (required by Vite 7) and npm
- Tauri 2 system dependencies for your OS: see the [[Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/)](https://v2.tauri.app/start/prerequisites/)
  - Windows: Microsoft C++ Build Tools + WebView2 (preinstalled on Windows 10/11)

### Develop

```bash
git clone https://github.com/MeShivsai/Tokenly.git
cd Tokenly
npm install
npm run tauri dev
```

The dev server runs on `http://localhost:1420`, inside the Tauri window only.

### Production build

```bash
npm run tauri build
```

Output (Windows):

```text
src-tauri/target/release/bundle/msi/Tokenly_<version>_x64_en-US.msi
src-tauri/target/release/bundle/nsis/Tokenly_<version>_x64-setup.exe
```

### Gotchas

- **Keep `edition = "2021"` in `src-tauri/Cargo.toml`.** It's the Rust language edition, not the product year. Changing it breaks the build.
- `time` is pinned to `=0.3.36` in `Cargo.toml`. Leave it pinned unless you're deliberately upgrading and testing.
- Your dev vault and installed-app vault share the same path (`~/.tokenly/vault.enc`). **Back up your real vault before developing against it.**

---

## Roadmap

Status labels: **Planned**, meaning committed direction, and **Under consideration**, meaning still being designed.

### Security hardening

| Item | Status |
|---|---|
| Keep the derived key in the Rust backend for the session. Stop sending the master password over IPC on every call, and send only non-secret metadata to the UI. | Planned |
| Write and clear the clipboard from Rust, excluded from Windows Clipboard History and cloud sync | Planned |
| Atomic vault writes (temp file → flush → rename) plus a last-known-good backup | Planned |
| Transactional master-password change (one decrypt, one re-encrypt, atomic swap) | Planned |
| Unlock backoff enforced and persisted in the backend | Planned |
| Strict Content Security Policy; remove the unused `opener` plugin | Planned |
| Zeroize key material and plaintext buffers in Rust | Planned |
| Versioned file header that stores KDF parameters, so they can be upgraded safely | Planned |
| Single-instance guard | Planned |
| Independent security review | Planned |

### Product (from beta feedback)

| Item | Status |
|---|---|
| Master password recovery: strict no-recovery with stronger onboarding, an offline recovery key, or an optional key file | Under consideration |
| OS biometric unlock (Windows Hello / Touch ID), instead of TOTP MFA, which adds little on a local-only app | Under consideration |
| Consolidated per-row action menu (Copy stays a single click) | Planned |
| Safer deletes: a recycle bin or stronger confirmation | Under consideration |
| Saved settings (auto-lock timeout) | Planned |

### Engineering and distribution

| Item | Status |
|---|---|
| Unit tests for `crypto.rs` and `vault.rs` (round-trip, tamper detection, wrong password, corrupt file) | Planned |
| CI: `cargo clippy`, `cargo test`, `tsc` and build on every PR | Planned |
| Release workflow with signed Windows installers | Planned |
| macOS build | Planned |

---

## FAQ

**I forgot my master password. What can I do?**
If you have a `.tkly` export and remember its export password: close Tokenly, delete (or move) `~/.tokenly/vault.enc`, start Tokenly, create a new vault, and import the export. Without an export, the data can't be recovered. This is the trade-off of zero-knowledge encryption.

**Does Tokenly sync between devices?**
No, and that's deliberate. Use export/import to move data between machines.

**Does Tokenly connect to the internet?**
No. There is no networking code in the backend and no remote fonts, scripts or analytics in the frontend. You can check this with `netstat`, Resource Monitor or a firewall while it's running.

**Why use this instead of KeePassXC, Bitwarden or 1Password?**
If you already use one of those properly, for work credentials too, keep using it. They're mature and widely reviewed. Tokenly is narrower: a fast, offline workspace for engineering credentials, with dev-oriented categories, token expiry tracking, and a UI where values never appear during screen shares. It's meant to replace the Notepad file, not your password manager.

**Can I store production secrets in Tokenly?**
For your own personal access, yes, with a strong master password. Shared production secrets used by services or pipelines belong in a proper secrets manager with access control and audit logs.

**I got a "Wrong password or corrupted vault" error, but I'm sure my password is right.**
The file may be damaged (see [[limitations](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#known-limitations-v101)](#known-limitations-v101), item 4). Before you delete anything to start over, copy `vault.enc` somewhere safe. Then create a fresh vault and restore from your latest `.tkly` export.

**Windows says the installer is unrecognized.**
The installers aren't code-signed yet. See [[Installation](https://claude.ai/chat/57598955-0b02-42fd-aeff-7c339bdda8af#installation)](#installation).

**How do I reset Tokenly completely?**
Delete `~/.tokenly/vault.enc`. **This permanently destroys all stored credentials.**

---

## Contributing and reporting security [issue](https://github.com/MeShivsai/Tokenly/issues)s

**Bugs and feature requests:** open an [issue](https://github.com/MeShivsai/Tokenly/issues). Include your OS, Tokenly version and steps to reproduce. **Never paste real credentials or your `vault.enc` into an issue.**

**Pull requests:** welcome. Keep changes focused, explain the reasoning in the PR description, and for anything that touches `crypto.rs` or `vault.rs`, describe how you tested it, including failure cases.

**Security vulnerabilities:** please **don't open a public issue.** Report privately through the repository's **Security → Report a vulnerability** tab (GitHub private vulnerability reporting). Adversarial review of the encryption, file handling, clipboard behaviour and IPC surface is especially welcome.

---

## License

MIT © 2026 Shivsai Anantwar. See [[LICENSE](https://github.com/MeShivsai/Tokenly/blob/main/LICENSE)](https://github.com/MeShivsai/Tokenly/blob/main/LICENSE).

Built by [[Shivsai Anantwar](https://bitsandbooks.in/)](https://bitsandbooks.in) to solve a real problem seen on SDLC teams: credentials exposed during screen shares. If it helps you or your team, ⭐ the repo and share it.