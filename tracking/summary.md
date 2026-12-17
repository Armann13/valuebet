# Canlı takip (kağıt üzerinde)

Son kayıt: 2026-12-16 08:24 UTC. Model: dc-v3 (birleşik + yeni gelen + motivasyon + xG 0.25, ridge 4/16). Bahisler B365 oranıyla, 1 birim.
Az veriyle sonuçlar çok gürültülüdür; asıl ölçüt birkaç yüz maçtan sonra anlam kazanır.

## Tahmin kalitesi
| lig | kayıtlı | sonuçlanan | 1X2 log loss (model − kapanış) | OU2.5 log loss (model − kapanış) |
|---|---|---|---|---|
| B1 | 57 | 56 | +0.0471 ± 0.0482 (n=56) | +0.0249 ± 0.0408 (n=56) |
| D1 | 72 | 72 | +0.0212 ± 0.0393 (n=72) | +0.0223 ± 0.0257 (n=72) |
| D2 | 63 | 63 | +0.0183 ± 0.0355 (n=63) | +0.0112 ± 0.0333 (n=63) |
| E0 | 96 | 96 | +0.0037 ± 0.0319 (n=96) | -0.0074 ± 0.0188 (n=96) |
| E1 | 115 | 115 | +0.0301 ± 0.0298 (n=115) | +0.0158 ± 0.0249 (n=115) |
| E2 | 94 | 93 | +0.0334 ± 0.0383 (n=93) | +0.0093 ± 0.0356 (n=93) |
| E3 | 104 | 103 | +0.0206 ± 0.0377 (n=103) | -0.0016 ± 0.0311 (n=103) |
| EC | 96 | 94 | +0.0357 ± 0.0308 (n=94) | +0.0229 ± 0.0249 (n=93) |
| F1 | 70 | 70 | +0.0014 ± 0.0381 (n=70) | +0.0269 ± 0.0255 (n=70) |
| F2 | 30 | 30 | +0.0479 ± 0.0664 (n=30) | +0.0006 ± 0.0438 (n=30) |
| G1 | 62 | 62 | +0.0994 ± 0.0460 (n=61) | +0.0204 ± 0.0420 (n=61) |
| I1 | 91 | 91 | +0.0145 ± 0.0377 (n=91) | +0.0167 ± 0.0392 (n=91) |
| I2 | 96 | 96 | +0.0303 ± 0.0305 (n=96) | +0.0071 ± 0.0237 (n=96) |
| N1 | 74 | 73 | -0.0168 ± 0.0458 (n=73) | +0.0087 ± 0.0304 (n=73) |
| P1 | 56 | 55 | +0.0151 ± 0.0496 (n=55) | +0.0053 ± 0.0338 (n=55) |
| SC0 | 61 | 61 | +0.0343 ± 0.0367 (n=61) | +0.0343 ± 0.0411 (n=61) |
| SC1 | 41 | 40 | +0.0558 ± 0.0969 (n=40) | +0.0079 ± 0.0639 (n=40) |
| SC2 | 50 | 50 | +0.0556 ± 0.0543 (n=50) | +0.0252 ± 0.0335 (n=50) |
| SC3 | 44 | 43 | +0.0425 ± 0.0456 (n=43) | +0.0106 ± 0.0354 (n=43) |
| SP1 | 84 | 84 | +0.0552 ± 0.0362 (n=84) | +0.0107 ± 0.0306 (n=84) |
| SP2 | 114 | 114 | +0.0266 ± 0.0295 (n=114) | +0.0055 ± 0.0222 (n=114) |
| T1 | 72 | 72 | +0.0712 ± 0.0426 (n=72) | -0.0198 ± 0.0659 (n=72) |
| toplam | 1642 | 1633 | +0.0312 ± 0.0086 (n=1632) | +0.0111 ± 0.0073 (n=1631) |

## Kağıt bahisler
| kural | bahis | açık | sonuçlanan | ort. oran | ROI_% | CLV_ort_% | CLV ±GA_% | CLV>0_% |
|---|---|---|---|---|---|---|---|---|
| Model | 1833 | 11 | 1822 | 3.08 | -14.74 | -7.60 | 0.40 | 16.65 |
| Keskin açılış adil fiyatı (model yok) | 14 | 0 | 14 | 3.29 | -18.36 | -1.45 | 3.74 | 42.86 |
| Model + keskin piyasa onayı (predict'teki VALUE kuralı) | 22 | 1 | 21 | 4.33 | -34.29 | -1.29 | 4.10 | 47.62 |

Kurallar backtest'tekiyle aynı (bkz. reports/backtest_summary.md → Strateji karşılaştırması).

## İddaa fiyatlarının değeri (keskin kapanışa göre CLV)

| grup | sonuç sayısı | maç | ort. oran | CLV ilk oran_% | ±GA_% | CLV son oran_% | CLV>0_% | ROI_% |
|---|---|---|---|---|---|---|---|---|
| Tüm İddaa fiyatları | 9586 | 1930 | 2.62 | -14.75 | 0.16 | -14.83 | 1.74 | -15.81 |
| İddaa > keskin açılış adil fiyatı | 9 | 8 | 2.87 | -0.93 | 6.02 | -14.27 | 33.33 | -71.78 |
| Model edge ≥ %3 (onaysız) | 1064 | 742 | 4.26 | -17.82 | 0.64 | -18.11 | 3.57 | -29.90 |
| Model edge + keskin onay (VALUE) | 4 | 4 | 2.93 | 3.00 | 10.83 | -11.77 | 50.00 | -36.50 |

Sonuçlanmamış (açık) maç: 331. 'İlk oran' = İddaa'da ilk görülen, 'son oran' = başlamadan önceki son kayıt. Oran = `odd` (ekrandaki; `wodd` ayrıca kayıtlı). Ayrıntı: tracking/iddaa_clv.csv
