# Tarama talimatı: Karnedeki 166 ayakkabı, 42–43 numara fiyatları

Bu dosyayı masaüstündeki Claude Code oturumuna yapıştır ya da ekle. Talimat Claude içindir.

## Görev

`karne166.json` dosyasındaki 166 ayakkabının (Ayakkabı Karnesi'nde karne notu olanlar) güncel 42–43 numara fiyatlarını Türk sitelerinden topla. Sonucu tek bir Excel ve CSV dosyasına yaz. Dosya, repo `dunyaizleyen-art/deneme` (dal `claude/lucid-clarke-elso02`) içinde. Repoyu indir ya da dosyayı GitHub'dan al. 166 modelin 123'ü RunRepeat 85+ (19.12'de tarandı), 43'ü RunRepeat 80–84 (19.12'de hiç taranmadı).

## Site sırası (kullanıcının sırası)

1. **Akakçe**: düz HTTP. 2 işçi, istekler arasında 2,5 sn bekle, boş sayfa gelirse 15/30/45 sn bekleyip yeniden dene (`akakce_onar.py` yöntemi). Teklif adında numara geçen teklifleri al (Amazon, n11, Flo vb. teklifler buradan gelir).
2. **Cimri**: yalnız Chrome'da (Claude in Chrome). `/spor-ayakkabi?q=` araması, sayfa içi fetch, tek işçi, 1,5 sn ara, 429 gelirse 30 sn × n bekle. `/arama` adresini kullanma (Cloudflare). Kullanıcının Chrome'unda Cimri açık olmalı.
3. **Amazon**: yalnız Akakçe ve Cimri'deki Amazon teklifleri üzerinden. amazon.com.tr'yi doğrudan açma (kullanıcı kuralı: "Amazon'u atla"; Chrome eklentisi engelliyor, obscura güvenilmez çıktı).
4. **Hepsiburada**: arama ve ürün sayfasında 42–43 stoğunu doğrula. "Premium ile", "Sepete özel" ve "Kupon" fiyatlarını Koşul notuyla yaz.
5. **n11**: ürün sayfasında numara stoğunu doğrula. Satıcı adını yaz (ör. "n11 / yalispor").
6. **Daha önce en ucuz çıkan siteler**: SuperStep (düz HTTP), Trendyol, Sportive, Intersport, Korayspor (düz HTTP). 19.12 sayımı: Hepsiburada 43, SuperStep 28, Trendyol 25, Sportive 8 kez en ucuzdu.

Hız merdiveni: önce düz HTTP, olmazsa obscura, en son Chrome. Mağaza siteleri paralel taranabilir ("aşırı istek" kuralı yalnız hesaplı sitelerde geçerli).

## Kurallar (atlanmaz)

- Yalnız 42, 42⅓, 42,5, 42⅔, 43 numara. Numarası doğrulanmamış fiyatı yazma. Stokta olmayan numarayı yazma.
- Yalnız erkek veya unisex. Kadın, çocuk, GS ve farklı versiyonları (GTX, Trail, Remix, Plus, ATR, W vb.) ele. Model adı birebir eşleşmeli (ör. "Novablast 5" ile "Novablast 6" ayrı).
- Yalnız Türk siteleri, TL fiyat. Yabancı site fiyatı yok.
- CAPTCHA ya da bot doğrulaması çıkarsa çözme ve atlatma. Sahte User-Agent ya da gizlenme modu (`--stealth`) kullanma. Siteyi atla ve "Site durumu"na yaz; kullanıcı isterse sayfayı kendisi açar ya da kaydeder.
- Chrome izin istemlerini kullanıcı adına onaylama.
- Uydurma ya da tahmini fiyat yok. Bulunamayan model "bulunamadı" olarak kalır.
- Test çıktıları scratchpad'e. Hiçbir dosyayı sormadan silme.

## Çıktı

Yeni klasör: `masaüstü 2\ayakkabi_tarama\tazele_166_<tarih>\`. Eski klasörlerin üzerine yazma.

**Dosya:** `karne166_42-43_<tarih>.xlsx` (aynısı `.csv` olarak da). İki sayfa:

1. **Tüm teklifler**: her geçerli teklif bir satır. Sütunlar tam olarak:
   `Sıra | Ayakkabı | Fiyat (TL) | Nereden | Numara | Ürün adı | Link | Kaynak`
   - Sıra ve Ayakkabı: `karne166.json` içindeki gibi, değiştirme.
   - Nereden: "Akakçe → Hepsiburada", "Cimri → n11 / yalispor", "SuperStep" gibi.
   - Numara: "42 / 42,5" biçiminde, stokta olanlar.
   - Kaynak: "Ürün sayfasında stok doğrulandı", "Akakçe teklif adında numara var" ya da "Cimri teklifin numara alanı". Varsa sonuna " · Koşul: …" ekle (Premium, kupon, sepette).
2. **Site durumu**: site, yöntem, aranan model, fiyat bulunan model, engel varsa notu.

Fiyatlar sayı olarak yazılsın (3598.02), metin olarak değil.

## Bitince

- Kullanıcıya kısa bir özet tablo ver: kaç modelde 42–43 fiyatı bulundu, en çok hangi site en ucuz çıktı.
- Excel dosyasını bulut oturumuna eklesin diye kullanıcıya gönder. Bulut oturumu karneyi (`ayakkabilar.xlsx`) bu dosyayla güncelleyip push edecek.
- Chrome'da açılan Cimri sekmesini kapat.
