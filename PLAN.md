# DroidServer — Geliştirme Planı

Bu dosya, v0.1.0 iskeletinin üzerine eklenecek özelliklerin uygulama planıdır.
Claude Code ile faz faz ilerlemek için yazıldı: her fazda hedef, dokunulacak dosyalar,
adımlar, kabul kriterleri ve testler var. Fazlar bağımlılık sırasına göre dizildi.

---

## 0. Çalışma kuralları (her fazda geçerli)

**Mimari sınırlar**
- `core` modülü Android'e bağımlı OLAMAZ. Android API'si gerektiren her şey `app` modülünde,
  arayüz/soyutlama `core`'da durur (örnek: `SqlDriver` ↔ `AndroidSqlDriver`).
- İş mantığı `core`'da yazılır ve JVM testleriyle doğrulanır. `app` ince bir kabuktur.
- Kullanıcıya dönen hata ve log mesajları Türkçe; kod, tanımlayıcılar ve yorumlar mevcut stile uygun.
- SQL'e yazılan her tanımlayıcı `quoteIdent()`'ten geçer; istemciden gelen değerler her zaman parametre olarak bağlanır.
- Konfigürasyon şeması değiştiğinde `ServerConfig.version` artırılır ve eski sürümü okuyabilen
  bir dönüştürücü eklenir (bkz. Faz 1.4).

**Komutlar**
```bash
./gradlew :core:test            # her değişiklikten sonra
./gradlew :app:assembleDebug    # app'e dokunulduysa
./gradlew :app:lint             # faz sonunda
```
Android SDK yolu `local.properties` (`sdk.dir=...`) veya `ANDROID_HOME` ile verilir.

**Yeni bağımlılık eklerken:** sürümü `gradle/libs.versions.toml`'a ekle, Maven'deki güncel kararlı
sürümü kullan, Android'de (minSdk 26) çalıştığını doğrula. Saf Java/Kotlin kütüphaneleri tercih edilir.

**Faz tamamlanma tanımı:** testler yeşil, APK derleniyor, README'deki ilgili bölüm ve bu dosyadaki
onay kutuları güncel.

---

## Yol haritası özeti

| Faz | Konu | Bağımlılık | Boyut |
|---|---|---|---|
| 1 | Altyapı düzeltmeleri (dialect, şema farkı, deploy sırası) | — | M |
| 2 | Sihirbaz arayüzü | 1 | L |
| 3 | PostgreSQL | 1 | L |
| 4 | Gelişmiş filtre + ilişkiler | 1, (3) | M |
| 5 | Kullanıcılar ve yetki kuralları | 4 | L |
| 6 | Dosya yükleme + statik site | 5 | M |
| 7 | Özel iş mantığı (script) | 5 | L |
| 8 | Yedekleme, metrikler, web admin paneli | 5 | L |
| 9 | Erişim/TLS kolaylıkları, kendini güncelleme | — | M |
| 10 | Canlı abonelik, arama/indeksler, e-posta, OpenAPI | 5 | L |
| 11 | Webhook, toplu işlem/özet, koşullu kural, içe/dışa aktarma, API anahtarları, OAuth2, web push, çoklu profil | 10 | XL |
| 12 | Alan doğrulama, geçmiş/çöp kutusu, kotalar, iki adımlı doğrulama, performans, bulut yedeği, istemci SDK'sı, panelden şema | 11 | XL |
| 13 | Denetim kaydı, güvenlik duvarı, sağlık uyarıları, iş kuyruğu, uygulama şablonları, yerel ağ keşfi/QR, canlı kopya, İngilizce arayüz | 12 | XL |
| 14 | Özel roller, alan şifreleme, saklama süresi, görünümler, WebSocket kanalları, telefon özellikleri, uygulama kilidi, sorun giderici | 13 | XL |
| 15 | Ortam ve sırlar, kendi uygulamalarınız, bileşen kataloğu, Git'ten deploy | 14 | L |
| UI | Arayüz yenileme (tema, sunucu ekranı, durum panosu, boş durumlar, web paneli) | 15 | L |
| 16 | Otomasyon, formlar, GraphQL, YZ; hızlı ayar/widget, SMS girişi, Tasker, WebDAV; devralma, takımlar, CLI, MQTT | UI | XXL |
| 17 | Sağlamlaştırma ve yayın, panel eşitleme, güvenli bağlantılar, ev otomasyonu, geliştirici ve veri araçları, iletişim kanalları, yaygınlaştırma | 16 | XXL |
| 18 | Çevrimdışı istemci eşitleme, kopyalarla ölçek, konum ve takvim, medya, sayfa ve pano yapıcı, eklenti paketleri, yerel YZ, ödemeler | 17 | XXL |
| 19 | Play Store sürümü: iki yapı türü, bileşenler Play modülü olarak, SMS yolları, politika uyumu, mağaza ve yükleme | 18 | XL |
| 20 | Telegram kanalı: hesap bağlama, Telegram ile giriş, script ve otomasyondan mesaj | 19 | M |
| 21 | Ortak medya kitaplığı ve müzik sunucusu (Subsonic API) | 24 | XL |
| 22 | Ortak servis tanımı (portlar, birimler, yaşam döngüsü) ve TCP/UDP desteği | 24 | XL |
| 23 | Test geri bildirimi: mağaza kaydı, yeni ekran görüntüleri, paylaş, geri bildirim, Discussions | — | M |
| 24 | Lisans modeli: Play'de deneme sonu salt okunur, otomatik başlatma kapalı | 23 | M |
| 25 | Video hizmeti: klasör yayını, hazır HLS, altyazı, kalınan yer, Kodi, DLNA (akıllı TV) | 21 | XL |
| 26 | İsteğe bağlı container arka ucu (Runner içinde) | 22, 27 | XL |
| 27 | DroidServer Runner eklentisi: SMS ve container, iki sürüm aynı | 23 | L |
| 28 | Kendi medya istemcimiz (müzik ve video; Rust + Compose) | 21, 25 | XL |

Faz 21–28'in sırası "Faz 21–27 sırası" bölümündedir: Ara tur → 23 → 24 → 22 → 21 → 25 → 27 → 26 → 28.

Faz 2 ve Faz 3 birbirinden bağımsızdır; Faz 1'den sonra paralel yürüyebilir.

---

## Faz 1 — Altyapı düzeltmeleri

Sonraki fazların hepsi bunlara dayanıyor. Mevcut iskeletteki bilinen eksikler de burada kapanıyor.

### 1.1 SQL lehçesi soyutlaması
Şu an `SchemaMigrator` SQLite'a özgü (`PRAGMA table_info`, `sqlite_master`, `AUTOINCREMENT`).

- [x] `core/.../db/SqlDialect.kt` oluştur:
  ```kotlin
  interface SqlDialect {
      fun listTables(db: SqlDriver): Set<String>
      fun listColumns(db: SqlDriver, table: String): Map<String, String>   // ad -> veritabanı tipi
      fun createTableSql(table: String): String                             // id, created_at, updated_at
      fun columnType(t: FieldType): String
      fun isUniqueViolation(e: Throwable): Boolean
      fun insertReturningId(table: String, cols: List<String>): String
  }
  ```
- [x] `SqliteDialect` mevcut davranışı taşır; `PostgresDialect` Faz 3'te eklenir.
- [x] `SqlDriver`'a `val dialect: SqlDialect` ekle. `SchemaMigrator` ve `RecordService` lehçe üzerinden çalışsın.
- [x] `RecordService.wrapConstraint` içindeki "UNIQUE" metin araması yerine `dialect.isUniqueViolation()`.

### 1.2 Şema farkı (dry-run) ve tip değişikliği tespiti
Şu an migrator alan tipi değişikliklerini **sessizce yok sayıyor**; bu bir hata.

- [x] `SchemaMigrator.plan(collections): MigrationPlan` — hiçbir şey yazmadan yapılacakları döndürür.
  `migrate()` içeride `plan()` + `apply(plan)` olarak yeniden yazılır.
- [x] `MigrationPlan` şunları ayrı listeler: oluşturulacak tablolar, eklenecek sütunlar,
  eklenecek/kaldırılacak unique indeksler, kullanılmayan sütun/tablolar ve **engelleyici sorunlar**.
- [x] Engelleyici sorun örnekleri: mevcut sütunun tipi farklı; mevcut verisi tekrar eden bir alana `unique` eklenmesi
  (önce `SELECT col, COUNT(*) ... HAVING COUNT(*) > 1` ile kontrol). Engelleyici sorun varsa deploy reddedilir.
- [x] `required` sonradan eklendiğinde: mevcut satırlarda NULL varsa uyarı (engelleyici değil; API katmanı zaten uygular).

### 1.3 Deploy sırası ve bileşen senkronizasyonu
- [x] `ServerService.deployAll()` sırası: **bileşenler → hazır olmayı bekle → engine.deploy**.
  Postgres gibi veritabanı bileşenleri engine'den önce ayakta olmalı.
- [x] `ComponentPackage`'a opsiyonel `readiness` ekle: `{ "tcpPort": 5432, "timeoutSec": 30 }`.
  `ProcessSupervisor` veya ayrı bir `ReadinessProbe` TCP bağlantısı açılana kadar bekler.
- [x] Bileşenler yalnızca değiştiyse yeniden başlasın: `ProcessSupervisor.Spec`'in hash'ini sakla
  (komut, env, sürüm); aynıysa `start()` dokunmasın. Şu an her deploy hepsini yeniden başlatıyor.
- [x] Deploy mantığını servisten çıkar: `core/.../server/DeployOrchestrator.kt`. Servis sadece onu çağırır;
  orkestratör JVM'de test edilir.

### 1.4 Konfigürasyon sürümleme ve sırlar
- [x] `ConfigMigrations` (core): `version` alanına bakıp eski JSON'u yeni modele dönüştürür. İlk dönüşüm v1 → v2.
- [x] `AndroidSqlDriver.query()` null argümanı reddediyor; `IS NULL` filtreleri için `SQLiteDatabase.rawQueryWithFactory`
  + `SQLiteQuery.bindNull` ile düzelt.
- [x] Sırlar (`apiKeys`, `jwtSecret`) düz metin JSON'da duruyor. `app` tarafında Android Keystore ile şifreleyen
  `SecretStore` ekle; konfigürasyonda `"jwtSecret": "secret:jwt"` gibi referans tutulur, deploy anında çözülür.
  `core` yalnızca `(String) -> String?` çözücü fonksiyonu alır.

**Kabul kriterleri**
- [x] Mevcut 8 test değişmeden geçiyor.
- [x] Yeni testler: tip değişikliği planda engelleyici olarak görünüyor; tekrar eden veriye unique eklemek engelleniyor;
  aynı bileşen spec'iyle iki deploy süreci yeniden başlatmıyor; v1 konfigürasyonu v2'ye dönüşüyor.
  (`SchemaPlanTest`, `DeployOrchestratorTest`, `ConfigMigrationsTest` — toplam 20 test)

**Uygulama notları** (sonraki fazlar için)
- `SqlDialect`'e plandakilere ek olarak `listIndexes()` ve `matchesType(dbType, fieldType)` eklendi;
  Postgres'te `information_schema` tip adları (`timestamp with time zone` …) `matchesType` ile eşlenmeli.
- Alan tipleri `_ds_meta` tablosunda `field:<tablo>.<alan>` anahtarıyla tutulur. SQLite'ta aynı sütun tipine
  düşen değişiklikler (`text → json`, `integer → boolean`) de böylece engellenir. Konfigürasyondan çıkarılan
  alanın kaydı silinmez; aynı ad başka tiple geri eklenirse yine engellenir.
- `MigrationPlan.summary()` sihirbazın özet adımındaki metni üretir ("2 tablo oluşturulacak, …").
- Hazır olmayan bileşen deploy'u durdurmaz (log + `DeployOrchestrator.Result.componentErrors`); veritabanı
  gerçekten gerekliyse sunucu zaten bağlanamayıp başarısız olur. İstenmeyen bileşenler motor deploy'u
  başarılı olduktan sonra durdurulur (eski sunucu onları kullanıyor olabilir).
- v2'nin farkı sır referansları: v1 → v2 dönüşümü depo verilirse tüm sırları depoya taşır (`ConfigSecrets.secureText`),
  verilmezse yalnızca sürümü yükseltir. `ConfigRepository` ilk okumada `server.json`'u ve geçmiş kopyalarını
  bu şekilde günceller; kayıtta düz metin sırlar yine depoya taşınır. Doğrulama çözülmüş değerler üzerinde yapılır.
- Faz 5'teki `publicRead/readOnly → rules` dönüşümü `ConfigMigrations`'a v5 → v6 adımı olarak eklendi.

---

## Faz 2 — Sihirbaz arayüzü

**Hedef:** Kullanıcı JSON yazmadan, adım adım sunucusunu tasarlayıp deploy edebilsin.
JSON düzenleyici "Gelişmiş mod" olarak kalır ve sihirbazla aynı taslağı paylaşır.

### 2.1 Altyapı
- [x] Bağımlılıklar: `androidx.navigation:navigation-compose`, `androidx.lifecycle:lifecycle-viewmodel-compose`,
  `androidx.compose.material:material-icons-extended` (ikonlar için).
- [x] `app/.../ui/wizard/WizardViewModel.kt`: `MutableStateFlow<ServerConfig>` taslak; her adım taslağın bir
  parçasını günceller. Taslak `files/config/draft.json`'a otomatik kaydedilir (uygulama kapanırsa kaybolmasın).
- [x] Mevcut tek dosyalı `MainActivity.kt`'yi böl: `ui/status/`, `ui/config/`, `ui/components/`, `ui/logs/`,
  `ui/wizard/`, `ui/theme/`. Navigasyon: alt çubuk (Durum, Sunucu, Bileşenler, Loglar); sihirbaz tam ekran akış.
- [x] İlk açılışta konfigürasyon yoksa doğrudan sihirbaz açılır.

### 2.2 Adımlar
Her adımın altında "Geri / İleri" ve adım geçerli değilse ileriyi engelleyen satır içi hata mesajları.
Doğrulama `ConfigValidator`'dan gelir; hatalar alan yoluna göre (`collections[0].fields[1].name`)
eşlenebilsin diye validator'ı `List<ValidationError(path, message)>` döndürecek şekilde genişlet.

1. **Genel** — sunucu adı, port (varsayılan 8080, 1024 altı engelli), basePath.
2. **Veritabanı** — SQLite / PostgreSQL kartları. PostgreSQL seçilirse bileşenin kurulu olup olmadığını göster;
   değilse "Kur" düğmesi bu adımın içinde (Faz 3 tamamlanana kadar "yakında" etiketiyle devre dışı).
3. **Koleksiyonlar** — liste + "Koleksiyon ekle". Koleksiyon düzenleme ekranı:
   - ad, `publicRead`, `readOnly`
   - alan listesi (sürükle-bırak sıralama), her alan için: ad, tip seçici, zorunlu, benzersiz, varsayılan değer
     (tipine uygun giriş: boolean için switch, datetime için tarih seçici, json için çok satırlı alan)
   - hazır şablonlar: "Yapılacaklar", "Blog yazıları", "Ürünler", "Boş"
   - mevcut sunucudaki bir koleksiyonu düzenlerken veri kaybettirecek değişikliklerde (alan silme, tip değiştirme)
     uyarı ikonu ve açıklama
4. **Güvenlik** — kimlik doğrulama modu kartları (Yok / API anahtarı / JWT) ve her birinin ne zaman uygun olduğu.
   API anahtarı ve JWT sırrı `SecureRandom` ile üretilir ("Yeniden üret", "Kopyala"). CORS: kapalı / herkes / host listesi.
   Varsayılan konfigürasyondaki yer tutucu anahtar burada mutlaka değiştirilir.
5. **Erişim** — Yalnızca yerel ağ / İnternetten doğrudan (IP) / Cloudflare Tunnel (hızlı veya kendi alan adı) /
   Tailscale (uygulama). Seçilen yola ve ağ türüne göre adımlar ve olası sorunlar; internete açık modda kimlik
   doğrulama yoksa bilinçli onay (bkz. Faz 9.1).
6. **Özet ve deploy** — üç bölüm:
   - konfigürasyon özeti (okunur biçimde)
   - **şema planı**: Faz 1.2'deki `SchemaMigrator.plan()` sonucunu canlı veritabanına karşı göster
     ("2 tablo oluşturulacak, 1 sütun eklenecek, 1 sütun artık kullanılmıyor")
   - engelleyici sorun varsa deploy düğmesi devre dışı ve neden açıklanır
   - "Kaydet ve deploy et" → `ConfigRepository.saveText()` + `ServerService.deploy()`, ardından Loglar'da canlı ilerleme

### 2.3 Ek ekranlar
- [x] **Sunucu** sekmesi: aktif konfigürasyonun özeti + "Sihirbazla düzenle" + "Gelişmiş (JSON)" + "Geçmiş".
- [x] **Geçmiş**: `ConfigRepository.history()` listesi, iki sürüm arasındaki fark, "Bu sürüme dön" (önce plan göster).
- [x] **API gezgini** (küçük ama değerli): her koleksiyon için hazır `curl` örnekleri, tek dokunuşla kopyala;
  cihaz içinden örnek istek atıp yanıtı gösterme.

**Kabul kriterleri**
- [x] Yeni kurulan uygulamada sihirbaz baştan sona JSON'a dokunmadan çalışan bir sunucu üretiyor.
  (`WizardViewModelTest`'te sihirbaz adımları → `ServerEngine.deploy` → gerçek HTTP isteği; cihazda elle denenmedi.)
- [x] Sihirbazda yapılan değişiklik JSON modunda, JSON'da yapılan değişiklik sihirbazda görünüyor
  (ikisi aynı etkinlik kapsamlı `WizardViewModel` taslağını kullanır).
- [x] Ekran döndürme ve uygulama kapatılıp açılması taslağı kaybettirmiyor (ViewModel döndürmede korunur;
  her değişiklik `files/config/draft.json`'a yazılır, açılışta oradan devam edilir).
- [x] Sihirbaz dışında kaydedilen konfigürasyon (web paneli, paket kurma/kaldırma, yedekten geri yükleme, kopya) taslağın
  üzerine yazılmıyor (26 Ekim 2026'da düzeltildi: paket kurulduktan sonra sihirbazla kaydedince paketin koleksiyonu ve
  script'i kayboluyordu). `ConfigRepository.changes` sihirbaza bildirir; taslak, başladığı dosyayla (`draft-base.json`)
  üç yönlü birleştirilir (`ConfigMerge`: alan alan, `name`'li diziler öğe öğe). İki taraf aynı yeri farklı
  değiştirdiyse taslaktaki kalır, sihirbazda uyarı ve "Taslağı at" çıkar. Uygulama kapalıyken değişen dosya
  açılışta birleştirilir. Cihazda: taslakta ad değişmişken API'den paket kuruldu, sihirbazla kaydedince ikisi de kaldı.
- [x] Testler: `WizardViewModelTest` (9, JVM; Robolectric yok), `WizardSupportTest` (6, core: alan yolları,
  şablonlar, varsayılan değerler, erişim/özet, fark ve uyarılar, API örnekleri + deneme isteği, şema planı).

**Uygulama notları** (sonraki fazlar için)
- `ConfigValidator.validateDetailed()` → `ValidationError(path, message)`; `validate()` mesaj listesi olarak kaldı.
  Yeni kurallar: boş sunucu adı, CORS açık ama host yok, SQLite dosya adı (yol ayracı yok), alan varsayılanının tipi.
- Sihirbaza özgü kurallar ViewModel'de: yer tutucu anahtar (`ConfigDefaults.PLACEHOLDER_API_KEY`), depoda olmayan
  sır referansı, tünel seçiliyken eksik token (`access.token` yolu). Validator sırların çözülmüş hali üzerinde koşar.
- Erişim modu v4'ten beri `access.mode` alanıdır (önceden etkin bileşenden türetiliyordu). Cloudflare dışına geçince
  `cloudflared` bileşeni silinmez, `enabled=false` olur (token korunur); Tailscale bileşeni kaldırıldı.
  Token `secret:` referansıdır; `ConfigSecrets.resolve` artık bileşen ortamındaki referansları da çözer.
- Yeni kurulumda varsayılan konfigürasyon, yer tutucu yerine üretilmiş bir anahtarla oluşturulur
  (`ConfigRepository.defaultConfigText`); yer tutucu hiçbir zaman diske yazılmaz.
- `ServerEngine.plan(config)`: sunucu aynı veritabanıyla çalışıyorsa canlı bağlantı, değilse geçici bağlantı.
- `material-icons-extended` debug APK'yı ~18 MB'tan ~26 MB'a büyüttü; sürüm derlemesinde küçültme (R8) 19.8'de açıldı.
- PostgreSQL kartı ve "Kur" düğmesi "yakında" etiketiyle kapalı; Faz 3'te `DatabaseStep` açılacak.

---

## Faz 3 — PostgreSQL

**Hedef:** `database.engine = "postgres"` seçildiğinde uygulamanın indirdiği Postgres bileşeni başlar,
sunucu ona bağlanır ve tüm CRUD/migration özellikleri SQLite'takiyle aynı davranır.

### 3.0 Riskleri erken kapat (önce bunlar)
- [x] **pgjdbc Android'de çalışıyor mu?** Boş bir test uygulamasında pgjdbc ile yerel bir Postgres'e bağlanıp
  sorgu at. Sorun çıkarsa: pgjdbc'nin eski 42.2.x serisi Android'de bilinen çalışan sürümdür; o da olmazsa
  basit bir PG wire protokol istemcisi değerlendirilir.
  *Durum:* pgjdbc 42.7.14 eklendi; `DriverManager` yerine sürücü doğrudan kullanılıyor (Android'de ServiceLoader
  kaydına güvenilmez). JVM'de gerçek Postgres'e karşı test edildi; cihaz testinde de çalıştı (p4-p5, 14 Ekim 2026).
- [x] **Binary kaynağı.** Postgres Android'de doğrudan derlenmiş haliyle çalışmaz: Android'de SysV shared memory yok.
  Termux bunu yamalarla (`libandroid-shmem`, `dynamic_shared_memory_type = mmap`) çözüyor. Pratik yol:
  - Termux deposundan `postgresql` ve bağımlılık `.deb` paketlerini (`libandroid-shmem`, `openssl`, `libxml2`,
    `libicu`, `readline`, `zlib`, `libandroid-execinfo` vb.) indirip açan bir **paketleme betiği** yaz:
    `tools/package-postgres.sh` → `postgres-<sürüm>-arm64.zip` (`bin/`, `lib/`, `share/`) + sha256.
  - Postgres yer değiştirebilir kurulumdur (share/lib yollarını binary konumuna göre bulur); kütüphaneler için
    `LD_LIBRARY_PATH=${PKG}/lib` kullanılır. Termux önekine sabit kodlanmış yol kalmışsa `patchelf --set-rpath` ile düzelt.
  - Betik ve sonucu README'de belgelenir; zip kendi bileşen deponuzda barındırılır.
  *Durum:* betik çalıştırıldı: PostgreSQL 18.6 + 16 bağımlılık, 26 MB zip; tüm `NEEDED` kütüphaneler pakette
  veya Android sisteminde, RUNPATH `$ORIGIN/../lib`. Binary'ler bu makinede çalıştırılamadığı için davranış doğrulanmadı.
- [x] Gerçek cihazda elle doğrula: `initdb` → `postgres` → `psql` ile bağlantı. *(Cihaz testi p2-p4.)*
  *(Manifest komutları — parola dosyalı `initdb`, `pg_ctl stop`, `set-password` işi — JVM testinde gerçek
  PostgreSQL ikilileriyle uçtan uca doğrulandı; Termux derlemesi cihazda denenmedi.)*

### 3.1 Bileşen tanımı
- [x] `docs/components.example.json` içindeki postgres girdisini gerçek değerlerle güncelle:
  - `setup`: `initdb -D ${DATA}/pgdata -U droid --auth=scram-sha-256 --pwfile=${DATA}/.pwfile`
  - `command`: `postgres -D ${DATA}/pgdata -p 5432 -k ${DATA} -c listen_addresses=127.0.0.1 -c dynamic_shared_memory_type=mmap`
  - `readiness`: `{ "tcpPort": 5432, "timeoutSec": 60 }` (Faz 1.3)
  - Parola dosyası kurulumda `SecretStore`'dan üretilip yazılır, ilk kurulumdan sonra silinir.
- [x] Postgres yalnızca `127.0.0.1`'i dinler; dışarı açılmaz. Dış erişim her zaman HTTP API üzerinden.
- [x] Kapatma: `ProcessSupervisor.stop()` SIGTERM gönderiyor; Postgres için bu "smart shutdown" demek.
  Hızlı kapanış için `pg_ctl stop -m fast` kullanan opsiyonel `stopCommand` alanı ekle.

### 3.2 Sürücü ve lehçe
- [x] `PostgresDialect`:
  - tablolar: `information_schema.tables` (şema `public`), sütunlar: `information_schema.columns`
  - `id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`, `created_at/updated_at TIMESTAMPTZ`
  - tip eşlemesi: text→`TEXT`, integer→`BIGINT`, real→`DOUBLE PRECISION`, boolean→`BOOLEAN`,
    datetime→`TIMESTAMPTZ`, json→`JSONB`
  - unique ihlali: `SQLException.sqlState == "23505"`
  - insert: `INSERT ... RETURNING id`
- [x] `RecordService` dönüşümleri lehçeye taşınsın: SQLite'ta boolean 0/1 ve datetime metin, Postgres'te yerel tipler.
  `toSql()`/`toJson()` için `dialect.encode(field, value)` / `dialect.decode(field, raw)`.
- [x] `JdbcSqlDriver` tek bağlantı + kilit kullanıyor. Postgres için küçük bir havuz (HikariCP Android'de ağır;
  basit 4 bağlantılık havuz yeterli) ve bağlantı koparsa yeniden bağlanma.
- [x] `AndroidSqlDriver.open()` içindeki `POSTGRES -> error(...)` yerine bu sürücü.

### 3.3 Veri taşıma
- [x] "SQLite'tan PostgreSQL'e taşı" işlemi: aynı koleksiyon tanımıyla Postgres'te şemayı kur, tabloları sayfa sayfa
  kopyala, `id` dizisini (`setval`) ayarla, satır sayılarını karşılaştır, başarılıysa konfigürasyonu değiştir.
  Sihirbazın veritabanı adımında, mevcut SQLite verisi varken Postgres seçilirse önerilir.

**Kabul kriterleri**
- [x] `CoreTest` içindeki CRUD, auth ve migration testleri **her iki lehçe** için parametrik olarak koşuyor.
  JVM'de Postgres için `io.zonky.test:embedded-postgres` (gerçek Postgres binary'si indirir) kullan.
  (`DialectContractTest`'e taşındı; `SchemaPlanTest` ve `DataCopierTest` de iki lehçede. Postgres root olarak
  çalışmadığı için root ile koşturulursa bu testler atlanır.)
- [x] Cihazda: Postgres bileşeni kurulur, deploy edilir, uygulama yeniden başlatılınca veri yerinde, telefon yeniden
  başlatılınca (otomatik başlatma açıkken) Postgres ve API sırasıyla geri geliyor. *(Cihaz testi p4-p6.)*
- [x] Postgres çökerse supervisor yeniden başlatıyor; API bu sürede 503 dönüyor ve bağlantı geri gelince düzeliyor.
  *(503 ve kendiliğinden yeniden bağlanma JVM'de `PostgresResilienceTest` ile doğrulandı; cihazda da doğrulandı:
  cihaz testi p7.)*

**Uygulama notları** (sonraki fazlar için)
- Lehçe ortak değer biçimi: TEXT→String, INTEGER→Long, REAL→Double, BOOLEAN→Boolean, DATETIME→Instant,
  JSON→JSON metni. `RecordService` önce bu biçime doğrular, `dialect.encode/decode` veritabanı tipine çevirir.
- Postgres bağlantısı `stringtype=unspecified` ile açılır: JSON metni sütun tipinden JSONB'ye çevrilir
  (pgjdbc'ye özel sınıf kullanmadan). `PooledJdbcDriver`: en çok 4 bağlantı, işlem boyunca aynı bağlantı,
  ödünç verirken `isValid` ile ölü bağlantı ayıklama; bağlanamama / kopma `DatabaseUnavailableException` → HTTP 503.
- `database.user` ve `database.password` eklendi (parola `secret:` referansı; kaydederken depoya taşınır).
  Ek alanlar varsayılanlı olduğu için eski dosyalar dönüştürücü olmadan okunur; sürüm v2'de kaldı.
- Bileşen paketine `setupFiles` (`${env:AD}` ile; kurulumdan sonra silinir, yalnızca sahibi okur) ve
  `stopCommand` eklendi. Sihirbaz Postgres'i seçince parola bir kez üretilir ve korunur: veri klasörü ilk
  kurulumda bu parolayla oluşur; sonradan değiştirmek için bkz. 3.4.
- Veri taşıma (`DeployOrchestrator.copyDatabase`): yeni bileşenler başlatılır, sunucu durdurulur, `DataCopier`
  hedefte tek işlemde şemayı kurar, kimlikleri koruyarak kopyalar, sayacı ayarlar, satır sayılarını karşılaştırır.
  Hata olursa sunucu eski konfigürasyonla geri açılır. Hedef doluysa ne olacağı kullanıcının seçimi (bkz. 3.4).
- Benzersiz indeks adları `ux_<tablo>_<alan>_<özet8>` oldu (farklı tablolarda çakışma ve Postgres'in 63 karakter
  sınırı); eski `ux_<tablo>_<alan>` adları tanınır ve gerektiğinde yalnızca o tablodakiler düşürülür.

### 3.4 Kullanıcı seçenekleri (karar uygulamada değil kullanıcıda)
Faz 3 sonunda uygulamanın kullanıcı adına verdiği kararlar seçeneğe çevrildi:
- [x] **Tip değişikliği:** kayıtlı değeri olan alanın tipi değişirse `typeChange: {from, action}` —
  `convert` (çevrilebilenler çevrilir, çevrilemeyenler boşalır; plan sayıları ve örnekleri gösterir) veya
  `clear`. Seçim yoksa engelleyici; sütun boşsa seçim gerekmez. Sihirbazda alan kartında Dönüştür/Boşalt.
  Veri taşımayla birlikte de uygulanır. (`TypeConversions`, `SchemaMigrator.planTypeChange/changeType`,
  `SqlDialect.replaceColumn`: Postgres'te `DROP/RENAME COLUMN`, SQLite'ta tablo yeniden kurulur.)
- [x] **Veri taşıma:** taşınıp taşınmayacağı sorulur (varsayılan yok); taşıma sırasında sunucu durur veya salt
  okunur çalışır (`WriteGate`: yazmalar 503 + `Retry-After`, süren yazmalar beklenir); hedef doluysa durdur veya
  hedefteki kayıtları sil (`DataCopier.copy(replaceExisting)`).
- [x] **PostgreSQL veritabanı adı** ve **yoksa oluştur** (`database.createIfMissing`, `CREATE DATABASE` 3D000'da).
- [x] **Parola:** göster/kopyala, yeniden üret, kendi parolanı gir; çalışırken değişirse **değiştir**
  (`ALTER ROLE`, dolar tırnaklı) veya **sıfırla** (bileşen işi: tek kullanıcı modunda `postgres --single`).
  Bileşen manifestine `tasks` eklendi (`${sqlstr:AD}`, çıktıda sırlar gizlenir).
- [x] **Postgres verisini sil** (onaylı): veri klasörü silinir, sonraki başlatmada `initdb` yeniden çalışır.
- [x] Herkesçe bilinen örnek API anahtarı engel değil uyarı.

### 3.5 Açık kalan geliştirici kararları (kullanıcı seçti)
- [x] **pgjdbc lint uyarıları:** `app/lint.xml`'de yalnızca pgjdbc jar'ı için bastırıldı; `ConfigValidator`
  bağlantı adresinde `sslfactory=...NonValidatingFactory`'yi reddediyor.
- [x] **Konfigürasyon sürümü:** v3 (isteğe bağlı yeni alanlar). Eski dosya kendiliğinden yeniden yazılmıyor;
  Durum ekranında "Sürümü yükseltmek ister misiniz?" kartı, Sunucu ekranında "Sürümü yükselt" düğmesi
  (`ConfigMigrations.changes`, `ConfigRepository.pendingUpgrade/upgradeFile`).
- [x] **Root ile testler:** uyarı verilip Postgres süreçleri `nobody` ile çalıştırılıyor (`NonRootPostgres`); atlanan test yok.
- [x] **Postgres paketinin barındırılması:** GitHub Releases (`.github/workflows/components.yml`,
  `tools/make-manifest.sh`). Depo gizliyken uygulama indiremez (bkz. README).
- [x] **Cihazda deneme:** cihaz testi `postgres` ve `secenekler` bölümleri (14 Ekim 2026).

---

## Faz 4 — Gelişmiş filtre ve ilişkiler

### 4.1 Filtre operatörleri
Mevcut: yalnızca `alan=değer` eşitliği.
- [x] Köşeli parantez sözdizimi: `?priority[gt]=3&title[like]=süt&status[in]=a,b&due[null]=true`
  Operatörler: `eq, ne, gt, gte, lt, lte, like` (büyük/küçük harf duyarsız), `in`, `null`.
- [x] Ayrıştırıcı `core/.../api/FilterParser.kt` — saf fonksiyon, tip kontrolü alan tipine göre
  (`gt` metin alanında hata, `like` sayıda hata). JSON alanlarında filtre yok.
- [x] `fields=title,done` ile sütun seçimi; `id` her zaman döner.
- Notlar: `ne` boş değerleri de getirir; SQLite'ta zaman metin olarak değişken kesir hanesiyle saklandığından
  karşılaştırma ve sıralama `julianday()` ile yapılır (`SqlDialect.comparable`); `like` SQLite'ta yalnızca ASCII
  harflerde büyük/küçük harf duyarsız (PostgreSQL `ILIKE` tam). Testler: `FilterParserTest`, `DialectContractTest`
  (her operatör iki lehçede).

### 4.2 İlişkiler
- [x] Yeni alan tipi `relation`: `{ "name": "author", "type": "relation", "collection": "users", "onDelete": "cascade|set_null|restrict" }`
  (konfigürasyon v5; `onDelete` boşsa zorunlu alanda `restrict`, değilse `set_null`).
- [x] ~~DDL: `BIGINT REFERENCES ...`~~ **Karar: kurallar API katmanında, veritabanı yabancı anahtarı yok.** Gerekçe: SQLite'ta
  FK her bağlantıda açılmalı (Android'de ayrı ayar); `onDelete` değişikliği veya tipin ilişkiye dönmesi SQLite'ta tablo
  yeniden kurmayı gerektirir; SQLite → PostgreSQL taşımada FK'ler bağımlılık sırası ister (kendine bağlanan tablolarda bu
  da yetmez). Sunucu veritabanına yazan tek süreç olduğundan: yazarken hedefin varlığı aynı işlemde denetlenir
  (PostgreSQL'de hedef satır `FOR SHARE` ile kilitlenir), silme davranışı tek işlemde uygulanır (cascade zincirleme,
  döngüye dayanıklı; restrict ihlalinde hiçbir şey silinmez). İlişki sütunlarına arama indeksi (`ix_…`) eklenir.
- [x] `?expand=author` ile ilişkili kaydı `expand` nesnesine göm (tek seviye; ilişki başına tek `IN (...)` sorgusu).
  Herkese açık okunan koleksiyondan korumalı koleksiyona expand geçerli kimlik ister.
- [x] Validator: hedef koleksiyon var mı, zorunlu alanda `set_null` yok, ilişki olmayan alanda `collection`/`onDelete` yok.
  Döngüsel `cascade` API katmanında güvenli olduğu için uyarı gerekmedi.
- [x] Sihirbazda alan tipi seçicide "İlişki", hedef koleksiyon ve silme davranışı seçimi; koleksiyon adı değişince ilişkiler izler.

**Kabul kriterleri:** her operatör için pozitif/negatif test; `expand` sorgu sayısının sabit kaldığını doğrulayan test
(sürücüyü sayaçla saran bir test sürücüsü); silmede üç `onDelete` davranışının testi.
Karşılandı: `FilterParserTest`, `DialectContractTest` (SQLite + PostgreSQL: operatörler, `CountingDriver` ile sabit sorgu
sayısı, restrict/set_null/cascade, ağaç ve döngü), `RelationHttpTest` (expand yetkisi), `WizardViewModelTest`.

---

## Faz 5 — Kullanıcılar ve yetki kuralları

**Hedef:** Uygulamayı kullanan son kullanıcılar kayıt olup giriş yapabilsin; kayıtlara erişim
kurallarla sınırlansın. Mevcut API anahtarı/JWT modu "yönetici erişimi" olarak kalır.

### 5.1 Kullanıcılar
- [x] Konfigürasyonda `auth.users: { "enabled": true, "allowSignup": true, "extraFields": [...], "publicFields": [...] }`
  (v6). Sistem koleksiyonu `_users`: `email` (unique, küçük harf), `password_hash`, `verified`, `role`, ek alanlar;
  yenileme token'ları `_sessions`'ta (kullanıcı silinince cascade). İkisi de koleksiyon olarak tanımlı
  (`SystemCollections`): şema güncelleme, veri taşıma ve `onDelete` kullanıcı koleksiyonlarıyla aynı yoldan çalışır.
- [x] Parola özeti: `PBKDF2WithHmacSHA256`, 310.000 tur, 16 bayt rastgele tuz, sabit zamanlı karşılaştırma.
  Biçim: `pbkdf2$<tur>$<tuz>$<özet>`. Olmayan e-postada da özet hesaplanır.
- [x] Uçlar: `POST /api/auth/signup`, `POST /api/auth/login` → erişim token'ı (JWT, 15 dk) + yenileme token'ı
  (rastgele 256 bit, veritabanında SHA-256 özeti, 30 gün, her kullanımda döner), `POST /api/auth/refresh`,
  `POST /api/auth/logout`, `GET/PATCH /api/auth/me` (parola değişikliği mevcut parolayla; tüm oturumlar kapanır),
  yönetici için `/api/auth/users` (liste, ekle, rol/parola/doğrulandı, sil).
- [x] Giriş denemelerine IP + e-posta bazlı hız sınırı (bellekte; 5 / istemci başına 20 hatalı deneme → 15 dk `429`).
- [x] E-posta doğrulama/parola sıfırlama: SMTP gerekir; şimdilik yönetici uygulamadan sıfırlar (Sunucu → Kullanıcılar). (İsteğe bağlı alt faz.)
  *Durum:* Faz 10.3'te yapıldı (SMTP ile doğrulama ve parola sıfırlama; şablonlar Faz 17'de).

### 5.2 Kurallar
PocketBase tarzı serbest ifade dili yerine önce güvenli ve basit bir model:
- [x] Koleksiyon başına:
  ```json
  "rules": { "list": "public", "view": "public", "create": "auth", "update": "owner", "delete": "owner" },
  "ownerField": "author"
  ```
  Değerler: `public`, `auth` (giriş yapmış herkes), `owner` (`ownerField` = istekteki kullanıcı), `admin`, `nobody`.
- [x] `owner` kuralında liste sorgusuna otomatik `WHERE owner = ?` eklenir (başkasının kaydı 404); yönetici olmayan
  isteklerde `ownerField` istemciden alınmaz, token'daki kullanıcıyla doldurulur ve sonradan değiştirilemez.
- [x] Mevcut `publicRead`/`readOnly` alanları `ConfigMigrations` (v5 → v6) ile `rules`'a dönüştürülür; davranış aynı kalır.
- [x] Yönetici erişimi (API anahtarı, yönetici JWT'si veya rolü `admin` olan kullanıcı) `nobody` dışındaki tüm
  kuralları aşar. `nobody`, eski `readOnly`'nin anlamını korumak için yöneticiyi de kapsar.
- [x] Sihirbaza "Kullanıcılar" adımı ve koleksiyon düzenleyicide kural seçicileri (hazır kümeler + işlem başına).

**Kabul kriterleri:** kural matrisi testi (5 kural × 5 işlem × anonim/kullanıcı/başka kullanıcı/yönetici);
yenileme token'ının tek kullanımlık olduğu; parola özetinin düz metin içermediği; hız sınırının devreye girdiği testler.
Karşılandı: `UsersHttpTest` (SQLite + PostgreSQL: matris, kayıt/giriş/yenileme/çıkış, giriş sınırı, sahip alanı,
`expand` ile kullanıcı alanları, yönetici işlemleri, kayıt kapalı + yönetici JWT), `UsersConfigTest` (özet biçimi,
sınırlayıcı, doğrulama kuralları), `ConfigMigrationsTest` (v5 → v6), `WizardViewModelTest` (sihirbazdan kullanıcılı
sunucu: kayıt olan iki kullanıcı yalnızca kendi kayıtlarını görür).

**Uygulama notları** (sonraki fazlar için)
- Ktor `Authentication` eklentisi kaldırıldı; isteği yapan (`Caller`: anonim / yönetici / kullanıcı) her istekte bir kez
  çözülür, kurallar `Access.scope()` ile uygulanır, kayıt düzeyindeki kısıt `RecordService`'e `Scope` olarak geçer.
- Kullanıcı token'ının imza anahtarı `_ds_meta`'da (`auth:token_key`) rastgele üretilir; konfigürasyonda sır yoktur.
  Veritabanı taşınınca yeni anahtar üretilir: erişim token'ları geçersizleşir, yenileme token'ları (taşınan `_sessions`) çalışır.
- `auth.mode = none` iken herkes yönetici sayılır (eski davranış); kullanıcı hesapları bu yüzden yönetici kimliği ister.
  Sihirbaz hesapları açarken kimlik doğrulama kapalıysa API anahtarı üretir.
- Uygulama içi kullanıcı yönetimi `ServerEngine.users()` ile çalışan sunucunun bağlantısını kullanır.

---

## Faz 6 — Dosya yükleme ve statik site

- [x] Alan tipi `file`: `{ "type": "file", "maxSizeMb": 10, "mimeTypes": ["image/*"], "multiple": false, "thumbs": ["400x0"] }`
  (konfigürasyon v7). Dosyalar `files/storage/<koleksiyon>/<kayıt-id>/<ad>` altında; veritabanında yalnızca dosya adı
  (çoklu alanda JSON dizi). Ad `<özgün-ad>_<rastgele10>.<içerikten-uzantı>`.
- [x] Yükleme: `multipart/form-data` ile `POST`/`PATCH`. Boyut sınırı akış sırasında uygulanır (geçici dosyaya yazılırken
  aşılırsa okuma durur, 413). MIME tipi uzantıya değil içeriğin ilk 512 baytına bakarak bulunur (`MimeTypes`); uzantısı
  içeriğiyle uyuşmayan dosya reddedilir, kaydedilen uzantı içerikten gelir (HTML/SVG `.txt` olur).
- [x] İndirme: `GET /api/files/<koleksiyon>/<id>/<dosya>`; erişim kaydın `view` kuralına tabi, ad kayda ait olmalı.
  `Content-Security-Policy: sandbox`. Kayıt silinince (cascade dahil) klasörü, değiştirilen/kaldırılan dosyalar işlem
  tamamlanınca silinir.
- [x] Görseller için küçük resim (`?thumb=100x100`) — `app`'te `BitmapFactory` (`AndroidImageResizer`), `core`'da
  `ImageResizer` arayüzü. Yalnızca izinli boyutlar (`100x100` + alanın `thumbs`'ı) üretilir ve önbelleğe alınır (disk
  doldurma saldırısına karşı; PocketBase'deki gibi).
- [x] Statik site: `"static": { "enabled": true, "path": "/", "spaFallback": true }`. Dosyalar `files/www/` altında;
  Ktor `staticFiles` yerine kendi yönlendirmesi (`StaticSite.resolve`: klasör dışına çıkış ve gizli dosyalar engelli, API
  yolu siteye düşmez, SPA yönlendirmesi yalnızca uzantısız adreslerde). Uygulamadan zip yükleyerek güncelleme
  (`StaticSite.install`: ayrı klasöre açılır, tamamlanınca yer değiştirir; zip-slip ve boyut sınırı).
- [x] Depolama kullanımı Durum ekranında gösterilir (veritabanı, dosyalar, site, boş alan).

**Kabul kriterleri:** sınırı aşan dosya akış ortasında reddediliyor; sahte uzantılı dosya reddediliyor;
yetkisiz kullanıcı dosyayı indiremiyor; kayıt silinince klasörü temizleniyor.
Karşılandı: `FilesHttpTest` (SQLite + PostgreSQL: yükleme/indirme/değiştirme/silme, 413, sahte uzantı, izinsiz tip,
yetkisiz indirme, cascade ile silinen kaydın klasörü, küçük resim önbelleği, statik site ve zip), `FilesConfigTest`
(içerikten tip tespiti, güvenli adlar, doğrulama), `WizardViewModelTest`.

**Uygulama notları**
- Ktor 3.6'da `receiveMultipart(formFieldLimit)` dosya parçalarına da uygulanır; sınır en büyük dosya alanının biraz
  üstüne ayarlanır, alanın kendi sınırı akış içinde ayrıca uygulanır. Metin parçaları gövde sınırıyla sınırlı.
- `RequestGuard` multipart gövdeleri belleğe almaz ve gövde sınırını uygulamaz; `Cache-Control: no-store` yalnızca API yolunda.
- Dosya alanı başka tipe dönüştürülemez (yalnızca boşaltma); kullanıcı ek alanları dosya olamaz.

---

## Faz 7 — Özel iş mantığı (script)

**Hedef:** Kullanıcı derleme gerektirmeden kendi endpoint'lerini ve kayıt olaylarına bağlı mantığı yazabilsin.

- [x] Motor: **Mozilla Rhino 1.7.15** (saf Java; JVM testleri ve Android aynı kodla). 1.8+ Java 11 ister ve Android 8'de
  riskli olduğu için 1.7.15 seçildi (ok fonksiyonu, `let`/`const`, şablon metin var). Yorumlama kipi: Android'de bytecode
  üretilemez, komut sayacı da yalnızca bu kipte çalışır. Performans denemesi yapılmadı (telefondaki yük düşük; gerekirse
  QuickJS aynı `ScriptRuntime` yüzüyle değerlendirilir).
- [x] Script dosyaları `files/scripts/*.js`, uygulamadan düzenlenir (Sunucu → Script'ler: örnek, sözdizimi denetimi,
  "Kaydet ve deploy et").
- [x] API: `routerAdd(yöntem, yol, işleyici, erişim)`, `onBefore/AfterCreate/Update/Delete(koleksiyon | "*", işleyici)`,
  `cronAdd(ifade, işleyici)`, `fail(durum, mesaj)`, `reply(durum, gövde, başlıklar)`. `ctx.db` (koleksiyon API'si, yönetici
  yetkisi, olay tetiklemez), `ctx.auth`, `ctx.log`, `ctx.http` (izin listesi), `ctx.env` (konfigürasyon v8 `scripts.env`).
- [x] **Güvenlik:** güvenli standart nesneler + her sınıfı reddeden `ClassShutter`; komut gözlemcisiyle süre sınırı
  (`Error` atar: JS yakalayamaz), yorumlayıcı yığın derinliği sınırı; `ctx.http` için host izin listesi, yönlendirme
  izlenmez. Script hatası 500 döner ve loga yazılır, sunucuyu düşürmez. Bellek sınırı yok (süre sınırı dolaylı korur).
- [x] Script'ler deploy'un parçası: deploy sırasında derlenir ve üst düzey kod çalıştırılır; sözdizimi/kayıt hatası
  deploy'u reddeder, çalışan sunucu sürer.
- [x] Zamanlanmış görevler: `cronAdd("0 3 * * *", (ctx) => {...})`, telefonun saat diliminde; uzun görev diğerlerini
  geciktirmez, aynı görev üst üste başlatılmaz.

**Kabul kriterleri:** özel route, before/after hook'lar ve cron için testler; sonsuz döngülü script'in zaman aşımına
uğradığı ve `java.lang.System`'e erişemediği testler.
Karşılandı: `ScriptsTest` (uçlar, erişim, `reply`/`fail`, olaylar ve `ctx.current`, `ctx.db`, sonsuz döngü ve `try/catch`
ile kaçış denemesi, özyineleme, `java`/`Packages`/`getClass` erişimi, yükleme hataları, deploy'da sözdizimi hatası,
cron ifadeleri ve çalıştırma, `ctx.http` izin listesi), `WizardViewModelTest`.

**Uygulama notları**
- Rhino'da `FEATURE_THREAD_SAFE_OBJECTS` açık: istekler script'leri aynı anda çalıştırır; paylaşılan genel değişkenlerin
  yarış durumu script yazarının sorumluluğunda (Node'daki gibi tek iş parçacığı garantisi yok).
- Rhino'nun `java.beans` kullanımı yalnızca özellik dinleyicisi eklenince çalışan yolda; Android'de bu yol kullanılmıyor.

---

## Faz 8 — Yedekleme, metrikler, web admin paneli

### 8.1 Yedekleme
- [x] ~~SQLite: `VACUUM INTO`, Postgres: `pg_dump`~~ **Karar: motordan bağımsız mantıksal yedek.** Veritabanı kayıt kayıt
  (`db/<tablo>.jsonl`, ortak değer biçimi) tek işlemde okunur (PostgreSQL'de REPEATABLE READ: tutarlı görüntü). Gerekçe:
  `VACUUM INTO` Android 11 öncesinde yok; `pg_dump` bileşen paketine ek araç ve sürüm uyumu ister; mantıksal yedek
  SQLite ↔ PostgreSQL arasında da geri yüklenir. Yedek = `manifest.json` + `server.json` (sır değerleri yok) + veritabanı +
  `storage/` + `scripts/` + `www/` tek zip (`BackupArchive`).
- [x] Zamanlama: `"backup": { "enabled": true, "schedule": "0 4 * * *", "keep": 7 }` (v9); servisteki 30 sn'lik bakım
  döngüsü (`BackupSchedule`), yalnızca zamanlanmış yedekler sayılarak eskiler silinir.
- [x] Hedefler: uygulama klasörü (`files/backups/`) + kullanıcının seçtiği klasör (SAF ağaç; her yedeğin kopyası).
  [ ] S3 uyumlu depolama (isteğe bağlı, yapılmadı; seçilen klasör Drive vb. olabilir).
- [x] Geri yükleme: yedek baştan sona doğrulanır, mevcut durumun yedeği alınır, sunucu durur; veritabanı tek işlemde
  (hata olursa değişmez, sunucu eski haliyle açılır), klasörler ayrı klasöre açılıp yer değiştirerek; yedekteki konfigürasyon
  bu cihazın veritabanı ayarıyla kaydedilip deploy edilir.

### 8.2 Metrikler
- [x] Ktor eklentisi (`MetricsPlugin`, ilk kurulan eklenti): istek sayısı, durum kodu dağılımı, uç başına gecikme (son 512
  isteğin p50/p95), süren istek; son 60 dakikanın dakikalık serisi.
- [x] Cihaz: pil seviyesi/sıcaklığı/şarj, boş depolama, bellek. `core`'da `DeviceStats`, `app`'te `AndroidDeviceStats`
  (motor her dakika örnekler).
- [x] `GET /api/_metrics` (yönetici) JSON ve `?format=prometheus`.
- [x] Durum ekranında son 1 saatlik istek grafiği ve pil özeti; pil 45 °C'yi aşınca bildirim (yarım saatte en çok bir).

### 8.3 Web admin paneli
- [x] Tarayıcıdan yönetim: kayıtlar (tablo, filtre, JSON ile ekle/düzenle, sil), kullanıcılar, canlı loglar, metrikler
  (grafik + uç tablosu), yedekler (al, indir), konfigürasyon (düzenle, denetle, kaydet ve deploy et).
- [x] Bağımlılıksız düz JavaScript; derleme adımı yok. Dosyalar `app/assets` yerine **`core/src/main/resources/admin/`**
  altında (JVM testleri paneli de sunabilsin; APK'ya core jar'ının kaynaklarıyla girer), `/_admin/` yolunda.
- [x] Panel yalnızca yönetici kimliğiyle; giriş telefonda gösterilen tek kullanımlık 6 haneli kodla (5 dk, 5 hatalı denemede
  geçersiz), oturum `adminPanel.sessionHours` (bellekte, uygulama kapanınca biter). CSP: yalnızca kendi kaynakları,
  çerçeveye konamaz; veriler yalnızca metin olarak yazılır.
- [x] Yönetim API'leri: `/_admin/api/config` (oku / plan / deploy), `/_admin/api/logs` ve `/logs/stream` (SSE, en çok 30 dk,
  panel yeniden bağlanır), `/_admin/api/backups`. Kayıt/kullanıcı/metrik işleri normal API'yi panel oturumuyla kullanır.

**Kabul / testler:** `BackupTest` (SQLite ve PostgreSQL'den yedek, iki lehçeye geri yükleme, kimlikler ve sayaç, dosyalar,
gizli dosyalar ve sırlar yedekte değil, eksik/bozuk yedeğin reddi, başarısız geri yüklemede verinin değişmemesi, eski
yedeklerin silinmesi, zamanlama), `MetricsTest` (sayaçlar, uç adları, JSON/Prometheus, dakikalık seri), `AdminPanelTest`
(eşleştirme kodu: süre, tek kullanım, hatalı deneme; panel dosyaları ve CSP, panel API'leri, gerçek sunucuda canlı log akışı,
yedek indirme, çıkış, kapalıyken yok), `WizardViewModelTest`.

---

## Faz 9 — Erişim kolaylıkları ve kendini güncelleme

### 9.1 Dış erişim ve TLS
Ktor'un CIO motoru sunucu tarafında TLS desteklemediği için TLS uygulamadaki küçük bir ters vekilde (`TlsProxy`) sonlanır.
- [x] **Doğrudan (IP):** HTTPS ucu + kendinden imzalı sertifika (sabitleme ile), Wi-Fi'da NAT-PMP/UPnP ile otomatik port
  yönlendirme (yenileme, kapanışta kaldırma), CGNAT / çift NAT / IPv6 tespiti, DuckDNS, ağ değişince yeniden kontrol.
- [x] **Cloudflare Tunnel:** cloudflared bileşen paketi (Termux derlemesi, DNS düzeltmesi), hesapsız hızlı tünel
  (adres Durum ekranında) ve token'lı adlandırılmış tünel; sihirbazdan tek dokunuşla kurulum.
- [x] **Tailscale:** bileşen yerine Tailscale Android uygulaması (VPN izni ve oturum uygulamada); kurulu/bağlı algılama,
  tailnet adresi.
- [x] API sıkılaştırma: istemci başına istek sınırı, hatalı kimlik denemesinde geçici engel, gövde sınırı, düz HTTP
  portuna internetten gelen isteği reddetme, güvenlik başlıkları; internete açık modda kimlik doğrulama zorunlu
  (bilinçli onay hariç).
- [x] Cihazda doğrulama: cloudflared (DNS, QUIC/HTTP2), UPnP (gerçek modemler), mobil IPv6. *(Cihaz testi e1-e6.)*
- [x] Doğrudan erişimde gerçek sertifika: DuckDNS adıyla Let's Encrypt DNS-01 (tarayıcı uyarısı kalkar).
  *Durum:* `AcmeClient` (RFC 8555, ES256 JWS, nonce yenileme, Retry-After'lı yoklama), `CertificateManager` (yenileme
  bitişe 30 gün kala, başarısızlıkta 6 saat bekleme), DuckDNS TXT kaydı + DoH ile yayılma beklemesi. Sertifika HTTPS
  ucunun mevcut anahtarıyla istenir (pin değişmez). Sahte ACME sunucusuna karşı uçtan uca test (`AcmeTest`); gerçek
  Let's Encrypt ve DuckDNS ile **henüz denenmedi**. Konfigürasyon v10: `access.direct.ddns.certificate`.

### 9.2 Kendini güncelleme
- [x] GitHub Releases API'sinden son sürümü kontrol et (günde bir, kapatılabilir; ön sürümler isteğe bağlı), sürüm notlarını göster.
- [x] APK'yı indir, `.sha256` ile özeti ve imza sertifikasının mevcut uygulamayla aynı olduğunu doğrula, `PackageInstaller` ile kur
  (`REQUEST_INSTALL_PACKAGES` izni).
- [x] Güncelleme sonrası `MY_PACKAGE_REPLACED` ile sunucu otomatik geri gelir: "cihaz açılınca başlat" kapalı olsa da,
  güncelleme sırasında çalışıyorsa.
  *Not:* minSdk 26-27'de `getPackageArchiveInfo` v2 imzasını okuyamaz; orada imza denetimini Android kurulumda yapar.

### 9.3 Sürüm yayınlama
- [x] GitHub Actions (`release.yml`): `:core:test`, `:app:testDebugUnitTest`, `:app:assembleRelease`, imzalama (anahtar
  secrets'ta), `apksigner verify`, Release'e APK + sha256 yükleme. Sürüm adı/kodu etiketten (`-PappVersion`).
- [x] Bileşen deposu (`components.json` + zip'ler) için ayrı bir iş akışı (`components.yml`, Faz 3'te eklendi).
- [x] İlk imzalı sürümün yayınlanması (anahtar ve secrets kullanıcıda).
  *Durum (26 Ekim 2026):* 0.9.0, 0.9.1, 0.9.2 ve 0.9.3 imzalı olarak yayınlandı (ayrıntı 17.3).

---

## Faz 10 — Canlı abonelik, arama, e-posta, API dokümanı

**Hedef:** istemci uygulamaların ihtiyaç duyduğu dört eksik: değişiklikleri anında alma, hızlı arama, e-posta ile hesap
akışları ve makinece okunur API dokümanı. Konfigürasyon v11 (yalnızca isteğe bağlı alanlar).

### 10.1 Canlı abonelik (realtime)
- [x] `GET /api/realtime?collections=a,b` (Server-Sent Events): kayıt oluşturma/güncelleme/silme olayları. Kimlik
  `Authorization` başlığıyla veya (tarayıcıda `EventSource` başlık gönderemediği için) `?token=` ile.
- [x] Kurallar her olayda uygulanır: görüntüleme izni olmayan koleksiyon/kayıt gönderilmez (`owner` kuralında yalnızca kendi
  kayıtları). Script'lerin `ctx.db` yazmaları da yayınlanır.
- [x] Kopan bağlantı `Last-Event-ID` ile son olaylardan devam eder; tampondan çıkmışsa `reset` olayı (istemci yeniden listeler).
- [x] `realtime.enabled`, `realtime.maxConnections`; sihirbazda anahtar, API gezgininde örnekler, panelde kayıtlar canlı yenilenir.
  *Not:* ilişki yüzünden zincirleme silinen/boşaltılan kayıtlar için ayrı olay yayınlanmaz. Bağlantı en çok 30 dk açık
  kalır (süresi dolan token'la sonsuza dek açık kalmasın); istemci yeniden bağlanır. `RealtimeTest` gerçek CIO sunucusunda.

### 10.2 Arama ve indeksler
- [x] Alan başına `index` (benzersiz olmayan indeks); şema planı indeks ekleme/kaldırmayı gösterir.
- [x] Koleksiyon başına `search` alanları ve `?q=` parametresi: büyük/küçük harf ve Türkçe karakterden bağımsız
  (ı/i, ş/s, ğ/g, ü/u, ö/o, ç/c), kelimelerin hepsi geçmeli. Gizli `_search` sütununda normalize metin; arama alanları
  değişince deploy'da yeniden doldurulur. SQLite ve PostgreSQL aynı davranır.
  *Not:* Android'in SQLite'ında FTS5 garanti olmadığı ve LOWER/LIKE Türkçe harfleri bilmediği için tam metin arama
  yerine normalize sütun + LIKE seçildi; telefon ölçeğindeki veride yeterli. `SearchTest` iki lehçede.

### 10.3 E-posta: doğrulama ve parola sıfırlama
- [x] `email` bölümü: SMTP sunucusu (STARTTLS/SSL), kullanıcı, parola (sır deposunda), gönderen; hazır ayarlar (Gmail,
  Outlook, Yandex). Bağımlılıksız küçük SMTP istemcisi; uygulamadan "deneme e-postası gönder".
- [x] `POST /auth/request-reset`, `/auth/confirm-reset`, `/auth/request-verification`, `/auth/confirm-verification`.
  Belirteçler kısa ömürlü ve tek amaçlı; parola değişince sıfırlama belirteci geçersizleşir. Var olmayan e-posta için
  de aynı yanıt (hesap varlığı sızdırılmaz), adres ve IP başına sınır.
- [x] Sunucunun kendi küçük sayfaları (`/_auth/reset`, `/_auth/verify`): istemci uygulama yazmadan da akış çalışır.
- [x] İsteğe bağlı: girişte doğrulanmış e-posta zorunlu. Script'lerde `ctx.mail.send(...)`.
  *Not:* belirteçler durumsuz JWT (ayrı hedef, amaç, e-posta ve parola özeti parmak izi); ek tablo gerekmedi. Gerçek
  SMTP sağlayıcılarıyla (Gmail vb.) henüz denenmedi; `EmailTest` STARTTLS/SSL'li sahte SMTP sunucusuna karşı.

### 10.4 OpenAPI ve istemci örnekleri
- [x] `GET /api/_openapi.json` (OpenAPI 3.1): koleksiyonlar, alan tipleri, kurallar, kullanıcı uçları, dosyalar,
  realtime. İsteyenin yetkisine göre: yönetici her şeyi, diğerleri erişebildiklerini görür.
- [x] Web panelinde "API" sekmesi (uçlar, şemalar, deneme), uygulamadaki API gezgininde JavaScript (fetch/EventSource) ve
  Kotlin örnekleri.
  *Not:* panelde "deneme" yerine uç ayrıntıları ve curl; deneme için Kayıtlar sekmesi ve uygulamadaki API gezgini var.

---

## Faz 11 — Entegrasyon, raporlama, ince yetki, çoklu sunucu

**Hedef:** sunucuyu dış servislere bağlamak (webhook, sosyal giriş, push), veriyi toplu işlemek ve raporlamak, yetkiyi
inceltmek ve aynı telefonda birden çok sunucu çalıştırmak. Konfigürasyon v12 (yalnızca isteğe bağlı alanlar).

### 11.1 Webhook'lar
- [x] `webhooks[]`: ad, adres, koleksiyonlar, olaylar (create/update/delete), imza sırrı (şifreli depoda).
- [x] İmzalı POST (`X-DroidServer-Signature: sha256=<HMAC>`), zaman damgası, teslim kimliği; 10 sn zaman aşımı,
  başarısızlıkta artan aralıkla 3 yeniden deneme (bellekte; uygulama kapanırsa bekleyenler kaybolur).
- [x] Son teslimler (durum, süre, hata) uygulamada ve panelde; "deneme gönder".

### 11.2 Toplu işlem ve özetler
- [x] `POST /api/batch`: birden çok oluştur/güncelle/sil tek işlemde (hepsi ya da hiçbiri), her biri kendi kuralıyla.
- [x] `GET /api/collections/{c}/aggregate?count&sum=a&avg=b&min=..&max=..&groupBy=x` (filtre ve kurallarla birlikte).

### 11.3 Koşullu kurallar ve alan gizliliği
- [x] Kurala koşul: `rules.conditions.<işlem> = {"filter": "status=published", "owner": true}` → yalnızca koşula uyan
  kayıtlar; oluşturmada yeni kayıt, diğerlerinde mevcut kayıt denetlenir. Sahip istisnası (herkese yayınlananlar,
  sahibine hepsi) ve `@me`. Liste, tek kayıt, özet, `expand`, toplu işlem ve canlı abonelikte (bellekte, aynı sonuç) uygulanır.
- [x] Alan düzeyinde gizlilik: `fields[].visibility: owner|admin`; gizli alana göre filtre/sıralama/özet yasak,
  `admin` alanını yalnızca yönetici yazar. Sihirbazda koşul ve "Kim görür" düzenleyicileri.

### 11.4 İçe / dışa aktarma
- [x] Koleksiyonu CSV veya JSON olarak dışa aktarma (filtreyle; Excel için noktalı virgül, BOM, formül koruması),
  dosyadan içe aktarma (alan eşleme, doğrulama, önizleme, upsert, hepsi ya da hiçbiri); uygulamadan ve panelden.

### 11.5 Kapsamlı API anahtarları
- [x] Birden çok adlandırılmış anahtar (`auth.keys[]`, yalnızca SHA-256 özeti): tam yönetici, salt okunur veya belirli
  koleksiyonlar; son kullanma tarihi, son kullanım zamanı, uygulamadan iptal. Mevcut anahtarlar tam yetkili olarak kalır.

### 11.6 Sosyal giriş (OAuth2)
- [x] Google ve GitHub ile giriş (kendi OAuth istemci kimliğinizle; PKCE + state + tarayıcıya bağlı çerez), hesap
  doğrulanmış e-postayla eşleşir veya açılır; izinli dönüş adresine tek kullanımlık kod, `POST /auth/oauth/exchange`.

### 11.7 Web push bildirimleri
- [x] VAPID anahtarları telefonda üretilir; tarayıcı abonelikleri kullanıcıya bağlı saklanır (`_push_subscriptions`,
  yalnızca bilinen itme servisleri); RFC 8291 şifreleme (RFC test vektörüyle doğrulandı), RFC 8292 VAPID.
- [x] Script'lerden `ctx.push.send(kullanıcı, başlık, metin)`, yönetici `POST /push/send`; `push.notify` ile kayıt
  olayında sahibine bildirim.

### 11.8 Çoklu sunucu profili
- [x] Aynı telefonda birden çok bağımsız sunucu (ayrı konfigürasyon, port, veritabanı, dosyalar); uygulamada profil
  seçimi; mevcut kurulum "varsayılan" profil olur. Aynı anda biri çalışır (geçişte durdurulur); bileşenler ortak.

### 11.9 Uzman modu
- [x] Sihirbazda "Uzman" düğmesi: otomatik eklenen tüm uçlar (sunucu, yönetici, hesap, sosyal giriş, web push,
  koleksiyon) kapatılabilir veya yolu değiştirilebilir; sistem alanları (`id`, `created_at`, `updated_at`, kullanıcılarda
  `email`, `password`, `verified`, `role`) API'de yeniden adlandırılabilir veya kaldırılabilir (veritabanı sütunu
  değişmez); token süreleri, giriş ve istek sınırları. OpenAPI, örnekler, panel, dışa/içe aktarma, canlı abonelik ve
  webhook'lar etkin yolları/adları kullanır.

---

## Faz 12 — Veri kalitesi, güvenlik, dayanıklılık ve geliştirici araçları

**Hedef:** veriyi kaynağında doğrulamak, değişiklikleri geri alınabilir yapmak, kaynakları paylaştırmak, hesapları
ikinci adımla korumak, sunucuyu hızlandırmak, yedekleri telefon dışına taşımak ve istemci geliştirmeyi kolaylaştırmak.
Konfigürasyon v13 (yeni alan tipleri; mevcut ayarlar değişmez).

### 12.1 Alan doğrulama ve tipler
- [x] `select` ve `multiselect` tipleri (`options`), metinde `format` (e-posta, URL), `minLength`/`maxLength`,
  `pattern`; sayıda `min`/`max`. Doğrulama hataları alan alan; sihirbaz, OpenAPI ve panel bunları bilir.
  Çoklu seçim JSON dizisi metni olarak saklanır; `?alan=seçenek` "içerir" (SQLite `instr`, PostgreSQL `strpos`;
  seçeneklerde `"` ve `\` yasak olduğundan `"seçenek"` aramak tam eşleşmedir). Config v13.
- [x] Hesaplanmış alanlar: basit ifade (`adet * fiyat`, `ad + " " + soyad`), yazmada hesaplanır, istemci yazamaz.

### 12.2 Geçmiş ve çöp kutusu
- [x] Koleksiyon başına isteğe bağlı kayıt geçmişi: her değişiklikte önceki hal, kim (kullanıcı/anahtar/yönetici), ne zaman;
  `GET .../records/{id}/history`, eski sürüme dönme. Her sürüm kaydın değişiklik sonrası tam hali (`_history`); kayıt
  başına `keep` sürüm. Yalnızca yönetici/yetkili anahtar (gizli alanları da içerir).
- [x] Çöp kutusu: silinen kayıt N gün saklanır (`GET .../trash`, geri yükle, kalıcı sil); süre dolunca temizlenir.
  `_trash`'te kaydın hali; dosyalar süre dolana kadar depoda kalır; geri yükleme aynı kimlikle ve bugünkü doğrulamayla
  (AUTOINCREMENT/identity kimlikleri yeniden kullanmadığından çakışmaz).

### 12.3 Kotalar
- [x] Kullanıcı başına: koleksiyon başına en çok kayıt, toplam dosya depolama (MB), günlük istek. Aşılınca 403 (kayıt),
  413 (depolama), 429 (istek) ve açıklayıcı hata (`details.quota`); `GET /auth/me/usage`; uygulamada kullanıcı kartında
  kullanım. İstek sayacı bellekte (ServerEngine; deploy'lar arasında sürer). Yöneticiler ve anahtarlar muaf.

### 12.4 İki adımlı doğrulama
- [x] Kullanıcılar için TOTP (RFC 6238; Google Authenticator vb.), 10 yedek kod; isteğe bağlı veya zorunlu. Giriş
  `challenge` (5 dk JWT, ayrı hedef) + `/auth/2fa/verify`; anahtar `_two_factor`'da AES-GCM ile şifreli (anahtar
  kullanıcı token imza anahtarından türetilir), kod tekrarına karşı `last_step`. Zorunlu modda kurmamış kullanıcı
  `restricted` (yalnızca hesap uçları).
- [x] E-postayla tek kullanımlık kodla giriş (parolasız): uzun bağlantı belirteci yerine 8 haneli kod (mobil
  istemcide yazılabilir; isteğe bağlı istemci sayfasına bağlantı), 10 dk, 5 deneme. Web paneli girişine isteğe bağlı
  TOTP (eşleştirme kodunun deneme hakkını paylaşır).

### 12.5 Performans
- [x] Yanıtlarda ETag ve `If-None-Match` → 304; gzip/deflate sıkıştırma; tam metin arama dizini ve alaka sıralaması.
  Karar: SQLite FTS4 / PostgreSQL tsvector yerine taşınabilir kelime dizini (`_search_terms`: kelime, ilk 3 harf
  indeksli, geçme sayısı). FTS4 ile tsvector'ün kelime ayırması ve sıralaması farklı olduğundan iki veritabanı farklı
  sonuç verirdi; FTS4'te hazır alaka (bm25) yok. Kelime başı eşleşmesi `prefix = ? AND substr(term, 1, n) = ?` ile
  (PostgreSQL'de harmanlamadan bağımsız). ETag zayıf (sıkıştırmadan bağımsız), yalnızca GET metin yanıtlarında.

### 12.6 Bulut yedeği
- [x] Zamanlanmış/elle yedeklerin WebDAV (Nextcloud) veya S3 uyumlu depoya (Backblaze B2, MinIO, R2) yüklenmesi;
  parolayla istemci tarafı şifreleme (AES-GCM); uzaktaki yedekleri listeleme ve başka telefona geri yükleme.
  `.dsbk` biçimi: başlık + 1 MiB'lık GCM parçaları (nonce = önek + sıra, son parça işareti ek veride). HTTP için
  Ktor CIO istemcisi (WebDAV PROPFIND/MKCOL `HttpURLConnection`'da yok). SigV4 AWS test vektörüyle sınanır; WebDAV ve
  S3 sahte sunucularla uçtan uca.

### 12.7 Tipli istemci SDK'sı
- [x] Konfigürasyondan TypeScript ve Kotlin istemcisi: koleksiyon tipleri, CRUD, filtre, giriş/yenileme, canlı abonelik,
  dosya yükleme; uygulamadan paylaşma, panelden ve `GET /_sdk/{ts|kotlin}` ile indirme. Doğrulama: Kotlin çıktısı test
  kaynaklarında altın dosya olarak derlenip gerçek sunucuya karşı çalıştırılır; TS çıktısı Node'da (tip silme) çalıştırılıp
  `tsc --strict --erasableSyntaxOnly` ile denetlenir.

### 12.8 Panelden şema düzenleme
- [x] Web panelinde görsel koleksiyon/alan/kural düzenleyici; şema planı (değişiklik ve veri kaybı uyarıları) ve deploy.
  "Şema" sekmesi konfigürasyonun yalnızca `collections` kısmını tarayıcıda düzenler (bilinmeyen alanlar ve sır
  referansları korunur); tip değişiminde kayıtlı tipe göre `typeChange` (dönüştür/sil) sorulur, plan mevcut
  `/_admin/api/config/plan` ucuyla; yeniden adlandırmada ilişki hedefleri izlenir.

---

## Faz 13 — İşletim, güvenlik ve yaygınlaştırma

Kullanıcı seçimi: sekiz başlığın hepsi. Sıra: önce sunucu çekirdeği (denetim, güvenlik duvarı, uyarılar, kuyruk), sonra
kullanım kolaylığı (şablonlar, keşif/QR), sonra dağıtık çalışma (canlı kopya) ve en son dil desteği (her şeye dokunur).

### 13.1 Denetim kaydı
- [x] Yönetici işlemleri (deploy, konfigürasyon kaydı, anahtar oluşturma/iptal, kullanıcı rol/parola/silme, 2FA sıfırlama,
  geri yükleme, çöp kutusundan kalıcı silme, içe aktarma) kim/ne zaman/nereden; uygulamada ve panelde liste, filtre,
  CSV; saklama süresi. Karar: tablo yerine profil klasöründe `audit.jsonl` (sunucu dururken, veritabanı taşınırken ve
  geri yüklemede korunur; geri yükleme kaydı silemez). Deploy satırı eski/yeni konfigürasyon farkının özeti (sırlar yok).

### 13.2 Güvenlik duvarı
- [x] IP/CIDR izin ve engel listeleri (internet ve yerel ağ ayrı), adlandırılmış anahtar ve kullanıcı başına dakikalık
  hız sınırı, art arda başarısız kimlik doğrulamada otomatik geçici engel; engellenenler listesi ve elle kaldırma.
  Kararlar: engel izinden önce gelir; izin listesi doluyken yerel ağ varsayılan olarak yine erişir (`allowLocalNetwork`),
  telefonun kendisi hiç engellenmez. Engeller motor düzeyinde tutulur (deploy'da sürer, uygulama kapanınca sıfırlanır).
  Anahtar sınırı anahtarın kendisine (adresten bağımsız), kullanıcı sınırı hesaba sayılır.

### 13.3 Sağlık uyarıları
- [x] Disk dolmak üzere, 5xx oranı yüksek, sertifika bitiyor, pil sıcak, yedek başarısız, sunucu çöktü gibi durumlarda
  telefon bildirimi, e-posta veya Telegram; eşikler ve sessiz saatler ayarlanabilir; aynı uyarı tekrar etmez.
  Kararlar: varsayılan açık (yalnızca telefon bildirimi); durum uyarıları `repeatHours`'ta bir hatırlatılır ve düzelince
  bildirilir, olaylar aynı süre içinde tekrar etmez. Sessiz saatlerde kritikler (sunucu/bileşen durdu, disk doldu,
  çökme) yine gider. Telegram sohbet kimliği `getUpdates` ile otomatik bulunur. Eski pil ısınma bildirimi bu yapıya taşındı.

### 13.4 Arka plan iş kuyruğu
- [x] Kalıcı kuyruk (`_jobs`): script'ten `ctx.jobs.enqueue(ad, veri, {gecikme})`, kayıt olaylarından iş; yeniden deneme
  (üstel bekleme), eşzamanlılık sınırı, durum ve sonuç; panelde/uygulamada liste, yeniden çalıştır, iptal.
  Kararlar: iş türleri script'te `jobAdd(ad, işleyici, {retries, timeoutSec, concurrency})`; kayıt olaylarından iş
  `onAfter…` içinde `ctx.jobs.enqueue` ile (ayrı konfigürasyon yok). "En az bir kez" çalışma; `fail(4xx)` kalıcı hata.
  `key` ile tekilleştirme. Veri taşınırken (yazmalar kapalı) iş alınmaz. İş hatasının ayrıntısı (dosya:satır) sonuçta
  saklanır, yalnızca yönetici görür.

### 13.5 Hazır uygulama şablonları
- [x] Blog, mağaza/sipariş, randevu, görev takibi: koleksiyonlar, ilişkiler, kurallar, örnek veri ve statik site; sihirbazda
  tek dokunuşla (mevcut konfigürasyona ekle veya yeni profil).
  Kararlar: kurallar koşullu kurallarla (yayındaki yazı, onaylı yorum, satıştaki ürün; istemci sipariş/randevu durumunu
  veya yorum onayını kendisi veremez). Örnek veri ve site deploy'dan sonra kurulur (bekleyen kurulum profil klasöründe
  `template.json`); örnekler yalnızca boş koleksiyonlara. Ad çakışmasında yeniden adlandırma yapılmaz (ilişkiler ve
  site adlara bağlı), yeni profil önerilir. Görev takibinde örnek veri yok (kayıtlar kullanıcıya özel).

### 13.6 Yerel ağ keşfi ve QR
- [x] mDNS/DNS-SD ile `_droidserver._tcp` duyurusu; bağlantı bilgisini (adres, anahtar veya kısa ömürlü davet) QR ile
  paylaşma; SDK'larda keşif yardımcısı.
  Kararlar: duyuru Android `NsdManager` ile (varsayılan açık, sır yok). Kısa ömürlü davet JWT modunda süreli token;
  API anahtarı modunda ana anahtar uyarıyla (adlandırılmış anahtar önerilir). Panele QR ile giriş mevcut tek kullanımlık
  eşleştirme koduyla (`#pair=`). Keşif istemcisi "legacy unicast" sorgu (5353'ü dinlemeden); Kotlin SDK'da
  `discover()`, TS'de yalnızca `fromLink` (tarayıcılar mDNS yapamaz). QR: zxing core.

### 13.7 İkinci telefona canlı kopya
- [x] Ana sunucudaki değişikliklerin (kayıt olayları + dosyalar) başka bir DroidServer'a sürekli aktarılması; kopya salt
  okunur çalışır, durumu (gecikme) görünür; ana düşünce kopya yükseltilerek devralır.
  Kararlar: değişiklikler uygulama katmanında değil veritabanı tetikleyicileriyle yakalanır (`_changes`; içe aktarma,
  hesaplar, zincirleme silmeler kaçmaz); günlük yalnızca tablo ve kimlik tutar, kopya kaydın güncel halini çeker
  (tekrar uygulanabilir, SQLite ↔ PostgreSQL taşınabilir satır biçimi). Kopya çekerek (pull) çalışır, kaldığı sıra
  profil klasöründe; günlük kısaltılmışsa baştan eşitlenir. Sırlar dahil konfigürasyon anadan (devralmada istemciler
  çalışmaya devam etsin); oturumlar ve iş kuyruğu kopyalanmaz. Devralma elle (otomatik devralma ayrışmaya yol açar).

### 13.8 İngilizce arayüz
- [x] Uygulama, web paneli, API hata mesajları ve e-postalar için dil seçimi (Türkçe/İngilizce); çeviri kataloğu yapısı
  başka dillere açık.
  Kararlar: Türkçe kaynak metin katalog anahtarıdır (`tr("…{0}…")`, panelde `T("…")`), ayrı anahtar adı yok; tek
  etkin dil (uygulama ve sunucu aynı süreçte). Sabit listeler süreç başında çevrildiği için dil değişince uygulama
  yeniden açılır (çalışan sunucu yeniden başlatılır). Loglar ve veri değerleri çevrilmez. Panel dili sunucudan gelir
  (`/_admin/i18n.js`, CSP'ye uygun ayrı betik). Tamlık testi kaynağı tarar.

---

## Faz 14 — Ek güvenlik, veri yaşam döngüsü ve telefona özgü özellikler

Kullanıcı seçimi: sekiz başlığın hepsi. Konfigürasyon v14 (alan şifreleme eski sürümün yok sayamayacağı bir alan).
Sıra: önce yetki ve veri (roller, şifreleme, saklama süresi, görünümler), sonra gerçek zamanlı ve telefon özellikleri,
en son uygulamanın kendisi (kilit, sorun giderici).

### 14.1 Özel roller
- [x] `auth.users.roles` ile kullanıcı/yönetici dışında roller (editör, moderatör…); kullanıcıya atanır (uygulama ve
  panel), koleksiyon kurallarında işlem başına izin (`rules.roles`), script uçlarında `role:<ad>`, `ctx.auth.role`.
  Kararlar: rol kuralın üstüne ek izin verir ve o işlemi tüm kayıtlarda koşulsuz yapar (sahip sınırı yok), ama
  yönetici sayılmaz (yöneticiye özel alanlar gizli, `Kapalı` yine kapalı). Kullanıcının tek rolü olur. Rol adı
  değişince/silinince sihirbaz kurallardaki izinleri de günceller.

### 14.2 Alan şifreleme
- [x] Metin ve JSON alanlarında "Şifreli sakla": değer veritabanında, geçmişte, çöp kutusunda, yedeklerde ve canlı
  kopyada şifreli; API'de yetkiliye açık.
  Kararlar: AES-256-GCM, değer başına rastgele IV, biçim `enc:v1:<anahtar kimliği>:…`. Anahtar sihirbazda üretilir,
  telefonun şifreli deposunda durur (`database.fieldKey` = `secret:field_key`) ve yedeklere girmez; yedek manifestine
  yalnızca anahtar kimliği yazılır, farklı anahtarla geri yükleme reddedilir ("Var olan anahtarı gir"). Şifreli alan
  filtre, sıralama, özet, arama, benzersiz, indeks, koşul ve hesaplanan alanda kullanılamaz. Açıp kapatınca deploy
  mevcut değerleri (geçmiş ve çöp kutusu dahil) dönüştürür.

### 14.3 Saklama süresi
- [x] Koleksiyon başına "N günden eski kayıtları sil" (`retention`: gün, ölçülen zaman alanı, isteğe bağlı koşul);
  saatte bir bakım döngüsünde.
  Kararlar: silme normal silme yolundan geçer (ilişkilerin `onDelete`'i, dosyalar, geçmiş, çöp kutusu); bağlı kaydı
  olduğu için silinemeyen atlanıp loglanır; bir çalışmada koleksiyon başına en çok 500 kayıt. Webhook ve canlı abonelik
  olayı üretmez. Sistem tablolarının temizliği zaten vardı (çöp kutusu, iş kuyruğu `keepDays`, oturumlar, denetim kaydı,
  değişiklik günlüğü).

### 14.4 Görünümler ve raporlar
- [x] `views`: koleksiyonun seçilen sütunları (ilişki üzerinden bir adım: `customer.name`), sabit koşul (`@me` dahil),
  sıralama veya gruplu özet (`report`); `GET /views/{ad}` (JSON, `?format=csv`), `GET /views` (görülebilenler);
  sihirbazda Koleksiyonlar adımında, panelde "Görünümler" sekmesi, OpenAPI'de.
  Kararlar: SQL görünümü yerine uygulama katmanı (iki veritabanında aynı, şema değişikliğine dayanıklı); sorgu yönetici
  kapsamında çalışır, erişim görünümün kendisinde (`public`/`auth`/`admin` + roller). Yönetici dışına açık görünümde
  gizli alanlar ve kullanıcıların e-postası seçilemez; istemci yalnızca görünümdeki sütunlarla filtreleyebilir.

### 14.5 WebSocket kanalları
- [x] `realtime.channels`: `/realtime/ws` üzerinde iki yönlü kanallar (ad veya `room:*` kalıbı), katılma/gönderme
  kuralı (`public`/`auth`/`admin` + roller), çevrimiçi listesi (presence), son N ileti; script'lerden
  `ctx.channels.publish`.
  Kararlar: kanallar bellekte (kalıcı mesaj için koleksiyon + canlı abonelik var); kimlik `?token=` ile (tarayıcı
  WebSocket'i başlık gönderemez); bağlantı başına saniyede 20 ileti, ileti 16 KB; yavaş okuyan bağlantı kapatılır.
  Kayıt olayları SSE'de kalır (WebSocket'e taşınmadı: aynı kuralları iki yerde uygulamamak için).

### 14.6 Telefon özellikleri API'si
- [x] `phone`: SMS gönderme, son bilinen konum, cihaz durumu; script'lerden `ctx.sms.send`, `ctx.device.location()`,
  `ctx.device.status()`, yönetici API'si `/_phone/sms|location|status`. Her biri ayrı açılır, açılınca Android izni istenir.
  Kararlar: SMS yalnızca izinli öneklere (varsayılan `+90`; yurt dışı ücretli SMS'e karşı), günlük sınırla (sayaç diskte),
  her gönderim denetim kaydına (numara maskeli, metin yazılmaz). Konum `getLastKnownLocation` (GPS'i ayrıca
  çalıştırmaz, pil harcamaz). API yalnızca yönetici; kullanıcıya açmak isteyen script ucu yazar (`role:` ile).

### 14.7 Uygulama kilidi
- [x] Uygulama açılışta ve arka planda seçilen süreden (hemen / 1 dk / 5 dk) uzun kalınca telefonun doğrulamasını ister
  (parmak izi, yüz veya ekran kilidi PIN'i); açıkken ekran görüntüsü ve son uygulamalar önizlemesi engellenir; token,
  şifreleme anahtarı, bulut yedeği parolası, webhook sırrı gibi sırları kopyalamak ve erişim QR'ı ayrıca onay ister.
  Kararlar: ek kütüphane yerine sistemin BiometricPrompt'u (Android 10+; daha eskide ekran kilidi doğrulaması); kilidi
  açmak ve kapatmak da doğrulama ister; telefonun ekran kilidi sonradan kaldırılırsa kilit devre dışı kalır (kullanıcı
  dışarıda kalmasın). Sunucu kilitliyken de çalışır.

### 14.8 Sorun giderici
- [x] Durum → **Sorun giderici**: konfigürasyon, sunucunun yanıt verip vermediği (telefonun kendisinden `/health`),
  yerel ağ adresi, internet bağlantısı, erişim modu (tünel adresi yanıt veriyor mu, doğrudan erişim ve DuckDNS
  sorunları), sertifika süresi, bileşenler, pil optimizasyonu, bildirim izni, depolama ve etkin sağlık uyarıları; her
  bulguda önerilen çözüm düğmesi (sunucuyu başlat, pil/bildirim/Wi-Fi ayarı, sihirbazın Erişim adımı, Bileşenler, Loglar).
  Kararlar: kurallar core'da (`Diagnostics`, birim testli), girdileri app toplar. Doğrudan erişimde dış adres telefonun
  kendisinden denenmez (çoğu modem hairpin NAT yapmaz; yanlış alarm olurdu).

## Faz 15 — Ortam, kendi uygulamalarınız, bileşen kataloğu

- [x] **15.1 Ortam ve sırlar:** `.env` biçiminde ortak ortam değişkenleri (`env`), şifreli sırlar, içe/dışa aktarma.
- [x] **15.2 Kendi uygulamanızı çalıştırın:** Node.js/Python/Java/ikili uygulama, zip ile yükleme, sağlık denetimi ve
  geri dönüş, sunucunun yolu altında yayın.
- [x] **15.3 Bileşen kataloğu:** Node.js, Python, OpenJDK, Redis paketleri; tek dokunuşla kur ve çalıştır (cihazda
  doğrulama bekliyor).
- [x] **15.4 Git'ten deploy:** depo + dal, push webhook'u, sürüm geçmişi.

## Arayüz yenileme

- [x] Marka rengi ve Material You, açık/koyu seçimi; sunucu ekranında gruplu kartlar ve arama; durum panosu; boş
  durumlar ve ipuçları; sihirbaz akışı; web paneli yenileme; ekran görüntüleri.

## Faz 16 — Otomasyon, entegrasyon ve telefona özgü özellikler

Her alt fazda README (TR/EN), çeviriler ve cihaz testi adımları güncellendi; üç grup üç PR (#26, #27, #28).

- [x] **16.1 Otomasyon kuralları:** kayıt olayı veya zamanlama → koşul → e-posta, bildirim, webhook, kayıt güncelleme.
- [x] **16.2 Formlar:** koleksiyona kayıt ekleyen herkese açık sayfa, spam koruması.
- [x] **16.3 GraphQL:** koleksiyonlardan şema, sorgu/mutasyon, REST'le aynı kurallar.
- [x] **16.4 Yapay zekâ:** Claude, OpenAI, Gemini (ve OpenAI uyumlu yerel modeller); kayıtlara soru, anlamsal arama.
- [x] **16.5 Hızlı ayar kutucuğu ve widget.**
- [x] **16.6 SMS ile giriş:** numara ve istemci başına sınırlar.
- [x] **16.7 Tasker ve otomasyon uygulamaları:** anahtarlı komutlar, seçilen uygulamalara olay yayını.
- [x] **16.8 WebDAV ağ sürücüsü:** Digest kimlik, paylaşımlar, salt okunur seçenekler.
- [x] **16.9 Otomatik devralma:** tanık adresi, eski ana sunucunun devre dışı bırakılması (fence), kayıpsız geri alma,
  SDK'da yedek adres.
- [x] **16.10 Takımlar:** `team` kuralı, `/teams` uçları, Takımlar ekranı.
- [x] **16.11 Komut satırı aracı:** tek dosya Node.js, `/_cli`.
- [x] **16.12 MQTT (IoT):** gömülü MQTT 3.1.1 sunucusu, mesaj → kayıt, kayıt olayı → yayın.

---

## Faz 17 — Sağlamlaştırma, panel eşitleme, güvenli bağlantılar, ev otomasyonu ve araçlar

Kullanıcı seçimi: sekiz başlığın hepsi. Faz 16'daki gibi dört gruba bölünür; her grup ayrı PR. Her alt fazda README
(TR/EN), çeviriler (`en.json`, `panel-en.json`) ve cihaz testi adımları güncellenir, grup sonunda cihaz testi paketi
verilir. Sıra gerekçesi: önce sahada çıkan sorunlar ve yayın (yeni özellik yükü kullanıcıyı daha kararsız bir tabana
oturtmasın), sonra panelin eksiklerini kapatma, sonra güvenlik, en son yeni özellik alanları.

### Grup 1 — Sağlamlaştırma ve web paneli eşitleme

**17.1 Cihaz testi bulguları**
- [x] Cihaz testi sonuçlarındaki `fail` adımların hepsi: kök neden, düzeltme, ilgili JVM testi; adım metni yanlışsa metni
  düzelt. (Sonuç dosyası kullanıcıdan gelecek; bu alt faz ona göre büyüyüp küçülür.)
  *Durum (23 Ekim 2026):* 137 adımın 77'si Tamam, `fail` yok; Faz 12-16 ve yeni arayüz adımları (60) henüz denenmedi.
- [x] Ağ sürücüsü bağlanma talimatına KDE/Dolphin (Sunucu: yalnızca IP, Kapı: 8080, Klasör: /dav, şifreleme kapalı;
  ya da `webdav://ip:8080/dav`) ve Windows'un Digest/Basic davranışına göre not.
- [x] "Cihazda doğrulama bekliyor" işaretli maddeler için hedefli adımlar: cloudflared (DNS, QUIC/HTTP2), UPnP gerçek
  modem, mobil IPv6, PostgreSQL bileşeni, bileşen kataloğu.
  *Durum:* cloudflared, UPnP, IPv6 ve PostgreSQL cihazda geçti (e1-e6, p1-p7); katalog adımları zaten var (f15k1, f15r1,
  f15p1). Eksik çıkan Faz 16.5-16.12 adımları eklendi (`faz16b`, f16h1-f16m2).

**17.2 Android 14/15 uyumu ve pil**
- [x] Ön plan servis türleri (`dataSync`/`specialUse`) ve Android 15'in süre sınırları; uzun süre çalışmada servisin
  öldürülmemesi için kontroller (sorun gidericiye ek bulgular).
  *Durum:* servis zaten `specialUse` (Android 14+ türüyle başlatılıyor). Tür zorunluluğu (targetSdk 34+) ve Android 15'in
  `dataSync` süre sınırı ile açılışta ön plan servis kısıtları (targetSdk 35+) targetSdk 28'de uygulanmaz; `specialUse`'un
  süre sınırı yok. Sorun gidericiye eklendi: "Kısıtlı" pil ayarı (`isBackgroundRestricted`), bileşen varken Android 12+
  alt süreç kısıtı, sistemin servisi yeniden başlatması (Android 11+ `ApplicationExitInfo` nedeniyle).
- [x] Kesintisiz çalışma ölçümü: 24 saatlik çalışmada pil ve bellek; sağlık uyarılarına "servis yeniden başlatıldı"
  olayı.
  *Durum (10 Aralık 2026):* kullanıcının gözlemi: son sürümden beri cihazda sorunsuz ve aralıksız çalışıyor.
  Cihaz yeniden başlatıldıktan sonra servisleri başlatıp çalışmaya devam ediyor. Ekran kilitliyken de arka planda
  düzgün çalışıyor. Pil ve bellek için sayısal ölçüm alınmadı; kullanıcı gerekli görmedi.
  *Durum:* `AlertKind.RESTART` eklendi (START_STICKY ile yeniden başlatmada; çökme uyarısı varsa onun yerine gelmez),
  Loglar'a ve sorun gidericiye de düşer. Ölçüm cihaz testi f17b3'te (kullanıcı); f17b1-f17b2 yeni denetimler için.
- [x] Hedef SDK güncellemesi ve lint uyarılarının (WakelockTimeout dahil) gözden geçirilmesi.
  *Durum:* lint temiz (0 hata, 0 uyarı; önceden var olan 1 Compose ipucu). WakelockTimeout bilinçli olarak bastırıldı:
  süreli kilit uzun yedekte veya bakım döngüsü durursa sunucuyu uyutur. Hedef SDK açık karar: 29+ indirilen bileşenlerin
  çalıştırılmasını (W^X) engeller; bkz. 17.14 Play Store sorusu.
  *Durum (26 Ekim 2026):* Faz 19'da çözüldü: GitHub sürümü (`full`) targetSdk 28'de kalır, Play sürümü (`play`)
  targetSdk 36; lint iki türde de temiz.

**17.3 İlk imzalı sürüm**
- [ ] Release iş akışının uçtan uca denenmesi (imza anahtarı ve GitHub secrets kullanıcıda), sürüm notu şablonu,
  uygulama içi güncellemenin gerçek sürümle doğrulanması.
  *Durum (26 Ekim 2026):* iş akışı dört sürümde uçtan uca çalıştı (0.9.0–0.9.3; 0.9.3 Play AAB'sini de üretir). Kalan
  (kullanıcı): uygulama içi güncellemenin gerçek sürümle denenmesi (cihaz testi g2; örn. 0.9.2 kurulu telefonda
  0.9.3'e güncelleme).
- Karar: sürüm numaralandırması (0.x mi 1.0 mı) ve ilk sürümde hangi özelliklerin "deneysel" işaretleneceği.
  *Karar (kullanıcı, 23 Ekim 2026):* ilk sürüm **0.9.0**; cihaz testinde henüz denenmemiş her özellik "deneysel"
  (test geçtikçe listeden çıkar), targetSdk 28'de kalır.
  *Durum:* sürüm notu şablonu (`release-notes/TEMPLATE.md`) ve `0.9.0.md` hazır; `release.yml` `<sürüm>.md`'yi
  notun başına koyar. Kalan (kullanıcıda): imza anahtarı ve dört secret (şu an tanımlı değil), `v0.9.0` etiketi, ardından
  `v0.9.1` ile uygulama içi güncellemenin gerçek sürümle denenmesi (cihaz testi g2'nin imzalı yolu).
  *Durum (24 Ekim 2026):* `0.9.0.md`'nin "Deneysel" listesi Faz 17-18 ve MQTT TLS ile güncellendi; README'de `gh` ile
  secret ekleme ve iş akışını elle çalıştırma (`gh workflow run release.yml -f version=…`), mağaza açıklamaları,
  gizlilik politikası (harita karoları, yerel YZ indirmesi, ödeme sağlayıcıları) ve F-Droid açık konuları (model
  lisansları, özgür olmayan ağ hizmetleri) güncel.
  *Durum (24 Ekim 2026):* 0.9.0 ve 0.9.1 yayınlandı (`dev.droidserver.app`). Ardından uygulama kimliği
  **`com.plyg.droidserver`**, kod paketleri `com.plyg.droidserver.app` / `.core` oldu (kullanıcı kararı); Tasker, widget
  ve servis eylemleri `com.plyg.droidserver.*`, llama.cpp JNI adları, üretilen SDK'ların test paketi, F-Droid taslağı
  (`docs/fdroid/com.plyg.droidserver.yml`) buna göre. Yeni kimlik Android için ayrı uygulamadır: 0.9.x kendini ona
  güncelleyemez (yedek al, kaldır, kur, geri yükle; Tasker profillerindeki eylem adları değişir). Bileşen binary'lerine
  gömülen yollar (`tools/patch-termux-paths.py`, `tools/package-cloudflared.sh`) yeni kimliğe göre; eski kimlikle
  paketlenmiş bileşenlerin geçici klasör yolu da çevrilmeye devam eder. Sınır: Termux yolu 35 bayt,
  `/data/user/0/com.plyg.droidserver/t` tam 35; ikinci kullanıcı/iş profilinde (`/data/user/10/…`, 36) yol sığmaz.

**17.4 Web panelini eşitleme**
- [x] Panelde yalnızca uygulamada olan ekranlar: Takımlar, MQTT (durum, yönlendirmeler, komut), Canlı kopya ve devralma
  durumu/ayarları, Ağ sürücüsü, YZ (kullanım, dizin), Kendi uygulamalarınız (durum, deploy), Komut satırı (kurulum
  komutları), Otomasyonlar ve Formlar düzenleme.
- [x] Her ekran için önce yönetici API'si (yoksa) — panel ve CLI aynı uçları kullanır.
- Kabul: panelden yapılan değişiklik uygulamadaki ile aynı doğrulamadan geçer (aynı `ConfigValidator`), denetim kaydına
  `panel` olarak düşer; panel testleri (mevcut `AdminPanelTest` kalıbında) her ekran için.
  *Durum:* Kullanıcılar sekmesinde Takımlar; yeni **Otomasyon** (kurallar, Şimdi dene, formlar) ve **Servisler** (MQTT,
  ağ sürücüsü, canlı kopya/devralma, YZ, kendi uygulamalarınız, CLI) sekmeleri. Ayarlar `config/plan` + `config/deploy`
  yolundan (AppAdminHost → ConfigValidator, denetimde `panel`). Yeni uçlar: `GET /_admin/api/replica`,
  `POST /_admin/api/replica/takeover` (AdminHost.replica/takeover; uygulamadaki Devral ile aynı `Failover.promote`).
  Mevcut durum uçları (`/_mqtt`, `/_ai`, `/_apps`, `/_automations`, `/teams`) `/info` yollarına eklendi. Testler:
  `AdminPanelTest` (otomasyon, servisler ve takımlar; canlı kopya ekranı). Sırlar (YZ anahtarı, kopya anahtarı) ve zip
  yükleme telefonda kalır. Cihaz testi f17p1-f17p3.

### Grup 2 — Güvenli bağlantılar ve ev otomasyonu

**17.5 MQTT ve ağ sürücüsü için TLS**
- [x] MQTT'ye TLS dinleyicisi (8883), doğrudan erişimdeki sertifikayla (Let's Encrypt veya kendinden imzalı); düz 1883
  isteğe bağlı kapatılabilir.
  *Karar (kullanıcı, 24 Ekim 2026):* doğrudan erişimin sertifikası yerine **yerel kök sertifika**: cihazlar telefona IP
  adresiyle bağlandığı için o sertifikalar ad doğrulamasından geçmez. Düz 1883 varsayılan açık, kapatılabilir.
  *Durum:* `mqtt.tls`, `tlsPort`, `plain` (konfigürasyon v22). `LocalCa`: kök (CA, 2049'a kadar) ve onunla imzalı
  sunucu sertifikası (yerel IP'ler ve `localhost`, 397 gün, aynı anahtarla adres değişince ya da 30 gün kala yeniden
  imzalanır; SKID/AKID, keyUsage, serverAuth: OpenSSL `-x509_strict` ve Python'un sıkı denetiminden geçer). Bağlam her
  bağlantıda istenir. MQTT ekranında TLS bölümü (kök parmak izi, paylaş/kopyala), panelde ayarlar ve kök indirme
  (`GET /_mqtt/ca.pem`), durumda TLS'li bağlantılar. MQTT yine yalnızca yerel ağda.
- [x] Ağ sürücüsünün HTTPS adresi (doğrudan erişim/tünel) için talimat ve uygulamada ayrı adres.
  *Durum:* Ağ sürücüsü ekranında "İnternetten (HTTPS)" adresi ve kopyalama; adres hesabı `publicUrl()` (sorun giderici
  ile ortak).
- Karar: internetten MQTT'ye izin verilsin mi (yalnızca TLS ile, cihaz başına parola ile) yoksa her zaman yerel ağ mı.
  *Karar (kullanıcı, 23 Ekim 2026):* **yalnızca yerel ağ.** Sunucu internetten gelen bağlantıyı kabul etmez (genel adres
  ve telefonla aynı IPv6 /64'ten değilse; Tailscale 100.64/10 yerel sayılır); ret dakikada en çok bir kez loglanır.

**17.6 Passkey (WebAuthn) ile giriş**
- [x] Kullanıcı hesaplarında parolasız giriş: kayıt ve doğrulama uçları, birden çok anahtar, anahtar listesi ve silme;
  panel girişinde de seçenek.
- [x] SDK'da (TS) yardımcılar; tarayıcı örneği.
  *Durum:* `auth.passkeys` (`rpId`, konfigürasyon v17), bağımlılıksız WebAuthn (`WebAuthn`, `PasskeyService`; CBOR,
  ES256/RS256, attestation "none", sayaç denetimi), `_passkeys` / `_panel_passkeys`, `/auth/passkeys/...` ve
  `/_admin/api/passkeys/...`, panelde giriş düğmesi ve Panel passkey'leri kartı, sihirbazda Güvenlik → Passkey (alan adı
  önerisi ve uyarı), TS SDK `registerPasskey` / `loginWithPasskey` / `passkeys` / `deletePasskey`. Passkey girişi ikinci
  adımı istemez; giriş seçenekleri e-posta almaz (hesap sızmaz). Testler: `WebAuthnTest`, `PasskeyHttpTest`. Bu makinede
  `tsc` olmadığı için TS tip denetimi koşmadı (Node ile çalıştırma testi geçti).
- Not: WebAuthn alan adı (RP ID) ister; HTTPS + gerçek ad (DuckDNS veya tünel) gerekli, yerel IP ile çalışmaz — sihirbaz
  bunu açıkça söylemeli.

**17.7 Oturum yönetimi ve varsayılan şifreleme**
- [x] Kullanıcının açık oturumları (cihaz, IP, son kullanım) ve tek tek/hepsini kapatma; yönetici de görebilir.
  *Durum:* `_sessions`'a `device`, `ip`, `last_used_at`; yenileme aynı oturumu döndürür (kimlik sabit), erişim token'ında
  `sid`. Kapatılan oturum iptal listesine girer (erişim token'ı ömrü kadar, `_ds_meta`'da kalıcı): token hemen düşer;
  "oturum var mı" denetimi yerine liste tutuldu ki canlı kopyada ve devralmada token'lar geçerli kalsın. Uçlar
  `/auth/sessions[/{id}]`, `/auth/users/{id}/sessions`; uygulamada Kullanıcılar → Oturumlar, panelde Kullanıcılar, TS SDK.
  Kendi parolasını değiştiren kullanıcının bu oturumu kalır, diğerleri kapanır. Test: `SessionsTest`.
- [x] Bulut yedeğinde şifrelemenin varsayılan açık olması (mevcut kurulumlar için uyarı ve tek dokunuşla geçiş).
  *Durum:* zaten zorunlu: her yükleme AES-256-GCM ile şifrelenir, `backup.remote.passphrase` en az 12 karakter (doğrulayıcı)
  ve şifresiz mod yok; mevcut kurulumlar için geçiş gerekmez. (Klasöre kopya şifresiz; ayrı bir konu.)
- [x] Cihaz başına MQTT kimliği (ortak parola yerine isteğe bağlı cihaz listesi; birini iptal etmek diğerlerini etkilemez).
  *Durum:* `mqtt.devices` (ad = kullanıcı adı, parola şifreli depoda); cihaz varken ortak giriş kapatılabilir; durumda
  bağlantının kimliği; uygulamada ve panelde Cihazlar. Test: `MqttTest`.

**17.8 Ev otomasyonu (IoT 2)**
- [x] Otomasyon eylemi "MQTT mesajı gönder" (konu ve içerik şablonu kayıt alanlarıyla); otomasyon tetikleyicisi olarak
  doğrudan MQTT konusu (kayda yazmadan).
- [x] Home Assistant MQTT keşfi: seçilen koleksiyon/alanlar için `homeassistant/sensor/...` yapılandırma mesajları.
- [x] Sahneler: adlı komut grupları (birden çok konu/içerik), uygulamadan, widget'tan ve API'den tek dokunuşla.
- [x] Sensör panosu: koleksiyondaki sayısal alanlar için zaman grafiği (uygulama ve panel), eşik uyarısı (sağlık
  uyarıları kanalına).
  *Durum:* `trigger.mqtt` ve `mqtt` eylemi (uygulama ve panel düzenleyicileri); `mqtt.scenes` + `POST /_mqtt/scenes/{ad}`
  + MQTT ekranı + "DroidServer sahneler" widget'ı; tek `sensors` listesi hem pano (`GET /_sensors`, uygulamada Sensör panosu,
  panelde Servisler) hem eşik uyarısı (`AlertKind.SENSOR`) hem Home Assistant keşfi (`mqtt.homeAssistant`, `binary_sensor`
  evet/hayır için; listeden çıkan sensörün keşfi silinir) için. Testler: `AutomationTest`, `MqttTest` (ev otomasyonu).
  Ek düzeltme: MQTT ekranındaki "Gönder" yayını ana iş parçacığında yapıyordu (Android soket yazımını engeller;
  mesaj sessizce gitmiyordu), arka plana alındı.
  Ekran görüntüsü testleri: `24-sensor-panosu`, `25-sahne-widget`, `26-sahne-widget-koyu`; cihaz testi f17m1-f17h4.
- Karar: tutulan (retained) mesaj desteği eklensin mi (Home Assistant için yararlı; bellek ve kalıcılık maliyeti var).
  *Karar (kullanıcı, 23 Ekim 2026):* **eklensin.** Durum: konu başına son mesaj, yeni aboneliğe RETAIN bayrağıyla, boş
  içerik siler; `mqtt-retained.json` (en çok 5 sn'de bir yazılır), en çok 1000 konu / 4 MB; `/_mqtt/publish` `retain`.

### Grup 3 — Geliştirici ve veri araçları

**17.9 SDK'lar ve GraphQL abonelikleri**
- [x] Dart/Flutter SDK (tipli, `fallbackUrls`, takımlar, canlı abonelik) ve Swift SDK (async/await); `_sdk/{lang}` ve
  golden testleri.
  *Durum:* `_sdk/dart` (`dart:io`, Dart 3; Flutter web hariç) ve `_sdk/swift` (Swift 5.9+, Apple ve Linux; Swift 6 kipinde
  uyarısız). Tipli kısım üreticide, her sunucu için aynı çalışma zamanı `resources/sdk/base.{dart,swift}`'te. Linux'ta
  `URLSession.bytes` olmadığı için Swift'in canlı aboneliği temsilciyle (`URLSessionDataDelegate`). Altın dosyalar
  `core/src/test/sdk/`; `SdkClientTest` Kotlin senaryosunun aynısını Dart (`dart analyze --fatal-infos` + `dart run`) ve
  Swift (`swiftc -swift-version 6 -warnings-as-errors`) ile gerçek sunucuya karşı koşar (araç yoksa atlanır). Uygulamada
  API gezgini ve panelde API sekmesi dört dili de verir.
- [x] GraphQL abonelikleri (WebSocket üzerinden, `graphql-transport-ws` protokolü), REST'le aynı kurallar.
  *Durum:* `/graphql/ws` (canlı abonelik açıkken); şemada `Subscription { <koleksiyon>(id, events): <Tip>Event! }`;
  kimlik `connection_init` payload'ında (tarayıcı başlık gönderemez); her olayda görüntüleme kuralı (SSE ile aynı), silmede
  yalnızca kimlik; bağlantı başına en çok 20 abonelik; aynı soketten sorgu/mutasyon da (tek `next` + `complete`).
  HTTP'deki abonelik isteği WebSocket'e yönlendiren hatayla döner. Test: `GraphQLTest` (abonelikler).

**17.10 Panelde salt okunur SQL konsolu ve örnek veri**
- [x] Yalnızca yönetici; yalnızca `SELECT` (ayrıştırıcıyla denetim + salt okunur bağlantı/işlem), sonuç sınırı ve
  zaman aşımı, şifreli alanlar maskeli, sorgu denetim kaydına.
- [x] Koleksiyona örnek veri üretme (alan tiplerine ve doğrulama kurallarına uyan; ilişkileri gözeten).
  *Durum:* `POST /_sql` (`SqlConsole.check`: tek ifade, `select/with/values`, yazma anahtar sözcükleri ve `_ds_meta`,
  parola özetleri, `pg_read_file` gibi tehlikeli adlar yasak) + `SqlDriver.readOnly` (SQLite `query_only`, Android salt
  okunur açılış ve `CancellationSignal`, PostgreSQL `READ ONLY` + `statement_timeout`); 1000 satır, 5 sn; panelde SQL
  sekmesi. `POST /_sample/{c}` (`SampleData`): tek işlem, olay yok; benzersiz alanlar mevcut kayıt sayısından devam eder.
  Test: `DevToolsTest` (ayrıştırıcı atlansa da yazma reddedilir, iki lehçede).

**17.11 Veri araçları**
- [x] Dosya alanlarının içe aktarımı: zip içinde CSV/JSON + dosyalar (dışa aktarma da aynı biçimde).
- [x] Panelde toplu düzenleme (seçili kayıtlarda alan değiştirme) ve toplu silme; `batch` ucu üzerinden.
- [x] Kayıt geçmişinde alan bazında geri alma (tüm sürüm yerine tek alan).
- [x] Koleksiyon için CSV şablonu indirme (başlıklar, örnek satır, seçenek listeleri).
  *Durum:* `format=zip` (`data.json` + `files/<id>/<ad>`; içe aktarmada `data.csv` de); yükleme denetimi ortak
  (`FileStore.accept`); zip akışla okunur, bellekte toplanmaz (512 MB, sıkıştırılmış ve açılmış; tanınmayan öğeler de
  sayılır). Geri alınan aktarmada taşınan dosyalar silinir; güncellenen kaydın eski dosyaları ancak işlem kalıcı olunca
  (`RecordService.update(removedFiles)` — önceden iç işlem bitince siliniyordu, deneme modunda dosya kaybı olurdu).
  Toplu işlem dosya alanı olmayan koleksiyonda `/batch` (dosya alanlıyı batch kabul etmediği için tek tek).
  `revert?fields=a,b`; panelde Geçmiş → Tek alan…. Şablon `GET /collections/{c}/import/template`; ipuçları başlıkta
  parantez içinde, içe aktarma eşlemesi parantezi yok sayar. CLI `.zip` içe/dışa aktarır. Android'deki İçe / dışa
  aktarma ekranına zip eklenmedi (panel ve CLI'de). Testler: `DataTransferTest` (zip, şablon), `HistoryTrashTest`.

### Grup 4 — İletişim kanalları ve yaygınlaştırma

**17.12 Telegram ile yönetim**
- [x] Mevcut uyarı botuna komutlar: `/durum`, `/yedek`, `/loglar`, `/baslat`, `/durdur`; yalnızca kayıtlı sohbet
  kimliğinden, yıkıcı komutlarda onay.
  *Durum:* `TelegramBot` (core) uzun yoklamayla; `alerts.telegram.adminChatId` (sayı olmalı; sihirbazda bulma düğmesi).
  Başka sohbet yanıtsız, 2 dakikadan eski komut yok sayılır; `/durdur` satır içi onay düğmesiyle (belirteçli, 2 dk).
  `/durdur` sunucuyu durdurur, servis kilitleri bırakıp dinlemeye devam eder; telefondan Durdur her şeyi kapatır.
  Test: `TelegramBotTest` (sahte Telegram sunucusu).
- Karar: komutlar için ayrı bir "yönetici sohbeti" mi, yoksa uyarı sohbeti mi.
  *Karar (kullanıcı, 23 Ekim 2026):* **ayrı yönetici sohbeti** (aynı bot; komutlar yalnızca o sohbetten). `/durdur`'dan
  sonra servis yalnızca Telegram'ı dinlemek için ön planda kalır, `/baslat` çalışır.

**17.13 E-posta şablonları ve toplu bildirim**
- [x] Hesap e-postaları (doğrulama, parola sıfırlama, giriş kodu) için şablon düzenleyici (konu, metin, HTML; önizleme;
  dil başına).
- [x] Kullanıcılara toplu e-posta / web push: alıcı süzgeci (rol, takım, koşul), hız sınırı, iptal edilebilir iş
  kuyruğu görevi, abonelikten çıkma bağlantısı.
  *Durum:* `email.templates` (`verify`/`reset`/`login`, `lang`; dil `Accept-Language`'dan), yer tutucular `{app}`,
  `{email}`, `{code}`, `{link}`; sihirbazda düzenleyici ve önizleme. `POST /_broadcast` + `Broadcaster`: `_jobs`'ta
  `_broadcast` işi (kuyruk artık kullanıcılar ve e-posta/push açıkken de var), kendi çalıştırıcısı, ilerleme işin
  sonucunda (yeniden başlayınca sürer), saniyede bir iptal denetimi, art arda 10 hatada durur. `_unsubscribed` tablosu;
  `/_auth/unsubscribe` imzalı (HMAC) bağlantı, GET onay sayfası, POST çıkarır. Script iş türü adı artık harf/rakamla
  başlamalı (`_broadcast` ile çakışmasın). Panelde Kullanıcılar → Toplu bildirim. Testler: `EmailTemplatesTest`,
  `BroadcastTest`.

**17.14 Yaygınlaştırma**
- [x] İlk açılışta kısa rehber (3-4 ekran) ve örnek proje (şablonlardan biriyle hazır kurulum).
- [x] Uygulama içi yardım sayfaları (README bölümlerinden üretilen, çevrimdışı).
- [x] F-Droid için tekrarlanabilir derleme ve meta veri; Play Store için gizlilik politikası, izin gerekçeleri
  (SMS ve konum Play politikasına takılabilir — ayrı yapı türü gerekebilir).
  *Durum:* `OnboardingScreen` (3 sayfa + başlangıç: şablon veya boş sihirbaz; `Settings.onboardingDone`). README'ler
  derlemede `assets/help/`'e kopyalanır, `HelpDocs` bölümlere ayırır (geliştirici bölümleri hariç), `HelpScreen` arama ve
  küçük Markdown görüntüleyici. `fastlane/metadata/android/`, `vcsInfo` ve `dependenciesInfo` kapalı (iki temiz derleme
  aynı SHA-256), `PRIVACY.md`/`PRIVACY.en.md`, `docs/fdroid/`. Lisans GPL-3.0-or-later (`LICENSE`; kullanıcı kararı, 23 Ekim 2026).
  Açık konular (`docs/fdroid/README.md`): çalışırken indirilen bileşen ikilileri ve uygulama içi güncelleyici F-Droid
  politikasına takılabilir.
  Ekran görüntüsü testleri: `27-rehber`, `28-rehber-baslangic`, `29-yardim`, `30-yardim-bolum`.
- Karar: Play Store'a SMS izni olmayan ayrı bir sürüm mü çıkılacak.
  *Karar (kullanıcı, 23 Ekim 2026):* **şimdilik yalnız F-Droid.** Play, targetSdk 28 ve paket kurma izni yüzünden şu an
  kabul etmez; ayrı sürüm targetSdk yükseltilene kadar ertelendi.
  *Güncelleme (24 Ekim 2026):* Play sürümü Faz 19'da planlandı (ayrı yapı türü, güncel targetSdk, bileşenler Play
  Feature Delivery ile; SMS için karar orada).
  *Güncelleme (25 Ekim 2026):* F-Droid bırakıldı; dağıtım GitHub ve Play (bkz. Faz 19).

### Kabul (her grup)
- `:core:test`, `:app:testDebugUnitTest`, `:app:lintDebug` temiz (yalnızca bilinen uyarılar).
- Yeni her uç OpenAPI'de, gerekiyorsa SDK'da (golden güncel); yeni her ekran için ekran görüntüsü testi.
- README (TR/EN) bölümü, konfigürasyon tablosu satırı, yol haritası maddesi; cihaz testi adımları ve güncel paket.

## Faz 18 — Çevrimdışı ve ölçek, konum/takvim/medya, kodsuz sayfalar, paketler, yerel YZ, ödemeler

Kullanıcı seçimi: sekiz başlığın hepsi; ödemelerde Stripe ve iyzico'ya ek olarak Paddle. Faz 17 bittikten sonra
başlar (panel eşitleme ve güvenli bağlantılar bunların temelidir). Dört grup, her grup ayrı PR; her alt fazda README
(TR/EN), çeviriler ve cihaz testi adımları, grup sonunda cihaz testi paketi.

### Grup 1 — Çevrimdışı istemciler ve kopyalarla ölçek

**18.1 Çevrimdışı istemci eşitleme**
- [x] Sunucu: koleksiyon başına değişiklik akışı (`/sync/{koleksiyon}?since=<imleç>`), kuralları ve alan gizliliğini
  uygulayarak; silinenler için iz (tombstone) ve saklama süresi.
- [x] SDK'lar (TS, Kotlin, Dart): yerel depo (IndexedDB / SQLite), bekleyen yazma kuyruğu, bağlanınca gönderme ve çekme,
  canlı abonelikle anında güncelleme.
- [x] Çakışma çözümü: alan bazında "son yazan kazanır" (kayıt sürümü + alan zamanları) varsayılan; koleksiyon başına
  "elle çöz" seçeneğinde çakışma kaydı ve SDK geri çağrısı.
  *Durum:* `collections[].sync` (`lww`/`manual`, `keepDays`), konfigürasyon v18. `SyncLog`: tetikleyicilerle `_sync`
  (kayıt sürümü, genel sıra, silme izi) ve `_sync_fields` (alan başına sürüm ve zaman); eski Android SQLite'ında da çalışır
  (JSON fonksiyonu, UPSERT ve pencere fonksiyonu yok), PostgreSQL'de sıra işlem kilidiyle (numara sırası = tamamlanma
  sırası). Temizlik son numaralı izi silmez (SQLite'ta numara geri gitmesin; testte yakalandı). `epoch` değişince veya
  imleç silinen izlerden eskiyse `reset`. `SyncService`: çekmede liste kuralı (görünmeyen kayıt `delete`), göndermede
  yazmalar normal yoldan (kural, kanca, olay), istemci saati `now` ile düzeltilir. SDK'larda `koleksiyon.offline(depo)`:
  takılabilir depo (bellek, dosya, tarayıcıda IndexedDB), kayıt başına birleşen kuyruk, negatif geçici kimlik,
  `onConflict`/`onRejected`, `live()`. Çakışma kaydı istemciye döner (sunucuda ayrı tablo tutulmadı). Uygulamada ve
  panelde koleksiyon ayarı. Testler: `SyncTest` (iki lehçe), `SdkClientTest` (dört dil).

- Karar: dosya alanları çevrimdışında nasıl ele alınsın (yalnızca adres mi, isteğe bağlı önbellek mi).
  *Karar (kullanıcı, 23 Ekim 2026):* **yalnızca adres**; çevrimdışıyken dosya yüklenmez. Yerel depo SDK'da takılıp
  çıkarılabilir bir arayüz (hazır: tarayıcıda IndexedDB, diğerlerinde JSON dosyası; bağımlılık yok). Eşitleme dört
  SDK'ya birden (TS, Kotlin, Dart, Swift).

**18.2 Kopyalarla ölçek**
- [x] Kopyaya gelen yazma ana sunucuya iletilir (istemcinin kimliğiyle; 503 yerine), yanıt istemciye döner; bağlantı
  koparsa açık hata.
- [x] Birden çok kopya; ana sunucuda kopya tablosu (gecikme, son temas, sürüm), panelde ve uygulamada.
- [x] Okumaların kopyalara dağıtılması: SDK'da okuma adresleri listesi ve "kendi yazdığını oku" garantisi (yazmadan sonra
  kısa süre ana sunucudan oku).
  *Durum:* `WriteForwarding` eklentisi: iletilen uçlar uç tanımlarından (uzman modu yollarıyla) türetilir; istemcinin
  yetki başlığı, kopyanın kimliği (`X-DroidServer-Replica`, ana sunucunun API anahtarı) ve istemci adresi gider; ana sunucu
  adrese yalnızca bu anahtarla güvenir ("yerel" işareti iletilmez). Ulaşılamazsa 502. `/_replication/replicas` ve
  `ReplicaRegistry.report` (uygulanan sıra, şema sürümü), panelde Canlı kopya kartında tablo, uygulamada Durum → Kopyalar.
  SDK'larda `readUrls` + `readYourWritesMs`. Testler: `ReplicationTest` (iletim, tablo), `WriteForwardingTest`,
  `SdkClientTest` (dört dilde okuma adresleri).

- Karar: kopya iletilen yazmalarda kendi kural denetimini mi yapsın, yalnızca ana sunucu mu (öneri: yalnızca ana).
  *Karar (kullanıcı, 23 Ekim 2026):* **yalnızca ana sunucu.**

### Grup 2 — Konum, takvim ve medya

**18.3 Konum**
- [x] `geo` alan tipi (enlem/boylam, isteğe bağlı doğruluk), filtre `near=lat,lng,km` ve sınırlayıcı kutu, mesafeye göre
  sıralama; SQLite ve PostgreSQL'de aynı sonuç (PostGIS gerekmeden, kutu ön süzgeci + mesafe).
- [x] Panelde ve uygulamada harita görünümü (OpenStreetMap karoları; çevrimdışı karo yok), kayıt ekranında konum seçme;
  telefonun konumuyla doldurma (mevcut telefon özellikleri).
  *Durum:* `FieldType.GEO`; API'de `{lat, lng, accuracy?}`, veritabanında `enlem,boylam[,doğruluk]` metni (`GeoPoint`).
  `alan[near]=enlem,boylam,km` (en çok 1000 km; sıralama yoksa yakından uzağa) ve `alan[box]=g,b,k,d`. SQL'de enlem/boylam
  metinden çıkarılır (SQLite `CAST`, PostgreSQL `split_part`); eski Android SQLite'ında trigonometri olmadığından uzaklık
  eşdikdörtgen yaklaşımla, kosinüs Taylor serisiyle; kural koşulları (canlı abonelik) aynı formülle. 180. boylam iki
  aralığa bölünür. Benzersiz/indeks, sıralama ve `eq` yok. CSV, yedek, kopya, tip dönüştürme (metin ↔ konum), örnek veri,
  form, otomasyon, OpenAPI, dört SDK'da `GeoPoint`. Panelde kütüphanesiz karo haritası (Kayıtlar → Harita, kayıt
  düzenlemede haritadan / telefondan / tarayıcıdan konum; CSP'ye tile.openstreetmap.org), uygulamada Sunucu → Harita
  (Compose, karolar önbellekte, tanıtıcı User-Agent). Uygulamada kayıt düzenleme ekranı olmadığından konum seçme panelde.
  Testler: `GeoTest` (iki lehçe), `SdkClientTest` (dört dil), ekran görüntüsü 31-harita.

**18.4 Takvim**
- [x] Tarih aralığı alanı ve "çakışma olmasın" kuralı (aynı kaynak için üst üste binen rezervasyon reddedilir).
- [x] iCal akışı (`.ics`, koleksiyon/görünüm başına, isteğe bağlı gizli adres) ve CalDAV/CardDAV sunucusu (WebDAV
  altyapısı üzerinde) ile telefon ve bilgisayar takvimleriyle iki yönlü eşitleme.
  *Durum:* tarih aralığı ayrı alan tipi yerine koleksiyonun `calendar` eşlemesiyle (başlangıç ve bitiş iki tarih-saat
  alanı; filtrelenebilir, sıralanabilir kalır). `noOverlap` + `resource`: RecordService yazmayla aynı işlemde denetler
  (409; PostgreSQL'de koleksiyon kilidi), bitiş < başlangıç 400. `GET /calendar/{c}.ics` (liste kuralı veya
  `?token=feedToken`; görünüm başına akış yapılmadı). `CalDav`: ağ sürücüsünün adresi ve kimliğiyle `/dav/principal/`,
  `/dav/calendars/<c>/`, `/dav/contacts/<c>/`; PROPFIND (istenen özellikler, 404 propstat), REPORT (multiget, query;
  süzgeçsiz), GET, PUT (If-Match / If-None-Match, ETag içerik özeti, PUT yanıtında ETag yok), DELETE, `.well-known`.
  İstemcinin kaynak adı ve UID'si `_ds_dav` tablosunda. Yazmalar yönetici olarak normal yoldan. `ICal` (katlama, kaçış,
  TZID, tüm gün, DURATION), `CalendarMapping` (VEVENT, vCard 3.0). Uygulamada ve panelde koleksiyon ayarı.
  Testler: `CalendarTest` (iki lehçe: çakışma, abonelik, CalDAV/CardDAV oturumu, biçim, doğrulama).
- Karar: CalDAV yazma desteği ilk sürümde olsun mu (yalnızca okuma çok daha basit).
  *Karar (kullanıcı, 23 Ekim 2026):* **okuma + yazma.** CalDAV (VEVENT) ve CardDAV (vCard) iki yönlü; temel alanlar
  (başlık, başlangıç/bitiş, açıklama, yer; ad, e-posta, telefon) koleksiyon alanlarına eşlenir, eşlenmeyen özellikler
  saklanmaz.

**18.5 Medya**
- [x] Video ve ses için `Range` istekleriyle akış (ileri sarma), içerik türü ve önbellek başlıkları.
- [x] Görsellerde WebP (ve destekleniyorsa AVIF) dönüşümü, boyut ön ayarları, EXIF konum bilgisini silme seçeneği
  (varsayılan açık).
- [x] YZ ile otomatik etiket ve görseldeki metni çıkarma (OCR) — buluttaki sağlayıcı veya 18.7'deki yerel model;
  sonuç seçilen alanlara yazılır ve anlamsal aramaya girer.
  *Durum:* Ktor `PartialContent` (206, Content-Range); dosya indirmede `Cache-Control: private, max-age=31536000,
  immutable` (adlar değişmez; RequestGuard'ın `no-store`'u dosya yoluna verilmez). Alan ayarları `convert`
  (webp/jpeg), `maxDimension`, `keepLocation`, `ai {tags, text}`; konfigürasyon v19. `Media.process` yüklemede:
  dönüşüm/küçültme telefonda (`ImageResizer.convert`, EXIF yönü uygulanır, meta veri yazılmaz), değilse `ExifGps`
  dosya boyutunu değiştirmeden GPS IFD'sini ve konumlu XMP'yi siler (JPEG, PNG eXIf/iTXt + CRC, WebP). "Boyut ön ayarı"
  mevcut küçük resim boyutları + yeni `maxDimension` olarak yorumlandı. OCR/etiket: `AiMessage.images` (OpenAI uyumlu
  `image_url`, Gemini `inlineData`, Claude base64 görsel bloğu), `ImageInsight` (JSON yanıt, çoklu seçimde yalnız
  seçenekler), kayıt yazıldıktan sonra arka planda, sonuç yönetici olarak normal güncellemeyle (anlamsal dizin dahil).
  Testler: `MediaTest` (JPEG/PNG/WebP konum silme, dönüşüm, Range, önbellek, YZ, doğrulama).
- Karar (kullanıcı, 23 Ekim 2026): etiket ve OCR şimdilik görsel destekleyen bulut/LAN sağlayıcılarıyla (OpenAI,
  Anthropic, Gemini, Ollama'da görsel model); 18.7'deki yerel model aynı arayüze takılır. F-Droid yüzünden ML Kit yok.
  Android AVIF kodlayamadığı için dönüşüm yalnızca WebP. Harita kendi küçük karo görüntüleyicimizle (kütüphane yok).

### Grup 3 — Kodsuz sayfalar ve paketler

**18.6 Sayfa ve pano yapıcı**
- [x] Koleksiyon/görünümden herkese açık veya giriş gerektiren liste ve detay sayfaları (formların okuma tarafı): alan
  seçimi, sıralama, arama, sayfalama, tema; kurallar aynen uygulanır.
- [x] Pano: sürükle-bırak kutular (sayı, grafik, tablo, harita), görünümlerden beslenir; uygulamada ve panelde,
  isteğe bağlı paylaşılabilir salt okunur adres.
  *Durum:* `pages` (`PagePages.kt`): koleksiyondan (görünüm yerine sabit süzgeç + sıralama) sunucuda üretilen liste ve
  detay, kart/tablo düzeni, tema rengi, arama ve listedeki alanlara göre sıralama; liste/görüntüleme kuralı ve alan
  gizliliği; giriş gerektiğinde `/pages/_login` (2FA dahil) ve çerezli oturum (yalnızca `/pages`, HttpOnly, Lax;
  token sessizce yenilenir), açık yönlendirme yok; dosyalar sayfa yolundan aynı kuralla (dosya gönderme
  `sendRecordFile` olarak ortaklaştı). `dashboards` (`DashboardService`): kutular görünümleri yönetici olarak çalıştırır
  (sayı ve grafik raporlu görünümden), kutu hatası panoyu düşürmez. Panelde Sayfalar ve panolar sekmesi (HTML5
  sürükle-bırak, SVG grafik, `geoMap`), uygulamada Sunucu → Sayfalar / Panolar (Compose; sıralama yukarı/aşağı).
  Paylaşım `/dashboards/<ad>?token=` betiksiz (SVG grafik, konumlandırılmış karo görselleri). Testler: `PagesTest`,
  ekran görüntüsü 32-pano, 33-sayfalar.
- Karar: sayfalar sunucu tarafında mı üretilsin (SEO, JS'siz) yoksa statik sayfa + API mi (öneri: sunucu tarafı).
  *Karar (kullanıcı, 23 Ekim 2026):* **sunucu tarafı** (JS'siz liste/detay; pano grafik ve harita için küçük bir betikle).

**18.7 Telefonda yerel YZ**
- [x] Sağlayıcı olarak "yerel": telefonun yerleşik modeli (destekleyen cihazlarda) veya indirilen küçük model; özetleme,
  sınıflandırma, otomasyonlarda YZ adımı.
- [x] Yerel gömme (embedding) modeliyle anlamsal arama — veri telefondan çıkmaz.
- [x] Model indirme ekranı (boyut, depolama, pil uyarısı), sağlık uyarılarına bellek/ısı denetimi.
  *Durum:* llama.cpp alt modülü (`app/src/main/cpp/llama.cpp`, b11843) ve küçük JNI sarmalayıcısı
  (`droidserver_llama.cpp`: yükleme, sohbet şablonu + ChatML'e geri düşüş, örnekleme, gömme; metinler UTF-8 bayt) CMake
  ile kaynaktan; yalnızca CPU, OpenMP ve KleidiAI kapalı (derlemede ağdan indirme yok), `GGML_NATIVE` kapalı (her arm64
  telefonda çalışır), `-ffile-prefix-map` ile tekrarlanabilir. Yalnızca arm64-v8a ve x86_64 derlenir (CMake
  abiFilters; diğer kitaplıklar tüm ABI'lerde kalır, 32 bit telefona kurulur). Sarmalayıcı masaüstünde de derlenip
  küçük modellerle denendi (üretim, emoji, gömme benzerliği). Core'da `AiProvider.LOCAL`, `EmbeddingProvider.LOCAL`,
  `LocalAi` arayüzü (uygulama sağlar, yoksa 503). Uygulamada `LocalModels`: SHA-256'sı sabit model kataloğu, Range ile
  sürdürülen indirme, yer/bellek/ısı (THERMAL_STATUS_SEVERE) denetimi, reddedilince `AlertKind.LOCAL_AI` sağlık uyarısı,
  5 dk boşta kalınca belleği boşaltma; Yapay zekâ → Yerel modeller ekranı (mobil veri ve pil uyarısı). Otomasyonlarda
  `ai` eylemi (her sağlayıcıyla; seçim alanında yalnız seçenekler) uygulamada ve panelde. "Telefonun yerleşik modeli"
  F-Droid kuralı yüzünden yok. Testler: `LocalAiTest`.
- Karar: hangi çalışma zamanı (cihazın yerleşik modeli mi, llama.cpp/ONNX ile indirilen model mi); APK boyutuna etkisi.
  *Karar (kullanıcı, 23 Ekim 2026):* **llama.cpp, kaynaktan** (NDK ile projede derlenir; F-Droid hazır ikili ve Play
  hizmetlerini kabul etmediği için Gemini Nano/AICore ve ONNX/MediaPipe AAR'ları elendi). Modeller (GGUF) uygulama içinden indirilir.

**18.8 Eklenti ve şablon paketleri**
- [x] Paket biçimi: koleksiyonlar, kurallar, görünümler, otomasyonlar, formlar, sayfalar, script'ler, örnek veri;
  manifest (ad, sürüm, gereken özellikler) ve imza.
- [x] İçe aktarmadan önce özet ve çakışma planı (şema planı gibi), sürüm güncellemesi, kaldırma.
- [x] Paket kaynağı: dosya, adres veya Git deposu; imzasız paket uyarısı, imzalı paketlerde yayımcı adı.
  *Durum:* zip (kökte veya tek üst klasörde): `package.json` (ad, sürüm, başlık, yayımcı, `minConfigVersion`),
  `config.json` (ServerConfig'in koleksiyon/görünüm/otomasyon/form/sayfa/pano alanları), `scripts/<ad>.js`,
  `sample/<koleksiyon>.json`, `signature.json`. İmza ECDSA P-256 / SHA-256 (Android 8'de Ed25519 yok) ile ada göre
  sıralı dosya özet listesi; değiştirilmiş paket kurulmaz. "Gereken özellikler" ayrı alan yerine planda: script
  getiren paket script'leri, kullanıcıya bağlı koleksiyon hesapları açar. `Packages.plan`: ekle/güncelle/kaldır,
  başka paketin veya elle eklenmiş tanımla çakışma, doğrulama, eski sürüm ve yayımcı anahtarı uyarısı. Kurulu paket
  `server.json`'da `packages` (getirdikleriyle). Kurulum `AdminHost.installPackage` (script'ler yazılır, konfigürasyon
  kaydedilir, deploy; örnek veri `packages/pending/` üzerinden deploy'dan sonra, `SampleSeed` şablonlarla ortak).
  Uçlar `/_packages` (liste, plan: zip / `{url}` / `{git}` → 10 dk'lık anahtar, kur, kaldır). Uygulamada Sunucu →
  Paketler, panelde Konfigürasyon → Paketler, CLI'de `package key|build|plan|install|list|remove` (Node'un yerleşik
  crypto ve zlib'iyle). Kaldırmada koleksiyon tabloları ve veriler kalır. Testler: `PackagesTest` (CLI ile imzalama dahil).
  Plan ve liste uçları kurulumla aynı konfigürasyondan, diskteki dosyadan okur (`AdminHost.planPackage`, `configText`;
  26 Ekim 2026'ya dek çalışan konfigürasyondan: son deploy başarısızsa kurulu paket listede yoktu, planda "zaten var"
  çakışmasıyla engelli görünüyordu).
  Kullanılmayan tabloların silinmesi (1 Kasım 2026): sihirbazın Özet adımında "Kullanılmayan tablolar" kartı, kaldırılmış
  koleksiyonlardan kalan tablolar kayıt sayısıyla, her biri onaylı "Sil" ile (`ServerEngine.unusedTables` /
  `dropUnusedTables`, `SchemaMigrator`). Tabloyla birlikte geçmiş, çöp kutusu, tam metin dizini, alan tipleri ve dosyalar
  silinir. Sistem tabloları (`_` ile başlar), çalışan sunucunun ve taslağın kullandıkları silinemez. Android'in
  `android_metadata` tablosu da artık "kullanılmıyor" sayılmaz. Cihazda (Xiaomi): blog'un comments'i kaldırılıp silindi.

### Grup 4 — Ödemeler

**18.9 Ödemeler**
- [x] Sağlayıcılar: Stripe, iyzico ve Paddle (sağlayıcı kullanıcı seçer; birden çok açılabilir). Anahtarlar şifreli depoda.
- [x] Ödeme bağlantısı / ödeme sayfası oluşturma (tutar, para birimi, açıklama, kayda bağlama); script ve otomasyonlardan.
- [x] Sağlayıcı webhook'ları imza doğrulamalı; ödeme durumu (bekliyor, ödendi, iade, iptal) kayda yazılır, otomasyon
  tetiklenir; tekrarlanan olay bir kez işlenir.
- [x] Abonelikler (Stripe ve Paddle'ın abonelik ürünleri): kullanıcıya rol/kota bağlama (ödeyen kullanıcı rolü).
- [x] Sipariş ve rezervasyon şablonları; fatura/makbuz PDF'i (sağlayıcının faturası varsa o, yoksa basit makbuz).
- Not: kart verisi hiçbir zaman sunucudan geçmez (sağlayıcının barındırılan sayfası). Paddle "satıcı kaydı" (merchant of
  record) olduğu için vergi/fatura onda; iyzico Türkiye için, Stripe uluslararası.
- Karar: webhook'lar telefona internetten ulaşmalı — doğrudan erişim veya tünel şart; sihirbaz bunu denetlemeli.
- Durum: `payments` (konfigürasyon v21); `_payments`, `_subscriptions`, `_payment_events` tabloları. Bağlantı
  `POST /api/_payments`, `ctx.payments.create` ve otomasyonda `payment` eylemi (`{ilişki.alan}` ve hesaplı tutar);
  bildirimler `/payments/hook/<sağlayıcı>` (Stripe ve Paddle HMAC imzası ve 5 dk zaman sınırı; iyzico'da sonuç her
  zaman API'den sorulur, V3 imzası varsa doğrulanır). Durum sayfası `/payments/<token>` (bildirim gecikirse sorar),
  makbuz sağlayıcıdan ya da yerleşik PDF'ten (Türkçe harfler, gömülü yazı tipi yok). Paddle'ın ödeme sayfası
  sunucuda Paddle.js ile (`/payments/paddle`). Abonelikte rol ve plan kotası; Mağaza ve Randevu şablonları ödemeli
  (siparişte bağlantı onaydan sonra, tutar istemciden geldiği için). Konfigürasyon denetimi yerel erişimi ve hızlı
  tüneli reddeder; ekranda adres denetimi. Sağlayıcıların gerçek ortamında (sandbox) deneme cihaz testi adımlarında;
  iyzico iadeleri kendiliğinden gelmez.
- [x] Tamamlama: tam iade (yönetici API'si, uygulama ve panel; Stripe `refunds`, iyzico `v2/payment/refund`, Paddle
  `adjustments` onay bekleyebilir), iyzico panelinden yapılan iadeler altı saatte bir raporlama servisinden, kullanıcının
  aboneliğini dönem sonunda bitirmesi (Stripe `cancel_at_period_end`, Paddle `next_billing_period`; `canceling`),
  Paddle'ın süreli yönetim adresleri saklanmaz. Ödeme testleri SQLite ve PostgreSQL'de. Stripe müşteri portalı yerine
  API'yle iptal: portal her ortamda panelden ayrıca kurulmalı, iptal ise iki sağlayıcıda ayarsız çalışır.

### Kabul (her grup)
- `:core:test`, `:app:testDebugUnitTest`, `:app:lintDebug` temiz; yeni uçlar OpenAPI ve SDK'da (golden güncel); yeni
  ekranlar için ekran görüntüsü testi; SQLite ve PostgreSQL'de aynı davranış (konum ve eşitleme için parametreli test).
- Ödemelerde sağlayıcıların test/sandbox ortamına karşı sahte webhook testleri (gerçek ödeme yok).
- README (TR/EN) bölümü, konfigürasyon tablosu satırı, yol haritası maddesi; cihaz testi adımları ve güncel paket.

## Faz 19 — Play Store sürümü

Amaç: uygulamayı özelliklerden vazgeçmeden Google Play'de yayınlamak. GitHub sürümü olduğu gibi kalır (targetSdk 28,
her şey açık); Play için ayrı bir **yapı türü** (product flavor). Kod tek; fark derleme seçenekleri, birkaç izin,
SMS'in nasıl gittiği ve bileşenlerin nasıl geldiği.

**Kararlar (kullanıcı, 25 Ekim 2026)**
- **F-Droid bırakıldı;** dağıtım GitHub ve Play. (`docs/fdroid/` kayıt için duruyor.)
- **Kimlik ve imza:** Play'de de `com.plyg.droidserver`; GitHub sürümünü imzalayan anahtar Play App Signing'e yüklenir
  ("kendi anahtarını kullan"). İki kanal aynı imzayı taşır, kanal değiştiren kullanıcının verisi kalır. Sürüm kodları
  iki kanalda aynı şemayla (`1.2.3 → 1020399`) ve tek kaynaktan.
- **Bileşenler:** ilk Play sürümünde hepsi (PostgreSQL, Redis, cloudflared, Node.js, Python, OpenJDK).
- **SMS:** Play'de `SEND_SMS` **asla** yok (aşağıda 19.5). İstisna başvurusu yapılmaz; izin olmadığı için izin beyan
  formu da gerekmez.
- **Ön plan servisi:** `specialUse` kalır (alt tür: yerel ağ sunucusu). `remoteMessaging` / `dataSync` kullanılmaz:
  ilki mesajlaşma uygulamaları için tanımlı (yanlış beyan ret ve hesap uyarısı riski), ikincisinin Android 15'te günlük
  6 saat sınırı var.
- **Beyanlar dürüst:** uygulama "sunucu" olarak tanıtılır; SIM ile gönderimde SMS'i kullanıcının kendi SMS uygulamasından
  gönderdiği mağaza açıklaması, gizlilik politikası ve veri güvenliği formunda açıkça yazılır.
- **Ekran kapalıyken konum:** Play sürümünde `ctx.device.location` yalnızca uygulama açıkken çalışır (arka plan konumu
  izni istenmez); kabul edildi.

**Play kuralları (resmî sayfalardan, 25 Ekim 2026)**
- 31 Ağustos 2026'dan beri yeni uygulamalar ve güncellemeler **API 36**'yı hedeflemeli (Play Console'dan 1 Kasım 2026'ya
  kadar uzatma istenebilir).
- Varsayılan SMS uygulaması olmayanlara `SEND_SMS` yalnızca istisnalarla (ör. "Device automation"); Play sürümü bu
  izni kullanmadığı için gerekmiyor.
- Kişisel geliştirici hesaplarında üretimden önce en az 12 test kullanıcısıyla 14 gün kapalı test (şirket hesabında
  yok); başvurmadan önce güncel hali denetlenmeli.

**Play'in bugünkü APK'yı reddedeceği yerler ve çözümler**

| Engel | Play kuralı | Play sürümünde çözüm |
|---|---|---|
| targetSdk 28 | API 36 zorunlu | `play` türünde targetSdk 36 |
| İndirilen ikililer (bileşenler, çalışma ortamları) | API 29+ uygulama klasöründen çalıştırmayı engeller (W^X); Play dışından çalıştırılabilir kod indirmek yasak | Yerel kitaplık (`lib*.so`) olarak Play Feature Delivery modülleri |
| Uygulama içi güncelleyici, `REQUEST_INSTALL_PACKAGES` | Play dışından güncelleme yasak | `play` türünde yok |
| `SEND_SMS` | Kısıtlı izin | Yok; SMS sağlayıcısı ve SIM + kullanıcı onayı (19.5) |
| Arka planda konum | Arka plan konumu izni çok sıkı | Yalnızca uygulama açıkken |
| Ön plan servisi, pil muafiyeti | Tür beyanı ve gerekçe | `specialUse` beyanı; muafiyet izni yerine ayarlar ekranına yönlendirme |
| Kendi uygulamalarınızdaki npm/pip yerel eklentileri (`.node`, `.so`) | İndirilmiş çalıştırılabilir kod | `play` türünde bu dosyaları içeren uygulama çalıştırılmaz (açıklamalı hata) |

Sorun olmayanlar: JavaScript script'leri, paketler ve şablonlar (yorumlanan kod), yerel YZ (llama.cpp APK'da derleniyor,
modeller veri), ödemeler (Play'in ödeme kuralı uygulamanın kendi dijital satışları için).

### Grup 1 — İki yapı türü ve API 36

**19.1 Yapı türleri**
- [x] `full` (bugünkü, targetSdk 28, GitHub) ve `play` türleri; `BuildConfig` bayrakları (güncelleyici, doğrudan SIM,
  bileşen kaynağı, yerel eklenti engeli). Kaynak tek; türe özel manifest yalnızca izinler ve servis türü için.
- [x] `play` manifestinde `SEND_SMS` ve `REQUEST_INSTALL_PACKAGES` açıkça kaldırılır (`tools:node="remove"`); birleştirilmiş
  manifestte bu izinlerden biri varsa derlemeyi düşüren test (bir kütüphane geri getirirse fark edilsin).
- [x] Release iş akışı: `full` APK'yı GitHub'a (bugünkü gibi), `play` AAB'yi Play'e (servis hesabı anahtarı secret'ta).
- Durum: `channel` boyutunda `full` (varsayılan, targetSdk 28) ve `play` (targetSdk 36); bayraklar `SELF_UPDATE`,
  `SIM_SMS`, `COMPONENT_DOWNLOADS` (`full`'da açık, `play`'de kapalı). `app/src/play/AndroidManifest.xml` iki izni ve
  `UpdateReceiver`'ı kaldırır; `PlayManifestTest`/`FullManifestTest` (Robolectric, birleştirilmiş manifest) izinleri,
  targetSdk'yı ve bayrakları denetler. `play`'de güncelleyici gizli; Telefon özelliklerinde doğrudan SMS anahtarı yok
  (başka sürümden açık gelen ayar kapatılabilir, gönderim açıklamalı hatayla düşer); bileşen kurulumu Grup 2'ye kadar
  kapalı (`ComponentManager(downloads = false)`, ekranda uyarı). Yerel eklenti engeli bayrağı 19.4 ile gelir. Release
  iş akışı `full` APK'yı sürüme ekler, `play` AAB'yi şimdilik iş akışı çıktısı olarak saklar; Play'e otomatik yükleme
  (servis hesabı) Grup 4'te, Play Console kurulunca. İki tür paralel derlenirken dex birleştirme 2 GB'ta bellek
  yetmediği için Gradle belleği 4 GB.

**19.2 API 36 uyumu (`play` türünde)**
- [x] Android 14–16 davranışları: ön plan servisi türü ve açılışta başlatma kısıtları (`specialUse` açılışta
  başlatılabilir), bildirim izni, paket görünürlüğü (Tasker, Tailscale), kapsamlı depolama (SAF zaten kullanılıyor),
  `exported` bileşenler, kenardan kenara görünüm (Compose), dinamik kod yükleme kısıtları, kesin alarmlar.
- [x] Sorun gidericinin bulguları türe göre (targetSdk 28'e özgü açıklamalar `play`'de gizlenir).
- [x] Lint ve ekran görüntüsü testleri iki türde.
- Durum: bildirim izni (Android 13+) ilk açılışta istenir; arka plandan ön plan servisi başlatılamazsa (Android 12+,
  ör. otomasyon niyeti) çökme yerine log ve öneri; servis zaten çalışıyorsa `startService`. Paket görünürlüğüne Tasker,
  MacroDroid ve Automate eklendi (Tailscale zaten vardı). Android 12+ cihaz aktarımı yedeği `data_extraction_rules.xml`
  ile kapalı (`allowBackup=false` buna yetmiyor). Dışa açık bileşenler, SAF, kenardan kenara görünüm ve kesin alarm
  gerektiren yer yoktu; lint iki türde de yalnızca bilinen uyarılar. Sorun gidericide targetSdk 28'e özgü bulgu yok
  (alt süreç kısıtı iki türde de geçerli), değişiklik gerekmedi. Ekran görüntüleri `play` türünde `build/screenshots/play`.
  Ön plan servisi türü (`specialUse`) ve konum izinleri 19.6'da.

### Grup 2 — Bileşenlerin Play'e uygun paketlenmesi

**19.3 Önce deneme (cihazda)**
- [x] En basit bileşenle (cloudflared, tek dosya) isteğe bağlı modülden kurulan yerel kitaplığın API 36'da çalıştırılabildiğini
  gerçek cihazda kanıtla (`nativeLibraryDir`, `extractNativeLibs`). Çalışmazsa yöntem değiştirilir (ör. kurulum anında
  modülün kitaplığını uygulamanın yerel kitaplık klasöründen çalıştırma yolları).
- Durum: çalışıyor. Redmi Note 9 Pro, Android 16 (API 36, arm64): `play` AAB'sinden yalnızca temel APK'lar kuruldu,
  `:components:cloudflared` modülü uygulama açıkken Play'in yaptığı gibi mevcut kuruluma eklendi
  (`adb install-multiple -p --dont-kill`). Android `libcloudflared.so`'yu uygulamanın kitaplık klasörüne çalıştırma
  izniyle açtı; sihirbazın kur düğmesi modülü tanıdı, paket klasörüne bağlantı kurdu; deploy'da cloudflared uygulamanın
  kendi sürecinden (`untrusted_app`, targetSdk 36) başladı ve hızlı tünel internetten HTTP 200 döndü. Uygulama yeniden
  kurulunca kod klasörü değişti, bağlantılar yenisine çevrildi ve tünel yine çalıştı. Play'in kendi indirmesi
  (`SplitInstallManager`) Play Console'a yükleme gerektirdiği için iç test kanalında denenecek (Grup 4); kurulum yolu
  aynı (PackageInstaller, mevcut kuruluma ekleme).
  - Yapı: `tools/play-components.py` depodaki paketi indirip sha256'yı doğrular, programları
    `build/play-components/<id>/jniLibs/<abi>/lib<ad>.so` olarak, paket tanımlarını Play kataloğu olarak yazar (katalog
    uygulamayla gelir, modüldeki programla aynı sürüm). Play'in ABI'leri arm64-v8a, armeabi-v7a, x86_64 (bütün modüller
    aynı ABI'leri desteklemeli; depoda x86 derlemesi yok). `ComponentManager(moduleLibDir = …)` indirmez, programlara
    sembolik bağlantı kurar ve her kullanımda bağlantıyı güncel kitaplık klasörüne çevirir.

**19.4 İkililer yerel kitaplık olarak, Play Feature Delivery**
- [x] Her bileşenin programları `lib<ad>.so` adıyla (arm64-v8a, x86_64); veri dosyaları (Postgres `share/`, Python standart
  kitaplığı, Node modülleri) varlık olarak uygulama klasörüne açılır. Termux yolu düzeltmesi aynen uygulanır.
- [x] Bileşen başına isteğe bağlı modül (`:components:postgres` …); Bileşenler ekranında "İndir ve kur" modülü
  `SplitInstallManager` ile kurar, kaldırır, ilerlemeyi gösterir. `ComponentManager` iki kaynağı destekler: indirme
  (`full`) ve kurulu modül (`play`); bileşen tanımı (komut, ortam, hazır olma denetimi) aynı kalır.
- [x] Boyut: OpenJDK (~150 MB) modül sınırına sığıyor mu denetlenir; sığmazsa bölünür ya da sonraki sürüme kalır.
- [x] Kendi uygulamalarınız: `play`'de uygulama klasöründe `.so`/`.node` varsa çalıştırılmaz, nedeni ekranda ve logda.
- Durum: altı bileşen (cloudflared, PostgreSQL, Redis, Node.js, Python, OpenJDK) Android 16 telefonda Play sürümünden
  çalıştı: Postgres initdb + sunucu (API tabloları Postgres'te), Redis, hızlı tünel, `npm install` + Node uygulaması,
  `pip` + Python uygulaması (sqlite, OpenSSL), `java Server.java` (java.home paket klasörü).
  - Varlık yerine her dosya (program, kitaplık, veri) ayrı `lib<id>_<n>.so` olarak modüle girer, yol eşlemesi
    `lib<id>_files.so`'da; paket klasörü bağlantılardan kurulur (açma yok, salt okunur). Kitaplık klasörü uygulama
    güncellenince değişir: bağlantılar her kullanımda denetlenir; katalogdaki tanım değiştiyse (uygulama güncellendi)
    kayıt ve klasör kendiliğinden yenilenir.
  - Kitaplık klasöründen çalışmanın yan etkileri `libdsexec.so` (LD_PRELOAD, uygulamanın yerel kodu, her ABI) ile
    giderildi: `realpath()` (initdb `postgres`'i, Postgres `share/`'ı bulsun), `readlink(/proc/self/exe)` ve `dladdr()`
    (Java başlatıcısı ve HotSpot JDK klasörünü bulsun), `open("/dev/ashmem")` → `/dev/ashmem<boot_id>` (Android 10+
    hedefleyen uygulama ashmem'i doğrudan açamaz; libandroid-shmem döngüye giriyordu). Node araçları
    `--preserve-symlinks` ile çalışır (sarmalayıcıda); openjdk'nin kitaplık yolu Play kataloğunda (`$ORIGIN` yerine).
  - Bulunan paket hatası (GitHub sürümünü de etkiler): Termux `npm` ve `python-pip`'i ayrı pakete ayırmış; Node.js
    paketinde npm, Python paketinde pip yoktu. `tools/package-termux.sh` ikisini de alır, seçenekli bağımlılıkta
    (`nodejs | nodejs-lts`) zaten alınanı seçer. Bileşen deposunun yeniden yayınlanması gerekir (components iş akışı).
  - Boyut (arm64, sıkıştırılmış indirme): cloudflared 10 MB, Postgres 27 MB, Redis 1,4 MB, Node.js 37 MB, Python
    14 MB, OpenJDK 65 MB; Play sınırlarının çok altında. Play ABI'leri arm64-v8a, armeabi-v7a, x86_64.
  - Play'in kendi indirmesi ve onay penceresi Grup 4'te iç test kanalında denenecek.

### Grup 3 — SMS ve politika uyumu

**19.5 SMS: üç yol**

| Yol | GitHub | Play |
|---|---|---|
| Doğrudan SIM (otomatik, `SEND_SMS`) | ✓ (bugünkü) | — |
| SMS sağlayıcısı (Netgsm, İleti Merkezi, Twilio; otomatik) | ✓ | ✓ (A) |
| SIM + kullanıcı onayı (bildirim → `ACTION_SENDTO` → SMS uygulaması) | ✓ | ✓ (B) |

- [x] **SMS sağlayıcısı (A):** `phone.sms.provider` (Netgsm, İleti Merkezi, Twilio), anahtarlar şifreli depoda; SMS ile
  giriş, `ctx.sms.send` ve otomasyonlar bunu kullanır. Sahte sağlayıcı sunucusuyla testler.
- [x] **SIM + kullanıcı onayı (B):**
  - Açık bilgilendirme (prominent disclosure): ayar açılırken tam sayfa; kabul edilmeden açılmaz. Metin: "Bu uygulama
    yerel bir sunucudur. Sunucuya gelen doğrulama ve giriş istekleri, sizin onayınızla telefonunuzun SMS uygulamasından
    SMS göndermenizi isteyebilir." + hangi verinin (telefon numarası, kod) ne için kullanıldığı + nasıl kapatılacağı.
  - Kuyruk: istekler sırayla; tek bildirim kuyruğun başını gösterir ("+905…'e kod — 1/3"), düğmeler **Gönder** ve
    **Atla**. Gönder, `FLAG_ACTIVITY_NEW_TASK`'lı `ACTION_SENDTO` (`smsto:` + metin) ile SMS uygulamasını açar; istek
    "SMS uygulamasına devredildi" sayılır (Intent sonucu bildirmez), sıradaki bildirime gelir. Servis arka plandan doğrudan
    ekran açmaz (Android 10+ engeller); ekran yalnızca kullanıcının bildirime dokunmasıyla açılır. Tam ekran bildirim ve
    ekran üstü pencere kullanılmaz (kısıtlı izinler).
  - İstek, giriş kodunun süresi dolunca kuyruktan düşer; aynı numaraya bekleyen kod varsa yenisi onun yerine geçer;
    kuyruk en çok 20; numara başına sınırlar bugünkü SMS sınırıyla aynı.
  - Kilit ekranında kod ve numara gizli (`VISIBILITY_PRIVATE` + herkese açık sürümü).
  - `ctx.sms.send` bu kipte hemen `{status: "awaiting_user"}` döner; ayarlar ekranında "her SMS'te telefonun başında
    onay gerekir" uyarısı.
- [x] Seçim: Play'de A, B ya da ikisi; ikisi açıksa önce sağlayıcı, olmazsa onaylı SIM. GitHub'da üçü.

- Durum: konfigürasyon v23: `phone.smsProvider` (`type`, `user`, `secret` şifreli depoda, `sender`) ve `phone.smsSim`
  (`direct` varsayılan, `confirm`, `off`; `off` sağlayıcı ister). `PhoneService` önce sağlayıcıyı dener, başarısızsa
  SIM yoluna düşer (nedeni denetim kaydında); onaylı kipte kuyruğa ekler ve `{sent: false, status: "awaiting_user",
  via: "confirm"}` döner, kuyruğa giren de günlük sınırdan düşer. Sağlayıcılar `SmsProviders`: Netgsm REST v2
  (`/sms/rest/v2/send`, Basic, `code` "00"), İleti Merkezi (`/v1/send-sms/json`, anahtar + paneldeki hash, `iys: "0"`
  işlemsel), Twilio (`Messages.json`, `MG…` ise Messaging Service); sahte HTTP sunucusuyla testli, gerçek hesapla
  denenmedi. SMS ile giriş kodu kuyrukta 10 dk yaşar ve aynı numaradaki eskisinin yerine geçer.
  - Onaylı kuyruk (app, `SmsConfirm.kt`): bellekte, en çok 20; tek bildirim (yüksek önem, `VISIBILITY_PRIVATE` +
    herkese açık sürüm, zaman aşımı), "SMS'i gönder" görünmez bir etkinlikle `ACTION_SENDTO` + `FLAG_ACTIVITY_NEW_TASK`
    açar, "Atla" yayınla düşürür. Bildirim izni yoksa istek açıklamalı hatayla reddedilir. Açık bilgilendirme tam sayfa,
    kabulü uygulama ayarında. Android 16 telefonda denendi: API iki istek → bildirim "1/2", Gönder → Google Mesajlar
    açıldı, sıradaki "1/1". SIM'li Xiaomi'de (Android 16, Play debug) uçtan uca: istek → bildirim → Mesajlar'da numara
    ve metin hazır → kullanıcı gönderdi, SMS geldi.
  - Sihirbaz: SIM yolu (doğrudan yalnızca GitHub'da), sağlayıcı seçimi ve alanları; Play'de SMS açılınca SIM kapalı
    başlar (kullanıcı onaylı kipi ya da sağlayıcıyı kendisi seçer).

**19.6 Konum, ön plan servisi, pil, beyanlar**
- [x] `specialUse` alt tür açıklaması (`PROPERTY_SPECIAL_USE_FGS_SUBTYPE`); Play Console beyan metni ve kısa video taslağı.
- [x] Konum `play`'de yalnızca uygulama açıkken; kapalıyken API açıklamalı hata döner.
- [x] Pil iyileştirmesi muafiyeti: `play`'de izin yerine ayarlar ekranına yönlendirme.
- [x] Veri güvenliği formu ve gizlilik politikası `play` türüne göre (güncelleyici yok, SMS yolları, konum).
- Durum: alt tür açıklaması İngilizce ve Console beyanıyla aynı; beyan metni, video taslağı, kısıtlı izin tablosu ve
  veri güvenliği yanıtları `docs/play-console.md`'de (gönderimde Play'in o günkü sorularıyla karşılaştırılacak). Konum:
  Android 10+'ı hedefleyen sürümde uygulama ekranda değilse açıklamalı hata (sihirbazda not). Pil: izin `play`
  manifestinden kalktı (`PlayManifestTest`), muafiyet istekleri tek yardımcıda: izin varsa doğrudan pencere, yoksa
  Android'in pil listesi ve yönerge. Gizlilik politikası (TR/EN) iki sürümü ayrı anlatıyor.

### Grup 4 — Mağaza ve yayın

**19.7 Play Console (kullanıcı) ve iş akışı**
- [x] Kullanıcı: geliştirici hesabı (bir kerelik ücret, kimlik doğrulama), imza anahtarının Play App Signing'e yüklenmesi,
  kapalı test kullanıcıları, ön plan servisi beyanı ve videosu.
- [x] Mağaza kaydı: başlık, açıklamalar (fastlane metinlerinden), ekran görüntüleri, içerik derecelendirmesi, hedef
  kitle, reklam yok beyanı, uygulama erişimi (inceleyici için talimat).
- Durum (26 Ekim 2026): uygulama **kapalı testte**. Play Uygulama İmzalama GitHub sürümünün anahtarıyla (PEPK; SHA-256
  `e4bead66…bc51`), ilk paket Android Studio'dan elle (0.9.4). İçerik derecelendirmesi ve veri güvenliği formu
  `docs/play-console.md`'deki yanıtlarla. Modüllerin Play'den inmesi (`faz19b`) kullanıcı tarafından doğrulandı.
  Kapalı testte 0.9.6 (Console'dan elle yüklendi; R8'li, uygulama içi güncellemeli). Kalan: 12 test kullanıcısının 14 gün
  kalması (kişisel hesap), üretim erişimi başvurusu ve üretime geçiş; Play'den kurulu telefonda `faz19d` (güncelleme
  kartı, değerlendirme) ve bileşen kurarken sekme değiştirme. Sonraki yüklemeler 0.9.6'nın sürüm kodundan (90699)
  büyük olmalı.
- [x] Release iş akışında `play` AAB'sinin kapalı test kanalına yüklenmesi; üretime geçiş elle.
- Durum (bizim taraf hazır; Console adımları kullanıcıda): `release.yml` `PLAY_SERVICE_ACCOUNT_JSON` varsa AAB'yi
  yükler (`r0adkll/upload-google-play`, commit'e sabit): kararlı sürüm kapalı test (alpha), ön sürüm dahili test; ilk
  paket Console'dan elle (Play ilk paketi API'den almaz). Adım adım rehber `docs/play-yayin.md` (hesap, Play Uygulama
  İmzalama için PEPK, ilk paket, mağaza kaydı, uygulama içeriği ve inceleyici talimatı, servis hesabı, kapalı test).
  - Mağaza kaydı: fastlane metinleri Play için düz metne çevrildi (Play HTML listeyi göstermez), targetSdk notu
    çıktı, bileşenlerin Play modülüyle geldiği yazıldı; 512×512 simge ve 1024×500 öne çıkan görsel (TR/EN, kaynakları
    `fastlane/graphics/*.svg`); ekran görüntüleri `play` türünden, Play'in en çok 2:1 oranı için 1290×2580.
  - 16 KB sayfa: Play, Android 15+ hedefleyen uygulamada 64 bit kitaplıkların 16 KB hizalı olmasını ister. Taramada
    tek aykırı Termux'un `libandroid-spawn.so`'su çıktı (OpenJDK, depodaki güncel 0.3 de 4 KB). Uygulama kendi
    `libandroid-spawn.so`'sunu derler (`android_spawn.c`: OpenJDK'nın kullandığı tek işlev `posix_spawn`; Android 9+
    sistemin kendisine iletir, 8'de `vfork` + `execve`), modül eşlemesi onu gösterir; `tools/play-components.py`
    64 bit ELF'te 16 KB'den küçük hizayı derlemede reddeder. Xiaomi'de (Android 16) Java'dan `ProcessBuilder` çalıştı.

**19.8 Play'e özgü kolaylıklar** (26 Ekim 2026)
- [x] Play'den kurulumda bileşen modüllerinin inmesi: kullanıcı kapalı test sürümüyle doğruladı (Play Feature Delivery
  gerçek yolu; daha önce yalnızca `adb install-multiple` ile denenmişti).
- [x] Uygulama içi güncelleme (Play In-App Updates, esnek): açılışta Play'e sorulur, Durum'da kart (İndir → arka planda
  iner → Yeniden başlat ve kur); çalışan sunucu kurulumdan sonra yeniden başlar (`restartAfterUpdate`, BootReceiver).
- [x] Değerlendirme (Play In-App Review): kurulumdan bir hafta sonra, sunucu çalışırken bir kez istenir (Play kotasıyla
  göstermeyebilir); Ayarlar → Google Play → "Play'de değerlendir" Play sayfasını açar (API düğmeyle tetiklenmez).
- Durum: `StoreServices` (main) + `src/play/.../Store.kt` (`app-update` 2.1.0, `review` 2.0.2; yalnızca play türünde);
  GitHub sürümünde null, kendi güncelleyicisi sürer. Gerçek akış yalnızca Play'den kurulan uygulamada denenebilir:
  cihaz testi `faz19d` (kapalı teste daha yüksek sürüm yükleyince).
- [x] R8 (küçültme ve karartma): Play "DEX kodu optimizasyonu" uyarısı (karartma %0). Sürüm derlemesinde
  `isMinifyEnabled`; yansımayla çalışan kütüphanelerin (Rhino, pgjdbc, Jackson, Anthropic SDK, java-jwt, victools)
  kuralları `app/proguard-rules.pro`. Çözümleme dosyası AAB'nin içinde Play'e gider. Cihazda doğrulandı: play sürümü
  (Lineage) kayıt CRUD, OpenAPI, paket + Rhino betiği, Postgres modülü ve SQLite→Postgres taşıma, JWT, Anthropic SDK,
  Play güncelleme denetimi; full sürümü (emülatör) sihirbaz, CRUD, betik, GitHub güncelleme denetimi.
  0.9.6'da Play'in optimizasyon oranı %24 kaldı: Anthropic SDK'sının tamamı korunuyordu (model sınıfları ~385 bin metot).
  SDK kendi R8 kurallarını getirir; bizim kuralı kaldırınca DEX 35 MB'tan 12 MB'a indi (Play şartı Şubat 2027'den, 10 MB
  üstü DEX'te en az %25). Cihazda (Xiaomi) sahte anahtarla Claude isteği: istek kuruldu, 401 yanıtı SDK'dan okundu. Gerçek anahtarla (1 Kasım 2026): tek ve çok turlu
  sohbet yanıt verdi; model, bitiş nedeni ve token sayıları okundu, kullanım sayacı işledi.
  "Optimizasyon ekleme" (Play Console → Gelişmiş ayarlar) kapalı kalır: Play'in koda ne yaptığı belgelenmemiş.
  Kaynak küçültme de açık (`isShrinkResources`): kütüphanelerin kullanılmayan kaynakları çıkar (55 → 10 dosya); ekran
  yoğunluğu parçası artık oluşmaz. Cihazda bildirim simgesi ve iki ekran aracı denendi.

### Kabul (her grup)
- İki tür de `:core:test`, `:app:testFullDebugUnitTest`, `:app:testPlayDebugUnitTest`, `:app:lintFullDebug`, `:app:lintPlayDebug` temiz; `full` türünün davranışı ve APK'sı
  değişmez (mevcut testler aynen geçer).
- `play` birleştirilmiş manifestinde `SEND_SMS` ve `REQUEST_INSTALL_PACKAGES` yok (test).
- `play` türünde bileşenler modülden kurulup çalışır (Postgres ile uçtan uca, cihazda); SMS'in üç yolu testli.
- README (TR/EN) "Dağıtım", "Neden targetSdk 28?" ve SMS bölümleri iki kanala göre; cihaz testi adımları (`play`).

## Faz 20 — Telegram kanalı (sunucunun kullanıcılarına)

Amaç: SIM'e ve ücretli sağlayıcıya gerek kalmadan, ücretsiz ve otomatik bir mesaj yolu; özellikle Play sürümünde SMS'in
yerini tutması için. Sunucunun kullanıcıları Telegram hesaplarını bir kez bağlar; giriş kodu ve script/otomasyon
mesajları Telegram'dan gider. GitHub ve Play sürümünde aynı; izin gerektirmez, Play kurallarıyla çakışmaz.

**Bağlam (8 Kasım 2026)**
- Play'in SMS istisnaları incelendi ("Use of SMS or Call Log permission groups" ve yeni sürüm önizlemesi): "Device
  automation" maddesi var, ama DroidServer'da SMS temel işlev değil ve başka yol var (sağlayıcı, onaylı SIM). Başvuru
  yapılmaz (Faz 19 kararıyla aynı).
- Onaylı SIM'de onay bildirimi sunucu telefonuna çıkar; giriş kodu için sahibinin her seferinde telefon başında olması
  gerekir. Otomatik ve ücretsiz bir yol eksik.
- Bugünkü Telegram yalnızca sunucu sahibine: sağlık uyarıları (`alerts.telegram`) ve yönetici sohbetinde komutlar
  (`TelegramBot`, uzun yoklama). Bir bot belirtecinin güncellemelerini aynı anda tek bir yoklayıcı alabilir.
- Bot, kendisine hiç yazmamış birine mesaj gönderemez; bu yüzden kullanıcının bir kez bağlaması şart.

**Kararlar (kullanıcı, 8 Kasım 2026)**
- **Ayrı bot:** kullanıcılar için ayrı bir bot (`auth.users.telegram.botToken`, şifreli depoda); uyarı botuyla aynı
  belirteç doğrulamada reddedilir. Yönetim komutları ve sahibin uyarıları kullanıcıların konuştuğu botla karışmaz, bot
  adı ve fotoğrafı sunucunun uygulamasına göre seçilir, tek yoklayıcı sorunu çıkmaz.
- **Hesap e-postayla bulunur:** Telegram ile giriş `{email}` ile istenir (her hesapta e-posta zorunlu).
- **Önce kodla giriş;** kod yazmadan "Telegram'da onayla" düğmesi sonraya.
- **Mesaj dili** sunucunun arayüz dili; metinlerde sunucu adı geçer.

**20.1 Bot ve bağlama** (8 Kasım 2026)
- [x] Konfigürasyon: `auth.users.telegram { botToken }` (`UserTelegramConfig`; belirteç kaydederken şifreli depoya
  taşınır, `user_telegram_token`). Doğrulama: hesaplar açık, belirteç biçimi, uyarı botuyla aynı olmaması (sır
  deposundakiler deploy'da karşılaştırılır; aynıysa bot başlatılmaz, Loglar'da yazar). `login` bayrağı 20.2'de.
- [x] Sunucu çalışırken kullanıcı botu `getUpdates` ile dinlenir (`TelegramUserBot`, sunucu modülünde; durunca durur,
  yeniden deploy'da yeni dinleyici eskisinin yerine geçer). Canlı kopyada dinlenmez.
- [x] Başlarken `getMe` ile botun adı alınır ve komut menüsüne `/ayril` yazılır; ulaşılamazsa Loglar'da yazar ve
  giderek uzayan aralıkla yeniden dener (o sırada bağlama ucu 503).
- [x] `POST /api/auth/telegram/link` (kullanıcı token'ı) → `{url: "https://t.me/<bot>?start=<kod>", expiresIn: 600}`.
  Kod 24 rastgele bayt (base64url), tek kullanımlık; bellekte durur (sunucu yeniden başlarsa yenisi alınır).
- [x] Bot `/start <kod>` alınca sohbeti hesaba bağlar (`_telegram`: kullanıcı, sohbet kimliği, Telegram kullanıcı adı)
  ve sunucu adıyla "hesabınız bağlandı (e-posta)" yazar. Sohbet başına bir hesap, hesap başına bir sohbet; yeniden
  bağlama eskisinin yerine geçer. Kodsuz `/start` ve başka mesajlara botun ne için olduğunu yazar; gruplar yok sayılır.
- [x] `GET /api/auth/telegram` → `{linked, username}`; `DELETE` bağı kaldırır; botta `/ayril` de kaldırır. Kullanıcı
  botu engellerse (Telegram 403) ilk mesajda bağ düşer (`TelegramUserBot.send`, 20.2 ve 20.3 kullanacak).
- [x] Yönetici: Kullanıcılar ekranında ve web panelinde "Telegram" ve **Telegram bağını kaldır**
  (`PATCH /auth/users/{id} {"telegram": false}`); bağlama, kaldırma ve engelleme denetim kaydına yazılır.
- Testler: `TelegramUsersTest` (sahte Bot API: bağlama, yeniden kullanılan ve süresi dolmuş kod, grup, `/ayril`,
  engelleme, yönetici; doğrulama; HTTP uçları). Cihaz testi gerçek botla 20.4'teki sihirbaz bölümünden sonra.

**20.2 Telegram ile giriş** (8 Kasım 2026)
- [x] `auth.users.telegram.login`. `POST /api/auth/request-telegram-code {email}` → 202; hesap varsa ve Telegram
  bağlıysa 6 haneli kod (10 dakika, en çok 5 deneme, tek kullanımlık; veritabanında özeti) bota gider; yanıt her
  durumda aynı. Geçersiz adres 400.
- [x] `POST /api/auth/telegram-code {email, code}` → token çifti; iki adımlı doğrulama kuruluysa ikinci adım istenir.
  E-posta doğrulanmış sayılmaz (Telegram e-postanın sahibi olduğunu göstermez).
- [x] Sınırlar SMS girişiyle aynı (`SmsGuard.telegram()`, deploy'lar arasında sürer): hesap başına dakikada bir ve
  günde en çok 5 kod, istemci başına saatte 10 istek; hatalı kod girişle aynı deneme sınırına tabi.
- Test: `TelegramUsersTest` (bağlı olmayan ve olmayan hesap, geçersiz adres, yanlış/doğru/yeniden kullanılan kod,
  dakikalık sınır).

**20.3 Script ve otomasyon** (9 Kasım 2026)
- [x] `ctx.telegram.send(kullanıcıId, metin)` → gönderildiyse `true`, kullanıcı bağlı değilse veya botu engellediyse
  `false`; bot kapalıysa 503, Telegram'a ulaşılamazsa 502.
- [x] Otomasyon eylemi `telegram` ("Telegram mesajı gönder"): kaydın sahibine ya da kullanıcı kimliğine / `{alan}`,
  metinde `{alan}` (web push eylemiyle aynı biçim). Kullanıcı bağlı değilse kural hata vermez, sonuçta yazar. Uygulamadaki
  ve web panelindeki otomasyon düzenleyicisinde; doğrulama bot ve metin ister.
- Testler: `AutomationTest` (eylem ve doğrulama), `TelegramUsersTest` (script'ten bağlıyken ve bağsızken).

**20.4 Arayüz, SDK, belgeler** (9 Kasım 2026)
- [x] Sihirbaz → Kullanıcılar → Giriş güvenliği: "Telegram" (BotFather adımları, token şifreli depoya, **Botu denetle**
  `getMe` ile adını gösterir, "Telegram ile giriş"). Sıra: doğrulayıcı uygulama, e-posta kodu, Telegram, SMS; passkey
  Güvenlik adımında.
- [x] OpenAPI ve istemci SDK'ları (TypeScript, Kotlin, Dart, Swift): `telegramLink`, `telegram`, `unlinkTelegram`,
  `requestTelegramCode`, `loginWithTelegram`; altın dosyalar güncellendi.
- [x] README (TR/EN): "Telegram ile hesap bağlama, giriş ve mesajlar" bölümü, `auth.users.telegram` satırı, `ctx` ve
  otomasyon tablosu, yol haritası. Gizlilik politikası (sohbet kimliği ve kullanıcı adı sunucuda; mesajlar Telegram
  üzerinden). Sitedeki SSS: Play sürümünde ücretsiz kod gönderme.
- [ ] Cihaz testi: gerçek botla bağlama, Telegram ile giriş, otomasyondan mesaj; GitHub ve Play sürümünde.

**Sonraya bırakılanlar**
- Kod yazmadan "Telegram'da onayla" ile giriş; Telegram'la ikinci adım; parola sıfırlama kodunun Telegram'dan gitmesi.
- Telegram'ın ücretli Gateway API'si (bağlama gerektirmeden telefon numarasına kod); ayrıntıları incelenmedi.
- **SMS eklentisi** (Play sürümü için Play dışından kurulan, `SEND_SMS` izinli ve targetSdk 28'li yardımcı uygulama;
  Play sürümü ona imza izniyle korunan bir servisten bağlanır): kullanıcı kararıyla (8 Kasım 2026) beklemede, Telegram
  kanalından sonra yeniden düşünülecek. Karar vermeden önce Play'in "Device and Network Abuse" kuralına bakılmalı.
  *Karar (10 Aralık 2026):* SMS, container ile birlikte tek bir eklentide toplanacak: **DroidServer Runner** (Faz 27).

**Kabul**
- `:core:test`'te sahte Telegram sunucusuyla (`TelegramBotTest` gibi): bağlama, süresi dolmuş ve yeniden kullanılan
  kod, giriş kodu ve sınırlar, engellenen bot (403) → bağ düşer, aynı belirteç reddi, `ctx.telegram.send`.
- Cihaz testi: gerçek botla bağlama ve giriş, GitHub ve Play sürümünde.

## Faz 21–27 sırası

- **Kullanıcı kararı (10 Aralık 2026):** Faz 23 (mağaza kaydı, paylaşım, geri bildirim, topluluk), container (Faz 26) ve
  Runner (Faz 27) işlerine başlamadan önce yapılır.
- **Sıra (kullanıcı onayı, 10 Aralık 2026): Ara tur → 23 → 24 → 22 → 21 → 25 → 27 → 26 → 28**
  - **Ara tur:** önceki fazlardan yarım kalanlar (aşağıda).
  - **23:** kod gerektirmiyor ve en hızlı geri dönüşü olan iş. Faz 27'nin denemeleri (27.0) bu sırada yapılır.
  - **24:** salt okunur kip, yönetim yazma uçlarının listesine dayanıyor. 21, 22 ve 25 yeni uçlar ekleyeceği için
    liste ve onu koruyan test önce hazır olur.
  - **22:** container (26) bunun üstüne kurulur. Birimler müzik ve videonun klasör bağlamasında kullanılır.
  - **21 → 25:** ortak medya kitaplığı katmanı (klasör seçimi, izin, tarama, belirteçli erişim) Faz 21'de bir kez
    yazılır, video doğrudan kullanır.
  - **27 → 26:** container Runner'da çalışacağı için önce eklentinin protokolü ve SMS kısmı oturur.
  - **28:** planın en sonunda; müzik (21) ve video (25) API'leri oturduktan sonra.

### Ara tur — yarım kalanlar (Faz 23'ten önce)
- [x] **Play satın alma akışının cihazda denenmesi** (kapalı test hesabıyla). Faz 24 buna dayanıyor.
  *Durum (10 Aralık 2026):* kullanıcı satın almayı ve geri yüklemeyi denedi, ikisi de çalışıyor. İade için
  sonuç bildirilmedi.
- [ ] Faz 20.4 cihaz testi: gerçek botla Telegram bağlama, giriş, otomasyondan mesaj; GitHub ve Play sürümünde.
- [x] Faz 17: 24 saatlik kesintisiz çalışma ölçümü (pil, bellek, servisin yeniden başlatılması).
  *Durum (10 Aralık 2026):* kullanıcının gözlemi: son sürümden beri cihazda sorunsuz ve aralıksız çalışıyor.
  Cihaz yeniden başlatıldıktan sonra servisleri başlatıp çalışmaya devam ediyor. Ekran kilitliyken de arka planda
  düzgün çalışıyor. Pil ve bellek için sayısal ölçüm alınmadı; kullanıcı gerekli görmedi.
- [ ] Cihaz testlerinde not edilen düzeltmeler (bellekteki liste), örn. MQTT ekranının Wi-Fi yerine mobil veri adresini
  göstermesi, dışa aktarma dosya adındaki tarihin UTC olması, panel haritası ve kayıtlardaki dosya bağlantısı, paket zip
  tarihleri.

## Faz 21 — Müzik sunucusu (Subsonic API)

Amaç: telefondaki müzik kütüphanesini Subsonic istemcileriyle (DSub, Symfonium, Substreamer, Feishin ...) her yerden
dinlemek. Ayrı bir süreç çalışmaz; Subsonic API'nin (1.16.1 + OpenSubsonic uzantıları) bir alt kümesi `core`'da yazılır.

**Bağlam (10 Aralık 2026)**
- Navidrome'un `linux-arm64` ikilisini Uygulamalar özelliğiyle (`apps`) çalıştırmak düşünüldü. Riskler: ikilinin
  Android'de çalışıp çalışmadığı, Go'nun DNS çözmesi, phantom process killer, ffmpeg. Bunun yerine kendi yazdığımız sürüm seçildi.
- Genel TCP/UDP yönlendirmesi yok ve Subsonic'e gerekmiyor: Subsonic istemcileri HTTP(S) üzerinden bağlanır, yani mevcut erişim yolları
  (yerel ağ, doğrudan erişim, tünel) yeterli.
- Lisans: özellik bazlı kilit yok; Play'deki tek kural Faz 24'teki deneme sonu modelidir.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- **Kaynak:** telefonun paylaşılan depolamasındaki müzik klasörü (örn. `/Music`). Dosyalar yerinde taranır, kopyalanmaz.
  Depolama izni gerekir.
- **Giriş:** kullanıcı başına ayrı **Subsonic parolası**. Subsonic'in token girişi (`t = md5(parola + s)`) parolanın
  kendisini ister, oysa DroidServer parolaları özetlenmiş (hash) saklıyor. Bu yüzden Subsonic parolası şifreli
  saklanır, hesap parolasıyla aynı olamaz.
- **Kapsam geniş:** tarama, gezme, akış, kapak, arama; çalma listeleri, yıldız/puan, scrobble, çalma kuyruğu; paylaşım
  bağlantıları, şarkı sözleri, podcast, internet radyosu.
- **Dönüştürme yok:** dosya olduğu gibi gönderilir. `maxBitRate`/`format` yok sayılır, ffmpeg bileşeni eklenmez.
- **Dağıtım:** GitHub ve Play sürümünde.
- **Lisans (10 Aralık 2026'da değişti):** ayrı bir kilit yok. Play'de 7 günlük denemede her şey gibi açıktır;
  deneme bitince Faz 24'teki genel model geçerli olur. GitHub sürümünde lisans yok.

**21.0 Ortak medya kitaplığı katmanı (kullanıcı onayı, 10 Aralık 2026)**
Müzik (Faz 21) ve video (Faz 25) aynı altyapıyı kullanır; bir kez burada yazılır.
- [ ] Klasör seçimi ve izin: Android'in klasör seçicisi (SAF, `OpenDocumentTree`, kalıcı izin) baştan esas alınır.
  Böylece Play'de `READ_MEDIA_AUDIO`/`READ_MEDIA_VIDEO` ile görünmeyen yan dosyalar (`cover.jpg`, `.lrc`, `.vtt`,
  `.srt`, `.m3u8`) sorunu ikisi için birden kapanır. GitHub sürümünde doğrudan dosya yolu da desteklenir.
  `core`'da bir arayüz (`MediaSource`: listele, oku, aralıklı oku, değişiklik zamanı) olur, `app`'te SAF ve dosya yolu
  uygulamaları yazılır.
- [ ] Tarama: artımlı (değişiklik zamanı ve boyuta göre), zamanlı ve "Şimdi tara". Silinen dosya dizinden düşer.
  Dizin türüne özgü kısım (müzik etiketleri, video adı ve süresi) eklenti noktasıyla verilir.
- [ ] Erişim: API anahtarı ve belirteçli herkese açık adres (belirteç yenilenebilir), aralıklı (Range) gönderim, ETag.
- [ ] Faz 22'deki birimlerle (volumes) uyumlu: bir medya klasörü servislere de birim olarak bağlanabilir.
- [ ] **Kodi uyumluluğu (kullanıcı kararı, 10 Aralık 2026):** ağ sürücüsüne (WebDAV, `WebDavConfig`) "medya
  klasörleri (salt okunur)" seçeneği eklenir. Kodi bunları kaynak olarak ekler (`davs://...`): film ve dizi bilgilerini
  kendisi bulur, yan `.srt` dosyalarını görür, aralıklı okumayla oynatır. Müzik klasörleri de aynı yolla eklenebilir.
- [ ] Testler `core`'da sahte bir `MediaSource` ile; cihazda SAF ile Play ve GitHub sürümünde.

**21.1 Konfigürasyon, izin ve tarama**
- [ ] Konfigürasyon `music { enabled, folders: [{name, path}], scanSchedule, podcastFolder }`. Şema sürümü artırılır ve
  dönüştürücü eklenir. Doğrulama: klasör var mı ve okunabiliyor mu. Klasörler 21.0'daki katmanla seçilir ve okunur.
- [ ] Etiket okuma `core`'da bir arayüz (`TagReader`: başlık, sanatçı, albüm sanatçısı, albüm, parça/disk no, yıl,
  tür, süre, bit hızı, gömülü kapak, gömülü söz). Uygulama `app`'te ya da saf Java kütüphanesiyle yapılır, bkz. açık sorular.
- [ ] Dizin sistem koleksiyonlarında tutulur (`_music_artists`, `_music_albums`, `_music_songs`; kimlikler kararlı).
  Tarama 21.0'daki ortak tarayıcıyla yapılır. `startScan`/`getScanStatus` desteklenir.

**21.2 Subsonic ucu ve giriş**
- [ ] `/rest/{method}` ve `/rest/{method}.view`, GET ve POST (form). XML varsayılan, `f=json` desteklenir.
  Hata kodları Subsonic'teki gibidir (10 eksik parametre, 40 yanlış kimlik, 50 yetki yok, 70 bulunamadı).
- [ ] Kullanıcı başına Subsonic parolası (şifreli depoda), `u`+`t`+`s` ve `p` (`enc:` dahil). OpenSubsonic
  `apiKey` uzantısı da desteklenir. Hatalı girişler mevcut deneme sınırına tabidir ve denetim kaydına yazılır.
- [ ] `ping`, `getLicense`, `getOpenSubsonicExtensions`, `getUser`.

**21.3 Gezme, arama, akış**
- [ ] `getMusicFolders`, `getIndexes`, `getMusicDirectory`, `getArtists`, `getArtist`, `getAlbum`, `getSong`,
  `getAlbumList2`, `getRandomSongs`, `getSongsByGenre`, `getGenres`, `search3`.
- [ ] `stream` ve `download` aralık (Range) isteklerini destekler, dosya olduğu gibi gönderilir. `getCoverArt`
  boyutlandırmayı mevcut `ImageResizer` ile yapar.

**21.4 Kullanıcı verisi**
- [ ] Çalma listeleri (`getPlaylists`, `getPlaylist`, `createPlaylist`, `updatePlaylist`, `deletePlaylist`; sahiplik ve
  herkese açık liste).
- [ ] `star`/`unstar`, `getStarred2`, `setRating`, `scrobble`, `getNowPlaying`, `savePlayQueue`/`getPlayQueue`.

**21.5 Paylaşım, sözler, radyo, podcast**
- [ ] Paylaşım: `getShares`, `createShare`, `updateShare`, `deleteShare`. Paylaşım bağlantısı girişsiz açılan bir
  oynatıcı sayfasıdır; süre sonu ve sayaç tutulur.
- [ ] Şarkı sözleri: `getLyrics` ve OpenSubsonic `getLyricsBySongId`. Kaynak gömülü söz ya da yan `.lrc` dosyasıdır
  (zamanlı söz desteklenir).
- [ ] İnternet radyosu: `getInternetRadioStations` ve ekleme/güncelleme/silme. Akış istemciye adres olarak verilir,
  sunucu aktarmaz.
- [ ] Podcast: `getPodcasts`, `createPodcastChannel`, `refreshPodcasts`, `downloadPodcastEpisode`,
  `deletePodcastEpisode`, `getNewestPodcasts`. RSS ve bölümler iş kuyruğunda (`JobQueue`) indirilip
  `podcastFolder`'a yazılır.

**21.6 Deneme sonu (Faz 24 ile)**
- [ ] Özel bir kilit yok. Deneme satın alınmadan bitince sunucu ve müzik ucu çalışmaya devam eder. Müzik ayarları
  (klasörler, Subsonic parolaları, radyo/podcast tanımları) uygulamada ve panelde salt okunur olur. İstemcilerin kendi
  kullanıcı verileri (çalma listesi, yıldız, scrobble) yazılmaya devam eder.

**21.7 Arayüz, panel, belgeler, mağaza**
- [ ] Uygulamada ve web panelinde Müzik: klasörler, izin isteme, tarama durumu, kullanıcıların Subsonic parolası,
  bağlantı bilgisi (sunucu adresi, istemci önerileri).
- [ ] README (TR/EN), gizlilik politikası (dizin telefonda kalır; podcast ve radyo dış adreslere bağlanır), yardım belgeleri.
- [ ] Play: ses okuma izni beyanı ve gerekçesi, mağaza açıklaması.

**Açık sorular**
- Etiket okuma: `app`'te `MediaMetadataRetriever` mi (bağımlılık yok, ama söz, ReplayGain ve MusicBrainz kimliği
  yok, yavaş), yoksa `core`'da saf Java bir kütüphane mi (örn. jaudiotagger; Android uyumluluğu ve boyutu
  denenmeli)? Karar 21.1'in başında verilecek.
  *Durum (10 Aralık 2026):* kullanıcı önce jaudiotagger'ın denenmesini istedi, sonra denemeyi bekletti. Şimdiye kadar
  bulunanlar: en son sürüm 3.0.1 (Ekim 2021), jar 1,17 MB ve çalışma zamanı bağımlılığı yok. AWT/ImageIO yalnızca görsel
  işleme sınıflarında kullanılıyor ve Android için `TagOptionSingleton.setAndroid(true)` var. JVM'de okuma, R8/lint ve
  cihaz denemesi henüz yapılmadı.

**Kabul**
- `:core:test`: tarama (ekleme/değişiklik/silme), token ve `apiKey` girişi, XML/JSON yanıtların biçimi (altın dosyalar),
  Range ile akış, çalma listesi sahipliği, paylaşım süresi, deneme sonunda ayarların salt okunur olması.
- Cihaz testi: Symfonium ve DSub ile gezme, akış, ileri sarma, kapak, çalma listesi, scrobble; GitHub ve Play
  sürümünde (Play'de deneme sırasında ve deneme bittikten sonra).

## Faz 22 — Ortak servis tanımı ve TCP/UDP desteği

Amaç: her servis için ayrı bir yönetim sistemi yazmadan, tek bir ortak servis tanımıyla HTTP dışındaki servisleri
(oyun sunucuları, ham TCP/UDP protokolleri) çalıştırmak ve dışarıya açmak. Örneğin bugün Minecraft, yarın başka bir
oyun sunucusu aynı altyapıyı kullanır. DroidServer sıradan bir Android arka ucundan genel bir self-hosting
platformuna genişler.

**Bağlam (10 Aralık 2026)**
- Uygulamalar (`apps`, `AppConfig`) bugün çalışma ortamı, komut, ortam değişkenleri, tek bir HTTP portu, sağlık
  denetimi ve yeniden başlatma politikası taşıyor. Dışarıya yalnızca HTTP/WebSocket ile açılabiliyor
  (`AppProxy`, `/apps/<ad>`). Her uygulamanın sürümler arasında korunan bir `apps/<ad>/data` klasörü var.
- Kodda UDP (`DatagramSocket`) yok. Var olan TCP dinleyicileri yalnızca belirli işler için: MQTT aracısı ve
  HTTPS ucu (`TlsProxy`). Modemde port yönlendirme (`PortMapper`) yalnızca TCP için yapılıyor.
- Süreç yaşam döngüsü (`ProcessSupervisor`) var, ama tek bir uygulamayı başlatıp durduran ya da yeniden başlatan bir
  uç yok. Bunun için `enabled` değiştirilip yeniden deploy etmek gerekiyor.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- Ayrı bir servis sistemi yazılmaz: `AppConfig` ortak servis tanımına genişletilir. Mevcut alanlar korunur, eski
  konfigürasyonlar dönüştürücüyle okunur.
- Ortak tanımın alanları: çalışma ortamı, komut ve argümanlar, ortam değişkenleri, portlar (HTTP, TCP, UDP),
  depolama/birimler, sağlık denetimi, yeniden başlatma politikası, kaynak sınırları.
- İlk örnek Minecraft: Java sürümü (OpenJDK, TCP 25565) ve Bedrock sürümü (UDP 19132).

**Yayın sırası (kullanıcı onayı, 10 Aralık 2026):** Faz 22 tek seferde değil, parçalar halinde yayınlanır. Her
parçanın sonunda geriye uyumluluk testleri ve kısa bir cihaz turu yapılır.
1. 22.1 ortak tanım (portlar, birimler) ve 22.3 yaşam döngüsü uçları
2. 22.2 TCP aktarma
3. 22.2 UDP aktarma ve `PortMapper` UDP
4. 22.4 kaynak ipuçları ve 22.5 Minecraft şablonu

**22.1 Ortak tanım: portlar ve birimler**
- [ ] `ports: [{name, protocol: http|tcp|udp, port, publicPort?}]`. Bugünkü `port` alanı `http` portu olarak
  okunur. İlk HTTP portu `PORT` ortam değişkeniyle, her port da `PORT_<AD>` ile verilir. Doğrulama: port
  çakışması (sunucu, MQTT, diğer servisler), aralık ve ayrıcalıklı portlar (1024 altı dinlenemez).
- [ ] `volumes: [{name, path?, readOnly}]`: adlandırılmış kalıcı klasör (`apps/<ad>/volumes/<ad>`) ya da paylaşılan
  bir klasör (örn. müzik klasörü, Faz 21). Yolu ortam değişkeniyle verilir. Yedeklemeye dahil olup olmayacağı
  birim başına seçilir.
- [ ] Şema sürümü artırılır, dönüştürücü ve testleri yazılır (`ConfigMigrationsTest`).

**22.2 TCP ve UDP yönlendirme**
- [ ] Süreç `127.0.0.1`'de dinler. DroidServer dışarıdaki portu açar ve trafiği sürece aktarır. Böylece güvenlik duvarı
  ve IP izin kuralları (`FirewallConfig`) bu portlarda da uygulanır, bağlantılar Metrikler'de ve Loglar'da görünür.
- [ ] TCP: bağlantı başına çift yönlü aktarma; en çok bağlantı sayısı ve boşta kalma süresi sınırları.
- [ ] UDP: istemci adresi başına oturum tablosu (her oturumun sürece giden kendi soketi), boşta kalan oturumlar
  zamanla düşer.
- [ ] İnternetten erişim: doğrudan erişimde `PortMapper` UDP de yönlendirir (NAT-PMP ve UPnP). Tünel (cloudflared)
  ham TCP'yi istemcide ek araç olmadan taşımıyor, UDP'yi hiç taşımıyor; arayüzde bu açıkça yazar. CGNAT arkasındaki
  hatlarda dışarıdan erişim olmayabilir; sorun gidericiye (`Diagnostics`) eklenir.

**22.3 Yaşam döngüsü ve sağlık**
- [ ] Uçlar: `POST /_apps/{name}/start`, `/stop`, `/restart` (yönetici). Denetim kaydına yazılır. Uygulamada ve web
  panelinde düğmeleri olur.
- [ ] Sağlık denetimi türleri: `http` (bugünkü), `tcp` (port açık mı), `command` (komut, örn. `rcon-cli list`).
  UDP için `command` ya da yalnızca sürecin canlı olması.

**22.4 Kaynak sınırları**
- [ ] Android'de uygulamalar cgroups kullanamıyor, bu yüzden Docker'daki gibi kesin bir CPU ya da bellek sınırı yok. Yapılabilecekler:
  süreç önceliği (`nice`), `setrlimit` (açık dosya sayısı), çalışma ortamının kendi sınırları (örn. Java `-Xmx`;
  `JAVA_TOOL_OPTIONS` ile verilir). Arayüzde ve belgelerde bunlar "sınır" değil "ipucu" diye anlatılır.
- [ ] Bellek kullanımı süreç başına izlenir (`/proc/<pid>`). Belirlenen eşik aşılınca uyarı gider (`HealthMonitor`).

**Kapsam dışı (kullanıcı kararı, 10 Aralık 2026):** .NET çalışma ortamı alınmayacak; Jellyfin ve Terraria
(TShock) bu yüzden yok. Video için kendi hizmetimiz yazılacak (Faz 25).

**22.5 Şablonlar ve Minecraft**
- [ ] Servis şablonu: hazır bir tanım (çalışma ortamı, komut, portlar, birimler, sağlık denetimi), mevcut uygulama
  şablonlarına (`AppTemplate`) benzer.
- [ ] Minecraft Java: OpenJDK bileşeni, sunucu jar'ı indirilir, EULA onayını kullanıcı verir, `-Xmx` cihaz belleğine
  göre önerilir, TCP 25565, dünya klasörü birim olarak tutulur.
- [ ] Minecraft Bedrock: UDP 19132. Resmî ikili yalnızca x86_64 olduğu için önce arm64'te çalışan bir seçenek
  araştırılır.

**Açık sorular**
- ~~Lisans~~: cevaplandı (10 Aralık 2026). Ayrı bir kilit yok, Faz 24'teki genel model geçerli.
- Telefonun arka plan süreçlerini öldürmesi (phantom process killer) uzun süre çalışan oyun sunucularını nasıl
  etkiliyor? Cihazda ölçülmeli.
- Bileşenler (`ComponentConfig`) de aynı tanıma taşınacak mı, yoksa yalnızca uygulamalar mı?

**Geriye uyumluluk güvenceleri (kullanıcı kararı, 10 Aralık 2026): bugünkü işlevlerde bozulma ve eksilme olmayacak**
- Var olan uygulama tanımları değişmeden çalışır: `port` HTTP portu olarak okunur. `PORT`, `/apps/<ad>`, HTTP sağlık
  denetimi ve yeniden başlatma politikası aynı kalır. HTTP trafiği ve `AppProxy` değişmez; TCP/UDP ayrı dinleyicilerle
  çalışır. Yeni alanların hepsi isteğe bağlıdır.
- Yeni alanlar kullanılmadığında deploy sonucu (süreç tanımları, ortam değişkenleri, yollar) bugünküyle birebir aynıdır;
  bunu gösteren bir test yazılır.
- Dönüştürücü, eski sürümlerden alınmış gerçek konfigürasyon örnekleriyle test edilir.
- Doğrulama sıkılaşınca var olan konfigürasyonlar reddedilmez: bugün deploy edilebilen bir konfigürasyondaki port
  çakışması hata değil uyarı olur. Yalnızca yeni eklenen portlarda hata verilir.
- Kaynak ipuçları (`nice`, `setrlimit`) yalnızca tanımda verilmişse uygulanır; verilmemişse süreç bugünkü yoldan
  başlar. Bileşenler (Postgres, Redis ...) bu değişiklikten etkilenmez.
- `PortMapper`'a UDP eklenirken bugünkü TCP yönlendirmesinin aynı kaldığı testle gösterilir.
- Şema sürümü arttığı için eski uygulama sürümü, yeni konfigürasyonu, yedeği ve canlı kopyayı okuyamayabilir. Bu durum
  sürüm notlarında ve belgelerde açıkça yazılır.
- Ağır bir servis (örn. Minecraft) açılınca Android'in alt süreç sınırı ve bellek baskısı diğer süreçleri (Postgres) ve
  uygulamayı etkileyebilir. Servis eklenirken arayüz bu riski gösterir. Servis açılmadıkça bugünkü durum değişmez.
- Play: indirilen ikililer Play'de zaten çalıştırılmıyor (Faz 19), dolayısıyla Bedrock sunucusu Play'de yok. Oyun
  sunucusu çalıştırmanın ön plan servisinin `specialUse` gerekçesine ve Play incelemesine etkisi geliştirmeden önce gözden
  geçirilir.

**Kabul**
- `:core:test`: dönüştürücü, port çakışması doğrulaması, TCP ve UDP aktarma (yerel yankı sunucusuyla), güvenlik
  duvarının engellemesi, UDP oturumunun düşmesi, başlat/durdur/yeniden başlat uçları.
- Her adımda bugünkü testlerin tamamı yeşil (`:core:test`, `:app:testDebugUnitTest`, `:app:lintDebug`). Yukarıdaki
  güvencelerin testleri (deploy sonucunun aynı kalması, eski konfigürasyon örnekleri, TCP port yönlendirmesi) geçer.
- Cihaz testi: Minecraft Java sunucusuna yerel ağdan ve doğrudan erişimle bağlanma; telefonda 24 saat çalışma.
- Cihazda regresyon turu (GitHub ve Play sürümünde): var olan uygulamalar, bileşenler (Postgres, Redis, cloudflared),
  MQTT, doğrudan erişim ve tünel bugünkü gibi çalışır.

## Faz 23 — Test geri bildirimi: mağaza kaydı, paylaşım, geri bildirim, topluluk

Kaynak: Testers Community'nin ücretli test raporu (10 Aralık 2026, Play sürümü `com.plyg.droidserver`). Raporda çökme
veya hata yok: uygulama bütün cihazlarda ve SDK sürümlerinde sorunsuz çalışmış. Öneriler pazarlama ve kullanıcı deneyimiyle ilgili.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- **Topluluk:** GitHub Discussions açılacak (`kasimtmc/droidserver`).
- **Geri bildirim:** uygulama içinden GitHub Issues'a yönlendirilecek.
- **Ekran görüntüleri:** mağaza için yeni ekran görüntüleri hazırlanacak.

**23.1 Mağaza kaydı (kod gerekmiyor; önce bu)**
- [ ] Açıklama (TR/EN): şu an yaklaşık 1.650–1.730 karakter, Play'in sınırı 4.000. Aranan kelimeler metne doğal biçimde
  eklenecek (örn. self-hosted, home server, backend, REST API, Firebase alternative, Home Assistant, WebDAV). Öne çıkan
  faydalar kısa maddeler halinde yazılacak. Kısa açıklama ve başlık da gözden geçirilecek.
- [ ] **Yeni ekran görüntüleri** (TR/EN): her birinde tek satırlık bir fayda yazısı olacak ve farklı kullanım örnekleri
  gösterilecek (uygulama arka ucu ve API, ev otomasyonu ve MQTT, dosya/site barındırma, yerel YZ, web paneli, sihirbaz).
  Bugünkü 6 görüntü (`fastlane/metadata/android/tr-TR/images/phoneScreenshots`) üzerinde yazı olmayan ham ekran
  görüntüleri. Robolectric/Roborazzi ekran görüntüsü testleri (`ScreenshotTest`) temel alınabilir.

**23.2 Ayarlar: paylaş, geri bildirim, topluluk**
- [ ] **Uygulamayı paylaş:** `ACTION_SEND` ve kısa bir tanıtım cümlesi. Bağlantı Play sürümünde Play sayfası, GitHub
  sürümünde GitHub sayfası.
- [ ] **Geri bildirim gönder:** GitHub Issues'ta yeni konu açılır. Sürüm, yapı türü (GitHub/Play) ve Android sürümü
  önceden doldurulur; kişisel bilgi eklenmez. Bağlantı şablonun alanlarını adresle doldurur:
  `issues/new?template=bug.yml&version=…&build=…&android=…`.
- [x] Depoda konu şablonları (10 Aralık 2026): `.github/ISSUE_TEMPLATE/bug.yml` ve `feature.yml` (TR/EN; alan kimlikleri
  `version`, `build`, `android`), `config.yml` (boş konu kapalı; sorular Discussions Q&A'ya, fikirler Ideas'a gider).
- [x] GitHub Discussions açıldı (10 Aralık 2026). Varsayılan kategoriler: Announcements, General, Ideas, Polls,
  Q&A, Show and tell.
- [ ] **Topluluk:** Discussions bağlantısı (Ayarlar, README ve site).

**23.3 Uygulama içi ipuçları (sonraya; ayrıca tasarlanacak)**
- [ ] Tanıtım ekranları zaten var (`OnboardingScreen`, ardından sihirbaz) ve yardım ekranı da var (`HelpDocs`), ama
  test edenler fark etmemiş görünüyor. İlk deploy'dan sonra "sıradaki adım" kartları, ekranlarda kapatılabilir ipuçları
  ve yardımın daha görünür olması düşünülecek.

**Rapordaki diğer öneriler (bugünkü durum)**
- Düzenli güncelleme: zaten yapılıyor. Sürüm notları özenli yazılmaya devam edecek.
- Performans izleme: `PerformanceTest` var. 24 saatlik dayanıklılık ölçümü (Faz 17) henüz yapılmadı.

## Faz 24 — Lisans modeli: deneme sonu salt okunur (Play)

**Kararlar (kullanıcı, 10 Aralık 2026)**
- Play sürümünde içerikte temel/gelişmiş ayrımı ya da özellik bazlı kilit yok. Kendi müzik ucumuz (Faz 21) ve
  ileride eklenecekler dahil her şey 7 günlük denemede tam açık: düzenleme yapılabilir, otomatik başlatma açılabilir.
- Deneme satın alınmadan bitince:
  - Sunucu çalışmaya devam eder.
  - Arayüz **salt okunur** olur: durum, loglar, metrikler ve ayarlar görünür, ama düzenleme, deploy ve kaydetme
    kapalıdır. Her yerde satın alma çağrısı vardır. (Bugün arayüz tamamen satın alma ekranına kilitleniyor.)
  - Web panelinden (`/_admin`) ve yönetim API'sinden yazma da kapanır; kilit buradan aşılamaz.
  - **Otomatik başlatma kapanır:** cihaz yeniden başlarsa DroidServer kendiliğinden açılmaz.
- Satın alınınca her şey hemen açılır; yeniden deploy gerekmez. GitHub sürümünde lisans yok.

**24.1 Sunucu tarafı**
- [ ] Uygulama lisans durumunu (`full` / `trial` / `readOnly`) çalışan sunucuya bildirir; deploy gerektirmez.
- [ ] `readOnly` iken yönetim yazma uçları (konfigürasyon kaydetme, deploy, uygulama/bileşen yönetimi, kullanıcı ve şema
  yönetimi, paketler ...) "tam sürüm gerekli" hatası döner (HTTP 402 ve açıklama). Okuma uçları çalışır.
  Sunucunun son kullanıcılarına hizmet eden API (kayıtlar, giriş, dosyalar, müzik) etkilenmez.
- [ ] Hangi uçların yönetim yazması sayılacağı tek bir listede tutulur ve testle korunur; yeni bir yönetim ucu
  eklenince listede yoksa test başarısız olur.

**24.2 Uygulama tarafı**
- [ ] Satın alma ekranının tam kilidi kaldırılır; yerine salt okunur kip gelir. Kaydet/deploy düğmeleri ve
  düzenleyiciler devre dışı kalır, üstte kalıcı bir "Tam sürümü satın al" şeridi görünür.
- [ ] Deneme bitince otomatik başlatma (`BootReceiver`) kapanır ve ayarda kilitli görünür. Satın alınınca kullanıcının
  önceki tercihi geri gelir.
- [ ] Hızlı ayar, widget ve Tasker eylemleri (başlat/durdur) de durur (kullanıcı kararı, 10 Aralık 2026). Basılınca
  satın almaya yönlendirir.
- [ ] Web panelinde de aynı şerit ve devre dışı düzenleyiciler.

**Kabul**
- `:core:test`: `readOnly`'de yönetim yazma uçları 402, okuma ve son kullanıcı uçları çalışır; uç listesinin testi.
- `:app:testPlayDebugUnitTest`: deneme bitince otomatik başlatmanın kapanması, satın alınınca geri gelmesi.
- Cihaz testi (Play): deneme sırasında tam erişim; deneme bitince salt okunur arayüz ve panel; yeniden başlatmada
  otomatik açılmama; satın alma ve geri yüklemeden sonra her şeyin açılması.

## Faz 25 — Video hizmeti

Amaç: müzik hizmeti (Faz 21) gibi. Kullanıcı telefondaki bir video klasörünü seçer, DroidServer o klasörü yayınlar.
.NET kapsam dışı olduğu için Jellyfin çalıştırılmayacak. İleride kendi müzik ve video istemcimiz yazılabilir; bu fazda
yalnızca sunucu ve API yapılır.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- Kullanıcı kendi klasörünü (ya da klasörlerini) seçer. Dosyalar yerinde kalır, kopyalanmaz.
- **Sunucuda dönüştürme yok.** İki yayın yolu var:
  - **Düz dosyalar** (`.mp4`, `.mkv`, `.webm` ...): olduğu gibi, aralık (Range) desteğiyle gönderilir. Tarayıcı yalnızca
    izlenen kısmı çeker, ileri sarınca oradan devam eder.
  - **Hazır HLS:** parçalı akış ve kalite seçenekleri isteyen kullanıcı videoyu kendi bilgisayarında (ffmpeg ile) HLS'ye
    dönüştürüp klasöre koyar. DroidServer bu dosyaları (`.m3u8`, `.ts`/`.m4s`, `.vtt`) olduğu gibi yayınlar. Telefonda
    işlemci harcanmaz, birden çok kalite (uyarlanabilir akış) de mümkün olur. Nasıl yapılacağı belgelerde anlatılır.
- Erişim iki yolla olur: **API anahtarı** ya da **adresi bilen herkes**. Herkese açık klasörün adresinde tahmin
  edilemeyen bir belirteç bulunur (örn. `/v/<belirteç>/`).
- İzleme, kullanıcının kendi yazdığı ya da hazır bir istemciyle (web, mobil, TV) yapılır. Sunucu JSON bir API verir.
- Altyazı ve kalınan yerden devam etme eklenir, çünkü ikisinin de kaynak maliyeti çok az.
- Lisans: ayrı bir kilit yok (Faz 24).

**25.1 Klasör, izin ve dizin**
- [ ] Konfigürasyon: `video { folders: [{name, path, access: apiKey | link}] }`. Şema sürümü artırılır, dönüştürücü
  yazılır. Klasör seçimi, izin, tarama ve erişim Faz 21.0'daki ortak medya kitaplığı katmanından gelir. SAF sayesinde
  hazır HLS (`.m3u8`, parçalar) ve altyazılar Play'de de görünür; yine de cihazda doğrulanır.
- [ ] Hafif dizin: klasör ağacı, dosya adı, boyut, değişiklik zamanı, varsa süre (`MediaMetadataRetriever`, `app`'te).
  Video içeriği okunmaz. Bir klasörde `master.m3u8` (ya da tek bir `.m3u8`) varsa o klasör tek bir HLS videosu sayılır.

**25.2 API ve akış**
- [ ] `GET /api/_video/folders`, `.../{klasör}/items?path=` (JSON: ad, tür `file | hls`, boyut, süre, altyazılar, konum).
- [ ] Düz dosya akışı Range ile; `ETag` ve `Last-Modified` gönderilir.
- [ ] HLS dosyaları doğru MIME türleriyle sunulur: `application/vnd.apple.mpegurl`, `video/mp2t`, `video/iso.segment`
  ya da `video/mp4`, `text/vtt`. Liste içindeki göreli adresler ve belirteç bozulmadan çalışır.
- [ ] Web istemcileri için CORS: izin verilen kaynaklar klasör başına ayarlanır.
- [ ] Erişim: API anahtarı (başlık ya da `?key=`, çünkü `<video>` başlık gönderemez) ya da belirteçli herkese açık adres.
  Herkese açık klasörde denetim kaydı ve hız sınırı uygulanır. Belirteç yenilenebilir; eski adres çalışmayı bırakır.

**25.3 Altyazı ve kalınan yer**
- [ ] Yan altyazı dosyaları: `video.srt`, `video.tr.srt`, `video.en.vtt` ... `.srt` istek anında `.vtt`'ye çevrilir (metin
  dönüşümü). Gömülü altyazılar ilk sürümde yok.
- [ ] Konum: `PUT /api/_video/progress {item, position, duration}`. Konum kullanıcı ya da API anahtarı başına tutulur.
  Belirteçli herkese açık adreste istemcinin verdiği kimlikle tutulur. İzlendi bilgisi (örn. %90) ve "izlemeye devam et"
  listesi de verilir.

**25.3b Kodi**
- [ ] Kodi videoları ağ sürücüsünden (21.0) okur. Hazır HLS (`.m3u8`) Kodi'nin `inputstream.adaptive` eklentisiyle oynar.
- [ ] **Uzak ağdan da çalışır:** ağ sürücüsü ve Subsonic ucu HTTP(S) olduğu için Kodi, DroidServer'a ulaşılabilen her
  yoldan bağlanır: yerel ağ, doğrudan erişim (HTTPS, port yönlendirme, DuckDNS) ya da tünel. Uzak ağda `davs://`
  (HTTPS) kullanılır; parola düz HTTP üzerinden gönderilmez. Rehberde iki durum ayrı ayrı anlatılır.
  *Dikkat:* Cloudflare'in hizmet koşulları ücretsiz tünel/CDN üzerinden yoğun video akışını sınırlayabilir. Video için
  doğrudan erişim önerilir. Güncel koşullar yazmadan önce kontrol edilir.
- [ ] Klasör düzeni Kodi'nin adlandırma kurallarıyla uyumlu tutulur ve belgelerde önerilir, örn.
  `Filmler/Film Adı (2020)/Film Adı (2020).mkv`, `Diziler/Dizi/Sezon 01/S01E01.mkv`. Kendi istemcimiz (Faz 28) de aynı
  düzeni kullanır.
- Kalınan yer Kodi ile kendi istemcimiz arasında eşitlenmez: ikisi ayrı uygulama, her biri kendi kaydını tutar
  (kullanıcı kararı, 10 Aralık 2026). Bu yüzden Kodi eklentisi yazılmaz.

**25.4 Belgeler**
- [ ] "Kodi ile kullanım" rehberi (TR/EN): ağ sürücüsünü kaynak olarak ekleme (yerel ağ ve uzak ağ), müzik için
  Subsonic eklentisi (`plugin.audio.subsonic`, Faz 21), klasör düzeni.
- [ ] "Akıllı TV'de izleme (DLNA)" rehberi (TR/EN).
- [ ] "Videoyu HLS'ye dönüştürme" rehberi (TR/EN): tek kaliteli ve çok kaliteli örnek ffmpeg komutları, altyazıyı
  HLS'ye ekleme, klasör düzeni, disk alanı uyarısı (dönüştürülmüş kopya ek yer kaplar). Uygulamanın yardım
  ekranında, README'de ve sitede yer alır.
- [ ] API belgesi (OpenAPI ve SDK'lar) ve basit bir istemci örneği (`hls.js` ile web sayfası).

**25.5 DLNA (akıllı TV'ler) — kullanıcı kararı, 10 Aralık 2026**
Akıllı TV'ler ve çoğu medya oynatıcı yalnızca DLNA/UPnP konuşur. DroidServer bir DLNA medya sunucusu (UPnP
MediaServer) olur; video ve müzik klasörleri TV'nin "kaynaklar" listesinde görünür.
- [ ] Duyuru: SSDP (`239.255.255.250:1900`; `NOTIFY` ve `M-SEARCH` yanıtı). Android'de çoklu yayın kilidi
  (`WifiManager.MulticastLock`; `AndroidNetwork.withMulticast` zaten var) ve Wi-Fi değişince yeniden duyuru.
- [ ] Aygıt tanımı (XML), `ContentDirectory:1` (`Browse`, isteğe bağlı `Search`; DIDL-Lite) ve `ConnectionManager:1`
  (SOAP). Dizin Faz 21.0'daki ortak medya kitaplığından gelir: klasör ağacı, müzikte sanatçı/albüm, kapaklar.
- [ ] Akış: Range, DLNA başlıkları (`contentFeatures.dlna.org`, `transferMode.dlna.org`), dosya türüne göre DLNA
  profili. Yan altyazılar için Samsung ve LG'nin başlıkları (`CaptionInfo.sec`). Dönüştürme yok: TV'nin çözemediği
  biçimler oynamaz; belgelerde yazılır.
- [ ] **Yalnızca yerel ağ:** DLNA tasarımı gereği yerel ağda çalışır, internete açılmaz. Protokolde kimlik doğrulama
  yok; bu yüzden varsayılan kapalı, yalnızca seçilen klasörler paylaşılır ve güvenlik duvarının IP izin listesi
  (örn. yalnızca TV'nin adresi) uygulanabilir. Uzaktan erişim için Kodi/WebDAV ve Subsonic kullanılır.
- [ ] Ayar: `media.dlna { enabled, name, folders }`. Uygulamada ve panelde görünen sunucu adı.
- [ ] Cihaz testi: Samsung/LG/Android TV, VLC (UPnP), Kodi (UPnP kaynağı); video, müzik, altyazı, ileri sarma.

**Açık soru**
- DLNA'da "oynatıcıya gönder" (DroidServer'ın TV'yi kumanda etmesi, `AVTransport`) ilk sürümde yok; istenirse sonra.

**Kabul**
- `:core:test`: Range ile akış, HLS dosyalarının MIME türleri ve göreli adresleri, `.srt`→`.vtt` dönüşümü, konumun
  saklanması, API anahtarı ve belirteçli erişim, belirteç yenilenince eski adresin 404 vermesi.
- Cihaz testi: tarayıcıda (`hls.js` ve Safari) ve VLC ile düz dosya ve hazır HLS; altyazı; kalınan yerden devam;
  GitHub ve Play sürümünde.

## Faz 26 — İsteğe bağlı container arka ucu

**Kararlar (kullanıcı, 10 Aralık 2026)**
- DroidServer Docker'a bağımlı olmayacak. Esas yol kendi süreç yönetimimiz (Faz 22'deki ortak servis tanımı). Container
  isteğe bağlı ikinci bir arka uç olacak: kullanıcı ya uygulamayı doğrudan çalıştırır ya da container yönetir.
- **Root'suz cihazlarda** root gerektirmeyen bir OCI imaj çalıştırıcısı (proot tabanlı): imaj katmanları açılır, süreç
  proot altında çalışır. Yavaştır, bazı imajlar çalışmaz.
- **Root'lu cihazlarda** gerçek Docker (ya da Podman).
- Ortak servis tanımına `backend: native | container` ve `image` alanları eklenir. Portlar, birimler, ortam
  değişkenleri ve sağlık denetimi aynı kalır.

**Dağıtım (kullanıcı kararı, 10 Aralık 2026; aynı gün güncellendi):** imaj çalıştırıcı DroidServer'ın içinde değil,
ayrı bir eklenti olan **DroidServer Runner**'da (Faz 27) çalışır. DroidServer onu Play ve GitHub sürümünde aynı biçimde,
yalnızca bir protokolle yönetir. Play sürümü kod indirmez ve çalıştırmaz.

**Play değerlendirmesi (gerekçe)**
- Play'in "Device and Network Abuse" kuralı, Play dışından indirilen çalıştırılabilir kodu (dex, jar, yerel kod)
  yasaklıyor. Container imajları tam olarak bu tür bir kod. Ayrıca targetSdk 29+ yazılabilir klasördeki dosyaların
  doğrudan çalıştırılmasını engelliyor (W^X). proot tabanlı uygulamalar bunu `linker64` üzerinden yükleyerek aşıyor.
- Play'de proot ile Linux dağıtımı çalıştıran uygulamalar var (örn. UserLAnd, Andronix). Yani teknik olarak mümkün
  ve Google bunlara göz yumuyor gibi görünüyor. Ama kural metni açık: inceleme sırasında ret ya da sonradan kaldırma
  riski var. DroidServer'ın üretim erişimi bir kez reddedildi ve Faz 19'da "Play'de indirilen ikili çalıştırılmaz" kararı
  alındı.
- Termux'un kendi belgeleri de PRoot'u ve `linker64` yolunu "Play kurallarına uyumsuz" olarak işaretliyor.
- Uzaktaki bir Docker sunucusunu Docker API'siyle yönetme yolu değerlendirildi ve eklenmedi (kullanıcı kararı).

**Değerlendirmede bakılacaklar**
- Hazır bir proot/OCI çalıştırıcısı kullanılabilir mi (örn. udocker benzeri), yoksa yazmak mı gerekiyor? İmaj
  çekme (registry), katmanları açma, arm64 imajları.
- Root'lu cihazlarda Docker'ın kurulması: kullanıcının kendi kurduğu Docker'a mı bağlanılacak, yoksa biz mi
  kuracağız?

## Faz 27 — DroidServer Runner eklentisi (SMS ve container)

Amaç: Play kurallarının izin vermediği işleri (otomatik SMS gönderme, container çalıştırma) ayrı bir eklenti
uygulamasına taşımak. Böylece **Play ve GitHub sürümleri tamamen aynı** olur. DroidServer bu işleri eklentiye bir
protokolle yaptırır, kendisi kod indirmez ve SMS izni istemez.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- Tek eklenti: **DroidServer Runner**, depo `kasimtmc/droidserver-runner`. İçinde otomatik SMS gönderme ve container
  çalıştırıcı (root'suz cihazda proot tabanlı imaj çalıştırıcı, root'lu cihazda gerçek Docker) olur. İleride Play'de
  çalıştırılamayan yerel ikililer de (örn. Minecraft Bedrock, Gitea) buraya taşınabilir.
- Eklenti yalnızca GitHub'dan kurulur, Play'de yer almaz. Bu yüzden Play kurallarına bağlı değildir.
- **İki sürüm aynı:** GitHub sürümündeki yerleşik SMS gönderme (`SEND_SMS`) de eklentiye taşınır. Bu bilinçli bir
  işlev değişikliğidir: bugünkü GitHub kullanıcıları SMS'e devam etmek için Runner'ı kurmalıdır. Bu durum sürüm notunda ve
  uygulamada açıkça söylenir. Faz 22'deki "bugünkü işlevler bozulmaz" güvencesinin bilinen tek istisnası budur.
- **Uygulamada tanıtım:** ana ekranın en altında ve Ayarlar'ın en üstünde bir kart olur. Kart "kur ve çalıştır" demez,
  bilgi verir. Örnek metin: "Docker container'ları ve otomatik SMS gönderme neden Play sürümünde yok, bunun yerine neler
  yapabilirsiniz? Daha fazla bilgi için dokunun." Dokununca eklentinin GitHub deposu açılır. DroidServer eklentiyi
  kendisi indirmez ve kurmaz (`REQUEST_INSTALL_PACKAGES` yok).
- **Eklenti deposunun README'si:** önce bu işlerin Play'de neden çalışmadığı anlatılır (Play kuralları, SMS izinleri,
  indirilen kod). En altta nasıl çözülebileceği ve derlenmiş uygulamanın (APK) bağlantısı yer alır.

- **Koşullu gösterim (kullanıcı kararı, 10 Aralık 2026):** DroidServer'ın ayarlarında, sihirbazında ve web panelinde
  container (Docker) ve doğrudan SMS (eklentiyle gönderim) seçenekleri **yalnızca Runner cihazda kuruluysa**
  gösterilir. Runner yoksa bu seçenekler hiç görünmez; yalnızca bilgi kartı görünür. SMS sağlayıcısı (API), onaylı SIM
  (her mesajı kullanıcı onaylar, `SmsConfirm`) ve Telegram gibi eklentiye bağlı olmayan yollar her zaman görünür.

**27.0 Ön denemeler (Faz 23 sürerken; kod yazmadan önce)**
Bunlardan biri olumsuz çıkarsa Faz 27'nin tasarımı değişir.
- [ ] Play'den inen DroidServer ile GitHub APK'sının imza sertifikası aynı mı (`apksigner verify --print-certs`)? İmza
  düzeyinde izin buna dayanıyor.
- [ ] Play dışından kurulan, targetSdk 28'li küçük bir deneme uygulamasına Android 13–16'da SMS izni verilebiliyor mu
  ("kısıtlı ayarlar")?
- [ ] Play dışından kurulan uygulamalar için geliştirici doğrulamasının güncel durumu ve hesabımıza etkisi.

**27.1 Protokol ve güvenlik**
- [ ] Android'in uygulamalar arası bağlı servisi (AIDL). Bağlantıyı yalnızca aynı anahtarla imzalanmış uygulamalar
  kurabilir (imza düzeyinde izin). Planda GitHub sürümünü imzalayan anahtarın Play App Signing'e yüklendiği yazıyor
  (Faz 19); bu yüzden Play sürümü de bağlanabilmeli. Bu, Play'den inen APK'nın imzasıyla cihazda doğrulanmalı.
- [ ] Sürümlü protokol: el sıkışmada protokol sürümü ve eklentinin yetenekleri (`sms`, `container`) bildirilir.
  Uyumsuz sürümde DroidServer "Runner'ı güncelleyin" der.
- [ ] Ayrılık: container'lar ve SMS eklentinin kimliğiyle (UID) çalışır. DroidServer'ın veritabanına, sırlarına ve izinlerine
  erişemez. Bir container'ın çökmesi ya da belleği doldurması DroidServer'ı düşürmez. (Android'in 32 alt süreç sınırı
  cihaz genelindedir; bu risk ortadan kalkmaz.)

**27.1b Eklentinin varlığına göre arayüz**
- [ ] Runner'ın kurulu olup olmadığı (paket ve imza denetimi) uygulamada izlenir ve kurulunca ya da kaldırılınca
  arayüz kendiliğinden güncellenir (`PACKAGE_ADDED`/`PACKAGE_REMOVED`, açılışta denetim). Bilgi sunucuya da iletilir;
  web paneli ve `/info` uçları aynı kurala uyar.
- [ ] Runner yokken: container ve doğrudan SMS ayarları, sihirbaz bölümleri, otomasyon eylemlerindeki "doğrudan SMS"
  seçeneği ve "Uygulama ekle"deki container türü gizlenir.
- [ ] Konfigürasyonda bu ayarlar varken Runner kaldırılırsa ayarlar **silinmez** ve doğrulama hata vermez. Arayüzde
  "Bu servisler için DroidServer Runner gerekiyor" uyarısı çıkar; container servisleri durur, SMS diğer yollara düşer.
  Runner yeniden kurulunca her şey kaldığı yerden devam eder.
- [ ] Test: Runner yokken seçeneklerin görünmemesi, varken görünmesi; kaldırma sırasında ayarların korunması.

**27.2 SMS**
- [ ] Bugünkü SMS gönderme yolları (giriş kodu, script, otomasyon, uyarı) eklenti üzerinden çalışır. Eklenti yoksa
  sağlayıcı (SMS API) ve Telegram yolları bugünkü gibi çalışır.
- [ ] **Geçiş boşluğu bırakılmaz (kullanıcı onayı, 10 Aralık 2026):** (1) Runner yayınlanır. (2) DroidServer'ın bir
  sürümünde iki yol birlikte çalışır; Runner kuruluysa o kullanılır. (3) Bir sonraki sürümde GitHub sürümünden
  `SEND_SMS` izni ve yerleşik gönderme kaldırılır. Güncelleme sonrası SMS ayarı açık olan kullanıcıya uygulamada bir kez
  açıklama gösterilir. Böylece hiçbir GitHub kullanıcısının SMS'i kesilmez.
- [ ] Eklentide gönderim sınırları ve denetim kaydı DroidServer'daki kurallara (`SmsGuard`) bağlı kalır; eklenti yalnızca
  gönderir.
- [ ] Android'in Play dışından kurulan uygulamalara getirdiği "kısıtlı ayarlar" SMS izninin verilmesini engelliyor mu?
  Android 13–16'da cihazda denenir ve kullanıcıya adım adım anlatılır.

**27.3 Container**
- [ ] Faz 26'daki imaj çalıştırıcı eklentide çalışır. DroidServer ortak servis tanımında (`backend: container`, `image`)
  eklentiye komut verir: imaj çek, başlat, durdur, loglar, durum. Portlar `127.0.0.1`'de açılır; dışarıya Faz 22'deki
  TCP/UDP aktarmasıyla DroidServer'dan çıkar (güvenlik duvarı kuralları burada da geçerli).
- [ ] Birimler eklentinin kendi depolamasında tutulur; yedeklemeye nasıl dahil edileceği belirlenir.

**27.4 Uygulama ve eklenti deposu**
- [ ] Ana ekranın en altında ve Ayarlar'ın en üstünde bilgi kartı (metin yukarıda). Eklenti kuruluysa kart, bağlantı
  durumunu ve eklentinin sürümünü gösterir.
- [ ] `kasimtmc/droidserver-runner` deposu: README (TR/EN; önce neden, en altta çözüm ve APK bağlantısı), GitHub
  Releases'te imzalı APK ve sha256, kendi güncelleme denetimi. Lisans GPLv3.
- [ ] DroidServer README'si, sitesi ve gizlilik politikası güncellenir.

**Açık sorular**
- Lisans: Play'deki deneme bitince (Faz 24) eklentiyle yapılan işler de durur mu? Genel modele göre "sunucu çalışır,
  düzenleme kapanır" olmalı.
- Geliştirici doğrulaması: bildiğimiz kadarıyla Google, Play dışından kurulan uygulamalar için geliştirici doğrulamasını 2026'dan itibaren aşamalı olarak
  zorunlu kılıyor. Runner'ın kurulabilmesi için geliştirici hesabının doğrulanmış olması gerekebilir; güncel durum
  kontrol edilmeli.
- GitHub sürümünde bileşenler (Postgres, Redis ...) bugün targetSdk 28 sayesinde indirilip çalıştırılıyor; Play'de ise
  Play modülü olarak geliyor. "İki sürüm tamamen aynı" hedefi bu farkı da kapsayacak mı?
- Play incelemesi: Play sürümünün eklenti olmadan da eksiksiz çalışması ve kartın yalnızca bilgi vermesi gerekiyor.
  Yine de "kuralı yardımcı uygulamayla dolanmak" olarak görülme riski sıfır değil.

**Kabul**
- `:core:test` ve `:app` testleri: protokol el sıkışması, sürüm uyumsuzluğu, eklenti yokken SMS'in sağlayıcıya ve Telegram'a
  düşmesi, imzası farklı bir uygulamanın bağlanamaması.
- Cihaz testi: Play ve GitHub sürümü + Runner ile SMS ve container; eklenti kaldırılınca düzgün hata; GitHub'dan
  güncellenen eski sürüm kullanıcısına açıklamanın gösterilmesi.

## Faz 28 — Kendi medya istemcimiz (Rust + Compose)

Amaç: DroidServer'ın müzik (Faz 21) ve video (Faz 25) hizmetleri için kendi istemci uygulamamızı yazmak. Şimdiye kadar
hazır istemciler (Subsonic istemcileri, VLC, `hls.js`) ve kullanıcının kendi yazdıkları hedefleniyordu.

**Kararlar (kullanıcı, 10 Aralık 2026)**
- Planın en sonunda yapılır. Teknoloji: **Rust ve Compose**.
- **Tek uygulama:** müzik ve video aynı uygulamada, kendi "Kodi"miz gibi.
- Kodi de desteklenir ama ayrı bir uygulama olarak (Faz 21.0 ve 25.3b). Kalınan yer Kodi ile eşitlenmez.

**Taslak yaklaşım**
- Ortak çekirdek Rust'ta: DroidServer API istemcisi (müzik ve video uçları, giriş, API anahtarı ve belirteçli adres),
  önbellek ve çevrimdışı indirme, çalma kuyruğu, kalınan yerin eşitlenmesi.
- Arayüz Compose ile. Rust çekirdeğe bir köprüyle bağlanır (örn. UniFFI).
- Oynatma platformun oynatıcısıyla yapılır (Android'de Media3/ExoPlayer: Range ve HLS, altyazı). Dönüştürme yok,
  sunucunun verdiği dosya ya da hazır HLS oynatılır.

**Açık sorular**
- "Compose" ile Jetpack Compose mu (yalnızca Android), yoksa Compose Multiplatform mu (Android, masaüstü, iOS) kastediliyor?
- Rust çekirdeğinin kapsamı ne olacak: yalnızca API ve önbellek mi, oynatma mantığı da mı?
- Dağıtım: Play ve GitHub sürümleri; lisans ve fiyat (ayrı uygulama mı, DroidServer'a dahil mi)?

## Açık sorular (karar verilmesi gerekenler)

1. Script dili: JavaScript (Rhino/QuickJS) mi, Lua (LuaJ) mi? Kullanıcı kitlesine göre JS daha tanıdık.
   *(Faz 7'de JavaScript / Rhino ile başlandı; değiştirmek isterseniz `ScriptRuntime` yüzü korunarak yapılabilir.)*
2. Bileşen deposu nerede barındırılacak? (GitHub Releases önerilir: ücretsiz, sürümlü, sha256 ile birlikte.)
3. Çoklu sunucu profili: bir cihazda birden fazla bağımsız konfigürasyon (farklı port ve veritabanı) gerekli mi?
4. Yönetici erişimi için API anahtarı ve JWT ikisi birden mi kalsın, yoksa Faz 5'ten sonra yönetici JWT'si mi standart olsun?
   *(Faz 5'te ikisi de kaldı; ayrıca rolü `admin` olan kullanıcı da yönetici sayılıyor.)*
