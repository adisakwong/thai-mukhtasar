# ตะดับบุร-มุคตะศ็อร - พร้อมคำแปลภาษาไทย-อังกฤษ

เว็บแอปพลิเคชันสำหรับตะดับบุรอัลกุรอาน พร้อมคำแปลมุคตะศ็อร (ภาษาไทย/อังกฤษ) ใช้งานผ่านเบราว์เซอร์ ไม่ต้องติดตั้ง

## คุณสมบัติ

- แสดงข้อความอัลกุรอานภาษาอาหรับ (อุษมานี) พร้อมคำแปลภาษาไทยและอังกฤษ
- เลือกซูเราะห์ได้ทั้ง 114 ซูเราะห์ พร้อมค้นหา
- แสดงผล 2 แบบ: อรรถาธิบาย (Tafsir View) และมุศฮัฟ (Mushaf View)
- เปิด/ปิดการแสดงผลภาษาอาหรับ ภาษาไทย และภาษาอังกฤษได้
- ปรับฟอนต์และขนาดตัวอักษรภาษาอาหรับและคำแปลได้
- ค้นหาคำในซูเราะห์
- ข้ามไปยังอายะฮ์ที่ต้องการ
- เล่นเสียงอ่านอายะฮ์ (Mishary Al-Afasy) — ทีละอายะฮ์หรือทั้งซูเราะห์
- บุ๊กมาร์กอายะฮ์ที่ชอบ พร้อมบันทึกใน Local Storage
- บุ๊กมาร์กช่วงอายะฮ์ใน popup Maqasid จากปุ่ม `⭐` ด้านแต่ละประเด็น
- คลิกชื่อช่วงที่บันทึกไว้เพื่อเลื่อนตำแหน่งไปยังประเด็นช่วงอายะฮ์ภายใน popup Maqasid
- แสดงอรรถาธิบายภาษาไทยและอายะฮ์ภาษาอาหรับตามช่วงผ่านปุ่ม `อรรถาธิบายช่วงอายะฮ์` และ `กุรอานช่วงอายะฮ์`
- คัดลอกข้อความอายะฮ์
- มี Help popup สำหรับดูคำอธิบายวิธีใช้และแนวทางอ่าน
- จัดเก็บตำแหน่งเริ่มต้น ซูเราะห์และอายะฮ์ที่เลือก และการตั้งค่าการแสดงผลใน Local Storage
- เปลี่ยนฟอนต์ภาษาอาหรับได้ (Uthmanic Hafs, KFGQPC Nastaleeq, PDMS Saleem Quran)
- รองรับคีย์บอร์ด: ลูกศรซ้าย/ขวาเปลี่ยนซูเราะห์, Escape ปิด popup

## ไฟล์หลัก

| ไฟล์ | คำอธิบาย |
|------|----------|
| `index.html` | หน้าแอปพลิเคชัน |
| `script.js` | Logic การแสดงผล การนำทาง การเล่นเสียง และระบบ bookmark |
| `style.css` | การออกแบบหน้าจอและ responsive layout |
| `thai-mukhtasar.js` | ข้อมูลคำแปลภาษาไทย (มุคตะศ็อร) |
| `english-mukhtasar.js` | ข้อมูลคำแปลภาษาอังกฤษ (Mukhtasar) |
| `surah_data.js` | ข้อมูลซูเราะห์ทั้ง 114 ซูเราะห์ |
| `quran_uthmani_data.js` | ข้อความอัลกุรอานภาษาอาหรับ (ร่างอุษมานี) |
| `maqasid_data.js` | ข้อมูล Maqasid และช่วงอายะฮ์ตามธีม |
| `maqasid_themes.js` | ข้อมูลธีมเพิ่มเติมสำหรับอายะฮ์ |
| `manifest.json` | ตั้งค่า PWA manifest |
| `fonts/` | ฟอนต์ภาษาอาหรับ |

## วิธีใช้งาน

เปิดไฟล์ `index.html` ในเบราว์เซอร์ (Chrome, Firefox, Edge)

หรือใช้ Live Server / Static Server:

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .
```

## การบันทึกช่วง Maqasid

1. เปิดปุ่ม `Maqasid`
2. เลือกซูเราะห์ที่ต้องการ
3. กดปุ่ม `⭐` ด้านแต่ละประเด็นเพื่อบันทึกช่วงอายะฮ์
4. คลิกชื่อช่วงในรายการ bookmark เพื่อกลับไปยังประเด็นช่วงอายะฮ์ภายใน popup
5. กด `อรรถาธิบายช่วงอายะฮ์` หรือ `กุรอานช่วงอายะฮ์` เพื่อดูรายละเอียด

ข้อมูล bookmark จัดเก็บใน Local Storage ของเบราว์เซอร์

## การเล่นเสียง

เสียงอ่านมาจาก `https://cdn.islamic.network/quran/audio/128/ar.alafasy/` (Mishary Al-Afasy) ต้องมีการเชื่อมต่ออินเทอร์เน็ต

## แหล่งข้อมูล

- ข้อความอัลกุรอาน: [Tanzil.net](https://tanzil.net) (Uthmani)
- คำแปลภาษาไทย: มุคตะศ็อร — สรุปความหมายอัลกุรอานภาษาไทย
- คำแปลภาษาอังกฤษ: The Mukhtasar in English
- เสียงอ่าน: [EveryDayQuran.com](https://everydayquran.com) / Islamic Network

---

# Tadabbur Mukhtasar - with Thai and English Translation

A browser-based Quran Tadabbur application with Mukhtasar Thai and English translations. No installation is required.

## Features

- Arabic Quran text (Uthmani script) with Thai and English translations
- All 114 surahs with search
- Two display modes: Tafsir View and Mushaf View
- Toggle Arabic, Thai, and English visibility
- Adjustable Arabic and translation fonts and font sizes
- Search within a surah
- Jump to a specific ayah
- Audio recitation (Mishary Al-Afasy) — per verse or full surah
- Bookmark favorite ayahs, saved in Local Storage
- Bookmark Maqasid ayah ranges from the `⭐` button on each thematic item
- Click a saved range name to move to that thematic range inside the Maqasid popup
- Expand the range with `อรรถาธิบายช่วงอายะฮ์` or `กุรอานช่วงอายะฮ์` to view Thai tafsir or Arabic verses
- Copy ayah text
- Help popup with usage guidance
- Save default surah, ayah position, and display settings in Local Storage
- Switchable Arabic fonts (Uthmanic Hafs, KFGQPC Nastaleeq, PDMS Saleem Quran)
- Keyboard shortcuts: Left/Right arrows for surah navigation, Escape to close popups

## Main Files

| File | Description |
|------|-------------|
| `index.html` | Application page |
| `script.js` | Rendering, navigation, audio, and bookmark logic |
| `style.css` | Application styling and responsive layout |
| `thai-mukhtasar.js` | Thai Mukhtasar translation data |
| `english-mukhtasar.js` | English Mukhtasar translation data |
| `surah_data.js` | Metadata for all 114 surahs |
| `quran_uthmani_data.js` | Arabic Quran text (Uthmani script) |
| `maqasid_data.js` | Maqasid themes and ayah ranges |
| `maqasid_themes.js` | Additional ayah theme data |
| `manifest.json` | PWA manifest configuration |
| `fonts/` | Arabic font files |

## Usage

Open `index.html` in a browser (Chrome, Firefox, Edge).

Or use a static server:

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .
```

## Bookmarking Maqasid Ranges

1. Open `Maqasid`
2. Select a surah
3. Click `⭐` on a thematic range
4. Click the saved range name to move to that range inside the Maqasid popup
5. Use `อรรถาธิบายช่วงอายะฮ์` or `กุรอานช่วงอายะฮ์` to view the details

Bookmark data is stored in the browser's Local Storage.

## Audio

Recitations are streamed from `https://cdn.islamic.network/quran/audio/128/ar.alafasy/` (Mishary Al-Afasy). Internet connection required.

## Data Sources

- Quran text: [Tanzil.net](https://tanzil.net) (Uthmani)
- Thai translation: Mukhtasar Thai Tafsir
- English translation: The Mukhtasar in English
- Audio: [EveryDayQuran.com](https://everydayquran.com) / Islamic Network
