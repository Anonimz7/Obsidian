Status: kerangka metodologis. Bukan laporan valuasi.
Versi: 2.1
Sifat: modular. Gunakan modul inti untuk entitas/proyek. Aktifkan modul opsional hanya jika konteksnya membutuhkan.
Angka dalam contoh bersifat ilustratif, bukan data aktual.

---

1. Tujuan

Menyediakan kerangka konsisten untuk:

1. Menilai nilai ekonomi entitas (perusahaan, divisi, proyek).
2. Membandingkan pangsa fisik (s_f) dengan pangsa nilai ekonomi (s_e).
3. Menangani pasar yang bersubstitusi (mis. EV vs ICE).
4. Menilai sektor publik bila diperlukan (modul opsional).

---

2. Prinsip Dasar (Wajib)

3. Pisahkan lapis nilai:
   · klaim pemegang saham (equity, market cap),
   · nilai entitas (EV, FCFF),
   · nilai ekonomi yang dihasilkan (NOPAT, economic profit, VA),
   · nilai publik (PDB sektor, CBA, SROI, TEV) — hanya di modul opsional.
4. Jangan mencampur dimensi:
   · market cap ≠ pangsa pasar,
   · market cap ≠ nilai ekonomi yang dihasilkan,
   · stok ≠ aliran (market cap vs revenue industri bukan rasio pangsa).
5. Definisi E harus sama di numerator dan denominator.
6. Jangan mengasumsikan pasar "harus memberi premium/diskon".
   Harga saham = nilai sekarang dari arus kas yang mampu dihasilkan.
7. Batas pasar harus dideklarasikan eksplisit (lihat Bagian 4).

---

3. Modul Inti: Entitas dan Pasar Tunggal

3.1 Pangsa fisik

s_f = \frac{V_i}{V_{\text{pasar relevan}}}

V bisa unit, GWh, ton, kapasitas, atau jumlah siswa — asalkan konsisten.

3.2 Pangsa nilai ekonomi

s_e = \frac{E_i}{E_{\text{pasar relevan}}}

E bisa laba bersih, NOPAT, FCFF, FCF, atau VA — pilih satu dan pakai konsisten.

3.3 Rasio penangkapan nilai

\text{Value Capture Ratio} = \frac{s_e}{s_f}

· >1: menangkap nilai lebih besar dari pangsa fisik.
· =1: proporsional.
· <1: menangkap nilai lebih kecil dari pangsa fisik.

Catatan: ini bukan ukuran murah/mahal saham.

3.4 Multi-segmen

s_f^{\text{gabungan}} = \sum_j w_j s_{f,j}, \quad
w_j = \frac{\text{revenue segmen } j}{\text{total revenue}}

Bobot harus konsisten (revenue, kapasitas, atau modal).

---

4. Dinamika Batas Pasar dan Substitusi (Wajib untuk pasar bergeser)

Batas pasar bukan konstanta. Untuk produk yang bersubstitusi (EV vs ICE, energi terbarukan vs fosil, dsb.), analis harus mendeklarasikan denominator.

4.1 Pilihan batas pasar

Batas pasar Kapan dipakai Implikasi s_f
Segmen baru (mis. EV-only) Mengukur dominasi di segmen yang sedang tumbuh s_f tinggi
Pasar yang digeluti (EV + hibrida + ICE) Mengukur pangsa di pasar yang benar-benar dilayani s_f lebih rendah, lebih jujur
TAM jangka panjang Proyeksi skenario adopsi Sangat bergantung skenario

Aturan: s_f dan s_e harus dihitung pada batas pasar yang sama dan tahun yang sama.

4.2 Dekomposisi pertumbuhan volume

Pertumbuhan penjualan produk baru bukan hanya pertumbuhan segmen, tetapi:

\Delta V = \underbrace{\text{substitusi dari produk lama}}_{\text{share shift}} + \underbrace{\text{ekspansi pasar total}}_{\text{market growth}}

Proyeksi yang hanya memakai pertumbuhan segmen overstated dan mengabaikan bahwa sebagian volume adalah perebutan pangsa dari produk lama.

4.3 Pangsa fisik yang relevan untuk pasar bersubstitusi

s_f^{\text{relevan}}(t) = \frac{V_i(t)}{V_{\text{baru}}(t) + V_{\text{lama}}(t)}

Untuk EV vs ICE:

s_f^{EV}(t) = \frac{EV_i(t)}{EV(t) + ICE(t)}

Bukan:

s_f^{EV,\text{sempit}}(t) = \frac{EV_i(t)}{EV(t)}

Yang sempit boleh dipakai untuk mengukur dominasi di segmen, tetapi tidak untuk menyimpulkan pangsa ekonomi terhadap pasar yang digeluti.

4.4 Konsekuensi untuk s_e

Karena E_{\text{pasar relevan}} juga harus memakai batas yang sama:

· Jika s_f dihitung terhadap EV-only, maka s_e harus terhadap profit pool EV-only.
· Jika s_f dihitung terhadap total kendaraan, maka s_e harus terhadap profit pool total kendaraan (termasuk ICE).

Mencampur batas pasar = kesimpulan salah.

4.5 Kurva adopsi dan skenario

Untuk proyeksi, deklarasikan skenario adopsi (mis. penetrasi EV pada tahun t), lalu:

EV(t) = \text{penetrasi}(t) \times \text{total kendaraan}(t)

s_f^{EV}(t) = \frac{V_i(t)}{EV(t) + ICE(t)}

Proyeksi s_f dan s_e harus konsisten dengan skenario penetrasi yang sama.

---

5. Modul Inti: DCF Entitas

5.1 FCFF

FCFF = EBIT(1-t) + D\&A - Capex - \Delta NWC

5.2 WACC

WACC = \frac{E}{V}R_e + \frac{D}{V}R_d(1-t), \quad V = E + D

5.3 Enterprise Value

EV_0 = \sum_{t=1}^{T} \frac{FCFF_t}{(1+WACC)^t} + \frac{TV_T}{(1+WACC)^T}

TV_T = \frac{FCFF_T(1+g)}{WACC - g}, \quad WACC > g

5.4 Equity dan harga per saham

Equity_0 = EV_0 - \text{Net Debt}

P_0 = \frac{Equity_0}{\text{Jumlah saham beredar}}

5.5 EV dari pasar

EV_{\text{pasar}} = \text{Market Cap} + \text{Net Debt}

---

6. Modul Inti: Reverse DCF

Menjawab: berapa FCF/s_e yang diimplikasikan harga pasar saat ini?

6.1 Steady-state

FCFF_1^{\text{implied}} = EV_{\text{pasar}} \times (WACC - g)

6.2 Eksplisit

Cari FCFF_t atau level steady-state sehingga:

EV_{\text{pasar}} = \sum_{t=1}^{T} \frac{FCFF_t}{(1+WACC)^t} + \frac{FCFF_T(1+g)}{(WACC-g)(1+WACC)^T}

6.3 Implikasi ke s_e

s_e^{\text{implied}} = \frac{\text{Laba/FCF yang diimplikasikan}}{\text{Profit pool pada batas pasar yang sama}}

Gunakan untuk menilai apakah harga mengimplikasikan s_e stabil, naik, atau turun.

---

7. Modul Inti: Nilai Ekonomi di Luar Klaim Pemegang Saham

7.1 NOPAT

NOPAT = EBIT(1-t)

7.2 Economic Profit

EP = NOPAT - WACC \times \text{Invested Capital}

EP = (ROIC - WACC) \times \text{Invested Capital}

7.3 Value Added

VA = \text{Revenue} - \text{biaya input eksternal}

7.4 Pangsa VA

s_e^{VA} = \frac{VA_i}{VA_{\text{pasar relevan}}}

---

8. Modul Opsional: Sektor Publik yang Didorong Pemerintah

Aktifkan hanya jika konteksnya sektor publik (perikanan, EBT, pendidikan, dll.).
Jangan dipakai untuk perusahaan biasa.

8.1 Pangsa fisik sektor

s_f = \frac{\text{volume produksi sektor}}{\text{volume produksi nasional}}

8.2 Pangsa nilai ekonomi sektor

s_e = \frac{\text{PDB/value added sektor}}{\text{PDB/value added total}}

8.3 Value capture ratio sektor

\text{VCR} = \frac{s_e}{s_f}

8.4 Cost-Benefit Analysis

NPV_{\text{publik}} = \sum_{t=0}^{T} \frac{B_t - C_t}{(1+r)^t}

BCR = \frac{PV(B)}{PV(C)}

8.5 SROI

SROI = \frac{PV(\text{manfaat sosial})}{PV(\text{investasi})}

8.6 Total Economic Value

TEV = \text{Use Value} + \text{Non-Use Value}

8.7 Multiplier

\Delta \text{Output} = \Delta \text{Final Demand} \times \text{Multiplier}

---

9. Decision Tree

```
Apakah objeknya entitas/divisi/proyek?
├── Ya
│   ├── Listed?          → DCF FCFF + Reverse DCF (Bagian 5–6)
│   ├── Divisi/proyek?   → FCFF divisi, WACC divisi
│   └── Pasar bersubstitusi? → aktifkan Bagian 4
└── Tidak (sektor publik)
    └── Aktifkan Modul Opsional (Bagian 8)
        ├── Ada harga pasar?        → PDB/VA + VCR
        └── Manfaat non-pasar?      → CBA / SROI / TEV
```

---

10. Contoh Konteks (Ilustratif)

10.1 BYD (EV + baterai)

· Batas pasar harus dideklarasikan: EV-only, EV+hibrida, atau total kendaraan.
· s_f: pangsa unit EV dan GWh baterai pada batas pasar yang dipilih.
· s_e: pangsa laba/NOPAT/FCFF terhadap profit pool pada batas pasar yang sama.
· Proyeksi wajib memasukkan substitusi ICE → EV (Bagian 4).
· FCF jangka pendek bisa negatif karena capex; reverse DCF dipakai untuk melihat FCF/s_e yang diimplikasikan harga.

10.2 Sektor perikanan

· s_f: produksi ikan nasional.
· s_e: PDB/value added perikanan.
· Multiplier: efek berganda output.

10.3 Sektor energi terbarukan

· s_f: kapasitas terpasang/GWh.
· s_e: kontribusi PDB/value added.
· SROI: manfaat sosial per investasi.

10.4 Sektor pendidikan

· s_f: jumlah siswa/lulusan.
· s_e: PDB jasa pendidikan.
· TEV: manfaat langsung dan non-use.

---

11. Aturan Anti-Salah Tafsir

12. Market cap bukan pangsa nilai ekonomi.
13. Jangan bandingkan stok dengan aliran sebagai "pangsa".
14. Jangan pakai modul sektor publik untuk perusahaan biasa.
15. Jangan pakai EV-only untuk menyimpulkan pangsa ekonomi pasar total.
16. Jangan mengasumsikan premium/diskon; hitung arus kas yang diimplikasikan.
17. Deklarasikan batas pasar, tahun, dan definisi E sebelum menghitung.

---

12. Ringkasan Rumus Inti

s_f = \frac{V_i}{V_{\text{pasar relevan}}}

s_e = \frac{E_i}{E_{\text{pasar relevan}}}

\text{VCR} = \frac{s_e}{s_f}

s_f^{EV}(t) = \frac{EV_i(t)}{EV(t) + ICE(t)}

FCFF = EBIT(1-t) + D\&A - Capex - \Delta NWC

EV_0 = \sum_{t=1}^{T} \frac{FCFF_t}{(1+WACC)^t}
+ \frac{FCFF_T(1+g)}{(WACC-g)(1+WACC)^T}

Equity_0 = EV_0 - \text{Net Debt}

P_0 = \frac{Equity_0}{\text{Jumlah saham}}

FCFF_1^{\text{implied}} = EV_{\text{pasar}} \times (WACC - g)

EP = NOPAT - WACC \times \text{Invested Capital}

VA = \text{Revenue} - \text{biaya input eksternal}

Rumus modul opsional (CBA, SROI, TEV, multiplier) ada di Bagian 8 — aktifkan hanya bila relevan.
