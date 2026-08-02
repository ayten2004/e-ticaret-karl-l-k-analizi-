# E-Ticaret Karlılık Analizi ve OLS Regresyon Modeli

Bir e-ticaret platformunun satış verisine bakıp karlılığı ne belirliyor diye 
araştırdım. Asıl derdim kod yazmak değildi, şirketin indirim politikası 
hakkında işe yarar bir şey söyleyebilmekti.

## Kullanılan Araçlar
Python (Pandas, Statsmodels, Matplotlib, Seaborn)

## Yöntem
Önce VIF testiyle değişkenler arasında çoklu bağlantı var mı baktım. 
Sales (3.15) ve Shipping_Cost (2.96) dahil hepsi sınırın altındaydı, 
o yüzden direkt OLS modeline geçtim.

## Bulgular
Discount'un katsayısı -222 çıktı (p=0.000) — yüksek indirimler kârı 
sıfırın altına çekiyor, grafikte de aynısı görünüyor. Kategoriler arasında 
Teknoloji açık ara önde. Model R²=0.319, yani elimdeki 4-5 metrik kârlılıktaki 
değişimin yaklaşık üçte birini açıklıyor — düşük ama anlamlı.

## Ne demek bu?
Şirket pazar payı için indirim yapıyor ama bu indirimler aslında zarar 
yazdırıyor. Mantıklı adım: indirimi kıs, zaten kâr marjı yüksek olan 
teknoloji kategorisine ağırlık ver.

## Hakkımda
**Cansu Ayten** — Necmettin Erbakan Üniversitesi, İstatistik (3. sınıf)
İlgi alanlarım: veri analizi, istatistiksel modelleme, siber güvenlik ve ağ teknolojileri
Araçlar: Python, R, MATLAB, SPSS, Excel
LinkedIn: linkedin.com/in/cansu-ayten-002a57299 | GitHub: github.com/ayten2004

