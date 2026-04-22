# Mimari Tasarım Dokümanı

Bu belge, depodaki teknik mimariyi, kullanılan teknolojileri, bileşen sınırlarını ve veritabanı yapısını açıklar. Bilinçli olarak ürünün iş hedefi veya operasyonel amacı tarif edilmemiştir; odak yalnızca sistem tasarımıdır.

## 1. Kapsam

Repo, tek sayfa web arayüzü ile erişilen, REST API üzerinden çalışan, ilişkisel veritabanı destekli bir monolit yapıya sahiptir. Sistem üç ana katmanda ele alınabilir:

- Sunum katmanı: React tabanlı frontend
- Uygulama katmanı: FastAPI tabanlı backend
- Veri katmanı: SQLite veya PostgreSQL

## 2. Kullanılan Teknolojiler

### Frontend

- React
- Vite
- Chart.js
- react-chartjs-2
- Nginx
- Vitest
- Testing Library

### Backend

- Python 3.12
- FastAPI
- Uvicorn
- SQLAlchemy 2.x
- Pydantic 2.x
- pandas
- openpyxl
- python-multipart

### Veritabanı ve Altyapı

- SQLite
- PostgreSQL 16
- Docker
- Docker Compose
- Nginx reverse proxy

## 3. Üst Seviye Mimari

```mermaid
flowchart LR
    U[Kullanıcı Tarayıcısı]
    F[React SPA<br/>Vite build + Nginx]
    B[FastAPI Uygulaması<br/>app.main]
    E[Hesaplama Motoru<br/>app.payroll]
    D[(SQLite / PostgreSQL)]

    U --> F
    F -->|REST / JSON| B
    B --> E
    B -->|ORM / SQL| D
```

### Mimari karakteristikler

- Uygulama, servis ayrıştırmasına gitmeyen tek backend servisi yaklaşımını kullanır.
- Frontend, büyük ölçüde tek bir ana React ağacı içinde çalışır.
- Backend tarafında HTTP endpoint, doğrulama, iş kuralları ve veri erişimi aynı uygulama içinde bulunur.
- Hesaplama mantığı kısmen `app.payroll` içinde ayrıştırılmıştır; bu, kod tabanındaki en belirgin domain modülüdür.

## 4. Kod Organizasyonu

### Backend klasör yapısı

- `backend/app/main.py`: FastAPI uygulaması, endpoint tanımları, iş akışları, şema kurulum/migrasyon benzeri başlangıç işleri
- `backend/app/models.py`: SQLAlchemy ORM modelleri
- `backend/app/schemas.py`: Pydantic request/response modelleri
- `backend/app/payroll.py`: parametrik hesaplama motoru
- `backend/app/database.py`: engine, session ve varsayılan DB çözümleme mantığı
- `backend/tests/`: API ve hesaplama davranışı için testler

### Frontend klasör yapısı

- `frontend/src/main.jsx`: ana uygulama, ekranlar, form akışları, chart kullanımı
- `frontend/src/api.js`: backend REST istemcisi
- `frontend/src/styles.css`: stil katmanı
- `frontend/src/main.test.jsx`: UI davranış testleri

## 5. Katmanlar ve Sorumluluklar

### 5.1 Frontend katmanı

Frontend tek sayfa uygulama olarak derlenir ve Nginx üzerinden statik olarak servis edilir.

Başlıca sorumluluklar:

- Listeleme, form gönderimi ve detay ekranları
- Dashboard metriklerinin gösterimi
- Grafik üretimi
- CSV içe/dışa aktarma linklerinin tetiklenmesi
- Dönem bazlı veri düzenleme akışları
- PDF/print odaklı bordro görünümü

Notlar:

- API kök adresi ortam değişkeni yoksa otomatik belirlenir.
- Lokal geliştirmede backend doğrudan `http://127.0.0.1:8000` üzerinden çağrılır.
- Dağıtım senaryosunda frontend, `/api` yolunu reverse proxy üzerinden backend'e iletir.

### 5.2 Backend katmanı

Backend, HTTP endpoint katmanı ile iş mantığını aynı uygulama içinde barındırır.

Başlıca sorumluluklar:

- CRUD işlemleri
- Bordro hesaplama akışı
- Dönemsel profil verilerinin yönetimi
- Dashboard özet üretimi
- CSV import/export
- Dosya yükleme
- Kural ve validasyon kontrolleri
- Başlangıçta tablo oluşturma ve varsayılan parametre seed işlemleri

### 5.3 Veri katmanı

Veri erişimi SQLAlchemy ORM ile yapılır.

- Geliştirme varsayılanı: SQLite
- Container tabanlı çalışma: PostgreSQL
- İlişkiler ağırlıklı olarak `Employee` merkezlidir.
- Çoğu alt kayıt için `ondelete="CASCADE"` kullanılmıştır.

## 6. Runtime ve Deployment Topolojisi

### 6.1 Docker Compose topolojisi

```mermaid
flowchart LR
    Browser[Browser]
    FE[frontend container<br/>Nginx + static assets]
    BE[backend container<br/>Uvicorn + FastAPI]
    DB[(PostgreSQL 16)]

    Browser --> FE
    FE -->|/api| BE
    BE --> DB
```

Servisler:

- `db`: PostgreSQL 16 Alpine
- `backend`: Python tabanlı API container
- `frontend`: multi-stage build ile üretilmiş Nginx container

### 6.2 Lokal çalışma davranışı

Backend, `DATABASE_URL` tanımlı değilse Windows/OneDrive I/O problemlerini azaltmak için geçici dizin altında SQLite dosyası üretir. Bu, repo içindeki `dev.db` dosyasından bağımsız güvenli bir varsayılan sağlar.

## 7. API ve Veri Akışları

### 7.1 Temel API alanları

- `GET /health`
- `GET/POST/PATCH/DELETE /employees`
- `POST /employees/{id}/raise`
- `GET/POST /payrolls`
- `GET /payroll/preview`
- `GET /payroll-rules/{year}`
- `GET/PUT /employees/{id}/payroll-profile`
- `GET /employees/{id}/payroll-profile-template`
- `POST /employees/{id}/payroll-profile-import`
- `GET/POST /leaves`
- `GET /employees/{id}/leave-balance`
- `GET/POST /bonuses`
- `GET/POST /advances`
- `GET/POST /expenses`
- `GET /dashboard`
- `POST /employees/import`
- `GET /employees/export`

### 7.2 Tipik işlem akışı

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as FastAPI
    participant ENG as Payroll Engine
    participant DB as Database

    UI->>API: Bordro oluşturma isteği
    API->>DB: Personel, profil ve dönemsel kayıtları oku
    API->>DB: Kural tablolarını oku
    API->>ENG: Hesaplama parametrelerini gönder
    ENG-->>API: Hesaplama sonucu
    API->>DB: Bordro snapshot kaydı oluştur
    API-->>UI: JSON response
```

### 7.3 Mimari gözlemler

- Bordro oluşturma sırasında geçmiş dönem matrahı okunur ve yeni snapshot üretilir.
- Aynı dönem için çoklu revizyon desteklenir.
- Dashboard, mevcut bordro yoksa preview hesaplama fallback'i kullanır.
- Bazı validasyonlar hem veri doğrulama hem de iş kuralı seviyesinde yapılır.

## 8. Veritabanı Tasarımı

Sistem, `Employee` merkezli ilişkisel bir model kullanır. Dönemsel, onaylı, hesaplanmış ve parametre bazlı veriler ayrı tablolara bölünmüştür.

### 8.1 Ana ER diyagramı

```mermaid
erDiagram
    EMPLOYEES ||--o{ PAYROLLS : has
    EMPLOYEES ||--o{ LEAVES : has
    EMPLOYEES ||--o{ BONUSES : has
    EMPLOYEES ||--o{ ADVANCES : has
    EMPLOYEES ||--o{ EXPENSES : has
    EMPLOYEES ||--o{ PAYROLL_PROFILES : has

    EMPLOYEES {
        int id PK
        string name
        string national_id
        string position
        date birth_date
        float salary
        string salary_type
        date hire_date
    }

    PAYROLLS {
        int id PK
        int employee_id FK
        int period_year
        int period_month
        int revision_no
        float gross_salary
        float overtime_hours
        float overtime_rate
        float overtime_pay
        float social_aid
        float meal_allowance
        float fringe_benefits
        float missing_days
        float missing_day_deduction
        float bes_deduction
        float incentive_discount
        float bonus_total
        float advance_deduction
        float expense_reimbursement
        float final_payment
        float net_salary
        float tax
        float sgk
        float unemployment
        float stamp_tax
        float income_tax_base
        float cumulative_tax_base
        float employer_sgk
        float employer_unemployment
        float total_employer_cost
    }

    LEAVES {
        int id PK
        int employee_id FK
        string leave_type
        date start_date
        date end_date
        float days
        string status
        bool paid
        bool requires_document
        string document_ref
        string notes
        string approved_by
        date approved_at
    }

    BONUSES {
        int id PK
        int employee_id FK
        string bonus_type
        float amount
        string description
        int payroll_period_year
        int payroll_period_month
        bool taxable
        string status
        string approved_by
        date approved_at
    }

    ADVANCES {
        int id PK
        int employee_id FK
        date request_date
        float amount
        int installment_count
        int deduction_start_year
        int deduction_start_month
        string status
        string notes
        string approved_by
        date approved_at
    }

    EXPENSES {
        int id PK
        int employee_id FK
        string category
        float amount
        date expense_date
        string description
        string document_number
        bool tax_deductible
        string status
        string approved_by
        date approved_at
    }

    PAYROLL_PROFILES {
        int id PK
        int employee_id FK
        int period_year
        int period_month
        float overtime_hours
        float overtime_rate
        float social_aid
        float meal_allowance
        float fringe_benefits
        float missing_days
        float bes_deduction
        float incentive_discount
    }
```

### 8.2 Parametre tabloları

```mermaid
erDiagram
    TAX_BRACKETS {
        int id PK
        int year
        int bracket_order
        float upper_limit
        float rate
    }

    SGK_LIMITS {
        int id PK
        int year
        float min_base
        float max_base
        float employee_rate
        float unemployment_employee_rate
        float employer_rate
        float unemployment_employer_rate
    }

    MINIMUM_WAGE {
        int id PK
        int year
        float monthly_gross
        float stamp_tax_rate
    }
```

### 8.3 Veri modelleme yaklaşımı

- `payrolls` tablosu hesap sonucu snapshot olarak davranır.
- `payroll_profiles` dönem öncesi veya dönemsel giriş verilerini saklar.
- `tax_brackets`, `sgk_limits` ve `minimum_wage` tabloları parametrik kurallar için kullanılır.
- İzin, avans, masraf ve bonus kayıtları bordro üretiminde türetilmiş alanlara etki eder.
- `revision_no`, aynı çalışan ve aynı dönem için versiyonlama sağlar.

## 9. Hesaplama Motoru Tasarımı

`backend/app/payroll.py`, uygulama içinde ayrı bir hesaplama modülü gibi çalışır.

Başlıca özellikler:

- Brüt ve net ücret senaryolarını destekler
- Vergi dilimlerini parametrik olarak kullanır
- SGK alt/üst sınır mantığını uygular
- İşveren maliyetini ayrı hesaplar
- Netten brüte dönüş için iteratif çözüm kullanır
- Teşvik indirimi ve BES gibi ek kalemleri destekler

Bu modül, backend'in geri kalanından daha kolay test edilebilir ve kısmen domain-engine şeklinde ayrışmıştır.

## 10. Şema Yönetimi ve Başlatma Stratejisi

Klasik migration aracı kullanılmamaktadır. Bunun yerine uygulama açılışında:

- `Base.metadata.create_all(...)` ile tablolar oluşturulur
- `inspect(engine)` ile mevcut kolonlar kontrol edilir
- Eksik kolonlar için `ALTER TABLE` çalıştırılır
- Parametre tabloları için seed işlemi yapılır

Bu yaklaşım erken aşama hızlı iterasyon için pratiktir; ancak ileri aşamada Alembic benzeri migration yönetimine geçilmesi önerilir.

## 11. Test Mimarisi

### Backend testleri

- `pytest`
- API endpoint davranış testleri
- Bordro hesaplama senaryoları
- CSV import/export testleri
- dönem/revizyon ve leave-rule senaryoları

### Frontend testleri

- `vitest`
- `@testing-library/react`
- API mock'lanarak UI etkileşim testleri
- chart bileşenleri stub ile izole edilir

## 12. Güçlü Yanlar ve Teknik Riskler

### Güçlü yanlar

- Basit ve anlaşılır monolit yapı
- Parametrik bordro kural tabloları
- Snapshot mantığı sayesinde geçmiş dönem kayıtlarının korunması
- Frontend, backend ve DB arasında net ayrım
- CSV tabanlı veri alışverişinin desteklenmesi

### Teknik riskler

- `main.py` içinde endpoint, validasyon ve orkestrasyon yoğun şekilde toplanmış
- Frontend tek büyük dosya etrafında büyüyor; bileşen ayrıştırması sınırlı
- Migration yaklaşımı uygulama başlangıcına gömülü
- Yetkilendirme, kimlik doğrulama ve audit katmanları görünür değil
- İş kurallarının bir bölümü backend ile frontend arasında tekrar edilmiş

## 13. Özet

Mevcut yapı, container ile dağıtılabilen, frontend-backend-database ayrımı net olan, ilişkisel veri modeli kullanan, REST tabanlı bir web uygulaması monolitidir. Sistem içinde en belirgin teknik eksenler şunlardır:

- React SPA sunum katmanı
- FastAPI tabanlı uygulama ve orkestrasyon katmanı
- SQLAlchemy ORM veri erişimi
- Parametrik hesaplama motoru
- SQLite/PostgreSQL destekli ilişkisel veri modeli

Bu belge, sistemin teknik haritasını ortaya koyar; iş bağlamı ve ürün amacı bu kapsamın dışında bırakılmıştır.
