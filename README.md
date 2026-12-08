# Simulasi ARCane

Simulasi 3D interaktif **ARCane (Thermo-Radar AI Smart Cane IoT)**, tongkat pintar yang memberi tahu jenis dan letak bahaya kepada tunanetra lewat suhu dan getaran di gagang, sehingga telinga tetap bebas.

**[Coba simulasinya di sini](https://imaaachan.github.io/simulasi-arcane/)**

![Knalpot motor di kanan membuat sisi kanan gagang panas](preview.jpg)

Simulasi ini dibuat untuk menjelaskan konsep sebelum prototipe fisik dirakit. Proyek ini diikutkan dalam Kompetisi ADIKARA 2026, sub-divisi IoT, oleh Tim Es Teh Tawar, Universitas Telkom.

## Cara kerja ARCane

1. **Sensor** di tengah tongkat membaca bentuk, gerakan, dan suhu objek di depan.
2. **ML** mengenali jenisnya: orang, benda panas, rintangan atas, benda diam, atau lubang.
3. **Gagang** berubah suhu di sisi kiri, tengah, atau kanan, sesuai letak objek.
4. **IoT** mengirim lokasi dan SOS ke ponsel keluarga, serta memilih rute yang lebih sepi.

### Arti sinyal gagang

| Sinyal | Artinya | Yang dilakukan |
|---|---|---|
| Panas berdenyut di satu sisi | Kompor atau knalpot di sisi itu | Menjauh |
| Hangat di satu sisi | Orang di sisi itu, makin dekat makin hangat | Geser atau berhenti |
| Dingin di satu sisi | Benda diam di sisi itu | Geser ke sisi lain |
| Dingin di tengah dan getar cepat | Palang atau dahan setinggi kepala | Membungkuk |
| Dingin di semua sisi dan getar penuh | Lubang di depan | Berhenti, lalu memutar |
| Hangat pelan berirama | Petunjuk arah dari peta | Belok ke sisi yang hangat |

## Kontrol

| Tombol | Fungsi |
|---|---|
| `W` `A` `S` `D` atau panah | Berjalan |
| `Shift` | Jalan cepat |
| Mouse | Memutar kamera. Klik dunia 3D untuk mulai, `Esc` untuk melepas |
| `Q` / `E` | Memutar kamera dengan keyboard |
| `C` | Membungkuk |
| `B` | Mode tunanetra (layar gelap) |
| `J` | Menjatuhkan atau mengambil tongkat, untuk mencoba SOS |
| `N` | Siang atau malam |
| `M` | Suara nyala atau mati |
| `R` | Mengulang |

Di HP, pakai tuas bulat untuk berjalan dan geser layar untuk memutar kamera. Headphone disarankan, karena suara terdengar dari kiri atau kanan sesuai letaknya.

## Skenario

| Skenario | Panjang |
|---|---|
| Latihan, dengan penjelasan tiap sinyal | 50 m |
| Cari rute sepi | 66 m, lebih jauh kalau memutar |
| Palang portal dan dahan | 50 m |
| Kompor dan knalpot panas | 60 m |
| Pasar ramai | 60 m |
| Lubang trotoar | 50 m |
| Rute lengkap | 110 m |

Setiap skenario bisa dicoba dengan tongkat biasa, tongkat ultrasonik, dan ARCane untuk dibandingkan.

## Menjalankan di komputer sendiri

Unduh `index.html`, lalu klik dua kali. Tidak perlu instalasi, tetapi perlu internet untuk memuat Three.js.

## Mengubah simulasi

Semua kode ada di `index.html`.

| Yang diubah | Cari di kode |
|---|---|
| Jangkauan sensor, suhu, kecepatan | `const CONFIG` |
| Rintangan, orang, panjang rute | `const SKENARIO` |
| Jenis benda baru | `const BUAT` |
| Volume suara | `const VOL` |

## Teknologi

- [Three.js](https://threejs.org/) r128 untuk dunia 3D
- Ray-casting untuk meniru radar dan sensor termal 8×8
- Jaringan saraf kecil (8 masukan, 12 neuron, 5 kelas) yang berjalan di browser
- Web Audio API untuk semua efek suara
- HTML, CSS, dan JavaScript tanpa proses build

## Batasan

- Simulasi ini menjelaskan konsep. **Hasilnya bukan bukti akurasi alat.**
- Model ML dilatih dari data simulasi dan belum diuji di lapangan. Persentase di layar adalah tingkat keyakinan model, bukan akurasi.
- Jangkauan sensor mengikuti target di proposal (radar ±45° sampai 8 m, termal sampai 5 m). Prototipe fisik bisa berbeda.
- Pantulan sinyal, hujan, dan gangguan antar-sensor belum dimodelkan.
- Peta, kepadatan jalan, dan ponsel keluarga adalah data simulasi. Tidak ada lokasi atau pesan sungguhan yang dikirim.
