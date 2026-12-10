# lara13

Aplikasi Laravel 13 berasaskan **Livewire Starter Kit** (Livewire 4, Flux UI, Fortify, Tailwind CSS 4, Vite+).

## Keperluan Sistem

| Perisian | Versi |
|----------|-------|
| PHP | 8.3 atau lebih tinggi |
| Composer | 2.x |
| Node.js & npm | Node 20+ (disyorkan LTS terkini) |
| Git | Mana-mana versi terkini |

Sambungan PHP yang diperlukan: `ctype`, `curl`, `dom`, `fileinfo`, `mbstring`, `openssl`, `pdo`, `pdo_sqlite`, `tokenizer`, `xml`, `zip`.

Pangkalan data lalai ialah **SQLite** (tidak perlu pasang MySQL).

## Pemasangan

### 1. Clone repo

```bash
git clone https://github.com/syakir2002/lara13.git
cd lara13
```

### 2. Pasang cepat (satu arahan)

```bash
composer setup
```

Arahan ini akan: `composer install` → salin `.env.example` ke `.env` → jana `APP_KEY` → jalankan migrasi → `npm install` → `npm run build`.

> Jika migrasi gagal kerana fail SQLite tiada, jalankan `touch database/database.sqlite` kemudian `php artisan migrate`.

### 2 (alternatif). Pasang manual

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm install
npm run build
```

> Nota: `.npmrc` menetapkan `ignore-scripts=true` atas sebab keselamatan.

## Menjalankan Aplikasi

Mod pembangunan (server + queue + vite):

```bash
composer dev
```

Buka <http://localhost:8000>.

Atau jalankan berasingan:

```bash
php artisan serve
npm run dev
```

## Konfigurasi `.env`

Edit `.env` mengikut persekitaran anda. Tetapan penting:

```env
APP_NAME=Laravel
APP_URL=http://localhost:8000
DB_CONNECTION=sqlite
```

Untuk guna MySQL/MariaDB/PostgreSQL, ubah:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=lara13
DB_USERNAME=root
DB_PASSWORD=
```

Kemudian jalankan `php artisan migrate`.

Tetapan mel lalai ialah `MAIL_MAILER=log` (e-mel ditulis ke `storage/logs`). Tukar kepada SMTP sebenar jika perlu.

## Ujian & Kualiti Kod

```bash
composer test          # lint + analisis statik + ujian
composer lint          # format kod dengan Pint
php artisan test       # ujian sahaja (Pest)
```

## Deploy ke Production

```bash
composer install --no-dev --optimize-autoloader
cp .env.example .env     # kemudian set APP_ENV=production, APP_DEBUG=false, DB, dll.
php artisan key:generate
php artisan migrate --force
npm ci && npm run build
php artisan optimize
```

Pastikan web server (Nginx/Apache) menunjuk ke folder `public/` dan folder `storage/` serta `bootstrap/cache/` boleh ditulis:

```bash
chmod -R ug+rw storage bootstrap/cache
```

## Penyelesaian Masalah

- **`No application encryption key`** → jalankan `php artisan key:generate`.
- **`could not find driver`** → aktifkan `pdo_sqlite` (atau driver DB pilihan) dalam `php.ini`.
- **Style/JS tidak muncul** → jalankan `npm run build` atau `npm run dev`.
- **Permission denied pada `storage`** → lihat arahan `chmod` di atas.

## Lesen

[MIT](https://opensource.org/licenses/MIT)
