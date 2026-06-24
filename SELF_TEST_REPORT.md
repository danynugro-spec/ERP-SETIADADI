# SELF TEST REPORT — v2.1.1 Financial Engine Stable

**Tanggal:** 2026-06-23

## Hasil: ✅ 22/22 PASS

| # | Test | Status |
|---|---|---|
| 1 | APP_VERSION 2.1.1 | ✅ |
| 2 | Codename Financial Engine Stable | ✅ |
| 3 | getSaldoSupplier() defined | ✅ |
| 4 | getSaldoUMSupplier() defined | ✅ |
| 5 | getSaldoPelanggan() defined | ✅ |
| 6 | getSaldoUMPelanggan() defined | ✅ |
| 7 | Sprint 16.1 migration flag | ✅ |
| 8 | Migration creates UMDipakai | ✅ |
| 9 | Migration key _migratedDP | ✅ |
| 10 | TotalBayar excludes DP Pembelian | ✅ |
| 11 | TotalBayar uses UMDipakai | ✅ |
| 12 | savePembelian DP creates UMDipakai | ✅ |
| 13 | postPembelianDP uses akun 1401 | ✅ |
| 14 | postPembelianDP debit hutang dp | ✅ |
| 15 | kartu supplier shows saldoUM | ✅ |
| 16 | kartu supplier saldoUMAkhir returned | ✅ |
| 17 | totUMDipakai computed | ✅ |
| 18 | calculateOutstandingDebt is SSOT | ✅ |
| 19 | getHutangBersihSupplier delegates | ✅ |
| 20 | postBayarHutang Dr Hutang | ✅ |
| 21 | No eval() calls | ✅ |
| 22 | No innerHTML+= | ✅ |

## Stress Test (500 TX)
| Supplier | Hutang Konsisten | UM Konsisten |
|---|---|---|
| Petani A | ✅ 0 selisih | ✅ 0 selisih |
| KUD Makmur | ✅ 0 selisih | ✅ 0 selisih |
| Supplier C | ✅ 0 selisih | ✅ 0 selisih |

**Saldo Formula Verified:**
- Hutang = Σ(Pembelian) - Σ(UangMukaDipakai) - Σ(Pelunasan) ✅
- UM     = Σ(DPPembelian) - Σ(UangMukaDipakai) ✅
