# Esrıca giriş ekranı

Uygulama kaynağı `esrica (1).html`. Dizin aynı klasördeki `schools.json` üzerinden yüklenir. Yerel test için proje kökünde `python3 -m http.server 8000` çalıştırıp http://localhost:8000/ adresini açın.

## E-posta kodunu etkinleştirme

1. Supabase Auth içinde e-posta sağlayıcısını ve yeni kullanıcı kaydını etkinleştirin. Her ilk kod isteğinde Supabase Auth üzerinde kullanıcı kaydı oluşturulabilir.
2. [E-posta şablonlarında](https://supabase.com/docs/guides/auth/auth-email-passwordless) Magic Link mesajına `<p>Esrıca giriş kodun {{ .Token }}</p>` ekleyin. Sayısal kod uzunluğunu 6–10 hane seçin.
3. [Özel SMTP](https://supabase.com/docs/guides/auth/auth-smtp) ve doğrulanmış gönderici yapılandırın. Varsayılan gönderici yalnızca proje ekibinin testine uygundur. Gönderim limitlerini ayarlayın.
4. GitHub Settings → Secrets and variables → Actions → Variables altında `SUPABASE_URL` (https://PROJEKODU.supabase.co) ve `SUPABASE_PUBLISHABLE_KEY` (sb_publishable_ ile başlar) tanımlayın. Bunlar derlenen HTML'de herkese açıktır. Gizli anahtar, service_role veya SMTP parolası eklemeyin.
5. Actions → Esrica Pages → Run workflow → main ile yeniden yayınlayın. Test adresinizle kod gönderimini, yanlış ve doğru kodları, tekrar gönderimi ve çıkışı sınayın.

Bu demo doğrulama sonucunu yalnızca yerel arayüzde kullanır. Okul üyeliği, rol ataması ve davet kontrolü için sunucu tarafında yetkilendirme gereklidir. Gerçek öğrenci bildirimlerini toplamayın.

## Dizin

Her satır il, ilçe, kurum adı ve kimlik içerir. İlçe alanı üniversitelerde boştur.

- [MEB okul listesi](https://github.com/dalgali/MEB-okul-listesi/tree/0f2b3e6af008f283c1f9b43bdcbd1556eab8da1f) verisinden Türkiye illerinde bulunan lise adları seçildi. Pansiyon bilgisi bulunmaz. Özel liseler ve yeni kurumlar eksik olabilir.
- [2025 YÖK derlemesi](https://gist.github.com/EnesKeremAYDIN/bb15707ec79c589f3fb4cfdf4d11771b) üzerinden Türkiye'de il bilgisi bulunan üniversiteler ve İYTE. Bağımsız meslek yüksekokulları kapsam dışıdır.
- Dizin tarihli bir kopyadır. Okul eklerken mevcut kimlikleri değiştirmeyin.

### MEB listesi lisansı

MIT License

Copyright (c) 2026 cemaldalgali

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
