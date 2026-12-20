# Generisanje slika Pokemona pomoću GAN mreža

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tamara0608/PPPO-Pokemon-GAN/blob/main/PPPO_IT64-2023_Djurkovic_Tamara_KT2.ipynb)

**Predmet:** Principi prezentacije i prepoznavanje oblika, 2026/27  
**Student:** Tamara Đurković IT 64/2023

## Kontrolna tačka 2: analiza podataka, pretprocesiranje i baseline model

Sveska: [`PPPO_IT64-2023_Djurkovic_Tamara_KT2.ipynb`](PPPO_IT64-2023_Djurkovic_Tamara_KT2.ipynb)

Sadržaj:

1. Uvod
2. Učitavanje dataset-a
3. Analiza i opis dataset-a
4. Vizualizacija podataka
5. Pretprocesiranje (bela pozadina, 64×64, normalizacija na [−1, 1], horizontalno ogledanje)
6. Baseline model DCGAN i rezultati (FID, KID, raznovrsnost, Accuracy, Precision, Recall, F1, Confusion Matrix)
7. Kratka diskusija

## Kontrolna tačka 3: izbor algoritama, trening, validacija i testiranje

Nastavak iste sveske (delovi 8–11):

8. Izbor algoritama i metrika (DCGAN baseline, DCGAN + DiffAugment, FastGAN), podela na trening / validacioni / test skup (655 / 82 / 82)
9. Treniranje modela (500 epoha, validacija na svakih 25 epoha, izbor najbolje epohe po validacionom KID-u)
10. Testiranje (generisane slike, KID, FID, raznovrsnost, Accuracy, Precision, Recall, F1, Confusion Matrix, provera kopiranja, interpolacija)
11. Analiza rezultata i diskusija

Rezultati na test skupu:

| Model | KID ↓ | FID ↓ |
|---|---|---|
| DCGAN (baseline) | 0,185 | 292 |
| DCGAN + DiffAugment | 0,144 | 260 |
| **FastGAN** | **0,068** | **176** |

Sveska je izvršena u Google Colab-u (GPU T4) i sadrži sve izlaze i grafike. Istrenirane težine KT3 modela čuvaju se na Google Drive-u (`MyDrive/PPPO/rezultati_kt3/`), pa ih ponovno pokretanje učitava umesto da trenira iznova.

## Dataset

Pokemon Images Dataset (Kaggle): https://www.kaggle.com/datasets/kvpratama/pokemon-images-dataset

Dataset nije deo repozitorijuma. Za pokretanje u Colab-u arhivu `Pokemon_GAN.zip` treba staviti u folder `MyDrive/PPPO/` na Google Drive-u; za lokalno pokretanje, u isti folder u kom je sveska.
