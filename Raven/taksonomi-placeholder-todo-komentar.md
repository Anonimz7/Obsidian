# Taksonomi Placeholder, TODO Marker, dan Komentar

## Diagram

```mermaid
flowchart TD
    A["Skeleton programming"]
    A --> B["Skeleton code"]
    B --> C["Placeholder<br/>(payung)"]
    B --> D["TODO marker<br/>(ortogonal)"]

    C --> C1["Stub / code placeholder<br/>(sinyal di kode)"]
    C --> C2["Comment placeholder<br/>(sinyal hanya di komentar:<br/>bagian belum diisi)"]
    C --> C3["Comment logic placeholder<br/>(logika masih sementara)<br/>penanda: PLACEHOLDER"]

    D --> D1["menempel pada placeholder"]
    D --> D2["berdiri sendiri"]
    D1 -. menempel pada .-> C

    A --> E["Komentar dokumentasi/penjelas<br/>(bukan placeholder)"]
    E --> E1["Docstring / contract comment"]
    E --> E2["Inline explanatory comment"]

    E --> G["Context Anchor<br/>(kontrak konteks)"]
    G --> G1["Intent / rationale comment<br/>(kenapa kode ditulis begitu)"]
    G --> G2["Emphasis comment<br/>(rumus / nilai krusial)<br/>penanda: PENTING"]
    G --> G3["Function-level logic overview<br/>(alur keseluruhan, di awal fungsi)"]

    G --> H["Mengikat manusia & AI:<br/>jangan ubah / hapus / tambah<br/>tanpa memahami konteks"]
    G --> I["Wajib pada: rumus krusial,<br/>konstanta penting, keputusan<br/>yang pernah jadi insiden"]
    G --> J["Aturan pembaruan:<br/>PENTING tidak diubah AI,<br/>laporkan dan tunggu persetujuan<br/>(lihat bagian Aturan Memperbarui Komentar)"]

    A --> F["Anti-pattern"]
    F --> F1["Redundant comment"]
    F --> F2["Salah penanda<br/>(PLACEHOLDER pada logika final,<br/>atau PENTING pada logika sementara)"]

    classDef placeholder fill:#e7f1ff,stroke:#3b82f6,color:#000
    classDef context fill:#e8f5e9,stroke:#2e7d32,color:#000
    classDef aturan fill:#fff3cd,stroke:#b58900,color:#000
    classDef anti fill:#fdecea,stroke:#c62828,color:#000

    class C,C1,C2,C3 placeholder
    class G,G1,G2,G3 context
    class H,I,J aturan
    class F,F1,F2 anti
```

> **Legenda warna:**
> - 🔵 **Biru** — Placeholder (istilah payung + turunannya)
> - 🟢 **Hijau** — Context Anchor (kontrak konteks)
> - 🟡 **Kuning** — Aturan (mengikat manusia & AI)
> - 🔴 **Merah** — Anti-pattern
> - ⚪ **Tanpa warna** — struktur umum

## Aturan Memperbarui Komentar

Berlaku untuk manusia dan AI agent.

1. **Ubah kode di bawah anchor, perbarui komentarnya dalam perubahan yang sama.** Komentar tidak boleh dibiarkan basi.
2. **Komentar `PENTING` tidak diubah atau dihapus oleh AI.** Kalau dianggap salah atau usang, laporkan dan usulkan perubahannya, lalu tunggu persetujuan manusia.
3. **Kalau kode dan anchor bertentangan, jangan menyamakan keduanya diam-diam.** Laporkan pertentangannya.
4. **Hapus `TODO` dan `PLACEHOLDER` hanya saat benar-benar selesai**, dalam perubahan yang menyelesaikannya.
5. **Komentar biasa (E1, E2) boleh diperbarui bebas**, selama tetap menjelaskan hal yang tidak terlihat dari kode.

> **Catatan:** "memahami konteks" (node H) adalah syarat minimum untuk menyentuh
> Context Anchor. Bila komentarnya menyebut persetujuan pihak tertentu
> (misalnya tim pajak), **persetujuan itu tetap wajib** dan tidak digantikan
> oleh pemahaman.

## Contoh Penggunaan

> **Catatan:** teks dalam kurung seperti `(C1: ...)` hanyalah anotasi untuk
> mencocokkan kode dengan diagram. **Jangan ditulis di kode sungguhan.**

```python
# TODO(dev): ganti nama modul ini jadi pajak.py setelah dirapikan
# TODO(dev): tambahkan unit test untuk semua fungsi di bawah
# (D2: TODO marker berdiri sendiri, tidak menempel pada placeholder)

# PENTING: nilai PTKP untuk status TK/0 (tidak kawin, tanpa tanggungan).
# Jangan diubah tanpa persetujuan tim pajak.
# (emphasis comment pada konstanta penting — Context Anchor, aturan node I)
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
    # (function-level logic overview — Context Anchor)

    pkp = _hitung_pkp(penghasilan, ptkp)

    # PENTING (insiden 2025-03):
    # PKP <= 0 harus mengembalikan 0, bukan dilanjutkan ke perhitungan bracket.
    # Pernah terjadi PKP negatif menghasilkan pajak negatif dan laporan
    # kelebihan bayar palsu. Jangan diubah tanpa persetujuan tim pajak.
    # (emphasis comment pada keputusan yang pernah jadi insiden — Context
    #  Anchor, aturan node I)
    if pkp <= 0:
        return 0.0

    # PENTING: tarif di bawah mengikuti UU HPP 2021 —
    # jangan diubah tanpa persetujuan tim pajak.
    # Setiap angka pertama adalah LEBAR bracket, bukan batas atas kumulatif.
    # (emphasis comment — Context Anchor)
    tarif = [
        (60_000_000, 0.05),
        (190_000_000, 0.15),       # 250 jt - 60 jt
        (250_000_000, 0.25),       # 500 jt - 250 jt
        (4_500_000_000, 0.30),     # 5 M - 500 jt
        (float("inf"), 0.35),
    ]

    # kita hitung per bracket supaya tarif progresif benar
    # (intent/rationale comment — Context Anchor)
    total = 0.0
    sisa = pkp
    for lebar, persen in tarif:
        if sisa <= 0:
            break
        kena = min(sisa, lebar)
        total += kena * persen  # kena = bagian PKP yang jatuh di bracket ini
        # (inline explanatory comment — menjelaskan makna variabel,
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
    # Belum diimplementasikan: laporan pajak belum dikirim ke mana pun.
    # Nanti fungsi ini harus mengirim data ke DJP via API.
    # (C2: comment placeholder — sinyal belum jadi hanya di komentar)
    pass


def hitung_denda(penghasilan: float, hari_terlambat: int) -> float:
    # Stub: signature sudah benar, tapi logika belum ada.
    # (C1: stub / code placeholder — sinyal belum jadi ada di kode,
    #  yaitu NotImplementedError)
    raise NotImplementedError("hitung_denda belum diimplementasikan")


def hitung_pajak_final(penghasilan: float) -> float:
    """
    Menghitung pajak final (versi sederhana).

    :param penghasilan: penghasilan bruto setahun
    :return: pajak final
    """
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
```
