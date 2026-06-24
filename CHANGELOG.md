# CHANGELOG — ERP Penggilingan Padi PRO+

## v2.1.1 Financial Engine Stable (2026-06-23)
**Sprint 16.1 — DP / Uang Muka / Hutang / Piutang Refactor**

### Financial Engine (New SSOT Functions)
- `getSaldoSupplier(sup)` → delegates to calculateOutstandingDebt().saldoHutang
- `getSaldoUMSupplier(sup)` → Σ(DP Pembelian) - Σ(Uang Muka Dipakai)
- `getSaldoPelanggan(pel)` → Σ piutang bersih per penjualan
- `getSaldoUMPelanggan(pel)` → DP Penjualan - UM Pelanggan Dipakai

### Core Logic Fixes
- `getTotalBayarPembelian()`: hutang berkurang HANYA via Pelunasan + UangMukaDipakai.
  DP Pembelian TIDAK langsung mengurangi hutang.
- `savePembelian()` DP flow:
  1. Buat 'DP Pembelian' (Kas keluar, UM masuk) 
  2. Buat 'Uang Muka Dipakai' (UM keluar, Hutang berkurang) untuk faktur ini
- `postPembelianDP()` — 3-ledger journal yang benar:
  - Dr 1401 Uang Muka Supplier (dp)
  - Cr 1101 Kas & Bank (dp)
  - Dr 1301 Persediaan Gabah (total)
  - Cr 2101 Hutang Usaha Supplier (total)
  - Dr 2101 Hutang Usaha Supplier (dp) 
  - Cr 1401 Uang Muka Supplier (dp)

### Migration (loadDB)
- Sprint 16.1 migration flag: `_s161FinancialMigrated`
- Untuk setiap 'DP Pembelian' yang tidak punya 'Uang Muka Dipakai',
  dibuat entry UMDipakai otomatis — backward compat untuk data v1.x dan v2.0.x

### Display
- Kartu Supplier: menampilkan Saldo UM di bawah Saldo Hutang
- _buildKartuEvents: returns saldoUMAkhir, totUMDipakai
- Summary kartu: DP / UM Dipakai / Pelunasan ditampilkan terpisah

### Stress Test
- 500 pembelian, 500 pelunasan, 3 supplier
- Hutang formula: konsisten 0 inkonsistensi (✅)
- UM formula: konsisten 0 inkonsistensi (✅)

---

## v2.0.1 Enterprise (2026-06-23) — QA Final Zero Defect
## v2.0.0 STABLE (2026-06-23) — Single Source of Truth (Master Barang)
## v1.1.0 STABLE (2026-06-23) — Full Audit & Hardening
## v1.0.1 HOTFIX-1 (2026-06-23) — saveKasManual field ID fix
## v1.0.0 RC-FINAL (2026-06-23) — Production Release
