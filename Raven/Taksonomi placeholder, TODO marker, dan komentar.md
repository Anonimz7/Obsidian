# Taksonomi Placeholder, TODO Marker, dan Komentar

Dokumen ini adalah patokan klasifikasi placeholder, TODO marker, dan
komentar dalam kode. Sejak 2026-12-25 dokumen ini diterapkan secara global
sebagai skill koding `coding_placeholder_comments` untuk semua pekerjaan
koding, kecuali bila pengguna atau aturan proyek yang sedang dikerjakan
menentukan lain.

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

    A --> G["Context Anchor<br/>(kontrak konteks, bukan placeholder)"]
    G --> G1["Intent / rationale comment<br/>(kenapa kode ditulis begitu)"]
    G --> G2["Emphasis comment<br/>(rumus / nilai krusial)<br/>penanda: PENTING"]
    G --> G3["Function-level logic overview<br/>(alur keseluruhan, di awal fungsi)"]

    A --> F["Anti-pattern"]
    F --> F1["Redundant comment"]
    F --> F2["Salah penanda"]
    F --> F3["Komentar basi<br/>(tidak sesuai kode lagi)"]
    F --> F4["Context Anchor dihapus /<br/>tidak diperbarui saat refactor"]
    F --> F5["Placeholder tanpa TODO<br/>atau lolos ke production"]
    F --> F6["Inflasi PENTING"]
    F --> F7["TODO tanpa pemilik /<br/>kondisi selesai"]

    classDef placeholder fill:#e7f1ff,stroke:#3b82f6,color:#000
    classDef context fill:#e8f5e9,stroke:#2e7d32,color:#000
    classDef anti fill:#fdecea,stroke:#c62828,color:#000

    class C,C1,C2,C3 placeholder
    class G,G1,G2,G3 context
    class F,F1,F2,F3,F4,F5,F6,F7 anti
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
| G1 Intent / rationale comment | tanpa penanda khusus | menjelaskan **alasan keputusan**: kenapa cara ini, kenapa bukan cara lain, trade-off-nya | final | jangan dihapus/diubah maknanya tanpa memahami alasannya |
| G2 Emphasis comment | `PENTING:` | rumus, konstanta, atau keputusan krusial; menyebut alasan dan otoritas persetujuan | final, krusial | berhenti; jangan ubah tanpa persetujuan yang disebut |
| G3 Function-level logic overview | tanpa penanda khusus, di awal fungsi | ringkasan alur keseluruhan fungsi, biasanya bernomor | mengikuti alur fungsi | perbarui setiap alur fungsi berubah |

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
  G3 dikenali dari posisinya (awal fungsi, setelah docstring, merangkum
  alur keseluruhan). G1 dikenali dari isinya (alasan, trade-off,
  alternatif yang ditolak, riwayat keputusan). **Bila ragu apakah sebuah
  komentar adalah Context Anchor, perlakukan sebagai Context Anchor.**
- **Placeholder vs bukan** — apakah penulisnya menyatakan kode ini belum
  final? Tanpa pernyataan itu, kode dianggap final, dan kekurangan yang
  ditemukan dicatat sebagai TODO (D2) atau bug, bukan placeholder.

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

```python
# TODO(dev): ganti nama modul ini jadi pajak.py setelah dirapikan
# TODO(dev): tambahkan unit test untuk semua fungsi di bawah
# (D2: TODO marker berdiri sendiri, tidak menempel pada placeholder)

# PENTING: nilai PTKP untuk status TK/0 (tidak kawin, tanpa tanggungan).
# Jangan diubah tanpa persetujuan tim pajak.
# (G2: emphasis comment pada konstanta penting — Context Anchor)
PTKP_TK0 = 54_000_000


def hitung_pajak(penghasilan: float, ptkp: float = PTKP_TK0) -> float:
    """
    Menghitung pajak penghasilan progresif sederhana.

    :param penghasilan: penghasilan bruto setahun (dalam rupiah)
    :param ptkp: penghasilan tidak kena pajak (default PTKP_TK0)
    :return: jumlah pajak terutang (dalam rupiah)
    """
    # Fungsi ini menghitung pajak dengan alur:
    # 1. Kurangi penghasilan dengan PTKP
    # 2. Tentukan bracket pajak berdasarkan penghasilan kena pajak
    # 3. Hitung pajak per bracket, lalu jumlahkan
    # (G3: function-level logic overview — Context Anchor)

    pkp = _hitung_pkp(penghasilan, ptkp)

    # PENTING (insiden 2025-03):
    # PKP <= 0 harus mengembalikan 0, bukan dilanjutkan ke perhitungan bracket.
    # Pernah terjadi PKP negatif menghasilkan pajak negatif dan laporan
    # kelebihan bayar palsu. Jangan diubah tanpa persetujuan tim pajak.
    # (G2: emphasis comment pada keputusan yang pernah jadi insiden —
    #  Context Anchor)
    if pkp <= 0:
        return 0.0

    # PENTING: tarif di bawah mengikuti UU HPP 2021 —
    # jangan diubah tanpa persetujuan tim pajak.
    # Setiap angka pertama adalah LEBAR bracket, bukan batas atas kumulatif.
    # (G2: emphasis comment — Context Anchor)
    tarif = [
        (60_000_000, 0.05),
        (190_000_000, 0.15),       # 250 jt - 60 jt
        (250_000_000, 0.25),       # 500 jt - 250 jt
        (4_500_000_000, 0.30),     # 5 M - 500 jt
        (float("inf"), 0.35),
    ]

    # Dihitung per bracket, bukan tarif tertinggi ke seluruh PKP,
    # supaya bagian penghasilan di bracket bawah tetap kena tarif bawah.
    # (G1: intent/rationale comment — Context Anchor)
    total = 0.0
    sisa = pkp
    for lebar, persen in tarif:
        if sisa <= 0:
            break
        kena = min(sisa, lebar)
        total += kena * persen  # kena = bagian PKP yang jatuh di bracket ini
        # (E2: inline explanatory comment — menjelaskan makna variabel,
        #  bukan mengulang kode)
        sisa -= kena

    return total


def _hitung_pkp(penghasilan: float, ptkp: float) -> float:
    # TODO(dev): validasi input negatif — belum ditangani
    # (D2: TODO marker berdiri sendiri — fungsi ini sudah berfungsi,
    #  jadi bukan placeholder)
    return penghasilan - ptkp


def lapor_pajak(penghasilan: float) -> None:
    # TODO(dev): hubungkan ke API DJP setelah kredensial tersedia
    # (D1: TODO marker menempel pada placeholder di bawah)
    #
    # PLACEHOLDER: laporan pajak belum diimplementasikan —
    # nanti fungsi ini harus mengirim data ke DJP via API.
    # (C2: comment placeholder — sinyal belum jadi hanya di komentar;
    #  hanya sah selama fungsi ini belum dipanggil dari jalur production)
    pass


def hitung_denda(penghasilan: float, hari_terlambat: int) -> float:
    # TODO(dev): implementasikan rumus denda setelah ketentuannya final
    # (D1: TODO marker menempel pada stub di bawah)
    # (C1: stub / code placeholder — sinyal belum jadi ada di kode,
    #  yaitu NotImplementedError)
    raise NotImplementedError("hitung_denda belum diimplementasikan")


def hitung_pajak_final(penghasilan: float) -> float:
    """
    Menghitung pajak final (versi sederhana).

    PLACEHOLDER: tarif flat 10% di bawah ini sementara dan bukan tarif
    sebenarnya; jangan dipakai untuk laporan resmi.

    :param penghasilan: penghasilan bruto setahun
    :return: pajak final
    """
    # TODO(dev): ganti tarif flat dengan tarif final setelah ketentuannya terbit
    # (D1: TODO marker menempel pada placeholder di bawah)
    #
    # PLACEHOLDER: untuk sementara pakai tarif flat 10% —
    # bukan tarif sebenarnya, hanya placeholder logika.
    # (C3: comment logic placeholder — penanda sengaja dibedakan
    #  dari "PENTING:" milik Context Anchor)
    return penghasilan * 0.10
```

## Contoh yang Salah (Anti-pattern)

> Blok ini hanya perbandingan berupa **potongan ilustrasi**, bukan kode yang
> berjalan, dan **bukan bagian dari kode patokan di atas**.

```python
# --- F1: redundant comment (mengulang kode) ---

# SALAH (F1):
total += kena * persen  # tambahkan kena * persen ke total

# BENAR (E2: inline explanatory — menjelaskan makna yang tidak terlihat):
total += kena * persen  # kena = bagian PKP yang jatuh di bracket ini


# --- F2: salah penanda ---

# SALAH (F2: PLACEHOLDER dipakai pada logika yang sudah final):
# PLACEHOLDER: tarif mengikuti UU HPP 2021
tarif = [(60_000_000, 0.05), (190_000_000, 0.15)]
# ↑ Membaca "PLACEHOLDER" membuat orang mengira ini masih sementara,
#   padahal angkanya sudah final dan tidak boleh diubah.

# BENAR (G2: emphasis comment — final, krusial, jangan asal ubah):
# PENTING: tarif di bawah mengikuti UU HPP 2021 —
# jangan diubah tanpa persetujuan tim pajak.
tarif = [(60_000_000, 0.05), (190_000_000, 0.15)]
# ↑ Membaca "PENTING" membuat orang berhenti dan paham ini final.

# SALAH (F2: PENTING dipakai pada logika yang masih sementara):
# PENTING: pakai tarif flat 10%
return penghasilan * 0.10
# ↑ Membaca "PENTING" membuat orang mengira tarif flat ini sudah final.

# BENAR (C3: comment logic placeholder — logika di bawahnya sementara):
# PLACEHOLDER: sementara tarif flat 10%, bukan tarif sebenarnya.
return penghasilan * 0.10


# --- F3: komentar basi ---

# SALAH (F3: komentar tidak lagi sesuai kode setelah edit):
# PKP negatif dikembalikan sebagai 0
return max(pkp, 0.0) * tarif_tertinggi
# ↑ Komentarnya menggambarkan perilaku lama; kode sekarang melakukan
#   hal lain. Komentar basi lebih berbahaya daripada tidak ada komentar.

# BENAR: perbarui komentar dalam perubahan yang sama dengan kodenya,
# atau hapus komentarnya bila perilakunya sudah jelas dari kode.


# --- F5 + F7: placeholder tanpa TODO, TODO tanpa pemilik ---

# SALAH (F5: PLACEHOLDER tanpa TODO pendamping — akan terlupakan):
# PLACEHOLDER: tarif flat sementara
return penghasilan * 0.10

# SALAH (F7: TODO tanpa pemilik dan kondisi selesai):
# TODO: perbaiki ini nanti

# BENAR (D1 + C3, lengkap dengan pemilik dan kondisi selesai):
# TODO(dev): ganti tarif flat dengan tarif final setelah ketentuannya terbit
# PLACEHOLDER: sementara tarif flat 10%, bukan tarif sebenarnya.
return penghasilan * 0.10
```

Anti-pattern lain yang tidak dicontohkan di atas:

- **F4** — menghapus Context Anchor saat refactor karena "komentarnya
  kepanjangan", atau mengubah alur fungsi tanpa memperbarui G3-nya.
- **F6** — memberi `PENTING:` pada hal biasa (nama variabel, format
  tampilan) sampai penanda itu diabaikan pembaca.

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
