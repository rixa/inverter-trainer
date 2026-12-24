# Trainer Inverter — SINAMICS V20 Style

Trainer interaktif belajar inverter/VFD dengan panel BOP semirip Siemens SINAMICS V20 asli:
bodi unit, LCD, edit parameter per digit, Hand/Jog/Auto, reverse, coast stop, dan fault.

## Isi
- **Mode Belajar** — 20 misi commissioning lengkap: macro Cn001, P0010, data nameplate
  (P0304–P0311), sumber start/kecepatan (P0700/P1000), batas + ramp (P1082/P1120/P1121),
  P3900, Hand mode, RUN, reverse, STOP, clear fault F1.
- **Mode Bebas** — utak-atik sendiri, pilihan beban (konveyor/pompa/fan/berat),
  suara motor, factory reset.
- **Wiring Kontrol** — kontrol terminal Cn002: DI1 + potensiometer AI1, dan kontrol PLC
  (Q0.0 start, AQ0 referensi kecepatan).
- **Fault & Troubleshooting** — F1 overcurrent, F2 overvoltage, F3 undervoltage,
  F4 overtemperature, F85 external fault, lengkap penyebab + urutan cek.
- **Kode Merek Lain** — fungsi yang sama di Siemens, Mitsubishi FR-D700, Schneider ATV320,
  Delta MS300, dan ABB ACS355.

Single-file HTML, tanpa dependensi. Bukan software resmi Siemens — buat belajar.
