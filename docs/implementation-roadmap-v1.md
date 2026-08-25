# FIRZ Implementation Roadmap v1

## Delivery Principle

Implementasi FIRZ dilakukan dalam milestone berurutan.

Setiap milestone harus melewati:

```text
IMPLEMENTED
    ↓
BEHAVIOR VERIFIED
    ↓
MILESTONE ACCEPTED
```

Build sukses atau tests pass saja tidak cukup sebagai bukti feature correctness.

---

# Milestones

## M0 — Project Foundation

Membangun project foundation yang production-capable tetapi tetap minimal.

Includes:

* repository structure
* Go backend skeleton
* Android Kotlin + Compose skeleton
* configuration conventions
* PostgreSQL connectivity foundation
* migration mechanism
* Room foundation
* API/network foundation
* health/readiness
* logging/error conventions
* Ubuntu/systemd/reverse-proxy deployment foundation
* foundation security verification

Tidak termasuk domain features.

### Implementation increments

1. M0.1 — Repository & Project Boundaries
2. M0.2 — Backend Runtime Foundation
3. M0.3 — PostgreSQL & Migration Foundation
4. M0.4 — Android Application Foundation
5. M0.5 — Room / Local-First Foundation
6. M0.6 — API Client & Contract Foundation
7. M0.7 — Ubuntu Deployment Foundation
8. M0.8 — Foundation Verification & Security Gate

---

## M1 — Google Auth + FIRZ Session

Objective:

Mengubah verified Google identity menjadi FIRZ user/session yang dikelola backend.

Key concerns:

* backend Google token verification
* FIRZ user identity
* FIRZ sessions
* logout/revocation
* authenticated API boundary
* Android session persistence

Tidak termasuk Family Space.

---

## M2 — Family Space + Membership

Objective:

Membangun shared-family tenant boundary.

Key capabilities:

* Family Space
* membership
* invite/join lifecycle sesuai approved UX
* family-scoped authorization
* baseline roles

Cross-family isolation harus dibuktikan server-side.

---

## M3 — Basic Text Chat

Objective:

Membangun persisted conversation dan basic text messaging.

Includes:

* conversation
* participants
* direct/group-compatible model
* text messages
* conversation list
* persisted history
* pagination
* Room cache

Tidak termasuk realtime.

---

## M4 — Realtime + Offline Sync

Objective:

Membuat messaging local-first dan realtime.

Includes:

* authenticated WebSocket
* reconnect
* incremental synchronization
* outgoing offline queue
* deduplication
* reconciliation
* Room as local source of truth

Tidak menggunakan Redis untuk MVP.

---

## M5 — Media: Photo + Voice + Sticker

Objective:

Menambahkan media messaging dengan secure backend-managed storage.

Includes:

* photo messages
* voice notes
* stickers
* media metadata
* upload/download
* private Google Drive storage adapter

Tidak menggunakan public Drive URLs sebagai authorization mechanism.

---

## M6 — Advanced Chat

Objective:

Mengembangkan interaction model chat.

Candidate scope:

* replies
* reactions
* edits
* deletes
* read receipts
* typing indicators
* group management

Architecture harus tetap kompatibel dengan:

* channels
* threads
* bots
* slash commands

Final M6 scope harus dikunci sebelum implementation breakdown.

---

## M7 — Finance

Objective:

Membangun finance capability dengan explicit ownership dan visibility.

Personal financial data tidak otomatis menjadi family-visible.

MVP tidak mencakup:

* banking integration
* payment processing
* bank scraping
* investment platform

Financial amounts tidak boleh menggunakan floating-point representation.

---

## M8 — Gallery

Objective:

Membangun family media browsing di atas secure media infrastructure M5.

Gallery harus menghormati:

* ownership
* personal visibility
* shared family visibility
* family isolation

---

## M9 — Journal

Objective:

Menyediakan private journal dan reflection capability.

Expected direction:

* private journal entry
* mood/emotion
* reflection
* optional motivational content
* local-first behavior

Journal dianggap high-sensitivity personal data.

Family administrator tidak otomatis memiliki akses.

---

## M10 — FIRZ Assistant

Objective:

Menyediakan contextual FIRZ Assistant menggunakan bounded context dan authorized application services.

Assistant tidak boleh:

* memiliki unrestricted database access
* bypass authorization
* membaca seluruh family/personal history secara default
* menjadikan LLM sebagai security boundary

Business actions harus menggunakan existing application services.

---

# Dependency Overview

```text
M0
 ↓
M1
 ↓
M2
 ↓
M3
 ↓
M4
 ↓
M5
 ↓
M6
 │
 ├── M7 Finance
 ├── M8 Gallery
 └── M9 Journal
        ↓
   M10 FIRZ Assistant
```

M7, M8, dan M9 dapat memiliki sequencing implementation yang berbeda setelah shared infrastructure matang.

---

# Current Delivery Focus

Current implementation target:

**M0.1 — Repository & Project Boundaries**

Do not start M0.2 or later milestone work before M0.1 has been implemented, reviewed, and accepted.

---

# Coding Agent Rule

Setiap increment coding-agent harus:

* memiliki objective yang jelas
* scope dan non-scope
* menyebut architecture constraints
* membatasi affected areas
* memiliki acceptance criteria
* memiliki required tests
* memiliki verification requirements
* melaporkan actual changes
* melaporkan dependencies baru
* tidak melakukan unrelated refactoring

Coding agent tidak boleh meneruskan sendiri ke increment berikutnya.

Setelah setiap increment, hasil harus direview sebelum pekerjaan berikutnya diberikan.
