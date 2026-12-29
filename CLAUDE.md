# CLAUDE.md

## Test ve kapsam
- Değiştirdiğin kısmın testlerini bir kez çalıştır. Tüm testleri en sonda bir kez çalıştır.
- Murat istemedikçe hız ölçümü yapma, eski ve yeni sürümü karşılaştırma, geçen testleri tekrarlama.
- İstenen işin içindeki küçük ve geri alınabilir kararları kendin ver, ne seçtiğini tek satırla yaz. İşin dışında kalan önerileri yapma, sonunda listele. Yayınlama, silme, ödeme ve görünümü değiştirme öncesinde Murat'a sor.
- Varsayılan çaba düşüktür (low). İnatçı hata, ödeme, güvenlik ve veri taşıma işlerinde orta çaba (medium) kullanılabilir; nedenini tek satırla yaz.
- Tekrarlaması zor hatalarda ve veri taşıma gibi riskli değişikliklerde gerektiği kadar kontrol et.
- Derleme, test ve emülatör gibi bilgisayarda yapılabilen işler Murat'ın bilgisayarında yapılır, GitHub Actions'ta değil. Site yayınları ve zamanlı güncellemeler bu kuralın dışındadır.
