# Canlı takip (kağıt üzerinde)

Son kayıt: 2026-11-28 01:19 UTC. Model: dc-v3 (birleşik + yeni gelen + motivasyon + xG 0.25, ridge 4/16). Bahisler B365 oranıyla, 1 birim.
Az veriyle sonuçlar çok gürültülüdür; asıl ölçüt birkaç yüz maçtan sonra anlam kazanır.

## Tahmin kalitesi
| lig | kayıtlı | sonuçlanan | 1X2 log loss (model − kapanış) | OU2.5 log loss (model − kapanış) |
|---|---|---|---|---|
| B1 | 49 | 48 | +0.0436 ± 0.0559 (n=48) | +0.0245 ± 0.0456 (n=48) |
| D1 | 56 | 56 | +0.0101 ± 0.0430 (n=56) | +0.0241 ± 0.0293 (n=56) |
| D2 | 49 | 49 | +0.0246 ± 0.0390 (n=49) | +0.0079 ± 0.0375 (n=49) |
| E0 | 67 | 67 | +0.0034 ± 0.0398 (n=67) | -0.0123 ± 0.0241 (n=67) |
| E1 | 89 | 89 | +0.0301 ± 0.0326 (n=89) | +0.0160 ± 0.0277 (n=89) |
| E2 | 81 | 80 | +0.0284 ± 0.0412 (n=80) | +0.0148 ± 0.0367 (n=80) |
| E3 | 89 | 89 | +0.0143 ± 0.0424 (n=89) | +0.0037 ± 0.0333 (n=89) |
| EC | 85 | 83 | +0.0361 ± 0.0333 (n=83) | +0.0269 ± 0.0263 (n=83) |
| F1 | 54 | 54 | +0.0277 ± 0.0436 (n=54) | +0.0345 ± 0.0303 (n=54) |
| F2 | 23 | 23 | +0.0535 ± 0.0799 (n=23) | +0.0153 ± 0.0519 (n=23) |
| G1 | 48 | 48 | +0.1119 ± 0.0537 (n=48) | +0.0329 ± 0.0484 (n=48) |
| I1 | 73 | 71 | +0.0296 ± 0.0414 (n=71) | +0.0226 ± 0.0461 (n=71) |
| I2 | 72 | 71 | +0.0399 ± 0.0343 (n=71) | +0.0066 ± 0.0289 (n=71) |
| N1 | 58 | 58 | -0.0126 ± 0.0484 (n=58) | -0.0008 ± 0.0368 (n=58) |
| P1 | 40 | 37 | +0.0040 ± 0.0650 (n=37) | -0.0078 ± 0.0440 (n=37) |
| SC0 | 45 | 45 | +0.0135 ± 0.0446 (n=45) | +0.0309 ± 0.0509 (n=45) |
| SC1 | 33 | 31 | +0.0566 ± 0.0825 (n=31) | +0.0088 ± 0.0721 (n=31) |
| SC2 | 40 | 39 | +0.0585 ± 0.0668 (n=39) | +0.0349 ± 0.0306 (n=39) |
| SC3 | 35 | 34 | +0.0484 ± 0.0529 (n=34) | +0.0091 ± 0.0418 (n=34) |
| SP1 | 64 | 62 | +0.0593 ± 0.0450 (n=62) | +0.0198 ± 0.0359 (n=62) |
| SP2 | 90 | 89 | +0.0088 ± 0.0340 (n=89) | +0.0124 ± 0.0256 (n=89) |
| T1 | 56 | 54 | +0.0742 ± 0.0511 (n=54) | -0.0391 ± 0.0857 (n=54) |
| toplam | 1296 | 1277 | +0.0317 ± 0.0097 (n=1277) | +0.0128 ± 0.0085 (n=1277) |

## Kağıt bahisler
| kural | bahis | açık | sonuçlanan | ort. oran | ROI_% | CLV_ort_% | CLV ±GA_% | CLV>0_% |
|---|---|---|---|---|---|---|---|---|
| Model | 1443 | 22 | 1421 | 3.07 | -15.86 | -7.71 | 0.46 | 16.26 |
| Keskin açılış adil fiyatı (model yok) | 10 | 0 | 10 | 3.57 | -71.20 | -1.78 | 4.47 | 40.00 |
| Model + keskin piyasa onayı (predict'teki VALUE kuralı) | 19 | 1 | 18 | 4.37 | -23.33 | -0.16 | 4.40 | 55.56 |

Kurallar backtest'tekiyle aynı (bkz. reports/backtest_summary.md → Strateji karşılaştırması).

## İddaa fiyatlarının değeri (keskin kapanışa göre CLV)

| grup | sonuç sayısı | maç | ort. oran | CLV ilk oran_% | ±GA_% | CLV son oran_% | CLV>0_% | ROI_% |
|---|---|---|---|---|---|---|---|---|
| Tüm İddaa fiyatları | 7453 | 1501 | 2.63 | -14.39 | 0.18 | -14.45 | 2.01 | -15.95 |
| İddaa > keskin açılış adil fiyatı | 9 | 8 | 2.87 | -0.93 | 6.02 | -14.27 | 33.33 | -71.78 |
| Model edge ≥ %3 (onaysız) | 868 | 608 | 4.21 | -17.42 | 0.72 | -17.62 | 4.15 | -27.98 |
| Model edge + keskin onay (VALUE) | 4 | 4 | 2.93 | 3.00 | 10.83 | -11.77 | 50.00 | -36.50 |

Sonuçlanmamış (açık) maç: 297. 'İlk oran' = İddaa'da ilk görülen, 'son oran' = başlamadan önceki son kayıt. Oran = `odd` (ekrandaki; `wodd` ayrıca kayıtlı). Ayrıntı: tracking/iddaa_clv.csv
