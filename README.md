# smaital-kautsarmm
Web penilaian kinerja
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Evaluasi Guru - SMA IT Al-Kautsar</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
</head>
<body class="bg-slate-50 font-sans text-slate-800">

    <!-- Header / Navbar -->
    <header class="bg-emerald-700 text-white shadow-lg">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <div class="bg-white p-2 rounded-full text-emerald-700 font-bold text-xl w-10 h-10 flex items-center justify-center">
                    AK
                </div>
                <div>
                    <h1 class="text-xl font-bold leading-tight">SMA IT AL-KAUTSAR</h1>
                    <p class="text-xs text-emerald-200">System Penilaian Kinerja Guru (PKG)</p>
                </div>
            </div>
            <span class="bg-emerald-800 text-emerald-100 text-xs px-3 py-1 rounded-full font-semibold">
                <i class="fas fa-user-shield mr-1"></i> Mode Kepala Sekolah
            </span>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto px-6 py-8 grid grid-cols-1 lg:grid-cols-3 gap-8">
        
        <!-- Form Input Penilaian (Kolom Kiri) -->
        <section class="lg:col-span-1 bg-white p-6 rounded-xl shadow-md border border-slate-100 h-fit">
            <h2 class="text-lg font-bold text-slate-800 mb-4 border-b pb-2 flex items-center">
                <i class="fas fa-edit text-emerald-600 mr-2"></i> Form Input Evaluasi
            </h2>

            <form id="evalForm" onsubmit="tambahEvaluasi(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Guru / Ustadz(ah)</label>
                    <input type="text" id="namaGuru" required placeholder="Contoh: Ust. Ahmad, S.Pd." 
                           class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Mata Pelajaran / Bidang</label>
                    <input type="text" id="mapel" required placeholder="Contoh: Matematika / PAI" 
                           class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                </div>

                <hr class="my-2 border-slate-200">
                <p class="text-xs font-bold text-emerald-700">Skor Indikator (Skala 1 - 100):</p>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-slate-600">Pedagogik</label>
                        <input type="number" id="pedagogik" min="0" max="100" required placeholder="0-100" 
                               class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600">Profesional</label>
                        <input type="number" id="profesional" min="0" max="100" required placeholder="0-100" 
                               class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600">Adab & Keislaman</label>
                        <input type="number" id="adab" min="0" max="100" required placeholder="0-100" 
                               class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600">Sosial & Keorganisasian</label>
                        <input type="number" id="sosial" min="0" max="100" required placeholder="0-100" 
                               class="w-full px-3 py-1.5 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Catatan / Rekomendasi Kepala Sekolah</label>
                    <textarea id="catatan" rows="2" placeholder="Masukkan evaluasi atau saran pengembangan..." 
                              class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm focus:ring-2 focus:ring-emerald-500 focus:outline-none"></textarea>
                </div>

                <button type="submit" 
                        class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-2 rounded-lg transition duration-200 shadow-md text-sm">
                    <i class="fas fa-save mr-1"></i> Simpan Penilaian
                </button>
            </form>
        </section>

        <!-- Rekapitulasi Data (Kolom Kanan) -->
        <section class="lg:col-span-2 bg-white p-6 rounded-xl shadow-md border border-slate-100">
            <div class="flex justify-between items-center mb-4 border-b pb-2">
                <h2 class="text-lg font-bold text-slate-800 flex items-center">
                    <i class="fas fa-list-check text-emerald-600 mr-2"></i> Rekapitulasi Hasil Evaluasi Guru
                </h2>
                <span id="totalGuru" class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full font-medium">
                    Total: 0 Guru
                </span>
            </div>

            <!-- Tabel Evaluasi -->
            <div class="overflow-x-auto">
                <table class="w-full text-left text-sm text-slate-600">
                    <thead class="bg-slate-50 text-slate-700 text-xs uppercase font-semibold border-b">
                        <tr>
                            <th class="py-3 px-3">Nama Guru</th>
                            <th class="py-3 px-3">Mapel</th>
                            <th class="py-3 px-3 text-center">Rata-Rata</th>
                            <th class="py-3 px-3 text-center">Predikat</th>
                            <th class="py-3 px-3">Catatan</th>
                        </tr>
                    </thead>
                    <tbody id="tabelBody" class="divide-y divide-slate-100">
                        <!-- Data akan muncul di sini secara dinamis -->
                    </tbody>
                </table>
            </div>

            <!-- Empty State -->
            <div id="emptyState" class="text-center py-12 text-slate-400">
                <i class="fas fa-clipboard-list text-4xl mb-2 text-slate-300"></i>
                <p class="text-sm">Belum ada data evaluasi yang dimasukkan.</p>
            </div>
        </section>

    </main>

    <!-- Script Logika Sistem -->
    <script>
        let dataEvaluasi = [];

        function tambahEvaluasi(e) {
            e.preventDefault();

            const nama = document.getElementById('namaGuru').value;
            const mapel = document.getElementById('mapel').value;
            const p = parseFloat(document.getElementById('pedagogik').value);
            const prof = parseFloat(document.getElementById('profesional').value);
            const adab = parseFloat(document.getElementById('adab').value);
            const s = parseFloat(document.getElementById('sosial').value);
            const catatan = document.getElementById('catatan').value || '-';

            // Hitung Rata-rata Skor
            const rataRata = ((p + prof + adab + s) / 4).toFixed(1);

            // Tentukan Predikat
            let predikat = '';
            let colorClass = '';

            if (rataRata >= 90) {
                predikat = 'Mumtaz (A)';
                colorClass = 'bg-emerald-100 text-emerald-800 border-emerald-300';
            } else if (rataRata >= 80) {
                predikat = 'Jayyid Jiddan (B)';
                colorClass = 'bg-blue-100 text-blue-800 border-blue-300';
            } else if (rataRata >= 70) {
                predikat = 'Jayyid (C)';
                colorClass = 'bg-yellow-100 text-yellow-800 border-yellow-300';
            } else {
                predikat = 'Perlu Pembinaan (D)';
                colorClass = 'bg-rose-100 text-rose-800 border-rose-300';
            }

            // Simpan Data
            dataEvaluasi.push({ nama, mapel, rataRata, predikat, colorClass, catatan });

            // Reset Form & Render Ulang
            document.getElementById('evalForm').reset();
            renderTabel();
        }

        function renderTabel() {
            const tbody = document.getElementById('tabelBody');
            const emptyState = document.getElementById('emptyState');
            const totalGuru = document.getElementById('totalGuru');

            tbody.innerHTML = '';
            totalGuru.textContent = `Total: ${dataEvaluasi.length} Guru`;

            if (dataEvaluasi.length === 0) {
                emptyState.classList.remove('hidden');
            } else {
                emptyState.classList.add('hidden');

                dataEvaluasi.forEach((item) => {
                    const tr = document.createElement('tr');
                    tr.className = 'hover:bg-slate-50 transition';

                    tr.innerHTML = `
                        <td class="py-3 px-3 font-semibold text-slate-800">${item.nama}</td>
                        <td class="py-3 px-3 text-slate-500">${item.mapel}</td>
                        <td class="py-3 px-3 text-center font-bold text-slate-700">${item.rataRata}</td>
                        <td class="py-3 px-3 text-center">
                            <span class="text-xs px-2.5 py-1 rounded-full border font-semibold ${item.colorClass}">
                                ${item.predikat}
                            </span>
                        </td>
                        <td class="py-3 px-3 text-xs text-slate-500 max-w-xs truncate" title="${item.catatan}">${item.catatan}</td>
                    `;
                    tbody.appendChild(tr);
                });
            }
        }
    </script>
</body>
</html>
