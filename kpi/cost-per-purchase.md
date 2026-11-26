# Cost per Purchase (CPP)

> Advertising cost untuk setiap purchase yang tercatat.

**Funnel stage:** Conversion · **Kategori:** Digital Marketing  
**Kalkulator:** [Hitung CPP di kalkulator lite](https://arvyeste.github.io/repou/#cost-per-purchase)

## Yang kamu butuhkan

| Input | Penjelasan |
|---|---|
| Ad cost (Rp) | Total advertising cost di periode yang sama |
| Purchases | Purchase yang tercatat dari iklan |

## Apa itu cost per purchase?

Cost per purchase (CPP) adalah advertising cost untuk setiap purchase. CPP sebenarnya CPA yang conversion-nya selalu purchase, jadi paling sering dipakai toko online.

## Rumus dan contoh

**CPP = Ad cost ÷ Purchases**

Contoh: advertising cost Rp6 juta menghasilkan 80 purchase. CPP = 6 juta ÷ 80 = **Rp75.000**.

- Hitung jumlah purchase, bukan jumlah barang. 1 pesanan isi 3 barang tetap 1 purchase.

## Berapa CPP yang bagus?

CPP yang bagus adalah CPP di bawah laba kotor 1 pesanan:

**CPP maksimal = AOV × Margin kotor**

Contoh: AOV Rp300.000 dan margin 30%, berarti CPP maksimal Rp90.000. Sebagai gambaran pola, median CPA brand e-commerce di Meta Ads menurut Triple Whale sekitar US$40 (lihat tabel).

## Kenapa CPP naik atau turun

- **CPM atau CPC naik** tanpa kenaikan conversion rate.
- **Conversion rate toko turun:** harga, ongkir, stok, atau checkout bermasalah.
- **Promo selesai.** Pembeli yang nungguin diskon berhenti beli.
- **Audience jenuh.** Orang yang paling mungkin beli udah beli duluan.
- **Tracking purchase rusak atau dobel**, misalnya event `purchase` kekirim 2 kali.

## Cara melacak CPP

- **Meta Ads:** kolom "Cost per purchase" dari event purchase di Pixel atau Conversions API.
- **Google Ads:** "Cost / conv." untuk conversion action purchase.
- **GA4 dan data toko:** cocokkan jumlah purchase dengan pesanan di sistem toko sebelum ambil keputusan budget.

## Pertanyaan umum

### Apa bedanya CPP dan CPA?

CPP selalu soal purchase. CPA bisa mengukur conversion apa aja, misalnya pendaftaran.

### CPP naik, iklannya harus dimatikan?

Cek dulu AOV dan ROAS. Kalau nilai pesanan ikut naik, CPP yang lebih tinggi masih bisa untung.

## Benchmark

| Segment | Value | Source | Accessed |
|---|---|---|---|
| Meta Ads, e-commerce brands on Triple Whale (median CPA, region not stated) | US$ 39,73 | [Triple Whale, Facebook Ad Benchmarks (Nov 2025 – Okt 2026)](https://www.triplewhale.com/blog/facebook-ads-benchmarks) | 2026-11-26 |

Triple Whale menyebut angka ini CPA untuk brand e-commerce, yang sebagian besar berupa purchase. Wilayahnya enggak disebutkan, dan benchmark Indonesia yang kredibel belum ada (dicek 26 Nov 2026). Pegangan utamanya tetap CPP maksimal dari margin kamu.

## KPI terkait

- [Cost per Acquisition (CPA)](cpa.md): Rata-rata cost untuk dapat 1 conversion, misalnya purchase atau pendaftaran.
- [Average Order Value (AOV)](aov.md): Nilai rata-rata 1 transaksi di toko kamu.
- [Return on Ad Spend (ROAS)](roas.md): Berapa revenue yang balik dari setiap Rp1 yang kamu keluarkan untuk iklan.

## Referensi

- <https://www.triplewhale.com/blog/facebook-ads-benchmarks> (41.000+ brand, Nov 2025–Okt 2026, median; diakses 26 Nov 2026)
- <https://developers.google.com/analytics/devguides/collection/ga4/reference/events> (event purchase, diakses 26 Nov 2026)

---

Bagian dari [KPI Library untuk Digital Marketing](../README.md) oleh Arvy Este Chandra ([arvyeste.com](https://arvyeste.com/)). Lisensi [CC BY-NC 4.0](../LICENSE): untuk edukasi dan keperluan non-komersial.
