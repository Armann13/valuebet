# Canlı takip (kağıt üzerinde)

Son kayıt: 2026-12-09 03:14 UTC. Model: dc-v3 (birleşik + yeni gelen + motivasyon + xG 0.25, ridge 4/16). Bahisler B365 oranıyla, 1 birim.
Az veriyle sonuçlar çok gürültülüdür; asıl ölçüt birkaç yüz maçtan sonra anlam kazanır.

## Tahmin kalitesi
| lig | kayıtlı | sonuçlanan | 1X2 log loss (model − kapanış) | OU2.5 log loss (model − kapanış) |
|---|---|---|---|---|
| B1 | 49 | 48 | +0.0436 ± 0.0559 (n=48) | +0.0245 ± 0.0456 (n=48) |
| D1 | 64 | 64 | +0.0119 ± 0.0379 (n=64) | +0.0190 ± 0.0267 (n=64) |
| D2 | 56 | 56 | +0.0254 ± 0.0376 (n=56) | +0.0158 ± 0.0341 (n=56) |
| E0 | 86 | 86 | +0.0056 ± 0.0335 (n=86) | -0.0076 ± 0.0203 (n=86) |
| E1 | 104 | 100 | +0.0304 ± 0.0320 (n=100) | +0.0191 ± 0.0268 (n=100) |
| E2 | 83 | 81 | +0.0287 ± 0.0407 (n=81) | +0.0124 ± 0.0365 (n=81) |
| E3 | 91 | 91 | +0.0155 ± 0.0415 (n=91) | +0.0018 ± 0.0333 (n=91) |
| EC | 96 | 90 | +0.0357 ± 0.0317 (n=90) | +0.0252 ± 0.0250 (n=89) |
| F1 | 62 | 62 | +0.0133 ± 0.0409 (n=62) | +0.0294 ± 0.0282 (n=62) |
| F2 | 26 | 26 | +0.0409 ± 0.0746 (n=26) | +0.0151 ± 0.0468 (n=26) |
| G1 | 54 | 54 | +0.0999 ± 0.0503 (n=54) | +0.0230 ± 0.0455 (n=54) |
| I1 | 82 | 82 | +0.0256 ± 0.0383 (n=82) | +0.0156 ± 0.0426 (n=82) |
| I2 | 86 | 81 | +0.0317 ± 0.0330 (n=81) | +0.0087 ± 0.0261 (n=81) |
| N1 | 66 | 65 | -0.0195 ± 0.0474 (n=65) | +0.0051 ± 0.0335 (n=65) |
| P1 | 48 | 47 | +0.0198 ± 0.0535 (n=47) | +0.0045 ± 0.0382 (n=47) |
| SC0 | 57 | 57 | +0.0331 ± 0.0380 (n=57) | +0.0416 ± 0.0414 (n=57) |
| SC1 | 37 | 35 | +0.0693 ± 0.0938 (n=35) | +0.0017 ± 0.0655 (n=35) |
| SC2 | 45 | 44 | +0.0570 ± 0.0607 (n=44) | +0.0254 ± 0.0361 (n=44) |
| SC3 | 39 | 38 | +0.0547 ± 0.0488 (n=38) | +0.0122 ± 0.0381 (n=38) |
| SP1 | 75 | 74 | +0.0531 ± 0.0404 (n=74) | +0.0179 ± 0.0323 (n=74) |
| SP2 | 104 | 101 | +0.0176 ± 0.0315 (n=101) | +0.0098 ± 0.0236 (n=101) |
| T1 | 64 | 64 | +0.0672 ± 0.0458 (n=64) | -0.0302 ± 0.0729 (n=64) |
| toplam | 1474 | 1446 | +0.0313 ± 0.0091 (n=1446) | +0.0127 ± 0.0078 (n=1445) |

## Kağıt bahisler
| kural | bahis | açık | sonuçlanan | ort. oran | ROI_% | CLV_ort_% | CLV ±GA_% | CLV>0_% |
|---|---|---|---|---|---|---|---|---|
| Model | 1643 | 33 | 1610 | 3.08 | -16.45 | -7.66 | 0.43 | 16.71 |
| Keskin açılış adil fiyatı (model yok) | 12 | 0 | 12 | 3.40 | -33.92 | -0.65 | 4.16 | 50.00 |
| Model + keskin piyasa onayı (predict'teki VALUE kuralı) | 21 | 1 | 20 | 4.45 | -31.00 | -1.17 | 4.30 | 50.00 |

Kurallar backtest'tekiyle aynı (bkz. reports/backtest_summary.md → Strateji karşılaştırması).

## İddaa fiyatlarının değeri (keskin kapanışa göre CLV)

| grup | sonuç sayısı | maç | ort. oran | CLV ilk oran_% | ±GA_% | CLV son oran_% | CLV>0_% | ROI_% |
|---|---|---|---|---|---|---|---|---|
| Tüm İddaa fiyatları | 8476 | 1707 | 2.63 | -14.57 | 0.17 | -14.64 | 1.86 | -15.74 |
| İddaa > keskin açılış adil fiyatı | 9 | 8 | 2.87 | -0.93 | 6.02 | -14.27 | 33.33 | -71.78 |
| Model edge ≥ %3 (onaysız) | 957 | 669 | 4.25 | -17.57 | 0.69 | -17.82 | 3.97 | -29.32 |
| Model edge + keskin onay (VALUE) | 4 | 4 | 2.93 | 3.00 | 10.83 | -11.77 | 50.00 | -36.50 |

Sonuçlanmamış (açık) maç: 346. 'İlk oran' = İddaa'da ilk görülen, 'son oran' = başlamadan önceki son kayıt. Oran = `odd` (ekrandaki; `wodd` ayrıca kayıtlı). Ayrıntı: tracking/iddaa_clv.csv
