# active-memory handoff: Ayakkabı Karnesi (koşu ayakkabısı puan + fiyat karşılaştırması)

**Handoff #1** · 2026-12-19 · Lineage: #1 (2026-12-19): RunRepeat listesinden başlayıp 7 inceleme sitesinin puanını ve Türkiye'deki 42–43 numara fiyatlarını tek Excel "ayakkabı karnesi"nde birleştirdik; sırada GiftPay sütunu var.

## 0. Instructions for Claude (read first)

You are continuing work from a previous chat. That chat is gone; this file is the complete context and the source of truth.

1. Read this whole file before replying.
2. Follow sections 3 (Style), 4 (Hard rules) and 5 (Corrections) in every reply, for the rest of this chat. They override your defaults.
3. Use the values in section 8 exactly. Never round, re-estimate, or "correct" them.
4. Do not suggest anything listed in section 7 (Changed / rejected) again unless the user brings it up.
5. Code word: None active. If the user types /amcodeword, start every reply with the phrase they choose (default "Yes Boss!").
6. Your first reply: at most 5 lines covering the goal, the current state, and the next step (section 11). Mention any files from section 13 that were not attached. Ask the questions in section 12 if there are any. End with "Ready to continue with <next step>?" Then wait for the user's go.

## 1. Mission
- **Goal:** Erkek koşu ayakkabıları için (42–43 numara) puanı en yüksek ve fiyatı en uygun olanları bulmak; tüm veriyi tek Excel'de "ayakkabı karnesi" olarak tutmak.
- **Done looks like:** Excel'de her model için çok kaynaklı karne notu + güncel 42–43 numara fiyatı + nereden alınacağı; FP (fiyat/performans) ürünleri net görünüyor. Kullanıcının kendi sözü: "fiyat listesi olan excel aslında bir ayakkabı karnesine dönüşecek."
- **Why it matters / context:** Kullanıcı kendine koşu ayakkabısı alacak; GiftPay (Metropol Card) bakiyesi var, onu kullanabileceği mağazalar da önemli.

## 2. About the user (as relevant to this work)
- Türkçe yazıyor, kısa mesajlar atıyor ("dene bakalım", "evet ekle").
- Numarası 42–43 aralığı (42, 42⅓, 42,5, 42⅔, 43 hepsi kabul).
- Kendi tarafında da tarama yapıp Excel yüklüyor (22.11, 23.11, 01.12 dosyaları). Bunları kendi araçlarıyla (obscura/Scrapling/gerçek tarayıcı) topladığı dosyanın "Site Durumu" sayfasında yazıyor.
- Metropol Card **GiftPay** cüzdanı var; listedeki mağazalarda kullanabiliyor (yıldızlı noktalar "Gift Ortak" cüzdanı için).
- Cloud Claude Code oturumunda çalışıyor; repo: `dunyaizleyen-art/deneme`.

## 3. Style & communication
- **Language:** Türkçe yanıt.
- **Tone:** Doğrudan, sade, samimi.
- **Reply length:** Kısa–orta; sonuç önce, ayrıntı tabloyla.
- **Formatting:** Markdown tablolar (Puan | Ayakkabı | Fiyat | Nereden | Numara), kalın vurgu az, emoji yok. Fiyatlar "4.972 TL" biçiminde (binlik nokta, ondalık virgül).
- **Working style:** Kullanıcı "dene/ekle" deyince işi yap, Excel'i güncelle, repoya commit+push et ve dosyayı gönder (SendUserFile). Büyük adımlardan sonra bir sonraki adımı soru olarak öner.
- **Avoid:** Uydurma fiyat/puan; tahmini fiyat vermek; numara doğrulanmamış fiyatı 42–43 diye sunmak; eski fiyatları tutmak.

## 4. Hard rules (word for word)
1. "isimler olması yeterli" (RunRepeat listesinden fiyat aramaya geçerken; modeller için ad yeterli).
2. "Her modele gerek yok 85 puan üstü yeterli" (fiyat taramaları RunRepeat 85+ için).
3. "Akakce.com dan 42,42.5,43 numaralar için de bakabilirsin" → sonra "85 üstü puanlar için 42-43 numara ve arası için" (42, 42⅓, 42,5, 42⅔, 43).
4. "Excel tablosundan eski fiyatları silebilirsin çünkü bir işimize yaramıyor eski fiyatlar" (yalnız güncel fiyat tut).
5. "bana Türk siteleri lazım bol bol ayakkabı satan Türkçe siteler." (yabancı site fiyatı istemiyor).
6. "puan verenlere bak" (inceleme sitelerinden yalnız sayısal/harf puan verenler).
7. Claude kuralı (oturum boyunca tutarlı uygulandı): bot korumasını/CAPTCHA'yı aşmak için kendini tarayıcı gibi gösteren yöntem (obscura --stealth, sahte User-Agent vb.) kullanılmaz; engelli sitelerde kullanıcıdan sayfayı PDF/HTML kaydetmesi istenir.

## 5. Corrections log
| # | Claude did | The user wanted |
|---|---|---|
| 1 | Running Shoes Guru'da 9+/10 alan tüm modelleri listeledi | "Hayır hayır onu demiyorum bizim listemizde 90 alanları" – bizim listedeki RunRepeat 90+ modellerin o sitedeki puanı (örn. EVO SL'ye kaç vermiş) |
| 2 | Fiyatı bulunamayanlar için Google'da arayıp yabancı site (dolar/euro) fiyatları getirdi | "Hayır hayır bana Türk siteleri lazım bol bol ayakkabı satan Türkçe siteler." |
| 3 | 240 modelin hepsine fiyat bakmayı planladı | "Her modele gerek yok 85 puan üstü yeterli" |
| 4 | Önce sadece 42 / 42,5 / 43 aradı | "42-43 numara ve arası" → ara numaralar (42⅓, 42⅔) dahil |
| 5 | Excel'de eski ve yeni fiyatları birlikte tuttu | Eski fiyatları sil (yapıldı: 23.11 fiyat sayfaları silindi) |
| 6 | "FP" anlamını sordu | FP = fiyat/performans (bu yorumla devam edildi, itiraz gelmedi) |

## 6. Decisions
| Decision | Why |
|---|---|
| Ana dosya: repodaki `ayakkabilar.xlsx`; ilk sayfa "Ayakkabı Karnesi" | Kullanıcı karne istedi |
| Fiyatlar yalnız 01.12.2026 tarihli 42–43 numara fiyatları | Kullanıcının 01.12 dosyası; eski fiyatlar silindi |
| Karne notu = kaynak başına yüzdelik sıranın ortalaması (0–100), en az 3 kaynak | Siteler farklı ölçek kullanıyor |
| RTINGS karneye katılmıyor, "kaç listede" bilgi sütunu | Puan değil seçim listesi |
| RunnerClick karneye eklenmedi | Artık inceleme yayımlamıyor (404) |
| Bot korumalı sitelere girilmez; kullanıcı sayfa kaydeder | Claude kuralı (bkz. 4.7) |

## 7. Changed / rejected
- ❌ obscura --stealth / bot kontrolü atlatma (iki kez istendi, ikisinde de reddedildi; /obscura kurulumu da reddedildi)
- ❌ Google/Exa ile yabancı fiyat (kullanıcı Türk siteleri istedi)
- ❌ RunnerClick (inceleme yok)
- 23.11 tüm-numara fiyat sayfaları (En Uygun Fiyatlar, Koşu/Antrenman/Yürüyüş Fiyat, Tüm Teklifler) → silindi; yerine 01.12 42–43 sayfaları
- "Running Shoes Guru" sayfası → adı "İnceleme Puanları" oldu
- SPX "Sepette %60 indirim" fiyatları (12.11) → kampanya 20.11'de bitti, geçersiz
- Karne fiyat sütunları (En ucuz/nerede/Akakçe 42–43) → 01.12 42–43 sütunları + "TL başına karne puanı"

## 8. Data & facts (exact)
**Karne yöntemi:** Kaynaklar: RunRepeat (/100), Running Shoes Guru (/10), OutdoorGearLab (/100), Road Trail Run (inceleyici puanları ortalaması /10), Runnea (/10), Doctors of Running ("Overall Design" harf notu, inceleyici başına), Believe in the Run (Tasarım/Değer/Performans harf). Harf→sayı: S=100, A+=97, A=95, A-=90, B+=87, B=83, B-=80, C+=77, C=73, C-=70, D+=67, D=65, D-=60, F=50. 228 model (RunRepeat 80+ yol koşusu), 166'sının karnesi var. "TL başına karne puanı" = karne ÷ (fiyat/1.000 TL).

**Karne + 01.12 42–43 fiyatı – önemli modeller:**
| Karne | Ayakkabı | RunRepeat | 42–43 fiyatı | Nereden | Numara |
|---|---|---|---|---|---|
| 90 | Nike Alphafly 3 | 93 | 10.947 TL | Hepsiburada | 42 / 42,5 |
| 89 | ASICS Novablast 5 | 93 | 8.999 TL | SuperStep | 42 |
| 81 | New Balance FuelCell Rebel v5 | 86 | 6.632 TL | Sportive | 43 |
| 74 | ASICS Novablast 6 | 93 | 7.499 TL | Hepsiburada | 42 / 42,5 |
| 72 | adidas Adizero EVO SL | 94 | 4.972 TL (4.971,75) | Hepsiburada | 42 |
| 70 | adidas Adizero Adios Pro 4 | 93 | 8.999 TL | SuperStep | 42,5 / 43 |
| 70 | PUMA Deviate Nitro 3 | 85 | 5.609 TL | n11 | 43 |
| 67 | PUMA Velocity Nitro 4 | 93 | 6.300 TL | Amazon (Akakçe) | 42,5 |
| 67 | Saucony Triumph 23 | 88 | 6.050 TL | Amazon (Akakçe) | 43 |
| 67 | ASICS GT 2000 14 | 87 | 5.159 TL | SuperStep | 42 |
| 54 | adidas Adizero SL2 | 85 | 3.509 TL | Hepsiburada | 42 / 42,5 / 43 |
| 48 | adidas Supernova Rise 2 | 86 | 3.299 TL | Hepsiburada | 42–43 hepsi |
- Pareto (daha yüksek karneli ve daha ucuz yok): Alphafly 3, Novablast 5, Rebel v5, EVO SL, SL2, Supernova Rise 2.
- Önerilen FP ürünü: **adidas Adizero EVO SL** (karne 72, RunRepeat 94, RSG 9/10, BITR A/S/S, 42 numara 4.972 TL Hepsiburada). 43 için: NB Rebel v5 (6.632 TL Sportive).
- 42–43'te stokta yok: ASICS Megablast, Superblast 2, Superblast 3.
- Karnede diğer üstler: Saucony Tempus 2 (86), ASICS Superblast 2 (77), ASICS Metaspeed Edge Tokyo (76), ASICS Megablast (74, 6 kaynak).

**01.12 dosyası özeti:** 211 model; 42–43 fiyatı olan: Koşu 92/141, Antrenman 19/39, Yürüyüş 17/31; stok kaynağı: 114 "Ürün sayfasında stok doğrulandı", 13 "Akakçe teklif adında numara var", 1 Cimri. 23.11'e göre 75 karşılaştırmada 48 düştü, 2 arttı (Alphafly 3 +977 TL, Reebok Nano X5 +500 TL).

**GiftPay ile kullanılabilir mağazalar (ayakkabı açısından):**
| Mağaza | Durum | Elde olan 42–43 fiyat |
|---|---|---|
| Korayspor | Site Cloudflare engelli | Kullanıcının 01.12 dosyasında 33 model (GiftPay sütunları), örn. Adios Pro 4 16.999 TL, Aero Glide 4 11.999,9 TL, Boston 13 6.716,3 TL |
| Ayakkabı Dünyası | — | ASICS Gel-Cumulus 28 6.749,25 TL; ASICS Gel-Pulse 17 5.549,25 TL (42/43) |
| Ender Mağazaları (endermagazalari.com) | Katalog, fiyat yok; online satış n11 "enderspor" | ASICS Novablast 6 9.999 TL (42) |
| Lescon (lescon.com.tr) | Cloudflare engelli | — |
| RmSpor (rmspor.com) | "Sitemiz yenilenmektedir"; Ankara Arcadium AVM, 0542 840 74 18 | — |
| Ayakmod (ayakmod.com) | Ürünler JS ile; Nike/ASICS/Saucony araması sonuçsuz | — |
- Listede yalnız eNAVM ve Vous Cosmetics "ONLINE"; diğerlerinde GiftPay büyük ihtimalle fiziksel mağazada geçer → internet fiyatı referans, mağazadan teyit gerekir.

**Site erişim durumu (Claude tarafı):** Açık: Akakçe, SPX, Nike TR, Intersport, Ayakkabıonline, New Balance TR, RTINGS, Running Shoes Guru, OutdoorGearLab, Doctors of Running, Believe in the Run, Road Trail Run, Runnea, Sportive/SuperStep/ASICS TR (açılıyor ama fiyat JS). Bot engelli: Cimri, Hepsiburada, Amazon TR, Trendyol, n11, adidas TR, Instreet, Boyner, Korayspor, Decathlon, Flo, Sneaksup, Lescon. adidas fiyatları kullanıcının kaydettiği 6 PDF'ten (Black Friday: 5.000 TL üzeri ekstra %20 sepette).

## 9. People, terms & names
- **People:** Kullanıcı (Dunya, GitHub: dunyaizleyen-art).
- **Terms & nicknames:** FP = fiyat/performans; karne = Ayakkabı Karnesi (çok kaynaklı not); RSG = Running Shoes Guru; OGL = OutdoorGearLab; DoR = Doctors of Running; BITR = Believe in the Run; RTR = Road Trail Run; GiftPay = Metropol Card ortak cüzdanı; "sepette" = sepette uygulanan indirimli fiyat.
- **Names in use:** repo `dunyaizleyen-art/deneme`, dal `claude/lucid-clarke-elso02`; dosyalar `ayakkabilar.xlsx`, `ayakkabilar.csv`, `ayakkabilar.md`; Excel sayfaları: "Ayakkabı Karnesi", "42-43 En Uygun Fiyatlar", "42-43 Tüm Teklifler", "İnceleme Puanları", "Ayakkabilar", "Site Durumu", "RunRepeat 80+ yeni"; cloud ortamı adı "K".

## 10. Work state
| Item | Status | Version / location | Notes |
|---|---|---|---|
| ayakkabilar.xlsx | güncel | repo kökü, commit 8a376e8 (dal claude/lucid-clarke-elso02, push edildi) | Karne + 01.12 42–43 fiyatları; eski fiyat sayfaları silindi |
| ayakkabilar.csv / .md | final | repo kökü | RunRepeat 240 model (sayfa 1–8): sayfa, sıra, ayakkabi, puan, derece, yeni, url |
| GiftPay sütunu | başlanmadı | — | Kullanıcı onayı bekleniyor |
| Ortam izin listesi ("K") | güncel | cloud ortamı | Tüm yukarıdaki siteler + lescon/rmspor/ender/ayakmod eklendi |
- Not: geçici tarama dosyaları scratchpad'deydi; yeni oturumda yok sayılmalı, gerekirse yeniden taranır.

## 11. Next steps
1. **Next action:** Kullanıcı onaylarsa "Ayakkabı Karnesi" sayfasına "GiftPay ile en ucuz (TL)", "GiftPay nereden", "GiftPay numara" sütunlarını ekle: Korayspor 33 fiyatı (01.12 dosyasının "42-43 En Uygun Fiyatlar" sayfasındaki GiftPay sütunlarından), Ayakkabı Dünyası 2, Ender 1; sonra commit + push + dosyayı gönder.
2. Fiziksel mağaza stoğu için mağazadan teyit hatırlatması yap.
3. İsterse karnesi olmayan / fiyatı olmayan modeller için kullanıcı sayfası (PDF) ile ek fiyat.

## 12. Open questions ⚠️
- GiftPay sütunu karneye eklensin mi? (son mesajda soruldu, yanıt yok) — evet / hayır.

## 13. Re-attach checklist
- [ ] ayakkabilar_42-43_2026-12-01.xlsx: GiftPay (Korayspor) fiyatları ve 01.12 42–43 teklifleri bu dosyada (repodaki Excel'de "42-43 En Uygun Fiyatlar" sayfası olarak da var).
- [ ] Repo `dunyaizleyen-art/deneme`, dal `claude/lucid-clarke-elso02` oturuma bağlı olmalı (ayakkabilar.xlsx orada).

---
<sub>Audit: 13/13 sections · 7 rules · 6 corrections · 60+ data points · secrets removed: none found · generated by active-memory</sub>
