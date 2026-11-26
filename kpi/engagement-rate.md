# Engagement Rate (GA4)

> Persentase session yang beneran berinteraksi dengan website kamu, menurut definisi GA4.

**Funnel stage:** Traffic · **Kategori:** Digital Marketing  
**Kalkulator:** [Hitung GA4 di kalkulator lite](https://arvyeste.github.io/repou/#engagement-rate)

## Yang kamu butuhkan

| Input | Penjelasan |
|---|---|
| Engaged sessions | Session yang memenuhi syarat engaged di GA4 |
| Sessions | Semua session di periode yang sama |

## Apa itu engagement rate?

Engagement rate di GA4 adalah persentase session yang dihitung **engaged**. Sebuah session dihitung engaged kalau berlangsung lebih dari 10 detik, memicu key event (conversion), atau membuka minimal 2 halaman.

## Rumus dan contoh

**Engagement rate = Engaged sessions ÷ Sessions × 100%**

Contoh: dari 1.000 sessions, 620 dihitung engaged. Engagement rate = 620 ÷ 1.000 × 100% = **62%**.

- **Bounce rate di GA4 = 100% − engagement rate.** Jadi engagement rate 62% sama dengan bounce rate 38%.

## Berapa engagement rate yang bagus?

Enggak ada angka umum yang bisa dipegang. Artikel yang menjawab 1 pertanyaan bisa punya engagement rate rendah padahal pembacanya puas. Bandingkan per channel dan per jenis halaman di website kamu sendiri, lalu cari yang turunnya tajam.

## Kenapa engagement rate naik atau turun

- **Sumber traffic berubah.** Traffic dari iklan display atau media sosial biasanya kurang engaged dibanding search.
- **Halaman lambat**, apalagi di HP.
- **Isi halaman enggak sesuai janji iklan atau judulnya.**
- **Tracking berubah**, misalnya ada key event baru atau tag GA4 kepasang 2 kali.
- **Traffic bot atau spam** yang langsung keluar.

## Cara melacak engagement rate

- **GA4:** Reports → Acquisition → Traffic acquisition. Tambahkan metrik "Engagement rate" dan "Engaged sessions" kalau belum ada.
- Lihat per halaman di report Pages and screens, atau pakai dimensi landing page.
- Tandai event penting sebagai key event, karena itu ikut menentukan session engaged.

## Pertanyaan umum

### Engagement rate sama dengan bounce rate di Universal Analytics?

Enggak. GA4 menghitung bounce rate sebagai kebalikan engagement rate, jadi angkanya enggak bisa dibandingkan langsung dengan bounce rate versi lama.

### Engagement rate rendah, berarti halamannya jelek?

Belum tentu. Cek juga conversion rate dan average engagement time.

## Benchmark

Engagement rate sangat tergantung jenis website dan sumber traffic-nya, jadi enggak ada benchmark umum yang bisa dipegang. Bandingkan per channel di website kamu sendiri dari bulan ke bulan.

## KPI terkait

- [Click-through Rate (CTR)](ctr.md): Persentase impressions iklan yang berujung klik.
- [Conversion Rate (CVR)](conversion-rate.md): Persentase kunjungan atau klik yang berakhir jadi conversion, misalnya purchase atau isi form.

## Referensi

- <https://support.google.com/analytics/answer/12195621> (engagement rate dan bounce rate di GA4)

---

Bagian dari [KPI Library untuk Digital Marketing](../README.md) oleh Arvy Este Chandra ([arvyeste.com](https://arvyeste.com/)). Lisensi [CC BY-NC 4.0](../LICENSE): untuk edukasi dan keperluan non-komersial.
