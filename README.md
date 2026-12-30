# Koşullu İfadeler Soru Seti - 9. Sınıf

**Ders:** Programlama Temelleri  
**Konu:** Karar Yapıları (Koşullu İfadeler)  
**Programlama Dili:** Python

## Soru 1 - Kütüphane İade Takibi

### a) Cevaplar

- 15: Teşekkürler, zamanında iade ettiniz.
- 16: 2 gün boyunca yeni kitap alamazsınız.
- 30: 30 gün boyunca yeni kitap alamazsınız.
- 31: Kütüphane sorumlusu ile görüşünüz.

### b) Açıklama

İlk if koşulu doğru olduğunda diğer koşullara bakılmaz. 10 sayısı 15'ten küçük olduğu için ilk koşul çalışır ve ikinci mesaj yazdırılmaz.

## Soru 2 - 3B Yazıcı Sıcaklık Kontrolü

### a) Akış Şeması

```mermaid
flowchart TD
    A([Başla]) --> B[/Sıcaklığı gir/]
    B --> C{Sıcaklık < 190 mı?}
    C -->|Evet| D[Isıtılıyor, bekleyiniz.]
    C -->|Hayır| E{Sıcaklık <= 220 mi?}
    E -->|Evet| F[Baskı başlatıldı.]
    E -->|Hayır| G[Aşırı ısınma! Yazıcı durduruldu.]
    D --> H[Kontrol tamamlandı.]
    F --> H
    G --> H
    H --> I([Bitir])
```

### b) Cevap

Kontrol tamamlandı mesajı bütün sıcaklık değerlerinde yazdırılır. Çünkü bu satır if ve elif yapısının dışında olduğu için her durumda çalışır.

## Soru 3 - Şehir İçi Ulaşım Kartı

### a) Cevaplar

1. `or`
2. `elif`
3. `==`
4. `else:`

### b) Açıklama

and kullanılırsa iki koşulun da doğru olması gerekir. Örneğin 5 yaşındaki bir yolcu 6'dan küçük olmasına rağmen 65 yaşından büyük olmadığı için ücretsiz ulaşım koşuluna giremez. Bu yüzden yanlış ücret hesaplanabilir.

## Soru 4 - Dönem Sonu Belgeleri

### a) Python Kodu

```python
ortalama = float(input("Ortalama: "))
devamsizlik = int(input("Devamsizlik: "))

if devamsizlik > 5:
    print("Belge verilmez.")
elif ortalama >= 85:
    print("Takdir Belgesi")
elif ortalama >= 70:
    print("Tesekkur Belgesi")
else:
    print("Belge verilmez.")
```

### b) Cevaplar

- Ortalama 85, devamsızlık 6: Belge verilmez.
- Ortalama 70, devamsızlık 5: Teşekkür Belgesi.

## Soru 5 - Sera İklimlendirme

### a) Hatalar ve Düzeltmeleri

| Satır | Hata | Doğru yazımı |
|---|---|---|
| 1 | Sıcaklık metin olarak alınıyor. | `int(input(...))` |
| 2 | İki nokta eksik. | `if sicaklik < 18:` |
| 4 | Karşılaştırma işareti yanlış. | `elif sicaklik <= 28:` |
| 5 | Girinti hatası var. | 4 boşluk içeriden yazılmalı. |
| 6 | else yanında koşul yazılmış. | `else:` |

Düzeltilmiş kod:

```python
sicaklik = int(input("Sera sicakligi: "))

if sicaklik < 18:
    print("Isitici acildi.")
elif sicaklik <= 28:
    print("Sicaklik ideal.")
else:
    print("Havalandirma acildi.")
```

### b) Cevap

28 girildiğinde ekrana "Sıcaklık ideal." yazılır. Çünkü 28, 28'den küçük veya eşit koşulunu sağlar.

## Soru 6 - Teknoloji Fuarı Gezisi

### a) Cevaplar

- Elif: True. Veli izni var ve kulüp üyesi.
- Mert: False. Veli izni olmadığı için katılamaz.
- Zeynep: True. Veli izni var ve ortalaması 70.
- Can: False. Ortalaması 70'in altında ve kulüp üyesi değil.

### b) Açıklama

Parantezler kaldırıldığında sonucu değişen öğrenci Mert'tir. Çünkü and işlemi or işleminden önce yapılır. Parantezler kaldırılınca kulüp üyeliği tek başına yeterli olur ve Mert'in sonucu True olur.

## Soru 7 - Kıyafet Önerisi Uygulaması

### a) Program A

- 32: Bol su için, Tişört yeterli, Ceket alın.
- 22: Tişört yeterli, Ceket alın.
- 5: Mont giyin.

Program B:

- 32: Bol su için.
- 22: Tişört yeterli.
- 5: Mont giyin.

### b) Açıklama

Doğru program B'dir. Çünkü elif yapısında ilk doğru koşuldan sonra diğer koşullara bakılmaz. Program A'da ise ayrı if ifadeleri olduğu için birden fazla öneri çıkabilir.

## Soru 8 - Elektrik Faturası

### a) Python Kodu

```python
abone = input("Abone turu (M/T): ")
tuketim = int(input("Tuketim miktari: "))

if tuketim < 0 or (abone != "M" and abone != "T"):
    print("Hatali giris")

elif abone == "M":
    if tuketim <= 240:
        fatura = tuketim * 2
    else:
        fatura = 480 + (tuketim - 240) * 3

    print("Fatura:", fatura, "TL")

    if fatura > 1000:
        print("Tasarruf onerilerimizi inceleyiniz.")

else:
    fatura = tuketim * 4
    print("Fatura:", fatura, "TL")

    if fatura > 1000:
        print("Tasarruf onerilerimizi inceleyiniz.")
```

### b) Hesaplama

300 kWh tüketen mesken abonesi için:

- İlk 240 kWh: 240 x 2 = 480 TL
- Kalan 60 kWh: 60 x 3 = 180 TL
- Toplam: 480 + 180 = **660 TL**

### c) Açıklama

Öğrenci bütün tüketimi 3 TL ile çarpmış olabilir. İlk 240 kWh için 2 TL olduğunu dikkate almamıştır. Bu yüzden 900 TL sonucunu bulmuş olabilir.

## Soru 9 - Burs Başvuruları

### a) Hata Örnekleri

**1. örnek:**

- Ortalama: 90
- Disiplin cezası: E
- Devamsızlık: 0
- Programın sonucu: Yarım burs.
- Olması gereken: Burs verilemez.

Çünkü disiplin cezası olan öğrenciye ortalamasına bakılmadan burs verilmemelidir.

**2. örnek:**

- Ortalama: 90
- Disiplin cezası: H
- Devamsızlık: 0
- Programın sonucu: Yarım burs.
- Olması gereken: Tam burs.

Çünkü ortalaması 85 ve üzerindedir.

### b) Açıklama

70 ve üzeri ortalamalar ilk koşula girdiği için 85 ve üzeri olan öğrenciler de yarım burs alıyor. Bu yüzden tam burs mesajı hiçbir zaman yazdırılamıyor.

### c) Düzeltilmiş Kod

```python
ort = float(input("Ortalama: "))
ceza = input("Disiplin cezasi var mi? (E/H): ")
dev = int(input("Ozursuz devamsizlik: "))

if ceza == "E" or dev > 10:
    print("Burs verilemez.")
elif ort >= 85:
    print("Tam burs")
elif ort >= 70:
    print("Yarim burs")
else:
    print("Burs verilemez.")
```
## Soru 10 - Otopark Bariyer Sistemi

### a) Düzeltilmiş Kod

```python
plaka = input("Plaka kayitli mi? (E/H): ")
saat = int(input("Saat: "))
bos_yer = int(input("Bos yer sayisi: "))

if plaka == "E" and 7 <= saat < 19 and bos_yer > 0:
    print("Bariyer acildi.")
elif plaka == "E" and 7 <= saat < 19 and bos_yer <= 0:
    print("Otopark dolu.")
elif plaka == "E":
    print("Otopark kapali.")
else:
    print("Giris izniniz yok.")
```

### b) Test Tablosu

| Plaka | Saat | Boş yer | Çıktı |
|---|---:|---:|---|
| E | 7 | 5 | Bariyer açıldı. |
| E | 19 | 5 | Otopark kapalı. |
| E | 12 | 0 | Otopark dolu. |
| H | 12 | 5 | Giriş izniniz yok. |

### c) Yeni Kurala Göre Kod

```python
plaka = input("Plaka kayitli mi? (E/H): ")
saat = int(input("Saat: "))
bos_yer = int(input("Bos yer sayisi: "))

izin = plaka == "E" or (plaka == "H" and saat >= 17)

if izin and 7 <= saat < 19 and bos_yer > 0:
    print("Bariyer acildi.")
elif izin and 7 <= saat < 19 and bos_yer <= 0:
    print("Otopark dolu.")
elif plaka == "E":
    print("Otopark kapali.")
else:
    print("Giris izniniz yok.")
```

## Soru 11 - Etkinlik Takvimi

### a) Python Kodu

```python
ay = int(input("Ay numarasi: "))
yil = int(input("Yil: "))

if ay < 1 or ay > 12:
    print("Gecersiz ay")
elif ay == 2:
    if yil % 400 == 0 or (yil % 4 == 0 and yil % 100 != 0):
        print("29 gun")
    else:
        print("28 gun")
elif ay == 4 or ay == 6 or ay == 9 or ay == 11:
    print("30 gun")
else:
    print("31 gun")
```

### b) Cevaplar

- 2 / 2024: 29 gün.
- 2 / 1900: 28 gün.
- 2 / 2000: 29 gün.
- 13 / 2026: Geçersiz ay.

### c) Açıklama

1900 yılı 4'e bölünür ama 400'e bölünmez. Bu yüzden artık yıl değildir ve şubat ayı 28 gün çeker.

## Soru 12 - Kargo Ücreti Hesaplama

### a) Hesaplamalar

**1. Gönderi: 3 kg, 80 km, E**

- Başlangıç: 40 TL.
- Hızlı teslimat: 25 TL.
- Toplam: **65 TL.**

**2. Gönderi: 10 kg, 300 km, H**

- Başlangıç: 40 TL.
- Ağırlık eklemesi: (10 - 5) x 8 = 40 TL.
- Mesafe eklemesi: 30 TL.
- Toplam: **110 TL.**

**3. Gönderi: 25 kg, 600 km, E**

- Başlangıç: 40 TL.
- Ağırlık eklemesi: (25 - 5) x 8 = 160 TL.
- 20 kg üzeri ek ücret: 50 TL.
- Mesafe nedeniyle iki katına çıkar.
- Toplam: **500 TL.**

### b) Örnekler

- 5 kg, 600 km, H: 80 TL.
- 10 kg, 80 km, H: 80 TL.

### c) Açıklama

elif yerine if kullanılırsa üçüncü gönderinin ücreti değişir. Mesafe nedeniyle ücret 500 TL'ye çıktıktan sonra ikinci if de çalışarak 30 TL ekler. Sonuç 530 TL olur.

## Soru 13 - Akıllı Sulama Sistemi

### a) Karar Tablosu

| Nem | Yağmur | Saat | Karar |
|---|---|---|---|
| %30 ve üzeri | Fark etmez | Fark etmez | Sulama gerekmiyor. |
| %10-29 | E | Fark etmez | Sulama iptal. |
| %10-29 | H | 11-15 | Sulama ertelendi. |
| %10-29 | H | Diğer | Sulama başladı. |
| %10 altı | E veya H | Fark etmez | Sulama başladı. |

Sulama başladığında sıcaklık 30 derece ve üzerindeyse 20 dakika, değilse 10 dakika sulama yapılır.

### b) Python Kodu

```python
nem = int(input("Toprak nemi: "))
sicaklik = int(input("Hava sicakligi: "))
yagmur = input("Yagmur bekleniyor mu? (E/H): ")
saat = int(input("Saat: "))

if nem >= 30:
    print("Sulama gerekmiyor.")
elif nem < 10:
    if sicaklik >= 30:
        print("Sulama basladi: 20 dakika")
    else:
        print("Sulama basladi: 10 dakika")
elif yagmur == "E":
    print("Yagmur bekleniyor, sulama iptal.")
elif 11 <= saat < 16:
    print("Sulama ertelendi.")
elif sicaklik >= 30:
    print("Sulama basladi: 20 dakika")
else:
    print("Sulama basladi: 10 dakika")
```

### c) Cevaplar

1. Nem 8, sıcaklık 33, yağmur E, saat 13: Sulama başladı: 20 dakika.
2. Nem 25, sıcaklık 20, yağmur H, saat 11: Sulama ertelendi.

### d) Açıklama

K5 kuralı kaldırılırsa nem çok düşük olduğunda bile yağmur veya saat nedeniyle sulama yapılmayabilir. Bu da bitkilerin susuz kalmasına neden olabilir. Bu yüzden acil durum kuralı önemlidir.

---

**Sonuç:** 13 sorunun cevapları tamamlanmıştır.
