# E-posta doğrulama kurulumu

Landing page'deki e-posta OTP akışı Supabase Auth ile hazırlanmıştır. GitHub Pages tek başına e-posta gönderemez; gerçek e-posta doğrulaması için bir Supabase projesi ve e-posta sağlayıcısı yapılandırılmalıdır.

## Ön koşullar

1. Supabase projesi oluşturun ve Authentication > Providers bölümünde Email sağlayıcısını etkinleştirin.
2. Authentication > URL Configuration bölümünde sitenin gerçek adresini Site URL ve Redirect URLs listesine ekleyin.
3. Authentication > Email Templates bölümünde OTP kodu içeren doğrulama e-postası şablonunu etkinleştirin. Uygulama 6–10 haneli OTP bekler.
4. Supabase projesinin URL ve publishable/anon key değerlerini dağıtım yapılandırmasında aşağıdaki global değişkene verin. **Service role key kesinlikle tarayıcıya veya Git deposuna konulmamalıdır.**

```html
<script>
  window.ESRICA_AUTH_CONFIG = {
    url: "https://PROJECT_REF.supabase.co",
    key: "SUPABASE_PUBLISHABLE_OR_ANON_KEY"
  };
</script>
```

Bu blok, `esrica (1).html` içindeki uygulama scriptinden önce yüklenmelidir. Yalnızca Supabase URL ve publishable/anon anahtarı istemci tarafında kullanılabilir.

## Akış

- Kullanıcı ülke, okul türü, okul ve rol seçer.
- E-posta ile devam ettiğinde Supabase Auth OTP e-postası gönderir.
- Kullanıcı e-postadaki kodu girer; uygulama `/auth/v1/verify` üzerinden doğrular.
- Gönderim tekrarları arasında istemci tarafında bekleme bulunur; Supabase rate limitleri de devrededir.

## Önemli mevcut sınırlar

- Bu dalda Türkiye okul dizini kullanılır. Diğer ülkeler için seçim arayüzü vardır, ancak uluslararası katalog henüz yoktur.
- Okul dizinindeki lise kayıtları yatılılık durumuna göre doğrulanmış değildir. Yatılı lise filtresi olarak sunulmadan önce resmî pansiyon bilgisiyle zenginleştirilmelidir.
- E-posta doğrulaması yalnızca e-posta kutusuna erişimi kanıtlar; kişinin öğrenci olduğunu veya seçtiği okula kayıtlı olduğunu kanıtlamaz.
- Davet kodu doğrulaması ve okul/rol yetkilendirmesi hâlâ sunucu tarafında uygulanmalıdır. Bu prototipte davet kodu artık başarılı giriş sağlamaz.
- Bu HTML prototipi Supabase kullanıcı oturumunu tam bir uygulama oturumu olarak yönetmez; gerçek üretim sürümünde sunucu tarafı üyelik/rol kontrolü ve güvenli oturum yönetimi eklenmelidir.
