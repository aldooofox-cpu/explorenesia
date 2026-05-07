# CMS Next.js - TODO

- [ ] Scaffold project Next.js di folder `cms/`
- [ ] Tambahkan konfigurasi port CMS: 3001 dan ENV `API_BASE_URL`
- [ ] Buat auth CMS (statis): login/logout admin/admin menggunakan localStorage
- [ ] Buat guard agar halaman `/admin/*` butuh login
- [ ] Buat layer API client: `src/lib/api.ts`
- [ ] Halaman `/admin/wisata`: CRUD wisata
- [ ] Halaman `/admin/trip`: CRUD trip + filter by `wisataId`
- [ ] Halaman `/admin/booking`: list booking + update status (`pending`/`paid`)
- [ ] Dokumentasi singkat cara run di `cms/README.md`
- [ ] Tes manual: pastikan semua endpoint terhubung ke NestJS (port 3000)

