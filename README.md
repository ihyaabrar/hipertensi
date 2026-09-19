# Dataset Hipertensi

Satu file CSV, `hypertension_data.csv`, berisi **26.083 baris** data klinis dengan 13 fitur dan satu label target, untuk
latihan klasifikasi. Kolomnya mengikuti format dataset UCI Heart Disease.

## Kolom

| Kolom | Keterangan |
|---|---|
| `age` | usia (tahun) |
| `sex` | jenis kelamin (1 = laki-laki, 0 = perempuan) |
| `cp` | tipe nyeri dada (0–3) |
| `trestbps` | tekanan darah istirahat (mm Hg) |
| `chol` | kolesterol serum (mg/dl) |
| `fbs` | gula darah puasa > 120 mg/dl (1 = ya) |
| `restecg` | hasil EKG istirahat (0–2) |
| `thalach` | detak jantung maksimum |
| `exang` | angina akibat olahraga (1 = ya) |
| `oldpeak` | depresi ST akibat olahraga |
| `slope` | kemiringan segmen ST puncak |
| `ca` | jumlah pembuluh darah utama (0–4) |
| `thal` | hasil tes thalium |
| `target` | label (1 = positif, 0 = negatif) |

## Contoh

```python
import pandas as pd

df = pd.read_csv("hypertension_data.csv")
print(df.shape)
print(df["target"].value_counts())
```
