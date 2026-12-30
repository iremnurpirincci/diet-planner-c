# Diyet Hazırlama Uygulaması

Kişi bilgilerini kaydeden, vücut kitle indeksini (VKİ) hesaplayan ve sonuca göre iki hazır diyet listesinden birini gösteren C dilinde bir konsol uygulaması. BSM201 dersi kapsamında, veri yapılarını uygulamak amacıyla geliştirildi. Diyet listeleri örnek veridir, sağlık önerisi değildir.

## Kullanılan yapılar

- **İkili arama ağacı:** kişileri ada göre saklar ve alfabetik listeler.
- **Yığın (stack):** silme menüsünde kullanılır.
- **Merge sort:** kişileri kiloya göre sıralayan fonksiyon; menüye bağlı değildir.

## Derleme ve çalıştırma

```bash
gcc -Wall -o diet-planner main.c
./diet-planner          # Windows: diet-planner.exe
```

Menü: kişi ekleme, silme, listeleme, VKİ hesaplama ve diyet listesi gösterme.

## Bilinen sorun

"Kisi Sil" seçeneği düğümü bellekten siler ama ağaçtan çıkarmaz. Silme işleminden sonra listeleme yapmak hataya yol açabilir.

## Geliştirenler

İrem Nur Pirinççi ve Rukiye Tapan
