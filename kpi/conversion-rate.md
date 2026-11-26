# Conversion Rate (CVR)

> Persentase kunjungan atau klik yang berakhir jadi conversion, misalnya purchase atau isi form.

**Funnel stage:** Conversion · **Kategori:** Digital Marketing  
**Kalkulator:** [Hitung CVR di kalkulator lite](https://arvyeste.github.io/repou/#conversion-rate)

## Yang kamu butuhkan

| Input | Penjelasan |
|---|---|
| Conversions | Purchase, lead, atau tujuan lain yang kamu hitung |
| Sessions atau clicks | Pakai dasar yang sama dengan report kamu |

## Apa itu conversion rate?

Conversion rate adalah persentase kunjungan atau klik yang berakhir jadi conversion, misalnya purchase, isi form, atau pendaftaran. Angka ini menunjukkan seberapa bagus halaman dan penawaran kamu mengubah pengunjung jadi hasil.

## Rumus dan contoh

**Conversion rate = Conversions ÷ Sessions atau clicks × 100%**

Contoh: 1.000 sessions menghasilkan 27 purchase. Conversion rate = 27 ÷ 1.000 × 100% = **2,7%**.

- Tentukan dulu dasarnya: per klik iklan (cara Google Ads) atau per session (cara GA4). Hasilnya beda.
- Hitung 1 jenis conversion per angka.

## Berapa conversion rate yang bagus?

Bandingkan cuma dengan dasar hitung dan industri yang sama. Sebagai gambaran, median conversion rate Google Search di AS 7,52%, dan lead campaign di Facebook 7,72% (lihat tabel). Pegangan yang paling berguna tetap tren halaman kamu sendiri dari bulan ke bulan.

## Kenapa conversion rate naik atau turun

- **Traffic berubah.** Campaign baru bisa membawa pengunjung yang belum siap beli.
- **Landing page lambat atau bikin bingung**, apalagi di HP.
- **Penawaran berubah:** harga, ongkir, stok, atau promo.
- **Form atau checkout kepanjangan.**
- **Tracking rusak atau dobel.** Conversion enggak tercatat, atau 1 conversion tercatat 2 kali.

## Cara melacak conversion rate

- **GA4:** tandai event penting (misalnya `purchase` atau `generate_lead`) sebagai key event. Metrik "Session key event rate" menunjukkan conversion rate per session.
- **Google Ads dan Meta Ads:** conversion rate per klik iklan, dari conversion yang tercatat di platform.
- Angka GA4 dan platform iklan hampir selalu beda, karena dasar hitung dan atribusinya beda.

## Pertanyaan umum

### Kenapa conversion rate di GA4 beda dengan di Google Ads?

GA4 menghitung per session, sedangkan Google Ads menghitung per klik iklan dengan aturan atribusinya sendiri.

### Apa itu micro-conversion?

Langkah kecil sebelum conversion utama, misalnya klik tombol WhatsApp atau add to cart. Berguna buat diagnosis, tapi jangan dicampur dengan conversion utama.

## Benchmark

| Segment | Value | Source | Accessed |
|---|---|---|---|
| Google Ads Search, all industries (US, median) | 7,52% | [WordStream/LocaliQ, Google Ads Benchmarks 2025](https://www.wordstream.com/blog/2025-google-ads-benchmarks) | 2026-11-25 |
| Google Ads Search, lowest: Finance & Insurance (US) | 2,55% | [WordStream/LocaliQ, Google Ads Benchmarks 2025](https://www.wordstream.com/blog/2025-google-ads-benchmarks) | 2026-11-25 |
| Facebook Ads, lead campaigns, all industries (US) | 7,72% | [WordStream/LocaliQ, Facebook Ads Benchmarks 2025](https://www.wordstream.com/blog/facebook-ads-benchmarks-2025) | 2026-11-25 |
| Meta Ads, e-commerce brands on Triple Whale (median, region not stated), purchases | 1,51% | [Triple Whale, Facebook Ad Benchmarks (Nov 2025 – Okt 2026)](https://www.triplewhale.com/blog/facebook-ads-benchmarks) | 2026-11-26 |

Data WordStream dihitung per klik iklan. Conversion rate per session di website bisa beda jauh, jadi bandingkan dengan dasar hitung yang sama. Benchmark Indonesia yang kredibel belum ada (dicek 25 dan 26 Nov 2026), jadi data AS dan data brand e-commerce Triple Whale dipakai sebagai gambaran.

## KPI terkait

- [Cost per Lead (CPL)](cpl.md): Rata-rata cost yang kamu keluarkan untuk dapat 1 lead.
- [Cost per Acquisition (CPA)](cpa.md): Rata-rata cost untuk dapat 1 conversion, misalnya purchase atau pendaftaran.
- [Click-through Rate (CTR)](ctr.md): Persentase impressions iklan yang berujung klik.

## Referensi

- <https://support.google.com/google-ads/answer/2684489> (conversion rate = conversions ÷ ad interactions, diakses 25 Nov 2026)
- <https://www.wordstream.com/blog/2025-google-ads-benchmarks> (16.446 kampanye AS, Apr 2024–Mar 2025, median; diakses 25 Nov 2026)
- <https://www.triplewhale.com/blog/facebook-ads-benchmarks> (41.000+ brand, Nov 2025–Okt 2026, median; diakses 26 Nov 2026)
- <https://www.wordstream.com/blog/facebook-ads-benchmarks-2025> (726 kampanye leads AS, Apr 2024–Jun 2025; diakses 25 Nov 2026)

---

Bagian dari [KPI Library untuk Digital Marketing](../README.md) oleh Arvy Este Chandra ([arvyeste.com](https://arvyeste.com/)). Lisensi [CC BY-NC 4.0](../LICENSE): untuk edukasi dan keperluan non-komersial.
