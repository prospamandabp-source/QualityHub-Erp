# Workflow otomatis untuk mempublikasikan Quality Hub ERP Mini ke GitHub Pages
name: Deploy Quality Hub ERP Mini

# Dijalankan setiap kali ada push ke branch 'main' atau bisa dijalankan manual
on:
  push:
    branches: ["main"]
  workflow_dispatch:

# Izin yang diperlukan untuk menulis dan melakukan deploy ke GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Mencegah proses deploy yang bertabrakan jika ada push beruntun
concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      # 1. Ambil kode dari repository
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. Siapkan folder publikasi (dist) dan salin file HTML sebagai index.html
      - name: Prepare static site
        run: |
          mkdir -p dist
          if [ -f "quality_hub_erp_mini.html" ]; then
            cp quality_hub_erp_mini.html dist/index.html
          elif [ -f "index.html" ]; then
            cp index.html dist/index.html
          fi

      # 3. Konfigurasi GitHub Pages
      - name: Setup Pages
        uses: actions/configure-pages@v5

      # 4. Unggah artifact folder dist
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

      # 5. Publikasikan ke GitHub Pages
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4