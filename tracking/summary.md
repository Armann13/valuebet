# Canlı takip (kağıt üzerinde)

Son kayıt: 2026-12-12 09:20 UTC. Model: dc-v3 (birleşik + yeni gelen + motivasyon + xG 0.25, ridge 4/16). Bahisler B365 oranıyla, 1 birim.
Az veriyle sonuçlar çok gürültülüdür; asıl ölçüt birkaç yüz maçtan sonra anlam kazanır.

## Tahmin kalitesi
| lig | kayıtlı | sonuçlanan | 1X2 log loss (model − kapanış) | OU2.5 log loss (model − kapanış) |
|---|---|---|---|---|
| B1 | 57 | 48 | +0.0436 ± 0.0559 (n=48) | +0.0245 ± 0.0456 (n=48) |
| D1 | 72 | 64 | +0.0119 ± 0.0379 (n=64) | +0.0190 ± 0.0267 (n=64) |
| D2 | 63 | 56 | +0.0254 ± 0.0376 (n=56) | +0.0158 ± 0.0341 (n=56) |
| E0 | 96 | 86 | +0.0056 ± 0.0335 (n=86) | -0.0076 ± 0.0203 (n=86) |
| E1 | 115 | 104 | +0.0271 ± 0.0314 (n=104) | +0.0164 ± 0.0260 (n=104) |
| E2 | 94 | 81 | +0.0287 ± 0.0407 (n=81) | +0.0124 ± 0.0365 (n=81) |
| E3 | 103 | 91 | +0.0155 ± 0.0415 (n=91) | +0.0018 ± 0.0333 (n=91) |
| EC | 96 | 94 | +0.0357 ± 0.0308 (n=94) | +0.0229 ± 0.0249 (n=93) |
| F1 | 70 | 62 | +0.0133 ± 0.0409 (n=62) | +0.0294 ± 0.0282 (n=62) |
| F2 | 30 | 26 | +0.0409 ± 0.0746 (n=26) | +0.0151 ± 0.0468 (n=26) |
| G1 | 61 | 54 | +0.0999 ± 0.0503 (n=54) | +0.0230 ± 0.0455 (n=54) |
| I1 | 91 | 82 | +0.0256 ± 0.0383 (n=82) | +0.0156 ± 0.0426 (n=82) |
| I2 | 96 | 86 | +0.0286 ± 0.0319 (n=86) | +0.0071 ± 0.0252 (n=86) |
| N1 | 74 | 65 | -0.0195 ± 0.0474 (n=65) | +0.0051 ± 0.0335 (n=65) |
| P1 | 56 | 47 | +0.0198 ± 0.0535 (n=47) | +0.0045 ± 0.0382 (n=47) |
| SC0 | 61 | 57 | +0.0331 ± 0.0380 (n=57) | +0.0416 ± 0.0414 (n=57) |
| SC1 | 41 | 35 | +0.0693 ± 0.0938 (n=35) | +0.0017 ± 0.0655 (n=35) |
| SC2 | 50 | 44 | +0.0570 ± 0.0607 (n=44) | +0.0254 ± 0.0361 (n=44) |
| SC3 | 44 | 38 | +0.0547 ± 0.0488 (n=38) | +0.0122 ± 0.0381 (n=38) |
| SP1 | 84 | 75 | +0.0545 ± 0.0399 (n=75) | +0.0184 ± 0.0318 (n=75) |
| SP2 | 114 | 104 | +0.0247 ± 0.0317 (n=104) | +0.0076 ± 0.0237 (n=104) |
| T1 | 72 | 64 | +0.0672 ± 0.0458 (n=64) | -0.0302 ± 0.0729 (n=64) |
| toplam | 1640 | 1463 | +0.0315 ± 0.0091 (n=1463) | +0.0122 ± 0.0078 (n=1462) |

## Kağıt bahisler
| kural | bahis | açık | sonuçlanan | ort. oran | ROI_% | CLV_ort_% | CLV ±GA_% | CLV>0_% |
|---|---|---|---|---|---|---|---|---|
| Model | 1829 | 199 | 1630 | 3.08 | -16.18 | -7.64 | 0.43 | 16.81 |
| Keskin açılış adil fiyatı (model yok) | 14 | 2 | 12 | 3.29 | -33.92 | -0.65 | 4.16 | 50.00 |
| Model + keskin piyasa onayı (predict'teki VALUE kuralı) | 22 | 2 | 20 | 4.33 | -31.00 | -1.17 | 4.30 | 50.00 |

Kurallar backtest'tekiyle aynı (bkz. reports/backtest_summary.md → Strateji karşılaştırması).

## İddaa fiyatlarının değeri (keskin kapanışa göre CLV)

| grup | sonuç sayısı | maç | ort. oran | CLV ilk oran_% | ±GA_% | CLV son oran_% | CLV>0_% | ROI_% |
|---|---|---|---|---|---|---|---|---|
| Tüm İddaa fiyatları | 8666 | 1745 | 2.62 | -14.61 | 0.17 | -14.67 | 1.83 | -15.66 |
| İddaa > keskin açılış adil fiyatı | 9 | 8 | 2.87 | -0.93 | 6.02 | -14.27 | 33.33 | -71.78 |
| Model edge ≥ %3 (onaysız) | 967 | 676 | 4.24 | -17.55 | 0.68 | -17.82 | 3.93 | -29.61 |
| Model edge + keskin onay (VALUE) | 4 | 4 | 2.93 | 3.00 | 10.83 | -11.77 | 50.00 | -36.50 |

Sonuçlanmamış (açık) maç: 487. 'İlk oran' = İddaa'da ilk görülen, 'son oran' = başlamadan önceki son kayıt. Oran = `odd` (ekrandaki; `wodd` ayrıca kayıtlı). Ayrıntı: tracking/iddaa_clv.csv
