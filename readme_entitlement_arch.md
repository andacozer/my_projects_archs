# Entitlement Server Architecture Document

## TR - Turkce Mimari Dokuman

### 1. Amac

Bu dokuman, `Multi-tenant Entitlement Server` icin:

- sistem mimarisini
- tasarim prensiplerini
- is akislarini
- OpenAPI/endpoint tasarimini
- veritabani modelini
- MVP'den production mimariye gecis yolunu

tek dosyada aciklar.

Bu belge hem mevcut file-based MVP yapisini hem de production hedef mimarisini kapsar.

### 2. Urun Tanimi

Bu platform, operatorler ve MVNO'lar icin su servisler uzerinde entitlement karari vermek uzere tasarlanmistir:

- eSIM
- VoLTE
- VoWiFi

Her tenant bir operatoru, markayi, lab ortamını veya musteri deployment'ini temsil eder.

### 3. Yuksek Seviye Mimari

Sistem katmanli yapida tasarlanmistir:

1. API Layer
   - REST endpointlerini sunar
   - request/response validation yapar
   - guvenlik kontrolunu uygular

2. Service Layer
   - entitlement karar mantigini calistirir
   - tenant policy, subscriber catalog ve device catalog verilerini orkestre eder

3. Repository / Storage Layer
   - tenant policy verisini saklar
   - policy version history tutar
   - audit eventleri yazar

4. Integration Layer
   - subscriber ve device verisini getirir
   - bugun file-backed, yarin CRM/BSS/HLR/HSS/UDM veya harici catalog adapter olabilir

5. Security Layer
   - admin endpointleri icin OAuth2 bearer token
   - tenant endpointleri icin API key

### 4. Bilesen Haritasi

- App bootstrap: [app/main.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/main.py)
- API routes: [app/api/routes.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/api/routes.py)
- Models: [app/models.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/models.py)
- Security: [app/security.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/security.py)
- Decision service: [app/services/entitlement.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/services/entitlement.py)
- Catalog adapters: [app/services/catalog.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/services/catalog.py)
- Policy store: [app/repositories/policy_store.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/repositories/policy_store.py)
- Tenant data: [data/tenants.json](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/data/tenants.json)
- Subscriber catalog: [data/catalogs/subscribers.json](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/data/catalogs/subscribers.json)
- Device catalog: [data/catalogs/devices.json](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/data/catalogs/devices.json)

### 5. Mantiksal Mimari Diyagrami

```mermaid
flowchart LR
    Client[Operator Client / Device Tester] --> API[FastAPI API Layer]
    Admin[Admin User] --> Auth[OAuth2 Token Endpoint]
    Auth --> API

    API --> Sec[Security Layer]
    Sec --> Ent[Entitlement Service]

    Ent --> Policy[Policy Store]
    Ent --> SubCat[Subscriber Catalog Adapter]
    Ent --> DevCat[Device Catalog Adapter]

    Policy --> TenantData[(Tenant Policy Store)]
    Policy --> History[(Policy History)]
    Policy --> Audit[(Audit Log)]

    SubCat --> SubSrc[(Subscriber Source)]
    DevCat --> DevSrc[(Device Source)]
```

### 6. Sequence Diagram - Entitlement Check

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as API Route
    participant S as Security
    participant E as Entitlement Service
    participant P as Policy Store
    participant SC as Subscriber Catalog
    participant DC as Device Catalog
    participant A as Audit Log

    C->>R: POST /api/v1/entitlement/check
    R->>S: Validate tenant_id + X-API-Key
    S->>P: Load tenant policy
    P-->>S: Tenant + API key
    S-->>R: Authorized
    R->>E: evaluate(payload)
    E->>P: get_tenant(tenant_id)
    P-->>E: Tenant policy
    E->>SC: get_subscriber(tenant_id, subscriber_id)
    SC-->>E: Subscriber profile
    E->>DC: get_device(TAC from IMEI)
    DC-->>E: Device profile
    E->>E: Evaluate esim/volte/vowifi rules
    E->>A: append audit event
    E-->>R: entitlement response
    R-->>C: 200 OK + Apple-style response
```

### 7. Sequence Diagram - Admin Policy Update

```mermaid
sequenceDiagram
    autonumber
    participant U as Admin User
    participant T as Token API
    participant R as Admin Route
    participant S as Security
    participant P as Policy Store
    participant H as Policy History
    participant A as Audit Log

    U->>T: POST /auth/token
    T-->>U: Bearer token
    U->>R: PUT /api/v1/admin/tenants/{tenant_id}
    R->>S: Validate bearer token
    S-->>R: Authorized admin
    R->>P: upsert tenant policy
    P->>H: append version snapshot
    P->>A: append audit event
    P-->>R: updated tenant policy
    R-->>U: 200 OK
```

### 8. Karar Motoru Tasarimi

Bugunku karar mantigi 3 ana kosula dayanir:

- capability tenant icin aktif olmali
- capability subscriber plani/profili icin aktif olmali
- capability cihaz tarafinda desteklenmeli

Reason code ornekleri:

- `entitled`
- `capability_not_enabled_for_tenant`
- `capability_not_allowed_for_subscriber_plan`
- `capability_not_supported_on_device`

Gelecekte su kurallar eklenebilir:

- roaming state
- billing state
- fraud/risk check
- OEM override
- market bazli enablement
- effective date / policy validity
- campaign / feature flag override

### 9. Multi-Tenant Tasarim

Her tenant:

- `tenant_id`
- supported capabilities
- varsayilan device davranisi
- API key
- policy version lineage
- audit trail

uzerinden izole edilir.

Production icin ek tenant izolasyonu onerileri:

- row-level veya schema-level isolation
- tenant bazli secret management
- tenant bazli mTLS
- tenant-specific integration config

### 10. Guvenlik Mimarisi

Bugunku model:

- Admin API: OAuth2 password flow + bearer token
- Tenant API: `X-API-Key`

Mevcut limitasyonlar:

- tokenlar process memory icinde
- API key plain text
- refresh token yok
- mTLS yok
- detayli RBAC yok

Production hedefi:

- external IdP ile OAuth2/OIDC
- hashed API keys
- secret manager
- mTLS
- RBAC
- rate limiting
- tam auditability

### 11. OpenAPI / Endpoint Design Spec

#### 11.1 Endpoint Gruplari

```mermaid
flowchart TB
    A[API Surface]
    A --> B[Auth]
    A --> C[Public]
    A --> D[Tenant APIs]
    A --> E[Admin APIs]
    A --> F[Integration APIs]

    B --> B1[POST /auth/token]
    C --> C1[GET /health]
    C --> C2[GET /api/v1/tenants]
    D --> D1[POST /api/v1/entitlement/check]
    D --> D2[GET /api/v1/tenants/{tenant_id}]
    E --> E1[PUT /api/v1/admin/tenants/{tenant_id}]
    E --> E2[GET /api/v1/admin/tenants/{tenant_id}/policy-history]
    E --> E3[GET /api/v1/admin/audit]
    F --> F1[GET /api/v1/integrations/{tenant_id}/subscribers]
    F --> F2[GET /api/v1/integrations/devices]
```

#### 11.2 Endpoint Ozeti

| Method | Path | Purpose | Auth | Response |
|---|---|---|---|---|
| POST | `/auth/token` | Admin token alir | Username/password | `TokenResponse` |
| GET | `/health` | Sistem saglik kontrolu | None | `HealthResponse` |
| GET | `/api/v1/tenants` | Tenant listesi | None | `TenantSummary[]` |
| GET | `/api/v1/tenants/{tenant_id}` | Tek tenant policy goruntuleme | Bearer token | `TenantPolicyResponse` |
| POST | `/api/v1/entitlement/check` | Entitlement karari | `X-API-Key` | `EntitlementCheckResponse` |
| PUT | `/api/v1/admin/tenants/{tenant_id}` | Tenant olustur/guncelle | Bearer token | `TenantPolicyResponse` |
| GET | `/api/v1/admin/tenants/{tenant_id}/policy-history` | Policy versiyonlari | Bearer token | `PolicyHistoryResponse` |
| GET | `/api/v1/admin/audit` | Audit log | Bearer token | `AuditLogResponse` |
| GET | `/api/v1/integrations/{tenant_id}/subscribers` | Subscriber catalog verisi | `X-API-Key` | `SubscriberRecord[]` |
| GET | `/api/v1/integrations/devices` | Device catalog verisi | Bearer token | `DeviceRecord[]` |

#### 11.3 Entitlement Endpoint Contract

Request:

```json
{
  "tenant_id": "operator-tr",
  "subscriber_id": "sub-1001",
  "msisdn": "905551112233",
  "imei": "356789120000001",
  "capabilities": ["esim", "volte", "vowifi"]
}
```

Response:

```json
{
  "tenant_id": "operator-tr",
  "subscriber_id": "sub-1001",
  "plan": "premium",
  "market": "TR",
  "device_tac": "35678912",
  "device_model": "iPhone Mock 15",
  "policy_version": 1,
  "decisions": [
    {"capability": "esim", "entitled": true, "reason": "entitled"},
    {"capability": "volte", "entitled": true, "reason": "entitled"},
    {"capability": "vowifi", "entitled": true, "reason": "entitled"}
  ],
  "apple_response": {
    "carrier_name": "Operator TR Sandbox",
    "subscriber_identifiers": {
      "subscriberId": "sub-1001",
      "msisdn": "905551112233"
    },
    "services": {
      "esim": true,
      "volte": true,
      "vowifi": true
    }
  }
}
```

### 12. Veritabani Modeli

Production icin ana veritabani olarak PostgreSQL onerilir.

#### 12.1 Onerilen Tablolar

- `tenants`
- `tenant_credentials`
- `tenant_policy_versions`
- `subscribers`
- `subscriber_entitlements`
- `devices`
- `entitlement_requests`
- `entitlement_decisions`
- `audit_events`
- `admin_users`
- `admin_roles`
- `admin_user_roles`

#### 12.2 ER Ozet Diyagrami

```mermaid
erDiagram
    TENANTS ||--o{ TENANT_CREDENTIALS : has
    TENANTS ||--o{ TENANT_POLICY_VERSIONS : versions
    TENANTS ||--o{ SUBSCRIBERS : owns
    SUBSCRIBERS ||--o{ SUBSCRIBER_ENTITLEMENTS : grants
    TENANTS ||--o{ ENTITLEMENT_REQUESTS : receives
    ENTITLEMENT_REQUESTS ||--o{ ENTITLEMENT_DECISIONS : produces
    TENANTS ||--o{ AUDIT_EVENTS : logs
    ADMIN_USERS ||--o{ ADMIN_USER_ROLES : mapped
    ADMIN_ROLES ||--o{ ADMIN_USER_ROLES : contains
```

#### 12.3 Tablo Aciklamalari

`tenants`
- operator kimligi ve tenant metadata'si

`tenant_credentials`
- API key hash, certificate ref, credential lifecycle

`tenant_policy_versions`
- append-only policy snapshot ve version no

`subscribers`
- canonical subscriber profile

`subscriber_entitlements`
- normalize edilmis capability grant kayitlari

`devices`
- device catalog, TAC ve capability bilgileri

`entitlement_requests`
- gelen requestlerin izlenebilir kaydi

`entitlement_decisions`
- her capability icin detayli karar sonucu

`audit_events`
- operasyonel audit trail

`admin_users`, `admin_roles`, `admin_user_roles`
- RBAC yapisi

### 13. Mevcut MVP Persistence Modeli

Bugunku storage:

- `data/tenants.json`
- `data/catalogs/subscribers.json`
- `data/catalogs/devices.json`
- `data/policy_history/*.jsonl`
- `data/audit/audit.log`

Avantajlari:

- hizli kurulum
- anlasilir veri yapisi
- POC ve sandbox icin uygun

Dezavantajlari:

- transaction yok
- concurrency sinirli
- analytics zor
- scale icin yetersiz

### 14. Non-Functional Hedefler

- Sandbox availability: `99.9%+`
- Production target: `99.99%`
- p50 latency: `< 50 ms`
- p95 latency: `< 150 ms`
- p99 latency: `< 300 ms`

### 15. MVP'den Production'a Gecis

1. File store yerine PostgreSQL repository
2. In-memory token yerine JWT veya merkezi session store
3. API key hash + secret manager
4. RBAC
5. Harici catalog connector'lari
6. Request/decision persistence
7. Redis cache
8. mTLS + observability stack

### 16. Sonuc

Su anki yapi, production-grade bir entitlement platformuna donusebilecek dogru seam'leri iceriyor:

- multi-tenant sinirlari
- rule-based decision engine
- policy versioning
- auditability
- guvenlik ayrimi
- integration abstraction

Buyuk yeniden yazim yerine, storage ve security alt katmanlarini production-grade hale getirerek sistem buyutulebilir.

---

## EN - English Architecture Document

### 1. Purpose

This document explains the architecture of the `Multi-tenant Entitlement Server`, including:

- system architecture
- design decisions
- business and technical flows
- OpenAPI/endpoint design
- database model
- migration path from MVP to production

It covers both the current file-based MVP implementation and the recommended production target architecture.

### 2. Product Context

The platform is built for operators and MVNOs to evaluate subscriber and device eligibility for:

- eSIM
- VoLTE
- VoWiFi

Each tenant represents an operator, brand, test lab, or customer deployment.

### 3. High-Level Architecture

The system follows a layered architecture:

1. API Layer
   - exposes REST endpoints
   - validates requests and serializes responses
   - enforces security

2. Service Layer
   - runs the entitlement decision logic
   - orchestrates policy, subscriber, and device lookups

3. Repository / Storage Layer
   - persists tenant policy
   - maintains policy version history
   - writes audit events

4. Integration Layer
   - retrieves subscriber and device information
   - currently file-backed
   - later replaceable with CRM, BSS, HLR/HSS/UDM, or external catalog connectors

5. Security Layer
   - OAuth2 bearer token for admin APIs
   - API key validation for tenant-facing APIs

### 4. Component Map

- App bootstrap: [app/main.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/main.py)
- API routes: [app/api/routes.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/api/routes.py)
- Models: [app/models.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/models.py)
- Security: [app/security.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/security.py)
- Decision service: [app/services/entitlement.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/services/entitlement.py)
- Catalog adapters: [app/services/catalog.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/services/catalog.py)
- Policy store: [app/repositories/policy_store.py](C:/Users/andac/OneDrive/Masaüstü/PYTHON_KODLARIM/ENTITLEMENT_SERVER/app/repositories/policy_store.py)

### 5. Logical Architecture Diagram

```mermaid
flowchart LR
    Client[Operator Client / Device Tester] --> API[FastAPI API Layer]
    Admin[Admin User] --> Auth[OAuth2 Token Endpoint]
    Auth --> API

    API --> Sec[Security Layer]
    Sec --> Ent[Entitlement Service]

    Ent --> Policy[Policy Store]
    Ent --> SubCat[Subscriber Catalog Adapter]
    Ent --> DevCat[Device Catalog Adapter]

    Policy --> TenantData[(Tenant Policy Store)]
    Policy --> History[(Policy History)]
    Policy --> Audit[(Audit Log)]

    SubCat --> SubSrc[(Subscriber Source)]
    DevCat --> DevSrc[(Device Source)]
```

### 6. Sequence Diagram - Entitlement Check

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as API Route
    participant S as Security
    participant E as Entitlement Service
    participant P as Policy Store
    participant SC as Subscriber Catalog
    participant DC as Device Catalog
    participant A as Audit Log

    C->>R: POST /api/v1/entitlement/check
    R->>S: Validate tenant_id + X-API-Key
    S->>P: Load tenant policy
    P-->>S: Tenant + API key
    S-->>R: Authorized
    R->>E: evaluate(payload)
    E->>P: get_tenant(tenant_id)
    P-->>E: Tenant policy
    E->>SC: get_subscriber(tenant_id, subscriber_id)
    SC-->>E: Subscriber profile
    E->>DC: get_device(TAC from IMEI)
    DC-->>E: Device profile
    E->>E: Evaluate esim/volte/vowifi rules
    E->>A: append audit event
    E-->>R: entitlement response
    R-->>C: 200 OK + Apple-style response
```

### 7. Sequence Diagram - Admin Policy Update

```mermaid
sequenceDiagram
    autonumber
    participant U as Admin User
    participant T as Token API
    participant R as Admin Route
    participant S as Security
    participant P as Policy Store
    participant H as Policy History
    participant A as Audit Log

    U->>T: POST /auth/token
    T-->>U: Bearer token
    U->>R: PUT /api/v1/admin/tenants/{tenant_id}
    R->>S: Validate bearer token
    S-->>R: Authorized admin
    R->>P: upsert tenant policy
    P->>H: append version snapshot
    P->>A: append audit event
    P-->>R: updated tenant policy
    R-->>U: 200 OK
```

### 8. Decision Engine Design

The current rule model grants a capability only if all of the following are true:

- the capability is enabled for the tenant
- the capability is enabled for the subscriber plan/profile
- the capability is supported by the device

Current reason codes:

- `entitled`
- `capability_not_enabled_for_tenant`
- `capability_not_allowed_for_subscriber_plan`
- `capability_not_supported_on_device`

Future expansion areas:

- roaming checks
- billing state
- fraud/risk scoring
- OEM overrides
- market-specific enablement
- effective date windows
- campaign or feature-flag overrides

### 9. Multi-Tenant Design

Each tenant owns:

- `tenant_id`
- supported capabilities
- default device behavior
- API key
- policy version lineage
- audit entries

Future production isolation should also include:

- row-level or schema-level isolation
- tenant-specific secret storage
- per-tenant mTLS
- tenant-specific integrations and limits

### 10. Security Architecture

Current model:

- Admin APIs: OAuth2 password flow and bearer token
- Tenant APIs: `X-API-Key`

Current limitations:

- tokens are in process memory
- API keys are stored in plain text
- no refresh token
- no mTLS
- no advanced RBAC

Production target:

- external OAuth2/OIDC provider
- hashed API keys
- secret manager integration
- mTLS
- RBAC
- rate limiting
- tamper-resistant audit trail

### 11. OpenAPI / Endpoint Design Spec

#### 11.1 API Surface Diagram

```mermaid
flowchart TB
    A[API Surface]
    A --> B[Auth]
    A --> C[Public]
    A --> D[Tenant APIs]
    A --> E[Admin APIs]
    A --> F[Integration APIs]

    B --> B1[POST /auth/token]
    C --> C1[GET /health]
    C --> C2[GET /api/v1/tenants]
    D --> D1[POST /api/v1/entitlement/check]
    D --> D2[GET /api/v1/tenants/{tenant_id}]
    E --> E1[PUT /api/v1/admin/tenants/{tenant_id}]
    E --> E2[GET /api/v1/admin/tenants/{tenant_id}/policy-history]
    E --> E3[GET /api/v1/admin/audit]
    F --> F1[GET /api/v1/integrations/{tenant_id}/subscribers]
    F --> F2[GET /api/v1/integrations/devices]
```

#### 11.2 Endpoint Summary

| Method | Path | Purpose | Auth | Response |
|---|---|---|---|---|
| POST | `/auth/token` | Issues admin token | Username/password | `TokenResponse` |
| GET | `/health` | Health check | None | `HealthResponse` |
| GET | `/api/v1/tenants` | Lists tenants | None | `TenantSummary[]` |
| GET | `/api/v1/tenants/{tenant_id}` | Reads tenant policy | Bearer token | `TenantPolicyResponse` |
| POST | `/api/v1/entitlement/check` | Evaluates entitlement | `X-API-Key` | `EntitlementCheckResponse` |
| PUT | `/api/v1/admin/tenants/{tenant_id}` | Creates or updates tenant policy | Bearer token | `TenantPolicyResponse` |
| GET | `/api/v1/admin/tenants/{tenant_id}/policy-history` | Lists policy versions | Bearer token | `PolicyHistoryResponse` |
| GET | `/api/v1/admin/audit` | Returns audit events | Bearer token | `AuditLogResponse` |
| GET | `/api/v1/integrations/{tenant_id}/subscribers` | Returns subscriber catalog data | `X-API-Key` | `SubscriberRecord[]` |
| GET | `/api/v1/integrations/devices` | Returns device catalog data | Bearer token | `DeviceRecord[]` |

#### 11.3 Entitlement Contract Example

Request:

```json
{
  "tenant_id": "operator-tr",
  "subscriber_id": "sub-1001",
  "msisdn": "905551112233",
  "imei": "356789120000001",
  "capabilities": ["esim", "volte", "vowifi"]
}
```

Response:

```json
{
  "tenant_id": "operator-tr",
  "subscriber_id": "sub-1001",
  "plan": "premium",
  "market": "TR",
  "device_tac": "35678912",
  "device_model": "iPhone Mock 15",
  "policy_version": 1,
  "decisions": [
    {"capability": "esim", "entitled": true, "reason": "entitled"},
    {"capability": "volte", "entitled": true, "reason": "entitled"},
    {"capability": "vowifi", "entitled": true, "reason": "entitled"}
  ],
  "apple_response": {
    "carrier_name": "Operator TR Sandbox",
    "subscriber_identifiers": {
      "subscriberId": "sub-1001",
      "msisdn": "905551112233"
    },
    "services": {
      "esim": true,
      "volte": true,
      "vowifi": true
    }
  }
}
```

### 12. Database Model

PostgreSQL is the recommended production datastore.

Recommended tables:

- `tenants`
- `tenant_credentials`
- `tenant_policy_versions`
- `subscribers`
- `subscriber_entitlements`
- `devices`
- `entitlement_requests`
- `entitlement_decisions`
- `audit_events`
- `admin_users`
- `admin_roles`
- `admin_user_roles`

### 13. ER Diagram

```mermaid
erDiagram
    TENANTS ||--o{ TENANT_CREDENTIALS : has
    TENANTS ||--o{ TENANT_POLICY_VERSIONS : versions
    TENANTS ||--o{ SUBSCRIBERS : owns
    SUBSCRIBERS ||--o{ SUBSCRIBER_ENTITLEMENTS : grants
    TENANTS ||--o{ ENTITLEMENT_REQUESTS : receives
    ENTITLEMENT_REQUESTS ||--o{ ENTITLEMENT_DECISIONS : produces
    TENANTS ||--o{ AUDIT_EVENTS : logs
    ADMIN_USERS ||--o{ ADMIN_USER_ROLES : mapped
    ADMIN_ROLES ||--o{ ADMIN_USER_ROLES : contains
```

### 14. Current MVP Persistence

Current storage layout:

- `data/tenants.json`
- `data/catalogs/subscribers.json`
- `data/catalogs/devices.json`
- `data/policy_history/*.jsonl`
- `data/audit/audit.log`

Strengths:

- simple
- readable
- fast to bootstrap
- good for lab and sandbox usage

Weaknesses:

- no transactions
- limited concurrency
- hard to query analytically
- not ideal for scale

### 15. Non-Functional Targets

- Sandbox availability: `99.9%+`
- Production target: `99.99%`
- p50 latency: `< 50 ms`
- p95 latency: `< 150 ms`
- p99 latency: `< 300 ms`

### 16. Migration Path

1. Replace file-based persistence with PostgreSQL-backed repositories
2. Replace in-memory admin tokens with JWT or centralized session store
3. Hash API keys and move secrets to a secret manager
4. Add RBAC
5. Replace file-backed catalogs with external connectors
6. Persist requests and decisions in the database
7. Add Redis caching
8. Add mTLS and full observability

### 17. Conclusion

The current platform already includes the right architectural seams for a product-grade entitlement system:

- multi-tenant boundaries
- rule-based evaluation
- policy versioning
- auditability
- security separation
- integration abstraction

The next step is not a rewrite. It is an infrastructure upgrade of the storage, security, and integration layers while preserving the current service boundaries.
