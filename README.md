# Hai Dough.z

Aplikasi web statis (HTML + JavaScript, tanpa server) untuk usaha kecil.

## Fitur

- **Kasir (POS):** tombol paket per produk (misal 1 pcs, 3 pcs, 12 pcs), diskon, pembayaran tunai/transfer/kredit, uang diterima dan kembalian, uang muka untuk kredit, cetak struk.
- **Kembalian disimpan sebagai saldo pembeli:** bila pembeli (dengan nama) membayar lebih dan tidak diberi kembalian, centang opsi di Kasir. Kelebihannya menjadi saldo titipan (tampil di SOA dan Neraca sebagai kewajiban), dan bisa dipakai di pembelian berikutnya dengan mencentang Pakai saldo titipan.
- **Hapus hutang:** tombol **Hapus** di daftar Hutang usaha (tab Kas & biaya) membatalkan pembelian utang yang salah input: jurnal dihapus, stok bahan dikurangi dan biayanya dikembalikan, dan pembayaran yang sudah dicatat ikut dihapus (kas bertambah kembali).
- **Batalkan penjualan:** tombol **Batalkan** di Riwayat penjualan (tab Kasir) mengembalikan stok bahan, stok jadi, dan kemasan, serta menghapus jurnal dan baris SOA-nya. Nomor invoice tidak dipakai ulang dan penjualannya tetap tercatat sebagai dibatalkan.
- **Produk & BoM:** resep per adonan dengan hasil per resep (pcs), HPP otomatis, paket penjualan per produk, resep standar 10 bahan.
- **Kemasan per paket:** tiap paket penjualan punya daftar kemasannya sendiri (misalnya box atau plastik) di Produk & BoM. Kemasan dipotong per paket yang terjual, masuk HPP, ikut dikurangi saat pengganti, serta saat paket rusak atau dimakan sendiri (bisa dipilih Ikut terpakai atau Tidak dipakai), serta dikembalikan saat retur layak.
- **Bahan & pembelian:** stok bahan, pembelian tunai atau utang, biaya rata-rata.
- **Produksi:** opsi stok per produksi. Bahan dipotong saat produksi, penjualan mengurangi stok jadi.
- **Status stok:** status Habis / Menipis / Aman dengan batas minimum per bahan, dan stok produk.
- **Barang keluar non-penjualan:** paket rusak dan dimakan sendiri. Stok produk berkurang dan nilainya dihitung dari harga jual paket. Rusak menjadi beban di laba rugi, sedangkan dimakan sendiri dicatat sebagai prive (mengurangi ekuitas, bukan laba).
- **Penyesuaian stok bahan:** kurangi, tambah, atau set sesuai hitungan fisik (rusak, kadaluarsa, tumpah, koreksi). Nilainya dijurnal sebagai beban operasional.
- **Kas & biaya:** setoran modal, beban operasional, pembelian peralatan (tunai atau utang), daftar hutang usaha dan pelunasan (bisa dicicil). **Prive (penarikan uang pribadi)** mengurangi kas dan ekuitas, bukan laba. **Beban perlengkapan** (tunai atau utang) tampil sebagai baris tersendiri di laba rugi.
- **Laporan keuangan:** laba rugi, neraca, arus kas, jurnal umum dan buku besar per akun (kolom Debit, Kredit, Balance, dengan total).
- **Analisis penjualan:** omzet, jumlah transaksi, pcs terjual, laba kotor dan margin dengan perbandingan ke periode sebelumnya, tren harian atau bulanan, produk dan paket terlaris, metode pembayaran, dan omzet per hari dalam seminggu.
- **Pelanggan & SOA:** Kasir punya input **Nama pembeli** (opsional, wajib untuk kredit). Pembeli baru otomatis menjadi pelanggan. Semua pembelian (tunai, transfer, kredit) tampil di SOA pelanggan dalam format seperti jurnal: kolom Paket, Pcs, Debit, Kredit, dan Saldo, dengan total di bawahnya, diikuti rangkuman total per paket dan rangkuman ganti rugi. **Retur barang (titip jual)** di bawah SOA untuk pelanggan yang sudah membayar penuh: tagihan tidak berubah. Retur yang layak menambah stok (stok jadi untuk produk mode produksi, atau bahan sesuai BoM untuk produk lainnya). Retur yang tidak layak dicatat sebagai **Kerugian retur tidak layak** di laba rugi (biayanya dipindahkan dari HPP). Retur bisa ditandai "diganti barang baru" (dikirim kemudian) atau "diganti langsung sekarang". Menu Pelanggan & SOA menampilkan jumlah pengganti yang belum dikirim dalam tanda kurung.
Untuk yang dikirim kemudian: daftarnya muncul di atas SOA sebagai pengganti yang belum dikirim, dan tombol **Kirim pengganti** mengurangi stok serta mencatat **Beban ganti rugi** sebesar harga jual paket. **Pelunasan piutang** di atas Input manual menampilkan sisa tagihan, dengan tombol **Lunasi semua** atau pembayaran sebagian (jumlah terisi otomatis sebesar sisa). **Input manual** di bawah SOA memakai kolom yang sama dengan tabel (Tanggal, No., Paket, Pcs, Debit, Kredit) untuk tagihan lama, saldo awal piutang, atau pembayaran.

## Cara pasang di GitHub Pages

1. Buat repositori baru (Public), unggah `index.html` dan `README.md`.
2. Buka **Settings → Pages**, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu **Save**.
3. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

Untuk dijalankan lokal, cukup buka `index.html` di browser.

## Data

- **Data hanya disimpan di cloud (Supabase)**, tidak di browser. Aplikasi butuh internet dan login untuk dipakai.
- Saat dibuka, aplikasi memuat data dari cloud terlebih dahulu. Selama data belum berhasil dimuat, tidak ada yang dikirim, sehingga data di cloud tidak bisa tertimpa data kosong.
- Setiap perubahan tersimpan otomatis sekitar 1 detik kemudian. Kembali ke tab atau aplikasi memuat perubahan terbaru dari perangkat lain.
- Jika dua perangkat mengubah data bersamaan, aplikasi bertanya mana yang dipakai.
- Data lama yang masih tersimpan di browser (versi sebelumnya) dipindahkan ke cloud sekali, lalu dihapus dari browser. Jika berbeda dengan cloud, aplikasi bertanya dan mengunduh cadangan sisi yang tidak dipakai.
- Gunakan **Ekspor cadangan (JSON)** secara berkala. **Impor** menimpa seluruh data di cloud.

## Catatan pembukuan

- Penjualan kredit: Dr Piutang, Cr Penjualan. Pembayaran piutang: Dr Kas, Cr Piutang. Penjualan tunai/transfer atas nama pembeli tampil di SOA dengan tagihan dan pembayaran yang saling meniadakan (saldo 0).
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
