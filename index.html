<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zalopay - Nạp Thẻ Game & Điện Thoại</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        zalo: {
                            blue: '#0068ff',
                            dark: '#0052cc',
                            darker: '#003d99',
                            green: '#00cf6a',
                            price: '#00a650',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #ffffff;
            color: #111827;
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        /* Card nhà cung cấp */
        .provider-card {
            transition: all 0.18s ease;
            border: 1.5px solid #e5e7eb;
            border-radius: 10px;
            background: #ffffff;
        }
        .provider-card:hover {
            border-color: #93c5fd;
            box-shadow: 0 4px 12px rgba(0, 82, 204, 0.08);
        }
        .provider-card.selected {
            border: 2px solid #0052cc;
            box-shadow: 0 0 0 1px rgba(0, 82, 204, 0.12), 0 4px 12px rgba(0, 82, 204, 0.1);
        }
        /* Card mệnh giá */
        .denom-card {
            transition: all 0.18s ease;
            border: 1.5px solid #e5e7eb;
            border-radius: 10px;
            background: #ffffff;
        }
        .denom-card:hover {
            border-color: #93c5fd;
        }
        .denom-card.selected {
            border: 2px solid #0052cc;
            background-color: #f8fbff;
        }
        /* Tab active */
        .tab-btn.active {
            background-color: #0052cc;
            color: #ffffff;
            box-shadow: 0 2px 6px rgba(0, 82, 204, 0.25);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        /* Animations */
        @keyframes slideUp {
            from { transform: translate(-50%, 16px); opacity: 0; }
            to { transform: translate(-50%, 0); opacity: 1; }
        }
        .toast-show { animation: slideUp 0.22s ease-out forwards; }
        @keyframes scaleIn {
            0% { transform: scale(0.6); opacity: 0; }
            70% { transform: scale(1.08); }
            100% { transform: scale(1); opacity: 1; }
        }
        .animate-scale-in { animation: scaleIn 0.35s ease-out forwards; }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-white">

    <!-- 1. HEADER CHUẨN ZALOPAY -->
    <header class="bg-white border-b border-gray-200 sticky top-0 z-40">
        <div class="max-w-[1200px] mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
            <!-- Bên trái: Logo + Menu -->
            <div class="flex items-center gap-6 lg:gap-8">
                <a href="#" onclick="window.scrollTo({top:0,behavior:'smooth'});return false;" class="flex items-center gap-1.5 shrink-0">
                    <span class="text-[26px] font-black tracking-tight leading-none">
                        <span style="color:#0068ff">Zalo</span><span style="color:#00cf6a">pay</span>
                    </span>
                </a>

                <nav class="hidden md:flex items-center gap-6 text-[14px] font-semibold">
                    <a href="#top" class="text-[#0052cc] hover:text-[#003d99] transition">Nạp ngay</a>
                    <a href="#news-section" class="text-gray-700 hover:text-[#0052cc] transition">Tin tức</a>
                    <a href="#" onclick="showGuideToast();return false;" class="text-gray-700 hover:text-[#0052cc] transition">Hướng dẫn mua</a>
                    <a href="#" onclick="showFaqToast();return false;" class="text-gray-700 hover:text-[#0052cc] transition">Trợ giúp - FAQ</a>
                </nav>
            </div>

            <!-- Bên phải: Nút Lịch sử + Tải Zalopay -->
            <div class="flex items-center gap-2 sm:gap-2.5">
                <!-- Nút Lịch sử mua thẻ -->
                <button onclick="openHistoryModal()" title="Lịch sử mua thẻ" class="relative flex items-center gap-1.5 px-3 py-2 rounded-lg border border-gray-200 hover:bg-gray-50 text-gray-700 text-[13px] font-semibold transition">
                    <i class="fa-solid fa-clock-rotate-left text-[#0052cc]"></i>
                    <span class="hidden sm:inline">Lịch sử mua thẻ</span>
                    <span id="historyBadge" class="absolute -top-1.5 -right-1.5 bg-red-500 text-white text-[10px] font-bold min-w-[18px] h-[18px] px-1 rounded-full flex items-center justify-center">0</span>
                </button>

                <!-- Nút Tải Zalopay -->
                <button onclick="showToast('Ứng dụng Zalopay hỗ trợ đầy đủ trên iOS và Android.')" class="flex items-center gap-2 bg-[#0052cc] hover:bg-[#003d99] active:scale-95 text-white px-3.5 sm:px-4 py-2 rounded-lg text-[13px] font-bold shadow-sm transition">
                    <i class="fa-solid fa-download text-xs"></i>
                    <span>Tải Zalopay</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 2. NỘI DUNG CHÍNH 2 CỘT -->
    <main id="top" class="flex-1 max-w-[1200px] w-full mx-auto px-4 sm:px-6 py-7">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

            <!-- CỘT TRÁI (~65% -> 8/12) -->
            <div class="lg:col-span-8 space-y-8">

                <!-- Chọn loại thẻ -->
                <section>
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3.5">
                        <h1 class="text-[20px] font-bold text-gray-900">Chọn loại thẻ</h1>
                    </div>

                    <!-- Ô tìm kiếm -->
                    <div class="relative mb-4">
                        <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-[#0052cc] text-[15px]"></i>
                        <input
                            type="text"
                            id="searchInput"
                            oninput="renderProviders()"
                            placeholder="Nhập thông tin game bạn cần tìm loại thẻ"
                            class="w-full pl-11 pr-10 py-3 bg-white border border-gray-300 rounded-xl text-[14px] text-gray-800 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#0052cc]/20 focus:border-[#0052cc] transition"
                        >
                        <button id="clearSearchBtn" onclick="clearSearch()" class="hidden absolute right-3.5 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600">
                            <i class="fa-solid fa-xmark"></i>
                        </button>
                    </div>

                    <!-- Tabs phân loại: Tất cả / Thẻ game / Thẻ điện thoại -->
                    <div class="inline-flex items-center gap-1.5 bg-gray-100 p-1 rounded-xl mb-5">
                        <button type="button" id="tab-all" onclick="setActiveTab('all')" class="tab-btn active px-3.5 py-1.5 rounded-lg text-[13px] font-semibold text-gray-600 transition">
                            Tất cả (14)
                        </button>
                        <button type="button" id="tab-game" onclick="setActiveTab('game')" class="tab-btn px-3.5 py-1.5 rounded-lg text-[13px] font-semibold text-gray-600 transition">
                            <i class="fa-solid fa-gamepad mr-1"></i>Thẻ game (10)
                        </button>
                        <button type="button" id="tab-telco" onclick="setActiveTab('telco')" class="tab-btn px-3.5 py-1.5 rounded-lg text-[13px] font-semibold text-gray-600 transition">
                            <i class="fa-solid fa-mobile-screen-button mr-1"></i>Thẻ điện thoại (4)
                        </button>
                    </div>

                    <!-- Nhóm Thẻ Game (10 thẻ) -->
                    <div id="gameSection">
                        <div class="text-[12px] font-bold text-gray-500 uppercase tracking-wider mb-2.5 flex items-center gap-1.5">
                            <i class="fa-solid fa-gamepad text-[#0052cc]"></i>
                            Thẻ game (10)
                        </div>
                        <div id="gameProvidersGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 lg:grid-cols-6 gap-3">
                            <!-- Rendered via JS -->
                        </div>
                    </div>

                    <!-- Nhóm Thẻ Điện Thoại (4 thẻ) -->
                    <div id="telcoSection" class="mt-5 pt-4 border-t border-gray-100">
                        <div class="text-[12px] font-bold text-gray-500 uppercase tracking-wider mb-2.5 flex items-center gap-1.5">
                            <i class="fa-solid fa-mobile-screen-button text-[#0052cc]"></i>
                            Thẻ điện thoại (4)
                        </div>
                        <div id="telcoProvidersGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                            <!-- Rendered via JS -->
                        </div>
                    </div>

                    <div id="noResults" class="hidden text-center py-8 text-gray-400 text-sm">
                        <i class="fa-regular fa-face-frown text-2xl mb-1.5"></i>
                        <p>Không tìm thấy loại thẻ nào phù hợp.</p>
                    </div>
                </section>

                <!-- Chọn mệnh giá & số lượng -->
                <section>
                    <h2 class="text-[20px] font-bold text-gray-900 mb-3.5">Chọn mệnh giá & số lượng</h2>
                    <div id="denominationsGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3">
                        <!-- Rendered via JS -->
                    </div>
                </section>

                <!-- Email nhận mã thẻ -->
                <section>
                    <h2 class="text-[20px] font-bold text-gray-900 mb-3">Email nhận mã thẻ</h2>
                    <input
                        type="email"
                        id="emailInput"
                        oninput="updateSummary()"
                        placeholder="Vui lòng nhập email nhận mã thẻ"
                        class="w-full px-4 py-3 bg-white border border-gray-300 rounded-xl text-[14px] text-gray-800 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#0052cc]/20 focus:border-[#0052cc] transition"
                    >
                </section>

                <!-- Tin tức (3 bài viết nhỏ) -->
                <section id="news-section">
                    <h2 class="text-[20px] font-bold text-gray-900 mb-4">Tin tức</h2>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <article onclick="showToast('Chương trình đua top áp dụng cho các giao dịch thẻ game hợp lệ.')" class="group cursor-pointer rounded-xl overflow-hidden bg-white border border-gray-100 hover:shadow-md transition">
                            <div class="h-32 bg-gradient-to-br from-blue-600 via-sky-500 to-cyan-400 p-3 relative overflow-hidden flex flex-col justify-between">
                                <div class="absolute -right-4 -bottom-4 w-24 h-24 rounded-full bg-white/15"></div>
                                <div class="flex items-center justify-between">
                                    <span class="bg-white/90 text-blue-700 text-[10px] font-extrabold px-2 py-0.5 rounded-full">Đua Top</span>
                                    <i class="fa-solid fa-trophy text-yellow-300 text-2xl drop-shadow"></i>
                                </div>
                                <div>
                                    <div class="text-white font-black text-[15px] leading-tight drop-shadow">THỦ LĨNH THẺ GAME</div>
                                    <div class="text-blue-50 text-[10px] font-medium mt-0.5">Nhận quà hấp dẫn</div>
                                </div>
                            </div>
                            <div class="p-3">
                                <h3 class="text-[13px] font-bold text-gray-900 group-hover:text-[#0052cc] line-clamp-2 leading-snug">
                                    Thủ Lĩnh Thẻ Game: đua top nạp game, nhận tay cầm PS5,...
                                </h3>
                                <p class="text-[11px] text-gray-500 mt-1.5 line-clamp-2">
                                    Đua top nạp game cùng Thủ Lĩnh Thẻ Game: mua thẻ game nhận điểm tích lũy và quà tặng...
                                </p>
                            </div>
                        </article>

                        <article onclick="showToast('Mời bạn bè giao dịch lần đầu để nhận thưởng xu ưu đãi.')" class="group cursor-pointer rounded-xl overflow-hidden bg-white border border-gray-100 hover:shadow-md transition">
                            <div class="h-32 bg-gradient-to-br from-emerald-500 via-teal-500 to-cyan-500 p-3 relative overflow-hidden flex flex-col justify-between">
                                <div class="absolute -right-3 top-6 w-20 h-20 rounded-full bg-yellow-300/20"></div>
                                <div class="flex items-center justify-between">
                                    <span class="bg-yellow-300 text-emerald-900 text-[10px] font-extrabold px-2 py-0.5 rounded-full">Thẻ giải trí</span>
                                    <i class="fa-solid fa-gift text-yellow-200 text-2xl drop-shadow"></i>
                                </div>
                                <div>
                                    <div class="text-white font-black text-[22px] leading-none drop-shadow">40.000<span class="text-xs font-bold"> xu</span></div>
                                    <div class="text-emerald-50 text-[10px] font-medium mt-0.5">Giới thiệu bạn bè mua thẻ</div>
                                </div>
                            </div>
                            <div class="p-3">
                                <h3 class="text-[13px] font-bold text-gray-900 group-hover:text-[#0052cc] line-clamp-2 leading-snug">
                                    Giới thiệu bạn bè mua thẻ game - Nhận 4.000 xu mỗi lượt
                                </h3>
                                <p class="text-[11px] text-gray-500 mt-1.5 line-clamp-2">
                                    Mời bạn bè mua thẻ game trực tuyến lần đầu và nhận thưởng xu ưu đãi vào tài khoản...
                                </p>
                            </div>
                        </article>

                        <article onclick="selectProvider('kulgame');window.scrollTo({top:0,behavior:'smooth'})" class="group cursor-pointer rounded-xl overflow-hidden bg-white border border-gray-100 hover:shadow-md transition">
                            <div class="h-32 bg-gradient-to-br from-amber-50 via-orange-50 to-sky-100 p-3 relative overflow-hidden flex flex-col justify-between border-b border-gray-100">
                                <div class="flex items-center justify-between">
                                    <span class="bg-orange-500 text-white text-[10px] font-extrabold px-2 py-0.5 rounded-md">kul GAME</span>
                                    <span class="bg-emerald-500 text-white text-[10px] font-bold px-1.5 py-0.5 rounded">-2,5%</span>
                                </div>
                                <div>
                                    <div class="text-slate-800 font-black text-[15px] leading-tight">Thẻ Kul là gì?</div>
                                    <div class="text-sky-700 font-bold text-[12px]">Mua online giảm 2,5%</div>
                                </div>
                            </div>
                            <div class="p-3">
                                <h3 class="text-[13px] font-bold text-gray-900 group-hover:text-[#0052cc] line-clamp-2 leading-snug">
                                    Thẻ Kul là gì? Cách mua thẻ Kul online giảm 2,5%
                                </h3>
                                <p class="text-[11px] text-gray-500 mt-1.5 line-clamp-2">
                                    Thẻ Kul là thẻ game của CMN. Tìm hiểu thẻ Kul dùng cho game nào và cách mua nhanh...
                                </p>
                            </div>
                        </article>
                    </div>
                </section>
            </div>

            <!-- CỘT PHẢI (~35% -> 4/12, sticky) -->
            <aside class="lg:col-span-4 lg:sticky lg:top-24 space-y-5">
                <h2 class="text-[20px] font-bold text-gray-900 -mb-2">Thanh toán</h2>

                <!-- Banner ưu đãi -->
                <div class="bg-gradient-to-r from-[#dff1ff] via-[#eaf6ff] to-[#dff5ff] border border-[#cbe6ff] rounded-xl p-3.5 flex items-center gap-3">
                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-[#00b4ff] to-[#0068ff] text-white flex items-center justify-center shrink-0 shadow-sm">
                        <i class="fa-solid fa-percent text-lg"></i>
                    </div>
                    <div class="leading-snug">
                        <div class="text-[13px] font-bold text-[#003d99]">Giảm đến 3% giao dịch bất kỳ</div>
                        <div class="text-[11px] text-gray-600 font-medium">Ưu đãi có hạn</div>
                    </div>
                </div>

                <!-- Phương thức thanh toán -->
                <div>
                    <div class="text-[13px] font-bold text-gray-900 mb-2.5">Phương thức thanh toán</div>
                    <div class="border border-gray-200 rounded-xl divide-y divide-gray-100 bg-white overflow-hidden">
                        <label class="flex items-center gap-3 px-4 py-3 cursor-pointer hover:bg-gray-50 transition">
                            <input type="radio" name="paymentMethod" value="Zalopay" checked onchange="selectPaymentMethod('Zalopay')" class="w-4 h-4 accent-[#0052cc]">
                            <div class="w-6 h-6 rounded-md bg-gradient-to-br from-[#0068ff] to-[#00a8ff] text-white flex items-center justify-center font-black text-[9px] shrink-0">Zp</div>
                            <span class="text-[13px] font-semibold text-gray-800">Zalopay</span>
                            <span class="bg-[#00b14f] text-white text-[10px] font-bold px-1.5 py-0.5 rounded">Ưu đãi</span>
                        </label>
                        <label class="flex items-center gap-3 px-4 py-3 cursor-pointer hover:bg-gray-50 transition">
                            <input type="radio" name="paymentMethod" value="Ứng dụng ngân hàng" onchange="selectPaymentMethod('Ứng dụng ngân hàng')" class="w-4 h-4 accent-[#0052cc]">
                            <svg class="w-6 h-6 shrink-0" viewBox="0 0 24 24">
                                <path d="M12 21s-7-4.5-9-9.5C1.5 7.5 4.2 4 7.8 4c1.9 0 3.4 1 4.2 2.4C12.8 5 14.3 4 16.2 4c3.6 0 6.3 3.5 4.8 7.5C19 16.5 12 21 12 21z" fill="#e11d48"/>
                                <path d="M8.2 9.5L12 15.2l3.8-5.7" stroke="#ffffff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                            </svg>
                            <span class="text-[13px] font-medium text-gray-700">Ứng dụng ngân hàng</span>
                        </label>
                        <label class="flex items-center gap-3 px-4 py-3 cursor-pointer hover:bg-gray-50 transition">
                            <input type="radio" name="paymentMethod" value="Tài khoản trả sau" onchange="selectPaymentMethod('Tài khoản trả sau')" class="w-4 h-4 accent-[#0052cc]">
                            <div class="w-6 h-6 rounded-full bg-blue-50 text-[#0052cc] flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-clock-rotate-left text-xs"></i>
                            </div>
                            <span class="text-[13px] font-medium text-gray-700">Tài khoản trả sau</span>
                            <span class="bg-[#00b14f] text-white text-[10px] font-bold px-1.5 py-0.5 rounded whitespace-nowrap">-40k bạn mới</span>
                        </label>
                        <label class="flex items-center gap-3 px-4 py-3 cursor-pointer hover:bg-gray-50 transition">
                            <input type="radio" name="paymentMethod" value="Thẻ ATM/Internet banking" onchange="selectPaymentMethod('Thẻ ATM/Internet banking')" class="w-4 h-4 accent-[#0052cc]">
                            <div class="w-6 h-6 rounded-md bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-money-bill-transfer text-xs"></i>
                            </div>
                            <span class="text-[13px] font-medium text-gray-700">Thẻ ATM/Internet banking</span>
                        </label>
                    </div>
                </div>

                <!-- Chi tiết giao dịch -->
                <div>
                    <div class="text-[13px] font-bold text-gray-900 mb-2.5">Chi tiết giao dịch</div>
                    <div class="border border-gray-200 rounded-xl bg-white p-4 space-y-3 text-[13px]">
                        <div class="flex items-center justify-between">
                            <span class="text-gray-500">Loại mã thẻ</span>
                            <span id="summaryProvider" class="font-bold text-gray-900">Garena</span>
                        </div>
                        <div class="flex items-center justify-between">
                            <span class="text-gray-500">Mệnh giá thẻ</span>
                            <span id="summaryDenom" class="font-semibold text-gray-900">10.000đ</span>
                        </div>
                        <div class="flex items-center justify-between">
                            <span class="text-gray-500">Số lượng</span>
                            <div class="flex items-center gap-2.5">
                                <button type="button" onclick="changeQuantity(-1)" class="w-6 h-6 rounded-full bg-gray-200 hover:bg-gray-300 text-gray-700 flex items-center justify-center text-xs font-bold transition">
                                    <i class="fa-solid fa-minus text-[10px]"></i>
                                </button>
                                <span id="summaryQty" class="font-bold text-gray-900 w-4 text-center">1</span>
                                <button type="button" onclick="changeQuantity(1)" class="w-6 h-6 rounded-full bg-[#0052cc] hover:bg-[#003d99] text-white flex items-center justify-center text-xs font-bold transition">
                                    <i class="fa-solid fa-plus text-[10px]"></i>
                                </button>
                            </div>
                        </div>
                        <div class="flex items-center justify-between">
                            <span class="text-gray-500">Giảm giá</span>
                            <span id="summaryDiscount" class="font-bold text-[#00a650]">-300đ</span>
                        </div>
                        <div class="flex items-center justify-between">
                            <span class="text-gray-500">Nguồn tiền</span>
                            <span id="summaryMethod" class="font-semibold text-gray-900">Zalopay</span>
                        </div>
                        <div class="flex items-center justify-between pt-2.5 border-t border-gray-100">
                            <span class="text-gray-700 font-semibold">Thành tiền</span>
                            <span id="summaryTotal" class="font-extrabold text-gray-900 text-[16px]">9.700đ</span>
                        </div>
                        <div class="flex items-center justify-between gap-3">
                            <span class="text-gray-500 shrink-0">Email nhận thẻ</span>
                            <span id="summaryEmail" class="text-gray-700 font-medium truncate text-right">Chưa nhập</span>
                        </div>

                        <button type="button" onclick="startPayment()" class="w-full mt-2 py-3 rounded-lg bg-[#0052cc] hover:bg-[#003d99] active:scale-[0.98] text-white font-bold text-[14px] shadow-sm transition">
                            Thanh toán
                        </button>

                        <p class="text-[11px] text-gray-400 leading-relaxed text-center pt-1">
                            Nhấn Thanh toán đồng nghĩa với việc Quý khách đồng ý với chính sách và điều khoản sử dụng của Zalopay.
                        </p>
                    </div>
                </div>
            </aside>
        </div>
    </main>

    <!-- 3. FOOTER -->
    <footer class="border-t border-gray-200 bg-white mt-12">
        <div class="max-w-[1200px] mx-auto px-4 sm:px-6 py-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 text-[13px]">
            <div>
                <div class="text-[22px] font-black tracking-tight mb-2.5">
                    <span style="color:#0068ff">Zalo</span><span style="color:#00cf6a">pay</span>
                </div>
                <p class="text-gray-600 leading-relaxed text-[12px]">
                    Hệ thống bán thẻ game và thẻ điện thoại trực tuyến của Zalopay — thanh toán nhanh chóng, hỗ trợ nhiều nhà phát hành lớn như Garena, Zing, FunCard, Appota,...
                </p>
            </div>
            <div>
                <h4 class="font-bold text-gray-900 mb-3">Tin Tức</h4>
                <ul class="space-y-2 text-gray-600 text-[12px]">
                    <li><a href="#news-section" class="hover:text-[#0052cc]">Bài viết</a></li>
                    <li><a href="#news-section" class="hover:text-[#0052cc]">Khuyến mãi</a></li>
                </ul>
            </div>
            <div>
                <h4 class="font-bold text-gray-900 mb-3">Trợ giúp</h4>
                <ul class="space-y-2 text-gray-600 text-[12px]">
                    <li><a href="#" onclick="showGuideToast();return false;" class="hover:text-[#0052cc]">Hướng dẫn mua</a></li>
                    <li><a href="#" onclick="showFaqToast();return false;" class="hover:text-[#0052cc]">Trợ giúp - FAQ</a></li>
                </ul>
            </div>
            <div>
                <h4 class="font-bold text-gray-900 mb-3">Chăm sóc khách hàng</h4>
                <p class="text-gray-600 text-[12px] mb-1.5">Hotline: <span class="text-[#0052cc] font-semibold">1900 545 436</span></p>
                <p class="text-gray-600 text-[12px] mb-3">Email: <span class="text-[#0052cc] font-semibold">hotro@zalopay.vn</span></p>
                <button onclick="showToast('Kết nối kênh hỗ trợ chính thức của Zalopay.')" class="inline-flex items-center gap-2 px-3.5 py-2 border border-[#0052cc] text-[#0052cc] rounded-lg text-[12px] font-bold hover:bg-blue-50 transition">
                    <i class="fa-brands fa-facebook text-base"></i>
                    <span>Facebook Zalopay</span>
                </button>
            </div>
        </div>
        <div class="border-t border-gray-100 py-4 px-4 text-center text-[11px] text-gray-400">
            Công ty Cổ phần ZION — Địa chỉ: 206 Đường số 13, Phường Tân Thuận, Thành phố Hồ Chí Minh, Việt Nam.
        </div>
    </footer>

    <!-- MODAL: Đang xử lý (1 giây) -->
    <div id="loadingModal" class="hidden fixed inset-0 z-50 bg-gray-900/50 backdrop-blur-[2px] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl p-8 max-w-xs w-full text-center shadow-2xl">
            <div class="w-12 h-12 border-4 border-blue-100 border-t-[#0052cc] rounded-full animate-spin mx-auto mb-4"></div>
            <div class="text-[15px] font-bold text-gray-900">Đang xử lý giao dịch...</div>
            <div class="text-[12px] text-gray-500 mt-1">Vui lòng đợi trong giây lát</div>
        </div>
    </div>

    <!-- MODAL: Kết quả thành công -->
    <div id="resultModal" class="hidden fixed inset-0 z-50 bg-gray-900/60 backdrop-blur-[2px] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
            <div class="bg-gradient-to-r from-[#00a650] to-[#00cf6a] px-6 py-5 text-white text-center relative">
                <button onclick="closeModal('resultModal')" class="absolute right-4 top-4 w-8 h-8 rounded-full bg-white/20 hover:bg-white/30 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
                <div class="w-12 h-12 rounded-full bg-white text-[#00a650] flex items-center justify-center text-2xl mx-auto mb-2 shadow animate-scale-in">
                    <i class="fa-solid fa-check"></i>
                </div>
                <h3 class="text-[19px] font-extrabold">Giao dịch thành công!</h3>
                <p id="resultSub" class="text-[12px] text-emerald-50 mt-0.5"></p>
            </div>
            <div id="resultCardsList" class="p-4 sm:p-5 space-y-3 overflow-y-auto flex-1 bg-gray-50"></div>
            <div class="px-5 py-4 bg-white border-t border-gray-200 flex flex-wrap gap-2 justify-between items-center">
                <button onclick="copyAllLatestCards()" class="px-3.5 py-2 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-800 text-[13px] font-semibold flex items-center gap-1.5">
                    <i class="fa-regular fa-copy"></i> Copy tất cả
                </button>
                <div class="flex gap-2">
                    <button onclick="closeModal('resultModal');openHistoryModal()" class="px-3.5 py-2 rounded-lg border border-gray-300 text-gray-700 text-[13px] font-semibold hover:bg-gray-50">Lịch sử</button>
                    <button onclick="closeModal('resultModal')" class="px-4 py-2 rounded-lg bg-[#0052cc] hover:bg-[#003d99] text-white text-[13px] font-bold">Mua thêm thẻ</button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL: Lịch sử mua thẻ (lưu localStorage) -->
    <div id="historyModal" class="hidden fixed inset-0 z-50 bg-gray-900/60 backdrop-blur-[2px] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-2xl w-full shadow-2xl overflow-hidden max-h-[88vh] flex flex-col">
            <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
                <div>
                    <h3 class="text-[17px] font-bold text-gray-900">Lịch sử mua thẻ</h3>
                    <p class="text-[12px] text-gray-500">Danh sách giao dịch đã thực hiện trên trình duyệt</p>
                </div>
                <button onclick="closeModal('historyModal')" class="w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-600 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <div class="grid grid-cols-2 gap-3 p-4 bg-emerald-50/70 border-b border-emerald-100 text-[13px]">
                <div class="bg-white rounded-xl p-3 border border-emerald-100">
                    <div class="text-gray-500 text-[11px]">Tổng số thẻ đã mua</div>
                    <div id="statCount" class="text-[17px] font-extrabold text-gray-900">0 thẻ</div>
                </div>
                <div class="bg-white rounded-xl p-3 border border-emerald-100">
                    <div class="text-gray-500 text-[11px]">Tổng giá trị giao dịch</div>
                    <div id="statSaved" class="text-[17px] font-extrabold text-[#00a650]">0đ</div>
                </div>
            </div>
            <div id="historyList" class="p-4 space-y-3 overflow-y-auto flex-1 bg-gray-50"></div>
            <div class="px-5 py-3.5 bg-white border-t border-gray-200 flex items-center justify-between">
                <button onclick="clearHistory()" class="px-3 py-1.5 rounded-lg bg-red-50 hover:bg-red-100 text-red-600 text-[12px] font-semibold">
                    <i class="fa-solid fa-trash-can mr-1"></i>Xóa lịch sử
                </button>
                <button onclick="closeModal('historyModal')" class="px-4 py-1.5 rounded-lg bg-gray-800 hover:bg-gray-900 text-white text-[13px] font-semibold">Đóng</button>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-[70] bg-gray-900 text-white px-4 py-2.5 rounded-xl shadow-xl text-[13px] font-medium flex items-center gap-2 whitespace-nowrap">
        <i id="toastIcon" class="fa-solid fa-circle-check text-emerald-400"></i>
        <span id="toastText"></span>
    </div>

    <script>
        /* =========================================================================
         * MẢNG 10 THẺ GAME (gameCards)
         * -------------------------------------------------------------------------
         * MẸO THAY ẢNH LOGO:
         * Nếu bạn có file ảnh PNG logo (để chung thư mục với file HTML này),
         * chỉ cần thay giá trị của `logoHtml` từ `<svg ...>...</svg>` thành:
         *     logoHtml: `<img src="ten-file.png" class="h-9 object-contain">`,
         * ========================================================================= */
        const gameCards = [
            {
                id: 'garena',
                name: 'Garena',
                category: 'game',
                discount: 3,
                pinLen: 16,
                serialLen: 11,
                // Trỏ trực tiếp file cục bộ C:\Users\Admin\Desktop\garena-logo.png, tự dự phòng SVG nếu bị chặn
                logoHtml: `<img src="file:///C:/Users/Admin/Desktop/garena-logo.png" alt="Garena" class="max-h-12 w-auto object-contain mx-auto" onerror="this.outerHTML='<svg viewBox=\\'0 0 120 74\\' class=\\'w-full h-12\\'><defs><linearGradient id=\\'garenaFlameFallback\\' x1=\\'0%\\' y1=\\'0%\\' x2=\\'100%\\' y2=\\'100%\\'><stop offset=\\'0%\\' stop-color=\\'#c9181e\\'/><stop offset=\\'55%\\' stop-color=\\'#ee2a24\\'/><stop offset=\\'100%\\' stop-color=\\'#ff4d3d\\'/></linearGradient></defs><path d=\\'M74 10c-5.5 3.6-12.5 5.2-18.8 4.4-2.5 1.8-6.4 4.1-9.2 6.6 7-1.6 15.8-1.8 24.5 1.1-4.8-1.1-11.2-.5-16.5 1.8-7.4 3.2-12.2 10.6-11.2 18.2 1 8.1 8.5 13.7 16.9 12.6 8.3-1.1 14.3-8.1 14.3-16.1 0-5.4-2.8-10.3-7.4-13 5.2.9 10.4 3.2 14.2 6.7-1.6-4.7-4.8-8.7-9.2-11.2 3.8-.3 8.1.3 11.4 1.9-2.8-3.5-6.6-6.2-11.2-7.5 4.2-.8 8.3-.7 12.2.2-3.4-2.9-7.8-4.7-12.4-5.1-2.8-.3-5.7-.3-7.6-.6zm-15 20.8c3.6 0 6.7 1.8 8.4 4.6-2.4-1.3-5.3-1.5-7.8-.4-2.8 1.2-4.6 4-4.3 7.1.3 3.2 3 5.7 6.3 5.7 3.1 0 5.7-2.2 6.2-5.1h-5.8v-3.1h9.6c.4 4.8-2.4 9.5-7.1 11.1-5.1 1.7-10.8-.6-13.1-5.5-2.5-5.3-.5-11.6 4.7-13.8.9-.4 1.9-.6 2.9-.6z\\' fill=\\'url(#garenaFlameFallback)\\'/><text x=\\'60\\' y=\\'68\\' text-anchor=\\'middle\\' font-family=\\'Inter, sans-serif\\' font-weight=\\'800\\' font-size=\\'14\\' fill=\\'#ee2a24\\' letter-spacing=\\'-0.2\\'>Garena</text></svg>';">`
            },
            {
                id: 'vcoin',
                name: 'VCOIN',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="vcoin.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 132 50" class="w-full h-9">
                    <text x="12" y="34" font-family="Inter, sans-serif" font-weight="900" font-size="25" fill="#1f2937">VC</text>
                    <!-- Chữ O là vòng tròn cam có bàn tay trắng trỏ lên -->
                    <circle cx="67" cy="25" r="14" fill="#f37021"/>
                    <path d="M66.2 15.8a1.9 1.9 0 0 1 1.9 1.9v6.6h1.2c1.2 0 2.1.9 2.1 2.1v3.4c0 2.8-2.2 5-5 5h-1.7c-2.1 0-3.9-1.3-4.6-3.2l-1.5-3.9c-.3-.8.1-1.7.9-2 .7-.3 1.5 0 1.9.7l.9 1.5V17.7a1.9 1.9 0 0 1 1.9-1.9z" fill="#ffffff"/>
                    <text x="85" y="34" font-family="Inter, sans-serif" font-weight="900" font-size="25" fill="#1f2937">IN</text>
                </svg>`
            },
            {
                id: 'zing',
                name: 'Zing',
                category: 'game',
                discount: 3,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="zing.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 124 54" class="w-full h-10">
                    <!-- Viền trắng/xám dày ngoài cùng -->
                    <g font-family="Inter, sans-serif" font-weight="900" font-size="34" text-anchor="middle" stroke-linejoin="round" paint-order="stroke">
                        <text x="27" y="39" fill="#00a8e8" stroke="#d1d5db" stroke-width="6">Z</text>
                        <text x="50" y="39" fill="#f97316" stroke="#d1d5db" stroke-width="6">i</text>
                        <text x="70" y="39" fill="#22c55e" stroke="#d1d5db" stroke-width="6">n</text>
                        <text x="95" y="39" fill="#ec4899" stroke="#d1d5db" stroke-width="6">g</text>
                        <!-- Lớp viền trắng sắc nét bên trong -->
                        <text x="27" y="39" fill="#00a8e8" stroke="#ffffff" stroke-width="3">Z</text>
                        <text x="50" y="39" fill="#f97316" stroke="#ffffff" stroke-width="3">i</text>
                        <text x="70" y="39" fill="#22c55e" stroke="#ffffff" stroke-width="3">n</text>
                        <text x="95" y="39" fill="#ec4899" stroke="#ffffff" stroke-width="3">g</text>
                    </g>
                </svg>`
            },
            {
                id: 'kulgame',
                name: 'kul GAME',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="kulgame.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 138 48" class="w-full h-9">
                    <text x="32" y="31" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-size="22" fill="#ff6600" stroke="#ffffff" stroke-width="3" stroke-linejoin="round" paint-order="stroke" transform="rotate(-4 32 24)">kul</text>
                    <rect x="57" y="12" width="72" height="24" rx="6" fill="#ff6600"/>
                    <text x="93" y="29.5" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-style="italic" font-size="16" fill="#ffffff" letter-spacing="0.4">GAME</text>
                </svg>`
            },
            {
                id: 'scoin',
                name: 'Scoin',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="scoin.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 132 50" class="w-full h-9">
                    <circle cx="31" cy="25" r="17" fill="#f5a623"/>
                    <text x="31" y="33" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-size="24" fill="#ffffff">$</text>
                    <text x="55" y="34" font-family="Inter, sans-serif" font-weight="800" font-size="25" fill="#4b5563" letter-spacing="-0.5">coin</text>
                </svg>`
            },
            {
                id: 'sohacoin',
                name: 'SOHACOIN',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="sohacoin.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 144 44" class="w-full h-8">
                    <text x="72" y="28" text-anchor="middle" font-family="'Courier New', monospace" font-weight="900" font-size="17" fill="#143d2b" letter-spacing="1.8">SOHACOIN</text>
                </svg>`
            },
            {
                id: 'funcard',
                name: 'funcard',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="funcard.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 138 48" class="w-full h-9">
                    <!-- Biểu tượng xoáy tròn cam -->
                    <circle cx="23" cy="24" r="12" fill="none" stroke="#f04e23" stroke-width="4.2"/>
                    <path d="M23 16c4.4 0 8 3.6 8 8 0 3.2-1.9 6-4.7 7.2" fill="none" stroke="#ff7a45" stroke-width="2.6" stroke-linecap="round"/>
                    <circle cx="23" cy="24" r="4.5" fill="#f04e23"/>
                    <text x="42" y="31" font-family="Georgia, 'Times New Roman', serif" font-weight="700" font-size="22" fill="#111827">funcard</text>
                </svg>`
            },
            {
                id: 'gosu',
                name: 'GOSU',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="gosu.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 132 48" class="w-full h-9">
                    <circle cx="26" cy="24" r="14" fill="#f37021"/>
                    <text x="26" y="30.5" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-size="18" fill="#ffffff">G</text>
                    <text x="46" y="32" font-family="Inter, sans-serif" font-weight="900" font-size="23" fill="#f37021" letter-spacing="0.4">GOSU</text>
                </svg>`
            },
            {
                id: 'appota',
                name: 'APPOTA CARD',
                category: 'game',
                discount: 0,
                pinLen: 12,
                serialLen: 12,
                // Thay bằng: `<img src="appota.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 124 66" class="w-full h-11">
                    <!-- Khiên xanh dương + dải cam hình cánh buồm/chữ F -->
                    <path d="M62 5l18 6.5V27c0 10.8-7.4 19.6-18 23-10.6-3.4-18-12.2-18-23V11.5L62 5z" fill="#0072ce"/>
                    <path d="M62 49c8.6-2.9 14.8-9.7 16.5-18.3L62 41.5V49z" fill="#f37021"/>
                    <!-- Chữ F/cánh buồm trắng -->
                    <path d="M54 15h17l-3.5 6.5H60v5h6.5L64 32.5h-4v7.5h-6V15z" fill="#ffffff"/>
                    <text x="62" y="61" text-anchor="middle" font-family="Inter, sans-serif" font-weight="800" font-size="10.5" fill="#0072ce" letter-spacing="0.5">APPOTA CARD</text>
                </svg>`
            },
            {
                id: 'googleplay',
                name: 'Google Play',
                category: 'game',
                discount: 0,
                pinLen: 16,
                serialLen: 12,
                // Thay bằng: `<img src="googleplay.png" class="h-9 object-contain">` nếu có file ảnh riêng
                logoHtml: `<svg viewBox="0 0 114 64" class="w-full h-11">
                    <g transform="translate(40, 6)">
                        <path fill="#4285F4" d="M2 1.8c-.5.5-.8 1.2-.8 2.2v28c0 1 .3 1.7.8 2.2l.1.1L17.8 18.6v-.4L2.1 1.7 2 1.8z"/>
                        <path fill="#34A853" d="M23 23.8l-5.2-5.2v-.4L23 13l.1.1 6.2 3.5c1.8 1 1.8 2.6 0 3.6L23.1 23.7l-.1.1z"/>
                        <path fill="#FBBC05" d="M23.1 23.7L17.8 18.4 2 34.2c.6.6 1.6.7 2.8 0l18.3-10.5z"/>
                        <path fill="#EA4335" d="M23.1 13.1L4.8 2.6C3.6 1.9 2.6 2 2 2.6l15.8 15.8 5.3-5.3z"/>
                    </g>
                    <text x="57" y="57" text-anchor="middle" font-family="Inter, sans-serif" font-weight="600" font-size="10.5" fill="#4b5563">Google Play</text>
                </svg>`
            }
        ];

        // Mảng 4 thẻ điện thoại
        const telcoCards = [
            {
                id: 'viettel',
                name: 'Viettel',
                category: 'telco',
                discount: 2,
                pinLen: 15,
                serialLen: 14,
                logoHtml: `<svg viewBox="0 0 120 42" class="w-full h-8">
                    <text x="60" y="29" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-style="italic" font-size="24" fill="#ee0033" letter-spacing="-0.5">viettel</text>
                </svg>`
            },
            {
                id: 'vinaphone',
                name: 'Vinaphone',
                category: 'telco',
                discount: 3,
                pinLen: 14,
                serialLen: 14,
                logoHtml: `<svg viewBox="0 0 130 42" class="w-full h-8">
                    <text x="65" y="28" text-anchor="middle" font-family="Inter, sans-serif" font-weight="800" font-size="20" fill="#0082c8" letter-spacing="-0.4">vinaphone</text>
                </svg>`
            },
            {
                id: 'mobifone',
                name: 'Mobifone',
                category: 'telco',
                discount: 3,
                pinLen: 12,
                serialLen: 15,
                logoHtml: `<svg viewBox="0 0 130 42" class="w-full h-8">
                    <text x="65" y="28" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-size="20" letter-spacing="-0.4">
                        <tspan fill="#0055a5">Mobi</tspan><tspan fill="#e31837">Fone</tspan>
                    </text>
                </svg>`
            },
            {
                id: 'vietnamobile',
                name: 'Vietnamobile',
                category: 'telco',
                discount: 0,
                pinLen: 12,
                serialLen: 16,
                logoHtml: `<svg viewBox="0 0 140 42" class="w-full h-8">
                    <text x="70" y="27" text-anchor="middle" font-family="Inter, sans-serif" font-weight="900" font-size="16.5" fill="#f37021" letter-spacing="-0.3">Vietnamobile</text>
                </svg>`
            }
        ];

        const ALL_PROVIDERS = [...gameCards, ...telcoCards];
        const DENOMINATIONS = [10000, 20000, 50000, 100000, 200000, 500000, 1000000];
        const STORAGE_HISTORY = 'zalopay_card_history_v4';

        let state = {
            activeTab: 'all', // 'all' | 'game' | 'telco'
            selectedProviderId: 'garena',
            selectedDenom: 10000,
            quantity: 1,
            paymentMethod: 'Zalopay',
            history: [],
            latestPurchased: []
        };

        // Helpers
        function formatVND(n) { return n.toLocaleString('vi-VN') + 'đ'; }
        function randomDigits(len) {
            let s = '';
            for (let i = 0; i < len; i++) s += Math.floor(Math.random() * 10);
            return s;
        }
        function getSelectedProvider() {
            return ALL_PROVIDERS.find(p => p.id === state.selectedProviderId) || gameCards[0];
        }

        // localStorage
        function loadHistory() {
            try {
                const raw = localStorage.getItem(STORAGE_HISTORY);
                if (raw) state.history = JSON.parse(raw);
            } catch (e) {}
        }
        function saveHistory() {
            try {
                localStorage.setItem(STORAGE_HISTORY, JSON.stringify(state.history));
            } catch (e) {}
        }

        // Toast
        let toastTimer;
        function showToast(msg, isError = false) {
            const el = document.getElementById('toast');
            document.getElementById('toastText').textContent = msg;
            document.getElementById('toastIcon').className = isError
                ? 'fa-solid fa-circle-exclamation text-red-400'
                : 'fa-solid fa-circle-check text-emerald-400';
            el.classList.remove('hidden', 'toast-show');
            void el.offsetWidth;
            el.classList.add('toast-show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => el.classList.add('hidden'), 2600);
        }

        // Copy helper (iFrame safe)
        function copyText(text, label = 'mã') {
            try {
                const inp = document.createElement('input');
                inp.value = text;
                document.body.appendChild(inp);
                inp.select();
                document.execCommand('copy');
                document.body.removeChild(inp);
                showToast(`Đã copy ${label}: ${text}`);
            } catch (e) {
                showToast('Không thể sao chép tự động', true);
            }
        }

        function updateHistoryBadge() {
            document.getElementById('historyBadge').textContent = state.history.length;
        }

        // Tabs
        function setActiveTab(tab) {
            state.activeTab = tab;
            ['all', 'game', 'telco'].forEach(t => {
                document.getElementById(`tab-${t}`).classList.toggle('active', t === tab);
            });
            renderProviders();
        }

        // Render danh sách thẻ
        function renderProviders() {
            const q = document.getElementById('searchInput').value.trim().toLowerCase();
            document.getElementById('clearSearchBtn').classList.toggle('hidden', q.length === 0);

            const showGames = state.activeTab === 'all' || state.activeTab === 'game';
            const showTelcos = state.activeTab === 'all' || state.activeTab === 'telco';

            const games = showGames ? gameCards.filter(p => p.name.toLowerCase().includes(q) || p.id.includes(q)) : [];
            const telcos = showTelcos ? telcoCards.filter(p => p.name.toLowerCase().includes(q) || p.id.includes(q)) : [];

            const cardHtml = p => {
                const selected = p.id === state.selectedProviderId;
                const badge = p.discount > 0
                    ? `<span class="absolute -top-2 -right-1.5 bg-[#e11d48] text-white text-[10px] font-bold px-1.5 py-0.5 rounded-md shadow-sm z-10">-${p.discount}%</span>`
                    : '';
                return `<button type="button" onclick="selectProvider('${p.id}')" class="provider-card ${selected ? 'selected' : ''} relative h-[70px] flex items-center justify-center px-2 py-1.5 focus:outline-none">
                    ${badge}
                    ${p.logoHtml}
                </button>`;
            };

            const gameSection = document.getElementById('gameSection');
            const telcoSection = document.getElementById('telcoSection');

            gameSection.classList.toggle('hidden', !showGames || games.length === 0);
            telcoSection.classList.toggle('hidden', !showTelcos || telcos.length === 0);
            telcoSection.classList.toggle('mt-5', showGames && games.length > 0);
            telcoSection.classList.toggle('pt-4', showGames && games.length > 0);
            telcoSection.classList.toggle('border-t', showGames && games.length > 0);

            document.getElementById('gameProvidersGrid').innerHTML = games.map(cardHtml).join('');
            document.getElementById('telcoProvidersGrid').innerHTML = telcos.map(cardHtml).join('');
            document.getElementById('noResults').classList.toggle('hidden', games.length + telcos.length > 0);
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            renderProviders();
        }
        function selectProvider(id) {
            state.selectedProviderId = id;
            renderProviders();
            renderDenominations();
            updateSummary();
        }

        // Render mệnh giá
        function renderDenominations() {
            const p = getSelectedProvider();
            document.getElementById('denominationsGrid').innerHTML = DENOMINATIONS.map(d => {
                const selected = d === state.selectedDenom;
                const salePrice = Math.round(d * (1 - p.discount / 100));
                return `<button type="button" onclick="selectDenom(${d})" class="denom-card ${selected ? 'selected' : ''} p-3 text-left focus:outline-none">
                    <div class="text-[15px] font-extrabold ${selected ? 'text-[#0052cc]' : 'text-gray-900'} text-center">${formatVND(d)}</div>
                    <div class="flex items-center justify-between text-[11px] mt-1.5 pt-1 border-t border-gray-100">
                        <span class="text-gray-500">Giá bán:</span>
                        <span class="font-bold text-[#00a650]">${formatVND(salePrice)}</span>
                    </div>
                </button>`;
            }).join('');
        }
        function selectDenom(d) {
            state.selectedDenom = d;
            renderDenominations();
            updateSummary();
        }

        function changeQuantity(delta) {
            const next = state.quantity + delta;
            if (next >= 1 && next <= 10) {
                state.quantity = next;
                updateSummary();
            } else if (next > 10) {
                showToast('Tối đa 10 thẻ mỗi lần mua', true);
            }
        }
        function selectPaymentMethod(method) {
            state.paymentMethod = method;
            updateSummary();
        }

        function updateSummary() {
            const p = getSelectedProvider();
            const subtotal = state.selectedDenom * state.quantity;
            const discountAmount = Math.round(subtotal * (p.discount / 100));
            const total = subtotal - discountAmount;
            const email = document.getElementById('emailInput').value.trim();

            document.getElementById('summaryProvider').textContent = p.name;
            document.getElementById('summaryDenom').textContent = formatVND(state.selectedDenom);
            document.getElementById('summaryQty').textContent = state.quantity;
            document.getElementById('summaryDiscount').textContent = discountAmount > 0 ? `-${formatVND(discountAmount)}` : '0đ';
            document.getElementById('summaryMethod').textContent = state.paymentMethod;
            document.getElementById('summaryTotal').textContent = formatVND(total);
            document.getElementById('summaryEmail').textContent = email || 'Chưa nhập';

            return { provider: p, subtotal, discountAmount, total, email };
        }

        // Bấm Thanh toán -> Loading 1 giây -> Hiện kết quả
        function startPayment() {
            const { provider, total } = updateSummary();
            document.getElementById('loadingModal').classList.remove('hidden');

            setTimeout(() => {
                document.getElementById('loadingModal').classList.add('hidden');

                const now = new Date().toLocaleString('vi-VN');
                const unitPrice = Math.round(total / state.quantity);
                const purchased = [];

                for (let i = 0; i < state.quantity; i++) {
                    const card = {
                        id: 'ZP_' + Date.now() + '_' + i,
                        providerName: provider.name,
                        denomination: state.selectedDenom,
                        paidAmount: unitPrice,
                        serial: randomDigits(provider.serialLen),
                        pin: randomDigits(provider.pinLen),
                        createdAt: now,
                        method: state.paymentMethod
                    };
                    purchased.push(card);
                    state.history.unshift(card);
                }

                state.latestPurchased = purchased;
                saveHistory();
                updateHistoryBadge();

                document.getElementById('resultSub').textContent =
                    `${purchased.length} thẻ ${provider.name} ${formatVND(state.selectedDenom)} • Tổng thanh toán: ${formatVND(total)}`;
                document.getElementById('resultCardsList').innerHTML = purchased.map(renderCardBox).join('');
                document.getElementById('resultModal').classList.remove('hidden');
            }, 1000);
        }

        function renderCardBox(card) {
            return `<div class="bg-white rounded-xl border border-gray-200 p-3.5 shadow-sm">
                <div class="flex items-center justify-between pb-2 mb-2.5 border-b border-dashed border-gray-200">
                    <div class="flex items-center gap-2">
                        <span class="px-2 py-0.5 rounded bg-blue-50 text-[#0052cc] font-bold text-[11px]">${card.providerName}</span>
                        <span class="font-extrabold text-gray-900 text-[14px]">${formatVND(card.denomination)}</span>
                    </div>
                    <span class="text-[11px] text-gray-400">${card.createdAt}</span>
                </div>
                <div class="space-y-2 text-[13px]">
                    <div class="flex items-center justify-between bg-gray-50 px-3 py-2 rounded-lg">
                        <div>
                            <div class="text-[10px] text-gray-500">Số Seri</div>
                            <div class="font-mono font-bold text-gray-800">${card.serial}</div>
                        </div>
                        <button type="button" onclick="copyText('${card.serial}','Số Seri')" class="px-2.5 py-1 rounded bg-white border border-gray-200 text-[11px] font-semibold text-gray-700 hover:bg-gray-100">Copy</button>
                    </div>
                    <div class="flex items-center justify-between bg-blue-50/70 px-3 py-2 rounded-lg border border-blue-100">
                        <div>
                            <div class="text-[10px] text-[#0052cc] font-semibold">Mã thẻ (PIN)</div>
                            <div class="font-mono font-extrabold text-[#003d99] text-[14px] tracking-wider">${card.pin}</div>
                        </div>
                        <button type="button" onclick="copyText('${card.pin}','Mã thẻ')" class="px-2.5 py-1 rounded bg-[#0052cc] text-white text-[11px] font-semibold hover:bg-[#003d99]">Copy mã thẻ</button>
                    </div>
                </div>
            </div>`;
        }

        function copyAllLatestCards() {
            if (!state.latestPurchased.length) return;
            const text = state.latestPurchased
                .map((c, i) => `${i + 1}. ${c.providerName} ${formatVND(c.denomination)} | Seri: ${c.serial} | PIN: ${c.pin}`)
                .join(' || ');
            copyText(text, 'tất cả thẻ');
        }

        // Lịch sử mua thẻ
        function openHistoryModal() {
            const count = state.history.length;
            const saved = state.history.reduce((s, c) => s + (c.paidAmount || c.denomination), 0);
            document.getElementById('statCount').textContent = `${count} thẻ`;
            document.getElementById('statSaved').textContent = formatVND(saved);
            const list = document.getElementById('historyList');
            list.innerHTML = count === 0
                ? `<div class="text-center py-10 text-gray-400 text-sm"><i class="fa-solid fa-box-open text-3xl mb-2 text-gray-300"></i><p>Chưa có giao dịch nào.</p></div>`
                : state.history.map(renderCardBox).join('');
            document.getElementById('historyModal').classList.remove('hidden');
        }
        function clearHistory() {
            if (!state.history.length) return showToast('Lịch sử đang trống!', true);
            state.history = [];
            saveHistory();
            updateHistoryBadge();
            openHistoryModal();
            showToast('Đã xóa toàn bộ lịch sử mua thẻ.');
        }

        function showGuideToast() { showToast('Chọn loại thẻ, mệnh giá và phương thức thanh toán rồi bấm Thanh toán.'); }
        function showFaqToast() { showToast('Mã thẻ và số Seri sẽ hiển thị ngay sau khi thanh toán hoàn tất.'); }

        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }
        ['resultModal', 'historyModal'].forEach(id => {
            document.getElementById(id).addEventListener('click', e => {
                if (e.target.id === id) closeModal(id);
            });
        });

        window.onload = function() {
            loadHistory();
            updateHistoryBadge();
            renderProviders();
            renderDenominations();
            updateSummary();
        };
    </script>
</body>
</html>
