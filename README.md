# Amazon Stock Price Prediction

Bu projede Amazon (AMZN) hisse senedinin kapanış fiyatı zaman serisi kullanılarak farklı tahmin modelleri karşılaştırılmıştır.

## Kullanılan Veri

Veri seti:
`AMZN_2006-01-01_to_2018-01-01.csv`

Veri setinde 2006-01-03 ile 2017-12-29 arasındaki Amazon hisse senedi verileri bulunmaktadır.

Kullanılan temel değişken:
- Close

Ayrıca günlük getiri (Return) değeri hesaplanmıştır.

## Kullanılan Modeller

Projede dört farklı yaklaşım karşılaştırılmıştır:

1. Naive Baseline
2. Close-LSTM
3. Return-LSTM
4. GRU

LSTM ve GRU modellerinde:
- Hidden size: 64
- Layer sayısı: 2
- Sequence length: 20
- Optimizer: Adam
- Learning rate: 0.001

## Model Sonuçları

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Return-LSTM | 8.3170 | 152.0211 | 12.3297 | 0.9953 |
| GRU | 8.3196 | 152.1046 | 12.3331 | 0.9953 |
| Naive Baseline | 8.3674 | 153.1336 | 12.3747 | 0.9952 |
| Close-LSTM | 230.3841 | 68400.6848 | 261.5352 | -1.1301 |

## Sonuç

Bu çalışmada en iyi sonuç Return-LSTM modeli tarafından elde edilmiştir.

Return-LSTM modeli 8.3170 MAE, 12.3297 RMSE ve 0.9953 R² değerlerine ulaşmıştır.

GRU modeli de Return-LSTM'e oldukça yakın sonuç vermiştir.

Doğrudan Close değerini tahmin eden Close-LSTM modeli ise diğer yöntemlere göre belirgin şekilde daha kötü performans göstermiştir.

Sonuçlar, bu veri seti ve uygulanan yöntemler kapsamında günlük getiri (Return) üzerinden tahmin yapmanın doğrudan kapanış fiyatını tahmin etmeye göre daha başarılı olduğunu göstermektedir.
