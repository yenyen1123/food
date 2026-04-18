<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dora 兜雅樂 - 義式輕食訂餐系統</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        :root {
            --dora-orange: #e67e22;
            --dora-brown: #5d4037;
            --bg-cream: #fdfaf5;
        }
        body {
            background-color: var(--bg-cream);
            font-family: "PingFang TC", "Heiti TC", "Microsoft JhengHei", sans-serif;
            color: var(--dora-brown);
        }
        .category-tab.active {
            background-color: var(--dora-orange);
            color: white;
        }
        .item-card {
            transition: all 0.3s ease;
        }
        .item-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px -10px rgba(0,0,0,0.1);
        }
        .price-tag::before {
            content: 'NT$ ';
            font-size: 0.8rem;
            opacity: 0.7;
        }
    </style>
</head>
<body class="pb-32">

    <!-- Header -->
    <header class="bg-white border-b-2 border-orange-100 sticky top-0 z-50">
        <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <span class="text-3xl font-serif font-black italic text-orange-600">Dora</span>
                <div class="h-6 w-px bg-gray-300 mx-2"></div>
                <h1 class="text-xl font-bold tracking-tighter">兜雅樂 午餐 & 特別菜單</h1>
            </div>
            <div class="flex items-center gap-4">
                <span class="hidden md:inline text-sm text-gray-500 font-medium">✨ 義式料理均附：每日例湯、飲品</span>
                <div class="relative">
                    <button class="p-2 bg-orange-50 rounded-full text-orange-600">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7a4 4 0 118 0m-4 4v2m0-6V4m-2 5V4m-4 1h1m-1 4h1m-1 4h1m-9 3h3m12 0h3M2 17l.621-.621A2 2 0 014.035 16H20a2 2 0 011.414.586L22 17m-20 0v2a2 2 0 002 2h16a2 2 0 002-2v-2" />
                        </svg>
                    </button>
                    <span id="cart-badge" class="absolute -top-1 -right-1 bg-red-500 text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center hidden">0</span>
                </div>
            </div>
        </div>
    </header>

    <!-- Banner -->
    <div class="w-full h-48 bg-gray-200 relative overflow-hidden flex items-center justify-center">
        <div class="absolute inset-0 bg-cover bg-center opacity-40" style="background-image: url('https://images.unsplash.com/photo-1473093226795-af9932fe5856?auto=format&fit=crop&q=80&w=1000')"></div>
        <div class="relative z-10 text-center">
            <h2 class="text-4xl font-serif italic font-bold text-gray-800 mb-2">LUNCH & SPECIAL MENU</h2>
            <p class="text-orange-700 font-bold tracking-widest text-sm uppercase">Enjoy Our Delicious Italian Cuisine</p>
        </div>
    </div>

    <main class="max-w-5xl mx-auto px-4 py-8">
        
        <!-- Category Tabs -->
        <div class="flex overflow-x-auto gap-2 mb-10 pb-2 no-scrollbar">
            <button onclick="filterCategory('all')" class="category-tab active whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">全部菜單</button>
            <button onclick="filterCategory('PASTA')" class="category-tab whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">PASTA 義式料理</button>
            <button onclick="filterCategory('LIGHT')" class="category-tab whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">LIGHT MENU 輕食</button>
            <button onclick="filterCategory('SALAD')" class="category-tab whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">SALAD 沙拉</button>
            <button onclick="filterCategory('DESSERT')" class="category-tab whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">SUNDAE 冰品</button>
            <button onclick="filterCategory('BEER')" class="category-tab whitespace-nowrap px-6 py-2 rounded-full border border-orange-200 font-bold transition-all">BEER 啤酒</button>
        </div>

        <!-- Menu Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="menu-grid">
            <!-- Items injected by JS -->
        </div>

        <!-- Kids Meal Special -->
        <div class="mt-16 bg-white border-2 border-dashed border-orange-200 p-8 rounded-3xl flex flex-col md:flex-row items-center gap-8">
            <div class="w-full md:w-1/3 text-center">
                <span class="text-6xl">🚗</span>
                <h3 class="text-2xl font-black text-red-500 mt-4">車車特餐</h3>
                <p class="text-sm text-gray-500 mt-2">Party Meal for Kids</p>
            </div>
            <div class="flex-1">
                <h4 class="text-xl font-bold mb-2">主廚特製奶油海鮮麵</h4>
                <p class="text-sm text-gray-600 leading-relaxed mb-4">
                    可愛跑車造型餐盤，包含主餐、水果優格杯、玉米濃湯、柳橙汁、甜點。
                    <span class="block mt-1 font-bold text-orange-600">限 12 歲以下小朋友點購</span>
                </p>
                <div class="flex items-center justify-between">
                    <span class="text-2xl font-black text-orange-700">NT$ 260</span>
                    <button onclick="addToCart(99, '車車特餐-主廚特製奶油海鮮麵', 260)" class="bg-orange-600 text-white px-6 py-2 rounded-xl font-bold hover:bg-orange-700 transition-colors">加點一份</button>
                </div>
            </div>
        </div>
    </main>

    <!-- Floating Footer Cart -->
    <div id="cart-footer" class="fixed bottom-0 left-0 right-0 bg-white border-t-2 border-orange-50 shadow-2xl p-4 hidden transform transition-transform duration-300">
        <div class="max-w-5xl mx-auto flex items-center justify-between">
            <div>
                <p class="text-xs text-gray-400 font-medium">您的美味餐點</p>
                <p class="text-2xl font-black text-orange-600" id="cart-total">NT$ 0</p>
            </div>
            <button onclick="showCheckout()" class="bg-orange-600 text-white px-10 py-3 rounded-2xl font-bold shadow-lg shadow-orange-200 hover:scale-105 active:scale-95 transition-all">
                確認預訂
            </button>
        </div>
    </div>

    <!-- Modal -->
    <div id="modal" class="fixed inset-0 bg-black/50 backdrop-blur-sm hidden z-[100] flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-8 text-center shadow-2xl">
            <div class="text-6xl mb-4">🍝</div>
            <h3 class="text-2xl font-bold mb-2">訂單已準備就緒</h3>
            <p class="text-gray-500 mb-8">感謝點購兜雅樂美食，請於預定時間前往櫃檯取餐。</p>
            <button onclick="closeModal()" class="w-full bg-orange-600 text-white py-4 rounded-2xl font-bold">好的，沒問題</button>
        </div>
    </div>

    <script>
        const menuItems = [
            // PASTA
            { id: 1, category: 'PASTA', name: '焗烤蝦仁培根奶油通心麵', price: 310, note: '每日例湯、飲品', emoji: '🥘' },
            { id: 2, category: 'PASTA', name: '野菇鮮蔬義大利麵', price: 270, note: '每日例湯、飲品', emoji: '🍝' },
            { id: 3, category: 'PASTA', name: '鮮蝦蕃茄義大利麵', price: 370, note: '每日例湯、飲品', emoji: '🍤' },
            
            // LIGHT MENU
            { id: 4, category: 'LIGHT', name: '酥炸豬排', price: 180, note: '含麵包、薯條', emoji: '🥩' },
            { id: 5, category: 'LIGHT', name: '酥炸魚塊', price: 120, note: '塔塔醬、檸檬', emoji: '🐟' },
            { id: 6, category: 'LIGHT', name: '酥炸雞肉', price: 120, note: '輕食點心', emoji: '🍗' },
            { id: 7, category: 'LIGHT', name: '酥炸薯條', price: 120, note: '經典必點', emoji: '🍟' },
            { id: 8, category: 'LIGHT', name: '培根炒綠花椰', price: 120, note: '清爽解膩', emoji: '🥦' },

            // SALAD
            { id: 9, category: 'SALAD', name: '金黃酥炸雞肉沙拉', price: 290, note: '每日例湯、餐包', emoji: '🥗' },
            { id: 10, category: 'SALAD', name: '番茄水果優格沙拉', price: 250, note: '每日例湯、餐包', emoji: '🍇' },

            // DESSERT
            { id: 11, category: 'DESSERT', name: '藍莓優格水果聖代', price: 180, note: '酸甜滋味', emoji: '🍧' },
            { id: 12, category: 'DESSERT', name: '摩卡聖代', price: 120, note: '濃郁咖啡香', emoji: '🍨' },
            { id: 13, category: 'DESSERT', name: '單球冰淇淋', price: 90, note: '任選口味', emoji: '🍦' },

            // BEER
            { id: 14, category: 'BEER', name: '麒麟啤酒 (大)', price: 160, note: '633ml', emoji: '🍺' },
            { id: 15, category: 'BEER', name: '台灣啤酒 (中)', price: 120, note: '600ml', emoji: '🍻' }
        ];

        let cart = [];

        function init() {
            renderMenu('all');
        }

        function filterCategory(cat) {
            // Update tabs
            document.querySelectorAll('.category-tab').forEach(tab => {
                tab.classList.remove('active');
                if (tab.innerText.includes(cat) || (cat === 'all' && tab.innerText === '全部菜單')) {
                    tab.classList.add('active');
                }
            });
            renderMenu(cat);
        }

        function renderMenu(cat) {
            const grid = document.getElementById('menu-grid');
            const items = cat === 'all' ? menuItems : menuItems.filter(i => i.category === cat);
            
            grid.innerHTML = items.map(item => `
                <div class="bg-white rounded-3xl overflow-hidden item-card border border-orange-50 p-4">
                    <div class="h-40 bg-orange-50 rounded-2xl mb-4 flex items-center justify-center text-5xl">
                        ${item.emoji}
                    </div>
                    <div class="px-2">
                        <span class="text-[10px] font-bold text-orange-500 uppercase tracking-widest">${item.category}</span>
                        <h3 class="font-bold text-lg mb-1 h-14 leading-snug">${item.name}</h3>
                        <p class="text-xs text-gray-400 mb-4">${item.note}</p>
                        <div class="flex items-center justify-between mt-auto">
                            <span class="text-xl font-black text-orange-800 price-tag">${item.price}</span>
                            <button onclick="addToCart(${item.id}, '${item.name}', ${item.price})" 
                                class="w-10 h-10 bg-orange-600 text-white rounded-xl flex items-center justify-center hover:bg-orange-700 active:scale-90 transition-all">
                                ＋
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function addToCart(id, name, price) {
            cart.push({ id, name, price });
            updateCart();
        }

        function updateCart() {
            const footer = document.getElementById('cart-footer');
            const badge = document.getElementById('cart-badge');
            const totalEl = document.getElementById('cart-total');
            
            if (cart.length > 0) {
                footer.classList.remove('hidden');
                badge.classList.remove('hidden');
                badge.innerText = cart.length;
                
                const total = cart.reduce((sum, item) => sum + item.price, 0);
                totalEl.innerText = `NT$ ${total.toLocaleString()}`;
            } else {
                footer.classList.add('hidden');
                badge.classList.add('hidden');
            }
        }

        function showCheckout() {
            document.getElementById('modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('modal').classList.add('hidden');
            cart = [];
            updateCart();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        window.onload = init;
    </script>
</body>
</html>
