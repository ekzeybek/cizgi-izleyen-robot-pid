# Çizgi İzleyen Robot PID Simülatörü

**Canlı demo:** https://ekzeybek.github.io/cizgi-izleyen-robot-pid/

Beş sensörlü çizgi izleyen robotun PID ayarlarını tarayıcıda deneyin. Kurulum veya internet bağlantısı gerekmez.

1. `index.html` dosyasını tarayıcıda açın.
2. Bir pist seçin ve **Başlat** düğmesine basın.
3. Koşu tamamlanınca **Koşuyu referans al** düğmesine basın.
4. Bir katsayıyı değiştirin ve aynı pistte tekrar başlayın. Grafik işaretli sapmayı piksel olarak gösterir. Ortalama mutlak sapma, robotun çizgiden ortalama uzaklığıdır. Koşu erken bittiyse ortalamayı koşu sonucuyla birlikte değerlendirin.

Simülasyonda sensörler çizginin konumunu tahmin eder. Kp anlık hataya, Ki biriken hataya, Kd ise iki örnek arasındaki hata değişimine tepki verir. Model sabit 20 ms adım kullanır ve PWM değerlerini 0–130 aralığında sınırlar. Motor ataleti, kayma ve fiziksel sensör gürültüsü modellenmez. Katsayıları gerçek bir robota aktarmadan önce yeniden ayarlayın.

Katkı vermek için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bakın.

Lisans: 0BSD.

