# Selamat datang di panduan OpenSID Web!
## OpenSID Web

[OpenSID Web](https://github.com/OpenSIDWeb) adalah Sistem Informasi Desa  (SID) yang merupakan pengembangan dari aplikasi web [OpenSID](https://github.com/eddieridwan/OpenSID/). OpenSID Web dibangun untuk mengembangkan SID yang memiliki UI/UX yang menarik, dan memiliki performa yang baik. Anda dapat bergabung dengan komunitas OpenSID dan OpenSID Web di [https://www.facebook.com/groups/OpenSID](https://www.facebook.com/groups/OpenSID).

## Spesifikasi OpenSIDWeb

OpenSIDWeb akan dikembangkan mengikuti ketentuan berikut:

1. Menyediakan tampilan yang menarik dan mudah dibaca di segala jenis perangkat, termasuk pada layar PC/laptop, tablet maupun smartphone. 
2. Menyediakan setting yang memungkinkan pengguna mengubah penampilan web sesuai selera pengguna, tanpa mengorbankan rancangan dasar UI/UX yang dianut.
3. Menggunakan API untuk mengakses database OpenSID. OpenSIDWeb tidak mengurusi data penduduk, data aset atau data desa lainnya yang semuanya dikelola di aplikasi OpenSID. Walaupun demikian, OpenSIDWeb dapat mengelola data untuk mengatur penampilan web.

## Spesifikasi API OpenSID

API OpenSID awalnya akan diterapkan di repo OpenSIDWeb. Nantinya, API ini bisa juga merupakan bagian dari situs OpenSID atau merupakan repo tersendiri yang dapat digunakan desa untuk menyediakan akses ke database OpenSID.

API OpenSID akan dikembangkan mengikuti ketentuan berikut:

1. Menyediakan otentikasi untuk menjaga agar API hanya digunakan oleh yang berhak.
2. Menyediakan logging agar akses data ter-rekam dan dapat diperiksa.
3. Menyediakan data dalam format yang memungkinkan ber-ragam client/UI sebagai front-end OpenSID. Termasuk juga mendukung wpsid-shortcode yang dibuat oleh I Made Wirawan (https://github.com/simasta/wpsid-shortcode).
4. Mendukung penampilan semua data OpenSID yang boleh ditampilkan kepada publik.
5. Mendukung interaksi warga dengan Pemerintah Desa melalui Layanan Mandiri.
6. Mengikuti proses penerbitan versi yang sistematis dan yang umum berlaku bagi API, supaya developer yang menggunakan API OpenSID mempunyai kepastian fungsi yang berlaku dan fungsi yang akan di-_deprecate_.

Panduan API OpenSID ada di [[API OpenSID]].
