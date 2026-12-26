# Rivix — Plan ve Karar Notları

Son güncelleme: 26 Aralık 2026

Bu not, projeye başlamadan önce konuşulanların özetidir: neyi neden yapıyoruz,
hangi kararlar verildi, hangileri hâlâ açık.

## 1. Ne yapıyoruz

Rivix; Windows, macOS ve Linux'ta çalışan, yerel (native) bir masaüstü veritabanı
istemcisi. Hedef veritabanları: **PostgreSQL**, **MySQL** ve **MongoDB**
(container'da ya da uzak sunucuda olmaları fark etmez, hepsi ağ bağlantısı).

**Çıkış noktası:** pgAdmin 4'te büyük sorgu sonucu arayüzden alınmaya çalışılınca
uygulama donuyor. Rivix'in temel vaadi: **3-5 milyon satırlık sonuçta bile arayüz
donmaz.**

İsim: *rivus* (Latince: dere, akarsu) + x. Veriyi akıtarak çekme fikrine gönderme.

## 2. Temel ilkeler

1. **Arayüz asla bloklanmaz.** Ağ, disk ve ayrıştırma arayüz iş parçacığının
   dışında yürür; arayüz yalnızca yerleşim ve çizim yapar.
2. **Akıtarak çek.** Sürücü satırları sunucudan parça parça okur. İlk satırlar
   hemen ekrana gelir, sorgu her an iptal edilebilir.
3. **Arayüz veriyi tutmaz.** Tablo yalnızca ekranda görünen satırları ister
   (sanal liste). 5 milyon satır arayüz için sadece bir kaydırma çubuğu uzunluğudur.
4. **Sonuç diske yazılır.** Büyük sonuç bellekte değil, yerel geçici bir depoda
   durur (aday: SQLite ya da DuckDB). Sıralama, filtreleme ve dışa aktarma oradan yapılır.
5. **Her veritabanı kendi dilinde.** Ortak bir sorgu dili yok. PostgreSQL ve
   MySQL'de SQL, MongoDB'de kendi sorgu sözdizimi; sorgu sürücüye olduğu gibi iletilir.
6. **Tek motor, çok önyüz.** Çekirdek arayüzden bağımsız kütüphanelerdir;
   masaüstü uygulaması ve komut satırı aynı çekirdeği kullanır.
7. **Tamamen açık kaynak.** Kullanılan her parça açık lisanslı olmalı.

## 3. Verilen kararlar

| Konu | Karar | Gerekçe |
|---|---|---|
| Dil | **Rust** | Üç veritabanının da olgun sürücüsü var, tek komutla üç platforma derleniyor, çok iş parçacıklı akış kodunda bellek hatalarını derleme anında yakalıyor. C++'ta aynı sürücüleri üç platformda paketlemek tek kişi için ağır yük. |
| Arayüz | **GPUI + gpui-kit** | WebView/Electron yok, GPU'da çiziliyor. Zed editörü üretimde kullanıyor; metin editörü ve büyük listeler güçlü olduğu alan. Lisansı serbest. |
| Referans proje | **[11R5/Apix](https://github.com/11R5/Apix)** | Aynı teknoloji yığını (Rust + GPUI + gpui-kit, Apache-2.0). Arayüz kararları buradan alınacak. |
| Sorgu dili | Her veritabanının kendi dili | Bkz. ilke 5. |
| Geliştirme biçimi | Sürüm sürüm | Kapsamı küçük tutup her sürümde çalışan bir şey çıkarmak. |
| İsim | **Rivix** | Bkz. bölüm 7'deki çakışma notu. |

**Elenenler:** Avalonia/C# (beğenilmedi), Tauri (web arayüzü, Linux webview zayıf),
egui (SQL editörü zayıf, görünümü "araç" gibi), Slint (GPLv3 ya da özel lisans),
Qt (C++ katmanı, LGPL kuralları).

### Sürücüler (aday)

- PostgreSQL: `tokio-postgres`
- MySQL: `mysql_async`
- MongoDB: resmi `mongodb` sürücüsü

## 4. Apix'ten alınacak arayüz kararları

- **Yerleşim:** solda ağaç, üstte sekmeler, altta durum çubuğu, Ctrl+K komut paleti.
  - Koleksiyon ağacı → bağlantı / veritabanı / tablo ağacı
  - İstek alanı → sorgu editörü
  - Yanıt paneli → sonuç tablosu
- **Temalar:** TOML tema dosyaları, koyu/açık tema, vurgu rengi.
- **Çoklu dil desteği** (rust-i18n düzeni).
- **Sözdizimi renklendirme:** tree-sitter; SQL grameri eklenecek.
- **Crate yapısı:** çekirdek, komut satırı ve masaüstü ayrı crate'ler.

### Apix'ten farklı olacak yerler

- **Sonuç tablosu.** Apix'in tablo görünümü küçük JSON sonuçları için. Rivix'te
  tablo, veriyi diskteki depodan pencere pencere isteyen ayrı bir bileşen olmalı.
  Projenin en kritik arayüz parçası bu.
- **MongoDB görünümü.** Sonuç belge olduğu için hem ağaç hem düzleştirilmiş tablo
  görünümü gerekir.

## 5. Yol haritası

### v0 — Arayüzsüz çekirdek

- Bağlan, sorguyu akıt, diske yaz, iptal et.
- Ortak sürücü arayüzü: bağlan / çalıştır / satır akışı ver / iptal et.
- **Başarı ölçütü:** 5 milyon satırlık sorguda bellek kullanımı sabit kalır
  (terminalden kanıtlanır).

### v1 — İlk arayüz

- Sorgu editörü, sonuç tablosu (sanal, diskten beslenen), bağlantı yönetimi.
- Dışa aktarma (CSV).
- Önce PostgreSQL; MySQL ve MongoDB ardından.

### Sonraya bırakılanlar

- Şema tarayıcı
- Tabloda veri düzenleme
- Yönetim araçları (kullanıcılar, yedekleme, izleme)

## 6. Açık kararlar

| Konu | Durum | Ne zaman karar verilmeli |
|---|---|---|
| **Sonuç tablosunda veri düzenleme** olacak mı, salt okuma mı? | Açık | **v0'dan önce.** Mimari bunu baştan bilmeli. |
| **Lisans** | Açık | İlk commit'ten önce. |
| Yerel depo: SQLite mı DuckDB mi? | Açık | v0 sırasında, ölçerek. |
| Kendin için mi, satılacak ürün mü? | Açık | Lisans kararıyla birlikte. |

### Lisans seçenekleri

Belirleyici soru: biri kodu alıp kapalı kaynak ürün yaparsa bu sorun mu?

- **Apache-2.0** — Sorun değilse. Herkes kullanır, değiştirir, satar; patent
  koruması var; şirketler çekinmeden katkı verir. Apix ve GPUI ile aynı lisans.
- **GPLv3** — Sorunsa. Değiştirip dağıtan değişikliklerini açmak zorunda;
  "kimse kapatamasın" hedefini garanti eder. Bedeli: bazı şirketler uzak durur.
- **MIT** — Apache'nin patent maddesi olmayan sadesi.

Not: Apache'den GPL'e sonradan geçmek mümkün, tersi katkı veren herkesin onayını
gerektirir. Bu hukuki tavsiye değildir.

## 7. Riskler ve dikkat edilecekler

- **GPUI genç.** Apix, Windows'ta sağdan sola metin hatası için GPUI'nin bir
  parçasını yamalayıp projeye gömmek zorunda kalmış. Benzer yamalara hazır olmalı.
- **Linux.** Apix dokümanlarında Linux "henüz test edilmedi" olarak geçiyor.
  Üç platform şart olduğu için Linux erken denenmeli.
- **Kapsam.** DBeaver'ın tamamını yazmak yıllar sürer. Hedef: "sorgu çalıştır,
  sonucu donmadan gez, dışa aktar".
- **Rakip: DBX** ([t8y2/dbx](https://github.com/t8y2/dbx)). Açık kaynak, Tauri 2 +
  Vue 3, sanal kaydırmalı tablo, çok sayıda veritabanı. Başlamadan önce denenmeli:
  büyük sonuçta gerçekten donuyor mu? Rivix'in farkı webview'sız GPU arayüz ve
  sonucu diske akıtan çekirdek.
- **İsim çakışması.** Colorado merkezli Rivix adlı bir şirket coğrafi bilgi
  sistemi (nehir ağı analizi) yazılımı geliştiriyor. Alan farklı, ama aramalarda
  üstte çıkabilir ve ticari marka tescili sorun olabilir.
  - Boş olduğu görülenler (26.12.2026): crates.io, npm, PyPI'da `rivix`.
  - Bakılmayanlar: GitHub'da `rivix` kullanıcı/organizasyon adı, alan adları.
  - Yedek isimler: Amnix, Lectrix (crates.io'da boş; şirket çakışması taranmadı).

## 8. Mevcut araçlar hakkında notlar

- **pgAdmin 4:** Python (Flask) + JavaScript (React), masaüstünde Electron. Veri
  PostgreSQL → Python → JSON → tarayıcı tablosu yolunu izliyor; donmanın kaynağı bu.
- **Beekeeper Studio:** Electron + Vue. Ücretsiz sürümü GPLv3.
- **DBeaver Community:** Java; sonucu sayfa sayfa çekiyor. Şu an büyük sonuçlar
  için en sağlam ücretsiz seçenek.
