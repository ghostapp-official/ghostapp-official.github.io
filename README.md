# 👻 Ghost Web Sitesi & GitHub Pages Kurulum Rehberi

Bu klasör (`website/`), Google Play Store ve Apple App Store mağaza onayları için zorunlu olan **Gizlilik Politikası (Privacy Policy)**, **Kullanım Koşulları (Terms of Service)**, **Hesap ve Veri Silme Talebi (Delete Account)** ve Google AdMob için **app-ads.txt** dosyalarını içerir.

---

## 🔒 Neden GitHub Organizasyonu (Organization)?
Kişisel GitHub hesabınızla (örn: `ahmet.github.io`) yayınlarsanız:
1. Kişisel kullanıcı adınız ve gerçek adınız URL'de ve GitHub profilinde görünür.
2. Anonimlik bozulur ve profesyonel bir şirket/stüdyo görüntüsü vermez.

**GitHub Organizasyonu açtığınızda:**
- Adınız veya kişisel profiliniz **asla görünmez**.
- Kurumsal bir isim olur: örn. `ghost-sanctuary` veya `ghost-official`.
- Web sitenizin adresi temiz ve profesyonel olur: `https://ghost-sanctuary.github.io/`

---

## 🚀 2 Dakikada GitHub Organizasyonu ve Web Sitesi Açma Adımları:

### 1. Adım: GitHub Organizasyonu Oluşturun
1. [github.com](https://github.com) hesabınıza giriş yapın.
2. Sağ üstteki profil fotoğrafınıza tıklayıp **"Your organizations"** seçeneğini seçin.
3. Yeşil renkli **"New organization"** butonuna tıklayın.
4. En soldaki **"Free" (Ücretsiz)** planı seçin ("Create a free organization").
5. **Organization account name:** İstediğiniz stüdyo/uygulama adını yazın:
   - Örn: `ghost-sanctuary` veya `ghost-app-official` veya `ghost-whisper`
6. **Contact email:** Uygulama için kullandığınız iletişim e-postasını girin.
7. "My personal account" seçeneğini işaretleyip **Next** ve ardından **Complete setup** diyerek organizasyonu oluşturun.

---

### 2. Adım: Organizasyon İçinde Depo (Repo) Oluşturun
1. Yeni açtığınız organizasyonun sayfasına gidin (`github.com/<organizasyon-adiniz>`).
2. **"Repositories" > "New repository"** butonuna tıklayın.
3. **Repository name** alanına tam olarak şunu yazın (Root domain için):
   - `<organizasyon-adiniz>.github.io`
   *(Örneğin organizasyon adınız `ghost-sanctuary` ise depo adı `ghost-sanctuary.github.io` olmalıdır)*
4. Depoyu **Public** olarak işaretleyin.
5. **Create repository** butonuna tıklayın.

---

### 3. Adım: Bu Klasördeki Dosyaları Yükleyin
Oluşturduğunuz depoya `website` klasöründeki şu dosyaları yükleyin:
- `index.html`
- `privacy.html`
- `terms.html`
- `delete-account.html`
- `app-ads.txt`
- `favicon.png`

*(GitHub arayüzünden doğrudan "uploading an existing file" diyerek dosyaları sürükleyip bırakabilir ve "Commit changes" yapabilirsiniz.)*

---

### 4. Adım: GitHub Pages'i Aktifleştirin
Eğer depo adı `<organizasyon-adiniz>.github.io` ise sayfalar otomatik yayına girer. Kontrol etmek için:
1. Deponun **Settings > Pages** sekmesine gidin.
2. **Source:** `Deploy from a branch` seçili olsun.
3. **Branch:** `main` (veya `master`) ve `/ (root)` seçip **Save** deyin.
4. Birkaç dakika sonra siteniz şu adreste yayında olacaktır:
   `https://<organizasyon-adiniz>.github.io/`

---

## 📱 Google Play Console / App Store'a Yapıştırılacak Linkler:

Siteniz açıldığında mağaza panellerine aşağıdaki linkleri doğrudan girebilirsiniz:

1. **Gizlilik Politikası URL'si (Privacy Policy URL):**
   `https://<organizasyon-adiniz>.github.io/privacy.html`

2. **Hesap ve Veri Silme URL'si (Delete Account URL - Play Store zorunlu alanı):**
   `https://<organizasyon-adiniz>.github.io/delete-account.html`

3. **Geliştirici Web Sitesi (Developer Website - AdMob app-ads.txt için):**
   `https://<organizasyon-adiniz>.github.io`

---

## 💰 İleride Google AdMob Eklerken Yapılacak Tek Şey:
AdMob hesabınızı açtığınızda size verilen Yayıncı Kimliğini (`pub-0000000000000000`), depodaki `app-ads.txt` dosyasındaki kimlik ile değiştirin. AdMob sitenizi otomatik olarak doğrulayacaktır!
