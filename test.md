Aplikasi mobile FerryKepri ini dirancang khusus untuk platform Android dengan minimum SDK 26, dikembangkan menggunakan bahasa pemrograman Kotlin, serta memanfaatkan modern UI Toolkit Jetpack Compose dan Material Design 3 untuk membangun antarmuka yang bersih dan responsif. Manajemen state pada aplikasi ini dikelola secara reaktif menggunakan perpaduan ViewModel dan StateFlow, sedangkan navigasi antar halaman diatur melalui Navigation Compose. Seluruh kebutuhan data operasional didukung oleh DummyData lokal yang disimpan langsung di dalam kode program, sementara perancangan desain antarmuka awalnya disiapkan menggunakan Google Stitch.

Secara keseluruhan, aplikasi ini memiliki total tujuh halaman (screen) utama yang masing-masing memiliki fungsi spesifik, dimulai dari halaman Splash yang menampilkan logo aplikasi dan berpindah otomatis ke halaman Login, tempat pengguna melakukan autentikasi menggunakan akun dummy. Setelah berhasil masuk, pengguna akan diarahkan ke halaman Beranda untuk mengisi form pencarian rute perjalanan feri. Hasil dari pencarian tersebut akan ditampilkan pada halaman Hasil Jadwal, di mana pengguna dapat melihat daftar jadwal serta mengurutkannya berdasarkan jam atau harga. Ketika salah satu jadwal dipilih, aplikasi akan membuka halaman Detail Jadwal guna menampilkan informasi lengkap mengenai kapal, jumlah penumpang, rincian biaya, serta tombol pemesanan tiket. Selain itu, aplikasi ini juga menyediakan halaman Favorit untuk melihat daftar rute yang disimpan serta halaman Tiket untuk memantau daftar tiket yang telah dipesan maupun tiket konfirmasi. Di samping ketujuh halaman utama tersebut, terdapat pula tampilan kondisi offline khusus yang otomatis muncul apabila koneksi internet perangkat terputus.

Fitur fungsional yang disematkan dalam aplikasi ini dirancang untuk memberikan pengalaman interaktif bagi pengguna. Fitur pertama adalah Cari dan Filter Jadwal, yang memungkinkan pengguna memilih pelabuhan asal, pelabuhan tujuan, serta tanggal keberangkatan, dengan opsi pengurutan hasil berdasarkan jam ataupun harga. Fitur kedua adalah Favorit, di mana pengguna dapat dengan mudah menambah maupun menghapus jadwal pilihan ke dalam daftar tersimpan hanya dengan menekan ikon hati. Fitur ketiga berupa Simulasi Pemesanan Tiket, yang memungkinkan pengguna mengatur jumlah penumpang kategori dewasa maupun anak-anak, di mana total biaya keseluruhan akan dihitung secara otomatis sebelum tiket diterbitkan setelah mendapatkan konfirmasi. Sebagai nilai tambah (bonus), aplikasi ini juga dilengkapi dengan fitur Riwayat dan Pembatalan Tiket, yang membuat tiket-tiket yang telah dipesan tersimpan dengan baik di dalam daftar dan dapat dibatalkan jika diperlukan.

Seluruh rute dan data pendukung di dalam aplikasi ini disesuaikan dengan konteks penyeberangan lokal, mencakup pelabuhan asal di Batam yang terdiri dari Batam Centre, Harbour Bay, Sekupang, dan Waterfront City, serta pelabuhan tujuan di Singapura meliputi HarbourFront dan Tanah Merah. Operasional pelayaran disimulasikan melalui beberapa operator fiktif seperti Batam Fast, Horizon Fast Ferry, Sindo Ferry, dan Majestic Fast Ferry, yang didukung oleh total 14 jadwal dua arah lengkap dengan informasi durasi, harga tiket dewasa dan anak, nama kapal, serta fasilitas pendukung. Untuk mengakses sistem, disediakan akun dummy khusus dengan alamat email mahasiswa@trpl.ac.id dan kata sandi 123456. Dari sisi estetika dan tata letak, antarmuka dirancang dengan tema warna biru modern, komponen kartu putih bersudut membulat, header bergelombang bertema laut, serta ikon-ikon bertema kapal yang konsisten menggunakan komponen dasar seperti Button, OutlinedTextField, Card, LazyColumn, Chip, dan Bottom Navigation Bar.

3. Alur Aplikasi
Alur penggunaan aplikasi FerryKepri dirancang secara sistematis agar memberikan pengalaman navigasi yang intuitif bagi pengguna. Saat pertama kali dijalankan, pengguna akan melihat halaman Splash selama kurang lebih dua detik sebelum aplikasi secara otomatis mengarahkan perpindahan ke halaman Login. Pada halaman Login, pengguna diminta memasukkan alamat email dan kata sandi; jika data yang dimasukkan valid, sistem akan langsung membawa pengguna masuk ke halaman Beranda. Sebaliknya, apabila proses autentikasi gagal, aplikasi akan menampilkan pesan kesalahan dan pengguna tetap berada di halaman Login.

Setibanya di halaman Beranda, pengguna dapat menentukan pelabuhan asal, pelabuhan tujuan, serta tanggal keberangkatan, lalu menekan tombol pencarian untuk memproses data. Jika masukan memenuhi ketentuan, sistem akan mengarahkan pengguna ke halaman Hasil Jadwal, tempat di mana mereka dapat menyortir daftar jadwal berdasarkan preferensi jam atau harga. Pengguna kemudian dapat memilih salah satu jadwal spesifik untuk melihat halaman Detail Jadwal, di mana mereka berinteraksi dengan ikon hati untuk memperbarui status favorit, serta mengatur jumlah penumpang dewasa dan anak guna memperbarui rincian biaya secara otomatis. Setelah menekan tombol pesan tiket, sistem memvalidasi masukan dan jika berhasil, tiket akan diterbitkan serta layar konfirmasi tiket akan ditampilkan. Melalui komponen bottom navigation, pengguna memiliki kebebasan untuk mengakses menu Favorit maupun Tiket (riwayat) kapan saja dari berbagai halaman, termasuk melakukan pembatalan tiket apabila diperlukan.

Perpindahan antar halaman dalam arsitektur aplikasi ini diatur secara ketat berdasarkan aksi pengguna. Halaman Splash secara otomatis mengalir menuju Login setelah durasi waktu habis. Dari halaman Login, aksi tombol masuk yang valid akan membawa pengguna ke Beranda. Pada halaman Beranda, penekanan tombol cari jadwal atau pemilihan rute populer akan mengarahkan pengguna menuju Hasil Jadwal. Selanjutnya, pemilihan salah satu item jadwal di halaman Hasil Jadwal akan membuka Detail Jadwal, sementara tombol kembali akan mengembalikan pengguna ke Beranda. Di dalam halaman Detail Jadwal, aksi menekan tombol pemesanan yang valid akan mengarah ke halaman Tiket, sedangkan penekanan ikon hati akan mempertahankan posisi pengguna di halaman detail sambil memperbarui status favorit secara langsung. Penggunaan bottom navigation memungkinkan perpindahan fleksibel ke tab Beranda, Favorit, atau Tiket, di mana halaman Favorit juga dapat mengarahkan kembali ke Detail Jadwal jika salah satu jadwal tersimpan dipilih, dan halaman Tiket memungkinkan proses pembatalan tiket tanpa memindahkan pengguna dari halaman tersebut.

Selain alur normal, aplikasi ini juga dilengkapi dengan mekanisme Penanganan Error yang komprehensif guna mencegah terjadinya force close. Apabila kolom email atau kata sandi dikosongkan saat login, sistem akan menampilkan pesan peringatan di bawah kolom terkait serta melalui Snackbar, sementara format email yang tidak sesuai akan memicu pesan peringatan khusus format email. Kesalahan pengisian kredensial seperti salah email atau kata sandi ditangani melalui kemunculan Snackbar pemberitahuan. Pada halaman pencarian, sistem mencegah kesalahan logika seperti pemilihan pelabuhan asal dan tujuan yang sama atau pengisian tanggal kosong, salah format, maupun pemilihan tanggal di masa lalu dengan memunculkan pesan validasi yang sesuai. Jika pencarian tidak menemukan hasil, aplikasi menampilkan tampilan khusus bertuliskan "Jadwal tidak ditemukan". Begitu pula pada proses pemesanan, jumlah penumpang dewasa yang kurang dari satu atau total penumpang yang melebihi batas delapan orang akan langsung dicegah melalui Snackbar peringatan agar pemesanan dibatalkan. Terakhir, jika koneksi internet perangkat terputus mendadak, aplikasi secara responsif mengalihkan tampilannya ke layar khusus "Tidak Ada Kondisi Koneksi" lengkap dengan tombol coba lagi, sementara kendala tak terduga dalam pengolahan data ditangkap menggunakan blok try-catch untuk direpresentasikan sebagai state Error yang aman bagi stabilitas aplikasi

Alur dan Langkah Pengerjaan
Pengerjaan proyek aplikasi FerryKepri ini dilakukan secara bertahap dan sistematis, dengan seluruh prosesnya direkam secara real-time dalam bentuk vlog. Tahap pertama dimulai dengan menentukan topik serta menetapkan nama aplikasi, yaitu FerryKepri: Jadwal Ferry Batam–Singapura. Langkah kedua dilanjutkan dengan merumuskan fitur-fitur fungsional, menentukan daftar halaman (screen) yang dibutuhkan, serta menyiapkan data tiruan (dummy data). Pada tahap ketiga, perancangan antarmuka visual atau UI dirancang menggunakan Google Stitch yang menghasilkan tujuh rancangan layar utama beserta satu kondisi tampilan offline. Langkah keempat berlanjut pada pembuatan project baru di Android Studio dengan tipe Empty Activity menggunakan Jetpack Compose, sekaligus menambahkan seluruh dependency yang diperlukan agar proyek siap dikembangkan.

Memasuki tahap kelima, pengembang mulai membuat model data dan data tiruan yang masing-masing didefinisikan di dalam file Models.kt dan DummyData.kt. Tahap keenam berfokus pada pembuatan fungsi validasi masukan pengguna yang diletakkan pada file Validators.kt. Selanjutnya pada tahap ketujuh, dibuatlah FerryViewModel.kt untuk mengelola state pencarian, daftar favorit, serta data tiket secara reaktif. Tahap kedelapan mencakup perancangan tema aplikasi di Theme.kt yang mengatur skema warna serta tipografi. Langkah kesembilan adalah membangun sistem navigasi antar halaman menggunakan file Routes.kt dan AppNavHost.kt. Pada tahap kesepuluh, implementasi layar dilakukan satu persatu secara berurutan mulai dari Splash, Login, Beranda, Hasil Jadwal, Detail, Favorit, hingga layar Tiket yang ditempatkan di dalam folder ui/screens.

Tahap kesebelas melibatkan penambahan mekanisme penanganan koneksi internet serta perancangan layar khusus offline beserta komponen Snackbar. Langkah kedua belas diisi dengan pengujian aplikasi secara menyeluruh, termasuk melakukan uji rotasi layar dan mendokumentasikannya ke dalam tabel pengujian. Pada tahap ketiga belas, seluruh kode sumber diunggah secara bertahap ke dalam repository GitHub untuk memastikan ketersediaan versi yang aman. Tahap terakhir atau keempat belas ditutup dengan penyusunan laporan dalam format PDF serta pengunggahan tautan video vlog pengerjaan.

5. Implementasi dan Source Code Inti
Struktur direktori proyek disusun secara terstruktur di dalam folder app/src/main/java/com/example/ferrykepri/, yang mencakup subdirektori data/ untuk menyimpan file Models.kt, DummyData.kt, dan Validators.kt, subdirektori viewmodel/ untuk FerryViewModel.kt, subdirektori navigation/ untuk Routes.kt dan AppNavHost.kt, serta subdirektori ui/ yang berisi tema dan kumpulan layar (screens), di samping file utama MainActivity.kt.

Untuk bagian model data, kelas Schedule merepresentasikan struktur data jadwal feri, sedangkan Ticket digunakan untuk menampung data tiket yang telah dipesan oleh pengguna. Selain itu, digunakan pula SearchState berbasis sealed interface untuk merepresentasikan berbagai kondisi pencarian secara dinamis mulai dari tahap Idle, Loading, Success, Empty, hingga kondisi Error agar tampilan antarmuka dapat beradaptasi tanpa risiko mengalami crash.

data class Schedule(    val id: Int,    val operator: String,    val origin: String,    val destination: String,    val departTime: String,    val durationMin: Int,    val priceAdult: Int,    val priceChild: Int,    val vessel: String,    val facilities: List<String>)sealed interface SearchState {    data object Idle : SearchState    data object Loading : SearchState    data class Success(val results: List<Schedule>) : SearchState    data object Empty : SearchState    data class Error(val message: String) : SearchState}
Dalam hal validasi masukan, setiap fungsi dirancang untuk mengembalikan pesan kesalahan berupa teks string apabila ditemukan ketidaksesuaian, atau mengembalikan nilai null jika data yang dimasukkan sudah valid. Pendekatan modular ini memastikan aturan validasi terpisah secara bersih dari komponen tampilan sehingga lebih mudah diuji dan digunakan kembali.
fun search(origin: String, destination: String, date: String): String? {    if (origin.isBlank()) return "Pilih pelabuhan asal"    if (destination.isBlank()) return "Pilih pelabuhan tujuan"    if (origin == destination) return "Asal dan tujuan tidak boleh sama"    if (date.isBlank()) return "Tanggal tidak boleh kosong"    return try {        val d = LocalDate.parse(date, fmt)        if (d.isBefore(LocalDate.now())) "Tanggal tidak boleh di masa lalu" else null    } catch (e: DateTimeParseException) {        "Format tanggal harus dd-MM-yyyy"    }}
Manajemen state utama di dalam aplikasi ditangani melalui FerryViewModel yang membungkus state pencarian, daftar favorit, serta riwayat tiket ke dalam bentuk StateFlow. ViewModel ini diinisialisasi satu kali pada level AppNavHost agar dapat dibagikan secara bersama-sama oleh seluruh halaman, sehingga data tidak akan hilang ketika terjadi rotasi layar maupun saat pengguna berpindah-pindah halaman. Sementara itu, untuk penampungan form input yang belum dikirim, digunakan pendekatan rememberSaveable pada komponen composable.
class FerryViewModel : ViewModel() {    private val _searchState = MutableStateFlow<SearchState>(SearchState.Idle)    val searchState = _searchState.asStateFlow()    private val _favorites = MutableStateFlow<Set<Int>>(emptySet())    val favorites = _favorites.asStateFlow()    private val _tickets = MutableStateFlow<List<Ticket>>(emptyList())    val tickets = _tickets.asStateFlow()}
Fitur pertama berupa pencarian dan filter jadwal berjalan dengan memvalidasi parameter masukan terlebih dahulu. Jika validasi terpenuhi, state akan diubah menjadi Loading (yang disimulasikan menggunakan jeda waktu delay), kemudian data jadwal difilter berdasarkan pelabuhan asal dan tujuan, serta diurutkan sesuai dengan preferensi pilihan pengguna di dalam blok penanganan eksepsi try-catch.
fun search(origin: String, destination: String, date: String) {    Validators.search(origin, destination, date)?.let {        _searchState.value = SearchState.Error(it); return    }    viewModelScope.launch {        _searchState.value = SearchState.Loading        try {            delay(600)            lastResults = DummyData.schedules.filter {                it.origin == origin && it.destination == destination            }            publishResults()        } catch (e: Exception) {            _searchState.value = SearchState.Error("Terjadi kesalahan: ${e.message}")        }    }}
Fitur kedua berkaitan dengan pengelolaan daftar favorit, di mana data favorit disimpan ke dalam sebuah himpunan (set) yang berisi ID jadwal. Fungsi toggleFavorite bertugas menambahkan atau menghapus ID tersebut sehingga perubahan status ikon hati dapat langsung terlihat secara seketika di seluruh halaman aplikasi.
fun toggleFavorite(scheduleId: Int) {    val now = _favorites.value    if (scheduleId in now) {        _favorites.value = now - scheduleId    } else {        _favorites.value = now + scheduleId    }}
Fitur ketiga mencakup simulasi pemesanan dan perhitungan total harga, di mana total biaya diperoleh dari kalkulasi harga tiket dewasa dan anak dikalikan dengan jumlah masing-masing penumpang. Proses pembuatan tiket hanya akan dilanjutkan apabila validasi jumlah penumpang dinyatakan lolos oleh sistem.
fun calcTotal(s: Schedule, adults: Int, children: Int) =    s.priceAdult * adults + s.priceChild * childrenfun book(s: Schedule, date: String, adults: Int, children: Int): Ticket? {    Validators.booking(adults, children)?.let { toast(it); return null }    val ticket = Ticket(        id = "FK-%04d".format(ticketCounter++),        schedule = s, date = date, adults = adults, children = children,        total = calcTotal(s, adults, children)    )    _tickets.value = listOf(ticket) + _tickets.value    return ticket}
Terakhir, dari sisi navigasi, aplikasi menerapkan pustaka Navigation Compose di mana setiap halaman didefinisikan melalui rute tersendiri, termasuk halaman detail yang menerima argumen berupa parameter scheduleId untuk menampilkan informasi spesifik secara akurat.
NavHost(nav, startDestination = Routes.SPLASH) {    composable(Routes.SPLASH) { /* SplashScreen */ }    composable(Routes.LOGIN) { /* LoginScreen */ }    composable(Routes.HOME) { /* HomeScreen */ }    composable(
        Routes.DETAIL,
        arguments = listOf(navArgument("scheduleId") { type = NavType.IntType })
    ) { /* DetailScreen */ }}

---

6. Catatan Implementasi, Keputusan, dan Hasil Pengujian

Bagian ini merupakan catatan kerja bersama yang diperbarui selama proses pengembangan. Isinya mencakup keputusan yang diambil saat implementasi, daftar file yang dibuat, hasil pengujian, kendala yang ditemukan beserta perbaikannya, serta sisa pekerjaan.

Terakhir diperbarui: 14 November 2026.

6.1 Status Tahapan Pengerjaan

| Tahap | Aktivitas | Status |
|---|---|---|
| 1 | Menentukan topik dan nama aplikasi FerryKepri | Selesai |
| 2 | Merumuskan fitur, daftar screen, dan dummy data | Selesai |
| 3 | Perancangan UI dengan Google Stitch (7 layar + offline) | Selesai |
| 4 | Membuat project Android Studio dan menambahkan dependency | Selesai |
| 5 | Membuat Models.kt dan DummyData.kt | Selesai |
| 6 | Membuat Validators.kt | Selesai |
| 7 | Membuat FerryViewModel.kt | Selesai |
| 8 | Menyusun tema di Theme.kt | Selesai |
| 9 | Membuat Routes.kt dan AppNavHost.kt | Selesai |
| 10 | Implementasi 7 layar utama | Selesai |
| 11 | Deteksi koneksi, layar offline, Snackbar | Selesai |
| 12 | Pengujian menyeluruh termasuk rotasi layar | Berjalan (uji fungsional emulator selesai; uji rotasi formal menyusul) |
| 13 | Unggah kode ke GitHub | Belum |
| 14 | Laporan PDF dan tautan vlog | Belum |

6.2 Keputusan Implementasi

Keputusan berikut diambil setelah membandingkan dokumen spesifikasi (test.md) dengan delapan gambar desain dari Google Stitch.

| Aspek | Keputusan | Alasan |
|---|---|---|
| Cakupan desain | Mengikuti desain, tetapi fitur inti didahulukan | Desain jauh lebih kaya daripada spesifikasi; elemen non-inti ditampilkan statis agar aplikasi tetap selesai dan stabil |
| Bahasa antarmuka | Indonesia penuh | Sesuai test.md dan kebutuhan laporan; teks Inggris pada desain diterjemahkan |
| Rumus total biaya | Total = (harga dewasa × jumlah dewasa) + (harga anak × jumlah anak) | Sesuai test.md; pajak dan diskon pada desain tidak dipakai |
| Batas penumpang | Maksimal 8 orang per tiket, dewasa minimal 1 | Sesuai aturan validasi test.md (desain menulis "Maks. 4") |
| Elemen dekoratif | Tampil sesuai desain, tetapi statis | Pill ID/SG, lonceng, avatar, tombol Google/Singpass, Daftar, Lupa Kata Sandi, QR, PDF, dan Wallet tidak memiliki logika bisnis di test.md |
| Tab "Simulasi Kosong" | Dipertahankan | Memudahkan demonstrasi state "Jadwal tidak ditemukan" saat presentasi |
| Pesan dari ViewModel | SharedFlow<String> yang dikoleksi di composable | ViewModel tidak memiliki Context sehingga tidak bisa memanggil Toast secara langsung |
| Siklus hidup ViewModel | Dibuat satu kali di level AppNavHost | State pencarian, favorit, dan tiket tetap hidup saat rotasi maupun perpindahan halaman |
| State form | rememberSaveable | Input form tidak hilang saat rotasi layar |
| Tema | Selalu light mode dengan palet biru FerryKepri | Desain hanya menyediakan mode terang; dynamic color dimatikan agar warna konsisten |

6.3 Konfigurasi Proyek

- Bahasa: Kotlin 2.2.10, Android Gradle Plugin 9.4.1.
- compileSdk 37, targetSdk 37, minSdk 26 (dinaikkan dari 24 karena java.time.LocalDate membutuhkan API 26).
- Compose BOM 2026.02.01, Material 3 1.4.0.
- Dependency tambahan: androidx.navigation:navigation-compose 2.10.2, androidx.lifecycle:lifecycle-viewmodel-compose 2.11.0, androidx.lifecycle:lifecycle-runtime-compose 2.11.0, androidx.compose.material:material-icons-extended.
- Permission pada AndroidManifest.xml: android.permission.INTERNET dan android.permission.ACCESS_NETWORK_STATE.
- Nama aplikasi pada strings.xml diubah menjadi "FerryKepri".
- MainActivity menggunakan enableEdgeToEdge dengan status bar transparan dan ikon terang.

6.4 File yang Dibuat

| File | Isi |
|---|---|
| data/Models.kt | Schedule, Ticket, SearchState (sealed interface), SearchQuery, SortOption |
| data/DummyData.kt | 14 jadwal dua arah, daftar pelabuhan, daftar operator, akun dummy, rute populer |
| data/Validators.kt | Validasi login, pencarian, dan pemesanan |
| data/Formatters.kt | Format Rupiah, perkiraan SGD, jam tiba, label durasi, format tanggal Indonesia |
| data/NetworkMonitor.kt | rememberNetworkStatus, NetworkStatus, Context.hasInternet |
| viewmodel/FerryViewModel.kt | StateFlow pencarian, favorit, tiket aktif, tiket dibatalkan, sort, query terakhir, SharedFlow pesan |
| navigation/Routes.kt | Konstanta rute dan helper detail(scheduleId) |
| navigation/AppNavHost.kt | FerryApp, NavHost, bottom navigation, penanganan Snackbar global, overlay offline |
| ui/components/Components.kt | WaveBottom, FerryHeader, FerryTopBar, FerryCard, TagBadge, SectionTitle, EmptyState, PortDropdownField, ScheduleCard |
| ui/theme/Color.kt, Theme.kt, Type.kt | Palet biru, color scheme, tipografi |
| ui/screens/SplashScreen.kt | Splash 2 detik, logo, chip rute, indikator loading |
| ui/screens/LoginScreen.kt | Form login, validasi inline, Snackbar, tombol sosial statis |
| ui/screens/HomeScreen.kt | Form pencarian, dropdown pelabuhan, swap, date picker, rute populer, jadwal hari ini |
| ui/screens/ResultsScreen.kt | Tab hasil/simulasi kosong, sorting, ringkasan rute, kartu jadwal |
| ui/screens/DetailScreen.kt | Info kapal, rute, cuaca, kabin, terminal, stepper penumpang, rincian biaya, tombol pesan |
| ui/screens/FavoritesScreen.kt | Filter rute, daftar favorit, empty state |
| ui/screens/TicketsScreen.kt | Tab Aktif/Dibatalkan, kartu tiket, QR dekoratif, dialog pembatalan |
| ui/screens/OfflineScreen.kt | Layar "Tidak Ada Koneksi", tombol Coba Lagi, tiket tersimpan offline |
| MainActivity.kt | Entry point, edge-to-edge, memanggil FerryApp |

6.5 Data Dummy yang Digunakan

Akun dummy: mahasiswa@trpl.ac.id / 123456.

| ID | Operator | Rute | Jam | Durasi | Dewasa | Anak | Kapal |
|---|---|---|---|---|---|---|---|
| 1 | Batam Fast | Batam Centre → HarbourFront | 08:30 | 70 m | Rp 430.000 | Rp 330.000 | MV Ocean Dragon |
| 2 | Majestic Fast Ferry | Batam Centre → HarbourFront | 09:45 | 70 m | Rp 450.000 | Rp 350.000 | Majestic Flair |
| 3 | Sindo Ferry | Batam Centre → HarbourFront | 10:40 | 70 m | Rp 420.000 | Rp 320.000 | Sindo Express |
| 4 | Batam Fast | Batam Centre → HarbourFront | 12:30 | 70 m | Rp 430.000 | Rp 330.000 | MV Wavemaster 5 |
| 5 | Batam Fast | HarbourFront → Batam Centre | 08:10 | 70 m | Rp 430.000 | Rp 330.000 | MV Ocean Dragon |
| 6 | Majestic Fast Ferry | HarbourFront → Batam Centre | 09:45 | 70 m | Rp 450.000 | Rp 350.000 | Majestic Glory |
| 7 | Sindo Ferry | HarbourFront → Batam Centre | 10:40 | 70 m | Rp 420.000 | Rp 320.000 | Sindo Express |
| 8 | Sindo Ferry | HarbourFront → Batam Centre | 18:30 | 70 m | Rp 420.000 | Rp 320.000 | Sindo Express |
| 9 | Horizon Fast Ferry | Harbour Bay → HarbourFront | 07:30 | 65 m | Rp 410.000 | Rp 310.000 | Horizon Star |
| 10 | Horizon Fast Ferry | HarbourFront → Harbour Bay | 16:30 | 65 m | Rp 410.000 | Rp 310.000 | Horizon Star |
| 11 | Batam Fast | Sekupang → Tanah Merah | 09:00 | 80 m | Rp 400.000 | Rp 300.000 | MV Ocean Dragon |
| 12 | Batam Fast | Tanah Merah → Sekupang | 14:00 | 80 m | Rp 400.000 | Rp 300.000 | MV Ocean Dragon |
| 13 | Majestic Fast Ferry | Waterfront City → Tanah Merah | 11:00 | 75 m | Rp 420.000 | Rp 320.000 | Majestic Flair |
| 14 | Majestic Fast Ferry | Tanah Merah → Waterfront City | 17:30 | 75 m | Rp 420.000 | Rp 320.000 | Majestic Flair |

Setiap jadwal juga menyimpan jumlah kursi tersisa dan fasilitas (AC, bagasi, USB charging, snack, dan sebagainya) yang ditampilkan pada kartu jadwal.

6.6 Catatan Teknis Penting

1. Perhitungan jam tiba tidak disimpan di data, melainkan dihitung otomatis dari jam keberangkatan ditambah durasi (Schedule.arrivalTime()). Contoh: 09:45 + 70 menit = 10:55. Desain Stitch menulis 11:55, tetapi angka tersebut tidak konsisten dengan durasi 1 jam 10 menit, sehingga versi hitung otomatis yang dipakai.
2. Format mata uang menggunakan NumberFormat locale id-ID sehingga menghasilkan "Rp 430.000", dengan perkiraan harga SGD memakai asumsi kurs Rp 11.300 per SGD.
3. Penyimpanan tiket dan favorit bersifat in-memory (StateFlow). Data akan kembali kosong setelah proses aplikasi dimatikan, karena spesifikasi memang tidak memakai database maupun API.
4. Pembatalan tiket tidak menghapus data, melainkan memindahkan tiket dari daftar aktif ke daftar "Dibatalkan" agar riwayat tetap terlihat.
5. Penomoran tiket memakai format "FK-%04d" sehingga tiket pertama adalah FK-0001.
6. Sorting "Jam" mengurutkan waktu keberangkatan (format HH:mm) secara ascending, sedangkan "Harga" mengurutkan harga dewasa secara ascending.
7. Deteksi koneksi memakai registerDefaultNetworkCallback ditambah pengecekan ulang setiap 2 detik. Versi awal hanya mengandalkan callback onLost dan sempat gagal mendeteksi mode pesawat karena activeNetwork masih terbaca sesaat; kombinasi callback dan polling memperbaikinya.
8. Overlay offline tidak ditampilkan pada layar Splash. Tombol "Lihat Tiket Tersimpan Offline" menyembunyikan overlay sementara dan membuka tab Tiket; overlay otomatis aktif kembali setelah koneksi pulih.
9. Insets: Scaffold memakai contentWindowInsets = 0, sehingga header biru dapat memanjang sampai status bar dan setiap header menambahkan statusBarsPadding sendiri.
10. Elemen yang tampil tetapi belum berfungsi (statis): pill ID/SG, lonceng notifikasi, avatar profil, tombol Google dan Singpass, tautan Daftar dan Lupa Kata Sandi, tombol e-Ticket (PDF) dan Dompet Digital, serta beberapa badge informasi. Sebagian memberi Snackbar "Fitur demo" agar terasa responsif.
11. Kelas kabin: Ekonomi menjadi kelas default yang memengaruhi harga sesuai data jadwal; kartu VIP hanya ilustrasi dan menampilkan pesan bahwa kelas tersebut belum tersedia pada simulasi.
12. Chip "Pulang-Pergi" dan banner "+ Return" pada Hasil Jadwal bersifat penanda visual dan menampilkan Snackbar bahwa pemesanan return belum tersedia.
13. Tab "Simulasi Kosong" pada Hasil Jadwal berguna untuk memperlihatkan state kosong tanpa harus memilih rute yang benar-benar tidak memiliki jadwal.

6.7 Selisih Desain dan Implementasi

| Elemen desain | Implementasi |
|---|---|
| Teks campuran Inggris–Indonesia | Seluruh teks utama berbahasa Indonesia |
| Maksimal 4 penumpang | Maksimal 8 penumpang |
| Total biaya memuat pajak Rp 100.000 dan diskon pelajar Rp 320.000 | Total memakai rumus test.md tanpa pajak dan diskon |
| Kelas kabin Economy/VIP mengubah harga | Hanya Economy yang aktif; VIP statis |
| Login dengan Google, Singpass, Daftar, Lupa Kata Sandi | Tampil, menampilkan Snackbar "Fitur demo" |
| QR, barcode, e-Ticket PDF, Google Wallet, checklist imigrasi | QR dirender secara dekoratif; tombol lain statis |
| Tab Upcoming/Past Trips/Saved Passes | Tab Aktif/Dibatalkan dengan fungsi nyata |
| Reminder pada Favorit | Diganti kartu informasi jam sibuk |
| Chip jam tiba 11:55 dan 12:50 | Dihitung otomatis (10:55 dan 11:50) |
| Bahasa sapaan "Good day, Traveler!" | "Selamat datang, Traveler!" |

6.8 Hasil Build

- Perintah build: .\gradlew.bat :app:assembleDebug --console=plain --no-parallel
- Status: BUILD SUCCESSFUL.
- Keluaran: app/build/outputs/apk/debug/app-debug.apk
- Peringatan yang tersisa hanya berupa unused import dan satu deprecation Locale (sudah diperbaiki dengan Locale.forLanguageTag), tidak ada error kompilasi.

6.9 Hasil Pengujian di Emulator

Lingkungan pengujian: emulator Pixel_9, Android 37.1 (API 37), resolusi 1080 × 2424, density 420 dpi, GPU SwiftShader. Pengujian dilakukan dengan memasang APK debug melalui adb, lalu mengoperasikan aplikasi menggunakan input tap dan teks.

| No | Skenario | Langkah | Hasil | Status |
|---|---|---|---|---|
| 1 | Splash | Buka aplikasi | Logo, nama, chip rute, dan indikator loading tampil; setelah ±2 detik pindah ke Login | Berhasil |
| 2 | Login valid | Isi mahasiswa@trpl.ac.id dan 123456, tekan Masuk | Masuk ke Beranda | Berhasil |
| 3 | Login kosong / format salah / kredensial salah | — | Validasi dan Snackbar sudah diimplementasikan, tetapi belum diuji manual satu per satu | Belum diuji |
| 4 | Pencarian jadwal | Pilih Batam Centre → HarbourFront, tanggal hari ini, tekan Cek Jadwal | State Loading ±600 ms, lalu 4 jadwal tampil | Berhasil |
| 5 | Sorting jam/harga | Tekan chip Jam atau Harga | Logika sudah terhubung ke ViewModel, belum dicoba manual | Belum diuji |
| 6 | Simulasi kosong | Tekan tab Simulasi Kosong | Menampilkan "Jadwal tidak ditemukan" | Belum diuji |
| 7 | Buka detail | Tekan Pilih Jadwal pada kartu pertama | Detail jadwal tampil lengkap | Berhasil |
| 8 | Pemesanan tiket | Tekan Pesan Tiket | Tiket FK-0001 terbit, Snackbar konfirmasi, pindah ke tab Tiket | Berhasil |
| 9 | Tampilan tiket | Buka tab Tiket | Kartu tiket, QR dekoratif, tombol e-ticket tampil | Berhasil |
| 10 | Pembatalan tiket | Tekan Batalkan Tiket, konfirmasi | Dialog muncul, tiket pindah ke Dibatalkan (1), Snackbar tampil | Berhasil |
| 11 | Favorit kosong | Buka tab Favorit tanpa favorit | Empty state "Belum ada rute favorit" tampil | Berhasil |
| 12 | Tambah/hapus favorit | Tekan ikon hati | Logika toggle tersedia, belum dicoba manual | Belum diuji |
| 13 | Koneksi terputus | Aktifkan mode pesawat saat aplikasi berjalan | Layar "Tidak Ada Koneksi" muncul otomatis dalam ±5 detik | Berhasil |
| 14 | Koneksi pulih | Nonaktifkan mode pesawat | Overlay offline hilang dan layar sebelumnya tampil kembali | Berhasil |
| 15 | Navigasi bottom bar | Pindah Beranda/Favorit/Tiket | Perpindahan tab berfungsi | Berhasil |
| 16 | Rotasi layar | Putar perangkat pada tiap layar | Belum dilakukan secara formal | Belum diuji |

Catatan: pada emulator dengan renderer SwiftShader, input adb kadang terasa lambat sehingga sebuah ketukan baru diproses beberapa saat kemudian. Hal ini merupakan keterbatasan emulator, bukan bug aplikasi.

6.10 Kendala dan Perbaikan

| Kendala | Penyebab | Perbaikan |
|---|---|---|
| Compile error NavigationBarItem unresolved | NavigationBarItem adalah extension pada RowScope | BottomBarItem diubah menjadi RowScope.BottomBarItem |
| Overlay offline tidak muncul saat mode pesawat diaktifkan | onLost membaca ulang activeNetwork yang masih terbaca sesaat | Memakai registerDefaultNetworkCallback, onLost langsung menandai offline, ditambah polling 2 detik |
| Build gagal pada mapDebugSourceSetPaths (file-map.txt terkunci) | File baru terkunci sementara oleh proses/antivirus | gradlew --stop, hapus folder intermediates terkait, build ulang dengan --no-parallel |
| Jam tiba berbeda dari desain | Desain tidak konsisten dengan durasi | Jam tiba dihitung otomatis |
| Status bar tertutup ganda | Scaffold memberi inset status bar dan header juga | contentWindowInsets = 0 pada Scaffold |

6.11 Output yang Dihasilkan

- APK debug: app/build/outputs/apk/debug/app-debug.apk
- Tangkapan layar pengujian (tersimpan sementara di folder Temp, belum masuk repositori): Splash, Login, Beranda, Hasil Jadwal, Detail, Tiket, Favorit, dan Offline.
- Kode sumber lengkap berada di app/src/main/java/com/example/ferrykepri/ dengan struktur data, viewmodel, navigation, ui/components, ui/screens, dan ui/theme.
- Dokumen spesifikasi dan catatan ini: test.md.

6.12 Sisa Pekerjaan

1. Uji rotasi layar pada seluruh halaman dan catat hasilnya pada tabel pengujian (Tahap 12).
2. Uji manual kasus validasi yang belum dicoba: login kosong, format email salah, kredensial salah, asal sama dengan tujuan, tanggal kosong, tanggal masa lalu, tanpa hasil, dan batas 8 penumpang.
3. Uji sorting jam/harga, toggle favorit, dan tab Simulasi Kosong.
4. Unggah kode ke repository GitHub secara bertahap (Tahap 13).
5. Susun laporan PDF dan unggah tautan vlog (Tahap 14).
6. Opsional: menyimpan tangkapan layar ke folder docs/screenshots di repositori, menambahkan unit test untuk Validators, dan menyimpan tiket/favorit secara persisten.
    