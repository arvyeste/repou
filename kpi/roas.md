# Return on Ad Spend (ROAS)

> Berapa revenue yang balik dari setiap Rp1 yang kamu keluarkan untuk iklan.

**Funnel stage:** Revenue · **Kategori:** Digital Marketing  
**Kalkulator:** [Hitung ROAS di kalkulator lite](https://arvyeste.github.io/repou/#roas)

## Yang kamu butuhkan

| Input | Penjelasan |
|---|---|
| Revenue dari iklan (Rp) | Revenue yang diatribusikan ke iklan di periode yang sama |
| Ad cost (Rp) | Total advertising cost di periode yang sama |

## Apa itu ROAS?

ROAS (return on ad spend) menunjukkan berapa revenue yang kembali dari setiap Rp1 yang kamu keluarkan untuk iklan. ROAS 4x artinya setiap Rp1 advertising cost menghasilkan Rp4 revenue.

## Rumus dan contoh

**ROAS = Revenue dari iklan ÷ Ad cost**

Contoh: advertising cost Rp5 juta menghasilkan revenue Rp20 juta. ROAS = 20 juta ÷ 5 juta = **4x**.

- Pastikan revenue dan cost-nya dari periode yang sama.
- Ada platform yang menampilkan ROAS dalam persen. 4x itu sama dengan 400%.

## ROAS vs ROI

- **ROAS** cuma membandingkan revenue dengan advertising cost.
- **ROI** membandingkan profit dengan semua cost, termasuk harga pokok produk.

Jadi ROAS tinggi belum tentu untung kalau margin produknya tipis.

## Berapa ROAS yang bagus?

ROAS yang bagus adalah ROAS di atas titik impas (break-even) kamu. Sebagai gambaran, median ROAS brand e-commerce di Meta Ads menurut Triple Whale 1,88x (lihat tabel). Tapi yang menentukan untung atau enggak adalah margin kamu:

**ROAS break-even = 1 ÷ Margin kotor**

Contoh: margin kotor 25%, berarti ROAS break-even = 1 ÷ 0,25 = 4x. Di bawah 4x iklannya rugi, di atas itu baru mulai untung.

## Kenapa ROAS naik atau turun

- **CPC naik.** Persaingan lelang atau musim ramai bikin cost naik lebih cepat daripada penjualan.
- **Conversion rate turun.** Cek perubahan di landing page, harga, stok, atau kecepatan website.
- **Nilai pesanan berubah.** Promo dan diskon menurunkan revenue per transaksi.
- **Atribusi berubah.** Model atribusi atau conversion window yang beda bikin revenue yang tercatat ikut berubah.
- **Tracking purchase rusak.** Penjualannya ada, tapi enggak tercatat, jadi ROAS kelihatan turun.

## Cara melacak ROAS

- **Cost:** report di Google Ads, Meta Ads, atau platform iklan lain.
- **Revenue:** conversion value dari purchase, misalnya event `purchase` dengan nilai transaksi di GA4, atau data penjualan.
- Setiap platform mengklaim penjualan dengan aturannya sendiri, jadi kalau dijumlah bisa lebih besar dari penjualan asli. Buat keputusan budget, cocokkan dulu dengan data penjualan di toko atau CRM.

## Pertanyaan umum

### ROAS 1x berarti udah balik modal?

Belum. ROAS 1x cuma berarti revenue sama dengan advertising cost. Harga pokok produk dan cost lain belum ketutup.

### ROAS bisa dipakai buat bisnis yang mengumpulkan leads?

Bisa, asal setiap lead dikasih nilai rupiah. Kalau belum, pakai CPL atau CPA aja.

## Benchmark

| Segment | Value | Source | Accessed |
|---|---|---|---|
| Meta Ads, e-commerce brands on Triple Whale (median, region not stated) | 1,88x | [Triple Whale, Facebook Ad Benchmarks (Nov 2025 – Okt 2026)](https://www.triplewhale.com/blog/facebook-ads-benchmarks) | 2026-11-26 |

Angka Triple Whale ini median brand e-commerce di Meta Ads, dan wilayahnya enggak disebutkan. Benchmark Indonesia yang kredibel belum ada (dicek 26 Nov 2026). Buat keputusan, pegangan utamanya tetap ROAS break-even dari margin kamu sendiri.

## KPI terkait

- [Cost per Acquisition (CPA)](cpa.md): Rata-rata cost untuk dapat 1 conversion, misalnya purchase atau pendaftaran.
- [Conversion Rate (CVR)](conversion-rate.md): Persentase kunjungan atau klik yang berakhir jadi conversion, misalnya purchase atau isi form.
- [Cost per Lead (CPL)](cpl.md): Rata-rata cost yang kamu keluarkan untuk dapat 1 lead.

## Referensi

- <https://support.google.com/google-ads/answer/14090> (ROI definition, diakses 25 Nov 2026)
- <https://developers.google.com/analytics/devguides/collection/ga4/reference/events> (event purchase, diakses 25 Nov 2026)
- <https://www.triplewhale.com/blog/facebook-ads-benchmarks> (41.000+ brand, Nov 2025–Okt 2026, median; diakses 26 Nov 2026)

---

Bagian dari [KPI Library untuk Digital Marketing](../README.md) oleh Arvy Este Chandra ([arvyeste.com](https://arvyeste.com/)). Lisensi [CC BY-NC 4.0](../LICENSE): untuk edukasi dan keperluan non-komersial.
