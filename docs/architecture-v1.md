# FIRZ Architecture v1

## Status

**Approved baseline architecture**

Dokumen ini merupakan baseline arsitektur FIRZ untuk implementasi MVP.

Perubahan terhadap keputusan utama di bawah harus dilakukan melalui architecture review, bukan diubah secara sepihak oleh coding agent.

---

## Product

**FIRZ**
**Family Interaction & Relationship Zone**

A private space for your family.

FIRZ adalah private family-oriented Android application yang akan mencakup secara bertahap:

* private dan family messaging
* group conversations
* media dan file
* family gallery
* finance
* journal dan reflection
* agenda/reminders
* bot commands
* FIRZ Assistant

Privacy adalah core product property.

Data personal tidak otomatis menjadi family-visible.

---

# System Architecture

## Android

* Kotlin
* Jetpack Compose
* Room untuk local persistence
* local-first architecture
* Firebase Cloud Messaging untuk push
* WebSocket untuk realtime communication

Android tidak boleh mengakses PostgreSQL secara langsung.

Android berkomunikasi dengan FIRZ backend melalui explicit API contracts.

---

## Backend

Backend menggunakan:

**Go modular monolith**

Satu deployable backend application dengan internal module boundaries.

MVP tidak menggunakan:

* microservices
* Kafka
* Redis
* Kubernetes
* distributed event infrastructure

Abstraction hanya diperkenalkan ketika ada kebutuhan konkret.

---

## Database

Primary database:

**Supabase PostgreSQL**

Supabase digunakan sebagai managed PostgreSQL provider.

FIRZ tidak menggunakan Supabase Auth sebagai identity system.

Database hanya diakses melalui backend.

Schema evolution wajib menggunakan migrations.

Large binary media tidak disimpan langsung di PostgreSQL.

---

## Authentication

External identity:

**Google Sign-In**

Google membuktikan identity user.

FIRZ backend tetap bertanggung jawab atas:

* FIRZ user identity
* FIRZ sessions
* authorization
* membership
* resource access

Google identity dan FIRZ authorization adalah dua konsep berbeda.

---

## Family Boundary

Family Space menjadi tenant/shared-family boundary utama.

Membership harus diverifikasi server-side.

Menjadi anggota sebuah family tidak otomatis memberikan akses ke seluruh data member lain.

Harus dibedakan:

* personal data
* shared family data
* private conversation
* family conversation
* administrative access

Family administrator tidak otomatis memiliki hak baca terhadap seluruh personal/private content.

---

## Chat

Chat adalah primary product capability.

Conversation architecture harus dapat berkembang mendukung:

* direct messages
* group conversations
* family spaces
* channels
* replies
* threads
* reactions
* edits
* deletes
* attachments
* read receipts
* typing indicators
* presence
* bot users
* slash commands
* structured bot responses

Conversation model tidak boleh dibuat khusus hanya untuk one-to-one messaging.

---

## Realtime and Offline

Realtime transport:

**WebSocket**

Android menggunakan Room sebagai local state/persistence foundation.

Target architecture bersifat local-first.

UI sebaiknya mengonsumsi local state melalui repository layer, bukan bergantung langsung pada hasil network request.

Realtime delivery harus mendukung:

* reconnect
* deduplication
* incremental catch-up
* offline outgoing operations
* reconciliation dengan authoritative server state

Untuk MVP tidak digunakan Redis pub/sub.

---

## Media Storage

Large media/file storage:

**Private Google Drive melalui backend storage abstraction**

Android tidak berkomunikasi langsung dengan private Drive storage menggunakan privileged credentials.

Expected direction:

```text
Android
   ↓
FIRZ Backend
   ↓
Storage abstraction
   ↓
Private Google Drive
```

PostgreSQL menyimpan metadata/reference, bukan binary media.

Backend bertanggung jawab atas authorization media access.

---

## Push

Push notification:

**Firebase Cloud Messaging**

FCM merupakan notification/delivery assistance, bukan authoritative data source.

Aplikasi tetap harus melakukan synchronization dengan backend/local state.

---

# FIRZ Assistant

FIRZ Assistant harus menggunakan controlled application-service boundary.

Preferred direction:

```text
FIRZ Assistant
       ↓
Authorized application service
       ↓
Authorization policy
       ↓
Domain data/action
```

Tidak diperbolehkan:

```text
LLM → unrestricted direct database access
```

Assistant tidak menjadi authorization boundary.

Business actions sebaiknya reusable antara:

* normal application UI
* slash commands
* bots
* future natural-language assistant

Contoh:

```text
/expense 45000 makan
        ↓
ExpenseCommand
        ↓
ExpenseService
```

`ExpenseService` kemudian dapat digunakan oleh FIRZ Assistant tanpa menduplikasi business logic.

Assistant context harus dibatasi dan hanya menggunakan data yang relevan serta authorized.

---

# Security Principles

Server-side authorization adalah mandatory.

UI restrictions bukan security boundary.

Setiap protected operation harus mempertimbangkan:

* authentication
* authorization
* family isolation
* membership
* object ownership
* personal vs shared visibility
* conversation participation
* secure media access
* upload validation
* secrets management
* abuse prevention
* auditability

Secrets tidak boleh disimpan di source repository.

Termasuk:

* passwords
* Google credentials
* API keys
* database credentials
* service account private keys
* access tokens

---

# Deployment

Production deployment baseline:

* Ubuntu VPS
* CLI-based administration
* systemd
* reverse proxy
* HTTPS
* one backend application process for MVP

Tidak menggunakan Kubernetes atau orchestration platform untuk MVP.

Deployment harus tetap ringan karena FIRZ mengoptimalkan penggunaan VPS dan dependency.

---

# Development Environment

Initial engineering environment:

* Ubuntu VPS
* Go 1.26
* JDK 21
* Android SDK API 36
* Android Build Tools 36.1
* Git/GitHub SSH
* Codex CLI
* Gradle Wrapper akan menjadi bagian Android project

VPS memiliki resource terbatas, sehingga dependency, Gradle worker count, cache, dan installed Android SDK components harus dijaga.

---

# Architecture Change Rule

Coding agent tidak boleh mengubah architecture baseline secara sepihak.

Jika implementation membutuhkan perubahan material seperti:

* database provider baru
* new infrastructure service
* Redis
* additional backend service
* direct client database access
* replacement auth architecture
* different media provider
* major Android architecture change

pekerjaan harus dihentikan dan perubahan dibawa ke Architecture Review terlebih dahulu.
