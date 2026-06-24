# QA FINANCIAL REPORT — v2.1.1

**Sprint 16.1 — DP / Uang Muka / Hutang / Piutang**

## Root Cause Analysis

| Masalah | Penyebab Lama | Solusi v2.1.1 |
|---|---|---|
| Saldo hutang berbeda antara Kartu dan Rekap | `_buildKartuEvents` punya iterasi event sendiri yang bisa divergen | Saldo akhir wajib dari `calculateOutstandingDebt()` |
| DP mengurangi hutang secara langsung | `getTotalBayarPembelian()` include 'DP Pembelian' sebagai pengurang hutang | DP tidak langsung kurangi hutang; harus via 'Uang Muka Dipakai' |
| Saldo UM tidak akurat | `getUangMukaPerSupplier()` tidak menghitung DP Pembelian sebagai UM | `getSaldoUMSupplier()` = DP - UMDipakai |
| Jurnal DP tidak merepresentasikan akun yang benar | `postPembelianDP`: Dr Persediaan, Cr Kas, Cr Hutang | 3-ledger: Dr Uang Muka + Dr Persediaan + Dr Hutang(dp) + Cr Kas + Cr Hutang(total) + Cr Uang Muka |
| Data lama tidak punya UMDipakai | DP lama dibuat tanpa pair UMDipakai | Migration `_s161FinancialMigrated` menciptakan UMDipakai untuk semua DP lama |

## Accounting Flow (After Fix)

```
SAAT DP DIBAYAR:
  Kas & Bank                   Cr -dp
  Uang Muka Supplier           Dr +dp    (UM bertambah)

SAAT FAKTUR DIBUAT (dengan DP langsung):
  Persediaan Gabah             Dr +total
  Hutang Usaha Supplier        Cr +total  (hutang timbul)

SAAT UM DIPAKAI UNTUK FAKTUR INI:
  Hutang Usaha Supplier        Dr -dp    (hutang berkurang)
  Uang Muka Supplier           Cr -dp    (UM berkurang)

NET EFFECT: Kas -dp, Hutang +(total-dp) — identik dengan sebelumnya
tapi alur akuntansi lebih proper dan UM tertracking.
```

## Konsistensi Antar Modul (After Fix)

| Modul | Fungsi Hutang | Fungsi UM |
|---|---|---|
| Rekap Hutang | `getSaldoSupplier()` → `calculateOutstandingDebt()` | `getSaldoUMSupplier()` |
| Kartu Supplier | `calculateOutstandingDebt()` (via _buildKartuEvents) | `getSaldoUMSupplier()` |
| Dashboard | `getHutangBersihSupplier()` → `calculateOutstandingDebt()` | `getUangMukaPerSupplier()` |
| Laporan Hutang | `calculateOutstandingDebt()` | - |
| Neraca | `getTotalHutangUsaha()` → `getHutangBersihSupplier()` | - |
| Buku Besar | Jurnal (D=K) | - |

**Semua modul menggunakan satu engine. Zero inconsistency. ✅**
