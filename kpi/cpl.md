# Cost per Lead (CPL)

> Rata-rata cost yang kamu keluarkan untuk dapat 1 lead.

**Funnel stage:** Conversion · **Kategori:** Digital Marketing  
**Kalkulator:** [Hitung CPL di kalkulator lite](https://arvyeste.github.io/repou/#cpl)

## Yang kamu butuhkan

| Input | Penjelasan |
|---|---|
| Total cost (Rp) | Advertising cost ditambah cost lain di periode yang sama |
| Leads | Leads yang lolos kriteria, bukan semua isian form |

## Apa itu Cost per Lead (CPL)?

CPL adalah rata-rata cost yang kamu keluarkan untuk dapat 1 lead, yaitu orang yang ninggalin kontak atau minta dihubungi. KPI ini dipakai buat membandingkan campaign yang tujuannya mengumpulkan prospek, misalnya lewat form, chat WhatsApp, atau pendaftaran demo.

## Rumus dan contoh

**CPL = Total cost ÷ Leads**

Contoh: advertising cost Rp5 juta menghasilkan 250 leads. CPL = 5 juta ÷ 250 = **Rp20.000**.

- Hitung cost dan leads di periode yang sama.
- Pakai leads yang lolos kriteria, bukan semua isian form.

## CPL vs CPA

- **CPL** menghitung cost sampai orang ninggalin kontak.
- **CPA** menghitung cost sampai aksi yang lebih jauh, misalnya purchase.

CPL rendah belum tentu bagus kalau leads-nya jarang jadi customer.

## Berapa CPL yang bagus?

CPL yang bagus adalah CPL yang masih bikin untung. Batas atasnya:

**CPL maksimal = Laba kotor per customer × Persentase leads yang jadi customer**

Contoh: laba kotor Rp2 juta per customer dan 5% leads jadi customer, berarti CPL maksimal Rp100.000. Setelah itu, bandingkan CPL dengan tren bulanan kamu sendiri. Sebagai gambaran pola, median CPL Google Search di AS sekitar US$70 dan lead campaign di Facebook sekitar US$28 (lihat tabel).

## Kenapa CPL naik atau turun

- **CPC naik** karena persaingan atau musim. Cek audience atau keyword yang paling mahal.
- **Landing page kurang meyakinkan atau lambat.** Cek conversion rate halamannya.
- **Form kepanjangan.** Kurangi kolom yang enggak wajib.
- **Audience terlalu luas.** Pisahkan campaign untuk prospek baru dan remarketing.
- **Tracking rusak.** Leads-nya masuk tapi enggak tercatat, jadi CPL kelihatan naik.

Nah, CPL yang turun tajam juga perlu dicek. Bisa jadi itu leads spam atau leads yang kualitasnya rendah.

## Cara melacak CPL

- **Cost:** report Google Ads, Meta Ads, dan platform iklan lain.
- **Leads:** conversion event, misalnya `generate_lead` di GA4, atau data di CRM.
- Pakai UTM yang konsisten supaya setiap lead bisa ditelusuri ke campaign-nya.
- Buat keputusan budget, pakai jumlah leads dari CRM. Platform iklan bisa menghitung lead yang sama lebih dari sekali.

## Pertanyaan umum

### CPL sama dengan CPA?

Enggak. CPL berhenti di lead, sedangkan CPA bisa sampai purchase atau kontrak.

### CPL yang rendah selalu lebih bagus?

Enggak selalu. Lihat juga berapa persen leads yang akhirnya jadi customer.

## Benchmark

| Segment | Value | Source | Accessed |
|---|---|---|---|
| Google Ads Search, all industries (US, median) | US$ 70,11 | [WordStream/LocaliQ, Google Ads Benchmarks 2025](https://www.wordstream.com/blog/2025-google-ads-benchmarks) | 2026-11-25 |
| Google Ads Search, lowest: Automotive repair & parts (US) | US$ 28,50 | [WordStream/LocaliQ, Google Ads Benchmarks 2025](https://www.wordstream.com/blog/2025-google-ads-benchmarks) | 2026-11-25 |
| Facebook Ads, lead campaigns, all industries (US) | US$ 27,66 | [WordStream/LocaliQ, Facebook Ads Benchmarks 2025](https://www.wordstream.com/blog/facebook-ads-benchmarks-2025) | 2026-11-25 |

Data ini dari campaign di Amerika Serikat (April 2024 sampai pertengahan 2025), jadi pakai sebagai gambaran pola, bukan target. Benchmark Indonesia yang kredibel belum ada (dicek 25 Nov 2026). Pegangan utamanya tetap CPL maksimal yang masih untung buat kamu.

## KPI terkait

- [Cost per Acquisition (CPA)](cpa.md): Rata-rata cost untuk dapat 1 conversion, misalnya purchase atau pendaftaran.
- [Conversion Rate (CVR)](conversion-rate.md): Persentase kunjungan atau klik yang berakhir jadi conversion, misalnya purchase atau isi form.
- [Cost per Click (CPC)](cpc.md): Rata-rata cost yang kamu bayar untuk 1 klik iklan.

## Referensi

- <https://www.wordstream.com/blog/2025-google-ads-benchmarks> (16.446 kampanye AS, Apr 2024–Mar 2025, median; diakses 25 Nov 2026)
- <https://www.wordstream.com/blog/facebook-ads-benchmarks-2025> (726 kampanye leads AS, Apr 2024–Jun 2025; diakses 25 Nov 2026)
- <https://developers.google.com/analytics/devguides/collection/ga4/reference/events> (event generate_lead, diakses 25 Nov 2026)

---

Bagian dari [KPI Library untuk Digital Marketing](../README.md) oleh Arvy Este Chandra ([arvyeste.com](https://arvyeste.com/)). Lisensi [CC BY-NC 4.0](../LICENSE): untuk edukasi dan keperluan non-komersial.
