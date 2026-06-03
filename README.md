<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Zahra Kitchen - Aplikasi Masak Masakan</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #fdf8ed 0%, #fef5e6 100%);
            font-family: 'Poppins', system-ui, 'Segoe UI', sans-serif;
            padding: 20px 16px 40px;
            min-height: 100vh;
        }

        /* Container utama */
        .kitchen-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 32px;
        }
        .logo {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: white;
            padding: 12px 32px;
            border-radius: 100px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            margin-bottom: 16px;
        }
        .logo span {
            font-size: 3rem;
        }
        .logo h1 {
            font-size: 2rem;
            font-weight: 800;
            background: linear-gradient(135deg, #e67e22, #d35400);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }
        .tagline {
            color: #b45f2b;
            font-weight: 500;
            background: #fff1e0;
            display: inline-block;
            padding: 6px 20px;
            border-radius: 40px;
            font-size: 0.9rem;
        }

        /* Tab navigasi */
        .tab-nav {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 32px;
        }
        .tab-btn {
            background: white;
            border: none;
            padding: 12px 28px;
            border-radius: 60px;
            font-size: 1rem;
            font-weight: 600;
            color: #c76e2e;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .tab-btn.active {
            background: #e67e22;
            color: white;
            box-shadow: 0 8px 18px rgba(230,126,34,0.3);
        }
        .tab-btn:hover:not(.active) {
            background: #ffe2cc;
            transform: translateY(-2px);
        }

        /* Panel resep (grid) */
        .recipes-panel {
            display: none;
            animation: fadeIn 0.3s ease;
        }
        .recipes-panel.active-panel {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px);}
            to { opacity: 1; transform: translateY(0);}
        }

        .recipe-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 28px;
        }

        /* Kartu resep */
        .recipe-card {
            background: white;
            border-radius: 36px;
            overflow: hidden;
            box-shadow: 0 15px 35px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid rgba(230,126,34,0.15);
        }
        .recipe-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 25px 40px rgba(0,0,0,0.12);
        }
        .recipe-img {
            height: 180px;
            background-size: cover;
            background-position: center;
            position: relative;
            display: flex;
            align-items: flex-end;
            justify-content: flex-start;
            padding: 12px;
        }
        .recipe-category {
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(4px);
            color: white;
            padding: 4px 12px;
            border-radius: 40px;
            font-size: 0.7rem;
            font-weight: 500;
            letter-spacing: 1px;
        }
        .recipe-info {
            padding: 20px 18px 22px;
        }
        .recipe-title {
            font-size: 1.4rem;
            font-weight: 800;
            color: #3e2a1f;
            margin-bottom: 8px;
        }
        .recipe-desc {
            color: #7f6b58;
            font-size: 0.85rem;
            line-height: 1.4;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .badge-time {
            background: #fef0e4;
            padding: 4px 12px;
            border-radius: 50px;
            font-size: 0.7rem;
            font-weight: 600;
            color: #c25d1a;
        }
        .btn-masak {
            background: #f39c12;
            border: none;
            width: 100%;
            padding: 12px 0;
            border-radius: 50px;
            font-weight: bold;
            color: white;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: 0.2s;
            cursor: pointer;
            margin-top: 6px;
        }
        .btn-masak:hover {
            background: #e67e22;
            transform: scale(0.98);
        }

        /* Modal detail resep */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(5px);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .modal-content {
            background: white;
            max-width: 650px;
            width: 100%;
            max-height: 85vh;
            border-radius: 48px;
            overflow-y: auto;
            padding: 0;
            box-shadow: 0 30px 50px rgba(0,0,0,0.3);
            animation: slideUp 0.3s ease;
        }
        @keyframes slideUp {
            from { transform: translateY(40px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .modal-header {
            background: linear-gradient(135deg, #f39c12, #e67e22);
            padding: 24px 28px;
            color: white;
            position: relative;
        }
        .modal-header h2 {
            font-size: 1.8rem;
            margin-bottom: 6px;
        }
        .close-modal {
            position: absolute;
            right: 24px;
            top: 24px;
            background: rgba(255,255,255,0.2);
            border: none;
            font-size: 1.8rem;
            cursor: pointer;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            transition: 0.2s;
        }
        .close-modal:hover {
            background: rgba(0,0,0,0.2);
        }
        .modal-body {
            padding: 28px;
        }
        .ingredient-list, .steps-list {
            margin-bottom: 28px;
        }
        .modal-body h3 {
            font-size: 1.3rem;
            color: #d35400;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
            border-left: 5px solid #f39c12;
            padding-left: 12px;
        }
        .ingredient-list ul, .steps-list ol {
            padding-left: 24px;
            margin-top: 6px;
        }
        .ingredient-list li, .steps-list li {
            margin: 10px 0;
            line-height: 1.5;
            color: #2c3e2f;
        }
        .steps-list li {
            font-weight: 500;
        }
        .chef-note {
            background: #fff3e0;
            padding: 14px 18px;
            border-radius: 28px;
            margin-top: 20px;
            font-size: 0.9rem;
            color: #a55d2a;
        }

        /* Footer */
        .footer {
            text-align: center;
            margin-top: 50px;
            padding-top: 24px;
            border-top: 1px solid #f0dbca;
            color: #b87b4b;
            font-size: 0.8rem;
        }

        @media (max-width: 680px) {
            .recipe-grid {
                grid-template-columns: 1fr;
            }
            .tab-btn {
                padding: 8px 18px;
                font-size: 0.85rem;
            }
            .modal-header h2 {
                font-size: 1.4rem;
            }
        }
    </style>
</head>
<body>
<div class="kitchen-container">
    <div class="header">
        <div class="logo">
            <span>👩‍🍳</span>
            <h1>Zahra Kitchen</h1>
        </div>
        <div class="tagline">✨ Masak enak, hati senang — Koleksi resep spesial ✨</div>
    </div>

    <!-- Tab navigasi kategori masakan -->
    <div class="tab-nav">
        <button class="tab-btn active" data-tab="all">🍽️ Semua Resep</button>
        <button class="tab-btn" data-tab="indonesia">🌶️ Masakan Indonesia</button>
        <button class="tab-btn" data-tab="italy">🍝 Masakan Italia</button>
        <button class="tab-btn" data-tab="japanese">🍣 Masakan Jepang</button>
        <button class="tab-btn" data-tab="cepat">⏱️ Masakan Cepat</button>
    </div>

    <!-- Panel daftar resep (akan diisi javascript) -->
    <div id="recipesPanel" class="recipes-panel active-panel">
        <div class="recipe-grid" id="recipeGrid"></div>
    </div>

    <div class="footer">
        🧑‍🍳 Zahra Kitchen — Inspirasi memasak setiap hari | Selamat memasak!
    </div>
</div>

<!-- Modal Detail Resep -->
<div id="recipeModal" class="modal">
    <div class="modal-content">
        <div class="modal-header">
            <h2 id="modalTitle">Nama Resep</h2>
            <button class="close-modal" id="closeModalBtn">&times;</button>
        </div>
        <div class="modal-body">
            <div class="ingredient-list">
                <h3>🥕 Bahan-bahan</h3>
                <ul id="modalIngredients"></ul>
            </div>
            <div class="steps-list">
                <h3>👩‍🍳 Cara Memasak</h3>
                <ol id="modalSteps"></ol>
            </div>
            <div class="chef-note" id="modalNote">
                💡 Tips: Sajikan selagi hangat agar lebih nikmat.
            </div>
        </div>
    </div>
</div>

<script>
    // ---------- DATABASE RESEP MASAKAN (detail lengkap) ----------
    const recipes = [
        // Masakan Indonesia
        { id: 1, name: "Nasi Goreng Spesial", category: "indonesia", time: "25 menit", desc: "Nasi goreng dengan bumbu rempah dan topping telur", 
          ingredients: ["2 piring nasi putih", "3 siung bawang putih", "5 butir bawang merah", "2 sdm kecap manis", "1 sdm saus tiram", "1 butir telur", "1 batang daun bawang", "Garam & merica", "Minyak goreng"],
          steps: ["Haluskan bawang putih dan bawang merah.", "Panaskan minyak, tumis bumbu halus hingga harum.", "Masukkan nasi, aduk rata.", "Tambahkan kecap manis, saus tiram, garam, merica.", "Aduk hingga bumbu merata dan nasi agak kering.", "Buat telur ceplok di sisi wajan atau campur orak-arik.", "Sajikan dengan taburan daun bawang dan kerupuk."],
          note: "Tips: Gunakan nasi semalam agar tekstur lebih bagus.", imageEmoji: "🍚" },
        { id: 2, name: "Soto Ayam Lamongan", category: "indonesia", time: "50 menit", desc: "Soto bening dengan ayam suwir dan koya", 
          ingredients: ["500 gr ayam", "2 liter air", "3 batang serai", "5 lembar daun jeruk", "Bumbu halus (kunyit, jahe, bawang)", "1 bungkus soun", "Telur rebus", "Tauge", "Bawang goreng", "Koya (kerupuk udang + bawang putih)"],
          steps: ["Rebus ayam dengan air hingga mendidih.", "Tumis bumbu halus, serai, daun jeruk hingga wangi, masukkan ke rebusan ayam.", "Masak hingga ayam empuk, angkat ayam suwir-suwir.", "Saring kuah soto.", "Siapkan mangkuk berisi soun, tauge, ayam suwir, telur.", "Siram kuah panas, taburi bawang goreng dan koya."],
          note: "Koya bikin soto makin gurih! Uleg kerupuk udang + bawang putih goreng." , imageEmoji: "🍲" },
        { id: 3, name: "Rendang Sapi", category: "indonesia", time: "3 jam", desc: "Rendang daging sapi khas Padang, empuk dan berbumbu", 
          ingredients: ["1 kg daging sapi", "5 butir kelapa (santan kental)", "10 siung bawang merah", "6 siung bawang putih", "5 cm jahe", "8 cm lengkuas", "5 lembar daun jeruk", "3 batang serai", "Garam & gula merah"],
          steps: ["Potong daging menjadi ukuran sedang.", "Haluskan bawang merah, bawang putih, jahe, cabai.", "Tumis bumbu halus bersama serai, lengkuas, daun jeruk.", "Masukkan daging, aduk sampai berubah warna.", "Tuang santan sedikit demi sedikit sambil diaduk.", "Masak dengan api kecil sambil terus diaduk hingga santan menyusut dan daging empuk."],
          note: "Semakin lama memasak rendang, semakin gelap dan kering, rasanya luar biasa." , imageEmoji: "🥩" },
        
        // Masakan Italia
        { id: 4, name: "Spaghetti Carbonara", category: "italy", time: "20 menit", desc: "Pasta creamy dengan keju dan telur tanpa susu", 
          ingredients: ["200 gr spaghetti", "100 gr pancetta/bacon", "3 butir telur", "50 gr keju parmesan", "2 siung bawang putih", "Lada hitam", "Garam"],
          steps: ["Rebus spaghetti dengan air asin hingga al dente.", "Goreng pancetta hingga renyah, masukkan bawang putih cincang.", "Campur telur dan parmesan di mangkuk, kocok.", "Tiriskan spaghetti, campur dengan pancetta, matikan api.", "Tuang campuran telur keju, aduk cepat hingga creamy (jangan sampai telur matang bergumpal).", "Beri lada hitam banyak, sajikan."],
          note: "Gunakan api mati saat mencampur telur agar menjadi creamy sempurna." , imageEmoji: "🍝" },
        { id: 5, name: "Pizza Margherita", category: "italy", time: "1 jam 30 menit", desc: "Pizza klasik dengan tomat, mozzarella, dan basil", 
          ingredients: ["250 gr tepung terigu", "150 ml air hangat", "7 gr ragi instan", "2 sdm minyak zaitun", "Saus tomat", "Mozzarella", "Daun basil segar", "Garam"],
          steps: ["Campur ragi dan air hangat, diamkan 10 menit.", "Campur tepung dan garam, tuang ragi + minyak, uleni hingga kalis.", "Diamkan 1 jam hingga mengembang.", "Tipiskan adonan, oles saus tomat, tabur mozzarella.", "Panggang di oven 220°C selama 12-15 menit.", "Hias dengan daun basil segar."],
          note: "Gunakan batu pizza agar bawah renyah." , imageEmoji: "🍕" },
          
        // Masakan Jepang
        { id: 6, name: "Sushi Roll (Maki)", category: "japanese", time: "40 menit", desc: "Nasi sushi dengan isian salmon dan alpukat", 
          ingredients: ["Nasi sushi", "Lembaran nori", "Salmon segar", "Alpukat", "Timun", "Cuka beras", "Gula & garam", "Kecap asin"],
          steps: ["Campur nasi hangat dengan cuka, gula, garam.", "Letakkan nori di atas bamboo mat.", "Ratakan nasi di atas nori, beri isian salmon, alpukat, timun.", "Gulung dengan rapat menggunakan mat.", "Potong dengan pisau tajam, sajikan dengan kecap asin dan wasabi."],
          note: "Pisau harus basah agar nasi tidak lengket saat memotong." , imageEmoji: "🍣" },
        { id: 7, name: "Ramen Ayam Shoyu", category: "japanese", time: "1 jam 15 menit", desc: "Mie kuah kaldu ayam dengan rasa shoyu", 
          ingredients: ["Mie ramen", "Kaldu ayam", "Kecap asin (shoyu)", "Ayam panggang (chashu)", "Telur rebus setengah matang", "Nori", "Daun bawang", "Jamu"],
          steps: ["Rebus mie hingga matang, tiriskan.", "Panaskan kaldu ayam, tambahkan shoyu.", "Tata mie di mangkuk, siram kuah.", "Beri topping ayam chashu, telur, nori, daun bawang.", "Sajikan panas."],
          note: "Chashu bisa dibuat dari paha ayam yang direbus dengan kecap dan mirin." , imageEmoji: "🍜" },
          
        // Masakan Cepat Saji
        { id: 8, name: "Mie Goreng Instan Spesial", category: "cepat", time: "10 menit", desc: "Mie instan dengan tambahan sayur dan telur", 
          ingredients: ["2 bungkus mie instan", "1 butir telur", "Sawi hijau", "Bakso sapi", "Bawang goreng", "Cabai (opsional)"],
          steps: ["Rebus mie setengah matang, tiriskan.", "Tumis bawang putih, masukkan bakso dan sawi.", "Masukkan mie, tambahkan bumbu mie instan, aduk rata.", "Buat telur ceplok di pinggir wajan.", "Sajikan dengan taburan bawang goreng."],
          note: "Tambahkan kecap manis dan saus sambal biar makin mantap.", imageEmoji: "🍜" },
        { id: 9, name: "Nasi Bakar Teri", category: "cepat", time: "20 menit", desc: "Nasi gurih dengan teri dan kemangi, dibungkus daun pisang", 
          ingredients: ["2 piring nasi", "Ikan teri goreng", "Daun kemangi", "Daun pisang", "Bumbu nasi gurih (bawang, kemiri, serai)", "Cabai rawit"],
          steps: ["Tumis bumbu halus, masukkan nasi, teri, kemangi, aduk.", "Ambil daun pisang, letakkan nasi, bungkus rapi.", "Panggang di teflon atau oven sampai daun harum.", "Sajikan dengan sambal."],
          note: "Bakar sebentar di atas kompor agar aroma daun pisang meresap.", imageEmoji: "🍙" },
        { id: 10, name: "Toastie Keju Telur", category: "cepat", time: "8 menit", desc: "Roti panggang isi keju dan telur", 
          ingredients: ["2 lembar roti tawar", "1 butir telur", "Keju cheddar", "Margarin", "Lada hitam"],
          steps: ["Panaskan teflon, oles margarin di roti.", "Letakkan satu roti di wajan, beri keju dan telur di atasnya.", "Tutup dengan roti lagi, panggang hingga kecoklatan.", "Balik, panggang sisi lain. Sajikan hangat."],
          note: "Gunakan api kecil agar telur matang sempurna.", imageEmoji: "🥪" }
    ];

    // Fungsi untuk merender kartu resep berdasarkan filter kategori (all, indonesia, italy, japanese, cepat)
    function renderRecipes(filter = "all") {
        const grid = document.getElementById('recipeGrid');
        if (!grid) return;
        
        let filteredRecipes = recipes;
        if (filter !== "all") {
            filteredRecipes = recipes.filter(recipe => recipe.category === filter);
        }
        
        if (filteredRecipes.length === 0) {
            grid.innerHTML = `<div style="grid-column:1/-1; text-align:center; padding:40px;">🍲 Tidak ada resep untuk kategori ini, coba yang lain!</div>`;
            return;
        }
        
        let html = '';
        filteredRecipes.forEach(recipe => {
            // membuat background placeholder style dengan emoji
            html += `
                <div class="recipe-card" data-id="${recipe.id}">
                    <div class="recipe-img" style="background: linear-gradient(120deg, #ffd7a5, #ffbf80);">
                        <div class="recipe-category">⏱️ ${recipe.time} • ${getCategoryIcon(recipe.category)}</div>
                        <div style="font-size: 4rem; margin-left: auto; margin-right: 12px; text-shadow: 2px 2px 4px rgba(0,0,0,0.2);">${recipe.imageEmoji}</div>
                    </div>
                    <div class="recipe-info">
                        <div class="recipe-title">${recipe.name}</div>
                        <div class="recipe-desc">
                            <span>${recipe.desc}</span>
                            <span class="badge-time">⏲️ ${recipe.time}</span>
                        </div>
                        <button class="btn-masak" data-id="${recipe.id}">👩‍🍳 Lihat & Masak</button>
                    </div>
                </div>
            `;
        });
        grid.innerHTML = html;
        
        // attach event ke setiap tombol "Lihat & Masak"
        document.querySelectorAll('.btn-masak').forEach(btn => {
            btn.addEventListener('click', (e) => {
                e.stopPropagation();
                const id = parseInt(btn.getAttribute('data-id'));
                const recipe = recipes.find(r => r.id === id);
                if (recipe) openModal(recipe);
            });
        });
        
        // juga event klik pada card
