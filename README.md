# ERP Penggilingan Padi PRO+ v2.1.1
## CV. SETIA DADI — Financial Engine Stable

### Cara Menjalankan
Ekstrak ZIP → buka `index.html` di Chrome/Edge. 100% offline, tanpa server.

### Yang Baru di v2.1.1
**Financial Engine Refactor (Sprint 16.1):**
- `getSaldoSupplier()` — saldo hutang supplier terpusat
- `getSaldoUMSupplier()` — saldo uang muka / DP tersedia
- DP sekarang mengalir: Kas → Uang Muka → Uang Muka Dipakai → Hutang berkurang
- Kartu Supplier menampilkan Saldo Hutang + Saldo UM secara terpisah
- Jurnal DP yang benar (Dr Uang Muka Supplier, Cr Kas)
- Auto-migration untuk data lama

### Akun Default
| Role | Username | Password |
|---|---|---|
| OWNER | `owner` | `owner123` |
| ADMIN | `admin` | `admin123` |
| KASIR | `kasir` | `kasir123` |
