# Mərhələ 0 — Hardware əsasları və Task Manager qeydləri

> **Qeyd:** Bütün müşahidələr şəxsi **Home Lab** öyrənmə mühitində aparılıb. Şəxsi məlumat və real parol yoxdur.

## 1. Əsas Hardware (Sadə bənzətmə)
- **CPU:** Hesablamaları və əmrləri icra edir ("aşpaz").
- **RAM (Volatile):** Açıq proqramları saxlayır, elektrik kəsiləndə silinir ("iş dəzgahı").
- **Storage — HDD / SSD / NVMe (Non-volatile):** Faylları daimi saxlayır ("şkaf").

## 2. Task Manager bölmələri (Windows 11)
- **Processes:** Canlı yük (CPU, Memory, Disk, Network); yaşıl yarpaq = *Efficiency mode*; `Service Host` sistem xidmətidir (`End task` olmaz).
- **Performance:** Canlı aparat qrafikləri, Virtualization statusu və `Up time` (son tam *Restart*-dan keçən vaxt).
- **App history:** Tarixçə üzrə ümumi CPU və internet sərfiyyatı (`Metered network` = limitli şəbəkə / hotspot).
- **Startup apps:** Açılışda başlayan proqramlar (`Disable` silmir, avto-açılışı dayandırır).
- **Users:** Aktiv istifadəçilər və resurs yükü (`Sign off` yadda saxlanmamış işi itirə bilər).
- **Details:** Hər `.exe` prosesi, unikal `PID` və fayl yeri (`Open file location`).
- **Services:** Arxa plan xidmətləri (`Running` / `Stopped`), məsələn `Spooler` (Print Spooler).
- **Settings:** Task Manager-in öz görünüş və yenilənmə ayarları.

## 3. Öyrənilən Helpdesk nümunəsi
- **Print Spooler `Stopped` olarsa:** Çap getmir. Əsas səbəblər: xarab çap faylı, uyğunsuz drayver, Windows Update xətası və ya yanlış `Startup type` ayarı.
