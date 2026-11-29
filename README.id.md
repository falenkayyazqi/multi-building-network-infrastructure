# Infrastruktur Jaringan Multi-Gedung

Simulasi jaringan menggunakan Cisco Packet Tracer untuk menghubungkan empat gedung melalui jaringan core terpusat. Desain ini menerapkan segmentasi VLAN, inter-VLAN routing dengan Router-on-a-Stick, DHCP terpusat, LACP EtherChannel, dan port security pada access port.

Proyek ini dibuat sebagai tugas akademik mata kuliah Manajemen Jaringan Komputer.

- **Simulator:** Cisco Packet Tracer
- **File simulasi:** [`simulation/multi-building-network.pkt`](simulation/multi-building-network.pkt)
- **Dokumentasi konfigurasi:** [`docs/router-switch-cli-configuration.pdf`](docs/router-switch-cli-configuration.pdf)
- **Bukti pengujian koneksi:** [`docs/connectivity-test-results.pdf`](docs/connectivity-test-results.pdf)
- **English version:** [README.md](README.md)

## 1. Gambaran Jaringan

Gedung A berfungsi sebagai core/data center. Router A menangani inter-VLAN routing dan DHCP terpusat. Switch A terhubung ke switch di Gedung B, C, dan D menggunakan LACP EtherChannel. Setiap gedung memiliki VLAN LAN sendiri, sedangkan perangkat wireless menggunakan VLAN terpisah.

### Komponen utama

| Komponen | Fungsi |
|---|---|
| Router A (Cisco 1941) | Inter-VLAN routing dan DHCP terpusat |
| Switch A (Cisco 2960) | Core switch yang terhubung ke Router A dan switch gedung lain |
| Switch B, C, dan D (Cisco 2960) | Switch untuk masing-masing gedung |
| Access point A-D | Akses wireless di setiap gedung |
| PC dan laptop | Perangkat client kabel dan wireless |

## 2. Pembagian VLAN dan IP Address

Data berikut diambil dari konfigurasi subinterface Router A dan DHCP pool.

| VLAN | Segmen jaringan | Subnet | Default gateway |
|---:|---|---|---|
| 10 | LAN Gedung A | `192.168.3.0/24` | `192.168.3.1` |
| 20 | LAN Gedung B | `10.12.3.0/24` | `10.12.3.1` |
| 30 | LAN Gedung C | `10.10.3.0/24` | `10.10.3.1` |
| 40 | LAN Gedung D | `10.20.3.0/24` | `10.20.3.1` |
| 50 | Jaringan wireless | `20.3.0.0/23` | `20.3.0.1` |

## 3. Fitur yang Diterapkan

- **Segmentasi VLAN:** Memisahkan LAN untuk empat gedung dan menyediakan VLAN khusus wireless.
- **802.1Q trunking:** Membawa VLAN yang diperlukan melalui link antar-switch dan router.
- **Router-on-a-Stick:** Router A menjadi gateway setiap VLAN melalui subinterface.
- **DHCP terpusat:** Router A menyediakan DHCP pool untuk empat LAN gedung dan jaringan wireless.
- **LACP EtherChannel:** Tiga kelompok port-channel menghubungkan switch antar-gedung.
- **Port security:** Access port yang dikonfigurasi menggunakan sticky MAC learning dengan batas maksimum tiga MAC address.
- **Pengamanan port kosong:** Port switch yang tidak digunakan dinonaktifkan secara administratif.
- **Wireless:** Jaringan menggunakan SSID `NET_OFFICE` dengan WPA2-PSK. Key lab tidak dicantumkan di repository.

## 4. Verifikasi

Dokumentasi pengujian yang disertakan mencakup:

- Koneksi laptop wireless ke gateway VLAN 50.
- Pemberian IP address otomatis melalui DHCP.
- Koneksi antara client wireless dan perangkat LAN antar-gedung.
- Koneksi PC LAN ke gateway masing-masing gedung.
- Koneksi antar-PC dalam VLAN yang sama.

Bukti pengujian tersedia di [`docs/connectivity-test-results.pdf`](docs/connectivity-test-results.pdf).

## 5. Struktur Repository

```text
multi-building-network-infrastructure/
├── README.md
├── README.id.md
├── simulation/
│   └── multi-building-network.pkt
└── docs/
    ├── router-switch-cli-configuration.pdf
    └── connectivity-test-results.pdf
```

## 6. Membuka Simulasi

1. Instal Cisco Packet Tracer 8.2.2 atau versi yang kompatibel.
2. Unduh `simulation/multi-building-network.pkt`.
3. Buka file tersebut menggunakan Packet Tracer.
4. Periksa topologi, konfigurasi perangkat, VLAN, EtherChannel, dan konektivitas end device.
5. Jalankan kembali skenario pengujian yang didokumentasikan.

File `.pkt` merupakan file simulasi utama. PDF digunakan sebagai dokumentasi konfigurasi dan hasil pengujian.

## 7. Catatan

- Proyek ini merupakan simulasi akademik, bukan implementasi jaringan siap produksi.
- Wireless key dan identitas mahasiswa tidak disertakan dalam repository public.
- File presentasi asli dan XML export perlu diperiksa serta disanitasi sebelum dipublikasikan. XML export menyimpan wireless key dalam teks yang dapat dibaca, sementara presentasi memuat identitas anggota kelompok.
- Desain ini tidak diklaim telah melalui security audit untuk penggunaan produksi.
