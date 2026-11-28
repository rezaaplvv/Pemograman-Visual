<div align="center">

# PERTEMUAN 13
### Packaging Proyek Akhir WinForms, REST API Supabase, dan Row Level Security (VB.NET)

</div>

---

## 1. Deskripsi Praktikum

Praktikum ini membahas tahapan akhir dalam siklus pengembangan perangkat lunak desktop, yaitu **pengemasan (*packaging*) dan penerbitan (*publishing*) aplikasi Windows Forms (.NET)** agar siap didistribusikan kepada pengguna akhir secara mandiri, aman, dan profesional.

Fokus utama materi mencakup dua pilar krusial:
1. **Keamanan Data dan Multi-Tenancy pada Aplikasi Terdistribusi**:
   Aplikasi desktop yang dibagikan ke publik tidak boleh menyimpan kredensial database langsung (seperti *connection string* PostgreSQL atau master secret key). Sebagai gantinya, aplikasi berkomunikasi melalui **Supabase Auth** dan **Data API (REST/HTTPS)** menggunakan *Publishable Key*. Keamanan data antar-pengguna dijamin di level mesin PostgreSQL menggunakan **Row Level Security (RLS)** dengan prinsip hak akses terendah (*Principle of Least Privilege*).
2. **Standardisasi Metadata dan Deployment Mandiri (*Self-Contained Deployment*)**:
   Mengonfigurasi identitas berkas executable (nama aplikasi, berkas ikon `.ico`, dan penomoran versi) pada file proyek `.vbproj`, lalu mengompilasi aplikasi ke dalam mode rilis mandiri (*self-contained win-x64*) sehingga aplikasi dapat langsung dijalankan di komputer pengguna tanpa mewajibkan instalasi .NET Runtime terlebih dahulu.

Studi kasus yang digunakan adalah aplikasi **Daftar Tugas (`DaftarTugas`)** yang menguji pembatasan akses data (*multi-user testing*) di mana pengguna hanya dapat melihat dan memperbarui tugas miliknya sendiri.

---

## 2. Arsitektur Komponen Visual (UI Controls)

Arsitektur kontrol antarmuka pada formulir utama `FrmUtama`:

| Kontrol UI | Identitas `(Name)` | Properti Kunci | Deskripsi Fungsional |
| :--- | :--- | :--- | :--- |
| **Form** | `FrmUtama` | `Text: "Daftar Tugas"`, `StartPosition: CenterScreen` | Jendela utama aplikasi dengan integrasi ikon executable |
| **TextBox** | `txtEmail` | `Dock: Fill` | Kotak masukan alamat email akun pengguna |
| **TextBox** | `txtPassword` | `UseSystemPasswordChar: True` | Kotak masukan kata sandi terenkripsi karakter masking |
| **TextBox** | `txtJudul` | `MaxLength: 100` | Kotak penyuntingan judul tugas yang dipilih |
| **ListBox** | `lstTugas` | `DisplayMember: "Judul"` | Menampilkan daftar tugas milik akun yang sedang terotentikasi |
| **Button** | `btnMasuk` | `Text: "Masuk"` | Mengirim kredensial login ke Supabase Auth untuk mendapatkan token sesi |
| **Button** | `btnKeluar` | `Text: "Keluar dari sesi"` | Menghapus token sesi aktif dan mengunci kembali antarmuka |
| **Button** | `btnMuat` | `Text: "Muat ulang"` | Memuat ulang data tugas terbaru dari server Supabase |
| **Button** | `btnSimpan` | `Text: "Simpan judul"` | Menyimpan perubahan judul tugas aktif ke server melalui HTTP PATCH |
| **Label** | `lblStatus` | `TextAlign: MiddleLeft` | Menampilkan pesan progres, status autentikasi, dan diagnostik kesalahan |
| **TableLayoutPanel**| `panel` | `ColumnCount: 2, RowCount: 7` | Mengatur tata letak antarmuka secara responsif dan terstruktur |

---

## 3. Logika Kode Program & Skrip Basis Data

### 3.1 Skrip Keamanan Database (`siapkan-database.sql`)
Skrip SQL PostgreSQL yang dijalankan di SQL Editor Supabase untuk membentuk tabel dan menerapkan aturan isolasi data per baris (*Row Level Security*):

```sql
begin;

-- 1. Membuat tabel tugas dengan relasi foreign key ke tabel sistem auth.users
create table public.tugas_p13 (
    id uuid primary key default gen_random_uuid(),
    pemilik_id uuid not null references auth.users (id) on delete cascade,
    judul text not null check (char_length(btrim(judul)) between 1 and 100)
);

create index on public.tugas_p13 (pemilik_id);

-- 2. Mengaktifkan Row Level Security (RLS)
alter table public.tugas_p13 enable row level security;

-- 3. Mencabut seluruh izin akses umum dan memberikan izin terbatas (Least Privilege)
revoke all on public.tugas_p13 from public, anon, authenticated;
grant select on public.tugas_p13 to authenticated;
grant update (judul) on public.tugas_p13 to authenticated;

-- 4. Kebijakan SELECT: Pengguna hanya boleh membaca baris yang pemilik_id nya sama dengan UID login
create policy "Baca tugas sendiri"
on public.tugas_p13 for select to authenticated
using ((select auth.uid()) = pemilik_id);

-- 5. Kebijakan UPDATE: Pengguna hanya boleh mengubah judul tugas miliknya sendiri
create policy "Ubah tugas sendiri"
on public.tugas_p13 for update to authenticated
using ((select auth.uid()) = pemilik_id)
with check ((select auth.uid()) = pemilik_id);

commit;
```

### 3.2 Metadata Proyek dan Packaging (`DaftarTugas.vbproj`)
Konfigurasi file proyek .NET yang memuat identitas visual, assembly, dan penomoran versi aplikasi:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <RootNamespace>DaftarTugas</RootNamespace>
    <OptionStrict>On</OptionStrict>
    
    <!-- Konfigurasi Identitas dan File Executable -->
    <AssemblyName>DaftarTugas</AssemblyName>
    <Product>Daftar Tugas</Product>
    <Version>1.0.0</Version>
    <FileVersion>1.0.0.0</FileVersion>
    <IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
    <ApplicationIcon>DaftarTugas.ico</ApplicationIcon>
  </PropertyGroup>
</Project>
```

### 3.3 Integrasi Supabase REST API (`SupabaseApi.vb`)
Kelas utilitas independen yang mengelola komunikasi HTTPS, otentikasi Bearer token, dan operasi Data API:

```vb
Option Strict On
Imports System.Net
Imports System.Net.Http
Imports System.Net.Http.Headers
Imports System.Net.Http.Json
Imports System.Text.Json.Serialization

Friend NotInheritable Class SupabaseApi
    ' URL Proyek dan Publishable Key aman disertakan pada aplikasi klien
    Private Const ProjectUrl As String = "https://GANTI-REF.supabase.co"
    Private Const PublishableKey As String = "sb_publishable_GANTI"
    Private Shared ReadOnly Client As New HttpClient With {.Timeout = TimeSpan.FromSeconds(20)}

    ' Autentikasi Pengguna: Menukar Email & Password dengan Token Akses JWT
    Public Shared Async Function LoginAsync(email As String, password As String) As Task(Of String)
        Using request = CreateRequest(HttpMethod.Post, "/auth/v1/token?grant_type=password")
            request.Content = JsonContent.Create(New With {.email = email, .password = password})
            Using response = Await Client.SendAsync(request)
                If response.StatusCode = HttpStatusCode.BadRequest OrElse response.StatusCode = HttpStatusCode.Unauthorized Then
                    Throw New InvalidOperationException("Login gagal. Periksa email, kata sandi, dan status konfirmasi akun.")
                End If
                response.EnsureSuccessStatusCode()
                Dim session = Await response.Content.ReadFromJsonAsync(Of LoginResponse)()
                Return session.AccessToken
            End Using
        End Using
    End Function

    ' Membaca Tugas (GET): Server Supabase otomatis menyaring baris via RLS
    Public Shared Async Function ListAsync(token As String) As Task(Of List(Of Tugas))
        Using request = CreateRequest(HttpMethod.Get, "/rest/v1/tugas_p13?select=id,judul&order=judul", token)
            Using response = Await Client.SendAsync(request)
                EnsureDataSuccess(response)
                Return If(Await response.Content.ReadFromJsonAsync(Of List(Of Tugas))(), New List(Of Tugas))
            End Using
        End Using
    End Function

    ' Memperbarui Tugas (PATCH): Hanya dapat mengedit tugas yang lolos RLS WITH CHECK
    Public Shared Async Function UpdateAsync(token As String, id As Guid, judul As String) As Task(Of Boolean)
        Using request = CreateRequest(HttpMethod.Patch, $"/rest/v1/tugas_p13?id=eq.{id:D}&select=id,judul", token)
            request.Headers.Add("Prefer", "return=representation")
            request.Content = JsonContent.Create(New With {.judul = judul})
            Using response = Await Client.SendAsync(request)
                EnsureDataSuccess(response)
                Dim rows = Await response.Content.ReadFromJsonAsync(Of List(Of Tugas))()
                Return rows IsNot Nothing AndAlso rows.Count = 1
            End Using
        End Using
    End Function

    Private Shared Sub EnsureDataSuccess(response As HttpResponseMessage)
        If response.StatusCode = HttpStatusCode.Unauthorized Then
            Throw New InvalidOperationException("Sesi sudah tidak berlaku. Keluar dari sesi, lalu masuk kembali.")
        End If
        response.EnsureSuccessStatusCode()
    End Sub

    Private Shared Function CreateRequest(method As HttpMethod, path As String,
                                          Optional token As String = Nothing) As HttpRequestMessage
        Dim uri = New Uri(ProjectUrl.TrimEnd("/"c) & path)
        Dim request As New HttpRequestMessage(method, uri)
        request.Headers.Add("apikey", PublishableKey)
        If token IsNot Nothing Then
            request.Headers.Authorization = New AuthenticationHeaderValue("Bearer", token)
        End If
        Return request
    End Function

    Private Class LoginResponse
        <JsonPropertyName("access_token")>
        Public Property AccessToken As String
    End Class
End Class

Friend Class Tugas
    Public Property Id As Guid
    Public Property Judul As String
End Class
```

---

## 4. Pembahasan Detail Konsep Teknis

### 4.1 Arsitektur Distribusi Desktop: Mengapa Koneksi Langsung (Direct DB) Dilarang?
Pada aplikasi internal/lokal (seperti Pertemuan 06), aplikasi dapat menggunakan *connection string* langsung (`NpgsqlConnection`). Namun pada aplikasi yang **dibagikan ke komputer lain / publik**:
* **Bahaya *Reverse Engineering***: Pengguna dapat membongkar berkas executable menggunakan aplikasi decompiler (seperti ILSpy/dotPeek) dan mengekstrak password database PostgreSQL.
* **Solusi Standar Industri**:
  $$\text{WinForms Klien} \longrightarrow \text{HTTPS REST API (Supabase Auth \& PostgREST)} \longrightarrow \text{PostgreSQL Engine}$$
  Aplikasi klien hanya memegang token login sementara (*session token*), sedangkan database PostgreSQL tetap berada di balik proteksi firewall server.

### 4.2 Kunci Publik (*Publishable Key*) vs Kunci Rahasia (*Secret Key*)
* **`sb_publishable_...`**: Kunci API publik yang dirancang aman untuk disertakan di dalam aplikasi klien. Kunci ini hanya memberikan akses melalui gerbang autentikasi dan selalu dibatasi oleh aturan RLS.
* **`service_role` / `sb_secret_...`**: Kunci admin yang memiliki hak bypass RLS secara total. **Kunci ini dilarang keras disertakan dalam kode aplikasi desktop**.

### 4.3 Penerapan Row Level Security (RLS)
Secara default, tabel PostgreSQL dapat dibaca oleh siapa pun yang memiliki akses ke database. Dengan mengaktifkan RLS (`alter table ... enable row level security;`):
* Setiap perintah `SELECT`, `UPDATE`, dan `DELETE` yang dikirim pengguna akan disaring otomatis oleh mesin PostgreSQL.
* Fungsi `auth.uid()` di dalam PostgreSQL mengembalikan ID pengguna yang sesuai dengan token JWT yang dikirimkan aplikasi WinForms.

### 4.4 Perbedaan Aturan `USING` vs `WITH CHECK` pada RLS
Pada kebijakan pembaruan data (*UPDATE Policy*):
1. **Klausa `USING`**: Memeriksa kondisi baris data **sebelum** modifikasi terjadi. Memastikan user hanya dapat menargetkan baris miliknya sendiri.
2. **Klausa `WITH CHECK`**: Memeriksa nilai data baru **setelah** modifikasi terjadi. Mencegah user yang berniat jahat mengubah isi kolom `pemilik_id` ke ID pengguna lain.

### 4.5 Pengaturan Profil Publish Visual Studio
Untuk menghasilkan aplikasi yang siap dijalankan di komputer mana pun tanpa konfigurasi tambahan:
1. Klik kanan proyek `DaftarTugas` $\rightarrow$ **Publish** $\rightarrow$ Pilih Target **Folder**.
2. Buka **Profile Settings**:
   * **Configuration**: `Release` (menghapus simbol debug dan mengoptimalkan performa eksekusi).
   * **Deployment Mode**: `Self-contained` (seluruh komponen .NET Runtime disertakan langsung ke dalam folder rilis).
   * **Target Runtime**: `win-x64` (arsitektur Windows 64-bit modern).
3. Klik tombol **Publish**.

### 4.6 Pemeriksaan Keamanan Sebelum Distribusi (*Pre-Distribution Security Audit*)
Sebelum folder publish dikompres menjadi berkas `.zip` untuk dibagikan:
* Pastikan tidak ada file `appsettings.json` yang memuat password PostgreSQL mentah.
* Pastikan token rahasia admin (`service_role`) tidak tertinggal di kode.
* Pastikan kata sandi akun uji sudah dihapus dari kode sumber.

---

## 5. Klasifikasi Komparasi Metode Deployment dan Keamanan

| Parameter | Framework-Dependent | Self-Contained Deployment (Rekomendasi) |
| :--- | :--- | :--- |
| **Ketergantungan Komputer Klien** | Membutuhkan .NET Runtime terinstal di komputer pengguna | Bebas instalasi, dapat langsung berjalan (*Plug and Play*) |
| **Ukuran Paket Rilis** | Sangat kecil (hanya berkas executable & DLL proyek) | Lebih besar (~60 - 80 MB karena memaketkan seluruh runtime .NET) |
| **Keandalan Eksekusi** | Rentan gagal jika versi runtime di komputer klien tidak cocok | Sangat stabil dan terisolasi dari versi runtime eksternal |
| **Target Arsitektur** | Portabel lintas platform runtime | Spesifik arsitektur target (misal: `win-x64`) |

---

## 6. Kesimpulan

Praktikum Pertemuan 13 melengkapi siklus hidup rekayasa aplikasi desktop modern:

1. **Keamanan Aplikasi Publik**: Mengganti direct database connection dengan pola REST Data API dan Row Level Security (RLS) menjamin data pengguna aman dari eksploitasi decompilation.
2. **Isolasi Data Otomatis**: Fitur RLS pada PostgreSQL memastikan aturan otorisasi dijalankan secara terpusat di server basis data, bukan bergantung pada logika di sisi klien.
3. **Standar Identitas Profesional**: Mengonfigurasi `AssemblyName`, `ApplicationIcon`, dan `FileVersion` memberikan identitas yang jelas pada sistem operasi.
4. **Distribusi Mandiri (*Self-Contained*)**: Memilih mode *self-contained* saat menerbitkan proyek menjamin aplikasi dapat langsung dieksekusi di komputer tujuan tanpa kendala dependensi runtime.
