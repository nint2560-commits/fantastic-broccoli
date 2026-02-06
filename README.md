<!doctype html>
<html lang="th" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile Shop Pro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Kanit', sans-serif; -webkit-font-smoothing: antialiased; }
        .gradient-bg { background: linear-gradient(135deg, #1a1f35 0%, #2d1b69 50%, #0f172a 100%); }
        .glass-effect { background: rgba(255, 255, 255, 0.08); backdrop-filter: blur(20px); border: 1px solid rgba(255, 255, 255, 0.15); }
        .card-hover { transition: all 0.3s ease; }
        .card-hover:hover { transform: translateY(-8px); box-shadow: 0 20px 50px rgba(99, 102, 241, 0.3); }
        .btn-primary { background: linear-gradient(135deg, #6366f1 0%, #7c3aed 100%); transition: all 0.3s ease; box-shadow: 0 10px 30px rgba(99, 102, 241, 0.4); color: white; }
        .btn-primary:hover { transform: translateY(-2px); filter: brightness(1.1); }
        .input-modern { background: rgba(255, 255, 255, 0.08); border: 2px solid rgba(255, 255, 255, 0.15); color: white; }
        .input-modern:focus { border-color: #fbbf24; outline: none; }
        .menu-active { background: rgba(251, 191, 36, 0.2); border-left: 4px solid #fbbf24; }
        .animate-in { animation: slideIn 0.4s ease; }
        @keyframes slideIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .logo-container { width: 60px; height: 60px; border-radius: 12px; overflow: hidden; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #fbbf24 0%, #f97316 100%); }
    </style>
</head>
<body class="h-full bg-gray-900 text-white">

    <div id="auth-page" class="h-full gradient-bg flex items-center justify-center p-4">
        <div class="w-full max-w-md">
            <div class="glass-effect rounded-2xl p-8">
                <div class="text-center mb-8">
                    <h1 class="text-4xl font-bold mb-2">📱 Mobile Shop Pro</h1>
                    <p class="text-gray-400">ระบบจัดการร้านมือถือ</p>
                </div>
                <form id="login-form" class="space-y-4">
                    <div><label class="block text-sm mb-2">ชื่อผู้ใช้</label><input type="text" id="login-username" class="input-modern w-full px-4 py-3 rounded-lg" required></div>
                    <div><label class="block text-sm mb-2">รหัสผ่าน</label><input type="password" id="login-password" class="input-modern w-full px-4 py-3 rounded-lg" required></div>
                    <button type="submit" class="btn-primary w-full py-3 rounded-lg font-bold mt-4">🔓 เข้าสู่ระบบ</button>
                    <p class="text-center text-sm text-gray-400 mt-4">Username/Password อะไรก็ได้เพื่อทดสอบ</p>
                </form>
            </div>
        </div>
    </div>

    <div id="app-page" class="hidden flex h-full">
        <div id="sidebar" class="w-72 gradient-bg p-6 flex flex-col shadow-2xl h-full">
            <div class="flex items-center gap-3 mb-8">
                <div id="sidebar-logo" class="logo-container text-3xl">📱</div>
                <div>
                    <h1 id="sidebar-title" class="text-xl font-bold leading-tight">Mobile Shop</h1>
                    <p id="user-display" class="text-xs text-amber-400">👤 Admin</p>
                </div>
            </div>
            <nav class="flex-1 space-y-2">
                <button onclick="showPage('dashboard')" class="menu-btn w-full text-left px-4 py-3 rounded-lg hover:bg-white/10 flex items-center gap-3"><span>📊</span> <span id="menu-dashboard">แดชบอร์ด</span></button>
                <button onclick="showPage('repair')" class="menu-btn w-full text-left px-4 py-3 rounded-lg hover:bg-white/10 flex items-center gap-3"><span>🔧</span> <span id="menu-repair">รับซ่อม</span></button>
                <button onclick="showPage('sales')" class="menu-btn w-full text-left px-4 py-3 rounded-lg hover:bg-white/10 flex items-center gap-3"><span>🛒</span> <span id="menu-sales">ขายสินค้า</span></button>
                <button onclick="showPage('inventory')" class="menu-btn w-full text-left px-4 py-3 rounded-lg hover:bg-white/10 flex items-center gap-3"><span>📦</span> <span id="menu-inventory">สต็อกสินค้า</span></button>
                <button onclick="showPage('expense')" class="menu-btn w-full text-left px-4 py-3 rounded-lg hover:bg-white/10 flex items-center gap-3"><span>💸</span> <span id="menu-expense">รายจ่าย</span></button>
            </nav>
            <button onclick="logout()" class="w-full bg-red-600/20 hover:bg-red-600 text-red-400 hover:text-white rounded-lg p-4 mt-4 transition-all flex items-center justify-center gap-2">🚪 ออกจากระบบ</button>
        </div>

        <main class="flex-1 overflow-y-auto p-8">
            <div id="page-dashboard" class="page-content animate-in">
                <h2 class="text-3xl font-bold mb-6">📊 แดชบอร์ด</h2>
                <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
                    <div class="glass-effect p-6 rounded-xl border-l-4 border-blue-500">
                        <p class="text-gray-400 text-sm">รายรับรวม</p>
                        <p id="stat-revenue" class="text-2xl font-bold text-blue-400">฿0.00</p>
                    </div>
                    <div class="glass-effect p-6 rounded-xl border-l-4 border-emerald-500">
                        <p class="text-gray-400 text-sm">กำไรรวม</p>
                        <p id="stat-profit" class="text-2xl font-bold text-emerald-400">฿0.00</p>
                    </div>
                    <div class="glass-effect p-6 rounded-xl border-l-4 border-red-500">
                        <p class="text-gray-400 text-sm">รายจ่าย</p>
                        <p id="stat-expense" class="text-2xl font-bold text-red-400">฿0.00</p>
                    </div>
                    <div class="glass-effect p-6 rounded-xl border-l-4 border-amber-500">
                        <p class="text-gray-400 text-sm">กำไรสุทธิ</p>
                        <p id="stat-net-profit" class="text-2xl font-bold text-amber-400">฿0.00</p>
                    </div>
                </div>
            </div>

            <div id="page-repair" class="page-content hidden animate-in">
                <h2 class="text-3xl font-bold mb-6">🔧 รับซ่อมเครื่อง</h2>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <form id="repair-form" class="glass-effect p-6 rounded-xl space-y-4">
                        <input type="text" id="rep-customer" placeholder="ชื่อลูกค้า" class="input-modern w-full p-2 rounded" required>
                        <input type="text" id="rep-model" placeholder="รุ่นมือถือ" class="input-modern w-full p-2 rounded" required>
                        <textarea id="rep-problem" placeholder="อาการเสีย" class="input-modern w-full p-2 rounded" required></textarea>
                        <div class="grid grid-cols-2 gap-4">
                            <input type="number" id="rep-cost" placeholder="ต้นทุนอะไหล่" class="input-modern p-2 rounded" required>
                            <input type="number" id="rep-price" placeholder="ราคาซ่อม" class="input-modern p-2 rounded" required>
                        </div>
                        <button type="submit" class="btn-primary w-full py-2 rounded font-bold">บันทึกงานซ่อม</button>
                    </form>
                    <div class="glass-effect p-6 rounded-xl">
                        <h3 class="font-bold mb-4">รายการซ่อมล่าสุด</h3>
                        <div id="repair-list" class="space-y-2"></div>
                    </div>
                </div>
            </div>

            <div id="page-inventory" class="page-content hidden animate-in">
                <h2 class="text-3xl font-bold mb-6">📦 สต็อกสินค้า</h2>
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <form id="inventory-form" class="glass-effect p-6 rounded-xl space-y-4 h-fit">
                        <input type="text" id="inv-name" placeholder="ชื่อสินค้า/รุ่น" class="input-modern w-full p-2 rounded" required>
                        <input type="number" id="inv-cost" placeholder="ราคาทุน" class="input-modern w-full p-2 rounded" required>
                        <input type="number" id="inv-price" placeholder="ราคาขาย" class="input-modern w-full p-2 rounded" required>
                        <input type="number" id="inv-qty" placeholder="จำนวน" class="input-modern w-full p-2 rounded" required>
                        <button type="submit" class="btn-primary w-full py-2 rounded font-bold">เพิ่มสินค้า</button>
                    </form>
                    <div class="lg:col-span-2 glass-effect p-6 rounded-xl">
                        <div id="inventory-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
                    </div>
                </div>
            </div>

            <div id="page-sales" class="page-content hidden animate-in">
                <h2 class="text-3xl font-bold mb-6">🛒 ขายสินค้า</h2>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <div class="glass-effect p-6 rounded-xl">
                        <h3 class="font-bold mb-4">เลือกสินค้า</h3>
                        <div id="sales-product-list" class="space-y-2"></div>
                    </div>
                    <div class="glass-effect p-6 rounded-xl h-fit">
                        <h3 class="font-bold mb-4">รายการขาย</h3>
                        <div id="cart-list" class="mb-4"></div>
                        <div class="border-t border-gray-600 pt-4 text-xl font-bold flex justify-between">
                            <span>ยอดรวม:</span>
                            <span id="cart-total" class="text-amber-400">฿0.00</span>
                        </div>
                        <button onclick="checkout()" class="btn-primary w-full py-3 rounded-xl mt-6 font-bold">ยืนยันการขาย</button>
                    </div>
                </div>
            </div>

            <div id="page-expense" class="page-content hidden animate-in">
                <h2 class="text-3xl font-bold mb-6">💸 บันทึกรายจ่าย</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <form id="expense-form" class="glass-effect p-6 rounded-xl space-y-4">
                        <input type="text" id="exp-title" placeholder="ค่าน้ำ, ค่าไฟ, ค่าเช่า..." class="input-modern w-full p-2 rounded" required>
                        <input type="number" id="exp-amount" placeholder="จำนวนเงิน" class="input-modern w-full p-2 rounded" required>
                        <button type="submit" class="btn-primary w-full py-2 rounded font-bold">บันทึกรายจ่าย</button>
                    </form>
                    <div id="expense-list" class="glass-effect p-6 rounded-xl space-y-2"></div>
                </div>
            </div>
        </main>
    </div>

    <script>
        // --- Core State ---
        let state = {
            currentUser: null,
            repairs: [],
            inventory: [],
            expenses: [],
            sales: [],
            cart: []
        };

        // --- Load/Save Data ---
        function loadData() {
            const saved = localStorage.getItem('mobile_shop_data');
            if (saved) state = JSON.parse(saved);
            state.cart = []; // Reset cart on load
        }

        function saveData() {
            localStorage.setItem('mobile_shop_data', JSON.stringify(state));
            updateDashboard();
        }

        // --- Navigation ---
        function showPage(pageId) {
            document.querySelectorAll('.page-content').forEach(p => p.classList.add('hidden'));
            document.getElementById(`page-${pageId}`).classList.remove('hidden');
            
            document.querySelectorAll('.menu-btn').forEach(btn => btn.classList.remove('menu-active'));
            event?.currentTarget?.classList.add('menu-active');

            if(pageId === 'inventory') renderInventory();
            if(pageId === 'repair') renderRepairs();
            if(pageId === 'sales') renderSalesList();
            if(pageId === 'expense') renderExpenses();
        }

        // --- Auth ---
        document.getElementById('login-form').onsubmit = (e) => {
            e.preventDefault();
            state.currentUser = document.getElementById('login-username').value;
            document.getElementById('auth-page').classList.add('hidden');
            document.getElementById('app-page').classList.remove('hidden');
            document.getElementById('user-display').innerText = `👤 ${state.currentUser}`;
            showPage('dashboard');
        };

        function logout() {
            location.reload();
        }

        // --- Repairs ---
        document.getElementById('repair-form').onsubmit = (e) => {
            e.preventDefault();
            const item = {
                id: Date.now(),
                customer: document.getElementById('rep-customer').value,
                model: document.getElementById('rep-model').value,
                problem: document.getElementById('rep-problem').value,
                cost: parseFloat(document.getElementById('rep-cost').value),
                price: parseFloat(document.getElementById('rep-price').value),
                date: new Date().toLocaleDateString()
            };
            state.repairs.push(item);
            saveData();
            renderRepairs();
            e.target.reset();
        };

        function renderRepairs() {
            const container = document.getElementById('repair-list');
            container.innerHTML = state.repairs.slice().reverse().map(r => `
                <div class="bg-white/5 p-3 rounded border border-white/10 flex justify-between items-center">
                    <div>
                        <p class="font-bold">${r.model} - ${r.customer}</p>
                        <p class="text-xs text-gray-400">${r.problem}</p>
                    </div>
                    <div class="text-right">
                        <p class="text-emerald-400 font-bold">฿${r.price}</p>
                        <p class="text-[10px] text-gray-500">${r.date}</p>
                    </div>
                </div>
            `).join('');
        }

        // --- Inventory ---
        document.getElementById('inventory-form').onsubmit = (e) => {
            e.preventDefault();
            const item = {
                id: Date.now(),
                name: document.getElementById('inv-name').value,
                cost: parseFloat(document.getElementById('inv-cost').value),
                price: parseFloat(document.getElementById('inv-price').value),
                qty: parseInt(document.getElementById('inv-qty').value)
            };
            state.inventory.push(item);
            saveData();
            renderInventory();
            e.target.reset();
        };

        function renderInventory() {
            const container = document.getElementById('inventory-list');
            container.innerHTML = state.inventory.map(item => `
                <div class="bg-white/5 p-4 rounded-xl border border-white/10">
                    <p class="font-bold text-lg">${item.name}</p>
                    <div class="flex justify-between text-sm mt-2">
                        <span class="text-gray-400">คงเหลือ: ${item.qty}</span>
                        <span class="text-amber-400">ขาย: ฿${item.price}</span>
                    </div>
                </div>
            `).join('');
        }

        // --- Sales & Cart ---
        function renderSalesList() {
            const container = document.getElementById('sales-product-list');
            container.innerHTML = state.inventory.map(item => `
                <div onclick="addToCart(${item.id})" class="bg-white/5 p-3 rounded cursor-pointer hover:bg-white/10 border border-white/5 flex justify-between">
                    <span>${item.name} (${item.qty})</span>
                    <span class="text-amber-400">฿${item.price}</span>
                </div>
            `).join('');
        }

        function addToCart(id) {
            const item = state.inventory.find(i => i.id === id);
            if(item && item.qty > 0) {
                state.cart.push({...item});
                renderCart();
            } else {
                alert('สินค้าหมด!');
            }
        }

        function renderCart() {
            const container = document.getElementById('cart-list');
            let total = 0;
            container.innerHTML = state.cart.map((item, index) => {
                total += item.price;
                return `
                    <div class="flex justify-between text-sm py-1">
                        <span>${item.name}</span>
                        <span>฿${item.price}</span>
                    </div>
                `;
            }).join('');
            document.getElementById('cart-total').innerText = `฿${total.toFixed(2)}`;
        }

        function checkout() {
            if(state.cart.length === 0) return;
            
            state.cart.forEach(cartItem => {
                const invItem = state.inventory.find(i => i.id === cartItem.id);
                if(invItem) invItem.qty--;
                state.sales.push({
                    id: Date.now(),
                    price: cartItem.price,
                    cost: cartItem.cost,
                    date: new Date().toLocaleDateString()
                });
            });

            state.cart = [];
            saveData();
            renderCart();
            renderSalesList();
            alert('การขายสำเร็จ!');
        }

        // --- Expenses ---
        document.getElementById('expense-form').onsubmit = (e) => {
            e.preventDefault();
            state.expenses.push({
                title: document.getElementById('exp-title').value,
                amount: parseFloat(document.getElementById('exp-amount').value),
                date: new Date().toLocaleDateString()
            });
            saveData();
            renderExpenses();
            e.target.reset();
        };

        function renderExpenses() {
            const container = document.getElementById('expense-list');
            container.innerHTML = state.expenses.slice().reverse().map(e => `
                <div class="flex justify-between p-2 bg-red-500/10 rounded border border-red-500/20">
                    <span>${e.title}</span>
                    <span class="text-red-400">- ฿${e.amount}</span>
                </div>
            `).join('');
        }

        // --- Dashboard Stats ---
        function updateDashboard() {
            const repairRev = state.repairs.reduce((a, b) => a + b.price, 0);
            const repairProfit = state.repairs.reduce((a, b) => a + (b.price - b.cost), 0);
            
            const salesRev = state.sales.reduce((a, b) => a + b.price, 0);
            const salesProfit = state.sales.reduce((a, b) => a + (b.price - b.cost), 0);
            
            const totalExp = state.expenses.reduce((a, b) => a + b.amount, 0);
            
            const totalRev = repairRev + salesRev;
            const totalProfit = repairProfit + salesProfit;
            const netProfit = totalProfit - totalExp;

            document.getElementById('stat-revenue').innerText = `฿${totalRev.toLocaleString()}`;
            document.getElementById('stat-profit').innerText = `฿${totalProfit.toLocaleString()}`;
            document.getElementById('stat-expense').innerText = `฿${totalExp.toLocaleString()}`;
            document.getElementById('stat-net-profit').innerText = `฿${netProfit.toLocaleString()}`;
        }

        // Init
        loadData();
        updateDashboard();
    </script>
</body>
</html>
