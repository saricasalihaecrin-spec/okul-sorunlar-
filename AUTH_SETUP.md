# E-posta doğrulama ve gönderim kurulumu

Landing page, Supabase Auth'ın e-posta OTP uç noktalarını kullanır. Kod üretme ve doğrulama uygulama tarafından yapılmaz; Supabase Auth yapar. Gerçek kullanıcılara e-posta teslim etmek için Supabase projesinde özel SMTP sağlayıcısı yapılandırılmalıdır. Supabase'in varsayılan gönderim servisi yalnızca ekip üyelerine e-posta gönderebilir ve üretim için uygun değildir.

## 1. Supabase bağlantısını GitHub Pages'e tanıtın

GitHub deposunda **Settings → Secrets and variables → Actions → Variables** bölümünde şu iki repository variable'ı tanımlayın:

- `SUPABASE_URL`: `https://PROJECT_REF.supabase.co`
- `SUPABASE_PUBLISHABLE_KEY`: Supabase'in publishable key'i (`sb_publishable_...`)

Mevcut `.github/workflows/pages.yml` bu iki değişkeni derleme sırasında HTML'e ekler. Publishable key tarayıcıda görünür; bu normaldir. **Secret/service_role anahtarını hiçbir zaman buraya, HTML'e veya Git'e koymayın.**

## 2. Gerçek e-posta teslimatını açın

1. Supabase Dashboard'da **Authentication → Sign In / Providers → Email** bölümünde e-posta sağlayıcısını ve e-posta doğrulamasını etkin tutun.
2. Bir SMTP hizmeti seçin. Supabase'in desteklediği SMTP sağlayıcılarından biri Resend'dir; Supabase'in Resend entegrasyonu SMTP ayarlarını otomatik kurabilir.
3. Gönderici alan adını sağlayıcıda doğrulayın. Sağlayıcının verdiği SPF ve DKIM DNS kayıtlarını alan adınızın DNS yönetimine ekleyin; DMARC politikasını da ayarlayın.
4. Supabase Dashboard'da **Project Settings → Authentication → SMTP Settings** (arayüzdeki menü adı değişebilir) bölümünde özel SMTP'yi etkinleştirin. Sağlayıcının verdiği SMTP host, port, kullanıcı adı ve SMTP parolasını, ayrıca doğrulanmış gönderici e-posta adresi ve görünen adını girin.
5. Supabase **Authentication → URL Configuration** bölümüne gerçek GitHub Pages adresinizi ekleyin. OTP kodu akışı için uygulama kullanıcıyı aynı sayfada tutar.
6. **Authentication → Email Templates** bölümünde e-posta şablonunun OTP kodunu (`{{ .Token }}`) içerdiğini doğrulayın. Bu arayüz 6–10 haneli kod girişi bekler.
7. Kendi test adresinizle bir kod isteyin. Supabase Auth Logs ve SMTP sağlayıcısının teslimat kayıtlarında gönderim sonucunu kontrol edin.

SMTP parolası yalnızca Supabase'in SMTP ayar ekranına girilmelidir; GitHub değişkenlerine veya kaynak koduna eklenmemelidir. Proje ve gönderici alan adı ayarlarını proje sahibi/yetkili yetişkin yönetmelidir.

## 3. Uygulama akışı

- Kullanıcı Türkiye okul dizininden okulunu, okul türünü ve rolünü seçer.
- E-posta adresini gönderdiğinde uygulama Supabase `/auth/v1/otp` uç noktasını çağırır.
- Supabase Auth, özel SMTP üzerinden tek kullanımlık kodu yollar.
- Kullanıcı kodu girdiğinde uygulama `/auth/v1/verify` uç noktasını çağırır.
- Yeniden gönderim için arayüzde bekleme süresi ve Supabase rate limitleri uygulanır.

## 4. Okul ve rol güvenliği

E-posta doğrulaması yalnızca kullanıcının e-posta kutusuna erişimini doğrular. Öğrenci statüsünü, okul üyeliğini veya seçilen rolü kanıtlamaz. Üretimden önce davet kodu, okul üyeliği ve rol yetkileri backend tarafında doğrulanmalı; yalnızca istemcide seçilen role güvenilmemelidir.

## 5. Türkiye'deki yatılı lise kayıtları

Mevcut `schools.json` okul dizini lise kayıtlarının pansiyon durumunu içermiyor. Bu nedenle arayüzde okul türü "Lise" olarak gösterilir ve yatılılık durumu doğrulanmadığı açıkça belirtilir. Doğrulama yöntemi ve önerilen kaynaklar için `PANSIYON_DOGRULAMA.md` dosyasına bakın.
