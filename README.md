# Spesifikasi Komputer Yang Digunakan :

- Processor Intel Core i7 Gen 10
- 16 GB RAM
- 512 GB SSD
- OS WIndows 11 Pro
- Sudah terinstall Docker Desktop

# Cara menjalankan Odoo :

- Buat folder kerja, misalnya hotelpro, lalu di dalamnya buat file docker-compose.yml:
  services:
  db:
  image: postgres:16
  environment:
  POSTGRES_DB: postgres
  POSTGRES_USER: odoo
  POSTGRES_PASSWORD: odoo
  volumes: - db-data:/var/lib/postgresql/data
  odoo:
  image: odoo:18.0
  depends_on: - db
  ports: - "8069:8069"
  environment:
  HOST: db
  USER: odoo
  PASSWORD: odoo
  volumes: - odoo-data:/var/lib/odoo - ./addons:/mnt/extra-addons
  volumes:
  db-data:
  odoo-data:
- Jalankan Docker Desktop
- Jalankan di terminal : docker compose up -d
- Ketik di browser : http://localhost:8069
