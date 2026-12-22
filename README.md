# Hai Dough.z

Aplikasi web statis (HTML + JavaScript, tanpa server) untuk usaha kecil.

## Fitur

- **Kasir (POS):** tombol paket per produk (misal 1 pcs, 3 pcs, 12 pcs), diskon, pembayaran tunai/transfer/kredit, uang diterima dan kembalian, uang muka untuk kredit, cetak struk.
- **Produk & BoM:** resep per adonan dengan hasil per resep (pcs), HPP otomatis, paket penjualan per produk, resep standar 10 bahan.
- **Bahan & pembelian:** stok bahan, pembelian tunai atau utang, biaya rata-rata.
- **Produksi:** opsi stok per produksi. Bahan dipotong saat produksi, penjualan mengurangi stok jadi.
- **Status stok:** status Habis / Menipis / Aman dengan batas minimum per bahan, dan stok produk.
- **Penyesuaian stok bahan:** kurangi, tambah, atau set sesuai hitungan fisik (rusak, kadaluarsa, tumpah, koreksi). Nilainya dijurnal sebagai beban operasional.
- **Kas & biaya:** setoran modal, beban operasional, pembelian peralatan (tunai atau utang), daftar hutang usaha dan pelunasan (bisa dicicil).
- **Laporan keuangan:** laba rugi, neraca, arus kas, jurnal umum dan buku besar per akun (kolom Debit, Kredit, Balance, dengan total).
- **Analisis penjualan:** omzet, jumlah transaksi, pcs terjual, laba kotor dan margin dengan perbandingan ke periode sebelumnya, tren harian atau bulanan, produk dan paket terlaris, metode pembayaran, dan omzet per hari dalam seminggu.
- **Pelanggan & SOA:** piutang per pelanggan, penerimaan pembayaran, Statement of Account per periode yang bisa dicetak.

## Cara pasang di GitHub Pages

1. Buat repositori baru (Public), unggah `index.html` dan `README.md`.
2. Buka **Settings → Pages**, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu **Save**.
3. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

Untuk dijalankan lokal, cukup buka `index.html` di browser.

## Data

- Data tersimpan di `localStorage` browser, jadi tiap perangkat punya data sendiri.
- Gunakan **Ekspor cadangan (JSON)** secara berkala. **Impor** menimpa seluruh data di perangkat tujuan.
- **Hapus semua data** mengosongkan data di browser yang sedang dipakai.
- **Layar kunci dan sinkronisasi laptop dan HP (opsional):** saat aplikasi dibuka tampil layar kunci dengan satu tombol **Masuk**. Project URL dan publishable key sudah tertanam di `index.html` (konstanta `CFG`, ganti jika memakai project lain), jadi cukup isi email dan password sekali, setelahnya cukup tekan Masuk. Tombol **Kunci** di pojok kanan atas mengunci kembali. Data tersimpan otomatis ke cloud dan dimuat di perangkat lain. Tabel dan aturan akses dibuat dengan SQL di bawah.

## Catatan pembukuan

- Penjualan kredit: Dr Piutang, Cr Penjualan. Pembayaran piutang: Dr Kas, Cr Piutang.
- HPP dijurnal saat penjualan, dari bahan (BoM) atau dari persediaan barang jadi bila mode produksi aktif.
- Pembelian utang dijurnal satu sisi (debit barang) sampai dibayar, jadi jurnal umum belum balance selama ada utang. Neraca tetap seimbang karena hutang usaha dihitung dari daftar hutang.
- Peralatan dicatat sebagai aset dan belum disusutkan.

## Setup Supabase (sekali saja)

1. Buat project di supabase.com, lalu jalankan di **SQL Editor**:

```sql
create table kasir_data (
  user_id uuid primary key references auth.users(id),
  data jsonb not null,
  updated_at timestamptz default now()
);
alter table kasir_data enable row level security;
create policy "own" on kasir_data for all
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant usage on schema public to authenticated;
grant select, insert, update, delete on table public.kasir_data to authenticated;
notify pgrst, 'reload schema';
```

Baris `grant` dan `notify` diperlukan di project Supabase baru, karena tabel baru tidak lagi otomatis bisa diakses lewat Data API.

2. **Authentication → Users → Add user** (centang Auto Confirm), lalu matikan pendaftaran umum di **Sign In / Providers**.
3. Salin **Project URL** dan **anon/publishable key** dari **Project Settings → API**. Jangan memakai key `service_role`.
4. Buka aplikasi, isi data di layar kunci, lalu **Masuk**.

Jika dua perangkat mengubah data bersamaan, yang tersimpan terakhir yang dipakai. Muat ulang halaman sebelum mulai transaksi di perangkat lain.
