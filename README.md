# Dashboard Akun Muse

Satu app untuk melihat isi dan kerjaan tiap akun Muse milik Tuan sendiri.

## Konsep

- Setiap akun ditampilkan terpisah: isi, status, dan kerjaan terakhirnya masing-masing.
- Sesi login tiap akun terpisah, seperti profil browser yang berbeda, supaya tidak bentrok.
- Login dilakukan sekali per akun lewat kartu aman (Secure Vault). Dashboard hanya menampilkan, tidak mengambil alih akun.
- Tanpa menggabung token antar akun.
- Tanpa cookie harvesting: tidak ada pengambilan, penyimpanan, atau pemakaian cookie sesi akun lain di luar jalur login resmi.

## Batasan

- Hanya untuk akun milik Tuan sendiri.
- Tidak ada secret (password, token, cookie, API key) yang disimpan di repo ini.
- Repo ini private.
