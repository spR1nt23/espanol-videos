# Español en 7 días – Günlük görev (adım adım)

Bu dosya, her gün çalışan zamanlanmış görevin talimatıdır. Görev yeni bir oturumda başlar, önceki sohbeti bilmez.
Kullanıcıyla Türkçe konuş. Kullanıcı genelde ortada olmaz: soru sorma, makul kararı ver, sonunda kısa özet gönder.

## Yetkiler
- Serbest: video üretimi, yükleme, başlık, açıklama, hashtag, yayın saati.
- YAPMA (kullanıcıya bırak): video silme/gizleme, kanal adı/logo/ayar, para kazanma, yorumlara cevap.

## 0. Kurulum (çalışma alanı boşsa)
- Repo: `spR1nt23/espanol-videos` → add_repo (access: push) → `git clone --depth 1` → /home/claude/espanol-videos
- `pip install --break-system-packages piper-tts sherpa-onnx soundfile numpy pillow openpyxl`
- Modeller (huggingface kapalı olabilir, GitHub'dan al) → /home/claude/models altına `tar xjf`:
  - https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-es_MX-claude-high.tar.bz2
  - https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-tr_TR-fahrettin-medium.tar.bz2
  - https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2
- Yazı tipleri → /home/claude/assets: raw.githubusercontent.com/google/fonts/main/ofl/poppins/Poppins-{Bold,ExtraBold,SemiBold}.ttf
  ve ofl/inter/Inter%5Bopsz,wght%5D.ttf (Inter.ttf adıyla kaydet). Emoji: /usr/share/fonts/truetype/noto/NotoColorEmoji.ttf
- `cp uretim/render.py uretim/tts.py /home/claude/`

## 1. Cümleleri seç (5 adet)
- Duygusal / ilişki temalı, kısa Türkçe cümleler. `kullanilan_cumleler.txt` içindekileri TEKRAR KULLANMA.
- İspanyolca: doğal, Latin Amerika İspanyolcası. Okunuş Türkçe harflerle, vurgulu hece BÜYÜK: örn. `te ne-se-Sİ-to`.
- Ses motoru tek başına "Te amo", "Te extraño", "¿Qué haces?" okuyamıyor. Çok kısa ifadeleri uzat ("Yo te amo").
- Her cümleyi tts.py `say()` ile üret, `transcribe(...,'es')` ile kontrol et. Yanlış okunanı değiştir.
- `uretim/gun_<YYYY-MM-DD>.json` yaz (örnek: uretim/gun_2026-11-09.json). Alanlar: slug (01_.. 05_), tr, es, es_say, okunus, emoji, hue, konu (cümlenin boşluksuz küçük harfli yazılışı), saat.

## 2. Üret ve kontrol et
- `python3 render.py uretim/gun_<tarih>.json out_<tarih>` (1080x1920, 30fps, 16-20 sn, -14 LUFS)
- Her videodan 3 kare al (ffmpeg -ss 1.8 / 8.5 / son), bir kontrol sayfası yap ve BAK: yazı taşması, üst üste binme olmasın.

## 3. GitHub'a koy
- `videos/<YYYY-MM-DD>/TR_<GGAyy>_<slug>.mp4` (örn. TR_10Kas_01_...). `kullanilan_cumleler.txt` sonuna yeni cümleleri ekle.
- commit (sonuna session satırları) → `git push origin HEAD:main`

## 4. YouTube'a yükle (uygulamadaki tarayıcı: mcp__remote-devices__Claude_Browser__*)
- Önce built-in-browser skill'ini yükle. Sekme genişliğini `resize_window 1280x900` yap (bitince preset desktop).
- KANAL KONTROLÜ: https://studio.youtube.com/channel/UCBz_EV9wokexxWVS-9Zyudw/videos/short açılmalı.
  403 "Oops" çıkarsa başka hesaptasın: studio.youtube.com → `#avatar-btn` tıkla → "Hesap değiştir/Switch account" →
  `ytd-account-item-renderer` içinden "Español en 7 días" → tıkla. Tekrar kontrol et.
- HER VİDEO İÇİN TEK TEK (asla hepsini birden verme, günlük sınıra sayılıyor):
  1. https://studio.youtube.com/channel/UCBz_EV9wokexxWVS-9Zyudw/videos/upload?d=ud aç, 4 sn bekle.
  2. JS: raw.githubusercontent.com/spR1nt23/espanol-videos/main/videos/<tarih>/<dosya> → fetch → blob →
     `new File([b],dosya,{type:'video/mp4'})` → DataTransfer → `input[type=file]`.files → change olayı. 6 sn bekle, sayfadan AYRILMA.
  3. Başlık: `ytcp-uploads-dialog #title-textarea #textbox` focus + execCommand('selectAll') → computer type.
     `“<Türkçe cümle>” İspanyolca nasıl denir? #ispanyolca #shorts ` (sonda boşluk)
  4. Açıklama (`#description-textarea #textbox`, aynı yöntem):
     `“<cümle>” İspanyolca nasıl denir? <İspanyolca>. (<okunuş>) Bildiysen yorumlara yaz! Her gün yeni bir İspanyolca cümle için takip et. #ispanyolca #ispanyolcaöğren #ispanyolcaöğreniyorum #ispanyolcakelimeler #<konu> #yabancıdil #dilöğrenme #dilöğreniyorum #español #aprenderespañol #learnspanish #keşfet #shorts `
     (sondaki boşluk "#shortstory" otomatik tamamlamasını engeller). ESCAPE'E BASMA, pencereyi kapatır.
  5. `tp-yt-paper-radio-button[name=VIDEO_MADE_FOR_KIDS_NOT_MFK]` JS click → aria-checked "true" olmalı.
  6. `#next-button` x3 (1.5 sn arayla) → `#second-container-expand-button` → `#datepicker-trigger` →
     açılan input focus+select → type "10 Kas 2026" + Enter → `#time-of-day-container input` focus+select → "18:00" + Enter.
     Saat dilimi GMT+3. Saatler: 18:00, 19:30, 21:00, 22:00, 23:00. Geçmiş saate planlama: yerine en yakın ileri saatleri kullan.
  7. Tarih/saat doğrulanınca `#done-button` ("Planla"). `ytcp-video-share-dialog` "Video planlandı … <tarih saat>" yazmalı → "Kapat".
  8. "Günlük yükleme sınırına ulaşıldı" çıkarsa DUR: videoyu taslakta bırak, kullanıcıya bildir (kanalı telefonla doğrulaması gerekebilir).
- Sonunda Shorts listesini oku: 5 videonun "Planlandı" ve açıklamalarının dolu olduğunu kontrol et.

## 5. Kayıt
- Kullanıcının bilgisayarındaki `C:\Users\user\OneDrive\Desktop\ispanyolca\Espanol_en_7_dias_Yayin_Takvimi.xlsx`:
  device_stage_files → openpyxl ile yeni 5 satır (tarih, saat, cümleler, dosya, başlık, açıklama, "Planlandı", link) +
  son günlerin izlenme sayıları (Shorts listesinden) → device_commit_files (expectedMtimeMs ile).
- `DEVAM_NOTU.txt` içindeki "BEKLEYEN İŞ" kısmını güncelle.
- Repoya `gun_<tarih>.json` ve güncel `kullanilan_cumleler.txt` push'la.

## 6. Özet
- Kullanıcıya kısa Türkçe özet: 5 cümle + saatler + varsa sorun. En iyi giden videoyu ve izlenme eğilimini 1 cümleyle söyle.

## Notlar
- 12 Kas – ÇALIŞAN TAM AKIŞ (panel gizliyken):
  - Hesap menüsü JS click ile açılmıyorsa: resize_window preset desktop → read_page interactive → button "Account" ref → left_click → find "Hesap değiştir" → left_click → find "Español en 7 días" → left_click.
    (1280x900 emülasyonda bazı ref'ler (0,0)'a düşüyor; menü işlemlerinde emülasyonu kapat.)
  - Başlık: find "Videonuzu tanımlayan" → triple_click ref → JS activeElement.closest('#title-textarea') kontrol → selectAll + insertText.
  - Açıklama: find "İzleyicilere videonuzu" → scroll_to ref → left_click ref → aynı kontrol + insertText.
  - Saat: kutuya yazmak yerine JS ile `#time-of-day-container input` click → listede innerText==='21:00' olan öğeye JS click. (Yazınca 00:00'da kalabiliyor.)
  - 5 video (1'i önceki günden) sorunsuz yüklendi, sınır çıkmadı.
- EN GÜVENİLİR BAŞLIK/AÇIKLAMA YÖNTEMİ (10 Kas): computer type yerine JS ile `e.focus(); document.execCommand('selectAll'); document.execCommand('insertText', false, METIN)`.
  Taze yüklemede ilk adımda bazen tutmaz: önce `#step-badge-3` sonra `#step-badge-0` ile Ayrıntılar'a geri dönüp tekrar uygula, `innerText` ile doğrula.
- YÜKLEME BİTMEDEN SAYFADAN AYRILMA: `ytcp-video-upload-progress` içinde "Yükleme tamamlandı" yazana kadar bekle. Erken çıkarsan video
  "Yüklemeyi devam ettir" durumunda kalır ama YouTube bazen yine de tamamlayıp dosya adlı başlıkla planlar → kopya oluşur.
- Planla'dan sonra paylaşım penceresi çıkmayabilir; Shorts listesinden "Planlandı" olduğunu doğrula.
- Bilgisayar 14:55'te kapalıysa görev "device_absent" ile duraklar, bilgisayar açılınca hemen çalışır.
- Başlık için focus+selectAll bazen tüm sayfayı seçer (diyalog tam yüklenmeden). Yazmadan önce `window.getSelection().toString()` kontrol et; yanlışsa başlık kutusuna triple_click yapıp tekrar dene. Açıklama boşsa activeElement'in açıklama kutusu olduğunu doğrula.
- Önceki bir çalışma yarım kalmışsa (videos/<tarih> var ama Studio'da eksik), sadece eksikleri json'daki saatlerle yükle; 'TR 10Kas ..' gibi dosya adlı başlık görürsen o yarım kalmış bir yüklemedir, kullanıcıya bildir.
- Aynı tarayıcıyı başka sohbetler de kullanıyor ve kanal değiştirebiliyor. Her yüklemeden önce kanal kimliğini kontrol et.
- 9 Kas itibarıyla izlenmeler: "Seni çok özledim" 103, "Adın ne?" 23, diğerleri 0-8. Duygusal tema henüz net kazanmadı; çeşitlilik dene (günlük ifadeler + duygusal karışık olabilir).
- 11 Kas notları:
  - JS `e.focus()` + insertText tek başına TUTMADI (tarayıcı paneli gizliyken odak gelmiyor). Çalışan yol: `find` ile kutunun ref'ini al →
    `computer triple_click ref` (başlık) / `left_click ref` (açıklama) → JS'te `document.activeElement.closest('#title-textarea'|'#description-textarea')`
    doğrula → `execCommand('selectAll')` + `execCommand('insertText',false,METIN)`. Koordinatla tıklama: açıklama kutusunun yeri değişebiliyor, hep ref kullan.
  - Tarih/saat: tarih kutusu ve saat kutusu için de `find "12 Kas 2026"` / `find "00:00"` → triple_click ref → type → Enter. Saat kutusu bazen odak almıyor
    (açılır liste açık kalıyor); yazmadan önce `document.activeElement.value` kontrol et, boşsa ekran görüntüsü alıp kutuya koordinatla triple_click yap.
  - Planla öncesi kontrol: "%3 kontrol ediliyor" telif kontrolüdür, yüklemeyle ilgisi yok; "Yükleme tamamlandı" görüldüyse Planla güvenli.
  - Sayfa yenilenince (upload?d=ud) window'a tanımlanan JS yardımcıları silinir; her videoda yeniden tanımla.
  - İspanyolca cümle ? veya ! ile bitiyorsa açıklamada sonuna nokta koyma ("¿Cómo te fue hoy? (KO-mo...)").
  - 11 Kas'ta 4. yüklemeden sonra "Günlük yükleme sınırına ulaşıldı" çıktı (önceki günlerde 5 sorunsuzdu). Kullanıcı telefonla doğrulama yapmadıysa
    günde 4 sınırı olabilir: kalan video ertesi gün ÖNCE yüklensin (önceki günün videos/<tarih> klasörüne bak).
- 11 Kas itibarıyla izlenmeler: "Neredesin?" 253 (1 günde!), "Beni özledin mi?" 111, "Seni çok özledim" 103, "Adın ne?" 27, "Hayatımın aşkısın" 24.
  Kısa soru cümleleri ve özlem teması öne çıkıyor.
- 9 Ara: render.py panel yönlendirmesine göre güncellendi: önce Türkçe cümle büyük → "İspanyolcası?" + 1 sn bekleme → cevap (normal) → yavaş → heceleme (hece kutucukları) → bir kez daha → "Sıra sende" → "Sen bunu nasıl derdin? Yoruma yaz!". Süre 20-25 sn.
  En iyi gidenler kısa, karşıya doğrudan söylenen günlük/aşk cümleleri ("Elimi tut" 3200, "Beni bekle" 769); uzun/klişe duygusal cümlelerden kaçın.
- 12 Ara: konu çeşitlendirildi (günlük/seyahat/aşk/komik): Acıktım, Hesap lütfen, Benimle çıkar mısın?, Çok utandım (dikkat: "embarazada" = hamile!), Tuvalet nerede?. "¿Me trae la cuenta?" TTS'te bozuk okundu → "La cuenta, por favor" kullanıldı.
- 13 Ara: seri devam (komik/flört/seyahat/günlük): Çok sıcakladım ("Estoy caliente" deme!), Numaranı verir misin?, Yardım eder misin?, Sanırım kayboldum, Pardon anlamadım. Videolar 21-23 sn.
- 14 Ara: seri devam (komik/flört/seyahat/günlük): Çok heyecanlıyım ("Estoy excitado" deme!), Bu akşam boş musun?, Havalimanına nasıl giderim?, Pardon geç kaldım, Daha yavaş konuşur musun?. render.py: Türkçe başlık 2 satıra taşınca cevap kartı ve "Sıra sende" bloğu otomatik aşağı kayıyor (üst üste binme düzeltildi). Videolar 23-25 sn.
- 15 Ara: seri devam (komik/flört/seyahat/günlük): Burada çok üşüyorum ("Estoy frío" deme!), Benimle yemek yer misin?, Bir bardak su alabilir miyim?, Hiç fikrim yok, Kafam karıştı ("Estoy constipado" = nezleyim!). TTS cümle sonundaki "frío"yu bozuk okuyor ("frilo") → "Tengo mucho frío aquí" kullanıldı. Videolar 21-24 sn.
- 19 Ara: seri devam (komik/flört/seyahat/günlük): Çok yoruldum ("Estoy casado" deme = evliyim!), Tanıştığımıza memnun oldum, Bir bilet lütfen, Bugün hava çok güzel, Sadece şaka yapıyorum. Hepsi TTS'te ilk denemede doğru okundu. Videolar 22-24 sn.
- 20 Ara: seri devam (komik/flört/seyahat/günlük/aşk): Çok sıkıldım ("Soy aburrido" deme = sıkıcı biriyim!), Bir daha görüşelim mi?, Otel nerede?, Hafta sonun nasıldı?, Beni hep güldürüyorsun. Hepsi TTS'te ilk denemede doğru okundu. Videolar 21-24 sn.
- 21 Ara: seri devam (flört/komik-seyahat/günlük/aşk): Sevgilin var mı?, Çıkış nerede? ("éxito" deme = başarı!), Kartla ödeyebilir miyim?, Ne demek istiyorsun?, Bugün beni mutlu ettin. Hepsi TTS'te ilk denemede doğru okundu. Videolar 21-23 sn.
- 26 Ara: seri devam (komik/flört/seyahat/günlük/aşk): Artık hazırım ("Soy listo" = zekiyim!), Seni nereden tanıyorum?, Fotoğrafımı çeker misin?, Merak etme, Yanıma oturur musun?. TTS: tek başına "Hazırım" ve "Yanıma otur" bozuk okunuyor, "wifi" de güvenilmez; Türkçe sesi de transcribe ile kontrol et. render.py: ilk karede cümle görünüyor, heceler kelime başından satıra bölünüyor, isteğe bağlı "ipucu" alanı (\n ile 2 satır) sarı uyarı kutusu gösteriyor. Videolar 21-23 sn.
- 27 Ara: seri devam (komik/flört/seyahat/günlük/aşk): Çorba istiyorum ("sopa" = çorba!), Çok yakışıklısın (kadına "guapa"), Tren ne zaman geliyor?, Benimle dalga mı geçiyorsun? (deyim: "tomar el pelo"), İyi ki varsın. TTS her üretimde biraz farklı okuyor: her klibi transcribe ile kontrol et, tutmazsa yeniden üret ("İspanyolcası?" ve "Yoruma yaz!" bazen bozuk çıkıyor). Bozuk okunanlar: "Taksi çağırır mısın", "Bavulumu bulamıyorum", "Geri dön", "¿A qué hora cierran?". render.py: İspanyolca cevap 3 satıra taşınca yazı küçülüyor, ipucu kutusu ekrandan taşmıyor. Videolar 21-24 sn.
- 28 Ara: seri devam (seyahat-komik/flört/günlük/aşk): İki kişilik bir masa lütfen ("masa" = hamur!), Bana mı bakıyorsun?, Eve gidiyorum, Çok uykum var ("Me muero de sueño"), Sana bayılıyorum. TTS'te güvenilmez: "¿Me guiñaste el ojo?", "Hueles muy bien", "Tengo mucho sueño" ("muchos sueños" duyuluyor), Türkçe "Uykum var", "Instagram'ın var mı", "Bana göz mü kırptın". Kapanış sesi "Yoruma, yaz." (virgüllü) yazılınca düzgün okunuyor, render.py buna göre güncellendi. Videolar 21-27 sn.
- 29 Ara: seri devam (komik/flört/seyahat/günlük-yılbaşı/aşk): Tereyağı istiyorum ("burro" = eşek!), Yine mi sen?, Bu çok pahalı! ("carro" = araba), Mutlu yıllar! ("ano" ayıp kelime), Gözüm sadece sende. TTS: "Feliz año nuevo" "Feliz taño" okunuyor → es_say "¡Feliz, año nuevo!" (virgüllü) düzgün. Türkçede güvenilmez: "Tereyağı var mı?", "Şarjım bitti". render.py: Türkçe cümle ?/! ile bitiyorsa sona nokta eklenmiyor; isteğe bağlı "tr_say" alanı var. Videolar 21-25 sn.

- 30 Ara: seri devam (komik/flört/seyahat/günlük-yılbaşı/aşk): Bir salata lütfen ("salada" = tuzlu!), Beni mi takip ediyorsun?, Sabun nerede? ("jamón" = jambon), Yılbaşında ne yapacaksın? ("Nochevieja"), Bana öyle bakma. TTS'te güvenilmez: "¿Estás celoso?" (sondaki s düşüyor), Türkçe "Salata istiyorum", "Kıskandın mı?". "No me mires así" yavaş hızda bazen "mides" duyuluyor, yeniden üretince düzeliyor. Videolar 21-25 sn.

- 31 Ara: seri devam (yılbaşı-komik/flört/seyahat/yılbaşı/aşk): Haydi, şerefe! ("¡Salud!" hapşırınca da denir), Kiminle geldin? ("Vine solo/sola"), Otobüse bineceğim (Meksika'da "coger" deme = ayıp!), Yeni yıl dileğin ne? (12 üzüm geleneği), Keşke burada olsan ("Ojalá" ~ inşallah). TTS'te güvenilmez: tek başına "Şerefe!", "üzüm" geçen Türkçe cümleler ("özüm/yüzüm" duyuluyor), "las uvas" ("las subas" duyuluyor; "las doce uvas" düzgün). "Otobüse bineceğim" 8. denemede tuttu. En iyisi: klipleri önce üretip doğrula, render'da aynı dosyaları kullan (yeniden üretme). Videolar 21-25 sn.


- 1 Oca: seri devam (komik/flört/seyahat/yılbaşı/aşk): Başım ağrıyor (Meksika: "Estoy crudo" = akşamdan kalmayım), Seni öpebilir miyim?, Pasaportumu kaybettim ("Me perdí" = kayboldum), Yeni yıla nasıl girdin? (sarı iç çamaşırı = para), İyi ki seninle tanıştım. TTS: "İyi ki tanıştık" sonu yutuluyor ("tanışt"); cümle başındaki "Perdí" birkaç deneme istiyor, "Perdí el pasaporte" hiç tutmadı. Klipler önce üretilip farklı sessizlik/ses düzeyiyle 4 kez transcribe edildi, render aynı dosyaları kullandı. Videolar 21-27 sn.

- 2 Oca: seri devam (komik/flört/seyahat/günlük/aşk): Balık yemek istiyorum ("pez" = denizdeki, "pescado" = tabaktaki), Seninle şansım var mı? ("chance" = Latin Amerika), Acısız olsun lütfen ("Me pica" = kaşınıyor!), Bugün çalışmıyorum (cumartesi), Beni de götür ("Llámame" = beni ara!). TTS: "Llévame a casa" hiç tutmadı ("la casa" duyuluyor) → "Llévame contigo" kullanıldı. Cevap 3 satır + okunuş 2 satır olunca ("¿Tengo una oportunidad contigo?") ipucu kutusu ekrandan taşıyor: cevabı kısa tut. render.py: KLIP_HAZIR=1 ile work/<slug>/ altındaki doğrulanmış klipler yeniden üretilmeden kullanılır. Videolar 20-26 sn.

- 3 Oca: seri devam (komik/flört/seyahat/günlük/aşk): Çikolatalı pasta istiyorum ("pasta" = makarna!), Sinemaya gidelim mi? ("¡Vamos!" = Hadi!), Sağa dönün lütfen ("derecho" = dümdüz!), Yarın pazartesi (pazar akşamı; "la mañana" = sabah), Seni affediyorum ("Perdóname" = affet beni). TTS'te güvenilmez: Türkçe "Sağa dön" ("sadım" duyuluyor; "Sağa dönün lütfen" 2. denemede tuttu), İspanyolca cümle başında "Gira/Gire" yavaş hızda ("tira/quire" duyuluyor) → "A la derecha, por favor" kullanıldı. Sabit klipler (isp, sira, yorum) bir videoda doğrulanınca diğerlerine kopyalanabilir. Videolar 20-24 sn.
