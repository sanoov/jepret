# Jepret.

Photobox di browser: 4 jepretan jadi satu strip, lengkap dengan tema, stiker, stiker buatan sendiri, GIF, video Story 9:16, dan foto bareng jarak jauh lewat ruang realtime.

- Satu file: `index.html` (tanpa build).
- Ruang foto bareng memakai Supabase Realtime (broadcast + presence). Foto hanya diteruskan ke anggota ruang, tidak disimpan di server.
- Kunci di dalam file adalah *publishable key* Supabase, memang aman untuk website publik.

Deploy: Vercel, Framework Preset **Other**, tanpa build command.
