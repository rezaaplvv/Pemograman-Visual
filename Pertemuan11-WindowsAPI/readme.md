<div align="center">

# PERTEMUAN 11
### Integrasi Windows API (Win32 P/Invoke) dan Hotkey Sistem (VB.NET)

</div>

---

## 1. Deskripsi Praktikum

Praktikum ini membahas teknik integrasi tingkat lanjut antara aplikasi desktop **Windows Forms (VB.NET)** dengan subsistem operasi Windows melalui antarmuka **Windows API (Win32 API)** menggunakan mekanisme *Platform Invoke* (**P/Invoke**).

Pustaka standar .NET Framework maupun .NET Runtime berjalan di atas lingkungan terkelola (*managed environment*). Namun, untuk kebutuhan sistemik tertentu—seperti pengaturan z-order jendela tingkat lanjut (*Always on Top*), registrasi tombol pintas global tingkat sistem operasi (*Global Hotkey*), pembacaan timer resolusi tinggi tanpa drift, hingga pemanggilan audio sistem—aplikasi memerlukan akses ke fungsi tak terkelola (*unmanaged functions*) yang berada pada pustaka DLL sistem operasi Windows (`kernel32.dll` dan `user32.dll`).

Studi kasus praktikum ini adalah pembuatan aplikasi **Timer Presentasi (Presenter Timer)** yang tangguh dengan fitur-fitur:
- **Pengukuran Waktu Akurat**: Menggunakan fungsi API `GetTickCount64` untuk melacak durasi dan mencegah pergeseran waktu (*timer drift*).
- **Global Hotkey Interception**: Menggunakan `RegisterHotKey` dan `UnregisterHotKey` yang dicegat melalui penanganan pesan pesan Windows (`WndProc`) sehingga tombol pintas (`Ctrl+Alt+F9` dan `Ctrl+Alt+F10`) tetap bekerja meskipun presenter sedang membuka aplikasi slide layar penuh (seperti PowerPoint atau Canva).
- **Z-Order Pinning (*Always on Top*)**: Menggunakan API `SetWindowPos` dengan flag `HWND_TOPMOST` agar jendela timer selalu melayang di atas aplikasi lain.
- **Sistem Notifikasi Audio**: Memainkan nada sistem bawaan Windows melalui fungsi `MessageBeep` saat waktu presentasi habis.
- **Tampilan Fleksibel**: Menyediakan transisi dinamis antara Mode Ringkas (*Compact Mode*) dan Mode Pengaturan Lengkap.

---

## 2. Arsitektur Komponen Visual (UI Controls)

Arsitektur antarmuka aplikasi pada form `FrmDemoApi`:

| Kontrol UI | Identitas `(Name)` | Properti Kunci | Deskripsi Fungsional |
| :--- | :--- | :--- | :--- |
| **Panel** | `pnlTimer` | `BackColor: #17324D` | Panel kontainer utama penampil jam timer dengan kontras tinggi |
| **Label** | `lblTahap` | `TextAlign: MiddleCenter` | Menampilkan fase berjalan ("Timer Presentasi", "Presentasi berlangsung", "Dijeda", "Waktu habis") |
| **Label** | `lblSisa` | `Font: Segoe UI, 58pt, Bold` | Jam digital besar penunjuk sisa waktu format `MM:SS` |
| **Label** | `lblKeterangan` | `TextAlign: MiddleCenter` | Panduan interaktif aksi presenter |
| **Button** | `btnMulai` | `Text: "&Mulai presentasi"` | Tombol kendali siklus timer (Mulai, Jeda, dan Lanjutkan) |
| **Button** | `btnUlangi` | `Text: "&Ulangi"` | Mengembalikan timer ke durasi awal dan mereset status |
| **Button** | `btnRingkas` | `Text: "Mode &ringkas"` | Beralih antara tampilan minimalis (floating widget) dan tampilan penuh |
| **CheckBox** | `chkTeratas` | `Text: "Tetap di &atas aplikasi lain"` | Mengaktifkan/menonaktifkan status *Always on Top* via API `SetWindowPos` |
| **CheckBox** | `chkBunyi` | `Checked: True` | Opsi membunyikan nada sistem via `MessageBeep` saat durasi berakhir |
| **NumericUpDown** | `nudMenit` | `Minimum: 0, Maximum: 180` | Pengatur durasi menit presentasi |
| **NumericUpDown** | `nudDetik` | `Minimum: 0, Maximum: 59` | Pengatur durasi detik presentasi |
| **Label** | `lblShortcut` | `Text: "Ctrl+Alt+F9..."` | Informasi status ketersediaan global hotkey sistem |
| **Label** | `lblStatus` | `Text: "Timer siap..."` | Baris status instruksi dan kode diagnostik kesalahan Windows |
| **Timer** | `tmrHitung` | `Interval: 100` | Timer internal pemicu pembaruan kalkulasi sisa waktu setiap 100 ms |

---

## 3. Logika Kode Program

### 3.1 `ModWindowsApi.vb`
Modul pustaka yang mendeklarasikan konstanta, fungsi P/Invoke Windows API, dan fungsi pembantu waktu:

```vb
Option Strict On
Imports System.Runtime.InteropServices

Public Module ModWindowsApi

    ' Konstanta Windows API (WinUser.h)
    Public Const MB_ICONINFORMATION As UInteger = &H40UI
    Public Const WM_HOTKEY As Integer = &H312
    Public Const ID_MULAI As Integer = 1
    Public Const ID_ULANGI As Integer = 2
    Public Const MOD_CONTROL As UInteger = &H2UI
    Public Const MOD_ALT As UInteger = &H1UI
    Public Const MOD_NOREPEAT As UInteger = &H4000UI
    Public Const VK_F9 As UInteger = &H78UI
    Public Const VK_F10 As UInteger = &H79UI
    Public Const SWP_NOSIZE As UInteger = &H1UI
    Public Const SWP_NOMOVE As UInteger = &H2UI
    Public Const SWP_NOACTIVATE As UInteger = &H10UI
    Public ReadOnly HWND_TOPMOST As New IntPtr(-1)
    Public ReadOnly HWND_NOTOPMOST As New IntPtr(-2)

    ' 1. Deklarasi API GetTickCount64 menggunakan sintaks klasik VB "Declare"
    Public Declare Function GetTickCount64 Lib "kernel32.dll" () As ULong

    ' 2. Deklarasi API MessageBeep untuk pemutaran audio sistem
    Public Declare Function MessageBeep Lib "user32.dll" (uType As UInteger) As Boolean

    ' 3. Deklarasi API SetWindowPos menggunakan atribut modern <DllImport>
    <DllImport("user32.dll", ExactSpelling:=True, SetLastError:=True)>
    Public Function SetWindowPos(hWnd As IntPtr, hWndInsertAfter As IntPtr,
        x As Integer, y As Integer, cx As Integer, cy As Integer,
        uFlags As UInteger) As Boolean
    End Function

    ' 4. Deklarasi API RegisterHotKey untuk pendaftaran shortcut global OS
    <DllImport("user32.dll", ExactSpelling:=True, SetLastError:=True)>
    Public Function RegisterHotKey(hWnd As IntPtr, id As Integer,
        fsModifiers As UInteger, vk As UInteger) As Boolean
    End Function

    ' 5. Deklarasi API UnregisterHotKey untuk pelepasan shortcut saat form ditutup
    <DllImport("user32.dll", ExactSpelling:=True, SetLastError:=True)>
    Public Function UnregisterHotKey(hWnd As IntPtr, id As Integer) As Boolean
    End Function

    ' Fungsi pembantu komputasi sisa milidetik
    Public Function HitungSisa(durasi As ULong, terpakai As ULong) As ULong
        If terpakai >= durasi Then Return 0UL
        Return durasi - terpakai
    End Function

    ' Fungsi pembantu format sisa waktu ke teks MM:SS
    Public Function FormatSisa(milidetik As ULong) As String
        Dim detik As ULong = milidetik \ 1000UL
        If milidetik Mod 1000UL > 0UL Then detik += 1UL
        Return $"{detik \ 60UL:00}:{detik Mod 60UL:00}"
    End Function

End Module
```

### 3.2 `FrmDemoApi.vb`
Implementasi antarmuka presenter timer yang mengintegrasikan seluruh fungsi Windows API:

```vb
Option Strict On
Imports System.Runtime.InteropServices

Partial Class FrmDemoApi
    Private durasi As ULong
    Private terpakai As ULong
    Private mulaiTick As ULong
    Private berjalan As Boolean
    Private selesai As Boolean
    Private ringkas As Boolean
    Private mengubahPin As Boolean
    Private handleShortcut As IntPtr
    Private shortcutMulai As Boolean
    Private shortcutUlangi As Boolean
    Private ukuranLengkap As Size

    Private Sub FrmDemoApi_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        ukuranLengkap = Me.ClientSize
        UlangiTimer()
    End Sub

    ' Registrasi Global Hotkey saat Handle Jendela OS berhasil dibuat
    Private Sub FrmDemoApi_HandleCreated(sender As Object, e As EventArgs) Handles MyBase.HandleCreated
        handleShortcut = Me.Handle
        Dim modifier As UInteger = MOD_CONTROL Or MOD_ALT Or MOD_NOREPEAT
        shortcutMulai = RegisterHotKey(handleShortcut, ID_MULAI, modifier, VK_F9)
        shortcutUlangi = RegisterHotKey(handleShortcut, ID_ULANGI, modifier, VK_F10)

        Dim mulai As String = If(shortcutMulai, "Ctrl+Alt+F9: mulai/jeda", "Shortcut mulai tidak tersedia")
        Dim ulang As String = If(shortcutUlangi, "Ctrl+Alt+F10: ulangi", "Shortcut ulangi tidak tersedia")
        lblShortcut.Text = mulai & vbCrLf & ulang & ". Tombol tetap dapat digunakan."
        If chkTeratas.Checked Then chkTeratas_CheckedChanged(Me, EventArgs.Empty)
    End Sub

    ' Pelepasan Global Hotkey saat jendela dimusnahkan agar tidak membebani sistem operasi
    Private Sub FrmDemoApi_HandleDestroyed(sender As Object, e As EventArgs) Handles MyBase.HandleDestroyed
        If shortcutMulai Then UnregisterHotKey(handleShortcut, ID_MULAI)
        If shortcutUlangi Then UnregisterHotKey(handleShortcut, ID_ULANGI)
        shortcutMulai = False
        shortcutUlangi = False
        handleShortcut = IntPtr.Zero
    End Sub

    ' Mencegat Pesan Sistem Operasi Windows melalui WndProc
    Protected Overrides Sub WndProc(ByRef m As Message)
        If m.Msg = WM_HOTKEY Then
            If m.WParam.ToInt32() = ID_MULAI AndAlso shortcutMulai Then MulaiAtauJeda()
            If m.WParam.ToInt32() = ID_ULANGI AndAlso shortcutUlangi Then UlangiTimer()
        End If
        MyBase.WndProc(m)
    End Sub

    ' Pengaturan Posisi Jendela Tetap di Atas (Always on Top) via SetWindowPos
    Private Sub chkTeratas_CheckedChanged(sender As Object, e As EventArgs) Handles chkTeratas.CheckedChanged
        If mengubahPin Then Return
        Dim posisi As IntPtr = If(chkTeratas.Checked, HWND_TOPMOST, HWND_NOTOPMOST)
        Dim flags As UInteger = SWP_NOMOVE Or SWP_NOSIZE Or SWP_NOACTIVATE

        If SetWindowPos(Me.Handle, posisi, 0, 0, 0, 0, flags) Then
            lblStatus.Text = If(chkTeratas.Checked,
                "Timer tetap di atas jendela biasa. Gunakan Mode ringkas saat presentasi.",
                "Jendela kembali mengikuti urutan aplikasi biasa.")
        Else
            Dim kode As Integer = Marshal.GetLastPInvokeError()
            mengubahPin = True
            chkTeratas.Checked = Not chkTeratas.Checked
            mengubahPin = False
            lblStatus.Text = $"Posisi jendela tidak dapat diubah. Kode Windows: {kode}."
        End If
    End Sub

    ' Pembaruan Waktu Berbasis TickCount64
    Private Sub PerbaruiHitungan()
        If Not berjalan Then Return
        Dim elapsed As ULong = terpakai + GetTickCount64() - mulaiTick
        Dim sisa As ULong = HitungSisa(durasi, elapsed)
        lblSisa.Text = FormatSisa(sisa)
        If sisa = 0UL Then WaktuHabis()
    End Sub

    ' Notifikasi Audio & Visual Saat Waktu Habis
    Private Sub WaktuHabis()
        tmrHitung.Stop()
        berjalan = False
        selesai = True
        lblTahap.Text = "Waktu habis"
        lblKeterangan.Text = "Akhiri presentasi dan masuk ke tanya jawab."
        pnlTimer.BackColor = Color.FromArgb(133, 52, 21)
        btnMulai.Text = "&Mulai lagi"
        lblStatus.Text = "Durasi selesai. Pilih Ulangi untuk mengatur sesi berikutnya."

        If chkBunyi.Checked Then
            MessageBeep(MB_ICONINFORMATION)
        End If
    End Sub

    ' Pergantian Mode Ringkas (Compact Floating) vs Mode Penuh
    Private Sub btnRingkas_Click(sender As Object, e As EventArgs) Handles btnRingkas.Click
        If Not ringkas Then ukuranLengkap = Me.ClientSize
        ringkas = Not ringkas
        pnlPengaturan.Visible = Not ringkas
        btnRingkas.Text = If(ringkas, "&Pengaturan", "Mode &ringkas")

        Dim bingkai As New Size(Me.Width - Me.ClientSize.Width, Me.Height - Me.ClientSize.Height)
        Dim tinggi As Integer = If(ringkas, pnlPengaturan.Top + lblStatus.Height + 24, ukuranLengkap.Height)
        Me.MinimumSize = New Size(ukuranLengkap.Width + bingkai.Width, tinggi + bingkai.Height)
        Me.ClientSize = New Size(ukuranLengkap.Width, tinggi)
    End Sub

End Class
```

---

## 4. Pembahasan Detail Konsep Teknis

### 4.1 Apa itu Windows API dan P/Invoke?
* **Windows API (Win32)**: Kumpulan antarmuka pemrograman C-level bawaan sistem operasi Windows yang diekspos melalui Dynamic Link Libraries (DLL) inti sistem, seperti `kernel32.dll` (manajemen memori, proses, dan waktu) serta `user32.dll` (manajemen jendela, input, dan UI).
* **Platform Invoke (P/Invoke)**: Jembatan yang memungkinkan kode terkelola (*managed code*) seperti VB.NET untuk memanggil fungsi-fungsi *unmanaged* langsung dari DLL sistem operasi.

### 4.2 Dua Cara Deklarasi Win32 API di VB.NET
1. **Sintaks Klasik `Declare Function`**:
   Sintaks warisan Visual Basic yang sangat ringkas:
   ```vb
   Public Declare Function GetTickCount64 Lib "kernel32.dll" () As ULong
   ```
2. **Atribut Modern `<DllImport>`**:
   Standar .NET modern yang fleksibel dalam konfigurasi marshaling dan error handling:
   ```vb
   <DllImport("user32.dll", ExactSpelling:=True, SetLastError:=True)>
   Public Function RegisterHotKey(...) As Boolean
   End Function
   ```
   * `SetLastError:=True`: Menginstruksikan runtime untuk menyimpan kode kesalahan sistem yang dapat dibaca via `Marshal.GetLastPInvokeError()`.

### 4.3 Menghindari Timer Drift dengan `GetTickCount64`
Komponen `System.Windows.Forms.Timer` tidak menjamin interval eksekusi yang konsisten karena dipengaruhi oleh antrean pesan Windows (*UI Message Queue*). Jika timer diatur 1 detik dan menghitung mundur secara manual (`sisa -= 1`), waktu yang dihitung akan mengalami keterlambatan kumulatif (*drift*).
* **Solusi**: Fungsi `GetTickCount64()` mengambil jumlah milidetik sejak sistem Windows pertama kali dinyalakan.
* Dengan rumus:
  $$\text{Elapsed} = \text{terpakai} + (\text{GetTickCount64}() - \text{mulaiTick})$$
  waktu yang ditampilkan selalu akurat secara matematis terlepas dari fluktuasi tick UI.

### 4.4 Manipulasi Z-Order Jendela via `SetWindowPos`
Properti bawaan `TopMost = True` pada Windows Forms terkadang kehilangan status jika aplikasi lain meminta fokus penuh. Fungsi `SetWindowPos` memberikan kendali tingkat kernel:
* `HWND_TOPMOST` (`IntPtr(-1)`): Menempatkan jendela di atas seluruh jendela non-topmost.
* `HWND_NOTOPMOST` (`IntPtr(-2)`): Mengembalikan jendela ke urutan normal.
* Flag `SWP_NOMOVE Or SWP_NOSIZE Or SWP_NOACTIVATE`: Mempertahankan ukuran dan posisi form tanpa mengambil paksa fokus keyboard pengguna.

### 4.5 Global Hotkey dan Penanganan `WndProc`
Tombol pintas biasa (seperti event `KeyDown`) hanya berfungsi saat form memiliki fokus aktif. Agar aplikasi dapat dikontrol saat presenter sedang membuka slide PowerPoint layar penuh:
1. Daftarkan kombinasi tombol tingkat OS via `RegisterHotKey(Me.Handle, ID, modifier, vk)`.
2. Windows akan mengirimkan pesan `WM_HOTKEY` (`&H312`) ke antrean form.
3. Fungsi `WndProc(ByRef m As Message)` dicegat untuk membaca parameter `m.WParam` dan memicu prosedur yang sesuai.
4. **Pembersihan Wajib**: Panggil `UnregisterHotKey` pada event `HandleDestroyed` agar ID shortcut tidak tertahan di memori OS setelah form ditutup.

---

## 5. Klasifikasi Komponen dan Fungsi Windows API

| Fungsi Windows API | Library DLL | Nilai Balik / Tipe | Tujuan & Kasus Penggunaan |
| :--- | :--- | :--- | :--- |
| **`GetTickCount64`** | `kernel32.dll` | `ULong` (Milidetik) | Mengukur elapsed time tanpa terpengaruh pergeseran jam lokal maupun drift timer |
| **`SetWindowPos`** | `user32.dll` | `Boolean` | Mengatur posisi hierarki z-order jendela (*Always on Top*) dan koordinat layar |
| **`RegisterHotKey`** | `user32.dll` | `Boolean` | Mendaftarkan kombinasi hotkey global tingkat sistem (misal: `Ctrl+Alt+F9`) |
| **`UnregisterHotKey`**| `user32.dll` | `Boolean` | Melepaskan registrasi hotkey dari sistem operasi saat aplikasi ditutup |
| **`MessageBeep`** | `user32.dll` | `Boolean` | Memainkan nada peringatan standar Windows (`MB_ICONINFORMATION`, `MB_ICONERROR`) |

---

## 6. Kesimpulan

Praktikum Pertemuan 11 memberikan wawasan esensial mengenai interaksi tingkat rendah dengan OS Windows:

1. **Peluang Ekstensi Aplikasi**: Windows API melampaui batasan pustaka standar .NET dengan menyediakan akses langsung ke kemampuan inti Windows.
2. **Presisi Waktu**: Pemakaian `GetTickCount64` memberikan fondasi pengukuran durasi yang presisi untuk kebutuhan timer profesional.
3. **Aksesibilitas Global**: Penerapan `RegisterHotKey` dan penanganan `WndProc` memungkinkan kontrol aplikasi secara nirkabel/jarak jauh tanpa bergantung pada fokus jendela aktif.
4. **Manajemen Z-Order Native**: Kontrol jendela melayang melalui `SetWindowPos` menjaga visibilitas aplikasi presentasi di atas presentasi slide.
5. **Kebersihan Resource Sistem**: Pemanggilan P/Invoke menuntut pemahaman ketat mengenai siklus hidup handle OS (`HandleCreated` vs `HandleDestroyed`) demi mencegah kebocoran resource sistem operasi.
