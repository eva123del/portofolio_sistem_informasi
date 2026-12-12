# BPMN: Pengajuan Cuti Karyawan

## Studi Kasus
Karyawan mengajukan cuti, atasan memeriksa pengajuan, dan HRD
mencatat cuti jika disetujui.

## Aktor (Lane)
- Karyawan
- Atasan
- HRD

## Penjelasan Alur
1. Karyawan mengajukan cuti.
2. Atasan memeriksa pengajuan cuti.
3. Gateway "Disetujui?":
   - Ya: HRD mencatat cuti, lalu karyawan menerima persetujuan.
   - Tidak: karyawan menerima penolakan.

## Diagram
![BPMN Pengajuan Cuti](bpmn_pengajuan_cuti.png)

## Tools
draw.io (diagrams.net)
