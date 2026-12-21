# Diet Fakhri — Catatan & Statistik

Web catatan diet gaya Strava, live via GitHub Pages: https://fakhriariza.github.io/diet-fakhri/

## Update harian (buat Asep)
1. Edit `data.json`: ubah `updated`, tambah/ubah entri di `days[]`
   (`day`, `date`, `status` bersih/cheat/bolong/berjalan, `calories`, `caloriesLabel`,
   `weightKg`, `steps`, `distanceKm`, `note`, `activities[]`).
2. Push:
   ```sh
   cd ~/workspace/diet-tracker && git add data.json && git commit -m "update Day N" && git push
   ```
3. GitHub Pages otomatis redeploy dari `main` root, biasanya live <1 menit.

`index.html` statis, render dari `data.json` (fetch). Jangan masukkan data sensitif.
