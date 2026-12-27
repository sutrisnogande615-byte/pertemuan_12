# Praktikum 12: Binary Heap, Heap Sort, dan Priority Queue

## Identitas Mahasiswa

- Nama: sutrisno gande
- NIM: 250403010013
- Kelas: (A)
- Mata Kuliah: INF105 Struktur Data

## Cara Menjalankan

```bash
python praktikum_12.py
python -m unittest test_praktikum_12.py
```

## Output Program
![alt text](image.png)
![alt text](image-1.png)

## Jawaban Analisis

### 1. Mengapa Binary Heap ideal direpresentasikan dengan Array 1D?

Binary Heap selalu berbentuk *complete binary tree*: semua level terisi penuh,
kecuali mungkin level terakhir yang diisi dari kiri ke kanan. Karena itu,
node dapat disimpan berurutan per level di array tanpa celah kosong.

Hubungan antar node cukup dihitung dari indeks (0-based):

- parent = `(i - 1) // 2`
- anak kiri = `2 * i + 1`
- anak kanan = `2 * i + 2`

Keuntungannya:

- Hemat memori karena tidak perlu pointer `left`, `right`, atau `parent`.
- Akses parent dan anak berlangsung O(1).
- Data tersimpan berdekatan (pada list Python, yang berdekatan adalah
  referensinya), sehingga lebih ramah cache daripada node yang tersebar.
- Posisi elemen baru selalu di akhir array, dan tinggi tree tetap
  O(log N), sehingga `insert` dan `extract` berjalan O(log N).

BST tidak dijamin berbentuk *complete*. Jika disimpan dalam array, tree yang
miring akan menyisakan banyak slot kosong, sehingga lebih cocok memakai
pointer.

### 2. Trace Max-Heap: insert(95) lalu extract_max()

Array awal: `[90, 80, 70, 30, 10, 60, 50]`

**insert(95), proses heapify up**

| Langkah | Aksi | Isi Array |
|---|---|---|
| 1 | Tambahkan 95 di akhir (indeks 7) | `[90, 80, 70, 30, 10, 60, 50, 95]` |
| 2 | 95 > 30 (parent indeks 3), tukar | `[90, 80, 70, 95, 10, 60, 50, 30]` |
| 3 | 95 > 80 (parent indeks 1), tukar | `[90, 95, 70, 80, 10, 60, 50, 30]` |
| 4 | 95 > 90 (parent indeks 0), tukar | `[95, 90, 70, 80, 10, 60, 50, 30]` |

**extract_max(), proses heapify down**

| Langkah | Aksi | Isi Array |
|---|---|---|
| 1 | Simpan 95, lalu pop elemen terakhir (30) | `[95, 90, 70, 80, 10, 60, 50]` |
| 2 | Pindahkan 30 ke root | `[30, 90, 70, 80, 10, 60, 50]` |
| 3 | Anak terbesar 90, tukar (indeks 0 dan 1) | `[90, 30, 70, 80, 10, 60, 50]` |
| 4 | Anak terbesar 80, tukar (indeks 1 dan 3) | `[90, 80, 70, 30, 10, 60, 50]` |

Indeks 3 tidak memiliki anak, sehingga proses berhenti. Nilai yang
dikembalikan adalah **95**, dan array kembali seperti semula.

### 3. Mengapa menyertakan `self._counter` dalam tuple?

Python membandingkan tuple dari elemen pertama. Jika sama, perbandingan
berlanjut ke elemen berikutnya. `self._counter` bernilai unik dan selalu naik,
sehingga tugas dengan prioritas sama dikeluarkan sesuai urutan masuk (FIFO),
dan perbandingan tidak pernah sampai ke `task_name`.

Tanpa `self._counter`, tuple `(priority, task_name)` dengan prioritas sama
akan dibandingkan berdasarkan nama tugas secara leksikografis. Contohnya,
`"Handle Memory Fault"` akan keluar lebih dulu daripada
`"Interrupt Keyboard"` karena huruf H sebelum I, padahal
`"Interrupt Keyboard"` masuk lebih dulu.

Selain itu, jika data tugas berupa objek yang tidak bisa dibandingkan
(misalnya `dict` atau objek kelas tanpa `__lt__`), dua prioritas yang sama
akan memicu `TypeError`.


