# `ecg_conv_pool` — Standalone Verilog-2001 Subsystem (RTL-to-GDSII)

Repositori mandiri untuk tugas individu mata kuliah **ACK3DAB3 — Aplikasi Sistem Digital** (S1 Teknik Komputer, Universitas Telkom).

- **Penulis / Pemilik:** Firdaus Arif Ramadhani (`101032300131`)
- **Sumber asal modul:** `src/ecg_conv_pool.sv` pada proyek tim [fxrdhan/ecg-1dcnn-asic](https://github.com/fxrdhan/ecg-1dcnn-asic) (*Low-Power INT8 1D-CNN Hardware Accelerator for ECG Heartbeat Classification*)
- **Fungsi:** Fused MaxPool1D *running comparator* dan *register file feature map* ter-*pool* (`16 × 8-bit` INT8, standar IEEE 1364-2001), memangkas kebutuhan *flip-flop* **7×** dibandingkan menyimpan *feature map* mentah (`16` vs `112` elemen INT8 untuk `POOL_SIZE = 7`).
- **Antarmuka port:** `clk`, `rst_n`, `clr_en`, `pool_init`, `pool_update`, `pool_commit`, `wr_idx[3:0]`, `conv_val_in[7:0]`, `rd_idx[3:0]` (*input*); `rd_data[7:0]`, `pool_max_dbg[7:0]` (*output*) — total 11 port (38 bit).

## Struktur Repositori

```text
.
├── src/
│   └── ecg_conv_pool.v              # RTL mandiri Verilog-2001 (92 baris)
├── tb/
│   ├── tb_ecg_conv_pool.v           # Self-checking testbench (332 baris)
│   ├── tb_ecg_conv_pool.vcd         # Waveform hasil simulasi Icarus Verilog
│   └── ecg_conv_pool.gtkw           # Preset sinyal GTKWave
├── fpga/
│   ├── ecg_conv_pool.{qpf,qsf,sdc}  # Proyek Quartus Prime Lite 25.1 (Cyclone V)
│   └── reports/                     # Laporan kurasi map, fit, flow, dan STA
├── librelane/
│   ├── config.json                  # Konfigurasi RTL-to-GDSII LibreLane (Sky130a)
│   ├── constraints.sdc              # SDC 50 MHz (CLOCK_PERIOD = 20.0 ns)
│   └── signoff_sky130a/             # GDS, DRC, LVS, STA 9-corner, power, dan metrics
├── Laporan_ecg_conv_pool_101032300131.pdf  # Laporan tugas individu final (PDF)
└── scripts/
    ├── verify.sh                    # Skrip verifikasi & inspeksi (macOS/Linux/WSL2)
    └── verify.ps1                   # Skrip verifikasi & inspeksi (Windows PowerShell)
```

## 1. Simulasi Fungsional & Lint (Icarus Verilog + Verilator)

```bash
cd tb
iverilog -g2001 -Wall -o tb_ecg_conv_pool.vvp ../src/ecg_conv_pool.v tb_ecg_conv_pool.v
vvp tb_ecg_conv_pool.vvp
rm -f tb_ecg_conv_pool.vvp

# Opsional: buka waveform dengan GTKWave atau Surfer
gtkwave tb_ecg_conv_pool.vcd ecg_conv_pool.gtkw
# atau: surfer tb_ecg_conv_pool.vcd

# Lint statis dari root repositori
cd ..
verilator --lint-only -Wall --top-module ecg_conv_pool src/ecg_conv_pool.v
```

Hasil terverifikasi: **`PASS: tb_ecg_conv_pool (99/99 checks, 0 errors)`** dengan `0` *error* dan `0` *warning* pada `iverilog -g2001 -Wall` (Icarus Verilog 13.0) serta `verilator --lint-only -Wall` (Verilator 5.054).

## 2. Sintesis & Timing FPGA (Quartus Prime Lite 25.1 — Cyclone V `5CSEMA5F31C6`)

```bash
cd fpga
quartus_sh --flow compile ecg_conv_pool
```

Ringkasan hasil terkurasi di `fpga/reports/` (target `50 MHz` / `20.0 ns`, `VERILOG_2001`):

- **ALMs:** `76 / 32,070 (< 1%)` | **Registers:** `137` (`136` RTL + `1` duplikat Fitter) | **Pins:** `38` | **DSP / BRAM / PLL:** `0`
- **Fmax (Slow 1100mV 85 °C):** `64.17 MHz` (`Setup +4.417 ns`, `Hold +0.044 ns`)
- **Fmax (Slow 1100mV 0 °C):** `65.58 MHz` (`Setup +4.751 ns`, `Hold +0.386 ns`)
- **Worst Hold (Fast 1100mV 0 °C):** `+0.041 ns` — seluruh 4 *corner* **MET** (`TNS = 0.000 ns`)

## 3. RTL-to-GDSII (LibreLane — Sky130a)

```bash
# Jalankan ulang alur RTL-to-GDSII via Nix (macOS/Linux/WSL2)
nix develop ~/librelane --command librelane --pdk sky130A librelane/config.json

# Buka GDS hasil signoff di KLayout
klayout librelane/signoff_sky130a/ecg_conv_pool.gds
```

Ringkasan hasil *signoff* terkurasi di `librelane/signoff_sky130a/` (`LibreLane v3.0.17`, `sky130A` / `sky130_fd_sc_hd`, `CLOCK_PERIOD = 20.0 ns`):

- **Die / Core:** `140.0 × 140.0 µm` (`19,600 µm²`) / `15,064.4 µm²` | **Utilisasi:** `71.40%`
- **Standard Cells:** `1,395` sel aktif (`2,754` total termasuk `1,359` *filler*; `463` sel hasil sintesis Yosys) | **GDS:** `librelane/signoff_sky130a/ecg_conv_pool.gds`
- **DRC / LVS / Antenna:** `0` DRT DRC, `0` Magic DRC, `0` KLayout DRC, `0` LVS, `0` Antenna (`Passed`)
- **Setup (semua 9 corner):** `0` *violation* (`nom_tt`: `+8.4752 ns`, *worst* `max_ss`: `+5.0617 ns`)
- **Hold (semua 9 corner):** `0` *violation* (`nom_tt`: `+0.7331 ns`, *worst* `min_ff`: `+0.3939 ns`)
- **Estimasi Fmax:** `66.94 MHz` (`max_ss`) / `86.77 MHz` (`nom_tt`)
- **Daya (`nom_tt`):** `572.70 µW` (`0.5727 mW`, *leakage* `8.02 nW`)
- **Max Cap / Max Slew:** `0` *max cap* pada 8 *corner* (`3` pada `max_ss`); *max slew* `154` pada `nom_tt` (`110–198` `tt`, `608–705` `ss`, `0` `ff`) — dapat diturunkan dengan memperbesar `DIE_AREA` di atas `140 × 140 µm`

## 4. Skrip Verifikasi Cepat

```bash
# macOS / Linux / WSL2
bash ./scripts/verify.sh all --no-pause --non-interactive

# Windows PowerShell
.\scripts\verify.ps1 -Step all -NoPause -NonInteractive
```

## 5. Atribusi & Provenance

Desain RTL asal (`src/ecg_conv_pool.sv`) dan verifikasi fungsional mandiri pada macOS (`arm64` — Icarus Verilog 13.0, Verilator 5.054, inspeksi *waveform* Surfer 0.7.0, serta inspeksi *layout* GDS pada KLayout 0.30.7) dikerjakan oleh **Firdaus Arif Ramadhani (`101032300131`)**. Pemaketan mandiri Verilog-2001, laporan kompilasi Quartus Prime Lite 25.1 di `fpga/reports/` (dijalankan pada mesin tim Windows x86_64 karena Quartus tidak mendukung macOS Apple Silicon), serta artefak *signoff* `librelane/signoff_sky130a/` diambil utuh tanpa modifikasi dari repositori tim [fxrdhan/ecg-1dcnn-asic](https://github.com/fxrdhan/ecg-1dcnn-asic).

Laporan PDF final disertakan pada [`Laporan_ecg_conv_pool_101032300131.pdf`](Laporan_ecg_conv_pool_101032300131.pdf), sedangkan berkas mentah tangkapan layar bukti verifikasi tetap disimpan terpisah secara lokal.
