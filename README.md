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

- Başla
- Sıcaklığı gir.
- Sıcaklık 190'dan küçük mü diye kontrol et.
- Evetse ısıtılıyor mesajı yazdırılır.
- Hayırsa sıcaklık 220'den küçük veya eşit mi diye kontrol edilir.
- Evetse baskı başlatıldı yazdırılır.
- Hayırsa aşırı ısınma mesajı yazdırılır.
- Kontrol tamamlandı yazdırılır.
- Bitir.

### b) Cevap

Kontrol tamamlandı mesajı her sıcaklık değerinde yazdırılır. Çünkü bu satır if ve elif koşullarının dışında olduğu için her durumda çalışır.

## Soru 3 - Şehir İçi Ulaşım Kartı

### a) Cevaplar

1. `or`
2. `elif`
3. `==`
4. `else:`

### b) Açıklama

and kullanılırsa iki koşulun da aynı anda doğru olması gerekir. Örneğin 5 yaşındaki bir yolcu hem 6'dan küçük hem de 65 veya üzeri olamayacağı için ücretsiz ulaşım koşulu çalışmaz. Bu yolcuya yanlışlıkla 20 TL ücret çıkabilir.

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

1. satır: Sıcaklık sayıya çevrilmemiş. `int(input())` kullanılmalı.
2. satır: Satırın sonuna iki nokta eklenmeli.
4. satır: `=<` yerine `<=` yazılmalı.
5. satır: print satırı içeriden yazılmalı.
6. satır: else ifadesinin yanında koşul olmamalı.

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

28 girildiğinde ekrana `Sıcaklık ideal.` yazılır.

## Soru 6 - Teknoloji Fuarı Gezisi

### a) Cevaplar

- Elif: True. Veli izni var ve kulüp üyesi.
- Mert: False. Veli izni yok.
- Zeynep: True. Veli izni var ve ortalaması 70.
- Can: False. Ortalaması 70'in altında ve kulüp üyesi değil.

### b) Açıklama

Parantezler kaldırıldığında sonucu değişen öğrenci Mert'tir. Çünkü and işlemi or işleminden önce yapılır. Bu durumda Mert'in sonucu True olur.

## Soru 7 - Kıyafet Önerisi Uygulaması

### a) Program A

- 32: Bol su için. / Tişört yeterli. / Ceket alın.
- 22: Tişört yeterli. / Ceket alın.
- 5: Mont giyin.

Program B:

- 32: Bol su için.
- 22: Tişört yeterli.
- 5: Mont giyin.

### b) Açıklama

Doğru program B'dir. Çünkü elif yapısı ilk doğru koşuldan sonra diğer koşulları kontrol etmez. Program A'da ise ayrı if ifadeleri olduğu için birden fazla öneri çıkabilir.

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

- İlk 240 kWh: 240 x 2 = 480 TL
- Kalan 60 kWh: 60 x 3 = 180 TL
- Toplam: 480 + 180 = **660 TL**

### c) Açıklama

Öğrenci bütün tüketimi 3 TL ile çarpmış olabilir. İlk 240 kWh için 2 TL olduğunu dikkate almamıştır.

## Soru 9 - Burs Başvuruları

### a) Hata Örnekleri

**1. örnek:**

- Ortalama: 90
- Ceza: E
- Devamsızlık: 0
- Programın sonucu: Yarım burs
- Olması gereken: Burs verilemez.

Disiplin cezası olan öğrenciye burs verilmemelidir.

**2. örnek:**

- Ortalama: 90
- Ceza: H
- Devamsızlık: 0
- Programın sonucu: Yarım burs
- Olması gereken: Tam burs.

Çünkü ortalaması 85 ve üzerindedir.

### b) Açıklama

70 ve üzeri ortalamalar ilk koşula girdiği için 85 ve üzeri olanlar da yarım burs alıyor. Bu yüzden tam burs mesajı yazdırılamıyor.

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

if plaka == "E" and saat >= 7 and saat < 19 and bos_yer > 0:
    print("Bariyer acildi.")
elif plaka == "E" and saat >= 7 and saat < 19 and bos_yer <= 0:
    print("Otopark dolu.")
elif plaka == "E" and (saat < 7 or saat >= 19):
    print("Otopark kapali.")
else:
    print("Giris izniniz yok.")
```

### b) Test Tablosu

| Plaka | Saat | Boş Yer | Çıktı |
|---|---:|---:|---|
| E | 7 | 5 | Bariyer açıldı. |
| E | 19 | 5 | Otopark kapalı. |
| E | 12 | 0 | Otopark dolu. |
| H | 12 | 5 |x 
