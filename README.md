# Actuate Static Site

Bu paket, sağlanan PDF ekran çıktıları ve mevcut görsel varlıklar referans alınarak hazırlanmış statik HTML/CSS sürümüdür.

## Yerelde çalıştırma

Klasördeyken basit bir sunucu açın:

```bash
python3 -m http.server 8080
```

Ardından tarayıcıda `http://localhost:8080` adresini açın.

## GitHub Pages

1. Bu klasörü yeni bir GitHub deposuna yükleyin.
2. Repository Settings > Pages bölümüne gidin.
3. Source olarak `Deploy from a branch` seçin.
4. `main` branch ve `/root` klasörünü seçin.
5. Birkaç dakika sonra sayfa yayınlanır.

## Dosyalar

- `index.html`: Ana sayfa
- `about.html`: Hakkımızda
- `solutions.html`: Çözümler
- `process-management-solutions.html`
- `smart-city-solutions.html`
- `agriculture-solutions.html`
- `healthcare-solutions.html`
- `contact.html`
- `css/style.css`: Ortak stil dosyası
- `assets/img/`: Kullanılan görseller
