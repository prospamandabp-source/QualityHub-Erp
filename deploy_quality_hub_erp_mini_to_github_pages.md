[quality_hub_erp_mini.html](https://github.com/user-attachments/files/36931507/quality_hub_erp_mini.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quality Hub ERP Mini - PT Mecca Amanah Sentosa</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- SheetJS (xlsx) for Multi-Sheet Excel Export -->
    <script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        emerald: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            200: '#a7f3d0',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            800: '#065f46',
                            900: '#064e3b',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        /* Custom scrollbar for tables */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        .fade-in {
            animation: fadeIn 0.25s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
        #receipt{font:12px/1.4 monospace;color:#000}
        #receipt .c{text-align:center} #receipt .b{font-weight:700}
        #receipt .r{display:flex;justify-content:space-between;gap:8px}
        #receipt hr{border:0;border-top:1px dashed #000;margin:6px 0}
        #print-area{display:none}
        @media print{body{display:block!important;height:auto!important;overflow:visible!important;background:#fff!important}
            body>*:not(#print-area){display:none!important} #print-area{display:block;width:54mm}}
    </style>
</head>
<body class="text-slate-800 antialiased flex h-screen overflow-hidden">

    <!-- Toast Notification Container -->
    <div id="toastContainer" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Desktop Sidebar -->
    <aside class="hidden md:flex flex-col w-64 bg-slate-900 text-slate-300 border-r border-slate-800 flex-shrink-0">
        <!-- Brand -->
        <div class="p-5 flex items-center gap-3 border-b border-slate-800">
            <div class="w-10 h-10 rounded-xl bg-emerald-600 flex items-center justify-center text-white shadow-lg shadow-emerald-900/50">
                <i data-lucide="sprout" class="w-6 h-6"></i>
            </div>
            <div>
                <h1 class="font-bold text-white text-base leading-tight">Quality Hub</h1>
                <p class="text-[11px] text-emerald-400 font-medium">ERP Mini • PT Mecca AS</p>
            </div>
        </div>

        <!-- Navigation Links -->
        <nav class="flex-1 p-4 space-y-1.5 overflow-y-auto">
            <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors bg-emerald-600/20 text-emerald-400">
                <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                Dashboard
            </button>
            <button onclick="switchTab('gudang')" id="nav-gudang" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors hover:bg-slate-800 hover:text-white">
                <i data-lucide="boxes" class="w-5 h-5"></i>
                Gudang & Stok
            </button>
            <button onclick="switchTab('kasir')" id="nav-kasir" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors hover:bg-slate-800 hover:text-white">
                <i data-lucide="calculator" class="w-5 h-5"></i>
                Kasir
            </button>
            <button onclick="switchTab('penjualan')" id="nav-penjualan" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors hover:bg-slate-800 hover:text-white">
                <i data-lucide="shopping-cart" class="w-5 h-5"></i>
                Input Penjualan
            </button>
            <button onclick="switchTab('hutang')" id="nav-hutang" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors hover:bg-slate-800 hover:text-white">
                <i data-lucide="credit-card" class="w-5 h-5"></i>
                Hutang Usaha
            </button>
            <button onclick="switchTab('keuangan')" id="nav-keuangan" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-colors hover:bg-slate-800 hover:text-white">
                <i data-lucide="wallet" class="w-5 h-5"></i>
                Keuangan & Investor
            </button>
        </nav>

        <!-- Sidebar Footer -->
        <div class="p-4 border-t border-slate-800 space-y-3">
            <div class="bg-slate-800/60 rounded-xl p-3 text-xs">
                <p class="text-slate-400 mb-1">Status Mode Prototype</p>
                <p class="text-emerald-400 font-medium flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    Tersimpan di Browser
                </p>
            </div>
            <button onclick="openResetModal()" class="w-full flex items-center justify-center gap-2 px-3 py-2 rounded-xl text-xs font-medium text-rose-400 hover:bg-rose-500/10 border border-rose-500/20 transition-colors">
                <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                Reset / Data Kosong
            </button>
            <button onclick="downloadBackup()" class="w-full px-3 py-2 rounded-xl text-xs font-medium border border-slate-700 hover:bg-slate-800">Unduh Backup</button>
            <label class="block text-center cursor-pointer px-3 py-2 rounded-xl text-xs font-medium border border-slate-700 hover:bg-slate-800">Pulihkan Backup<input type="file" accept=".json" class="hidden" onchange="restoreBackup(this)"></label>
        </div>
    </aside>

    <!-- Main Content Wrapper -->
    <div class="flex-1 flex flex-col min-w-0 overflow-hidden">
        <!-- Mobile Header -->
        <header class="md:hidden bg-slate-900 text-white px-4 py-3 flex items-center justify-between border-b border-slate-800 flex-shrink-0">
            <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-emerald-600 flex items-center justify-center">
                    <i data-lucide="sprout" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="font-bold text-sm leading-tight">Quality Hub ERP</h1>
                    <p class="text-[10px] text-emerald-400">PT Mecca Amanah Sentosa</p>
                </div>
            </div>
            <button onclick="downloadBackup()" class="ml-auto p-2 hover:bg-slate-800 rounded-lg" title="Unduh Backup"><i data-lucide="download" class="w-4 h-4"></i></button>
            <button onclick="openResetModal()" class="p-2 text-rose-400 hover:bg-slate-800 rounded-lg" title="Reset Data Demo">
                <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
            </button>
        </header>

        <!-- Scrollable Content Area -->
        <main class="flex-1 overflow-y-auto p-4 md:p-6 lg:p-8 pb-24 md:pb-8">
            <div class="max-w-7xl mx-auto">

                <!-- TAB 1: DASHBOARD -->
                <section id="tab-dashboard" class="tab-content fade-in space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <h2 class="text-xl md:text-2xl font-bold text-slate-900">Dashboard Ringkasan</h2>
                            <p class="text-sm text-slate-500">Pantau aset stok gudang, omzet multi-channel, dan piutang kios secara real-time.</p>
                        </div>
                        <button onclick="switchTab('penjualan')" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                            Catat Penjualan Baru
                        </button>
                    </div>

                    <!-- KPI Cards -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Nilai Aset Stok</span>
                                <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                                    <i data-lucide="package" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="kpi-aset-stok" class="text-2xl font-bold text-slate-900">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1" id="kpi-total-pcs">0 pcs/botol tersedia</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Omzet Penjualan</span>
                                <div class="w-9 h-9 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
                                    <i data-lucide="trending-up" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="kpi-omzet" class="text-2xl font-bold text-slate-900">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1" id="kpi-trx-count">0 transaksi tercatat</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Laba Bersih</span>
                                <div class="w-9 h-9 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center">
                                    <i data-lucide="banknote" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="kpi-laba-bersih" class="text-2xl font-bold text-emerald-600">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1">Setelah HPP, Admin & Ops</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Piutang Tempo</span>
                                <div class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                                    <i data-lucide="clock" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="kpi-piutang" class="text-2xl font-bold text-amber-600">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1" id="kpi-piutang-count">0 tagihan kios aktif</p>
                        </div>
                    </div>

                    <!-- Quick Hutang Usaha Alert Banner on Dashboard -->
                    <div class="bg-white p-4 sm:p-5 rounded-2xl border border-rose-200 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                                <i data-lucide="credit-card" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <p class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Ringkasan Hutang Usaha (Kewajiban)</p>
                                <p class="text-sm text-slate-700">Total Sisa Hutang: <strong id="dash-sisa-hutang" class="text-slate-900">Rp 0</strong> • <span id="dash-hutang-alert" class="text-rose-600 font-medium">0 tagihan jatuh tempo dekat/lewat</span></p>
                            </div>
                        </div>
                        <button onclick="switchTab('hutang')" class="inline-flex items-center justify-center gap-1.5 px-4 py-2 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold rounded-xl border border-rose-200 transition-colors whitespace-nowrap">
                            Kelola Hutang
                            <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
<div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5"><h3 class="font-bold mb-3">Omzet per Channel</h3><div id="channel-chart" class="space-y-3"></div></div>
<div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5"><h3 class="font-bold mb-3">Stok Menipis</h3><div id="low-stock-list" class="space-y-2"></div></div>
<div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5"><h3 class="font-bold mb-3">Piutang Jatuh Tempo</h3><div id="due-date-list" class="space-y-2"></div></div>
</div>
                </section>

                <section id="tab-gudang" class="tab-content hidden fade-in space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div><h2 class="text-xl md:text-2xl font-bold text-slate-900">Gudang & Stok</h2><p class="text-sm text-slate-500">Restock, opname, dan atur harga produk.</p></div>
                        <div class="flex gap-2">
                            <button onclick="openOpnameModal()" class="px-4 py-2.5 border border-slate-300 bg-white text-sm font-medium rounded-xl">Tambah Produk</button>
                            <button onclick="openRestockModal()" class="px-4 py-2.5 bg-emerald-600 text-white text-sm font-medium rounded-xl">+ Stok Masuk</button>
                        </div>
                    </div>
                    <!-- Product Table Card -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 border-b border-slate-200 text-xs font-semibold text-slate-600 uppercase tracking-wider">
                                        <th class="px-5 py-3.5">Produk & Varian</th>
                                        <th class="px-5 py-3.5">Sumber Modal</th>
                                        <th class="px-5 py-3.5 text-center">Stok Box/Dus</th>
                                        <th class="px-5 py-3.5 text-center">Stok Eceran</th>
                                        <th class="px-5 py-3.5 text-right">HPP / Pcs</th>
                                        <th class="px-5 py-3.5 text-right">Harga Marketplace / Kios</th>
                                        <th class="px-5 py-3.5 text-right">Nilai Aset</th>
                                        <th class="px-5 py-3.5 text-center">Aksi</th>
                                    </tr>
                                </thead>
                                <tbody id="inventory-table-body" class="divide-y divide-slate-100 text-sm">
                                    <!-- Populated via JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Info Konversi -->
                    <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4 flex items-start gap-3">
                        <i data-lucide="info" class="w-5 h-5 text-emerald-600 flex-shrink-0 mt-0.5"></i>
                        <div class="text-xs sm:text-sm text-emerald-900">
                            <p class="font-semibold mb-0.5">Sistem Auto-Konversi Aktif</p>
                            <p class="text-emerald-700">Stok dihitung dalam pcs/botol dan otomatis ditampilkan per Box/Dus. HPP memakai rata-rata tertimbang setiap ada pembelian.</p>
                        </div>
                    </div>

                    <!-- Riwayat Penyesuaian Stok (Stock Opname Log) -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="p-5 border-b border-slate-200 flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i data-lucide="clipboard-list" class="w-5 h-5 text-indigo-600"></i>
                                <h3 class="font-bold text-slate-900">Riwayat Penyesuaian Stok (Stock Opname Log)</h3>
                            </div>
                            <span id="opname-log-count" class="text-xs font-medium bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">0 Catatan</span>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-semibold text-slate-600 uppercase tracking-wider">
                                        <th class="px-5 py-3">Tanggal</th>
                                        <th class="px-5 py-3">Produk</th>
                                        <th class="px-5 py-3 text-center">Stok Lama</th>
                                        <th class="px-5 py-3 text-center">Stok Baru</th>
                                        <th class="px-5 py-3 text-center">Selisih</th>
                                        <th class="px-5 py-3">Alasan / Catatan Opname</th>
                                    </tr>
                                </thead>
                                <tbody id="opname-log-body" class="divide-y divide-slate-100 text-xs sm:text-sm">
                                    <!-- Populated via JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden"><h3 class="font-bold p-5 border-b border-slate-200">Riwayat Pembelian</h3>
                        <div class="overflow-x-auto"><table class="w-full text-sm"><thead class="bg-slate-50 text-xs text-slate-600"><tr><th class="px-5 py-3 text-left">Tanggal</th><th class="px-5 py-3 text-left">Produk</th><th class="px-5 py-3 text-left">Pemasok</th><th class="px-5 py-3 text-left">Pcs</th><th class="px-5 py-3 text-left">Total</th><th class="px-5 py-3 text-left">Cara Bayar</th><th class="px-5 py-3 text-left"></th></tr></thead><tbody id="purchase-body" class="divide-y divide-slate-100"></tbody></table></div>
                    </div>
                </section>

                <section id="tab-kasir" class="tab-content hidden fade-in space-y-4">
<h2 class="text-xl md:text-2xl font-bold text-slate-900">Kasir</h2>
<div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
<div class="lg:col-span-7 space-y-3">
<input id="pos-search" type="search" placeholder="Cari produk..." oninput="renderPos()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
<div id="pos-products" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div></div>
<div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm p-4 space-y-3 h-fit">
<div><label class="block text-xs font-semibold text-slate-700 mb-1">Jenis Harga</label><select id="pos-price" onchange="renderPos()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"><option value="umum">Harga umum (sama dengan marketplace)</option><option value="kios">Harga kios</option></select></div>
<div id="pos-cart" class="space-y-2"></div>
<div class="flex justify-between text-sm"><span>Subtotal</span><span id="pos-subtotal"></span></div>
<div><label class="block text-xs font-semibold text-slate-700 mb-1">Diskon (Rp)</label><input id="pos-discount" type="number" min="0" oninput="updatePos()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"></div>
<div class="flex justify-between text-lg font-bold border-t border-slate-200 pt-2"><span>Total</span><span id="pos-total" class="text-emerald-600"></span></div>
<div class="grid grid-cols-2 gap-2"><div><label class="block text-xs font-semibold text-slate-700 mb-1">Cara Bayar</label><select id="pos-method" onchange="updatePos()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"><option>Tunai</option><option>Transfer/QRIS</option><option>Tempo</option></select></div>
<div><label class="block text-xs font-semibold text-slate-700 mb-1">Nama Pembeli</label><input id="pos-customer" placeholder="Umum" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"></div></div>
<div id="pos-cash-wrapper"><label class="block text-xs font-semibold text-slate-700 mb-1">Uang Diterima (Rp)</label><input id="pos-paid" type="number" min="0" oninput="updatePos()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"><p id="pos-change" class="text-sm font-semibold mt-1"></p></div>
<div id="pos-due-wrapper" class="hidden"><label class="block text-xs font-semibold text-slate-700 mb-1">Jatuh Tempo</label><input id="pos-due" type="date" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm"></div>
<button type="button" onclick="checkout()" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-xl">Bayar & Buat Struk</button>
</div></div></section>

                <!-- TAB 3: INPUT PENJUALAN -->
                <section id="tab-penjualan" class="tab-content hidden fade-in space-y-6">
                    <div>
                        <h2 class="text-xl md:text-2xl font-bold text-slate-900">Input Penjualan Multi-Channel</h2>
                        <p class="text-sm text-slate-500">Catat penjualan dari berbagai marketplace atau kios offline. Stok gudang otomatis terpotong.</p>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        <!-- Sales Form -->
                        <div class="lg:col-span-5 bg-white p-5 sm:p-6 rounded-2xl border border-slate-200 shadow-sm h-fit">
                            <h3 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                                <i data-lucide="receipt" class="w-5 h-5 text-emerald-600"></i>
                                Form Transaksi Baru
                            </h3>
                            <form id="sales-form" onsubmit="handleSaleSubmit(event)" class="space-y-4">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Channel Penjualan</label>
                                    <select id="sale-channel" onchange="onChannelChange()" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                        <option value="Shopee">Shopee</option>
                                        <option value="TikTok Shop">TikTok Shop</option>
                                        <option value="Blibli">Blibli</option>
                                        <option value="Lazada">Lazada</option>
                                        <option value="Toco">Toco</option>
                                        <option value="Kios Offline">Kios Offline (B2B)</option>
                                    </select>
                                </div>

                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Pilih Produk</label>
                                    <select id="sale-product" required onchange="updateSalePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                        <!-- Populated via JS -->
                                    </select>
                                </div>

                                <div class="grid grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Satuan Jual</label>
                                        <select id="sale-unit" required onchange="updateSalePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                            <option value="pcs">Pcs / Botol (Eceran)</option>
                                            <option value="box">Box / Dus (Isi 20)</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Jumlah (Qty)</label>
                                        <input type="number" id="sale-qty" min="1" value="1" required oninput="updateSalePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                    </div>
                                </div>

                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Biaya Admin Marketplace / Packing (Rp)</label>
                                    <input type="number" id="sale-fee" min="0" value="3500" oninput="updateSalePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                    <p class="text-[11px] text-slate-500 mt-1">Masukkan 0 jika penjualan offline tanpa biaya admin.</p>
                                </div>

                                <div class="grid grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Status Pembayaran</label>
                                        <select id="sale-status" onchange="toggleDueDateField()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                            <option value="Lunas">Lunas</option>
                                            <option value="Tempo">Tempo (Piutang)</option>
                                        </select>
                                    </div>
                                    <div id="due-date-wrapper" class="hidden">
                                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Jatuh Tempo</label>
                                        <input type="date" id="sale-due-date" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                    </div>
                                </div>

                                <div id="customer-note-wrapper">
                                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Nama Pembeli / Kios (wajib jika tempo)</label>
                                    <input type="text" id="sale-customer" placeholder="Contoh: Kios Tani Makmur" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none">
                                </div>

                                <!-- Live Calculation Preview -->
                                <div class="bg-slate-50 rounded-xl p-3.5 border border-slate-200 space-y-1.5 text-xs">
                                    <div class="flex justify-between text-slate-600">
                                        <span>Total Omzet (harga <span id="preview-price"></span>/pcs):</span>
                                        <span id="preview-omzet" class="font-semibold text-slate-900">Rp 0</span>
                                    </div>
                                    <div class="flex justify-between text-slate-600">
                                        <span>Total HPP + Admin:</span>
                                        <span id="preview-cost" class="font-semibold text-slate-900">Rp 0</span>
                                    </div>
                                    <div class="flex justify-between pt-1.5 border-t border-slate-200 text-sm">
                                        <span class="font-semibold text-slate-700">Estimasi Laba Bersih:</span>
                                        <span id="preview-profit" class="font-bold text-emerald-600">Rp 0</span>
                                    </div>
                                </div>

                                <button type="submit" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-xl shadow-sm transition-colors flex items-center justify-center gap-2">
                                    <i data-lucide="check-circle" class="w-4 h-4"></i>
                                    Simpan Transaksi & Potong Stok
                                </button>
                            </form>
                        </div>

                        <!-- Recent Sales Table -->
                        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                            <div class="p-5 border-b border-slate-200 flex items-center justify-between">
                                <h3 class="font-bold text-slate-900">Riwayat Penjualan Terbaru</h3>
                                <span id="sales-total-badge" class="text-xs font-medium bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full">0 Transaksi</span>
                            </div>
                            <div class="overflow-x-auto flex-1">
                                <table class="w-full text-left border-collapse">
                                    <thead>
                                        <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-semibold text-slate-600 uppercase tracking-wider">
                                            <th class="px-4 py-3">Tanggal & Channel</th>
                                            <th class="px-4 py-3">Produk</th>
                                            <th class="px-4 py-3 text-right">Omzet</th>
                                            <th class="px-4 py-3 text-right">Laba</th>
                                            <th class="px-4 py-3 text-center">Status</th>
                                        </tr>
                                    </thead>
                                    <tbody id="sales-table-body" class="divide-y divide-slate-100 text-xs sm:text-sm">
                                        <!-- Populated via JS -->
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- TAB 4: KEUANGAN & INVESTOR -->
                <section id="tab-keuangan" class="tab-content hidden fade-in space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <h2 class="text-xl md:text-2xl font-bold text-slate-900">Keuangan & Bagi Hasil Investor</h2>
                            <p class="text-sm text-slate-500">Laporan laba rugi, buku kas operasional, dan rekap transparan untuk modal investor.</p>
                        </div>
                        <button onclick="exportFinanceToExcel()" class="inline-flex items-center justify-center gap-2 px-5 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold rounded-xl shadow-md shadow-emerald-600/20 transition-all hover:scale-[1.01] active:scale-[0.99]">
                            <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                            Export Laporan Keuangan (.xlsx)
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
<div><p class="text-xs text-slate-500">Saldo Kas</p><p id="fin-kas" class="text-xl font-bold">Rp 0</p></div>
<form onsubmit="handleCapitalSubmit(event)" class="flex flex-wrap gap-2">
<select id="capital-type" class="px-3 py-2 rounded-xl border border-slate-300 text-sm"><option value="sendiri">Modal sendiri</option><option value="investor">Modal investor</option></select>
<input id="capital-amount" type="number" min="1" required placeholder="Nominal setoran (Rp)" class="px-3 py-2 rounded-xl border border-slate-300 text-sm">
<button class="px-4 py-2 bg-slate-900 text-white text-sm font-medium rounded-xl">Setor Modal</button></form></div>
                    <!-- Profit & Loss with Channel Filter -->
                    <div class="bg-white p-5 sm:p-6 rounded-2xl border border-slate-200 shadow-sm">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2">
                                <i data-lucide="bar-chart-3" class="w-5 h-5 text-emerald-600"></i>
                                Ringkasan Laba Rugi
                            </h3>
                            <select id="filter-channel" onchange="renderFinance()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm font-medium focus:ring-2 focus:ring-emerald-500 outline-none bg-slate-50">
                                <option value="ALL">Semua Channel + Operasional</option>
                                <option value="Shopee">Khusus Shopee</option>
                                <option value="TikTok Shop">Khusus TikTok Shop</option>
                                <option value="Blibli">Khusus Blibli</option>
                                <option value="Lazada">Khusus Lazada</option>
                                <option value="Toco">Khusus Toco</option>
                                <option value="Kios Offline">Khusus Kios Offline</option>
                            </select>
                        </div>

                        <p id="fin-note" class="text-xs text-slate-500 mb-3"></p>
                        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                                <p class="text-xs text-slate-500 mb-1">Total Omzet</p>
                                <p id="fin-omzet" class="text-lg sm:text-xl font-bold text-slate-900">Rp 0</p>
                            </div>
                            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                                <p class="text-xs text-slate-500 mb-1">Total HPP Barang</p>
                                <p id="fin-hpp" class="text-lg sm:text-xl font-bold text-slate-700">Rp 0</p>
                            </div>
                            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                                <p class="text-xs text-slate-500 mb-1">Biaya Admin & Ops</p>
                                <p id="fin-biaya" class="text-lg sm:text-xl font-bold text-rose-600">Rp 0</p>
                            </div>
                            <div class="p-4 rounded-xl bg-emerald-50 border border-emerald-200">
                                <p class="text-xs text-emerald-700 font-medium mb-1">Laba Bersih</p>
                                <p id="fin-laba" class="text-lg sm:text-xl font-bold text-emerald-700">Rp 0</p>
                            </div>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        <!-- Rekap Bagi Hasil Investor -->
                        <div class="lg:col-span-7 bg-white p-5 sm:p-6 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                                <h3 class="font-bold text-slate-900 flex items-center gap-2">
                                    <i data-lucide="handshake" class="w-5 h-5 text-indigo-600"></i>
                                    Rekap Bagi Hasil Investor
                                </h3>
                                <div class="flex items-center gap-2">
                                    <span id="inv-scheme-badge" class="text-xs font-semibold bg-indigo-50 text-indigo-700 px-2.5 py-1 rounded-full">Skema 50 : 50 Laba Bersih</span>
                                    <button onclick="openSchemeModal()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-900 hover:bg-slate-800 text-white transition-colors">
                                        <i data-lucide="settings-2" class="w-3.5 h-3.5"></i>
                                        Edit Skema Bagi Hasil
                                    </button>
                                </div>
                            </div>

                            <div class="bg-gradient-to-br from-indigo-900 to-slate-900 rounded-2xl p-5 text-white mb-5 shadow-md">
                                <div class="flex items-start justify-between mb-4">
                                    <div>
                                        <span class="text-[11px] font-medium uppercase tracking-wider text-indigo-300">Batch Aktif</span>
                                        <h4 id="inv-batch-title" class="text-lg font-bold mt-0.5">Batch Investor Ayah</h4>
                                        <p id="inv-product" class="text-xs text-slate-300"></p>
                                    </div>
                                    <div class="w-10 h-10 rounded-xl bg-white/10 flex items-center justify-center">
                                        <i data-lucide="award" class="w-5 h-5 text-amber-400"></i>
                                    </div>
                                </div>

                                <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-4 border-t border-white/15 text-sm">
                                    <div>
                                        <p id="inv-modal-label" class="text-[11px] text-slate-300">Modal Awal</p>
                                        <p id="inv-modal" class="font-bold text-white">Rp 0</p>
                                    </div>
                                    <div>
                                        <p class="text-[11px] text-slate-300">Terjual</p>
                                        <p id="inv-terjual" class="font-bold text-emerald-400">0 pcs (0 box)</p>
                                    </div>
                                    <div>
                                        <p class="text-[11px] text-slate-300">Sisa Stok</p>
                                        <p id="inv-sisa" class="font-bold text-amber-300">0 pcs</p>
                                    </div>
                                    <div>
                                        <p class="text-[11px] text-slate-300">Omzet Terkumpul</p>
                                        <p id="inv-omzet" class="font-bold text-white">Rp 0</p>
                                    </div><div><p class="text-[11px] text-slate-300">HPP Terjual</p><p id="inv-hpp" class="font-bold text-white">Rp 0</p></div><div><p class="text-[11px] text-slate-300">Biaya Admin</p><p id="inv-admin" class="font-bold text-white">Rp 0</p></div><div><p class="text-[11px] text-slate-300">Biaya Operasional</p><p id="inv-ops" class="font-bold text-white">Rp 0</p></div>
                                    <div>
                                        <p id="inv-profit-basis-label" class="text-[11px] text-slate-300">Laba Bersih Batch</p>
                                        <p id="inv-laba-total" class="font-bold text-emerald-400">Rp 0</p>
                                    </div>
                                    <div>
                                        <p id="inv-share-label" class="text-[11px] text-indigo-300 font-semibold">Hak Bagi Hasil Ayah (50%)</p>
                                        <p id="inv-bagi-hasil" class="font-bold text-lg text-amber-300">Rp 0</p>
                                    </div>
                                </div>
                            </div>

                            <p class="text-xs text-slate-500">
                                * Stok batch investor dianggap terjual lebih dulu sejak tanggal mulai. Laba bersih sudah dikurangi HPP, biaya admin, dan bagian biaya operasional sesuai skema. Jika batch rugi, hak investor ditampilkan Rp 0 (pembagian rugi mengikuti perjanjian Anda).
                            </p>
                        </div>

                        <!-- Buku Kas Pengeluaran Operasional -->
                        <div class="lg:col-span-5 bg-white p-5 sm:p-6 rounded-2xl border border-slate-200 shadow-sm flex flex-col">
                            <h3 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                                <i data-lucide="wallet-cards" class="w-5 h-5 text-rose-500"></i>
                                Arus Kas Keluar (Operasional)
                            </h3>

                            <form id="expense-form" onsubmit="handleExpenseSubmit(event)" class="flex flex-col gap-2.5 mb-4 pb-4 border-b border-slate-100">
                                <input type="text" id="exp-desc" placeholder="Keterangan (mis: Lakban, Bensin, Listrik)" required class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                                <div class="flex gap-2">
                                    <input type="number" id="exp-amount" min="100" placeholder="Nominal (Rp)" required class="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                                    <button type="submit" class="px-4 py-2 bg-slate-900 hover:bg-slate-800 text-white text-sm font-medium rounded-xl transition-colors whitespace-nowrap">
                                        + Catat
                                    </button>
                                </div>
                            </form>

                            <div id="expense-list" class="space-y-2.5 overflow-y-auto max-h-60 pr-1">
                                <!-- Populated via JS -->
                            </div>
                        </div>
                    </div>
                </section>

                <!-- TAB 5: HUTANG USAHA -->
                <section id="tab-hutang" class="tab-content hidden fade-in space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <h2 class="text-xl md:text-2xl font-bold text-slate-900">Manajemen Hutang Usaha</h2>
                            <p class="text-sm text-slate-500">Catat hutang pabrik, tempo ekspedisi, dan pinjaman modal. Pembayaran otomatis tercatat di Arus Kas.</p>
                        </div>
                        <button onclick="openAddDebtModal()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-rose-600 hover:bg-rose-700 text-white text-sm font-medium rounded-xl shadow-sm transition-colors">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i>
                            Catat Hutang Baru
                        </button>
                    </div>

                    <!-- KPI Hutang Cards -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Total Sisa Hutang</span>
                                <div class="w-9 h-9 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                                    <i data-lucide="alert-circle" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="debt-kpi-remaining" class="text-2xl font-bold text-rose-600">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1">Masuk ke Liabilitas Neraca</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Total Sudah Dibayar</span>
                                <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                                    <i data-lucide="check-circle-2" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="debt-kpi-paid" class="text-2xl font-bold text-emerald-600">Rp 0</p>
                            <p class="text-xs text-slate-500 mt-1">Akumulasi cicilan & pelunasan</p>
                        </div>

                        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">Jatuh Tempo Dekat / Lewat</span>
                                <div class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
                                    <i data-lucide="calendar-warning" class="w-5 h-5"></i>
                                </div>
                            </div>
                            <p id="debt-kpi-due-count" class="text-2xl font-bold text-amber-600">0 Tagihan</p>
                            <p class="text-xs text-slate-500 mt-1">Dalam H-7 atau sudah lewat jatuh tempo</p>
                        </div>
                    </div>

                    <!-- Debts Table -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 border-b border-slate-200 text-xs font-semibold text-slate-600 uppercase tracking-wider">
                                        <th class="px-5 py-3.5">Kreditor & Keterangan</th>
                                        <th class="px-5 py-3.5">Jatuh Tempo</th>
                                        <th class="px-5 py-3.5 text-right">Total Hutang</th>
                                        <th class="px-5 py-3.5 text-right">Sudah Dibayar</th>
                                        <th class="px-5 py-3.5 text-right">Sisa Hutang</th>
                                        <th class="px-5 py-3.5 text-center">Status</th>
                                        <th class="px-5 py-3.5 text-center">Aksi</th>
                                    </tr>
                                </thead>
                                <tbody id="debts-table-body" class="divide-y divide-slate-100 text-sm">
                                    <!-- Populated via JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>

            </div>
        </main>

        <!-- Mobile Bottom Navigation -->
        <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 flex justify-around items-center px-1 py-2 z-40 shadow-[0_-4px_12px_rgba(0,0,0,0.04)]">
            <button onclick="switchTab('dashboard')" id="mnav-dashboard" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-emerald-600">
                <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Dashboard</span>
            </button>
            <button onclick="switchTab('gudang')" id="mnav-gudang" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-slate-500">
                <i data-lucide="boxes" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Gudang</span>
            </button>
            <button onclick="switchTab('kasir')" id="mnav-kasir" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-slate-500">
                <i data-lucide="calculator" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Kasir</span>
            </button>
            <button onclick="switchTab('penjualan')" id="mnav-penjualan" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-slate-500">
                <i data-lucide="shopping-cart" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Online</span>
            </button>
            <button onclick="switchTab('hutang')" id="mnav-hutang" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-slate-500">
                <i data-lucide="credit-card" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Hutang</span>
            </button>
            <button onclick="switchTab('keuangan')" id="mnav-keuangan" class="mnav-btn flex flex-col items-center gap-1 px-2 py-1.5 rounded-xl text-slate-500">
                <i data-lucide="wallet" class="w-5 h-5"></i>
                <span class="text-[10px] font-medium">Keuangan</span>
            </button>
        </nav>
    </div>

    <!-- MODAL: Input Stok Masuk (Restock) -->
    <div id="restockModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-slate-900">Input Stok Masuk (Restock)</h3>
                <button onclick="closeRestockModal()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleRestockSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Pilih Produk</label>
                    <select id="restock-product" onchange="updateRestockPreview()" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                        <!-- Populated via JS -->
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Jumlah Masuk (Box / Dus)</label>
                    <input type="number" id="restock-box" min="1" value="5" required oninput="updateRestockPreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    <p id="restock-preview" class="text-xs text-emerald-600 font-medium mt-1.5">Otomatis menambah +100 pcs/botol ke stok gudang.</p>
                </div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Harga Beli per Pcs/Botol (Rp)</label><input type="number" id="restock-price" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="1" step="any" required oninput="updateRestockPreview()"></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Pemasok</label><input type="text" id="restock-supplier" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Cara Bayar</label><select id="restock-method" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" onchange="updateRestockPreview()"><option value="tunai">Tunai (kas keluar)</option><option value="tempo">Tempo (jadi hutang)</option><option value="awal_sendiri">Stok awal - modal sendiri</option><option value="awal_investor">Stok awal - modal investor</option></select></div><div id="restock-due-wrapper"><label class="block text-xs font-semibold text-slate-700 mb-1.5">Jatuh Tempo</label><input type="date" id="restock-due" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></div>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="closeRestockModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                    <button type="submit" class="flex-1 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-xl text-sm">Tambahkan Stok</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL: Konfirmasi Reset Data Demo -->
    <div id="resetModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl fade-in text-center">
            <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                <i data-lucide="rotate-ccw" class="w-6 h-6"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-1">Reset Data?</h3>
            <p class="text-sm text-slate-500 mb-5">Semua data di browser ini akan diganti. Unduh backup dulu jika masih diperlukan.</p>
            <div class="flex gap-3">
                <button onclick="closeResetModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                <button onclick="confirmResetData('demo')" class="flex-1 py-2.5 bg-rose-600 text-white font-semibold rounded-xl text-sm">Data Demo</button>
                <button onclick="confirmResetData('empty')" class="flex-1 py-2.5 bg-slate-900 text-white font-semibold rounded-xl text-sm">Kosongkan</button>
            </div>
        </div>
    </div>

    <!-- MODAL: Edit / Opname Stok -->
    <div id="opnameModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h3 class="text-lg font-bold text-slate-900">Produk & Opname Stok</h3>
                    <p id="opname-product-name" class="text-xs font-medium text-emerald-600 mt-0.5">-</p>
                </div>
                <button onclick="closeOpnameModal()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="opname-form" onsubmit="handleOpnameSubmit(event)" class="space-y-4">
                <input type="hidden" id="opname-product-id"><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Nama Produk</label><input type="text" id="opname-name" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" required></div><div class="grid grid-cols-3 gap-2"><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Satuan Besar</label><input type="text" id="opname-unit-box" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Satuan Ecer</label><input type="text" id="opname-unit-pcs" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Isi per Box</label><input type="number" id="opname-per-box" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="1" oninput="updateOpnamePreview()"></div></div><div class="grid grid-cols-2 gap-3"><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Harga Marketplace/pcs</label><input type="number" id="opname-price-market" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="0" required></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Harga Kios/pcs</label><input type="number" id="opname-price-kios" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="0" required></div></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Sumber Modal (label)</label><input type="text" id="opname-source" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></div><div id="opname-stock-fields" class="space-y-4">
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label id="opname-label-box" class="block text-xs font-semibold text-slate-700 mb-1.5">Jumlah Box / Dus</label>
                        <input type="number" id="opname-box" min="0" required oninput="updateOpnamePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    </div>
                    <div>
                        <label id="opname-label-pcs" class="block text-xs font-semibold text-slate-700 mb-1.5">Sisa Pcs / Botol</label>
                        <input type="number" id="opname-pcs" min="0" required oninput="updateOpnamePreview()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    </div>
                </div>
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs flex justify-between items-center">
                    <span class="text-slate-600">Total Stok Fisik Baru:</span>
                    <span id="opname-total-preview" class="font-bold text-slate-900 text-sm">0 pcs</span>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">HPP per Pcs/Botol (Rp)</label>
                        <input type="number" id="opname-hpp" min="0" step="any" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Batas Min. Restock</label>
                        <input type="number" id="opname-threshold" min="0" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Catatan Penyesuaian / Alasan Opname</label>
                    <input type="text" id="opname-reason" placeholder="Wajib jika stok/HPP berubah" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                </div></div>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="closeOpnameModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                    <button type="submit" class="flex-1 py-2.5 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold rounded-xl text-sm">Simpan Perubahan</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL: Catat Hutang Baru -->
    <div id="addDebtModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-slate-900">Catat Hutang Baru</h3>
                <button onclick="closeAddDebtModal()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleAddDebtSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Kreditor / Supplier</label>
                    <input type="text" id="debt-creditor" placeholder="Contoh: PT Kusuma Dipa Nugraha" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Keterangan / No. Invoice</label>
                    <input type="text" id="debt-desc" placeholder="Contoh: INV-2026-089 Restock Dolomit" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Kategori Hutang</label>
                    <select id="debt-category" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                        <option value="Hutang Dagang/Tempo Pabrik">Hutang Dagang / Tempo Pabrik</option>
                        <option value="Hutang Operasional">Hutang Operasional</option>
                        <option value="Pinjaman Modal">Pinjaman Modal</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Total Hutang (Rp)</label>
                    <input type="number" id="debt-total" min="1000" required placeholder="Contoh: 2500000" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Tanggal Transaksi</label>
                        <input type="date" id="debt-date" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1.5">Tanggal Jatuh Tempo</label>
                        <input type="date" id="debt-due-date" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-rose-500 outline-none">
                    </div>
                </div>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="closeAddDebtModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                    <button type="submit" class="flex-1 py-2.5 bg-rose-600 hover:bg-rose-700 text-white font-semibold rounded-xl text-sm">Simpan Hutang</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL: Bayar / Cicil Hutang -->
    <div id="payDebtModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h3 class="text-lg font-bold text-slate-900">Bayar / Cicil Hutang</h3>
                    <p id="pay-debt-title" class="text-xs font-medium text-rose-600 mt-0.5">-</p>
                </div>
                <button onclick="closePayDebtModal()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handlePayDebtSubmit(event)" class="space-y-4">
                <input type="hidden" id="pay-debt-id">
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs flex justify-between items-center">
                    <span class="text-slate-600">Sisa Hutang Saat Ini:</span>
                    <span id="pay-debt-remaining" class="font-bold text-rose-600 text-sm">Rp 0</span>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Nominal Pembayaran (Rp)</label>
                    <input type="number" id="pay-debt-amount" min="100" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-emerald-500 outline-none">
                    <button type="button" onclick="fillFullDebtPayment()" class="text-[11px] font-semibold text-emerald-600 hover:underline mt-1.5">Isi Nominal Pelunasan Penuh</button>
                </div>
                <p class="text-[11px] text-slate-500">Pembayaran ini akan otomatis mengurangi Sisa Hutang dan dicatat sebagai kas keluar di <strong>Arus Kas (Keuangan)</strong>.</p>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="closePayDebtModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                    <button type="submit" class="flex-1 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-xl text-sm">Simpan Pembayaran</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL: Edit Skema Bagi Hasil Investor -->
    <div id="schemeModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl fade-in max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-slate-900">Edit Skema Bagi Hasil</h3>
                <button onclick="closeSchemeModal()" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleSchemeSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Nama Investor</label>
                    <input type="text" id="scheme-investor-name" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                </div>
                <div>
                    <div class="flex justify-between items-center mb-1.5">
                        <label class="text-xs font-semibold text-slate-700">Persentase Bagian Investor (%)</label>
                        <span id="scheme-manager-preview" class="text-xs font-semibold text-emerald-600">Pengelola: 50%</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <input type="range" id="scheme-investor-slider" min="0" max="100" value="50" oninput="syncSchemeInputs(this.value)" class="flex-1 accent-indigo-600">
                        <input type="number" id="scheme-investor-pct" min="0" max="100" value="50" required oninput="syncSchemeInputs(this.value)" class="w-20 px-3 py-2 rounded-xl border border-slate-300 text-sm text-center font-bold focus:ring-2 focus:ring-indigo-500 outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1.5">Mode Perhitungan Bagi Hasil</label>
                    <select id="scheme-mode" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                        <option value="net">Laba Bersih (dikurangi admin & operasional)</option>
                        <option value="gross">Dari Laba Kotor (Omzet - HPP)</option>
                    </select>
                </div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Produk Batch</label><select id="scheme-product" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ></select></div><div class="grid grid-cols-2 gap-3"><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Jumlah Modal (Box)</label><input type="number" id="scheme-batch" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="0" required></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">HPP Batch/pcs (Rp)</label><input type="number" id="scheme-hpp" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="0" step="any" required></div></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Tanggal Mulai Batch</label><input type="date" id="scheme-start" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" required></div><div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Alokasi Biaya Operasional ke Batch</label><select id="scheme-ops" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" ><option value="omzet">Proporsional omzet (disarankan)</option><option value="qty">Proporsional jumlah pcs</option><option value="all">Seluruh biaya operasional</option></select></div>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="closeSchemeModal()" class="flex-1 py-2.5 border border-slate-300 text-slate-700 font-medium rounded-xl hover:bg-slate-50 text-sm">Batal</button>
                    <button type="submit" class="flex-1 py-2.5 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold rounded-xl text-sm">Simpan Skema</button>
                </div>
            </form>
        </div>
    </div>

    <div id="receiveModal" class="fixed inset-0 bg-slate-900/50 z-50 hidden items-center justify-center p-4">
<div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl">
<h3 class="text-lg font-bold">Terima Pembayaran Piutang</h3><p id="receive-title" class="text-xs text-emerald-600 mb-3"></p>
<form onsubmit="handleReceiveSubmit(event)" class="space-y-4"><input type="hidden" id="receive-id">
<p class="text-sm">Sisa piutang: <strong id="receive-remaining"></strong></p>
<div><label class="block text-xs font-semibold text-slate-700 mb-1.5">Nominal Diterima (Rp)</label><input type="number" id="receive-amount" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" min="1" required></div>
<div class="flex gap-3"><button type="button" onclick="closeModal('receiveModal')" class="flex-1 py-2.5 border border-slate-300 rounded-xl text-sm">Batal</button>
<button class="flex-1 py-2.5 bg-emerald-600 text-white font-semibold rounded-xl text-sm">Simpan</button></div></form></div></div>

    <div id="receiptModal" class="fixed inset-0 bg-slate-900/50 z-50 hidden items-center justify-center p-4">
<div class="bg-white rounded-2xl w-full max-w-xs p-4 max-h-[90vh] overflow-y-auto"><div id="receipt-slot"><div id="receipt"></div></div>
<div class="flex gap-2 mt-3"><button onclick="closeModal('receiptModal')" class="flex-1 py-2.5 border border-slate-300 rounded-xl text-sm">Tutup</button>
<button onclick="printReceipt()" class="flex-1 py-2.5 bg-emerald-600 text-white font-semibold rounded-xl text-sm">Cetak Struk</button></div></div></div>

    <script>
// ===== DATA =====
const STORAGE_KEY = 'quality_hub_erp_mini_v4';
const CHANNELS = ['Shopee', 'TikTok Shop', 'Blibli', 'Lazada', 'Toco', 'Kios Offline'];
const $ = id => document.getElementById(id);
const sum = (arr, f) => arr.reduce((t, x) => t + f(x), 0);
const esc = v => String(v ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid = p => p + '-' + Date.now().toString(36).toUpperCase() + Math.floor(Math.random() * 1000);
const num = id => Number($(id).value) || 0;
// Tanggal mengikuti jam perangkat (WIB), bukan UTC
function todayStr(d = new Date()) {
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
}
function formatRupiah(n) {
    const r = Math.round(n) || 0;
    return (r < 0 ? '-Rp ' : 'Rp ') + Math.abs(r).toLocaleString('id-ID');
}

function emptyState() {
    const base = (id, name, unitBoxName, unitPcsName, market, kios, low) =>
        ({ id, name, unitBoxName, unitPcsName, pcsPerBox: 20, stockPcs: 0, hppPerPcs: 0, priceMarket: market, priceKios: kios, lowStockThreshold: low, capitalSource: 'Modal Sendiri' });
    return {
        products: [
            base('interflor', 'NPK 16-16-16 Interflor (1kg)', 'Box', 'pcs', 26000, 26000, 40),
            base('hibaflor', 'NPK 15-15-15 Hibaflor (1kg)', 'Box', 'pcs', 23500, 23500, 40),
            base('sfloran', 'Pupuk Cair S. Floran', 'Dus', 'botol', 35000, 35000, 30),
            base('dolomit', 'Dolomit (1kg)', 'Box', 'pcs', 11000, 11000, 40)
        ],
        sales: [], purchases: [], expenses: [], debts: [], cash: [], capital: [], adjustments: [], opnameLogs: [],
        investorScheme: { investorName: 'Investor', investorPct: 50, calcMode: 'net', productId: 'interflor', batchBox: 0, batchHpp: 0, startDate: todayStr(), opsMethod: 'omzet' }
    };
}

function demoState() {
    const s = emptyState();
    const stock = { interflor: [245, 18500], hibaflor: [132, 16500], sfloran: [28, 22000], dolomit: [180, 6000] };
    s.products.forEach(p => { [p.stockPcs, p.hppPerPcs] = stock[p.id]; });
    s.products[0].capitalSource = 'Investor Ayah';
    s.investorScheme = { investorName: 'Ayah', investorPct: 50, calcMode: 'net', productId: 'interflor', batchBox: 17, batchHpp: 18500, startDate: '2026-12-01', opsMethod: 'omzet' };
    const sale = (id, date, channel, pid, unitLabel, qtyPcs, omzet, adminFee, status, dueDate, customer) => {
        const p = s.products.find(x => x.id === pid);
        const hppTotal = qtyPcs * p.hppPerPcs;
        return { id, date, channel, productId: pid, productName: p.name, unitLabel, qtyPcs, omzet, hppTotal, adminFee, netProfit: omzet - hppTotal - adminFee, status, dueDate, customer, payments: [] };
    };
    s.sales = [
        sale('TRX-105', '2026-12-28', 'Lazada', 'dolomit', '15 pcs', 15, 165000, 8500, 'Lunas', '', 'Pembeli Lazada'),
        sale('TRX-104', '2026-12-28', 'Blibli', 'hibaflor', '1 Box (20 pcs)', 20, 470000, 18000, 'Lunas', '', 'Pembeli Blibli'),
        sale('TRX-103', '2026-12-27', 'TikTok Shop', 'sfloran', '12 botol', 12, 420000, 21000, 'Lunas', '', 'Pembeli TikTok'),
        sale('TRX-102', '2026-12-27', 'Shopee', 'interflor', '35 pcs', 35, 910000, 45500, 'Lunas', '', 'Pembeli Shopee'),
        sale('TRX-101', '2026-12-26', 'Kios Offline', 'interflor', '3 Box (60 pcs)', 60, 1560000, 0, 'Tempo', '2027-01-05', 'Kios Tani Makmur')
    ];
    s.expenses = [
        { id: 'EXP-1', date: '2026-12-25', desc: 'Lakban & Bubble Wrap Packing', amount: 85000 },
        { id: 'EXP-2', date: '2026-12-26', desc: 'Bensin Pengiriman Kios', amount: 50000 },
        { id: 'EXP-3', date: '2026-12-27', desc: 'Token Listrik Gudang', amount: 100000 }
    ];
    s.debts = [
        { id: 'HTG-101', creditor: 'PT Kusuma Dipa Nugraha', desc: 'Restock Dolomit & Hibaflor Tempo 30 Hari', category: 'Hutang Dagang/Tempo Pabrik', totalAmount: 4200000, paidAmount: 1500000, date: '2026-12-02', dueDate: '2027-01-01', origin: 'awal' },
        { id: 'HTG-102', creditor: 'Pinjaman Modal Operasional', desc: 'Pembelian Karton & Lakban Packing', category: 'Pinjaman Modal', totalAmount: 1200000, paidAmount: 0, date: '2026-12-15', dueDate: '2026-12-30', origin: 'awal' }
    ];
    s.opnameLogs = [{ id: 'OPN-1', date: '2026-12-26', productName: 'Pupuk Cair S. Floran', oldStock: 30, newStock: 28, unitPcsName: 'botol', reason: '2 botol bocor saat bongkar muat gudang' }];
    // Saldo awal demo: dihitung sekali supaya neraca awal seimbang
    const openingCash = 3000000;
    s.cash = [{ id: 'KAS-0', date: '2026-12-01', desc: 'Saldo kas awal (demo)', amount: openingCash }];
    s.sales.forEach(x => s.cash.push({ id: uid('KAS'), date: x.date, ref: x.id, desc: (x.status === 'Lunas' ? 'Penjualan ' : 'Biaya admin ') + x.channel, amount: (x.status === 'Lunas' ? x.omzet : 0) - x.adminFee }));
    s.cash = s.cash.filter(c => c.amount !== 0);
    s.expenses.forEach(e => s.cash.push({ id: uid('KAS'), date: e.date, ref: e.id, desc: 'Operasional - ' + e.desc, amount: -e.amount }));
    const investorModal = 17 * 20 * 18500;
    s.capital = [{ id: 'MDL-INV', type: 'investor', amount: investorModal }];
    const c = computeTotals(s);
    s.capital.push({ id: 'MDL-OWN', type: 'sendiri', amount: c.totalAset - c.hutang - investorModal - c.laba });
    return s;
}

// ===== HITUNGAN =====
const paidOf = s => sum(s.payments || [], p => p.amount);
const receivableOf = s => s.status === 'Tempo' ? Math.max(0, s.omzet - paidOf(s)) : 0;
const debtRem = d => Math.max(0, d.totalAmount - d.paidAmount);

function computeTotals(s) {
    const omzet = sum(s.sales, x => x.omzet);
    const hpp = sum(s.sales, x => x.hppTotal);
    const admin = sum(s.sales, x => x.adminFee);
    const ops = sum(s.expenses, x => x.amount);
    const adj = sum(s.adjustments, x => x.amount);
    const kas = sum(s.cash, x => x.amount);
    const piutang = sum(s.sales, receivableOf);
    const persediaan = sum(s.products, p => p.stockPcs * p.hppPerPcs);
    const hutang = sum(s.debts, debtRem);
    const modalInvestor = sum(s.capital.filter(c => c.type === 'investor'), c => c.amount);
    const modalSendiri = sum(s.capital.filter(c => c.type === 'sendiri'), c => c.amount);
    const laba = omzet - hpp - admin - ops + adj;
    const totalAset = kas + piutang + persediaan;
    return { omzet, hpp, admin, ops, adj, kas, piutang, persediaan, hutang, modalInvestor, modalSendiri, laba, totalAset, totalPasiva: hutang + modalInvestor + modalSendiri + laba };
}

// Stok batch investor dianggap terjual lebih dulu (FIFO) sejak tanggal mulai
function computeInvestor(s) {
    const sc = s.investorScheme;
    const product = s.products.find(p => p.id === sc.productId);
    const batchPcs = sc.batchBox * (product ? product.pcsPerBox : 0);
    const rows = s.sales.filter(x => x.productId === sc.productId && x.date >= sc.startDate).slice().reverse()
        .sort((a, b) => a.date.localeCompare(b.date));
    let sold = 0, omzet = 0, hpp = 0, admin = 0, endDate = '';
    for (const x of rows) {
        if (sold >= batchPcs) break;
        const take = Math.min(x.qtyPcs, batchPcs - sold);
        const ratio = take / x.qtyPcs;
        sold += take;
        omzet += x.omzet * ratio;
        hpp += take * sc.batchHpp;
        admin += x.adminFee * ratio;
        if (sold >= batchPcs) endDate = x.date;
    }
    const inPeriod = d => d >= sc.startDate && (!endDate || d <= endDate);
    const allSales = s.sales.filter(x => inPeriod(x.date));
    const opsPeriod = sum(s.expenses.filter(e => inPeriod(e.date)), e => e.amount);
    let share = 1;
    if (sc.opsMethod === 'omzet') { const t = sum(allSales, x => x.omzet); share = t ? omzet / t : 0; }
    if (sc.opsMethod === 'qty') { const t = sum(allSales, x => x.qtyPcs); share = t ? sold / t : 0; }
    const ops = sold > 0 ? opsPeriod * share : 0;
    const gross = omzet - hpp;
    const basis = sc.calcMode === 'gross' ? gross : gross - admin - ops;
    const hak = Math.max(0, basis) * sc.investorPct / 100;
    return { product, batchPcs, sold, sisa: Math.max(0, batchPcs - sold), modal: batchPcs * sc.batchHpp, omzet, hpp, admin, ops, basis, hak, pengelola: basis - hak };
}

// ===== PENYIMPANAN =====
function loadState() {
    try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) return JSON.parse(saved);
    } catch (e) { console.warn(e); }
    return demoState();
}
function saveState() {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
    catch (e) { showToast('Data gagal disimpan di browser. Segera unduh backup.', 'error'); }
}
let state = loadState();
function commit(message) { saveState(); renderAll(); if (message) showToast(message); }
function addCash(date, desc, amount, ref) {
    if (amount) state.cash.push({ id: uid('KAS'), date, desc, amount, ref });
}

// ===== UMUM =====
function showToast(message, type = 'success') {
    const toast = document.createElement('div');
    const bg = type === 'success' ? 'bg-slate-900 border-emerald-500 text-white' : 'bg-rose-600 border-rose-400 text-white';
    toast.className = `pointer-events-auto px-4 py-3 rounded-xl border-l-4 shadow-lg text-sm font-medium fade-in ${bg}`;
    toast.textContent = message;
    $('toastContainer').appendChild(toast);
    setTimeout(() => toast.remove(), 3500);
}
const fail = msg => showToast(msg, 'error');
function openModal(id) { $(id).classList.remove('hidden'); $(id).classList.add('flex'); }
function closeModal(id) { $(id).classList.add('hidden'); $(id).classList.remove('flex'); }
const empty = (cols, text) => `<tr><td colspan="${cols}" class="px-4 py-6 text-center text-slate-400">${text}</td></tr>`;
const linkBtn = (onclick, label, color = 'rose') =>
    `<button onclick="${onclick}" class="text-xs font-semibold text-${color}-600 hover:underline">${label}</button>`;

function switchTab(tabId) {
    document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
    $(`tab-${tabId}`).classList.remove('hidden');
    document.querySelectorAll('.nav-btn').forEach(b => {
        const on = b.id === `nav-${tabId}`;
        b.classList.toggle('bg-emerald-600/20', on);
        b.classList.toggle('text-emerald-400', on);
        b.classList.toggle('hover:bg-slate-800', !on);
        b.classList.toggle('hover:text-white', !on);
    });
    document.querySelectorAll('.mnav-btn').forEach(b => {
        const on = b.id === `mnav-${tabId}`;
        b.classList.toggle('text-emerald-600', on);
        b.classList.toggle('text-slate-500', !on);
    });
    renderAll();
}

function renderAll() {
    renderPos(); renderDashboard(); renderInventory(); renderPurchases(); renderOpnameLogs(); populateProductSelects();
    renderSalesTable(); updateSalePreview(); renderDebts(); renderFinance();
    if (window.lucide) lucide.createIcons();
}

// ===== DASHBOARD =====
function renderDashboard() {
    const t = computeTotals(state);
    const open = state.sales.filter(s => receivableOf(s) > 0);
    $('kpi-aset-stok').textContent = formatRupiah(t.persediaan);
    $('kpi-total-pcs').textContent = `${sum(state.products, p => p.stockPcs).toLocaleString('id-ID')} pcs/botol tersedia`;
    $('kpi-omzet').textContent = formatRupiah(t.omzet);
    $('kpi-trx-count').textContent = `${state.sales.length} transaksi tercatat`;
    $('kpi-laba-bersih').textContent = formatRupiah(t.laba);
    $('kpi-piutang').textContent = formatRupiah(t.piutang);
    $('kpi-piutang-count').textContent = `${open.length} tagihan kios aktif`;
    $('dash-sisa-hutang').textContent = formatRupiah(t.hutang);
    $('dash-hutang-alert').textContent = `${state.debts.filter(d => debtRem(d) > 0 && getDaysUntil(d.dueDate) <= 7).length} tagihan jatuh tempo dekat/lewat`;

    const totals = CHANNELS.map(name => ({ name, total: sum(state.sales.filter(s => s.channel === name), s => s.omzet) }));
    const max = Math.max(1, ...totals.map(c => c.total));
    $('channel-chart').innerHTML = totals.map(c => `
        <div>
            <div class="flex justify-between text-xs mb-1"><span class="font-medium text-slate-700">${c.name}</span><span class="font-semibold">${formatRupiah(c.total)}</span></div>
            <div class="w-full bg-slate-100 rounded-full h-2.5"><div class="bg-emerald-500 h-2.5 rounded-full" style="width:${c.total / max * 100}%"></div></div>
        </div>`).join('');

    const low = state.products.filter(p => p.stockPcs <= p.lowStockThreshold);
    $('low-stock-list').innerHTML = low.length ? low.map(p => `
        <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-rose-50 border border-rose-100">
            <div><p class="text-xs font-bold text-rose-900">${esc(p.name)}</p><p class="text-[11px] text-rose-700">Sisa: ${p.stockPcs} ${esc(p.unitPcsName)}</p></div>
            ${linkBtn(`openRestockModal('${p.id}')`, 'Restock')}
        </div>`).join('') : '<p class="text-xs text-slate-500">Semua stok aman.</p>';

    $('due-date-list').innerHTML = open.length ? open.slice().sort((a, b) => a.dueDate.localeCompare(b.dueDate)).map(s => {
        const d = getDaysUntil(s.dueDate);
        return `<div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-amber-50 border border-amber-100">
            <div><p class="text-xs font-bold text-amber-900">${esc(s.customer)}</p><p class="text-[11px] ${d < 0 ? 'text-rose-600 font-bold' : 'text-amber-700'}">${esc(s.dueDate)}${d < 0 ? ` (lewat ${-d} hari)` : ''}</p></div>
            <div class="text-right"><p class="text-xs font-bold text-amber-800">${formatRupiah(receivableOf(s))}</p>${linkBtn(`openReceiveModal('${s.id}')`, 'Terima Bayar', 'emerald')}</div>
        </div>`;
    }).join('') : '<p class="text-xs text-slate-500">Tidak ada piutang aktif.</p>';
}

// ===== GUDANG =====
function renderInventory() {
    $('inventory-table-body').innerHTML = state.products.map(p => {
        const isLow = p.stockPcs <= p.lowStockThreshold;
        const rest = p.stockPcs % p.pcsPerBox;
        return `<tr class="hover:bg-slate-50">
            <td class="px-5 py-4"><p class="font-semibold text-slate-900">${esc(p.name)}</p><p class="text-xs text-slate-500">1 ${esc(p.unitBoxName)} = ${p.pcsPerBox} ${esc(p.unitPcsName)}</p></td>
            <td class="px-5 py-4 text-xs">${esc(p.capitalSource)}</td>
            <td class="px-5 py-4 text-center">${Math.floor(p.stockPcs / p.pcsPerBox)} ${esc(p.unitBoxName)}${rest ? ` + ${rest}` : ''}</td>
            <td class="px-5 py-4 text-center font-bold ${isLow ? 'text-rose-600' : 'text-emerald-600'}">${p.stockPcs} ${esc(p.unitPcsName)}${isLow ? '<span class="block text-[10px]">Stok Menipis</span>' : ''}</td>
            <td class="px-5 py-4 text-right">${formatRupiah(p.hppPerPcs)}</td>
            <td class="px-5 py-4 text-right whitespace-nowrap">${formatRupiah(p.priceMarket)}<span class="block text-xs text-slate-500">Kios: ${formatRupiah(p.priceKios)}</span></td>
            <td class="px-5 py-4 text-right font-semibold">${formatRupiah(p.stockPcs * p.hppPerPcs)}</td>
            <td class="px-5 py-4 text-center whitespace-nowrap space-x-2">${linkBtn(`openRestockModal('${p.id}')`, 'Restock', 'emerald')} ${linkBtn(`openOpnameModal('${p.id}')`, 'Edit / Opname', 'indigo')}</td>
        </tr>`;
    }).join('');
}

function openRestockModal(productId) {
    populateProductSelects();
    if (productId) $('restock-product').value = productId;
    $('restock-box').value = 5;
    $('restock-price').value = '';
    $('restock-supplier').value = '';
    $('restock-method').value = 'tunai';
    $('restock-due').value = todayStr(new Date(Date.now() + 30 * 864e5));
    updateRestockPreview();
    openModal('restockModal');
}
function closeRestockModal() { closeModal('restockModal'); }
function updateRestockPreview() {
    const p = state.products.find(x => x.id === $('restock-product').value);
    if (!p) return;
    const pcs = num('restock-box') * p.pcsPerBox;
    const price = num('restock-price');
    $('restock-preview').textContent = `Menambah ${pcs} ${p.unitPcsName}. Total pembelian ${formatRupiah(pcs * price)}.`;
    $('restock-due-wrapper').classList.toggle('hidden', $('restock-method').value !== 'tempo');
}
function handleRestockSubmit(e) {
    e.preventDefault();
    const p = state.products.find(x => x.id === $('restock-product').value);
    const box = num('restock-box'), price = num('restock-price'), method = $('restock-method').value;
    const supplier = $('restock-supplier').value.trim() || 'Pemasok';
    if (!p || !Number.isInteger(box) || box < 1 || price <= 0) return fail('Isi jumlah box dan harga beli per pcs.');
    if (method === 'tempo' && !$('restock-due').value) return fail('Isi tanggal jatuh tempo.');
    const qtyPcs = box * p.pcsPerBox, total = qtyPcs * price, date = todayStr(), id = uid('BELI');
    // HPP rata-rata tertimbang
    p.hppPerPcs = (p.stockPcs * p.hppPerPcs + total) / (p.stockPcs + qtyPcs);
    p.stockPcs += qtyPcs;
    if (method === 'tunai') addCash(date, `Pembelian ${p.name} - ${supplier}`, -total, id);
    if (method === 'tempo') state.debts.unshift({ id: uid('HTG'), creditor: supplier, desc: `Pembelian ${box} ${p.unitBoxName} ${p.name}`, category: 'Hutang Dagang/Tempo Pabrik', totalAmount: total, paidAmount: 0, date, dueDate: $('restock-due').value, origin: 'beli', ref: id });
    if (method === 'awal_sendiri' || method === 'awal_investor') state.capital.push({ id: uid('MDL'), type: method === 'awal_investor' ? 'investor' : 'sendiri', amount: total, ref: id });
    state.purchases.unshift({ id, date, productId: p.id, productName: p.name, qtyPcs, total, method, supplier });
    closeRestockModal();
    commit(`Stok ${p.name} bertambah ${qtyPcs} ${p.unitPcsName}.`);
}
const METHOD_LABEL = { tunai: 'Tunai', tempo: 'Tempo', awal_sendiri: 'Stok awal (modal sendiri)', awal_investor: 'Stok awal (modal investor)' };
function renderPurchases() {
    $('purchase-body').innerHTML = state.purchases.length ? state.purchases.map(x => `
        <tr><td class="px-5 py-3">${x.date}</td><td class="px-5 py-3">${esc(x.productName)}</td><td class="px-5 py-3">${esc(x.supplier)}</td>
        <td class="px-5 py-3 text-right">${x.qtyPcs}</td><td class="px-5 py-3 text-right">${formatRupiah(x.total)}</td><td class="px-5 py-3">${METHOD_LABEL[x.method]}</td>
        <td class="px-5 py-3">${linkBtn(`cancelPurchase('${x.id}')`, 'Batalkan')}</td></tr>`).join('') : empty(7, 'Belum ada pembelian.');
}
function cancelPurchase(id) {
    const x = state.purchases.find(v => v.id === id);
    const p = x && state.products.find(v => v.id === x.productId);
    if (!p) return;
    const debt = state.debts.find(d => d.ref === id);
    if (debt && debt.paidAmount > 0) return fail('Hutang pembelian ini sudah dicicil, tidak bisa dibatalkan.');
    const left = p.stockPcs - x.qtyPcs, value = p.stockPcs * p.hppPerPcs - x.total;
    if (left < 0 || value < -1 || (left === 0 && Math.abs(value) > 1)) return fail('Tidak bisa dibatalkan karena sebagian barangnya sudah keluar. Gunakan Opname.');
    if (!confirm('Batalkan pembelian ini?')) return;
    p.stockPcs = left;
    if (left > 0) p.hppPerPcs = Math.max(0, value / left);
    ['cash', 'debts', 'capital'].forEach(k => state[k] = state[k].filter(v => v.ref !== id));
    state.purchases = state.purchases.filter(v => v.id !== id);
    commit('Pembelian dibatalkan.');
}

function openOpnameModal(productId) {
    const p = state.products.find(x => x.id === productId);
    $('opname-form').reset();
    $('opname-product-id').value = p ? p.id : '';
    $('opname-product-name').textContent = p ? p.name : 'Produk baru (stok diisi lewat Restock)';
    $('opname-name').value = p ? p.name : '';
    $('opname-unit-box').value = p ? p.unitBoxName : 'Box';
    $('opname-unit-pcs').value = p ? p.unitPcsName : 'pcs';
    $('opname-per-box').value = p ? p.pcsPerBox : 20;
    $('opname-per-box').disabled = !!p;
    $('opname-box').value = p ? Math.floor(p.stockPcs / p.pcsPerBox) : 0;
    $('opname-pcs').value = p ? p.stockPcs % p.pcsPerBox : 0;
    $('opname-hpp').value = p ? Math.round(p.hppPerPcs * 100) / 100 : 0;
    $('opname-price-market').value = p ? p.priceMarket : '';
    $('opname-price-kios').value = p ? p.priceKios : '';
    $('opname-threshold').value = p ? p.lowStockThreshold : 40;
    $('opname-source').value = p ? p.capitalSource : 'Modal Sendiri';
    $('opname-stock-fields').classList.toggle('hidden', !p);
    $('opname-reason').required = false;
    updateOpnamePreview();
    openModal('opnameModal');
}
function closeOpnameModal() { closeModal('opnameModal'); }
function updateOpnamePreview() {
    $('opname-total-preview').textContent = `${num('opname-box') * num('opname-per-box') + num('opname-pcs')} ${$('opname-unit-pcs').value}`;
}
function handleOpnameSubmit(e) {
    e.preventDefault();
    let p = state.products.find(x => x.id === $('opname-product-id').value);
    const isNew = !p;
    const data = { name: $('opname-name').value.trim(), unitBoxName: $('opname-unit-box').value.trim() || 'Box', unitPcsName: $('opname-unit-pcs').value.trim() || 'pcs', priceMarket: num('opname-price-market'), priceKios: num('opname-price-kios'), lowStockThreshold: num('opname-threshold'), capitalSource: $('opname-source').value.trim() || 'Modal Sendiri' };
    if (!data.name) return fail('Nama produk wajib diisi.');
    if (isNew) {
        const perBox = Math.floor(num('opname-per-box'));
        if (perBox < 1) return fail('Isi per box minimal 1.');
        p = { id: uid('PRD'), pcsPerBox: perBox, stockPcs: 0, hppPerPcs: 0, ...data };
        state.products.push(p);
    } else {
        const newStock = num('opname-box') * p.pcsPerBox + num('opname-pcs');
        const shownHpp = Math.round(p.hppPerPcs * 100) / 100;
        const newHpp = num('opname-hpp') === shownHpp ? p.hppPerPcs : num('opname-hpp');
        if (newStock !== p.stockPcs || newHpp !== p.hppPerPcs) {
            const reason = $('opname-reason').value.trim();
            if (!reason) return fail('Isi alasan opname karena stok atau HPP berubah.');
            const date = todayStr();
            state.adjustments.push({ id: uid('ADJ'), date, amount: newStock * newHpp - p.stockPcs * p.hppPerPcs });
            state.opnameLogs.unshift({ id: uid('OPN'), date, productName: p.name, oldStock: p.stockPcs, newStock, unitPcsName: p.unitPcsName, reason });
            p.stockPcs = newStock;
            p.hppPerPcs = newHpp;
        }
        Object.assign(p, data);
    }
    closeOpnameModal();
    commit('Data produk disimpan.');
}
function renderOpnameLogs() {
    const logs = state.opnameLogs;
    $('opname-log-count').textContent = `${logs.length} Catatan`;
    $('opname-log-body').innerHTML = logs.length ? logs.map(l => {
        const d = l.newStock - l.oldStock;
        return `<tr><td class="px-5 py-3 whitespace-nowrap">${l.date}</td><td class="px-5 py-3">${esc(l.productName)}</td>
        <td class="px-5 py-3 text-center">${l.oldStock}</td><td class="px-5 py-3 text-center font-semibold">${l.newStock}</td>
        <td class="px-5 py-3 text-center font-bold ${d < 0 ? 'text-rose-600' : 'text-emerald-600'}">${d > 0 ? '+' : ''}${d}</td><td class="px-5 py-3">${esc(l.reason)}</td></tr>`;
    }).join('') : empty(6, 'Belum ada riwayat opname.');
}

// ===== PENJUALAN =====
function populateProductSelects() {
    ['sale-product', 'restock-product', 'scheme-product'].forEach(id => {
        const el = $(id), current = el.value;
        el.innerHTML = state.products.map(p => `<option value="${p.id}">${esc(p.name)} (Sisa: ${p.stockPcs} ${esc(p.unitPcsName)})</option>`).join('');
        if (state.products.some(p => p.id === current)) el.value = current;
    });
}
function toggleDueDateField() {
    $('due-date-wrapper').classList.toggle('hidden', $('sale-status').value !== 'Tempo');
}
function saleCalc() {
    const p = state.products.find(x => x.id === $('sale-product').value);
    if (!p) return null;
    const unit = $('sale-unit').value, qty = num('sale-qty'), fee = num('sale-fee');
    const qtyPcs = unit === 'box' ? qty * p.pcsPerBox : qty;
    const price = $('sale-channel').value === 'Kios Offline' ? p.priceKios : p.priceMarket;
    const omzet = qtyPcs * price, hppTotal = qtyPcs * p.hppPerPcs;
    return { p, unit, qty, fee, qtyPcs, price, omzet, hppTotal, netProfit: omzet - hppTotal - fee };
}
function onChannelChange() {
    $('sale-fee').value = $('sale-channel').value === 'Kios Offline' ? 0 : 3500;
    updateSalePreview();
}
function updateSalePreview() {
    const c = saleCalc();
    if (!c) return;
    $('preview-price').textContent = formatRupiah(c.price);
    $('preview-omzet').textContent = formatRupiah(c.omzet);
    $('preview-cost').textContent = formatRupiah(c.hppTotal + c.fee);
    $('preview-profit').textContent = formatRupiah(c.netProfit);
}
function handleSaleSubmit(e) {
    e.preventDefault();
    const c = saleCalc();
    const channel = $('sale-channel').value, status = $('sale-status').value, dueDate = $('sale-due-date').value;
    const customer = $('sale-customer').value.trim();
    if (!c || !Number.isInteger(c.qty) || c.qty < 1 || c.fee < 0) return fail('Jumlah atau biaya tidak valid.');
    if (c.price <= 0) return fail('Harga jual produk ini belum diisi.');
    if (status === 'Tempo' && (!customer || !dueDate)) return fail('Penjualan tempo wajib mengisi nama pembeli/kios dan jatuh tempo.');
    if (c.qtyPcs > c.p.stockPcs) return fail(`Stok tidak cukup! Sisa ${c.p.stockPcs} ${c.p.unitPcsName}.`);
    const id = uid('TRX'), date = todayStr();
    c.p.stockPcs -= c.qtyPcs;
    state.sales.unshift({ id, date, channel, productId: c.p.id, productName: c.p.name,
        unitLabel: c.unit === 'box' ? `${c.qty} ${c.p.unitBoxName} (${c.qtyPcs} ${c.p.unitPcsName})` : `${c.qty} ${c.p.unitPcsName}`,
        qtyPcs: c.qtyPcs, omzet: c.omzet, hppTotal: c.hppTotal, adminFee: c.fee, netProfit: c.netProfit,
        status, dueDate: status === 'Tempo' ? dueDate : '', customer: customer || channel, payments: [] });
    addCash(date, (status === 'Lunas' ? 'Penjualan ' : 'Biaya admin ') + `${channel} (${c.p.name})`, (status === 'Lunas' ? c.omzet : 0) - c.fee, id);
    $('sale-qty').value = 1;
    $('sale-customer').value = '';
    commit(`Transaksi tersimpan. Stok terpotong ${c.qtyPcs} ${c.p.unitPcsName}.`);
}
function renderSalesTable() {
    $('sales-total-badge').textContent = `${state.sales.length} Transaksi`;
    $('sales-table-body').innerHTML = state.sales.length ? state.sales.map(s => {
        const rem = receivableOf(s), lunas = rem === 0;
        return `<tr class="hover:bg-slate-50">
            <td class="px-4 py-3"><p class="font-semibold">${esc(s.channel)}</p><p class="text-[11px] text-slate-500">${s.date} • ${esc(s.customer)}</p></td>
            <td class="px-4 py-3"><p>${esc(s.productName)}</p><p class="text-[11px] text-slate-500">${esc(s.unitLabel)}</p></td>
            <td class="px-4 py-3 text-right">${formatRupiah(s.omzet)}</td>
            <td class="px-4 py-3 text-right font-semibold text-emerald-600">${formatRupiah(s.netProfit)}</td>
            <td class="px-4 py-3 text-center whitespace-nowrap">
                <span class="inline-flex px-2 py-0.5 rounded-full text-[11px] font-medium ${lunas ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'}">${lunas ? 'Lunas' : 'Sisa ' + formatRupiah(rem)}</span>
                <span class="block mt-1 space-x-2">${lunas ? '' : linkBtn(`openReceiveModal('${s.id}')`, 'Terima Bayar', 'emerald')} ${linkBtn(`showReceipt('${s.id}')`, 'Struk', 'indigo')} ${linkBtn(`cancelSale('${s.id}')`, 'Batalkan')}</span>
            </td></tr>`;
    }).join('') : empty(5, 'Belum ada transaksi.');
}
function cancelSale(id) {
    const first = state.sales.find(x => x.id === id);
    if (!first) return;
    const lines = notaLines(first);
    if (!confirm(lines.length > 1 ? `Batalkan seluruh nota (${lines.length} produk)?` : 'Batalkan transaksi ini?')) return;
    lines.forEach(s => {
        const p = state.products.find(x => x.id === s.productId);
        if (p) {
            p.hppPerPcs = (p.stockPcs * p.hppPerPcs + s.hppTotal) / (p.stockPcs + s.qtyPcs);
            p.stockPcs += s.qtyPcs;
        }
        state.cash = state.cash.filter(c => c.ref !== s.id);
        state.sales = state.sales.filter(x => x.id !== s.id);
    });
    commit('Transaksi dibatalkan.');
}
function openReceiveModal(id) {
    const s = state.sales.find(x => x.id === id);
    if (!s) return;
    const rem = sum(notaLines(s), receivableOf);
    $('receive-id').value = id;
    $('receive-title').textContent = `${s.customer} — ${s.notaId || s.productName}`;
    $('receive-remaining').textContent = formatRupiah(rem);
    $('receive-amount').value = rem;
    openModal('receiveModal');
}
function handleReceiveSubmit(e) {
    e.preventDefault();
    const s = state.sales.find(x => x.id === $('receive-id').value);
    const amount = num('receive-amount');
    if (!s || amount <= 0 || amount > sum(notaLines(s), receivableOf)) return fail('Nominal tidak valid.');
    let left = amount;
    notaLines(s).forEach(l => {
        const pay = Math.min(left, receivableOf(l));
        if (!pay) return;
        left -= pay;
        l.payments.push({ date: todayStr(), amount: pay });
        addCash(todayStr(), `Pelunasan piutang - ${l.customer}`, pay, l.id);
        if (receivableOf(l) === 0) l.status = 'Lunas';
    });
    closeModal('receiveModal');
    commit(`Pembayaran ${formatRupiah(amount)} diterima.`);
}

// ===== HUTANG =====
function getDaysUntil(dateStr) {
    if (!dateStr) return 999;
    return Math.round((new Date(dateStr + 'T00:00:00') - new Date(todayStr() + 'T00:00:00')) / 864e5);
}
function renderDebts() {
    $('debt-kpi-remaining').textContent = formatRupiah(sum(state.debts, debtRem));
    $('debt-kpi-paid').textContent = formatRupiah(sum(state.debts, d => d.paidAmount));
    $('debt-kpi-due-count').textContent = `${state.debts.filter(d => debtRem(d) > 0 && getDaysUntil(d.dueDate) <= 7).length} Tagihan`;
    $('debts-table-body').innerHTML = state.debts.length ? state.debts.map(d => {
        const rem = debtRem(d), days = getDaysUntil(d.dueDate);
        const status = rem === 0 ? 'Lunas' : (d.paidAmount > 0 ? 'Sebagian' : 'Belum Lunas');
        const badge = rem > 0 && days <= 7 ? `<span class="block text-[10px] font-bold ${days < 0 ? 'text-rose-600' : 'text-amber-600'}">${days < 0 ? `Lewat ${-days} hari` : `H-${days} jatuh tempo`}</span>` : '';
        return `<tr class="hover:bg-slate-50">
            <td class="px-5 py-4"><p class="font-semibold">${esc(d.creditor)}</p><p class="text-xs text-slate-500">${esc(d.desc)} • ${esc(d.category)}</p></td>
            <td class="px-5 py-4 whitespace-nowrap">${d.dueDate}${badge}</td>
            <td class="px-5 py-4 text-right">${formatRupiah(d.totalAmount)}</td>
            <td class="px-5 py-4 text-right text-emerald-600">${formatRupiah(d.paidAmount)}</td>
            <td class="px-5 py-4 text-right font-bold text-rose-600">${formatRupiah(rem)}</td>
            <td class="px-5 py-4 text-center text-xs">${status}</td>
            <td class="px-5 py-4 text-center whitespace-nowrap space-x-2">${rem > 0 ? linkBtn(`openPayDebtModal('${d.id}')`, 'Bayar / Cicil', 'emerald') : ''} ${linkBtn(`deleteDebt('${d.id}')`, 'Hapus')}</td></tr>`;
    }).join('') : empty(7, 'Belum ada hutang usaha.');
}
function openAddDebtModal() {
    $('debt-date').value = todayStr();
    $('debt-due-date').value = todayStr();
    openModal('addDebtModal');
}
function closeAddDebtModal() { closeModal('addDebtModal'); }
function handleAddDebtSubmit(e) {
    e.preventDefault();
    const category = $('debt-category').value, total = num('debt-total'), date = $('debt-date').value;
    if (total <= 0) return fail('Total hutang tidak valid.');
    const origin = category === 'Pinjaman Modal' ? 'pinjaman' : category === 'Hutang Operasional' ? 'biaya' : 'awal';
    const id = uid('HTG'), creditor = $('debt-creditor').value.trim(), desc = $('debt-desc').value.trim();
    state.debts.unshift({ id, creditor, desc, category, totalAmount: total, paidAmount: 0, date, dueDate: $('debt-due-date').value, origin });
    if (origin === 'pinjaman') addCash(date, `Pinjaman diterima - ${creditor}`, total, id);
    if (origin === 'biaya') state.expenses.unshift({ id: uid('EXP'), date, desc: `${desc} (belum dibayar)`, amount: total, ref: id });
    // Hutang lama: barang/uangnya sudah diterima sebelumnya, jadi mengurangi modal awal
    if (origin === 'awal') state.capital.push({ id: uid('MDL'), type: 'sendiri', amount: -total, ref: id });
    closeAddDebtModal();
    e.target.reset();
    commit('Hutang dicatat.');
}
function openPayDebtModal(id) {
    const d = state.debts.find(x => x.id === id);
    if (!d) return;
    $('pay-debt-id').value = id;
    $('pay-debt-title').textContent = `${d.creditor} — ${d.desc}`;
    $('pay-debt-remaining').textContent = formatRupiah(debtRem(d));
    $('pay-debt-amount').value = debtRem(d);
    openModal('payDebtModal');
}
function closePayDebtModal() { closeModal('payDebtModal'); }
function fillFullDebtPayment() {
    const d = state.debts.find(x => x.id === $('pay-debt-id').value);
    if (d) $('pay-debt-amount').value = debtRem(d);
}
function handlePayDebtSubmit(e) {
    e.preventDefault();
    const d = state.debts.find(x => x.id === $('pay-debt-id').value);
    const amount = num('pay-debt-amount');
    if (!d || amount <= 0 || amount > debtRem(d)) return fail('Nominal pembayaran tidak valid.');
    d.paidAmount += amount;
    // Pembayaran pokok hutang hanya mengurangi kas, bukan biaya
    addCash(todayStr(), `Bayar hutang - ${d.creditor}`, -amount, d.id);
    closePayDebtModal();
    commit(`Pembayaran ${formatRupiah(amount)} dicatat.`);
}
function deleteDebt(id) {
    const d = state.debts.find(x => x.id === id);
    if (!d) return;
    if (d.origin === 'beli') return fail('Hutang dari pembelian: batalkan lewat Riwayat Pembelian di menu Gudang.');
    if (d.paidAmount > 0) return fail('Hutang yang sudah dibayar/dicicil tidak bisa dihapus.');
    if (!confirm('Hapus hutang ini?')) return;
    ['cash', 'expenses', 'capital'].forEach(k => state[k] = state[k].filter(v => v.ref !== id));
    state.debts = state.debts.filter(x => x.id !== id);
    commit('Hutang dihapus.');
}

// ===== KEUANGAN & INVESTOR =====
function renderFinance() {
    const filter = $('filter-channel').value, t = computeTotals(state);
    const sales = filter === 'ALL' ? state.sales : state.sales.filter(s => s.channel === filter);
    const omzet = sum(sales, s => s.omzet), hpp = sum(sales, s => s.hppTotal);
    const biaya = sum(sales, s => s.adminFee) + (filter === 'ALL' ? t.ops : 0);
    const adj = filter === 'ALL' ? t.adj : 0;
    $('fin-omzet').textContent = formatRupiah(omzet);
    $('fin-hpp').textContent = formatRupiah(hpp);
    $('fin-biaya').textContent = formatRupiah(biaya);
    $('fin-laba').textContent = formatRupiah(omzet - hpp - biaya + adj);
    $('fin-note').textContent = filter === 'ALL'
        ? (adj ? `Termasuk selisih opname ${formatRupiah(adj)}.` : '')
        : 'Per channel: belum dikurangi biaya operasional bersama.';
    $('fin-kas').textContent = formatRupiah(t.kas);

    const sc = state.investorScheme, v = computeInvestor(state);
    const basisLabel = sc.calcMode === 'gross' ? 'Laba Kotor' : 'Laba Bersih';
    $('inv-scheme-badge').textContent = `Skema ${sc.investorPct} : ${100 - sc.investorPct} ${basisLabel}`;
    $('inv-batch-title').textContent = `Batch Investor ${sc.investorName}`;
    $('inv-product').textContent = `Produk: ${v.product ? v.product.name : '-'} • mulai ${sc.startDate}`;
    $('inv-modal-label').textContent = `Modal Awal (${sc.batchBox} ${v.product ? v.product.unitBoxName : 'Box'})`;
    $('inv-modal').textContent = formatRupiah(v.modal);
    $('inv-terjual').textContent = `${v.sold} pcs`;
    $('inv-sisa').textContent = `${v.sisa} pcs`;
    $('inv-omzet').textContent = formatRupiah(v.omzet);
    $('inv-hpp').textContent = formatRupiah(v.hpp);
    $('inv-admin').textContent = formatRupiah(sc.calcMode === 'gross' ? 0 : v.admin);
    $('inv-ops').textContent = formatRupiah(sc.calcMode === 'gross' ? 0 : v.ops);
    $('inv-profit-basis-label').textContent = `${basisLabel} Batch`;
    $('inv-laba-total').textContent = formatRupiah(v.basis);
    $('inv-share-label').textContent = `Hak Bagi Hasil ${sc.investorName} (${sc.investorPct}%)`;
    $('inv-bagi-hasil').textContent = formatRupiah(v.hak);

    $('expense-list').innerHTML = state.expenses.length ? state.expenses.map(x => `
        <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-50">
            <div><p class="text-xs font-semibold">${esc(x.desc)}</p><p class="text-[11px] text-slate-500">${x.date}</p></div>
            <div class="text-right"><p class="text-xs font-bold text-rose-600">${formatRupiah(x.amount)}</p>${x.ref ? '' : linkBtn(`deleteExpense('${x.id}')`, 'Hapus')}</div>
        </div>`).join('') : '<p class="text-xs text-slate-500">Belum ada pengeluaran.</p>';
}
function handleExpenseSubmit(e) {
    e.preventDefault();
    const desc = $('exp-desc').value.trim(), amount = num('exp-amount'), date = todayStr(), id = uid('EXP');
    if (!desc || amount <= 0) return fail('Isi keterangan dan nominal.');
    state.expenses.unshift({ id, date, desc, amount });
    addCash(date, 'Operasional - ' + desc, -amount, id);
    e.target.reset();
    commit('Pengeluaran dicatat.');
}
function deleteExpense(id) {
    if (!confirm('Hapus pengeluaran ini?')) return;
    state.expenses = state.expenses.filter(x => x.id !== id);
    state.cash = state.cash.filter(x => x.ref !== id);
    commit('Pengeluaran dihapus.');
}
function handleCapitalSubmit(e) {
    e.preventDefault();
    const type = $('capital-type').value, amount = num('capital-amount'), date = todayStr(), id = uid('MDL');
    if (amount <= 0) return fail('Isi nominal setoran.');
    state.capital.push({ id, type, amount });
    addCash(date, `Setoran modal ${type}`, amount, id);
    e.target.reset();
    commit('Setoran modal dicatat.');
}

function openSchemeModal() {
    const sc = state.investorScheme;
    populateProductSelects();
    $('scheme-investor-name').value = sc.investorName;
    syncSchemeInputs(sc.investorPct);
    $('scheme-mode').value = sc.calcMode;
    $('scheme-product').value = sc.productId;
    $('scheme-batch').value = sc.batchBox;
    $('scheme-hpp').value = sc.batchHpp;
    $('scheme-start').value = sc.startDate;
    $('scheme-ops').value = sc.opsMethod;
    openModal('schemeModal');
}
function closeSchemeModal() { closeModal('schemeModal'); }
function syncSchemeInputs(val) {
    const v = Math.max(0, Math.min(100, Number(val) || 0));
    $('scheme-investor-slider').value = v;
    $('scheme-investor-pct').value = v;
    $('scheme-manager-preview').textContent = `Pengelola: ${100 - v}%`;
}
function handleSchemeSubmit(e) {
    e.preventDefault();
    state.investorScheme = {
        investorName: $('scheme-investor-name').value.trim() || 'Investor',
        investorPct: Math.max(0, Math.min(100, num('scheme-investor-pct'))),
        calcMode: $('scheme-mode').value, productId: $('scheme-product').value,
        batchBox: Math.max(0, Math.floor(num('scheme-batch'))), batchHpp: Math.max(0, num('scheme-hpp')),
        startDate: $('scheme-start').value || todayStr(), opsMethod: $('scheme-ops').value
    };
    closeSchemeModal();
    commit('Skema bagi hasil diperbarui.');
}

// ===== RESET & BACKUP =====
function openResetModal() { openModal('resetModal'); }
function closeResetModal() { closeModal('resetModal'); }
function confirmResetData(kind) {
    state = kind === 'empty' ? emptyState() : demoState();
    closeResetModal();
    commit(kind === 'empty' ? 'Data dikosongkan. Siap diisi data asli.' : 'Data demo dipulihkan.');
}
function downloadBackup() {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([JSON.stringify(state)], { type: 'application/json' }));
    a.download = `Backup_Quality_Hub_${todayStr()}.json`;
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
}
function restoreBackup(input) {
    const file = input.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
        try {
            const data = JSON.parse(reader.result, (k, v) => typeof v === 'string' ? v.replace(/[<>"'`\\]/g, '') : v);
            const lists = ['products', 'sales', 'purchases', 'expenses', 'debts', 'cash', 'capital', 'adjustments', 'opnameLogs'];
            if (!lists.every(k => Array.isArray(data[k])) || !data.investorScheme) throw new Error('format');
            if (!confirm('Ganti semua data saat ini dengan isi backup?')) return;
            state = data;
            commit('Backup dipulihkan.');
        } catch (e) { fail('File backup tidak valid.'); }
        finally { input.value = ''; }
    };
    reader.readAsText(file);
}

// ===== EXPORT EXCEL =====
function exportFinanceToExcel() {
    if (typeof XLSX === 'undefined') return fail('Library Excel belum termuat. Pastikan internet aktif.');
    const wb = XLSX.utils.book_new(), date = todayStr(), t = computeTotals(state);
    const head = title => [['QUALITY HUB ERP MINI - PT MECCA AMANAH SENTOSA'], [title], [`Tanggal Cetak: ${date}`], []];
    const add = (name, rows, widths) => {
        const ws = XLSX.utils.aoa_to_sheet(rows);
        ws['!cols'] = widths.map(wch => ({ wch }));
        XLSX.utils.book_append_sheet(wb, ws, name);
    };
    add('Laba Rugi', [...head('LAPORAN LABA RUGI'), ['KOMPONEN', 'NOMINAL (Rp)'],
        ...CHANNELS.map(c => [`Pendapatan - ${c}`, sum(state.sales.filter(s => s.channel === c), s => s.omzet)]),
        ['TOTAL PENDAPATAN', t.omzet], ['Harga Pokok Penjualan', -t.hpp], ['LABA KOTOR', t.omzet - t.hpp],
        ['Biaya Admin Marketplace & Packing', -t.admin], ['Beban Operasional', -t.ops], ['Selisih Opname Stok', t.adj], ['LABA BERSIH', t.laba]], [42, 20]);

    let saldo = 0;
    add('Arus Kas', [...head('LAPORAN ARUS KAS'), ['TANGGAL', 'KETERANGAN', 'KAS MASUK (Rp)', 'KAS KELUAR (Rp)', 'SALDO (Rp)'],
        ...state.cash.slice().sort((a, b) => a.date.localeCompare(b.date)).map(c => [c.date, c.desc, Math.max(0, c.amount), Math.max(0, -c.amount), saldo += c.amount])], [14, 52, 18, 18, 18]);

    add('Neraca', [...head('NERACA'), ['ASET', 'NOMINAL (Rp)', '', 'KEWAJIBAN & EKUITAS', 'NOMINAL (Rp)'],
        ['Kas & Bank', t.kas, '', 'Hutang Usaha', t.hutang], ['Piutang Kios', t.piutang, '', 'Modal Investor', t.modalInvestor],
        ['Persediaan Barang', t.persediaan, '', 'Modal Sendiri', t.modalSendiri], ['', '', '', 'Laba Ditahan', t.laba], [],
        ['TOTAL ASET', t.totalAset, '', 'TOTAL PASIVA', t.totalPasiva]], [28, 18, 4, 28, 18]);

    const sc = state.investorScheme, v = computeInvestor(state);
    add('Bagi Hasil Investor', [...head(`BAGI HASIL - BATCH INVESTOR ${sc.investorName.toUpperCase()}`),
        ['Produk', v.product ? v.product.name : '-'], ['Tanggal Mulai Batch', sc.startDate],
        ['Dasar Perhitungan', sc.calcMode === 'gross' ? 'Laba Kotor' : 'Laba Bersih (dikurangi admin & operasional)'],
        ['Alokasi Operasional', { omzet: 'Proporsional omzet', qty: 'Proporsional jumlah pcs', all: 'Seluruhnya ke batch' }[sc.opsMethod]],
        ['Modal Batch', v.modal], ['Terjual (pcs)', v.sold], ['Sisa Batch (pcs)', v.sisa], ['Omzet', v.omzet], ['HPP', v.hpp],
        ['Biaya Admin', sc.calcMode === 'gross' ? 0 : v.admin], ['Biaya Operasional', sc.calcMode === 'gross' ? 0 : v.ops], ['Laba Dasar', v.basis],
        [`Hak ${sc.investorName} (${sc.investorPct}%)`, v.hak], [`Hak Pengelola (${100 - sc.investorPct}%)`, v.pengelola]], [36, 40]);

    add('Hutang Usaha', [...head('DAFTAR HUTANG USAHA'), ['KREDITOR', 'KETERANGAN', 'KATEGORI', 'TGL', 'JATUH TEMPO', 'TOTAL', 'DIBAYAR', 'SISA'],
        ...state.debts.map(d => [d.creditor, d.desc, d.category, d.date, d.dueDate, d.totalAmount, d.paidAmount, debtRem(d)])], [26, 40, 26, 12, 14, 16, 16, 16]);

    add('Piutang', [...head('DAFTAR PIUTANG'), ['KIOS / PEMBELI', 'TGL', 'JATUH TEMPO', 'TOTAL', 'DIBAYAR', 'SISA'],
        ...state.sales.filter(s => receivableOf(s) > 0).map(s => [s.customer, s.date, s.dueDate, s.omzet, paidOf(s), receivableOf(s)])], [28, 12, 14, 16, 16, 16]);

    XLSX.writeFile(wb, `Laporan_Keuangan_Quality_Hub_${date}.xlsx`);
    showToast('Laporan Excel diunduh (6 sheet).');
}

// ===== KASIR =====
let cart = [];
const notaLines = s => s.notaId ? state.sales.filter(x => x.notaId === s.notaId) : [s];
const posProduct = id => state.products.find(p => p.id === id);
const posPrice = p => $('pos-price').value === 'kios' ? p.priceKios : p.priceMarket;
const posPcs = i => i.unit === 'box' ? i.qty * posProduct(i.id).pcsPerBox : i.qty;

function posTotals() {
    const subtotal = sum(cart, i => posPcs(i) * posPrice(posProduct(i.id)));
    const diskon = Math.min(subtotal, Math.max(0, Math.round(num('pos-discount'))));
    return { subtotal, diskon, total: subtotal - diskon };
}
function renderPos() {
    cart = cart.filter(i => posProduct(i.id));
    const q = $('pos-search').value.trim().toLowerCase();
    $('pos-products').innerHTML = state.products.filter(p => p.name.toLowerCase().includes(q)).map(p => `
        <button type="button" onclick="addToCart('${p.id}')" ${p.stockPcs < 1 ? 'disabled' : ''} class="text-left bg-white border border-slate-200 rounded-2xl p-3 hover:border-emerald-500 disabled:opacity-40">
            <p class="text-sm font-semibold text-slate-900">${esc(p.name)}</p>
            <p class="text-sm font-bold text-emerald-600 mt-1">${formatRupiah(posPrice(p))}</p>
            <p class="text-[11px] text-slate-500">Stok ${p.stockPcs} ${esc(p.unitPcsName)}</p>
        </button>`).join('') || '<p class="text-sm text-slate-500">Produk tidak ditemukan.</p>';
    $('pos-cart').innerHTML = cart.length ? cart.map((i, n) => {
        const p = posProduct(i.id);
        return `<div class="border-b border-slate-100 pb-2">
            <div class="flex justify-between gap-2"><p class="text-sm font-semibold">${esc(p.name)}</p>${linkBtn(`removeFromCart(${n})`, 'Hapus')}</div>
            <div class="flex items-center gap-2 mt-1">
                <input type="number" min="1" value="${i.qty}" onchange="setCart(${n}, 'qty', this.value)" aria-label="Jumlah" class="w-20 px-2 py-1.5 rounded-lg border border-slate-300 text-sm">
                <select onchange="setCart(${n}, 'unit', this.value)" aria-label="Satuan" class="px-2 py-1.5 rounded-lg border border-slate-300 text-sm">
                    <option value="pcs" ${i.unit === 'pcs' ? 'selected' : ''}>${esc(p.unitPcsName)}</option><option value="box" ${i.unit === 'box' ? 'selected' : ''}>${esc(p.unitBoxName)}</option></select>
                <span class="ml-auto text-sm font-bold">${formatRupiah(posPcs(i) * posPrice(p))}</span>
            </div></div>`;
    }).join('') : '<p class="text-sm text-slate-400 text-center py-4">Ketuk produk untuk menambah ke keranjang.</p>';
    updatePos();
}
function updatePos() {
    const t = posTotals(), method = $('pos-method').value;
    $('pos-subtotal').textContent = formatRupiah(t.subtotal);
    $('pos-total').textContent = formatRupiah(t.total);
    $('pos-cash-wrapper').classList.toggle('hidden', method !== 'Tunai');
    $('pos-due-wrapper').classList.toggle('hidden', method !== 'Tempo');
    const diff = num('pos-paid') - t.total;
    $('pos-change').textContent = $('pos-paid').value === '' ? '-' : (diff >= 0 ? 'Kembalian ' : 'Kurang ') + formatRupiah(Math.abs(diff));
}
function addToCart(id) {
    const found = cart.find(i => i.id === id && i.unit === 'pcs');
    if (found) found.qty++; else cart.push({ id, unit: 'pcs', qty: 1 });
    renderPos();
}
function setCart(n, key, value) {
    cart[n][key] = key === 'qty' ? Math.max(1, Math.floor(Number(value)) || 1) : value;
    renderPos();
}
function removeFromCart(n) { cart.splice(n, 1); renderPos(); }

function checkout() {
    if (!cart.length) return fail('Keranjang masih kosong.');
    const method = $('pos-method').value, t = posTotals(), date = todayStr();
    const customer = $('pos-customer').value.trim(), dueDate = $('pos-due').value;
    for (const p of state.products) {
        const need = sum(cart.filter(i => i.id === p.id), posPcs);
        if (need > p.stockPcs) return fail(`Stok ${p.name} tidak cukup. Sisa ${p.stockPcs} ${p.unitPcsName}.`);
    }
    if (cart.some(i => posPrice(posProduct(i.id)) <= 0)) return fail('Ada produk yang harganya belum diisi.');
    if (method === 'Tempo' && (!customer || !dueDate)) return fail('Tempo wajib mengisi nama pembeli dan jatuh tempo.');
    if (method === 'Tunai' && num('pos-paid') < t.total) return fail('Uang diterima masih kurang.');
    const notaId = uid('NOTA'), status = method === 'Tempo' ? 'Tempo' : 'Lunas';
    let discLeft = t.diskon;
    const lines = cart.map((i, n) => {
        const p = posProduct(i.id), qtyPcs = posPcs(i), price = posPrice(p), gross = qtyPcs * price;
        // Diskon dibagi sebanding nilai barang
        const disc = n === cart.length - 1 ? discLeft : Math.min(discLeft, Math.round(t.diskon * gross / t.subtotal));
        discLeft -= disc;
        const hppTotal = qtyPcs * p.hppPerPcs, omzet = gross - disc;
        return { id: uid('TRX') + n, notaId, date, channel: 'Kios Offline', productId: p.id, productName: p.name,
            unitLabel: `${i.qty} ${i.unit === 'box' ? p.unitBoxName : p.unitPcsName}`, qtyPcs, price, gross, omzet, hppTotal, adminFee: 0,
            netProfit: omzet - hppTotal, status, method, dueDate: status === 'Tempo' ? dueDate : '', customer: customer || 'Umum', payments: [],
            paid: method === 'Tunai' ? num('pos-paid') : 0 };
    });
    lines.forEach(l => {
        posProduct(l.productId).stockPcs -= l.qtyPcs;
        if (status === 'Lunas') addCash(date, `Kasir ${method} ${notaId} (${l.productName})`, l.omzet, l.id);
    });
    state.sales.unshift(...lines);
    cart = [];
    ['pos-discount', 'pos-paid', 'pos-customer', 'pos-due'].forEach(id => $(id).value = '');
    commit('Transaksi kasir tersimpan.');
    showReceipt(lines[0].id);
}
function showReceipt(saleId) {
    const first = state.sales.find(s => s.id === saleId);
    if (!first) return;
    const lines = notaLines(first);
    const total = sum(lines, l => l.omzet), gross = sum(lines, l => l.gross ?? l.omzet), rem = sum(lines, receivableOf);
    const row = (a, b, cls = '') => `<div class="r ${cls}"><span>${a}</span><span>${b}</span></div>`;
    $('receipt').innerHTML = `
        <div class="c b">PT Mecca Amanah Sentosa</div>
        <div class="c">${esc(first.notaId || first.id)}<br>${first.date} • ${esc(first.customer)}</div><hr>
        ${lines.map(l => `<div>${esc(l.productName)}</div>${row(esc(l.unitLabel), formatRupiah(l.gross ?? l.omzet))}`).join('')}<hr>
        ${gross > total ? row('Diskon', '-' + formatRupiah(gross - total)) : ''}
        ${row('TOTAL', formatRupiah(total), 'b')}
        ${first.method === 'Tunai' ? row('Tunai', formatRupiah(first.paid)) + row('Kembali', formatRupiah(first.paid - total)) : row('Bayar', esc(first.method || first.status))}
        ${rem > 0 ? row('Sisa tagihan', formatRupiah(rem), 'b') + row('Jatuh tempo', first.dueDate) : ''}
        <hr><div class="c">Terima kasih</div>`;
    openModal('receiptModal');
}

function printReceipt() {
    let area = $('print-area');
    if (!area) { area = document.createElement('div'); area.id = 'print-area'; document.body.appendChild(area); }
    area.innerHTML = `<div id="receipt">${$('receipt').innerHTML}</div>`;
    window.print();
}

window.onload = renderAll;
    </script>
</body>
</html>
