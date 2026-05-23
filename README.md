# Odak 🎯

Odak, kullanıcıların odaklanma sürelerini takip etmelerine, günlük hedefler belirlemelerine ve verimliliklerini artırmalarına yardımcı olmak için tasarlanmış, modern ve kullanıcı dostu bir mobil uygulamadır. React Native ve Expo kullanılarak geliştirilmiştir.

## 🚀 Özellikler

- **Zamanlayıcı ve Odak Seansları:** Çalışma sürelerinizi (odak seanslarınızı) başlatın, durdurun ve takip edin. Her seansa özel başlıklar ekleyebilirsiniz.
- **Günlük Hedefler:** Günlük odaklanma hedefi belirleyin (örneğin, 180 dakika) ve gün içindeki ilerlemenizi anlık olarak görün.
- **Seri (Streak) Takibi:** Her gün düzenli çalışarak serinizi artırın. Mevcut serinizi ve en uzun serinizi takip ederek motivasyonunuzu yüksek tutun.
- **Detaylı İstatistikler:** Günlük ve haftalık bazda çalışma saatlerinizi grafikler üzerinden detaylı olarak analiz edin.
- **Yerel Veri Depolama:** Tüm verileriniz cihazınızda güvenli bir şekilde saklanır (AsyncStorage).
- **Arka Plan Bildirimleri:** Seanslarınız ve hedefleriniz hakkında bilgilendirmeler alın.
- **Modern Arayüz:** Akıcı animasyonlar, gradient renkler ve şık ikonlarla zenginleştirilmiş kullanıcı deneyimi.

## 🛠 Teknolojiler ve Kütüphaneler

Bu proje geliştirilirken aşağıdaki modern teknolojiler ve kütüphaneler kullanılmıştır:

- **Framework:** React Native, Expo, Expo Router
- **Durum Yönetimi (State Management):** Zustand
- **Veri Depolama (Storage):** `@react-native-async-storage/async-storage`
- **Grafikler ve Veri Görselleştirme:** `react-native-gifted-charts`
- **Bildirimler:** `@notifee/react-native`
- **Animasyonlar:** `react-native-reanimated`
- **Tasarım & UI:** `react-native-linear-gradient`, `@expo/vector-icons`
- **Dil:** TypeScript

## 📂 Proje Yapısı

```text
Odak/
├── app/                  # Expo Router sayfaları (Uygulama ekranları)
│   ├── (tabs)/           # Alt sekme (tab) yönlendirmeleri (Ana Sayfa, Günlük, Haftalık)
│   └── _layout.tsx       # Ana yönlendirme şablonu
├── assets/               # Resimler, fontlar ve ikonlar
├── components/           # Yeniden kullanılabilir arayüz bileşenleri (Örn. Zamanlayıcı, Grafik)
├── constants/            # Sabit değerler (Renk paletleri, temalar, ayarlar)
├── hooks/                # Özel React Hook'ları
├── store/                # Zustand durum yönetim dosyaları (sessionStore, settingsStore)
├── utils/                # Yardımcı fonksiyonlar ve AsyncStorage işlemleri
├── app.json              # Expo yapılandırma dosyası
└── package.json          # Proje bağımlılıkları ve betikler (scripts)
```

## ⚙️ Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için aşağıdaki adımları izleyin:

### Gereksinimler

- Node.js (Güncel sürüm)
- npm, yarn veya pnpm
- Expo CLI
- iOS için Xcode (Mac kullanıcıları için) veya Android Studio (Android emülatörü için) ya da fiziksel cihazda test için "Expo Go" uygulaması.

### Adımlar

1. **Projeyi klonlayın veya indirin:**
   ```bash
   git clone <repo-url>
   cd Odak
   ```

2. **Bağımlılıkları yükleyin:**
   ```bash
   npm install
   # veya
   yarn install
   ```

3. **Uygulamayı başlatın:**
   ```bash
   npx expo start
   ```

4. **Çalıştırma:**
   - Terminalde beliren QR kodu telefonunuzdaki **Expo Go** uygulaması ile okutarak uygulamayı cihazınızda test edebilirsiniz.
   - iOS emülatörü için `i` tuşuna, Android emülatörü için `a` tuşuna basın.

## 🤝 Katkıda Bulunma

Eğer projeye katkıda bulunmak isterseniz, lütfen bir _Pull Request_ açmadan önce yapacağınız değişikliklerle ilgili bir _Issue_ oluşturarak tartışın. 

## 📝 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. Daha fazla bilgi için lisans dosyasına göz atın.
