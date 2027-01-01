# Taksonomi Placeholder, TODO Marker, dan Komentar

Dokumen ini adalah patokan klasifikasi placeholder, TODO marker, dan
komentar dalam kode. Versi 2, diterapkan secara global sejak 2027-01-01
sebagai skill koding `coding_placeholder_comments` untuk semua pekerjaan
koding, kecuali bila pengguna atau aturan proyek yang sedang dikerjakan
menentukan lain. Versi 2 mengganti contoh pajak dengan contoh teknis
webhook, dan menambahkan kewajiban komentar per lokasi, preservasi
proposisi, direktif tool, anti-pattern residu sesi, serta siklus hidup
deprecated, komentar turunan, dan supersesi Context Anchor.

## Prinsip Inti

Dua penanda utama dokumen ini berlawanan arah dan tidak boleh tertukar:

- **`PLACEHOLDER:`** — kode di bawahnya **sementara** dan memang dibuat
  untuk diganti. Membacanya berarti: "ini belum final, jangan dipercaya
  sebagai perilaku sebenarnya."
- **`PENTING:`** — kode di bawahnya **final dan krusial**. Membacanya
  berarti: "berhenti, pahami konteksnya, dan jangan diubah tanpa
  persetujuan yang disebut di komentarnya."

**TODO marker bersifat ortogonal**: ia menandai pekerjaan yang belum
dilakukan, dan bisa menempel pada placeholder maupun berdiri sendiri di
kode yang sudah berfungsi. TODO bukan kategori placeholder.

**Context Anchor adalah kontrak konteks**: komentar yang mengikat manusia
dan AI. Isinya tidak boleh diubah, dihapus, atau ditambah tanpa memahami
konteks yang dijelaskannya.

## Diagram

```mermaid
flowchart TD
    A["Placeholder &amp; komentar dalam kode"]

    A --> B["Skeleton code"]
    B --> C["Placeholder<br/>(payung)"]
    B --> D["TODO marker<br/>(ortogonal)"]

    C --> C1["Stub / code placeholder<br/>(sinyal di kode)"]
    C --> C2["Comment placeholder<br/>(sinyal hanya di komentar:<br/>bagian belum diisi)<br/>penanda: PLACEHOLDER"]
    C --> C3["Comment logic placeholder<br/>(logika berjalan, tapi sementara)<br/>penanda: PLACEHOLDER"]

    D --> D1["menempel pada placeholder"]
    D --> D2["berdiri sendiri"]
    D1 -. menempel pada .-> C

    A --> E["Komentar dokumentasi/penjelas<br/>(bukan placeholder)"]
    E --> E1["Docstring / contract comment"]
    E --> E2["Inline explanatory comment<br/>(menjelaskan makna)"]
    E --> E3["Direktif tool<br/>(suppression + alasan)"]

    A --> G["Context Anchor<br/>(kontrak konteks, bukan placeholder)"]
    G --> G1["Intent / rationale comment<br/>(kenapa kode ditulis begitu)"]
    G --> G2["Emphasis comment<br/>(rumus / nilai krusial)<br/>penanda: PENTING"]
    G --> G3["Logic overview<br/>(alur keseluruhan modul/kelas/fungsi)"]

    A --> F["Anti-pattern"]
    F --> F1["Redundant comment"]
    F --> F2["Salah penanda"]
    F --> F3["Komentar basi<br/>(tidak sesuai kode lagi)"]
    F --> F4["Context Anchor dihapus /<br/>tidak diperbarui saat refactor"]
    F --> F5["Placeholder tanpa TODO<br/>atau lolos ke production"]
    F --> F6["Inflasi PENTING"]
    F --> F7["TODO tanpa pemilik /<br/>kondisi selesai"]
    F --> F8["Duplikasi rationale<br/>(banyak rumah, basi sebelah)"]
    F --> F9["Residu sesi<br/>(narasi perubahan, hedge)"]

    classDef placeholder fill:#e7f1ff,stroke:#3b82f6,color:#000
    classDef context fill:#e8f5e9,stroke:#2e7d32,color:#000
    classDef anti fill:#fdecea,stroke:#c62828,color:#000

    class C,C1,C2,C3 placeholder
    class G,G1,G2,G3 context
    class F,F1,F2,F3,F4,F5,F6,F7,F8,F9 anti
```

> **Legenda warna:**
> - 🔵 **Biru** — Placeholder (istilah payung + turunannya)
> - 🟢 **Hijau** — Context Anchor (kontrak konteks)
> - 🔴 **Merah** — Anti-pattern
> - ⚪ **Tanpa warna** — struktur umum

Aturan pemakaian (kapan wajib, siapa boleh mengubah, bagaimana siklus
hidupnya) tidak digambar sebagai node taksonomi; aturan itu ada di
bagian-bagian setelah diagram ini.

## Definisi dan Aturan Keputusan

| Kategori | Penanda | Ciri pengenal | Status kode | Tindakan |
|---|---|---|---|---|
| C1 Stub / code placeholder | sinyal di kode (mis. `raise NotImplementedError`) | signature sudah ada, logika belum ada, dan kode **gagal secara eksplisit** saat dipanggil | belum jadi | boleh diimplementasikan; jangan dipanggil dari jalur production |
| C2 Comment placeholder | `PLACEHOLDER:` | sinyal belum jadi hanya di komentar; badan kode kosong (`pass`, blok kosong) | belum diisi | boleh diisi; berbahaya bila terjangkau production karena gagal diam-diam |
| C3 Comment logic placeholder | `PLACEHOLDER:` | kode **berjalan dan menghasilkan output yang tampak valid**, tapi logikanya sementara | sementara | boleh diganti logika sebenarnya; jangan diperlakukan sebagai perilaku final |
| D1 TODO menempel | `TODO(owner):` | TODO berada tepat di atas placeholder | pekerjaan mengganti placeholder belum dilakukan | kerjakan sesuai kondisi selesai yang disebut |
| D2 TODO berdiri sendiri | `TODO(owner):` | TODO di kode yang sudah berfungsi, tanpa placeholder di bawahnya | berfungsi, ada pekerjaan lanjutan | kerjakan tanpa menganggap kode di bawahnya placeholder |
| E1 Docstring / contract comment | format dokumentasi bahasa | menjelaskan kontrak: masukan, keluaran, efek samping, pengecualian | mengikuti kode | perbarui setiap kontrak berubah |
| E2 Inline explanatory comment | tanpa penanda khusus | menjelaskan **makna** yang tidak terlihat dari kode | mengikuti kode | boleh disunting demi kejelasan; hapus bila maknanya sudah jelas dari kode |
| E3 Direktif tool | sintaks toolnya, mis. `v8 ignore`, `eslint-disable`, `type: ignore`, `noqa` | menekan pemeriksaan tool pada cakupan tertentu dan wajib membawa alasan | mengikuti kode yang ditekan | cakupan sesempit mungkin; alasan yang salah diperbaiki, bukan dihapus diam-diam |
| G1 Intent / rationale comment | tanpa penanda khusus | menjelaskan **alasan keputusan**: kenapa cara ini, kenapa bukan cara lain, trade-off-nya | final | jangan dihapus/diubah maknanya tanpa memahami alasannya |
| G2 Emphasis comment | `PENTING:` | rumus, konstanta, atau keputusan krusial; menyebut alasan dan otoritas persetujuan | final, krusial | berhenti; jangan ubah tanpa persetujuan yang disebut |
| G3 Logic overview | tanpa penanda khusus, di awal modul/kelas/fungsi | ringkasan alur, tanggung jawab, dan siklus hidup keseluruhan; di fungsi biasanya bernomor | mengikuti alur yang dirangkum | perbarui setiap alur, tanggung jawab, atau siklus hidupnya berubah |

### Uji batas antar-kategori

- **C1 vs C2** — apakah kode gagal secara eksplisit saat dipanggil?
  Ya: C1. Tidak, badan kode kosong dan sinyalnya hanya komentar: C2.
- **C2 vs C3** — apakah kode menghasilkan output yang tampak valid?
  Tidak ada output/logika: C2. Ada output tapi logikanya sementara: C3.
  C3 adalah yang paling berbahaya karena terlihat berfungsi.
- **E2 vs G1** — apakah komentar menjelaskan *makna* (E2) atau *alasan
  keputusan* (G1)? "kena = bagian PKP di bracket ini" adalah makna.
  "dihitung per bracket, bukan tarif tertinggi ke seluruh PKP" adalah
  alasan.
- **G1/G3 vs komentar biasa** — G1 dan G3 tidak memakai penanda khusus.
  G3 dikenali dari posisinya (awal modul, kelas, atau fungsi, merangkum
  alur dan tanggung jawab keseluruhan). G1 dikenali dari isinya (alasan, trade-off,
  alternatif yang ditolak, riwayat keputusan). **Bila ragu apakah sebuah
  komentar adalah Context Anchor, perlakukan sebagai Context Anchor.**
- **Placeholder vs bukan** — apakah penulisnya menyatakan kode ini belum
  final? Tanpa pernyataan itu, kode dianggap final, dan kekurangan yang
  ditemukan dicatat sebagai TODO (D2) atau bug, bukan placeholder.

## Kewajiban Komentar per Lokasi

Taksonomi di atas mengklasifikasikan komentar yang ada. Bagian ini mengatur
kapan komentar wajib dibuat, supaya kelengkapan kontrak tidak bergantung
pada selera penulisnya. Kewajiban ini selektif menurut konsumen dan risiko,
bukan kewajiban mendokumentasikan setiap field.

| Lokasi | Wajib ditulis | Jangan ditulis |
|---|---|---|
| API publik dan fungsi batas | kontrak pemanggil: masukan, keluaran, efek samping, ownership, timing, pembatalan, dan kegagalan yang bisa ditindaklanjuti pemanggil | pengulangan tanda tangan fungsi dalam kalimat |
| Modul dan kelas | peran, tanggung jawab, dependensi, siklus hidup, dan pilihan arsitektur yang tidak obvious; tautkan rationale penuh ke rumahnya | katalog isi modul yang bisa dibaca dari daftar simbolnya |
| Komentar internal | invariant, urutan yang rawan race, batas keamanan, ownership, dan perilaku gagal yang mengejutkan | narasi alur kontrol dan pengulangan kode |
| Kegagalan dan pemulihan | pemilik penanganan, containment, efek yang sudah ter-commit atau belum, dan tanggung jawab cleanup | klaim aman di-retry atau aman dilanjutkan tanpa jaminan yang menegakkannya |
| Tes | alasan fixture, assertion, akomodasi platform, timeout, isolasi, atau kontrol negatif yang tidak obvious | walkthrough langkah tes dan inventaris kasus |
| Contoh dan konfigurasi | batas akses, urutan muat yang tidak obvious, sikap keamanan, dan penyalahgunaan yang mungkin terjadi | narasi entri yang sudah ditunjukkan konfigurasi itu sendiri |
| Helper kecil internal | hanya bila makna atau alasannya tidak terlihat dari nama dan badannya | docstring formal demi formalitas |

Angka kinerja atau batas terukur di komentar wajib menyebut apa yang
diukur, pada versi dan perangkat apa, dan di mana catatannya. Angka tanpa
konteks pengukuran adalah klaim tanpa bukti.

## Preservasi Proposisi, Satu Rumah Rationale, dan Klaim Publik

- Saat menyunting, memangkas, atau memindahkan komentar, pertahankan setiap
  proposisi yang relevan: aktor dan tindakan, kondisi dan timing,
  modalitas seperti wajib, boleh, dan tidak pernah, jaminan negatif dan
  pengecualiannya, serta ownership, efek samping, mode gagal, dan
  konsekuensinya. Jumlah kata yang lebih kecil bukan perbaikan bila ada
  klausa faktual yang hilang.
- Kontrak lokal yang esensial boleh diulang di titik pakai. Rationale
  penuhnya punya satu rumah, dan tempat lain menautkannya. Menyalin
  rationale yang sama ke banyak tempat adalah anti-pattern F8 karena
  salinannya akan basi sebelah.
- Komentar adalah konten yang ikut terbit bersama kode. Jangan menulis
  secret, data pribadi, host atau jalur internal, dan informasi non-publik
  lain di komentar. Contoh dan fixture memakai identitas sintetis yang
  jelas, misalnya domain `example.com`.
- Kata klaim absolut seperti hanya, tidak pernah, selalu, semua, anonim,
  privat, dan aman adalah klaim substantif. Pertahankan hanya bila kode
  menegakkannya dan tes menutupnya; selain itu tulis cakupan yang benar
  benar ditegakkan. Klaim yang bergantung pada layanan atau kebijakan di
  luar repo wajib menyebut sumber terbitnya.
- Satu istilah untuk satu konsep. Pertahankan nama mekanisme yang bisa
  dicari dan penekanan modal atau negatif yang bermakna; normalkan hanya
  penekanan dekoratif.

## Sintaks Penanda Kanonis

Penanda ditulis huruf kapital persis seperti di bawah ini, di awal
komentar, supaya bisa dicari dengan grep:

```text
TODO(owner): <pekerjaan konkret> — <kondisi selesai / pemicu>
PLACEHOLDER: <yang masih sementara> — <pengganti yang benar>
PENTING: <yang final dan krusial> — <alasan; siapa yang menyetujui perubahan>
PENTING (insiden YYYY-MM): <keputusan dari insiden> — <akibat bila diubah>
```

Aturan sintaks:

- `TODO` selalu memakai pemilik dalam kurung: `TODO(dev):`, bukan `TODO:`.
  Pemilik adalah peran atau nama yang bertanggung jawab, bukan sekadar
  penulisnya.
- Varian `PENTING (insiden YYYY-MM):` adalah satu-satunya varian `PENTING`
  yang sah, untuk keputusan yang lahir dari insiden.
- Bentuk lain tidak sah sebagai penanda baru: `Placeholder:`, `Stub:`,
  `Penting:`, `TODO` tanpa pemilik. Stub (C1) tidak butuh penanda
  komentar karena sinyalnya ada di kode; komentar pendampingnya memakai
  `TODO(owner):` bila perlu.
- Pola pencarian audit: `TODO\(`, `PLACEHOLDER:`, `PENTING`.

### Cakupan penanda

- Penanda di atas blok kode berlaku untuk blok tepat di bawahnya, sampai
  baris kosong, penurunan indentasi, atau akhir blok — mana yang lebih
  dulu mengakhiri blok itu.
- Penanda inline di akhir baris hanya berlaku untuk baris itu.
- G3 berlaku untuk seluruh fungsi tempat ia berada.
- TODO di paling atas file berlaku untuk file/modul itu, dan harus
  menyebut sasarannya secara eksplisit.
- Bila cakupan tidak jelas dari posisi, tulis sasarannya di teks penanda.

## Siklus Hidup

### TODO

- Wajib menyebut pekerjaan konkret, pemilik, dan kondisi selesai atau
  pemicunya (mis. "setelah kredensial tersedia", "setelah modul
  dirapikan"). TODO tanpa ketiganya adalah anti-pattern F7.
- Dihapus saat pekerjaannya selesai. TODO yang sudah selesai tapi masih
  tertinggal adalah komentar basi (F3).

### PLACEHOLDER (C2 dan C3)

- **Wajib berpasangan dengan TODO** yang menyebut pemilik dan kondisi
  selesai. PLACEHOLDER tanpa TODO pendamping adalah anti-pattern F5 —
  ia akan terlupakan dan dianggap final.
- Wajib menyebut pengganti yang benar, bukan hanya "sementara".
- Bila fungsi placeholder bisa dipanggil pemanggil lain, docstring/
  kontraknya (E1) juga harus menyatakan status sementaranya, karena
  pemanggil tidak membaca komentar di badan fungsi.
- Placeholder tidak boleh lolos ke jalur production tanpa keputusan
  eksplisit yang tercatat. C2 (`pass`) yang terjangkau production harus
  dinaikkan menjadi C1 (gagal eksplisit) atau diimplementasikan.
- Saat logika sebenarnya masuk: hapus penanda `PLACEHOLDER` dan TODO
  pendampingnya dalam perubahan yang sama.

### Stub (C1)

- Lebih disukai daripada C2 untuk kode yang bisa terjangkau pemanggil,
  karena gagal secara eksplisit, bukan diam-diam.
- `pass`/badan kosong hanya sah sebagai C2 selama fungsi belum dipanggil
  dari mana pun (skeleton). Bila badan kosong adalah perilaku final yang
  memang disengaja (no-op), itu bukan placeholder: dokumentasikan sebagai
  kontrak di E1.

### PENTING (G2) dan Context Anchor (G1, G3)

- Wajib pada: rumus krusial, konstanta penting, dan keputusan yang pernah
  jadi insiden.
- `PENTING` wajib menyebut alasan, sumber atau otoritasnya (peraturan,
  tim pemilik, insiden), konsekuensi bila diubah, dan siapa yang berhak
  menyetujui perubahan.
- Context Anchor mengikat manusia dan AI: jangan ubah, hapus, atau tambah
  tanpa memahami konteksnya. Mengubah kode yang dilindungi Context Anchor
  mewajibkan memperbarui anchor-nya dalam perubahan yang sama, atau
  menyatakan kenapa anchor itu tetap berlaku.
- `PENTING` hanya untuk yang benar-benar krusial. Memakainya untuk hal
  biasa adalah inflasi penanda (F6): bila semuanya penting, tidak ada
  yang penting, dan penanda berhenti bekerja.
- Context Anchor hanya dihapus bila konteksnya memang tidak berlaku lagi,
  dan penghapusannya disetujui otoritas yang disebut di anchor itu.

### Direktif tool dan catch kosong

- Direktif tool (E3) wajib membawa alasan yang menyebut invariant atau
  kontrak yang membenarkannya, dengan cakupan sesempit mungkin, idealnya
  satu baris atau satu ekspresi. Alasan yang tidak lagi benar diperbaiki
  atau direktifnya dicabut; jangan menghapus alasannya saja.
- `catch` atau `except` kosong yang membuang kegagalan hanya sah bila
  setiap kegagalan yang dibuang meninggalkan state pemiliknya valid dan
  tidak ada pemanggil yang bisa menindaklanjutinya. Blok `try` hanya
  memuat satu statement, nama binding menyebut kegagalan yang diharapkan,
  dan komentar di dalam blok `catch` menjelaskan kenapa membuangnya aman.
  Komentar seperti `// ignore` atau `// expected` hanya mengulang blok
  kosongnya dan tidak memenuhi aturan ini.
- Bila hanya sebagian kegagalan yang aman dibuang, tangkap secara eksplisit,
  uji jenisnya, dan lempar ulang sisanya.

### Deprecated dan perubahan breaking

- Penanda deprecated wajib menyebut penggantinya. Bila penghapusannya
  direncanakan, sebut juga pemanggil yang tersisa dan kondisi
  penghapusannya, dengan disiplin yang sama seperti TODO.
- Perubahan yang bisa diamati konsumen luar, misalnya API, format
  tersimpan, konfigurasi, atau nama error yang persisten, dicatat saat
  perubahan itu dibuat, bukan ditunda ke persiapan rilis. Catatannya
  menyebut perilaku lama, perilaku baru, siapa yang terdampak, langkah
  migrasi, dan cara memastikan migrasi berhasil.

### Komentar turunan dan generated

- Komentar, katalog, snapshot, dan dokumentasi hasil generate adalah
  turunan. Sunting sumber pemiliknya, lalu regenerate turunannya dalam
  perubahan yang sama. Jangan menyunting hasil generate dengan tangan.
- Bila generator mengekstrak ringkasan dari prose pemiliknya, kalimat yang
  diekstrak harus lengkap berdiri sendiri di permukaan hasil generate.

### Supersesi Context Anchor

- Context Anchor yang digantikan keputusan baru tidak dibiarkan menumpuk.
  Klasifikasikan: tetap aktif bila rationale-nya masih mengikat keputusan
  masa depan, diarsipkan bila sejarahnya masih layak disimpan tapi tidak
  lagi memandu pekerjaan, atau dihapus bila hanya mencatat perubahan
  mekanis dan tidak mencegah kesalahan yang menggoda.
- Alternatif yang ditolak hanya dipertahankan bila ia tetap merupakan
  kesalahan yang menggoda dan anchor-nya menjelaskan kenapa ia kalah.

## Aturan Konflik

- **`PENTING` menang atas TODO dan PLACEHOLDER.** TODO yang meminta
  perubahan pada kode berpenanda `PENTING` tidak memberi izin untuk
  mengubahnya; berhenti dan minta persetujuan otoritas yang disebut.
- PLACEHOLDER di dalam blok `PENTING` berarti bagian itu sementara di
  dalam konteks yang final: ganti placeholder-nya, tapi hormati batas
  yang ditetapkan `PENTING`.
- Bila penanda bertentangan dengan kenyataan kode (mis. `PLACEHOLDER`
  pada logika yang sudah final, atau TODO untuk pekerjaan yang sudah
  selesai), penanda itu basi (F2/F3). Verifikasi kenyataannya dulu,
  lalu perbaiki penandanya — jangan mengikuti penanda yang salah.

## Penanda Lain (FIXME, HACK, NOTE, dan Sejenisnya)

Penanda di luar taksonomi ini tidak dibuat baru. Saat menyentuh kode yang
memuatnya, petakan ke taksonomi ini; jangan menulis ulang seluruh file
hanya untuk pemetaan.

| Penanda lama | Makna | Pemetaan |
|---|---|---|
| `FIXME` | bug yang diketahui pada kode yang seharusnya final | bukan placeholder; ubah menjadi `TODO(owner):` perbaikan bug |
| `HACK` | workaround sementara yang berjalan | C3: `PLACEHOLDER:` + TODO pendamping |
| `NOTE` | catatan penjelas | E2 bila menjelaskan makna; G1 bila menjelaskan alasan keputusan |
| `XXX` | tidak jelas | klarifikasi maksudnya, lalu petakan; jangan diteruskan |
| `WARNING` | peringatan | G2 `PENTING:` bila final dan krusial; selain itu E2/G1 |

## Padanan Lintas Bahasa

Contoh di dokumen ini memakai Python, tapi taksonominya berlaku umum.

| Konsep | Python | Kotlin | JavaScript / TypeScript |
|---|---|---|---|
| Stub (C1) | `raise NotImplementedError("...")` | `TODO("...")` — fungsi bawaan yang melempar `NotImplementedError`; ini stub di kode, bukan TODO marker di komentar | `throw new Error("... belum diimplementasikan")` |
| Comment placeholder (C2) | `pass` + `PLACEHOLDER:` | badan kosong / `Unit` + `PLACEHOLDER:` | badan kosong + `PLACEHOLDER:` |
| Kontrak (E1) | docstring | KDoc | JSDoc / TSDoc |
| Penanda komentar | `# TODO(owner): ...` | `// TODO(owner): ...` | `// TODO(owner): ...` |

## Contoh Penggunaan

> **Catatan:** teks dalam kurung seperti `(C1: ...)` hanyalah anotasi untuk
> mencocokkan kode dengan diagram. **Jangan ditulis di kode sungguhan.**
> Semua angka di contoh ini adalah nilai contoh teknis, bukan ketetapan
> layanan mana pun.

```python
import time
from collections.abc import Callable

# TODO(dev): ganti nama modul ini jadi webhook_retry.py setelah dirapikan
# TODO(dev): tambahkan unit test untuk semua fungsi di bawah
# (D2: TODO marker berdiri sendiri, tidak menempel pada placeholder)

# PENTING: batas percobaan kirim ulang untuk satu event.
# Menaikkannya memperpanjang retry storm saat penerima sedang tumbang;
# jangan diubah tanpa persetujuan pemilik layanan.
# (G2: emphasis comment pada konstanta penting — Context Anchor)
MAKS_PERCOBAAN = 5

JEDA_DASAR_DETIK = 1.0
JEDA_MAKS_DETIK = 60.0


def hitung_jeda_retry(percobaan: int, faktor_acak: float) -> float:
    """
    Hitung jeda sebelum percobaan kirim berikutnya.

    :param percobaan: nomor percobaan yang baru gagal, mulai dari 0
    :param faktor_acak: pengali jitter dari pemanggil, antara 0.5 dan 1.5
    :return: jeda dalam detik, tidak pernah melebihi JEDA_MAKS_DETIK
    """
    # PENTING (insiden 2026-11):
    # Cap JEDA_MAKS_DETIK diterapkan sebelum jitter, bukan sesudahnya.
    # Cap sesudah jitter pernah membuat ribuan pengirim bangun pada detik
    # yang sama dan menumbangkan penerima yang baru pulih.
    # Jangan diubah tanpa persetujuan pemilik layanan.
    # (G2: emphasis comment pada keputusan yang pernah jadi insiden —
    #  Context Anchor)
    jeda_eksponensial = min(
        JEDA_MAKS_DETIK,
        JEDA_DASAR_DETIK * (2**percobaan),
    )
    return jeda_eksponensial * faktor_acak


def kirim_webhook(
    url: str,
    payload: bytes,
    kunci_idempotensi: str,
    pengirim: Callable[[str, bytes, str], int],
    tidur: Callable[[float], None] = time.sleep,
) -> bool:
    """
    Kirim satu event webhook dengan retry untuk kegagalan sementara.

    Kontrak:
    - Status 2xx berarti terkirim dan fungsi mengembalikan True.
    - Status 4xx selain 429 adalah kegagalan permanen: tidak di-retry.
    - Status 429, 5xx, dan pengecualian dari pengirim di-retry sampai
      MAKS_PERCOBAAN, lalu fungsi mengembalikan False.
    - Fungsi ini tidak menyimpan event; penyimpanan adalah tugas pemanggil.

    :param url: alamat penerima webhook
    :param payload: badan event yang sudah diserialkan pemanggil
    :param kunci_idempotensi: kunci stabil milik event ini
    :param pengirim: fungsi kirim satu kali, mengembalikan status HTTP
    :param tidur: fungsi menunggu antar-percobaan, dapat diganti saat tes
    :return: True bila penerima mengakui event, False bila menyerah
    """
    # Fungsi ini mengirim webhook dengan alur:
    # 1. Coba kirim dengan kunci idempotensi milik event
    # 2. Berhenti pada sukses atau kegagalan permanen
    # 3. Tunggu sesuai jeda retry, lalu coba lagi sampai batas percobaan
    # (G3: function-level logic overview — Context Anchor)

    # TODO(dev): validasi url tujuan (skema dan host) — belum ditangani
    # (D2: TODO marker berdiri sendiri — fungsi ini sudah berfungsi,
    #  jadi bukan placeholder)

    batas_waktu = time.monotonic() + 300
    # batas_waktu memakai jam monotonik, bukan jam dinding, supaya
    # perubahan jam sistem tidak memperpanjang atau memotong retry.
    # (E2: inline explanatory comment — menjelaskan makna pilihan jam,
    #  bukan mengulang kode)

    for percobaan in range(MAKS_PERCOBAAN):
        try:
            # Kunci idempotensi yang sama dipakai di semua percobaan,
            # bukan dibuat ulang per percobaan, supaya penerima dapat
            # mengenali kiriman ulang dan tidak memproses event dua kali.
            # (G1: intent/rationale comment — Context Anchor)
            status = pengirim(url, payload, kunci_idempotensi)
        except OSError:
            status = 503

        if 200 <= status < 300:
            return True
        if 400 <= status < 500 and status != 429:
            return False
        if percobaan == MAKS_PERCOBAAN - 1:
            return False
        if time.monotonic() >= batas_waktu:
            return False

        tidur(hitung_jeda_retry(percobaan, faktor_acak=1.0))

    return False


_kunci_terkirim: set[str] = set()


def sudah_pernah_dikirim(kunci_idempotensi: str) -> bool:
    """
    Periksa apakah event dengan kunci ini sudah pernah terkirim.

    PLACEHOLDER: pemeriksaan ini sementara hanya melihat memori proses
    ini; jangan dipakai sebagai jaminan tidak dobel kirim antar-proses.

    :param kunci_idempotensi: kunci stabil milik event
    :return: True bila kunci tercatat di proses ini
    """
    # TODO(dev): ganti set memori dengan penyimpanan bersama setelah
    # penyimpanan event tersedia
    # (D1: TODO marker menempel pada placeholder di bawah)
    #
    # PLACEHOLDER: dedupe sementara di memori proses —
    # pengganti yang benar adalah penyimpanan bersama antar-proses,
    # karena restart atau proses lain tidak melihat set ini.
    # (C3: comment logic placeholder — kode berjalan dan menghasilkan
    #  jawaban yang tampak valid, tapi logikanya sementara)
    return kunci_idempotensi in _kunci_terkirim


def ekspor_metrik(nama: str, nilai: float) -> None:
    # TODO(dev): hubungkan ke pengumpul metrik setelah endpoint-nya tersedia
    # (D1: TODO marker menempel pada placeholder di bawah)
    #
    # PLACEHOLDER: ekspor metrik belum diimplementasikan —
    # nanti fungsi ini harus mengirim nama dan nilai ke pengumpul metrik.
    # (C2: comment placeholder — sinyal belum jadi hanya di komentar;
    #  hanya sah selama fungsi ini belum dipanggil dari jalur production)
    pass


def tandatangani_payload(payload: bytes, rahasia: bytes) -> str:
    # TODO(dev): implementasikan tanda tangan setelah skema provider final
    # (D1: TODO marker menempel pada stub di bawah)
    # (C1: stub / code placeholder — sinyal belum jadi ada di kode,
    #  yaitu NotImplementedError)
    raise NotImplementedError("tandatangani_payload belum diimplementasikan")
```

## Contoh yang Salah (Anti-pattern)

> Blok ini hanya perbandingan berupa **potongan ilustrasi**, bukan kode yang
> berjalan, dan **bukan bagian dari kode patokan di atas**.

```python
# --- F1: redundant comment (mengulang kode) ---

# SALAH (F1):
jeda = min(JEDA_MAKS_DETIK, JEDA_DASAR_DETIK * (2**percobaan))  # ambil nilai terkecil

# BENAR (E2: inline explanatory — menjelaskan makna yang tidak terlihat):
jeda = min(JEDA_MAKS_DETIK, JEDA_DASAR_DETIK * (2**percobaan))
# jeda di sini belum termasuk jitter; cap harus mendahului jitter.


# --- F2: salah penanda ---

# SALAH (F2: PLACEHOLDER dipakai pada logika yang sudah final):
# PLACEHOLDER: cap jeda maksimum 60 detik
JEDA_MAKS_DETIK = 60.0
# ↑ Membaca "PLACEHOLDER" membuat orang mengira batas ini masih sementara,
#   padahal nilainya final dan menaikannya berisiko retry storm.

# BENAR (G2: emphasis comment — final, krusial, jangan asal ubah):
# PENTING: cap jeda maksimum 60 detik; jangan dinaikkan tanpa
# persetujuan pemilik layanan.
JEDA_MAKS_DETIK = 60.0

# SALAH (F2: PENTING dipakai pada logika yang masih sementara):
# PENTING: dedupe memakai set di memori proses
return kunci_idempotensi in _kunci_terkirim
# ↑ Membaca "PENTING" membuat orang mengira dedupe ini sudah final,
#   padahal ia hilang saat restart dan tidak terlihat proses lain.

# BENAR (C3: comment logic placeholder — logika di bawahnya sementara):
# PLACEHOLDER: dedupe sementara di memori proses, penggantinya
# penyimpanan bersama antar-proses.
return kunci_idempotensi in _kunci_terkirim


# --- F3: komentar basi ---

# SALAH (F3: komentar tidak lagi sesuai kode setelah edit):
# Kegagalan permanen tetap di-retry sampai batas percobaan
if 400 <= status < 500 and status != 429:
    return False
# ↑ Komentarnya menggambarkan perilaku lama; kode sekarang berhenti.
#   Komentar basi lebih berbahaya daripada tidak ada komentar.

# BENAR: perbarui komentar dalam perubahan yang sama dengan kodenya,
# atau hapus komentarnya bila perilakunya sudah jelas dari kode.


# --- F5 + F7: placeholder tanpa TODO, TODO tanpa pemilik ---

# SALAH (F5: PLACEHOLDER tanpa TODO pendamping — akan terlupakan):
# PLACEHOLDER: dedupe sementara di memori proses
return kunci_idempotensi in _kunci_terkirim

# SALAH (F7: TODO tanpa pemilik dan kondisi selesai):
# TODO: perbaiki ini nanti

# BENAR (D1 + C3, lengkap dengan pemilik dan kondisi selesai):
# TODO(dev): ganti set memori dengan penyimpanan bersama setelah
# penyimpanan event tersedia
# PLACEHOLDER: dedupe sementara di memori proses, penggantinya
# penyimpanan bersama antar-proses.
return kunci_idempotensi in _kunci_terkirim
```

Anti-pattern lain yang tidak dicontohkan di atas:

- **F4** — menghapus Context Anchor saat refactor karena "komentarnya
  kepanjangan", atau mengubah alur retry tanpa memperbarui G3-nya.
- **F6** — memberi `PENTING:` pada hal biasa (nama variabel, format log)
  sampai penanda itu diabaikan pembaca.
- **F8** — menyalin rationale yang sama ke banyak tempat sampai salah satu
  salinannya basi. Kontrak lokal boleh diulang; rationale penuh satu rumah
  dan ditautkan dari tempat lain.
- **F9** — residu sesi: komentar yang menceritakan sesi penulisan, PR,
  review, atau perubahan ("dulu", "sekarang sudah tidak", "keputusan 7"),
  dan hedge tanpa penanda ("probably fine", "seharusnya cukup"). Tulis
  ulang sebagai keadaan sekarang yang bisa diverifikasi pembaca di HEAD;
  penundaan dipromosikan menjadi `TODO(owner):`. Rujukan yang bisa
  dirujuk di HEAD, seperti issue dan `TODO(name):`, dipertahankan.

## Pemetaan Kategori

| Kategori | Wujud di contoh ini |
|---|---|
| C1 stub | `tandatangani_payload` melempar `NotImplementedError` |
| C2 comment placeholder | `ekspor_metrik` berbadan `pass` |
| C3 logic placeholder | dedupe set memori di `sudah_pernah_dikirim` |
| D1 TODO menempel | TODO di atas ketiga placeholder di atas |
| D2 TODO berdiri sendiri | rename modul, unit test, validasi URL |
| E1 kontrak | docstring `kirim_webhook` dan `hitung_jeda_retry` |
| E2 inline explanatory | alasan jam monotonik untuk batas waktu |
| G1 intent/rationale | kunci idempotensi stabil antar-percobaan |
| G2 emphasis `PENTING:` | `MAKS_PERCOBAAN` dan cap sebelum jitter |
| G3 overview | alur tiga langkah di awal `kirim_webhook` |

## Checklist Sebelum Selesai Mengedit Kode

- [ ] Setiap `PLACEHOLDER:` baru punya TODO pendamping berisi pemilik,
      kondisi selesai, dan pengganti yang benar.
- [ ] Setiap TODO baru punya pemilik dan pekerjaan konkret; TODO yang
      pekerjaannya selesai sudah dihapus.
- [ ] Tidak ada placeholder baru yang terjangkau jalur production tanpa
      keputusan eksplisit; C2 yang terjangkau sudah dinaikkan ke C1 atau
      diimplementasikan.
- [ ] Context Anchor di kode yang disentuh tetap utuh, atau diperbarui
      dalam perubahan yang sama dengan alasan yang jelas.
- [ ] Kode berpenanda `PENTING:` tidak diubah tanpa persetujuan otoritas
      yang disebut di komentarnya.
- [ ] Docstring/kontrak (E1) dan function-level overview (G3) masih
      sesuai perilaku kode setelah edit.
- [ ] Tidak ada penanda baru di luar sintaks kanonis (`FIXME`, `HACK`,
      `Placeholder:`, `TODO` tanpa pemilik).
- [ ] Audit cepat pada file yang disentuh: cari `TODO\(`, `PLACEHOLDER:`,
      dan `PENTING`, lalu pastikan masing-masing masih benar.
- [ ] Kontrak wajib per lokasi sudah tertulis: API publik, fungsi batas,
      modul/kelas, invariant internal, kegagalan, dan tes yang tidak
      obvious; helper kecil tidak diberi docstring formalitas.
- [ ] Pemangkasan komentar tidak menghilangkan proposisi: aktor, kondisi,
      modalitas, jaminan negatif, pengecualian, ownership, dan konsekuensi
      tetap utuh.
- [ ] Setiap direktif tool dan catch kosong punya alasan yang benar dengan
      cakupan sesempit mungkin.
- [ ] Tidak ada residu sesi, hedge tanpa penanda, duplikasi rationale,
      klaim absolut tanpa penegakan dan tes, atau informasi non-publik di
      komentar dan contoh.
- [ ] Deprecated menyebut pengganti dan kondisi penghapusan; komentar
      turunan diregenerasi dari sumber pemiliknya, bukan disunting tangan.
