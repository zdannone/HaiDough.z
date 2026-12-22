# Kasir Buku

Aplikasi web statis (HTML + JavaScript, tanpa server) untuk usaha kecil.

## Fitur

- **Kasir (POS):** tombol paket per produk (misal 1 pcs, 3 pcs, 12 pcs), diskon, pembayaran tunai/transfer/kredit, uang diterima dan kembalian, uang muka untuk kredit, cetak struk.
- **Produk & BoM:** resep per adonan dengan hasil per resep (pcs), HPP otomatis, paket penjualan per produk, resep standar 10 bahan.
- **Bahan & pembelian:** stok bahan, pembelian tunai atau utang, biaya rata-rata.
- **Produksi:** opsi stok per produksi. Bahan dipotong saat produksi, penjualan mengurangi stok jadi.
- **Status stok:** status Habis / Menipis / Aman dengan batas minimum per bahan, dan stok produk.
- **Kas & biaya:** setoran modal, beban operasional, pembelian peralatan (tunai atau utang), daftar hutang usaha dan pelunasan (bisa dicicil).
- **Laporan keuangan:** laba rugi, neraca, arus kas, jurnal umum dan buku besar per akun (kolom Debit, Kredit, Balance, dengan total).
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
- Sinkronisasi laptop dan HP membutuhkan database online (misalnya Supabase) dan belum ada di versi ini.

## Catatan pembukuan

- Penjualan kredit: Dr Piutang, Cr Penjualan. Pembayaran piutang: Dr Kas, Cr Piutang.
- HPP dijurnal saat penjualan, dari bahan (BoM) atau dari persediaan barang jadi bila mode produksi aktif.
- Pembelian utang dijurnal satu sisi (debit barang) sampai dibayar, jadi jurnal umum belum balance selama ada utang. Neraca tetap seimbang karena hutang usaha dihitung dari daftar hutang.
- Peralatan dicatat sebagai aset dan belum disusutkan.
