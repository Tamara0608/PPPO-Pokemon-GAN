# Generisanje slika Pokemona pomoću GAN mreža

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tamara0608/PPPO-Pokemon-GAN/blob/main/PPPO_IT64-2023_Djurkovic_Tamara_KT2.ipynb)

Projekat iz predmeta **Principi prezentacije i prepoznavanje oblika** (2026/27).  
**Autor:** Tamara Đurković, IT 64/2023

## O projektu

Cilj projekta je treniranje generativnih suparničkih mreža (GAN) koje prave nove slike Pokemona. Skup podataka ima samo 819 slika, pa je glavni izazov kako naučiti generativni model na malom skupu, a da se diskriminator ne preprilagodi i da generator ne kopira trening slike.

Upoređena su tri modela:

| Model | Opis |
|---|---|
| **DCGAN** | polazni model, klasična konvoluciona GAN arhitektura |
| **DCGAN + DiffAugment** | ista mreža, uz diferencijabilnu augmentaciju (boja, pomeranje, isecanje) pre diskriminatora |
| **FastGAN** | arhitektura namenjena malim skupovima: generator sa *skip-layer excitation* vezama i samonadgledani diskriminator koji rekonstruiše sliku |

## Skup podataka

[Pokemon Images Dataset](https://www.kaggle.com/datasets/kvpratama/pokemon-images-dataset) (Kaggle): 819 slika Pokemona u PNG formatu, rezolucije 256×256.

- **Pretprocesiranje:** providna pozadina zamenjena belom, smanjenje na 64×64, normalizacija na opseg [−1, 1], nasumično horizontalno ogledanje.
- **Podela:** trening 655, validacija 82, test 82 slike (80/10/10, fiksno seme).

## Metodologija

- **Trening:** 500 epoha po modelu, optimizator Adam (learning rate 0,0002, β₁ = 0,5), na GPU-u T4 u Google Colab-u.
- **Validacija:** na svakih 25 epoha meri se KID i FID u odnosu na validacioni skup, kao i tačnost diskriminatora na trening i na validacionim slikama (mera preprilagođavanja). Konačni model je epoha sa najmanjim validacionim KID-om.
- **Testiranje:** izabrani modeli se jednom ocenjuju na test skupu.

**Metrike:** KID (glavna), FID, raznovrsnost generisanih slika (kolaps moda), udaljenost od trening skupa (kopiranje), kao i Accuracy, Precision, Recall, F1 i matrica konfuzije diskriminatora.

## Rezultati

Rezultati na test skupu (manje je bolje):

| Model | KID | FID |
|---|---|---|
| DCGAN | 0,185 | 292 |
| DCGAN + DiffAugment | 0,144 | 260 |
| **FastGAN** | **0,068** | **176** |
| *prave slike (referenca)* | *0,000* | *117* |

- **FastGAN je najbolji model**: KID je 2,7 puta manji nego kod polaznog DCGAN-a, a generisane slike imaju prepoznatljiv oblik, oči, udove i konture.
- Glavni problem polaznog modela nije kolaps moda, već **preprilagođavanje diskriminatora**: sve trening slike ocenjuje kao prave, a sve nove prave slike kao lažne. DiffAugment i FastGAN ovaj problem rešavaju.
- Nijedan model ne kopira trening slike, a raznovrsnost generisanih slika bliska je raznovrsnosti pravih slika.

## Struktura sveske

1. Učitavanje, analiza i vizualizacija skupa podataka
2. Pretprocesiranje
3. Polazni model DCGAN
4. Izbor algoritama i metrika, podela na trening, validacioni i test skup
5. Treniranje i validacija tri modela
6. Testiranje: generisane slike, metrike, provera kopiranja, interpolacija u prostoru šuma
7. Analiza rezultata i diskusija

## Tehnologije

Python, TensorFlow / Keras, NumPy, scikit-learn, SciPy, Matplotlib, Pillow, Google Colab
