# Canlı takip (kağıt üzerinde)

Son kayıt: 2026-12-02 14:55 UTC. Model: dc-v3 (birleşik + yeni gelen + motivasyon + xG 0.25, ridge 4/16). Bahisler B365 oranıyla, 1 birim.
Az veriyle sonuçlar çok gürültülüdür; asıl ölçüt birkaç yüz maçtan sonra anlam kazanır.

## Tahmin kalitesi
| lig | kayıtlı | sonuçlanan | 1X2 log loss (model − kapanış) | OU2.5 log loss (model − kapanış) |
|---|---|---|---|---|
| B1 | 49 | 48 | +0.0436 ± 0.0559 (n=48) | +0.0245 ± 0.0456 (n=48) |
| D1 | 56 | 56 | +0.0101 ± 0.0430 (n=56) | +0.0241 ± 0.0293 (n=56) |
| D2 | 49 | 49 | +0.0246 ± 0.0390 (n=49) | +0.0079 ± 0.0375 (n=49) |
| E0 | 76 | 67 | +0.0034 ± 0.0398 (n=67) | -0.0123 ± 0.0241 (n=67) |
| E1 | 89 | 89 | +0.0301 ± 0.0326 (n=89) | +0.0160 ± 0.0277 (n=89) |
| E2 | 81 | 80 | +0.0284 ± 0.0412 (n=80) | +0.0148 ± 0.0367 (n=80) |
| E3 | 89 | 89 | +0.0143 ± 0.0424 (n=89) | +0.0037 ± 0.0333 (n=89) |
| EC | 85 | 83 | +0.0361 ± 0.0333 (n=83) | +0.0269 ± 0.0263 (n=83) |
| F1 | 54 | 54 | +0.0277 ± 0.0436 (n=54) | +0.0345 ± 0.0303 (n=54) |
| F2 | 23 | 23 | +0.0535 ± 0.0799 (n=23) | +0.0153 ± 0.0519 (n=23) |
| G1 | 48 | 48 | +0.1119 ± 0.0537 (n=48) | +0.0329 ± 0.0484 (n=48) |
| I1 | 73 | 73 | +0.0294 ± 0.0403 (n=73) | +0.0243 ± 0.0452 (n=73) |
| I2 | 72 | 72 | +0.0352 ± 0.0350 (n=72) | +0.0053 ± 0.0287 (n=72) |
| N1 | 58 | 58 | -0.0126 ± 0.0484 (n=58) | -0.0008 ± 0.0368 (n=58) |
| P1 | 40 | 39 | +0.0100 ± 0.0629 (n=39) | -0.0011 ± 0.0442 (n=39) |
| SC0 | 51 | 45 | +0.0135 ± 0.0446 (n=45) | +0.0309 ± 0.0509 (n=45) |
| SC1 | 33 | 31 | +0.0566 ± 0.0825 (n=31) | +0.0088 ± 0.0721 (n=31) |
| SC2 | 40 | 39 | +0.0585 ± 0.0668 (n=39) | +0.0349 ± 0.0306 (n=39) |
| SC3 | 35 | 34 | +0.0484 ± 0.0529 (n=34) | +0.0091 ± 0.0418 (n=34) |
| SP1 | 66 | 63 | +0.0591 ± 0.0442 (n=63) | +0.0184 ± 0.0354 (n=63) |
| SP2 | 90 | 90 | +0.0082 ± 0.0336 (n=90) | +0.0126 ± 0.0254 (n=90) |
| T1 | 56 | 56 | +0.0742 ± 0.0495 (n=56) | -0.0388 ± 0.0826 (n=56) |
| toplam | 1313 | 1286 | +0.0316 ± 0.0097 (n=1286) | +0.0129 ± 0.0085 (n=1286) |

## Kağıt bahisler
| kural | bahis | açık | sonuçlanan | ort. oran | ROI_% | CLV_ort_% | CLV ±GA_% | CLV>0_% |
|---|---|---|---|---|---|---|---|---|
| Model | 1466 | 35 | 1431 | 3.08 | -15.80 | -7.72 | 0.45 | 16.42 |
| Keskin açılış adil fiyatı (model yok) | 10 | 0 | 10 | 3.57 | -71.20 | -1.78 | 4.47 | 40.00 |
| Model + keskin piyasa onayı (predict'teki VALUE kuralı) | 19 | 1 | 18 | 4.37 | -23.33 | -0.16 | 4.40 | 55.56 |

Kurallar backtest'tekiyle aynı (bkz. reports/backtest_summary.md → Strateji karşılaştırması).

## İddaa fiyatlarının değeri (keskin kapanışa göre CLV)

| grup | sonuç sayısı | maç | ort. oran | CLV ilk oran_% | ±GA_% | CLV son oran_% | CLV>0_% | ROI_% |
|---|---|---|---|---|---|---|---|---|
| Tüm İddaa fiyatları | 7498 | 1510 | 2.63 | -14.39 | 0.18 | -14.45 | 2.01 | -15.94 |
| İddaa > keskin açılış adil fiyatı | 9 | 8 | 2.87 | -0.93 | 6.02 | -14.27 | 33.33 | -71.78 |
| Model edge ≥ %3 (onaysız) | 876 | 613 | 4.22 | -17.46 | 0.71 | -17.66 | 4.11 | -28.13 |
| Model edge + keskin onay (VALUE) | 4 | 4 | 2.93 | 3.00 | 10.83 | -11.77 | 50.00 | -36.50 |

Sonuçlanmamış (açık) maç: 288. 'İlk oran' = İddaa'da ilk görülen, 'son oran' = başlamadan önceki son kayıt. Oran = `odd` (ekrandaki; `wodd` ayrıca kayıtlı). Ayrıntı: tracking/iddaa_clv.csv
