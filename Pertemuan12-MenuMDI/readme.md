<div align="center">

# PERTEMUAN 12
### MenuStrip, ToolStrip, StatusStrip, dan Multiple Document Interface (MDI) (VB.NET)

</div>

---

## 1. Deskripsi Praktikum

Praktikum ini berfokus pada arsitektur antarmuka aplikasi berskala menengah hingga enterprise pada lingkungan **Windows Forms (VB.NET)** dengan menerapkan paradigma **Multiple Document Interface (MDI)** serta sistem navigasi modern menggunakan komponen **MenuStrip**, **ToolStrip**, dan **StatusStrip**.

Pada aplikasi desktop sederhana (arsitektur *Single Document Interface* / SDI), setiap form dibuka secara mandiri dan saling tumpang-tindih di desktop pengguna. Sebaliknya, pada arsitektur **MDI**, seluruh form anak (*child forms*) berjalan dan terikat rapi di dalam satu jendela induk kontainer (*parent container*).

Praktikum ini mencakup implementasi pada studi kasus **Sistem Administrasi Mahasiswa Berbasis MDI (`AdministrasiMahasiswaMdi`)**, dengan cakupan materi:
1. **Konfigurasi MDI Parent Form**: Mengubah form utama menjadi kontainer induk melalui properti `IsMdiContainer = True`.
2. **Pola Navigasi Terpadu**:
   - **`MenuStrip`**: Menu hierarkis bertingkat (File, Master Data, Transaksi, Window, Bantuan) lengkap dengan tombol akses cepat (*Access Keys* `<Alt+Letter>`) dan pintasan keyboard (*Shortcuts*).
   - **`ToolStrip`**: Tombol pintasan berbasis ikon untuk operasi yang sering digunakan (Tambah, Simpan, Cetak, Refresh).
   - **`StatusStrip`**: Bilah informasi di bagian bawah layar untuk menampilkan status koneksi, tanggal/waktu sistem, dan informasi pengguna aktif.
3. **Manajemen Form Anak (*MDI Child Forms*)**: Mengaitkan form anak menggunakan `childForm.MdiParent = Me` serta mencegah duplikasi jendela dokumen yang sama melalui pola validasi form aktif.
4. **Tata Letak Jendela (*Window Arrangement*)**: Mengatur posisi form anak secara otomatis menggunakan metode bawaan `LayoutMdi` (*Cascade*, *Tile Horizontal*, dan *Tile Vertical*).
5. **Daftar Jendela Aktif Dinamis**: Menghubungkan menu bar dengan daftar dokumen aktif menggunakan properti `MdiWindowListItem`.

---

## 2. Arsitektur Komponen Visual (UI Controls)

Arsitektur kontrol antarmuka pada Form Induk MDI (`FrmUtamaMdi`):

| Kontrol UI | Identitas `(Name)` | Properti Kunci | Deskripsi Fungsional |
| :--- | :--- | :--- | :--- |
| **Form Induk** | `FrmUtamaMdi` | `IsMdiContainer: True`, `WindowState: Maximized` | Jendela induk tempat seluruh form anak beroperasi |
| **MenuStrip** | `msUtama` | `MdiWindowListItem: tsmiJendela` | Bilah menu utama yang menyediakan navigasi hierarkis seluruh fitur |
| **ToolStripMenuItem** | `tsmiFile` | `Text: "&File"` | Menu operasi aplikasi (Keluar, Ganti Akun) |
| **ToolStripMenuItem** | `tsmiDataMahasiswa` | `Text: "&Data Mahasiswa"` | Menu untuk membuka form manajemen data mahasiswa |
| **ToolStripMenuItem** | `tsmiPendaftaran` | `Text: "&Pendaftaran Baru"`, `ShortcutKeys: Ctrl+N` | Membuka form pendaftaran mahasiswa baru |
| **ToolStripMenuItem** | `tsmiJendela` | `Text: "&Jendela"` | Menu penataan tata letak form anak dan daftar dokumen aktif |
| **ToolStrip** | `tsAksesCepat` | `Dock: Top` | Toolbar tombol ikon untuk akses perintah instan |
| **StatusStrip** | `ssStatus` | `Dock: Bottom` | Bilah status penampil informasi aplikasi |
| **ToolStripStatusLabel**| `tsslStatus` | `Spring: True`, `TextAlign: MiddleLeft` | Label teks penunjuk status operasi yang sedang berlangsung |
| **ToolStripStatusLabel**| `tsslWaktu` | `Text: "HH:mm:ss"` | Menampilkan jam real-time yang diperbarui oleh timer |
| **Timer** | `tmrJam` | `Interval: 1000`, `Enabled: True` | Timer pembaruan teks jam pada StatusStrip |

---

## 3. Logika Kode Program

### 3.1 Form Induk MDI (`FrmUtamaMdi.vb`)
Kode logika utama untuk memuat form anak, mengelola form singleton (mencegah jendela ganda), serta mengatur layout jendela:

```vb
Option Strict On

Public Class FrmUtamaMdi

    Private Sub FrmUtamaMdi_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        Me.IsMdiContainer = True
        Me.WindowState = FormWindowState.Maximized
        tsslStatus.Text = "Sistem Administrasi Mahasiswa Siap Digunakan."
        tsslWaktu.Text = DateTime.Now.ToString("dd MMMM yyyy | HH:mm:ss")

        ' Menghubungkan menu "Jendela" agar otomatis mencantumkan nama-nama form anak yang sedang terbuka
        msUtama.MdiWindowListItem = tsmiJendela
    End Sub

    ' Pembaruan Jam pada StatusStrip
    Private Sub tmrJam_Tick(sender As Object, e As EventArgs) Handles tmrJam.Tick
        tsslWaktu.Text = DateTime.Now.ToString("dd MMMM yyyy | HH:mm:ss")
    End Sub

    ' Fungsi Bantu: Membuka Form Anak dengan Proteksi Anti-Duplikasi (Pola Singleton)
    Private Sub BukaFormAnak(Of T As {Form, New})()
        ' Periksa apakah form anak tipe ini sudah pernah dibuka
        For Each child As Form In Me.MdiChildren
            If TypeOf child Is T Then
                child.WindowState = FormWindowState.Normal
                child.Activate() ' Cukup bawa ke fokus depan jika sudah terbuka
                tsslStatus.Text = $"Mengaktifkan jendela: {child.Text}"
                Return
            End If
        Next

        ' Jika belum dibuka, buat instansiasi baru dan set MdiParent
        Dim formBaru As New T()
        formBaru.MdiParent = Me
        formBaru.Show()
        tsslStatus.Text = $"Membuka jendela baru: {formBaru.Text}"
    End Sub

    ' --- EVENT HANDLER MENU NAVIGASI ---

    Private Sub tsmiDataMahasiswa_Click(sender As Object, e As EventArgs) Handles tsmiDataMahasiswa.Click
        BukaFormAnak(Of FrmDataMahasiswa)()
    End Sub

    Private Sub tsmiPendaftaran_Click(sender As Object, e As EventArgs) Handles tsmiPendaftaran.Click
        BukaFormAnak(Of FrmPendaftaran)()
    End Sub

    Private Sub tsmiKeluar_Click(sender As Object, e As EventArgs) Handles tsmiKeluar.Click
        Dim konfirmasi As DialogResult = MessageBox.Show(
            "Apakah Anda yakin ingin menutup seluruh sistem?",
            "Konfirmasi Keluar",
            MessageBoxButtons.YesNo,
            MessageBoxIcon.Question
        )

        If konfirmasi = DialogResult.Yes Then
            Application.Exit()
        End If
    End Sub

    ' --- EVENT HANDLER PENATAAN TATA LETAK JENDELA (LAYOUT MDI) ---

    Private Sub tsmiCascade_Click(sender As Object, e As EventArgs) Handles tsmiCascade.Click
        Me.LayoutMdi(MdiLayout.Cascade)
        tsslStatus.Text = "Tata letak jendela: Bertingkat (Cascade)"
    End Sub

    Private Sub tsmiTileHorizontal_Click(sender As Object, e As EventArgs) Handles tsmiTileHorizontal.Click
        Me.LayoutMdi(MdiLayout.TileHorizontal)
        tsslStatus.Text = "Tata letak jendela: Ubin Horizontal"
    End Sub

    Private Sub tsmiTileVertical_Click(sender As Object, e As EventArgs) Handles tsmiTileVertical.Click
        Me.LayoutMdi(MdiLayout.TileVertical)
        tsslStatus.Text = "Tata letak jendela: Ubin Vertikal"
    End Sub

    Private Sub tsmiTutupSemua_Click(sender As Object, e As EventArgs) Handles tsmiTutupSemua.Click
        For Each child As Form In Me.MdiChildren
            child.Close()
        Next
        tsslStatus.Text = "Seluruh jendela form anak telah ditutup."
    End Sub

End Class
```

### 3.2 Menghubungkan Form Anak (`FrmDataMahasiswa.vb`)
Setiap form anak tidak memerlukan kode khusus untuk menjadi child; form cukup berorientasi pada data dan dapat berkomunikasi dengan status bar form induk:

```vb
Option Strict On

Public Class FrmDataMahasiswa

    Private Sub FrmDataMahasiswa_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        Me.Text = "Data Induk Mahasiswa"
        ' Kontrol UI lokal (misal: DataGridView, Tombol Refresh) diinisialisasi di sini
    End Sub

    Private Sub FrmDataMahasiswa_Activated(sender As Object, e As EventArgs) Handles MyBase.Activated
        ' Beri tahu status bar induk form mana yang sedang aktif
        If TypeOf Me.MdiParent Is FrmUtamaMdi Then
            Dim parent As FrmUtamaMdi = CType(Me.MdiParent, FrmUtamaMdi)
            parent.tsslStatus.Text = $"Jendela aktif: {Me.Text}"
        End If
    End Sub

End Class
```

---

## 4. Pembahasan Detail Konsep Teknis

### 4.1 Arsitektur SDI (*Single Document Interface*) vs MDI (*Multiple Document Interface*)
* **SDI**: Setiap form memiliki bilah judul dan taskbar independen. Jendela mudah tersebar di layar dan dapat tertutup oleh jendela aplikasi eksternal lain.
* **MDI**: Satu form utama berfungsi sebagai kanvas kerja terpusat (*workspace*). Seluruh form anak diminimalisir, dimaksimalkan, dan diposisikan hanya di dalam batas area klien form induk MDI.

### 4.2 Properti Inti MDI Parent dan Child
1. **`IsMdiContainer`**:
   Diatur ke nilai `True` pada form induk. Properti ini otomatis mengubah area form menjadi bidang kerja MDI dengan warna latar belakang gelap default sistem (*AppWorkspace*).
2. **`MdiParent`**:
   Diatur saat instansiasi form anak sebelum metode `.Show()` dipanggil:
   ```vb
   formAnak.MdiParent = Me
   formAnak.Show()
   ```
3. **`MdiChildren`**:
   Koleksi array bertipe `Form()` pada form induk yang menampung seluruh form anak yang sedang aktif terbuka di memori.

### 4.3 Mencegah Masalah Form Duplikat (Form Singleton Pattern)
Pada arsitektur MDI, jika pengguna menekan menu "Data Mahasiswa" sebanyak 5 kali tanpa proteksi, aplikasi akan membuka 5 jendela form yang identik. Hal ini memboroskan memori RAM dan membingungkan pengguna.
* **Solusi**: Lakukan iterasi pada koleksi `Me.MdiChildren`.
* Jika ditemukan form yang setipe (`TypeOf child Is T`), cukup jalankan `child.Activate()` dan batalkan pembentukan objek baru melalui pernyataan `Return`.

### 4.4 Metode `LayoutMdi` untuk Penataan Jendela
Windows Forms menyediakan enum `MdiLayout` untuk menata jendela anak secara rapi:
* **`MdiLayout.Cascade`**: Menumpuk jendela secara bertingkat diagonal dari sudut kiri atas ke kanan bawah.
* **`MdiLayout.TileHorizontal`**: Membagi ruang layar induk menjadi beberapa baris horizontal sama rata.
* **`MdiLayout.TileVertical`**: Membagi ruang layar induk menjadi beberapa kolom vertikal sama rata.
* **`MdiLayout.ArrangeIcons`**: Merapikan ikon-ikon form anak yang sedang diminimalkan (*minimized*) di bagian bawah form induk.

### 4.5 Fitur Integrasi Otomatis `MdiWindowListItem`
Komponen `MenuStrip` memiliki properti bawaan `MdiWindowListItem`. Ketika properti ini diarahkan ke menu `tsmiJendela`, .NET akan secara otomatis menambahkan daftar nama form anak yang sedang terbuka di bawah menu tersebut lengkap dengan tanda centang (*checkmark*) pada jendela yang sedang aktif.

---

## 5. Klasifikasi Perbandingan SDI vs MDI

| Aspek Komparasi | Single Document Interface (SDI) | Multiple Document Interface (MDI) |
| :--- | :--- | :--- |
| **Model Jendela** | Tiap form berdiri sendiri (*independent window*) | Form anak terkurung di dalam form induk (*container*) |
| **Organisasi Desktop** | Rentan berantakan dan menumpuk di Taskbar | Sangat rapi dalam satu ruang kerja tunggal |
| **Navigasi Menu** | Tiap form memiliki menu bar terpisah | Satu menu bar utama terpusat mengontrol semua dokumen |
| **Peralihan Dokumen** | Menggunakan taskbar Windows atau `Alt+Tab` | Menggunakan tab internal, menu `Window`, atau `Ctrl+Tab` |
| **Beban Penggunaan Memori**| Bebas instance overhead | Memerlukan manajemen memori siklus form anak aktif |
| **Kasus Penggunaan Ideal** | Aplikasi utilitas ringkas, dialog konfigurasi, kalkulator | Aplikasi ERP, Sistem Informasi Akademik, Akuntansi, IDE |

---

## 6. Kesimpulan

Praktikum Pertemuan 12 memberikan penguasaan penting dalam pembangunan antarmuka sistem enterprise:

1. **Efisiensi Workspace**: Arsitektur MDI mengonsolidasikan beragam modul administrasi mahasiswa ke dalam satu kesatuan antarmuka yang kohesif.
2. **Navigasi Terintegrasi**: Kolaborasi `MenuStrip`, `ToolStrip`, dan `StatusStrip` menghasilkan pengalaman pengguna (*user experience*) yang profesional dan responsif.
3. **Integritas Alur Kerja**: Penerapan mekanisme pencegahan form ganda (*singleton child activation*) menjaga konsistensi data yang sedang disunting pengguna.
4. **Fleksibilitas Pengguna**: Fitur pengaturan tata letak (*Cascade* dan *Tile*) memudahkan perbandingan data antar-dokumen secara berdampingan (*side-by-side comparison*).
