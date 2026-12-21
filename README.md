# E-Ticaret Kârlılık Analizi: İndirim Ne Zaman Zarar Ettiriyor?

51.290 satırlık satış verisinde indirim oranı ile kâr arasındaki ilişkiyi inceledim.

## Bulgular

| İndirim | Satır | Kâr marjı | Zararlı satır oranı |
|---|---|---|---|
| İndirimsiz | 29.009 | %25,3 | %0 |
| %1-10 | 4.679 | %17,2 | %19 |
| %11-20 | 6.274 | %9,9 | %23 |
| %21-30 | 967 | -%5,5 | %62 |
| %31-40 | 3.400 | -%23,7 | %80 |
| %40 üstü | 6.961 | -%74,1 | %98 |

- **%20'yi aşan her indirim bandı zarar ediyor.** Bu satırlar satışın %15,3'ü ve toplam 814.682 birim zarar yazıyor.
- Regresyonda indirimdeki 10 puanlık artış, satır başına yaklaşık 22 birim daha düşük kârla ilişkili (p < 0,001).

![Kâr marjı](indirim_marj.png)

## Yöntem

- İndirim bantlarına göre kâr marjı ve zararlı satır oranı
- OLS regresyon: satış, adet, indirim, kargo maliyeti ve kategori (R² = 0,319)
- VIF ile çoklu bağlantı (en yüksek 2,51), Breusch-Pagan ile değişen varyans kontrolü
- Değişen varyans çıktığı için HC3 robust standart hatalar

## Sınırlılıklar

Veri gözlemsel, bu yüzden sonuçlar nedensellik göstermiyor. İndirim kaldırılırsa kaç satışın kaybolacağı bilinmediği için kazanç tahmini vermedim; bunun için A/B testi gerekir. Dosyada para birimi belirtilmiyor.

## Çalıştırma

`pip install -r requirements.txt`, ardından `analiz.ipynb`.

**Cansu Ayten**, Necmettin Erbakan Üniversitesi, İstatistik 4. sınıf · [LinkedIn](https://linkedin.com/in/cansu-ayten-002a57299)
