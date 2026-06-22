# Pengembangan-Website-untuk-Menampilkan-Citra-2D

Website interaktif untuk menampilkan citra satelit 2D dengan fitur layer management, analisis piksel RGB/HEX, histogram equalization (CLAHE), dan panel informasi klik. Dapat dijalankan langsung di browser maupun dikemas sebagai aplikasi desktop via Electron.

---

## Fitur Utama

- Display citra satelit 2D dengan basemap pilihan (ESRI World Imagery / OpenStreetMap)
- Panel sidebar kanan berisi daftar layer dan lokasi dengan checkbox toggle
- Marker lokasi dari file GeoJSON, dilengkapi popup informasi
- Zoom dan pan interaktif
- Klik peta menampilkan: koordinat (lat/lon), nama lokasi terdekat, nilai piksel RGB dan HEX, serta layer yang sedang aktif
- Toggle enhancement kontras citra menggunakan Histogram Equalization adaptif (CLAHE)
- Packaging sebagai aplikasi desktop (.exe / .dmg / .AppImage) via Electron

---

## Struktur Folder

```
citra2d/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── map.js          # Inisialisasi Leaflet, overlay citra, event klik
│   ├── sidebar.js      # Panel layer dan logika checkbox
│   ├── pixel.js        # Ekstraksi RGB/HEX dan komunikasi ke API
│   └── haversine.js    # Kalkulasi jarak dan pencarian lokasi terdekat
├── data/
│   ├── locations.geojson
│   ├── citra.png
│   └── citra_enhanced.png
├── backend/
│   ├── app.py          # Flask API server
│   ├── preprocess.py   # Script CLAHE — jalankan sekali sebelum mulai
│   └── requirements.txt
├── electron/
│   ├── main.js
│   └── package.json
└── docker-compose.yml
```

---

## Quick Start — Website (Browser)

**1. Jalankan backend API**

```bash
cd backend
pip install -r requirements.txt
python app.py
# API berjalan di http://localhost:5000
```

**2. Buka website**

```bash
npx serve .
# Buka http://localhost:3000
```

Atau cukup buka `index.html` langsung di browser jika tidak memerlukan fitur pixel API.

**3. Preprocess citra (opsional, cukup sekali)**

```bash
cd backend
python preprocess.py
# Hasil: ../data/citra_enhanced.png
```

---

## Quick Start — Desktop App (Electron)

```bash
cd electron
npm install
npm start
```

Build installer:

```bash
npm run build
# dist/citra2d-setup.exe   (Windows)
# dist/citra2d.dmg         (macOS)
# dist/citra2d.AppImage    (Linux)
```

Pastikan Flask API sudah berjalan sebelum membuka app. Atau konfigurasikan `main.js` untuk menjalankan Flask otomatis via `child_process.spawn`.

---

## Docker

```bash
docker-compose up --build
# Website : http://localhost:8989
# API     : http://localhost:5000
```

---

## Dependencies

**Frontend**

| Library | Versi | Keterangan |
|---|---|---|
| Leaflet.js | 1.9+ | Peta interaktif |
| HTML5 Canvas API | native | Ekstraksi nilai piksel |

**Backend (Python)**

```
flask
flask-cors
rasterio
numpy
opencv-python
pyproj
```

**Desktop**

```
electron          ^28.x
electron-builder  ^24.x
```

---

## Endpoint API

| Method | Endpoint | Parameter | Response |
|---|---|---|---|
| GET | `/api/pixel` | `lat`, `lon` | `{r, g, b, hex, location_name, distance_m}` |
| GET | `/api/locations` | — | Array GeoJSON seluruh lokasi |
| GET | `/api/health` | — | Status server |

Contoh:

```bash
curl "http://localhost:5000/api/pixel?lat=-6.2088&lon=106.8456"
# {"r": 82, "g": 110, "b": 64, "hex": "#526e40", "location_name": "Bank Indonesia", "distance_m": 145}
```

---

## Menambah Lokasi

Edit `data/locations.geojson`:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Bank Indonesia",
        "description": "Gedung BI Jakarta Pusat"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [106.8475, -6.2088]
      }
    }
  ]
}
```

---

## Konfigurasi Peta

Sesuaikan bagian atas `js/map.js`:

```js
const CONFIG = {
  center: [-6.2088, 106.8456],
  zoom: 15,
  maxZoom: 19,
  imageBounds: [
    [-6.215, 106.840],
    [-6.200, 106.855]
  ],
  apiBase: 'http://localhost:5000'
};
```

---

## Tech Stack

```
Frontend  : HTML5, CSS3, JavaScript ES6+, Leaflet.js
Backend   : Python, Flask, rasterio, OpenCV, NumPy
Desktop   : Electron.js, electron-builder
DevOps    : Docker, Nginx, ngrok
```

---

## Lisensi

MIT — bebas digunakan dan dimodifikasi untuk keperluan akademik maupun komersial.
