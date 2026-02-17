# Siperuka Infrastructure

Panduan setup dan menjalankan aplikasi Siperuka menggunakan Docker Compose.

## Prasyarat

- Docker Desktop (versi terbaru)
- Docker Compose (sudah included di Docker Desktop)
- Git
- 8GB RAM minimal (recommended 16GB)

## Struktur Folder

```
infrastructure/
├── docker-compose.yml      # Konfigurasi Docker Compose
├── dockerfiles/
│   ├── backend/
│   │   └── Dockerfile      # Dockerfile untuk Backend (.NET)
│   └── frontend/
│       └── Dockerfile      # Dockerfile untuk Frontend (React/Vite)
├── .env.example            # Contoh file environment variables
└── README.md               # File ini
```

## Setup Awal

### 1. Clone Repository

```bash
git clone <repository-url>
cd siperuka-2026
```

### 2. Setup Environment Variables

Duplikasi file `.env.example` menjadi `.env`:

```powershell
cp Infrastructure\.env.example Infrastructure\.env
```

Edit file `.env` sesuai kebutuhan Anda (password database, port, dsb).

### 3. Jalankan Docker Compose

Masuk ke folder `infrastructure`:

```powershell
cd Infrastructure
```

Jalankan services dengan build:

```powershell
docker compose up --build -d
```

**Flag `-d`** menjalankan di background. Jika ingin melihat logs real-time, gunakan:

```powershell
docker compose up --build
```

### 4. Cek Status Services

```powershell
docker compose ps
```

Output akan menunjukkan status semua containers:

```
NAME                COMMAND             STATUS
infrastructure-sqlserver-1    "..."         Up (healthy)
infrastructure-backend-1      "..."         Up
infrastructure-frontend-1     "..."         Up
```

## Akses Aplikasi

Setelah semua services running:

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000
- **SQL Server**: localhost:1433 (untuk connection tools)

## Database Setup

Database akan otomatis diinisialisasi saat backend container start pertama kali. Jika perlu reset database:

```powershell
docker compose down -v
docker compose up --build -d
```

`-v` flag akan menghapus semua volumes (termasuk data database).

## Mengelola Services

### Melihat Logs

Lihat logs semua services:

```powershell
docker compose logs -f
```

Lihat logs service tertentu:

```powershell
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f sqlserver
```

### Stop Services

```powershell
docker compose stop
```

### Start Services (tanpa rebuild)

```powershell
docker compose start
```

### Restart Services

```powershell
docker compose restart
```

### Hapus Services dan Volumes

```powershell
docker compose down -v
```

## Troubleshooting

### Docker Desktop tidak bisa start

- Pastikan Hyper-V atau WSL 2 sudah enabled di Windows
- Restart komputer
- Reinstall Docker Desktop jika masih error

### Build failed

Hapus semua containers dan rebuild:

```powershell
docker compose down -v
docker compose up --build
```

### Connection refused ke database

- Pastikan SQL Server container sudah fully running (status "healthy")
- Cek apakah port 1433 tidak bentrok dengan aplikasi lain
- Tunggu beberapa detik, SQL Server perlu waktu untuk startup

### Port sudah digunakan

Jika port 5000, 5173, atau 1433 sudah digunakan, edit `docker-compose.yml`:

```yaml
# Ubah port frontend
ports:
  - "5174:5173"  # localhost:5174

# Ubah port backend
ports:
  - "5001:8080"  # localhost:5001
```

## Development

### Melakukan perubahan code

Jika ada perubahan di Backend atau Frontend, rebuild container:

```powershell
docker compose up --build
```

### Backend (.NET)

- Dockerfile: `Infrastructure/dockerfiles/backend/Dockerfile`
- Source: `Backend/`
- Port: 5000 (external), 8080 (internal)

### Frontend (React/Vite)

- Dockerfile: `Infrastructure/dockerfiles/frontend/Dockerfile`
- Source: `Frontend/`
- Port: 5173

### Database (SQL Server)

- Image: mcr.microsoft.com/mssql/server:2022-latest
- Port: 1433
- Username: sa
- Password: Lihat di `.env`

## Environment Variables

Semua konfigurasi ada di file `.env`. Jangan commit `.env` ke repository, gunakan `.env.example` sebagai template.

## Support

Jika ada masalah atau pertanyaan, buat issue di repository atau hubungi tim development.
