# Susun Deck — Releases

**Latest version: v2.6.0** — [Download Susun-Deck-portable.exe](https://github.com/arisuuuuuuuu/Susun-Deck-Releases/releases/download/v2.6.0/Susun-Deck-portable.exe) (±65,4 MB, Windows portable). No installation needed — download, double-click, and it runs. Older versions are on the [Releases](https://github.com/arisuuuuuuuu/Susun-Deck-Releases/releases) page.

Susun Deck is a deck builder for Pokémon TCG players who play with English, Indonesian, and Japanese cards. Catalog: 13.935 Indonesian cards across 95 sets, 11.600 English cards, and 11.003 Japanese cards across 94 sets.

## What's new in v2.6.0

- Four deck editor styles (Settings > Appearance > Deck editor style): Classic as before, TCG Live (the deck as a tile grid with quantity badges, category tabs, and a card library on the right), Master Duel (a card detail panel on the left, deck zones in the middle, and a card list with All/Favorites/History tabs on the right), and MDPro3 (a dense filter column, compact result rows, drag-and-drop into deck zones, and a detail panel) — every deck feature works in each style, and switching styles never loses your deck or filters
- A complete visual overhaul: a refined, premium design in both dark and light themes, smooth motion throughout, catalog filters condensed to one row (advanced filters behind the Filter button), and Settings grouped clearly — General & Language, Appearance, Deck, Catalog & images, Data & backup, Advanced, About
- The deck panel now has a tools toolbar: Pull-list, Simulator, Cost & rotation, Match log, and Print proxies — every deck tool in one place without crowding the panel
- Binder pull-list: a physical pull list for your deck — every card's location (binder, page, pocket), loose collection copies, and what's still missing; check cards off as you pull them, then copy or print the list
- A much richer opening-hand simulator: pick up to 5 key cards and see exact (hypergeometric) odds next to simulation results — mulligan chance, chance of a Basic, each key card in the opener, all keys together, and key-card prize odds
- Deck cost & rotation replacements: cost to complete your deck, the value of what you own, and total deck value; every card rotating out in Apr 2027 gets up to 3 post-rotation-legal replacements with a similar role — swaps apply to a copy of your deck, never the original
- "Check Cardtell" links in the shopping list and cost dialog: look up Indonesian market prices, then type in your manual price
- Per-deck match log: record opponent, win/loss/draw, and short notes; overall and per-matchup records, with a compact record chip in the deck panel
- One-click data backup in Settings: export everything (decks with their match logs, collection, binders, favorites, slabs, manual prices, settings) to a single JSON file and restore it anytime — replace everything, or merge without overwriting what you already have
- Print true-size proxies (63×88 mm, 9 per A4/Letter page with cut guides and a PROXY mark) for the full deck or just the cards you don't own yet, with Indonesian, English, or 日本語 card images — test a deck before buying the real cards
- The card-image foundation is stronger and its gaps are closed: Indonesian images load from the official site before any placeholder is shown, Japanese images also come from the official pokemon-card.com alongside TCGdex, and secret/promo cards that exist at no official source now use verified images from TCGCollector, Serebii, and Cardtell (image sources are credited in Settings > About) — 13,929 of 13,935 Indonesian cards and all 11,003 Japanese cards now display in their own language; only 6 Indonesian cards still use a labeled English image (V-UNION pieces and one promo whose only scan is too low-resolution)
- Japanese and alternative-source images download per set just like Indonesian ones (progress, retry, per-set delete); cards still using an English image are clearly labeled "Gambar versi Inggris" — no more silently borrowed images, and all card-image sources are credited in Settings > About
- App security hardened: Electron process boundaries, IPC paths, image protocols, and external links are now strictly validated, with a leaner content security policy
- Measurably faster: lighter catalog scrolling, more responsive +/− clicks, quicker startup, and much lower memory use after browsing the catalog
- Full keyboard navigation: move through the catalog, deck list, binder, and master set with the arrow keys; Enter opens a card, +/− changes quantity, F toggles favorite, Ctrl+K jumps to search, and the panel divider resizes from the keyboard — the full shortcut list lives in Settings > About
- Comfort & readability: a search box in Settings to find options fast, much clearer text in the light theme, larger tap targets on small buttons with compact +/− circles, and illegal cards now carry a clear "⚠ Not legal" badge instead of just fading

## How to use

1. Download `Susun-Deck-portable.exe` above and run it — no installation needed.
2. Your decks, collection, and settings are stored in the `Susun-Deck-data` folder next to the .exe (created automatically; existing data from earlier versions is kept).
3. Indonesian and Japanese card images are optional downloads from Settings → Catalog & images.

> **Note:** Windows may show an "Unknown publisher" / SmartScreen warning because the app is not code-signed yet. Click **More info → Run anyway** to start it. The app is safe to run — it only writes its data folder next to the .exe.

> Unofficial fan-made project, not affiliated with Nintendo, Creatures Inc., GAME FREAK inc., or The Pokémon Company. The source code of this project is private.

---

# Susun Deck — Rilis

**Versi terbaru: v2.6.0** — [Unduh Susun-Deck-portable.exe](https://github.com/arisuuuuuuuu/Susun-Deck-Releases/releases/download/v2.6.0/Susun-Deck-portable.exe) (±65,4 MB, Windows portable). Tanpa instalasi — unduh, klik ganda, langsung jalan. Versi lama ada di halaman [Releases](https://github.com/arisuuuuuuuu/Susun-Deck-Releases/releases).

Susun Deck adalah aplikasi penyusun deck untuk pemain Pokémon TCG yang memakai kartu Bahasa Inggris, Indonesia, maupun Jepang. Katalog: 13.935 kartu Indonesia dari 95 set, 11.600 kartu Inggris, dan 11.003 kartu Jepang dari 94 set.

## Yang baru di v2.6.0

- Empat gaya editor deck (Pengaturan > Tampilan > Gaya editor deck): Klasik seperti biasa, TCG Live (deck sebagai grid ubin dengan lencana jumlah, tab kategori, dan perpustakaan kartu di kanan), Master Duel (panel detail kartu di kiri, zona deck di tengah, daftar kartu dengan tab Semua/Favorit/Riwayat di kanan), dan MDPro3 (kolom filter padat, hasil daftar ringkas, seret-tempel ke zona deck, panel detail) — semua fitur deck tetap lengkap di setiap gaya, dan berganti gaya tidak menghilangkan deck maupun filtermu
- Tampilan dirombak total: desain baru yang rapi dan premium di tema gelap maupun terang, animasi halus di semua interaksi, filter katalog ringkas dalam satu baris (filter lanjutan di balik tombol Filter), dan Pengaturan yang dikelompokkan jelas — Umum & Bahasa, Tampilan, Deck, Katalog & gambar, Data & cadangan, Lanjutan, Tentang
- Panel deck kini punya toolbar alat: Pull-list, Simulator, Biaya & rotasi, Catatan match, dan Cetak proxy — semua alat deck dalam satu tempat tanpa membuat panel ramai
- Pull-list dari binder: daftar ambil fisik untuk deck-mu — lokasi tiap kartu (binder, halaman, kantong), kartu dari koleksi lepas, dan yang belum punya; centang sambil mengambil, lalu salin atau cetak daftarnya
- Simulator tangan awal jauh lebih lengkap: pilih sampai 5 kartu kunci dan lihat peluang tepatnya (hipergeometrik) berdampingan dengan hasil simulasi — peluang mulligan, peluang ada Basic, peluang kartu kunci di tangan awal, semua kunci sekaligus, dan peluang kartu kunci ter-prize
- Biaya deck & saran pengganti rotasi: lihat biaya melengkapi deck, nilai kartu yang sudah dimiliki, dan total nilai deck; untuk tiap kartu yang keluar pada rotasi Apr 2027 ada sampai 3 saran pengganti yang legal setelah rotasi dengan fungsi serupa — penggantian diterapkan ke salinan deck, deck aslimu tidak berubah
- Tautan "Cek Cardtell" kini ada di daftar belanja dan dialog biaya: periksa harga pasar Indonesia, lalu isi harga manualnya
- Catatan match per deck: catat lawan, hasil menang/kalah/seri, dan catatan singkat; statistik rekor keseluruhan dan per lawan, dengan chip rekor ringkas di panel deck
- Cadangan data satu klik di Pengaturan: ekspor semua datamu (deck beserta catatan match, koleksi, binder, favorit, slab, harga manual, pengaturan) ke satu file JSON, dan pulihkan kapan saja — mode ganti semua, atau gabungkan tanpa menimpa data yang sudah ada
- Cetak proxy ukuran kartu asli (63×88 mm, 9 per halaman A4/Letter lengkap dengan garis potong dan tanda PROXY) untuk deck penuh atau kartu yang belum punya saja, dengan pilihan bahasa gambar Indonesia, English, atau 日本語 — untuk tes deck sebelum membeli kartu aslinya
- Pondasi gambar kartu diperkuat dan celahnya ditutup: gambar Indonesia dimuat dari situs resmi sebelum placeholder ditampilkan, gambar Jepang juga berasal dari situs resmi pokemon-card.com selain TCGdex, dan kartu rahasia/promo yang tidak ada di sumber resmi mana pun kini memakai gambar terverifikasi dari TCGCollector, Serebii, dan Cardtell (sumber gambar dicantumkan di Pengaturan > Tentang) — 13.929 dari 13.935 kartu Indonesia dan seluruh 11.003 kartu Jepang kini tampil dengan gambar bahasanya sendiri; hanya 6 kartu Indonesia yang masih memakai gambar Inggris berlabel (keping V-UNION dan satu promo beresolusi terlalu rendah)
- Gambar Jepang dan gambar sumber alternatif bisa diunduh per set seperti gambar Indonesia (progres, coba lagi, hapus per set); kartu yang masih memakai gambar Inggris ditandai jelas "Gambar versi Inggris" — tidak ada lagi gambar pinjaman diam-diam, dan sumber semua gambar kartu dicantumkan di Pengaturan > Tentang
- Keamanan aplikasi diperkeras: batas proses Electron, jalur IPC, protokol gambar, dan tautan eksternal kini divalidasi ketat, dengan kebijakan keamanan konten yang lebih ramping
- Performa ditingkatkan terukur: gulir katalog lebih ringan, klik +/− lebih responsif, aplikasi lebih cepat siap, dan pemakaian memori sesudah menelusuri katalog turun jauh
- Navigasi keyboard menyeluruh: jelajahi katalog, daftar deck, binder, dan master set dengan tombol panah; Enter membuka kartu, +/− mengubah jumlah, F menandai favorit, Ctrl+K melompat ke pencarian, dan pembatas panel bisa digeser dengan keyboard — daftar pintasan lengkap ada di Pengaturan > Tentang
- Kenyamanan & keterbacaan: pencarian di Pengaturan untuk menemukan opsi dengan cepat, teks tema terang yang jauh lebih jelas dibaca, tombol kecil yang lebih mudah diklik dengan lingkaran +/− yang ringkas, dan kartu tidak legal kini ditandai lencana "⚠ Tidak legal" yang jelas (tidak hanya memudar)

## Cara pakai

1. Unduh `Susun-Deck-portable.exe` di atas dan jalankan — tanpa instalasi.
2. Deck, koleksi, dan pengaturan tersimpan di folder `Susun-Deck-data` di sebelah .exe (dibuat otomatis; data dari versi sebelumnya tetap dipakai).
3. Gambar kartu Indonesia dan Jepang adalah unduhan opsional dari Pengaturan → Katalog & gambar.

> **Catatan:** Windows mungkin menampilkan peringatan "Unknown publisher" / SmartScreen karena aplikasi ini belum ditandatangani digital. Klik **More info → Run anyway** untuk menjalankannya. Aplikasi ini aman dijalankan — ia hanya menulis folder datanya di samping .exe.

> Proyek fan-made tidak resmi, tidak berafiliasi dengan Nintendo, Creatures Inc., GAME FREAK inc., atau The Pokémon Company. Source code proyek ini bersifat privat.
