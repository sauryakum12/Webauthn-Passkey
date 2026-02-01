# WebAuthn Architecture & Flow Reference

A complete, architecture-first breakdown of **Web Authentication (WebAuthn)** — covering concepts, system design, flows, diagrams, APIs, and security considerations.

This repository is intended to serve as a **single source of truth** for understanding how WebAuthn works end-to-end, from browser and authenticator interactions to server-side verification.

---

## 🎯 Goals of This Repository

- Explain WebAuthn **from first principles**
- Provide **clear architecture and trust boundaries**
- Visualize **registration and authentication flows**
- Break down **browser and server APIs**
- Highlight **security guarantees, assumptions, and pitfalls**
- Act as a **reference** for engineers implementing WebAuthn in real systems

---

## 👥 Who This Is For

- Backend & platform engineers
- Security engineers
- Software architects
- Developers implementing or reviewing WebAuthn
- Anyone who wants to *actually understand* how WebAuthn works under the hood

---

## 📚 What This Repository Covers

- WebAuthn concepts and terminology
- High-level and detailed architecture
- Registration (credential creation) flow
- Authentication (assertion) flow
- Sequence diagrams and flow diagrams
- Browser APIs (`navigator.credentials.create`, `get`)
- Server-side responsibilities and APIs
- Data formats (challenges, attestation, assertions)
- Security model and threat considerations
- Common implementation pitfalls

---

## 🧭 Repository Structure


---

## 🧱 High-Level Architecture (Conceptual)

At a high level, WebAuthn involves four major actors:

- **User**
- **Client (Browser)**
- **Authenticator** (Platform or Roaming)
- **Relying Party (Server)**

The browser acts as a **trusted mediator** between the web application and the authenticator, while the server is responsible for generating challenges and verifying cryptographic assertions.

Detailed diagrams are available in the `03-diagrams/` directory.

---

## 🔄 Core Flows

### 1. Registration (Credential Creation)
- Server generates a challenge and options
- Browser invokes authenticator via WebAuthn API
- Authenticator creates a key pair
- Public key and attestation are sent to the server
- Server verifies and stores the credential

### 2. Authentication (Assertion)
- Server generates a challenge
- Browser requests assertion from authenticator
- Authenticator signs challenge with private key
- Server verifies signature and user presence / verification

Each step is documented with:
- Sequence diagrams
- Data structures
- Security implications

---

## 🔐 Security Model

This repository emphasizes **why WebAuthn is secure**, not just *how* to use it.

Topics include:
- Phishing resistance
- Origin binding
- Public key cryptography
- User presence vs user verification
- Replay protection
- Attestation trust models

---

## 🛠 Diagram Tooling

Diagrams may be created using:
- **Mermaid** (rendered directly in GitHub)
- **PlantUML**
- **Draw.io**

Where possible, diagram **source files** are included alongside exported images to keep diagrams maintainable and reviewable.

---

## 📖 References & Standards

- W3C WebAuthn Specification
- FIDO2 Specifications
- Browser vendor documentation
- Security research and best practices

See `resources/references.md` for links.

---

## 🚧 Status

This repository is a **work in progress** and will evolve over time.
Contributions, suggestions, and corrections are welcome.

---

## 📄 License

MIT License (or update as appropriate)


