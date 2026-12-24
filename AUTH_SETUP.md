# AUTH_SETUP.md — esrıca Kimlik Doğrulama ve Okul Seçimi

## Amaç

Uygulama ilk açıldığında kullanıcıdan konum ve okul bilgisi alınır. Seçim sırası:

**İl → İlçe → Okul → Kullanıcı rolü / giriş**

Okul listesi örnek veya rastgele verilerden oluşturulmaz. Yalnızca kaynağı ve son doğrulama tarihi kayıtlı gerçek kurumlar gösterilir.

## 1. İlk açılış akışı

1. Kullanıcı uygulamayı açar; okul seçimi ekranı gösterilir.
2. İl alanında Türkiye'nin illeri listelenir.
3. İl seçilince yalnızca o ile bağlı ilçeler yüklenir.
4. İlçe seçilince okul türü filtresi (Lise / Üniversite / Tümü) ve okul listesi etkinleşir.
5. Okul listesi yalnızca seçilen il ve ilçedeki doğrulanmış kurumları döndürür.
6. Kullanıcı okulunu seçtikten sonra Öğrenci, Öğretmen/Personel, Veli veya Okul yönetimi akışına geçer.
7. İl değişirse ilçe ve okul; ilçe değişirse okul seçimi sıfırlanır.

Arayüz kuralları:
- İlçeler, il seçilmeden seçilebilir olmamalıdır.
- Okullar, ilçe seçilmeden yüklenmemelidir.
- Yükleniyor, sonuç bulunamadı ve veri kaynağına erişilemiyor durumları ayrı gösterilmelidir.
- Arama ve okul türü filtresi sunulmalıdır.
- Okul bulunamazsa doğrulanmış okul ekleme talebi yolu sunulmalıdır. Serbest metinle okul üyeliği oluşturulmamalıdır.
- Okul seçimi okul UUID'si ile saklanmalı; okul adı tek başına kimlik olarak kullanılmamalıdır.

## 2. Gerçek veri kaynakları ve doğrulama

### İl ve ilçe verisi
- İl/ilçe referans verisi resmi kamu idari kayıtlarından alınmalıdır.
- Kaynak, indirme/API adresi, lisans/kullanım koşulları ve veri sürümü kaydedilmelidir.
- İlçe-il ilişkisi resmi idari kodlarla tutulmalıdır; yalnızca ad metnine göre eşleştirme yapılmamalıdır.
- İl/ilçe verisi okul verisinden bağımsız referans tablolarında tutulmalıdır.

### Okul verisi
- Liseler için Millî Eğitim Bakanlığı'nın kamuya açık kurum/okul kayıtları veya resmi okul arama hizmeti kullanılmalıdır.
- Üniversiteler için Yükseköğretim Kurulu'nun (YÖK) resmi üniversite/kurum kayıtları kullanılmalıdır.
- Kaynakta ilçe bilgisi yoksa ilçe eşleştirmesi doğrulanmadan otomatik varsayım yapılmamalıdır.
- Resmi, makine tarafından erişilebilir API veya indirilebilir veri seti yoksa var olmayan bir API adresi varsayılmamalıdır. İzin verilen resmi veri indirme yöntemiyle kontrollü içe aktarma süreci kurulmalıdır.
- Web sayfaları kullanım koşullarına aykırı biçimde kazınmamalıdır. Atıf, lisans ve güncelleme koşulları kontrol edilmelidir.
- Demo/örnek okul kayıtları gerçek kurum gibi sunulmamalıdır.

Her okul kaydında şu kaynak metaverileri tutulmalıdır:
- source_name: kurum verisinin alındığı resmi kaynak
- source_url: kaynak bağlantısı
- source_record_id: kaynak sistemdeki kurum kimliği (varsa)
- last_verified_at: son doğrulama zamanı
- dataset_version: içe aktarılan veri sürümü
- is_active: kurumun güncel olarak listelenip listelenmediği

Veri güncelleme işi periyodik çalıştırılmalı; yeni kayıtlar, kapanan/taşınan kurumlar ve ilçe değişiklikleri doğrulanmalıdır. Kaynakta bulunmayan alanlar uydurulmamalı, boş bırakılmalıdır.

## 3. Önerilen veri modeli (Supabase / PostgreSQL)

- provinces: id, official_code, name, is_active
- districts: id, province_id, official_code, name, is_active
- schools: id, district_id, name, school_type (high_school / university), official_code, source_name, source_url, source_record_id, dataset_version, last_verified_at, is_active
- profiles: id (auth.users ile aynı UUID), display_name, school_id, role, membership_status
- school_invites: id, school_id, role, token_hash, expires_at, max_uses, use_count, revoked_at, created_by

school_type yalnızca desteklenen değerleri kabul etmelidir. districts.province_id ve schools.district_id yabancı anahtar olmalıdır. Okul kimliği seçilen il/ilçe ile sunucu tarafında doğrulanmalıdır.

## 4. Önerilen API akışı

İstemci doğrudan kaynak sitelere bağlanmak yerine uygulamanın veri katmanını kullanmalıdır:
- GET /api/provinces — aktif iller
- GET /api/provinces/:provinceId/districts — seçilen ilin ilçeleri
- GET /api/districts/:districtId/schools?type=high_school|university — seçilen ilçenin aktif okulları

Bu yollar önerilen sözleşmelerdir; mevcut projede uygulanmış kabul edilmemelidir. Supabase kullanılıyorsa aynı sorgular güvenli view/RPC veya uygun RLS politikalarıyla gerçekleştirilebilir.

Sorgu kuralları:
- İlçe sorgusu province_id ile filtrelenir.
- Okul sorgusu district_id, is_active ve isteğe bağlı school_type ile filtrelenir.
- Sunucu, seçilen okulun gerçekten seçilen ilçeye ve ile bağlı olduğunu doğrular.
- Sonuçlar sayfalama ve arama desteğiyle döndürülür.
- Referans tabloları herkese okunabilir olabilir; yazma işlemleri yalnızca yetkili süreçlerce yapılmalıdır.

## 5. Kimlik doğrulama ve okul üyeliği

E-posta OTP doğrulaması yalnızca e-posta adresinin kontrolünü sağlar; kişinin seçtiği okula ait olduğunu veya seçtiği role sahip olduğunu kanıtlamaz.
- Supabase Auth kullanıcı kimliğini doğrulamak için kullanılabilir.
- Okul üyeliği ve rol, güvenilir sunucu tarafı süreçte doğrulanmalıdır.
- İstemciden gelen role, school_id veya yönetici bayrağına tek başına güvenilmemelidir.
- Davet kodları tahmin edilmesi zor üretilmeli, veritabanında düz metin yerine hash olarak saklanmalı, süre ve kullanım sınırı içermeli ve iptal edilebilir olmalıdır.
- Davet kullanımı sunucu tarafında atomik olarak tüketilmelidir.
- Yönetici rolü yalnızca yetkili okul yöneticisinin daveti veya ayrı bir doğrulanmış yönetim süreciyle atanmalıdır.
- RLS politikaları kullanıcının yalnızca üyesi olduğu okulun izin verilen verilerine erişmesini sağlamalıdır.
- Servis rolü anahtarı veya başka gizli anahtarlar tarayıcı koduna konulmamalıdır.

## 6. Hata ve boş durumları

- İl verisi yüklenemedi: yeniden dene.
- Seçilen ilde ilçe bulunamadı: veri kaynağını kontrol et.
- Seçilen ilçede okul bulunamadı: filtreyi değiştir veya okul ekleme talebi gönder.
- Okul verisi güncel değil: son doğrulama tarihi göster.
- Kaynak geçici olarak erişilemiyor: sahte kayıt göstermek yerine hata/önbellek durumu bildir.

Önbellek kullanılabilir; ancak kaynağın güncellik tarihi gösterilmeli ve eski veri güncelmiş gibi sunulmamalıdır.

## 7. Kabul kriterleri

- İlk açılışta il seçimi görünür.
- İl seçilmeden ilçe, ilçe seçilmeden okul seçilemez.
- İl değişince alt seçimler sıfırlanır.
- İlçe ve okul listeleri seçime göre filtrelenir.
- Her listelenen okulun izlenebilir resmi kaynağı ve doğrulama tarihi vardır.
- Resmi kaynağı doğrulanamayan okul gerçek okul olarak gösterilmez.
- Kullanıcı seçtiği okul/rol bilgisini istemciyi değiştirerek yetkisiz biçimde yükseltemez.
- Yükleniyor, boş sonuç ve hata durumları test edilmiştir.

## 8. Uygulama notu

Bu dosya mimari ve geliştirme gereksinimlerini tanımlar. Tek başına veri kaynağı entegrasyonunu, veritabanı tablolarını, API endpoint'lerini veya RLS politikalarını oluşturmaz. Gerçek veri sağlayıcısının kesin endpoint/indirme adresi, erişim izni ve kullanım koşulları uygulamaya geçmeden önce resmi kaynak üzerinden doğrulanmalı ve proje yapılandırmasına kaydedilmelidir.
