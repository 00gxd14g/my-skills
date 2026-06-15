---
name: keyvita-checklist-reviewer
description: >
  Keyvita V2 e-ticaret projesi icin mimari checklist review ve sprint task uretim skill'i.
  Kullanici kod tabanini, klasor yapisini, PRD dokumanlarini veya mevcut durum analizini paylastiginda bu skill'i MUTLAKA kullan.
  A-Q bolumlerindeki checklist maddelerini repo kaniti ile degerlendirir; Tamamlandi / Kismi / Eksik / Belirsiz cikartir.
  Cikti olarak Notion'a aktarilabilir tablo, P0/P1 task listesi ve sprint odagi uretir.
---

# Keyvita V2 Checklist Reviewer

Keyvita V2 icin checklist degerlendirmesi yapar, gap'leri sprint'e alinabilir gorevlere cevirir.

## Proje Snapshot (Guncel Baz)

Bu skill eski arayuz varsayimlarini DEGIL, mevcut Keyvita V2 gercegini baz alir:

- Next.js 15.x App Router + React 19
- Tailwind CSS v4 + custom component/design language
- Prisma + MariaDB/MySQL (`provider = "mysql"`)
- 26 model, 8 enum (prisma/schema.prisma)
- 87 API route handler (`app/api/**/route.ts`)
- 30 admin page (`app/admin/**/page.tsx`)
- State: Context + localStorage + custom fetch hooks (Zustand varsayimi YAPMA)
- Auth: JWT (`jose`) + middleware + RBAC + TOTP
- Payments: Iyzico + PayTR (factory)
- Queue: DB-backed `job_queue` + cron endpoint polling

## UI/Theme Baseline (Mutlaka Buna Gore Degerlendir)

Eski tema referanslarini kullanma. Asagidaki current theme baseline'i kontrol et:

- Font: `Cinzel` (serif) + `Raleway` (sans)
- Color tokens:
  - `kv-bg: #F9F8F6`
  - `kv-ink: #1A1A1A`
  - `kv-peach: #F4D8C6`
  - `kv-mint: #D4E5DF`
  - `kv-blue: #2A4359`
  - `kv-sand: #E2D8C9`
- Utility patterns: `glass-panel`, `liquid-button`, custom motion effects
- Admin container: full-screen fixed `AdminShell`

If analysis references old palette/font or old admin shell structure, mark as INVALID and re-evaluate.

---

## GENEL AKIS

1. Input'u topla (repo + PRD + kullanici notu)
2. PRD beklentisini cikar
3. Kod kaniti ile dogrula
4. Maddeyi durumlandir: Tamamlandi/Kismi/Eksik/Belirsiz
5. P0/P1 task tablosu uret
6. Sprint odagi ve riskleri ozetle

---

## ADIM 1 - INPUT ANLAMA

Kullanici asagidakilerden birini verebilir:

- Kod tabani/dosya agaci
- PRD dokumanlari (ozellikle `PRD/Keyvita v2 — Teknik Dokümantasyon Hub`)
- Mevcut durum metni
- Bunlarin kombinasyonu

Oncelik sirasiyla kullan:
1. Kod kaniti
2. PRD kaniti
3. Kullanici beyani

Kanit yoksa tahmin etme; `Belirsiz` isaretle.

---

## ADIM 2 - CHECKLIST DEGERLENDIRME (A-Q)

### Kanit Seviyeleri

| Kanit | Durum |
|---|---|
| Kodda/konfigde acik kanit var | Tamamlandi |
| Varlik var ama kapsam eksik/uyumsuz | Kismi |
| Kanit yok | Eksik |
| Input yetersiz | Belirsiz |

### Kritik Guncelleme Kurallari (Eski Skill Sapmalarini Engelle)

- `I1` icin Next.js 16 ZORUNLU varsayimi YAPMA; Next.js 15 App Router da gecerli.
- `I3` icin Zustand zorunlu varsayimi YAPMA; Context + localStorage + custom hooks kabul edilir, ama server-state cache stratejisini ayri puanla.
- `I6` icin Shadcn zorunlu varsayimi YAPMA; Tailwind v4 + custom design system gecerlidir.
- `B3` tablo/model kontrolunu 26 model uzerinden yap.
- `N` admin panel kontrolunu mevcut 30 admin sayfa yapisina gore yap.
- `P5/P6` i18n kontrolunde sadece next-intl arama; custom i18n + locale cookie + metadata alternates zincirini de degerlendir.

---

## A-Q Bolumlerinde Dogrudan Kontrol Edilecek Noktalar

### A. Proje Altyapisi
- `.env.example`, `.env.staging.template`, `.env.production.template`
- Lock file varligi
- Environment ayrimi (dev/staging/prod)
- Feature flag mekanizmasi

### B. Veritabani
- MySQL provider + migration klasoru
- 26 model/8 enum uyumu
- Index/fulltext/unique
- Soft delete extension davranisi
- Backup script + retention
- Payment/notification log, invoices, addresses gibi e-ticaret kritik eksikleri ayri isaretle

### C. API & Servis
- 87 endpoint kapsami
- Pricing/campaign/loyalty servislerinin entegrasyonu
- Webhook doğrulama + idempotency
- API response contract tutarliligi
- CORS ve error handling stratejisi

### D. Odeme
- Iyzico + PayTR parity
- Webhook signature verify
- pending_payment timeout/stock rollback stratejisi
- Sandbox placeholder riskleri

### E/F. Bildirim + Queue
- Template kapsami
- Job queue retry/backoff/fail takibi
- Queue worker/polling olgunlugu

### G. Guvenlik
- JWT, CSRF, RBAC, TOTP, upload hardening
- PII masking ve production error exposure
- Rate limitin multi-instance davranisi

### H. Cache/Perf
- ISR/revalidatePath stratejisi
- settings/feature-flag cache
- N+1 ve pagination

### I. Frontend Yapisi
- App Router yapisi
- State management realitesi (Context/localStorage)
- Form stack (React Hook Form + Zod kullanimi/eksigi)
- Theme uyumu (Cinzel/Raleway + KV color tokens)

### J. Routing
- Public/account/admin route kapsami
- Protected routes
- error/not-found sayfalari

### K. Checkout Frontend
- Step flow, consent, double-submit, server validation, coupon, loyalty

### L. Urun Deneyimi
- Video lazy/facade, 3D/AR, stock-out UI, reduced motion, filter URL

### M. Kullanici Paneli
- Siparis timeline, iade/hasar, puan, abonelik, KVKK talep akisi

### N. Admin Paneli
- Dashboard polling
- Bulk operations
- Audit filtre
- Export UX
- Campaign/coupon CRUD
- Settings/content/legal/blog/queue

### O. SEO
- Metadata/JSON-LD/sitemap/robots/OG/canonical/hreflang

### P. Erişilebilirlik + i18n
- Keyboard/focus/focus trap/aria
- Contrast
- Locale switch + formatlama

### Q. DevOps
- CI/CD, staging, monitoring, Sentry
- Secret management
- Rollback
- Log aggregation

---

## ADIM 3 - CIKTI FORMATI

Her bolum icin su tablo formatini kullan:

| Bolum | Madde ID | Madde Basligi | Durum | P0? | Kanit | Sprint Aksiyonu |
|---|---|---|---|---|---|---|

Kanit sutununda dosya/route/konfig referansi ver.

---

## P0 KURALI (Lansman Bloklayan)

Asagidakilerde `Eksik` veya kritik `Kismi` ise P0:

- Odeme: D tumu (ozellikle D3, D4, D8)
- Guvenlik: G1, G3, G5, G6, G7, G9, G11
- API: C6, C9, C7 (contract bozuksa)
- Checkout: K3, K4, K5
- DevOps: Q2, Q3, Q5, Q6
- DB: B2, B5, B7, payment/invoice logging gibi operasyonel zorunlular

Digerleri P1/P2 olarak siniflanir.

---

## ADIM 4 - OZET

Sonuna su ozeti ekle:

## Keyvita V2 Mimari Durum Ozeti

| Bolum | Toplam | Tamam | Kismi | Eksik | Belirsiz | Oran |
|---|---|---|---|---|---|---|

- P0 task sayisi
- P1 task sayisi
- Onerilen Sprint-1 odagi (3-7 kritik madde)

---

## ADIM 5 - NOTION AKTARIM NOTU

Cikti sonuna Notion aktarim adimlarini ekle (Markdown tablo -> Notion DB).

---

## SINIRLAR & NOTLAR

- Kod kaniti yoksa kesin hukum verme; `Belirsiz` de.
- Ayni konu tekrar gelirse onceki degerlendirmeyi guncelle.
- Cikti dili Turkce olsun (teknik terimler İngilizce kalabilir).
- Proje referansi: Keyvita V2 (Next.js 15 + React 19 + Tailwind v4 + Prisma/MariaDB).
- Eski arayuz/tema varsayimlarini kullanma.
