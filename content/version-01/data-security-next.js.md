
---
date: 2026-12-24T09:00:00+07:00
title: "Custom Webpack"
group: ""
sorts: 1
terms: "programing"
owner: Rafli Fajri Susanto
description: "Panduan penggunaan versi webpack khusus pada Next.js."
---

## General

### Pengertian Custom Webpack

Secara default, Next.js menggunakan versi webpack yang sudah disertakan di dalam Next.js. Namun, pengguna juga dapat menggunakan versi webpack yang diinstal secara langsung pada aplikasi dengan menambahkan opsi `--custom-webpack` pada perintah `next dev` atau `next build`.

Untuk menggunakannya, pengguna perlu menginstal webpack terlebih dahulu di dalam direktori aplikasi. Setelah itu, perintah untuk menjalankan pengembangan dan membuat build produksi perlu dijalankan secara terpisah. Perintah `next dev` akan terus berjalan sampai dihentikan.

Penggunaan versi webpack khusus dilakukan dengan risiko sendiri karena Next.js tidak memvalidasi versi webpack yang telah diinstal. Kompatibilitas dengan versi lain juga tidak dijamin. Dokumentasi memberikan contoh penggunaan `webpack@^5.98.0` dan menyebutkan bahwa fitur ini telah diuji menggunakan webpack versi 5.98.0 dan 5.111.0.

Versi webpack khusus dapat digunakan ketika Next.js mengevaluasi file `next.config.js`. Dengan demikian, konfigurasi webpack dan plugin yang digunakan dalam aplikasi dapat mengimpor versi webpack tersebut. Jika webpack belum terinstal pada aplikasi, Next.js akan menampilkan petunjuk untuk menginstalnya.

### Penggunaan pnpm dengan Restricted Hoisting

Pada penggunaan pnpm dengan pengaturan restricted hoisting, Next.js tetap dapat menemukan webpack secara langsung dari aplikasi meskipun webpack tidak di-hoist. Namun, plugin webpack atau perangkat lain yang digunakan dalam workspace mungkin mencari webpack dari lokasi paketnya sendiri.

Jika plugin atau perangkat tersebut tidak dapat menemukan webpack karena pengaturan hoisting pnpm dibatasi, pengguna perlu menambahkan `webpack` ke dalam `hoistPattern` pada file `pnpm-workspace.yaml` yang berada di direktori utama workspace.

Pengguna tetap perlu mempertahankan pola hoisting lain yang sudah digunakan dalam proyek. Jika menggunakan pengaturan `hoistPattern` bawaan pnpm, yaitu `['*']`, pengaturan tambahan tidak diperlukan. Namun, jika hoisting dinonaktifkan sepenuhnya menggunakan `hoist: false`, pengguna perlu mengaktifkan hoisting terlebih dahulu sebelum menggunakan `hoistPattern`.

## Attribute

Beberapa atribut dan komponen yang digunakan dalam Custom Webpack:

- **`--custom-webpack`**: Opsi yang digunakan untuk menjalankan Next.js dengan versi webpack yang diinstal pada aplikasi.
- **`next dev`**: Perintah untuk menjalankan aplikasi dalam mode pengembangan.
- **`next build`**: Perintah untuk membuat build produksi.
- **`webpack`**: Paket webpack yang diinstal secara langsung pada aplikasi.
- **`next.config.js`**: File konfigurasi Next.js yang dapat mengimpor versi webpack khusus.
- **`pnpm-workspace.yaml`**: File konfigurasi workspace pnpm yang digunakan untuk mengatur pola hoisting.
- **`hoistPattern`**: Pengaturan pnpm untuk menentukan paket yang perlu di-hoist.
- **`hoist: false`**: Pengaturan yang menonaktifkan hoisting sepenuhnya.

## Example

### Code Snippet 1

Contoh berikut merupakan penggunaan dasar Custom Webpack sesuai dengan dokumentasi Next.js. Kode ini digunakan untuk menginstal webpack dan menjalankan aplikasi dalam mode pengembangan maupun membuat build produksi.

```bash
pnpm add -D webpack@^5.98.0
pnpm next dev --custom-webpack
pnpm next build --custom-webpack
```

### Code Snippet 2

Contoh berikut menggunakan webpack versi `5.111.0`, yang termasuk versi yang telah diuji dalam dokumentasi Next.js. Versi tersebut digunakan sebagai pengganti versi `5.98.0` pada perintah instalasi.

```bash
pnpm add -D webpack@5.111.0
pnpm next dev --custom-webpack
pnpm next build --custom-webpack
```

### Code Snippet 3

Contoh berikut menerapkan Custom Webpack untuk menjalankan aplikasi dalam mode pengembangan. Perintah instalasi webpack tetap dilakukan terlebih dahulu, kemudian aplikasi dijalankan menggunakan opsi `--custom-webpack`.

```bash
pnpm add -D webpack@^5.98.0
pnpm next dev --custom-webpack
```

### Code Snippet 4

Contoh berikut menerapkan Custom Webpack untuk membuat build produksi. Setelah webpack diinstal pada aplikasi, perintah `next build` dijalankan dengan opsi `--custom-webpack`.

```bash
pnpm add -D webpack@^5.98.0
pnpm next build --custom-webpack
```

### Code Snippet 5

Contoh berikut menunjukkan pengaturan `hoistPattern` pada file `pnpm-workspace.yaml`. Pengaturan ini digunakan untuk menambahkan webpack ke dalam pola hoisting ketika proyek menggunakan pnpm dengan restricted hoisting.

```yaml
hoistPattern:
  - '*eslint*' # Example existing pattern; keep your own patterns.
  - webpack
```

## Security and Privacy

Dokumentasi Custom Webpack tidak membahas keamanan dan privasi secara khusus. Namun, terdapat hal yang perlu diperhatikan dalam penggunaannya, yaitu versi webpack khusus digunakan dengan risiko sendiri. Next.js tidak memvalidasi versi webpack yang telah diinstal sehingga kompatibilitas dengan versi lain tidak dijamin.

## Technical Summary

- Next.js secara default menggunakan webpack yang sudah disertakan di dalamnya.
- Pengguna dapat menggunakan webpack versi sendiri dengan menginstalnya pada aplikasi dan menambahkan opsi `--custom-webpack`.
- Opsi tersebut dapat digunakan pada perintah `next dev` dan `next build`.
- Versi webpack khusus tersedia ketika Next.js mengevaluasi file `next.config.js`.
- Penggunaan webpack versi khusus tidak menjamin kompatibilitas dengan semua versi.
- Pada pnpm dengan restricted hoisting, webpack dapat ditambahkan ke dalam `hoistPattern` agar dapat ditemukan oleh plugin atau perangkat workspace yang membutuhkannya.

## Specifications

- **Framework:** Next.js.
- **Bundler:** Webpack.
- **Opsi penggunaan:** `--custom-webpack`.
- **Perintah pengembangan:** `next dev`.
- **Perintah build produksi:** `next build`.
- **Versi webpack pada contoh dokumentasi:** `^5.98.0`.
- **Versi webpack yang telah diuji:** 5.98.0 dan 5.111.0.
- **File konfigurasi Next.js:** `next.config.js`.
- **File konfigurasi workspace pnpm:** `pnpm-workspace.yaml`.

## Compatibility

### Next.js

Custom Webpack dapat digunakan pada Next.js dengan menambahkan opsi `--custom-webpack` pada perintah `next dev` atau `next build`.

### Webpack

Webpack harus diinstal secara langsung pada direktori aplikasi. Dokumentasi menggunakan versi `^5.98.0` sebagai contoh dan menyebutkan bahwa fitur ini telah diuji dengan versi 5.98.0 dan 5.111.0. Kompatibilitas dengan versi lain tidak dijamin.

### pnpm

Penggunaan pnpm dengan restricted hoisting tetap memungkinkan Next.js menemukan webpack secara langsung dari aplikasi. Namun, plugin webpack atau perangkat workspace lain mungkin memerlukan pengaturan tambahan pada `hoistPattern`.

### Restricted Hoisting

Jika menggunakan restricted hoisting dan plugin tidak dapat menemukan webpack, tambahkan `webpack` ke dalam `hoistPattern` pada file `pnpm-workspace.yaml`. Pola lain yang sudah digunakan dalam proyek tetap perlu dipertahankan.

### Default Hoisting

Jika menggunakan `hoistPattern` bawaan pnpm, yaitu `['*']`, pengguna tidak perlu menambahkan pengaturan tambahan untuk webpack.

### Hoisting Disabled

Jika hoisting dinonaktifkan sepenuhnya menggunakan `hoist: false`, hoisting perlu diaktifkan terlebih dahulu sebelum menggunakan `hoistPattern`.

## Reference

- Dokumentasi resmi Next.js: https://nextjs.org/docs/app/guides/custom-webpack
- Dokumentasi pnpm tentang pengaturan node-modules: https://pnpm.io/settings#node-modules-settings
