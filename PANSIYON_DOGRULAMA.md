# Türkiye'deki yatılı lise kayıtlarını doğrulama yöntemi

## Önerilen birincil kaynak

Millî Eğitim Bakanlığı Meslekî ve Teknik Eğitim Genel Müdürlüğünün **Pansiyonlu Okullar** sayfası, okul adıyla birlikte il, ilçe, kurum kodu, kız/erkek kontenjanı, toplam kontenjan ve toplam yatılı öğrenci bilgilerini yayımlar:

- https://mtegm.meb.gov.tr/kurumlar/?p=pansiyonluokullar

Bu liste özellikle mesleki ve teknik eğitim kurumları için değerlidir; Türkiye'deki bütün lise türlerini kapsadığını varsaymayın. Anadolu, fen, imam hatip ve diğer lise türlerinde kayıtları MEB'in resmî kurum bilgileriyle, ilgili il/ilçe millî eğitim müdürlüğüyle ve okulun resmî pansiyon duyurusuyla ayrıca teyit edin.

Genel MEB kurum arama sayfası:
- https://mtegm.meb.gov.tr/kurumlar/?p=kurum

## Veri doğrulama süreci

1. Okulu yalnızca adıyla değil, MEB kurum koduyla eşleştirin. Aynı/benzer adlı okulları karıştırmayın.
2. Resmî MEB kaydında pansiyon bulunduğu bilgisi olup olmadığını kontrol edin.
3. Mümkünse okulun resmî sayfasındaki pansiyon iletişim/başvuru bilgileriyle çapraz kontrol edin.
4. Kaynak açık değilse okul yönetiminden veya ilgili il/ilçe millî eğitim müdürlüğünden yazılı teyit alın.
5. Kontenjan ve doluluk gibi değişebilen alanları her eğitim-öğretim yılı başında, ayrıca kaynaktan yeni veri geldiğinde yenileyin.
6. Birbirini tutmayan veya eski kayıtları otomatik olarak "yatılı" kabul etmeyin; incelemeye alın.

## Önerilen kayıt alanları

Her lise kaydı için şu alanları tutun:

| Alan | Açıklama |
|---|---|
| `institution_code` | MEB kurum kodu; ana eşleştirme anahtarı |
| `boarding_status` | `verified`, `not_boarding`, `pending` veya `unknown` |
| `boarding_source_url` | Resmî kaydın bağlantısı |
| `verified_at` | Son kontrol tarihi |
| `verified_by` | Kontrolü yapan yetkili/ekip |
| `girls_capacity` / `boys_capacity` | Kaynakta yayımlanıyorsa pansiyon kontenjanları |
| `total_boarding` | Kaynakta yayımlanıyorsa yatılı öğrenci sayısı |
| `academic_year` | Bilginin geçerli olduğu eğitim-öğretim yılı |
| `verification_note` | Kaynağın kapsamı veya belirsizlik notu |

## Arayüzde nasıl gösterilmeli?

- `verified`: "Yatılılık bilgisi doğrulandı" etiketi gösterin.
- `pending`: "Pansiyon bilgisi kontrol ediliyor" gösterin.
- `not_boarding`: Yatılı lise aramasında göstermeyin; genel okul aramasında kalabilir.
- `unknown`: "Yatılılık durumu doğrulanmadı" gösterin.

Yalnızca `verified` durumundaki kayıtları "Yatılı liseler" filtresinde gösterin. Bir okulun pansiyonunun bulunması, o yıl boş kontenjan olduğu veya her öğrencinin kabul edileceği anlamına gelmez; kontenjan bilgisini ayrı ve tarihli tutun.

## Bu depodaki mevcut durum

`schools.json` şu anda dörtlü dizi kayıtları içeriyor: il, ilçe, okul adı ve kurum kimliği. Lise kayıtları için doğrulanmış pansiyon durumu alanı henüz yok. Bu yüzden landing page lise türünü genel "Lise" olarak gösterir ve doğrulanmamış olabileceğini açıkça belirtir. Resmî kaynakla kayıtlar eşleştirildikten sonra ayrı doğrulama alanları eklenmelidir.
