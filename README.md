# SAVEPAW
yapay-zeka-destekli-sokak-hayvanları-uygulaması
1. Giriş
Bu doküman, SavePaw – Yapay Zeka Destekli Sokak Hayvanı Yardım Uygulaması için geliştirilen yazılım modüllerinin, bileşenlerinin ve etkileşimlerinin teknik mimarisini açıklar. Amaç; sistemin ölçeklenebilir, güvenli, sürdürülebilir ve kullanıcı dostu bir yapıda tasarlanmasını sağlamaktır.
2. Genel Sistem Mimarisi
2.1 Mimari Katmanlar
Sistem çok katmanlı (multi-tier) bir mimariyle tasarlanmıştır.
Katmanlar:
1.	Sunum Katmanı (Presentation Layer): Mobil istemci (React Native / Flutter).
○	Kullanıcı ve Veteriner modülleri için iki ayrı UI seti.
○	Google Maps SDK, AI sonuç ekranları, bildirim yönetimi.
2.	Uygulama Mantığı Katmanı (Application Layer): REST/GraphQL API Gateway (Node.js + Express).
○	Yetkilendirme, doğrulama, iş akışı kontrolü.
○	Escrow ödeme, AI analiz tetikleyicileri, raporlama servisi.
3.	Veri Katmanı (Data Layer): PostgreSQL + Firebase Firestore hibrit yapısı.
○	PostgreSQL: ilişkisel veriler (kullanıcılar, vakalar, ödemeler).
○	Firestore: gerçek zamanlı olaylar ve hikaye kartları.
4.	Yapay Zeka Katmanı (AI Layer): TensorFlow Lite + OpenCV (Cihaz üstü ve bulut destekli).
○	Görsel sınıflandırma, tür tanıma, sağlık durum tespiti.
○	Model güncellemeleri bulut tarafından versiyonlanır.
5.	Entegrasyon Katmanı (Integration Layer):
○	Ödeme: Stripe / Iyzico / PayPal
○	Harita: Google Maps API
○	Bildirim: Firebase Cloud Messaging
○	Analitik: Google Analytics + Sentry
6.	Yönetim ve İzleme Katmanı (Admin & Monitoring Layer):
○	Admin paneli, SLA takibi, loglama (ELK Stack).
○	Güvenlik duvarı, veri maskeleme, API limit kontrolleri.
3. Modüler Sistem Mimarisi
Aşağıda sistemin ana modülleri, alt bileşenleri ve veri akışları detaylandırılmıştır.
3.1 Kullanıcı Modülü
3.1.1 Fonksiyonel Bileşenler
●	Kullanıcı Yönetimi: Kayıt, oturum açma, profil, rozet puanı.
●	Vaka İhbarı: Fotoğraf + açıklama + konum kaydı.
●	Harita Görünümü: Tüm aktif vakaların filtrelenmesi.
●	Bağış Akışı: Mikro-bağış, geçmiş, teşekkür rozetleri.
●	Sahiplendirme: Başvuru, onay, takip.
●	Bildirimler: Yakın vaka, kampanya tamamlandı, hikaye güncellemeleri.
3.1.2 Veri Akışı (Kullanıcı)
Kamera → AI Servisi → Vaka API → Veri Tabanı → Harita Servisi → Kullanıcı UI
3.1.3 Güvenlik
●	JWT Token bazlı kimlik doğrulama.
●	Kullanıcı konumu gizlilik ilkelerine uygun (GDPR).
●	Rate Limiting: flood/sahte ihbar engelleme.

3.2 Veteriner Modülü
3.2.1 Fonksiyonel Bileşenler
●	Veteriner Profili: Klinik doğrulaması, çalışma saatleri, konum.
●	Vaka Listeleme: Yakın vakalar + aciliyet filtresi.
●	Vaka Kabulü: Tahmini maliyet, tedavi planı, rapor yükleme.
●	Ödeme Akışı: Escrow fonlaması, komisyon kesintisi.
●	Raporlama: Tedavi süreci, fotoğraf/video ekleme.
●	Barınak / Sahiplendirme Transferi: Kurtarılan hayvanın yönlendirilmesi.
3.2.2 Veri Akışı (Veteriner)
Harita → Vaka Servisi → Fonlama Servisi → Escrow → Raporlama → Hikaye Kartı → Kullanıcı Arayüzü
3.2.3 SLA (Hizmet Düzeyi Anlaşmaları)
Süreç	Zaman Limiti	Açıklama
İlk Yanıt	15 dk	Acil (Kırmızı) vakalarda kabul/red bildirimi
İlk Muayene	2 saat	Kabulden sonra ilk raporun yüklenmesi
Tam Rapor	24 saat	Tedavi sonrası fotoğraf ve not girişi

3.3 AI Analiz Modülü
3.3.1 Fonksiyonlar
●	Görsel sınıflandırma (ResNet50 Lite).
●	Nesne tespiti (YOLOv8 Mobile).
●	Durum skorlaması (softmax: 0–1 arası aciliyet).
●	Otomatik renk kodu üretimi (yeşil–kırmızı).
3.3.2 Akış
Fotoğraf → OpenCV Ön İşleme → Model Inference → Sonuç JSON → API → Harita
3.3.3 Model Güncelleme Politikası
●	Model sürümü AIvX.Y olarak işaretlenir.
●	Cihaz tarafında versiyon kontrolü, delta güncelleme (min bandwith).
●	Feedback verileri anonim şekilde model eğitimine katkı sağlar.
3.4 Fonlama & Ödeme Modülü
3.4.1 İş Akışı
1.	Veteriner maliyeti girer → sistem bağış kampanyası açar.
2.	Gönüllüler mikro-bağış yapar.
3.	Escrow’da toplanan fonlar hedefe ulaşınca otomatik ödeme.
4.	Komisyon (%10) SavePaw hesabına aktarılır.
3.4.2 Güvenlik
●	PCI-DSS uyumlu ödeme altyapısı.
●	Bağış verileri tokenleştirilmiş biçimde saklanır.
●	Hedef tutmazsa otomatik iade.
3.5 Hikaye ve Raporlama Modülü
3.5.1 Hikaye Kartı Bileşenleri
●	Vaka Özeti (tür, tarih, konum, yardım edenler).
●	Tedavi Detayları ve Veteriner Raporu.
●	Bağış Geçmişi ve Katkı Yapanlar.
●	Son Durum: Sahiplendirildi / Barınakta.
3.5.2 Sosyal Etkileşim
●	Beğeni, yorum, teşekkür mesajı.
●	“Haftanın Kahramanları” dinamik liste.
3.5.3 Veri Akışı
Raporlama Servisi → Firestore → Kullanıcı Arayüzü → Hikaye Kartı Ekranı
3.6 Barınak & Sahiplendirme Modülü
●	Barınak kayıt sistemi: kapasite, konum, iletişim.
●	Sahiplendirme formu: kullanıcı bilgisi + değerlendirme puanı.
●	Onay mekanizması: admin + barınak yetkilisi doğrulaması.
●	Teslim belgesi (PDF + imza yükleme).
3.7 Bildirim & Analitik Modülü
●	Gerçek zamanlı push bildirimleri (Firebase Cloud Messaging).
●	Yakındaki acil vakalar, bağış hedefi tamamlandı, sahiplendirme duyurusu.
●	Kullanıcı davranışı analitiği: günlük aktif kullanıcı, bağış oranı, vaka çözüm süresi.
4. Mimari Diyagram (Yüksek Seviye)
[ Mobil Uygulama ] ⇄ [ API Gateway ] ⇄ [ Servis Katmanı ] ⇄ [ Veri Katmanı ]
↓ ↓ ↓ ↓
(AI Modülü) (Ödeme Servisi) (Barınak API) (Raporlama)

5. Güvenlik ve Erişim Modeli
●	OAuth 2.0 + JWT tabanlı erişim yönetimi.
●	Rol bazlı erişim (User, Vet, Shelter, Admin).
●	HTTPS zorunlu, TLS 1.3.
●	Veri maskeleme (konum, kimlik).
●	Loglama ve Denetim İzleri (Audit Trail).
6. Performans ve Ölçeklenebilirlik
●	API Gateway yatay ölçeklenebilir (Kubernetes / Docker Swarm).
●	Cache (Redis) ile sık sorgular hızlandırılır.
●	Harita sorguları coğrafi indeksleme (PostGIS).
●	Maksimum 2 saniye yanıt hedefi.
7. Gelecek Geliştirmeler (Roadmap)
●	AI Tahmin Modülü: Bölgesel vaka yoğunluk haritası.
●	Gamification: Kullanıcılar için seviye sistemi.
●	NFT Hayvan Hikayeleri (benzersiz dijital rozetler).
●	Web arayüzü (dashboard) geliştirme.
8. Sonuç
Bu modül tasarım mimarisi, SavePaw sisteminin fonksiyonel gereksinimlerini destekleyen teknik temeli oluşturur. Mimarinin ölçeklenebilirliği, güvenliği ve modülerliği sayesinde proje hem toplumsal hem teknik açıdan sürdürülebilir bir platform olarak gelişmeye uygundur.




<img width="468" height="634" alt="image" src="https://github.com/user-attachments/assets/8f199562-6219-49b4-bd3e-79685aeffb7b" />
