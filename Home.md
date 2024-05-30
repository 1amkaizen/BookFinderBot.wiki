# Deploy di railway

### 1. Buat Akun Railway:
   - Kunjungi situs web Railway di [railway.app](https://railway.app/?referralCode=v-jhtw) dan buat akun baru jika Anda belum memiliki satu.

### 2. Buat Aplikasi Baru:
   - Setelah masuk ke dashboard, klik tombol "Create a New Project" atau "New Project".
   - Pilih bahasa atau teknologi yang Anda gunakan untuk aplikasi Anda. Misalnya, jika Anda menggunakan Golang, pilih opsi "Golang".

### 3. Konfigurasi Proyek:
   - Railway akan memberikan instruksi tentang cara menghubungkan repository proyek Anda dengan platform. Ini bisa dilakukan dengan menghubungkan ke GitHub atau GitLab.

### 4. Atur Environment Variable:
   - Temukan bagian di dashboard Railway yang berisi pengaturan variabel lingkungan.
   - Tambahkan variabel-variabel lingkungan yang diperlukan untuk aplikasi Anda. Misalnya, jika aplikasi Anda memerlukan koneksi ke database, Anda mungkin perlu menambahkan variabel lingkungan seperti `TELEGRAM_BOT_TOKEN`.
   - Pastikan untuk menyesuaikan nilai-nilai variabel lingkungan sesuai dengan konfigurasi yang diperlukan oleh aplikasi Anda.

### 5. Deploy Aplikasi:
   - Setelah proyek Anda dikonfigurasi dan variabel lingkungan diatur, Anda dapat melakukan deploy dengan menekan tombol "Deploy" di dashboard proyek Railway.
   - Railway akan memulai proses build dan deployment, dan Anda akan diberikan URL untuk aplikasi Anda setelah selesai.

### 6. Monitor dan Kelola Aplikasi:
   - Setelah aplikasi di-deploy, Anda dapat memantau kinerjanya dan mengelola sumber daya melalui dashboard Railway.
   - Anda juga dapat mengonfigurasi domain kustom, mengatur notifikasi, dan melakukan tindakan administratif lainnya melalui dashboard.

Pastikan untuk mengikuti instruksi yang diberikan oleh Railway dan merujuk ke dokumentasi resmi jika Anda mengalami masalah atau memerlukan bantuan tambahan.

# Deploy di koyeb

Untuk men-deploy aplikasi Go Anda di Koyeb sebagai web service, Anda dapat mengikuti langkah-langkah berikut. Saya akan memberikan panduan umum yang dapat Anda sesuaikan dengan kebutuhan spesifik Anda.

1. **Buat Repositori GitHub untuk Proyek Anda**
   - Jika belum, buatlah repositori di GitHub dan push kode aplikasi Go Anda ke repositori tersebut.

2. **Tambahkan Dockerfile ke Proyek Anda**
   - Buat file bernama `Dockerfile` di root proyek Anda untuk mendefinisikan cara membangun image Docker untuk aplikasi Go Anda. Berikut adalah contoh `Dockerfile` untuk aplikasi Go Anda:
     ```dockerfile
     # Gunakan base image untuk Go
     FROM golang:1.19-alpine

     # Set environment variables
     ENV GO111MODULE=on

     # Buat directory kerja
     WORKDIR /app

     # Copy semua file ke directory kerja
     COPY . .

     # Unduh dependencies
     RUN go mod tidy

     # Build aplikasi Go
     RUN go build -o BookFinderBoot .

     # Jalankan aplikasi
     CMD ["./BookFinderBot"]
     ```

3. **Push Dockerfile ke Repositori GitHub**
   - Tambahkan dan commit `Dockerfile` ke repositori Anda, lalu push ke GitHub.

4. **Buat Account Koyeb dan Hubungkan dengan GitHub**
   - Jika belum punya, daftar akun di [Koyeb](https://www.koyeb.com/).
   - Hubungkan akun GitHub Anda dengan Koyeb.

5. **Deploy Aplikasi di Koyeb**
   - Masuk ke dashboard Koyeb.
   - Klik "Create App" untuk membuat aplikasi baru.
   - Pilih GitHub sebagai sumber deploy dan pilih repositori yang telah Anda buat sebelumnya.
   - Pilih branch yang ingin Anda deploy (biasanya `main` atau `master`).
   - Pilih Docker sebagai build environment.
   - Konfigurasi build Docker dengan Dockerfile path (misalnya `Dockerfile` di root proyek).
   - Konfigurasikan environment variables yang diperlukan (misalnya `TELEGRAM_BOT_TOKEN`).
   - Klik "Create and Deploy" untuk memulai proses deployment.

6. **Monitor Deployment**
   - Setelah Anda mengklik "Create and Deploy", Koyeb akan mulai membangun dan men-deploy aplikasi Anda. Anda dapat memantau proses ini melalui dashboard Koyeb.
   - Jika ada error atau masalah, Koyeb akan menampilkan log build dan error yang terjadi, sehingga Anda bisa memperbaiki masalah tersebut.

7. **Testing dan Verifikasi**
   - Setelah deployment berhasil, Anda dapat mengakses aplikasi Anda melalui URL yang diberikan oleh Koyeb.
   - Pastikan aplikasi Anda berjalan dengan baik dan berfungsi sesuai dengan yang diharapkan.

Dengan mengikuti langkah-langkah di atas, Anda akan dapat men-deploy aplikasi Go Anda di Koyeb sebagai web service dengan menggunakan Docker. Pastikan untuk mengatur environment variables yang diperlukan dan memverifikasi bahwa aplikasi Anda berjalan dengan baik setelah deployment.

## [-] Environment Variables

Saat Anda mengonfigurasi aplikasi di Koyeb dan mencapai bagian untuk mengedit environment variables, Anda harus mengisi variabel yang digunakan oleh aplikasi Anda. Berdasarkan kode yang Anda berikan, Anda memerlukan setidaknya satu environment variable: `TELEGRAM_BOT_TOKEN`.

Berikut adalah langkah-langkah untuk mengisi environment variables di Koyeb:

1. **TELEGRAM_BOT_TOKEN**
   - Ini adalah token bot Telegram yang digunakan aplikasi Anda untuk berkomunikasi dengan API Telegram. Anda perlu mendapatkan token ini dari BotFather di Telegram.

Untuk menambahkan environment variable di Koyeb:

1. **Di Koyeb Dashboard**, pada saat Anda mengatur aplikasi Anda, cari bagian **Environment Variables**.

2. **Tambahkan Environment Variable** dengan nama `TELEGRAM_BOT_TOKEN` dan isikan dengan nilai token yang Anda dapatkan dari BotFather.

   - Nama: `TELEGRAM_BOT_TOKEN`
   - Nilai: `your_telegram_bot_token` (ganti dengan token asli yang Anda dapatkan dari BotFather)

3. **Simpan Konfigurasi**. Pastikan Anda menyimpan konfigurasi environment variable sebelum melanjutkan.

Berikut adalah langkah detail dalam bentuk contoh visual (secara umum, karena antarmuka dapat berubah):

1. **Masuk ke Koyeb Dashboard** dan buat atau pilih aplikasi Anda.

2. **Menuju ke Bagian Environment Variables**.
   - Di bagian ini, Anda mungkin akan melihat formulir atau tabel untuk memasukkan environment variables.

3. **Tambahkan Environment Variable**.
   - Klik tombol untuk menambahkan environment variable baru.
   - Masukkan `TELEGRAM_BOT_TOKEN` sebagai nama variabel.
   - Masukkan token bot Telegram Anda sebagai nilainya.

4. **Simpan Perubahan** dan lanjutkan ke langkah berikutnya dalam proses deployment.

Pastikan environment variable sudah diatur dengan benar karena aplikasi Anda bergantung pada variabel tersebut untuk berfungsi dengan baik. Jika ada variabel lain yang diperlukan di masa depan, Anda dapat kembali ke dashboard Koyeb dan menambahkan atau mengedit environment variables sesuai kebutuhan.

Jika Anda memerlukan contoh langkah tambahan atau visual, saya sarankan merujuk ke dokumentasi resmi Koyeb atau tutorial terkait yang mereka sediakan, karena antarmuka pengguna dapat berubah dari waktu ke waktu.

## [-] Deployment Docker

Saat Anda mengonfigurasi deployment Docker di Koyeb, Anda perlu memastikan beberapa hal penting seperti lokasi Dockerfile dan entry point. Berikut adalah panduan untuk mengonfigurasi Dockerfile di Koyeb:

1. **Dockerfile Location**:
   - Ini adalah jalur ke Dockerfile di dalam repositori Anda. Jika Dockerfile Anda berada di root direktori proyek (seperti dalam contoh sebelumnya), Anda hanya perlu mengisi dengan `Dockerfile`.

2. **Build Context**:
   - Ini adalah direktori yang akan digunakan sebagai konteks build Docker. Biasanya ini adalah root dari repositori Anda, jadi Anda bisa mengisi dengan `.` (titik).

3. **Entry Point**:
   - Entry point adalah perintah yang dijalankan saat container dimulai. Dalam kasus Anda, entry point ditentukan di dalam Dockerfile dengan `CMD ["./bot-app"]`, jadi Anda tidak perlu mengisi apa pun di bagian ini jika Koyeb sudah mengambil entry point dari Dockerfile.

Berikut adalah contoh langkah-langkahnya:

### Dockerfile Location

- Isi dengan `Dockerfile` jika file tersebut berada di root direktori repositori Anda.

### Build Context

- Isi dengan `.` (titik) untuk menunjukkan bahwa konteks build adalah direktori root dari repositori Anda.

### Entry Point

- Jika Dockerfile Anda sudah memiliki `CMD ["./bot-app"]`, Anda tidak perlu mengisi bagian ini, karena Docker akan menggunakan entry point yang didefinisikan di Dockerfile.

### Langkah-langkah Detail di Koyeb Dashboard:

1. **Masuk ke Koyeb Dashboard** dan mulai proses deploy untuk aplikasi baru atau yang sudah ada.

2. **Pilih Source Repository**.
   - Pilih repositori GitHub yang berisi kode aplikasi Anda.

3. **Konfigurasi Build Docker**:
   - **Dockerfile Location**: Isi dengan `Dockerfile`.
   - **Build Context**: Isi dengan `.` (titik).

4. **Build and Run Commands**:
   - **Build Command**: Koyeb biasanya menangani ini secara otomatis berdasarkan Dockerfile. Jika Anda memerlukan build command khusus, Anda dapat mengisinya, tetapi biasanya tidak diperlukan.
   - **Run Command (Entry Point)**: Biarkan kosong jika Dockerfile Anda sudah memiliki entry point (`CMD ["./bot-app"]`).

### Contoh Konfigurasi Dockerfile di Koyeb

- **Dockerfile Location**: `Dockerfile`
- **Build Context**: `.`
- **Run Command**: (Kosongkan, karena sudah ada `CMD` di Dockerfile)

Setelah Anda mengisi konfigurasi ini, lanjutkan ke langkah berikutnya dalam proses deployment, seperti menambahkan environment variables, mengatur scaling, dan sebagainya.

Jika Anda mengalami kesulitan atau kesalahan, pastikan untuk memeriksa log build dan deployment yang disediakan oleh Koyeb untuk diagnostik lebih lanjut.

## [-] Jenis Layanan (service type) 

Di Koyeb, jenis layanan (service type) yang Anda pilih bergantung pada jenis aplikasi yang Anda deploy. Untuk aplikasi Go Anda yang merupakan bot Telegram, Anda biasanya memilih "Web Service" karena aplikasi tersebut berjalan secara terus-menerus dan mendengarkan permintaan (meskipun dalam kasus bot Telegram, permintaan ini datang dari webhook atau polling).

Berikut adalah langkah-langkah untuk memilih dan mengkonfigurasi service type di Koyeb:

### Memilih Service Type

1. **Buat atau Pilih Aplikasi di Koyeb Dashboard**:
   - Masuk ke Koyeb Dashboard dan mulai proses deploy aplikasi baru atau pilih aplikasi yang sudah ada.

2. **Pilih Repository Source**:
   - Pilih sumber kode Anda dari GitHub dan branch yang relevan.

3. **Konfigurasi Docker**:
   - Isi lokasi Dockerfile (`Dockerfile`) dan build context (`.`) seperti yang telah dijelaskan sebelumnya.

4. **Pilih Service Type**:
   - Pilih "Web Service" sebagai service type untuk aplikasi Anda. 

5. **Konfigurasi Port dan Skala**:
   - Biasanya, untuk aplikasi web, Anda perlu mengkonfigurasi port. Namun, untuk bot Telegram yang berkomunikasi dengan API Telegram, Anda tidak memerlukan port tertentu karena bot Anda akan menggunakan polling atau webhook.
   - Tetapkan skala sesuai kebutuhan Anda, misalnya jumlah instance dan autoscaling jika diperlukan.

### Langkah-langkah Detail di Koyeb Dashboard

1. **Masuk ke Koyeb Dashboard** dan mulai proses deploy untuk aplikasi baru atau yang sudah ada.

2. **Pilih Source Repository**:
   - Pilih repositori GitHub yang berisi kode aplikasi Anda.

3. **Konfigurasi Build Docker**:
   - **Dockerfile Location**: Isi dengan `Dockerfile`.
   - **Build Context**: Isi dengan `.`.

4. **Pilih Service Type**:
   - Pilih "Web Service".

5. **Port Configuration**:
   - Anda mungkin akan diminta untuk memasukkan port. Untuk aplikasi yang tidak memerlukan port tertentu (seperti bot Telegram menggunakan polling), Anda dapat meninggalkan ini sebagai default atau mengisi dengan port standar seperti `8080`.
   
   Jika aplikasi Anda menggunakan webhook, Anda mungkin perlu mengatur port yang sesuai dengan konfigurasi webhook Telegram.

6. **Scalability Settings**:
   - Tetapkan jumlah instance awal.
   - Atur autoscaling jika diperlukan.

7. **Environment Variables**:
   - Tambahkan environment variables yang diperlukan seperti `TELEGRAM_BOT_TOKEN`.

8. **Review and Deploy**:
   - Tinjau semua konfigurasi Anda dan klik "Create and Deploy".

### Kesimpulan

Dengan memilih "Web Service" sebagai service type dan mengikuti langkah-langkah konfigurasi di atas, Anda akan dapat men-deploy aplikasi bot Telegram Anda di Koyeb dengan benar. Pastikan untuk menambahkan environment variables yang diperlukan dan memeriksa log build serta runtime untuk memastikan semuanya berjalan dengan baik.

Setelah Anda berhasil men-deploy aplikasi di Koyeb, Anda dapat memantau status deployment melalui dashboard Koyeb. Berikut adalah cara untuk memeriksa status dan menerima pemberitahuan:

## [-] Status Deploy

Koyeb mungkin tidak menyediakan notifikasi otomatis melalui email atau layanan lain secara default. Namun, Anda dapat memeriksa status deployment langsung dari dashboard Koyeb. Jika Anda memerlukan notifikasi khusus, Anda mungkin perlu mengonfigurasi layanan monitoring eksternal atau webhook.

### Memeriksa Status Deployment secara Manual

1. **Masuk ke Dashboard Koyeb**:
   - Login ke akun Koyeb Anda dan buka dashboard.

2. **Navigasi ke Aplikasi Anda**:
   - Pilih aplikasi yang baru saja Anda deploy dari daftar aplikasi yang tersedia.

3. **Periksa Status Deployment**:
   - Di halaman aplikasi, Anda akan melihat status deployment terbaru. Ini mencakup informasi apakah deployment berhasil atau gagal.
   - Status seperti "Running" atau "Deployed" menandakan bahwa aplikasi Anda berjalan dengan baik.

4. **Lihat Log Deployment**:
   - Jika terjadi kesalahan atau masalah, Anda dapat melihat log build dan runtime untuk mendapatkan informasi lebih lanjut.
   - Log ini akan memberikan detail yang dapat membantu Anda memperbaiki masalah jika ada.

### Langkah Detail untuk Memeriksa Status Deployment

1. **Login ke Dashboard Koyeb**:
   - Buka [dashboard Koyeb](https://app.koyeb.com/) dan login dengan akun Anda.

2. **Pilih Aplikasi**:
   - Di dashboard utama, pilih aplikasi yang ingin Anda periksa.

3. **Lihat Deployment Status**:
   - Di halaman aplikasi, Anda akan melihat status deployment seperti "Building", "Deploying", atau "Running".
   - Jika deployment berhasil, statusnya akan menjadi "Running" atau "Deployed".

4. **Periksa Logs**:
   - Klik tab "Logs" untuk melihat log build dan runtime.
   - Di sini Anda dapat melihat detail proses build, termasuk pesan kesalahan jika ada.

5. **Monitoring**:
   - Koyeb menyediakan monitoring dan metric untuk aplikasi Anda. Anda dapat memeriksa performa aplikasi dan resource usage.

### Menambahkan Notifikasi Eksternal (Opsional)

Jika Anda ingin menerima notifikasi otomatis, Anda dapat menggunakan layanan monitoring eksternal atau mengkonfigurasi webhook. Misalnya:

- **Integrasi dengan Slack atau Email**:
  - Gunakan layanan monitoring seperti UptimeRobot atau PagerDuty untuk memonitor endpoint aplikasi Anda dan mengirim notifikasi melalui Slack atau Email jika ada perubahan status.

- **Menggunakan Webhook**:
  - Konfigurasikan webhook di Koyeb atau layanan monitoring lainnya untuk mendapatkan notifikasi secara real-time.

### Kesimpulan

Meskipun Koyeb tidak memberikan notifikasi otomatis secara default, Anda dapat dengan mudah memantau status deployment melalui dashboard mereka. Untuk notifikasi otomatis, Anda dapat mengintegrasikan layanan monitoring eksternal atau menggunakan webhook. Pastikan untuk memeriksa log build dan runtime di dashboard Koyeb untuk memastikan bahwa deployment berjalan dengan lancar.

