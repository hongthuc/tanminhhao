<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV TM DV QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO | tanminhhao.com</title>
    <meta name="description" content="CÔNG TY TNHH MTV THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO tại 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng. Chuyên thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu, khắc dấu chuyên nghiệp. Hotline: 0934.404.345.">

    <!-- Meta Open Graph & Thumbnail chia sẻ liên kết trang web (sử dụng ảnh logo công ty) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="tanminhhao.com">
    <meta property="og:url" content="https://tanminhhao.com/">
    <meta property="og:title" content="QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO | Thi Công Bảng Hiệu Đà Nẵng">
    <meta property="og:description" content="Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn, LED ma trận, Mặt dựng Alu và Khắc dấu lấy ngay tại 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng. Hotline: 0934.404.345.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu">
    <meta property="og:image:alt" content="Logo Công ty Quảng Cáo - Khắc Dấu Tân Minh Hào">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO | tanminhhao.com">
    <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo, mặt dựng Alu, đèn LED, khắc dấu uy tín tại Đà Nẵng - Hotline 0934.404.345.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w200">

    <!-- Google Fonts: Inter chuẩn hiện đại & dễ đọc -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#C81E24',      // Đỏ thương hiệu quảng cáo - khắc dấu
                            primaryDark: '#9E1419',  // Đỏ đậm hover
                            navy: '#0F2A56',         // Xanh navy đậm đồng bộ logo
                            navyLight: '#1B3F7A',
                            gold: '#E5A922',         // Vàng nhấn sang trọng
                            softBg: '#F6F7F9',
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh chuẩn giao diện Flatsome & chống tràn viền tuyệt đối -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            width: 100%;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #FFFFFF;
            color: #222222;
            margin: 0;
            padding: 0;
            width: 100%;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang chuẩn 98% kích thước màn hình trên máy tính, tối ưu không tràn viền */
        .tmh-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .tmh-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUẨN KÍCH THƯỚC:
           - Điện thoại: Tỉ lệ 300 x 250 px (6:5)
           - Máy tính: Tỉ lệ 1920 x 1000 px
           Đảm bảo 2 banner kích thước bằng nhau, chữ nằm trọn bên trong
        ========================================================= */
        .banner-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #0F2A56;
            border-radius: 10px;
            /* Trên điện thoại chuẩn tỉ lệ 300 x 250 px */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .banner-slider-wrapper {
                /* Trên máy tính chuẩn tỉ lệ 1920 x 1000 px */
                aspect-ratio: 1920 / 1000;
            }
        }

        .banner-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .banner-slide-item {
            position: relative;
            min-width: 100%;
            width: 100%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* =========================================================
           TIÊU ĐỀ DANH MỤC CHUẨN FLATSOME (NHỎ GỌN, DỄ LÀM UX BUILDER)
        ========================================================= */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            width: 100%;
            margin-bottom: 14px;
            border-bottom: 2px solid #EAECEF;
            padding-bottom: 8px;
        }

        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            font-weight: 700;
            text-transform: uppercase;
            color: #0F2A56;
            letter-spacing: 0.02em;
            line-height: 1.3;
        }

        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: #C81E24;
        }

        /* Dropdown menu máy tính chuẩn Flatsome */
        .nav-item-dropdown {
            position: relative;
        }

        .nav-dropdown-panel {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }

        .nav-item-dropdown:hover .nav-dropdown-panel,
        .nav-item-dropdown:focus-within .nav-dropdown-panel {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Thẻ sản phẩm Flatsome & Badge % giảm giá góc trái trên */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #ECEEF2;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .flatsome-product-card:hover {
            box-shadow: 0 8px 22px rgba(15, 42, 86, 0.10);
            border-color: #D5DCE6;
            transform: translateY(-2px);
        }

        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #C81E24;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 9999px;
            box-shadow: 0 2px 6px rgba(200, 30, 36, 0.35);
        }

        /* Ẩn thanh cuộn nhưng vẫn cho phép vuốt mượt trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi bật */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 30, 36, 0.55); }
            70% { box-shadow: 0 0 0 11px rgba(200, 30, 36, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 30, 36, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800 pb-16 sm:pb-0">

    <!-- =========================================================
         HEADER 2 HÀNG CHUẨN FLATSOME:
         - Hàng trên: Logo gọn nhỏ + Ô tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền)
         - Hàng dưới: Danh mục sản phẩm/trang web nằm gọn 1 hàng trên máy tính
    ========================================================= -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="tmh-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4 w-full">
                <!-- Nút Menu Mobile + Logo công ty chỉnh gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button
                        type="button"
                        id="mobileMenuBtn"
                        aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 transition"
                    >
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            src="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w400"
                            alt="Logo Quảng Cáo Khắc Dấu Tân Minh Hào"
                            class="h-9 sm:h-11 md:h-12 w-auto max-w-[125px] sm:max-w-[155px] object-contain rounded"
                            onerror="handleImgError(this, '1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu', 'TAN MINH HAO')"
                        >
                        <div class="hidden xl:flex flex-col leading-tight">
                            <span class="text-[13px] font-extrabold text-brand-navy tracking-tight uppercase">TÂN MINH HÀO</span>
                            <span class="text-[10.5px] font-semibold text-brand-primary uppercase">Quảng Cáo - Khắc Dấu</span>
                        </div>
                    </a>
                </div>

                <!-- Ô Tìm kiếm sản phẩm / dịch vụ (Chính giữa hàng trên) -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3">
                    <div class="relative flex items-center w-full">
                        <input
                            type="text"
                            id="searchInput"
                            placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
                            class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-navy focus:bg-white transition"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary hover:bg-brand-primaryDark text-white flex items-center justify-center transition"
                        >
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng (Bên phải hàng trên) -->
                <div class="flex items-center shrink-0">
                    <button
                        type="button"
                        id="openCartBtn"
                        aria-label="Mở giỏ hàng"
                        class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-slate-200 bg-slate-50 hover:bg-brand-navy hover:text-white hover:border-brand-navy text-brand-navy transition text-xs sm:text-sm font-semibold"
                    >
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-brand-primary text-white">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: THANH DANH MỤC (Viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng trên máy tính) -->
        <nav class="hidden lg:block bg-brand-navy text-white border-t border-brand-navyLight w-full">
            <div class="tmh-container">
                <ul class="flex items-center justify-center flex-nowrap gap-3 xl:gap-6 h-10">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="inline-flex items-center h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="inline-flex items-center h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            GIỚI THIỆU
                        </a>
                    </li>

                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#dich-vu" class="inline-flex items-center gap-1 h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-panel absolute left-1/2 -translate-x-1/2 top-full pt-1 z-50 w-[780px] xl:w-[880px]">
                            <div class="bg-white text-slate-800 rounded-xl shadow-2xl border border-slate-200 p-4 grid grid-cols-3 gap-4">
                                <div>
                                    <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-100 pb-1.5 mb-2 hover:underline">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">• Chữ nổi Inox (vàng gương, đồng...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">• Chữ nổi Alu</a></li>
                                    </ul>
                                    <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-100 pb-1.5 mt-4 mb-2 hover:underline">Mặt dựng & Nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">• Tranh dán tường, decal kính</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-100 pb-1.5 mb-2 hover:underline">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">• Hộp đèn LED vẫy</a></li>
                                    </ul>
                                    <a href="#cat-led" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-100 pb-1.5 mt-4 mb-2 hover:underline">Đèn LED & Điện tử</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-led" class="hover:text-brand-primary block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-led" class="hover:text-brand-primary block">• Đèn LED Neon Sign nghệ thuật</a></li>
                                        <li><a href="#cat-led" class="hover:text-brand-primary block">• Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-100 pb-1.5 mb-2 hover:underline">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                    <div class="mt-4 p-3 rounded-lg bg-slate-50 border border-slate-200">
                                        <p class="text-[11px] font-semibold text-brand-navy">Tư vấn & Khảo sát tận nơi Đà Nẵng</p>
                                        <p class="text-[11px] text-slate-500 mt-0.5">Thiết kế 2D/3D miễn phí khi thi công trọn gói.</p>
                                        <a href="#bao-gia-form" class="inline-block mt-2 text-[11px] font-bold text-brand-primary hover:underline">Gửi yêu cầu báo giá →</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#du-an" class="inline-flex items-center gap-1 h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-panel absolute left-0 top-full pt-1 z-50 w-64">
                            <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-2 text-xs">
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-primary font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-primary font-medium">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-primary font-medium">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-primary font-medium">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="inline-flex items-center h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            BẢNG GIÁ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="inline-flex items-center h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            TIN TỨC
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="inline-flex items-center h-10 px-2 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Vuốt ngang mượt, không tràn viền) -->
        <div class="lg:hidden bg-brand-navy text-white border-t border-brand-navyLight w-full">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
                <a href="#trang-chu" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded bg-white/10 whitespace-nowrap">Trang chủ</a>
                <a href="#cat-chu-noi" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Chữ nổi</a>
                <a href="#cat-hop-den" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Hộp đèn</a>
                <a href="#cat-led" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Đèn LED</a>
                <a href="#cat-mat-dung" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Mặt dựng Alu</a>
                <a href="#cat-nganh-nghe" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Ngành nghề</a>
                <a href="#du-an" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Dự án</a>
                <a href="#bang-gia" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Tin tức</a>
                <a href="#lien-he" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-white/10 whitespace-nowrap">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU DRAWER TRÊN ĐIỆN THOẠI (Hiển thị đầy đủ danh mục cây)
    ========================================================= -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 z-50 bg-black/50 hidden opacity-0 transition-opacity duration-300"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 z-50 h-full w-[285px] max-w-[85vw] bg-white shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-navy text-white">
            <span class="text-xs font-bold uppercase tracking-wider">Danh mục Tân Minh Hào</span>
            <button type="button" id="closeMobileDrawerBtn" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-2.5 font-semibold text-brand-navy border-b border-slate-100">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-2.5 font-semibold text-brand-navy border-b border-slate-100">GIỚI THIỆU</a>

            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu('sub-dich-vu', this)" class="w-full flex items-center justify-between px-4 py-2.5 font-semibold text-brand-navy">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-dich-vu" class="hidden bg-slate-50 px-5 py-2 space-y-2 text-xs text-slate-700">
                    <a href="#cat-chu-noi" class="mobile-nav-link block py-1 font-semibold text-brand-primary">1. Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="mobile-nav-link block py-1 font-semibold text-brand-primary">2. Bảng hiệu hộp đèn</a>
                    <a href="#cat-led" class="mobile-nav-link block py-1 font-semibold text-brand-primary">3. Bảng hiệu đèn LED & Điện tử</a>
                    <a href="#cat-mat-dung" class="mobile-nav-link block py-1 font-semibold text-brand-primary">4. Mặt dựng & Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1 font-semibold text-brand-primary">5. Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu('sub-du-an', this)" class="w-full flex items-center justify-between px-4 py-2.5 font-semibold text-brand-navy">
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-du-an" class="hidden bg-slate-50 px-5 py-2 space-y-2 text-xs text-slate-700">
                    <a href="#du-an" class="mobile-nav-link block py-1">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an" class="mobile-nav-link block py-1">Hộp đèn / LED vẫy</a>
                    <a href="#du-an" class="mobile-nav-link block py-1">Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an" class="mobile-nav-link block py-1">Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-4 py-2.5 font-semibold text-brand-navy border-b border-slate-100">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-2.5 font-semibold text-brand-navy border-b border-slate-100">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-2.5 font-semibold text-brand-navy border-b border-slate-100">LIÊN HỆ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-navy">QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO</p>
            <p><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i> 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-primary mr-1"></i> 0934.404.345</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
    ========================================================= -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- 1. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (Desktop 1920x1000px | Mobile 300x250px) -->
        <section class="tmh-container pt-2.5 sm:pt-3 pb-4">
            <div class="banner-slider-wrapper shadow-md" id="heroSlider">
                <div class="banner-slides-track" id="bannerTrack">

                    <!-- SLIDE 1 -->
                    <div class="banner-slide-item">
                        <img
                            src="https://drive.google.com/thumbnail?id=15_T3RKhANB2pIANCvOwAN6H9alOUQRID&sz=w1600"
                            alt="Thi công bảng hiệu quảng cáo chuyên nghiệp Tân Minh Hào Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="handleImgError(this, '15_T3RKhANB2pIANCvOwAN6H9alOUQRID', 'QUANG CAO TAN MINH HAO')"
                        >
                        <!-- Lớp phủ chuyển sắc tăng độ tương phản để chữ luôn sắc nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#081A38]/92 via-[#0F2A56]/78 to-[#0F2A56]/45"></div>

                        <!-- Vùng nội dung chữ an toàn, cách xa viền banner ở cả mobile (300x250) và desktop (1920x1000) -->
                        <div class="relative z-10 w-full h-full flex items-center">
                            <div class="w-full px-7 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-16 xl:px-32">
                                <div class="max-w-full md:max-w-2xl lg:max-w-3xl">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3 drop-shadow">
                                        TANMINHHAO.COM • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-[17px] leading-[1.25] sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white uppercase tracking-tight drop-shadow-md">
                                        QUẢNG CÁO &amp; KHẮC DẤU TÂN MINH HÀO
                                    </h1>
                                    <p class="mt-2 sm:mt-4 text-[11px] leading-[1.4] sm:text-sm md:text-base lg:text-lg text-slate-100 font-normal drop-shadow max-w-2xl">
                                        Chuyên thiết kế &amp; thi công Bảng hiệu chữ nổi Mica - Inox, Hộp đèn, Đèn LED, Mặt dựng Alu và Khắc dấu lấy ngay uy tín tại Đà Nẵng.
                                    </p>
                                    <div class="mt-3 sm:mt-6 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-full bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                                            Nhận báo giá ngay
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/50 text-white font-semibold text-[11px] sm:text-sm lg:text-base transition">
                                            Xem mẫu bảng hiệu
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2 -->
                    <div class="banner-slide-item">
                        <img
                            src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1600"
                            alt="Xưởng sản xuất bảng hiệu chữ nổi, hộp đèn LED giá gốc Tân Minh Hào"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'XUONG GIA CONG BANG HIEU')"
                        >
                        <!-- Lớp phủ chuyển sắc tăng độ tương phản -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#5A0B10]/90 via-[#0F2A56]/82 to-[#0F2A56]/48"></div>

                        <!-- Vùng nội dung chữ an toàn, cách xa viền banner ở cả mobile (300x250) và desktop (1920x1000) -->
                        <div class="relative z-10 w-full h-full flex items-center">
                            <div class="w-full px-7 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-16 xl:px-32">
                                <div class="max-w-full md:max-w-2xl lg:max-w-3xl">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3 drop-shadow">
                                        XƯỞNG GIA CÔNG TRỰC TIẾP • GIÁ GỐC
                                    </p>
                                    <h2 class="text-[17px] leading-[1.25] sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white uppercase tracking-tight drop-shadow-md">
                                        THI CÔNG TRỌN GÓI SPA, CAFE, SHOWROOM
                                    </h2>
                                    <p class="mt-2 sm:mt-4 text-[11px] leading-[1.4] sm:text-sm md:text-base lg:text-lg text-slate-100 font-normal drop-shadow max-w-2xl">
                                        Khảo sát tận nơi miễn phí tại Đà Nẵng • Thi công đúng tiến độ • Bảo hành dài hạn tại 35 Đặng Thai Mai, Thanh Khê.
                                    </p>
                                    <div class="mt-3 sm:mt-6 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#du-an" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-full bg-brand-gold hover:bg-yellow-500 text-brand-navy font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                                            Xem dự án đã làm
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/50 text-white font-semibold text-[11px] sm:text-sm lg:text-base transition">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng Trái / Phải của Banner -->
                <button
                    type="button"
                    id="prevSlideBtn"
                    aria-label="Banner trước"
                    class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/65 text-white flex items-center justify-center transition"
                >
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button
                    type="button"
                    id="nextSlideBtn"
                    aria-label="Banner tiếp theo"
                    class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/65 text-white flex items-center justify-center transition"
                >
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ báo Slide -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="banner-dot w-6 h-2 rounded-full bg-white transition-all" data-slide="0" aria-label="Slide 1"></button>
                    <button type="button" class="banner-dot w-2 h-2 rounded-full bg-white/50 transition-all" data-slide="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </section>

        <!-- KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM (Chỉ hiện khi người dùng tìm kiếm) -->
        <section id="searchResultSection" class="tmh-container pb-6 hidden">
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 sm:p-5">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-sm sm:text-base font-bold text-brand-navy">
                        Kết quả tìm kiếm cho: <span id="searchKeywordLabel" class="text-brand-primary"></span>
                    </h2>
                    <button type="button" id="clearSearchBtn" class="text-xs font-semibold text-slate-600 hover:text-brand-primary underline">
                        Xóa tìm kiếm
                    </button>
                </div>
                <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
                <p id="searchEmptyMsg" class="hidden text-center text-sm text-slate-500 py-6">
                    Không tìm thấy sản phẩm phù hợp. Vui lòng liên hệ hotline 0934.404.345 để được tư vấn trực tiếp.
                </p>
            </div>
        </section>

        <!-- =========================================================
             2. DỊCH VỤ / LOẠI BẢNG HIỆU (5 DANH MỤC SẢN PHẨM CHUẨN FLATSOME)
             - Chia 2 cột trên điện thoại, 4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền / không thiếu chữ
             - Giá gốc gạch ngang + giá khuyến mãi + % giảm giá ở góc trái bên trên
        ========================================================= -->
        <section id="dich-vu" class="tmh-container py-3 sm:py-5 space-y-8 sm:space-y-10">

            <!-- NHÓM 1: BẢNG HIỆU CHỮ NỔI -->
            <div id="cat-chu-noi" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu chữ nổi</h2>
                    <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn ngay →</a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>

            <!-- NHÓM 2: BẢNG HIỆU HỘP ĐÈN -->
            <div id="cat-hop-den" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu hộp đèn</h2>
                    <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn ngay →</a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>

            <!-- NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
            <div id="cat-led" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu đèn LED &amp; Điện tử</h2>
                    <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn ngay →</a>
                </div>
                <div id="grid-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>

            <!-- NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
            <div id="cat-mat-dung" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Mặt dựng &amp; Trang trí nội ngoại thất</h2>
                    <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn ngay →</a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>

            <!-- NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ -->
            <div id="cat-nganh-nghe" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Dịch vụ theo ngành nghề</h2>
                    <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn ngay →</a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>

        </section>

        <!-- =========================================================
             3. DỰ ÁN ĐÃ LÀM (4 Công trình thực tế Tân Minh Hào)
        ========================================================= -->
        <section id="du-an" class="bg-brand-softBg py-7 sm:py-10 mt-4 scroll-mt-24">
            <div class="tmh-container">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Dự án đã làm</h2>
                    <span class="text-[11px] sm:text-xs text-slate-500">Công trình thực tế tại Đà Nẵng</span>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
            </div>
        </section>

        <!-- =========================================================
             4. BẢNG GIÁ THAM KHẢO (Dễ thiết kế lại bằng Block Table UX Builder)
        ========================================================= -->
        <section id="bang-gia" class="tmh-container py-7 sm:py-10 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Bảng giá thi công tham khảo</h2>
                <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline">Nhận báo giá chi tiết →</a>
            </div>
            <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
                <table class="w-full text-left border-collapse min-w-[560px]">
                    <thead>
                        <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                            <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách / Vật liệu</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold">Đơn giá tham khảo</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold text-center">Bảo hành</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-200 text-xs sm:text-sm bg-white">
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Chữ nổi Mica / Viền Inox</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Mica Đài Loan 2-5mm, LED hắt sáng chân hoặc mặt</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">950.000đ - 1.850.000đ / m²</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">12 - 24 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Chữ nổi Inox 304 vàng đồng</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Inox 304 chống gỉ, uốn nổi chân 3D tinh xảo</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">2.200.000đ - 3.600.000đ / m²</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">24 - 36 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Hộp đèn Hiflex / Mica hút nổi</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Khung sắt mạ kẽm, LED siêu sáng, bạt 3M / Mica hút nổi</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">650.000đ - 1.450.000đ / cái</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">12 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Ốp mặt dựng Alu (Aluminium)</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Tấm Alu Alcorest / Triều Chen dày 3mm, khung sắt vuông</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">580.000đ - 850.000đ / m²</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">24 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Biển LED ma trận / Neon Sign</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Module P10/P5 ngoài trời, Neon LED dẻo uốn nghệ thuật</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">1.200.000đ - 6.500.000đ / m²</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">12 - 24 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Khắc dấu tròn, dấu tên, chức danh</td>
                            <td class="py-3 px-3 sm:px-4 text-slate-600">Công nghệ khắc Laser sắc nét, cán dấu Shiny/Trodat chính hãng</td>
                            <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">80.000đ - 350.000đ / con</td>
                            <td class="py-3 px-3 sm:px-4 text-center text-slate-600">Bảo hành mặt dấu</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="mt-2.5 text-[11px] sm:text-xs text-slate-500 italic">
                * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và độ phức tạp thiết kế. Gọi ngay <strong>0934.404.345</strong> để được khảo sát đo đạc và báo giá chính xác miễn phí.
            </p>
        </section>

        <!-- =========================================================
             5. GIỚI THIỆU CÔNG TY (Sử dụng ảnh công ty thực tế)
        ========================================================= -->
        <section id="gioi-thieu" class="bg-brand-softBg py-7 sm:py-10 scroll-mt-24">
            <div class="tmh-container">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Giới thiệu về Tân Minh Hào</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-8 items-center bg-white p-4 sm:p-6 rounded-xl border border-slate-200 shadow-sm">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=15_T3RKhANB2pIANCvOwAN6H9alOUQRID&sz=w1000"
                                alt="Công ty TNHH MTV TM DV Quảng Cáo - Khắc Dấu Tân Minh Hào Đà Nẵng"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, '15_T3RKhANB2pIANCvOwAN6H9alOUQRID', 'CONG TY TAN MINH HAO')"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-extrabold text-brand-navy uppercase">
                            CÔNG TY TNHH MTV THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO
                        </h3>
                        <p>
                            Tọa lạc tại <strong>35 Đặng Thai Mai, Thanh Khê, Đà Nẵng</strong>, <strong>Quảng Cáo - Khắc Dấu Tân Minh Hào</strong> (MST: 0402214587) là đơn vị chuyên nghiệp trong lĩnh vực thiết kế, gia công và thi công trọn gói các loại bảng hiệu quảng cáo, mặt dựng Alu, hộp đèn, đèn LED điện tử và dịch vụ khắc dấu công nghệ Laser lấy ngay.
                        </p>
                        <p>
                            Với đội ngũ kỹ thuật viên tay nghề cao cùng hệ thống máy cắt CNC, Laser hiện đại sản xuất trực tiếp tại xưởng, chúng tôi cam kết mang đến giải pháp nhận diện thương hiệu thẩm mỹ cao, bền bỉ trước thời tiết miền Trung với mức chi phí tối ưu nhất.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2">
                            <div class="flex items-start gap-2 p-2.5 rounded-lg bg-slate-50 border border-slate-100">
                                <i class="fa-solid fa-circle-check text-brand-primary mt-0.5"></i>
                                <span>Khảo sát, tư vấn &amp; lên thiết kế 2D/3D tận nơi</span>
                            </div>
                            <div class="flex items-start gap-2 p-2.5 rounded-lg bg-slate-50 border border-slate-100">
                                <i class="fa-solid fa-circle-check text-brand-primary mt-0.5"></i>
                                <span>Gia công trực tiếp tại xưởng, giá gốc cạnh tranh</span>
                            </div>
                            <div class="flex items-start gap-2 p-2.5 rounded-lg bg-slate-50 border border-slate-100">
                                <i class="fa-solid fa-circle-check text-brand-primary mt-0.5"></i>
                                <span>Thi công đúng tiến độ, bảo hành rõ ràng</span>
                            </div>
                            <div class="flex items-start gap-2 p-2.5 rounded-lg bg-slate-50 border border-slate-100">
                                <i class="fa-solid fa-circle-check text-brand-primary mt-0.5"></i>
                                <span>Xuất hóa đơn VAT đầy đủ cho doanh nghiệp</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             6. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
        ========================================================= -->
        <section id="tin-tuc" class="tmh-container py-7 sm:py-10 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Tin tức &amp; Kiến thức quảng cáo</h2>
                <span class="text-[11px] sm:text-xs text-slate-500">Cập nhật mới nhất</span>
            </div>
            <div id="grid-tin-tuc" class="grid grid-cols-2 md:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-5"></div>
        </section>

        <!-- =========================================================
             7. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
        ========================================================= -->
        <section id="bao-gia-form" class="bg-brand-navy py-8 sm:py-10 scroll-mt-24">
            <div class="tmh-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 text-white space-y-3">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">Đăng ký tư vấn miễn phí</p>
                        <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold uppercase leading-tight">
                            GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH TRONG 15 PHÚT
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                            Để lại thông tin kích thước, hạng mục bảng hiệu hoặc nhu cầu khắc dấu của bạn. Đội ngũ kỹ thuật Tân Minh Hào sẽ liên hệ tư vấn chất liệu phù hợp và gửi báo giá chi tiết ngay.
                        </p>
                        <div class="pt-2 space-y-2 text-xs sm:text-sm text-slate-100">
                            <p><i class="fa-solid fa-phone-volume text-brand-gold w-5"></i> Hotline / Zalo: <a href="tel:0934404345" class="font-bold hover:underline">0934.404.345</a></p>
                            <p><i class="fa-solid fa-location-dot text-brand-gold w-5"></i> Địa chỉ: 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng</p>
                            <p><i class="fa-solid fa-globe text-brand-gold w-5"></i> Website: tanminhhao.com</p>
                        </div>
                    </div>

                    <div class="lg:col-span-7">
                        <form id="quoteRequestForm" class="bg-white rounded-xl p-4 sm:p-6 shadow-xl space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="qPhone" required placeholder="Ví dụ: 0934.404.345" class="w-full px-3 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ</label>
                                    <select id="qService" class="w-full px-3 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-navy">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED & Màn hình LED / Neon Sign">Bảng hiệu đèn LED &amp; Neon Sign</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty">Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty</option>
                                        <option value="Dịch vụ khắc dấu lấy ngay">Dịch vụ khắc dấu lấy ngay</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input type="text" id="qSize" placeholder="Ví dụ: Ngang 4m x Cao 1.2m" class="w-full px-3 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả chi tiết yêu cầu</label>
                                <textarea id="qNote" rows="3" placeholder="Nhập địa chỉ lắp đặt tại Đà Nẵng, chất liệu mong muốn hoặc yêu cầu thiết kế..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy"></textarea>
                            </div>
                            <button type="submit" class="w-full py-3 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-xs sm:text-sm uppercase tracking-wide shadow transition">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá ngay
                            </button>
                            <div id="quoteSuccessBox" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium">
                                <i class="fa-solid fa-circle-check mr-1.5"></i> Cảm ơn bạn đã gửi yêu cầu! Tân Minh Hào đã tiếp nhận thông tin và sẽ liên hệ tư vấn báo giá trong thời gian sớm nhất.
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             8. LIÊN HỆ: GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
        ========================================================= -->
        <section id="lien-he" class="tmh-container py-7 sm:py-10 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Liên hệ - Bản đồ &amp; Fanpage Facebook</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột Google Maps (35 Đặng Thai Mai, Thanh Khê, Đà Nẵng) -->
                <div class="lg:col-span-7 flex flex-col bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <i class="fa-solid fa-map-location-dot text-brand-primary shrink-0"></i>
                            <span class="text-xs sm:text-sm font-bold text-brand-navy truncate">Bản đồ: 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng</span>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=35+Đặng+Thai+Mai,+Thanh+Khê,+Đà+Nẵng" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline shrink-0">
                            Mở Maps →
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[360px] bg-slate-100">
                        <iframe
                            title="Bản đồ Công ty Quảng Cáo Khắc Dấu Tân Minh Hào"
                            src="https://maps.google.com/maps?q=35+%C4%90%E1%BA%B7ng+Thai+Mai,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>

                <!-- Cột Fanpage Facebook chính thức ngoài trang chủ -->
                <div class="lg:col-span-5 flex flex-col bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <i class="fa-brands fa-facebook text-[#1877F2] text-base shrink-0"></i>
                            <span class="text-xs sm:text-sm font-bold text-brand-navy truncate">Fanpage Facebook chính thức</span>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100090619152134" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-[#1877F2] hover:underline shrink-0">
                            Theo dõi →
                        </a>
                    </div>

                    <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-3">
                        <!-- Khung nhúng Facebook Page Plugin chuẩn -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-100 bg-slate-50 flex justify-center">
                            <iframe
                                title="Fanpage Quảng Cáo Khắc Dấu Tân Minh Hào"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100090619152134&tabs=timeline&width=420&height=210&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="100%"
                                height="210"
                                style="border:none;overflow:hidden;max-width:100%;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                            ></iframe>
                        </div>

                        <!-- Thẻ liên kết trực tiếp Fanpage (hiển thị đẹp ngay cả khi trình duyệt chặn cookie bên thứ 3) -->
                        <div class="flex items-center gap-3 p-3 rounded-lg bg-[#F0F5FF] border border-blue-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w200"
                                alt="Logo Fanpage Tân Minh Hào"
                                class="w-12 h-12 rounded-lg object-contain bg-white p-1 border border-slate-200 shrink-0"
                                onerror="handleImgError(this, '1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu', 'TMH')"
                            >
                            <div class="min-w-0 flex-1">
                                <p class="text-xs font-bold text-brand-navy leading-snug">Quảng Cáo - Khắc Dấu Tân Minh Hào</p>
                                <p class="text-[11px] text-slate-600 mt-0.5">Xem hình ảnh thi công thực tế mới nhất mỗi ngày</p>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100090619152134" target="_blank" rel="noopener noreferrer" class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">
                                Truy cập
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG, ĐỒNG BỘ MÀU LOGO)
    ========================================================= -->
    <footer class="bg-[#0B1F40] text-slate-200 pt-8 pb-6 border-t-4 border-brand-primary w-full">
        <div class="tmh-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/10">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-block bg-white px-2.5 py-1.5 rounded-lg">
                        <img
                            src="https://drive.google.com/thumbnail?id=1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu&sz=w300"
                            alt="Logo Tân Minh Hào"
                            class="h-10 w-auto object-contain"
                            onerror="handleImgError(this, '1ZcF_gPLi38gTOC7VMbZkR_1ul9qEKIzu', 'TAN MINH HAO')"
                        >
                    </div>
                    <h3 class="text-xs font-bold text-white uppercase leading-relaxed">
                        CÔNG TY TNHH MTV THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO
                    </h3>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><i class="fa-solid fa-building text-brand-gold w-4"></i> MST: 0402214587</li>
                        <li><i class="fa-solid fa-location-dot text-brand-gold w-4"></i> 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-brand-gold w-4"></i> Hotline/Zalo: <a href="tel:0934404345" class="text-white font-semibold hover:underline">0934.404.345</a></li>
                        <li><i class="fa-solid fa-globe text-brand-gold w-4"></i> Website: tanminhhao.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ bảng hiệu -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider pb-2 mb-3 border-b border-white/15">Dịch vụ bảng hiệu</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#cat-chu-noi" class="hover:text-brand-gold transition">• Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-brand-gold transition">• Bảng hiệu hộp đèn Hiflex, Hút nổi</a></li>
                        <li><a href="#cat-led" class="hover:text-brand-gold transition">• Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-brand-gold transition">• Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-gold transition">• Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider pb-2 mb-3 border-b border-white/15">Liên kết nhanh</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#trang-chu" class="hover:text-brand-gold transition">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">• Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-brand-gold transition">• Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-brand-gold transition">• Bảng giá tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-brand-gold transition">• Tin tức &amp; Tư vấn</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-brand-gold transition">• Yêu cầu báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ & Thời gian làm việc -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider pb-2 mb-3 border-b border-white/15">Thời gian làm việc</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li>• Thứ 2 - Thứ 7: 07:30 - 18:00</li>
                        <li>• Chủ nhật: Hỗ trợ tư vấn qua Zalo / Hotline</li>
                        <li>• Khảo sát &amp; lắp đặt tận nơi toàn TP. Đà Nẵng</li>
                    </ul>
                    <div class="flex items-center gap-2.5 mt-4">
                        <a href="https://www.facebook.com/profile.php?id=100090619152134" target="_blank" rel="noopener noreferrer" aria-label="Facebook Tân Minh Hào" class="w-9 h-9 rounded-full bg-[#1877F2] hover:opacity-90 text-white flex items-center justify-center transition">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0934404345" target="_blank" rel="noopener noreferrer" aria-label="Zalo Tân Minh Hào" class="w-9 h-9 rounded-full bg-[#0068FF] hover:opacity-90 text-white flex items-center justify-center font-extrabold text-[11px] transition">
                            Zalo
                        </a>
                        <a href="tel:0934404345" aria-label="Gọi Hotline" class="w-9 h-9 rounded-full bg-brand-primary hover:opacity-90 text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
                <p>© 2026 <strong class="text-white">tanminhhao.com</strong> - Công ty TNHH MTV TM DV Quảng Cáo - Khắc Dấu Tân Minh Hào.</p>
                <p>35 Đặng Thai Mai, Thanh Khê, Đà Nẵng • Hotline: 0934.404.345</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
         - Trên máy tính & tablet: Cột nút nổi góc dưới bên phải
         - Trên điện thoại: Thanh liên hệ cố định dưới đáy màn hình dễ bấm
    ========================================================= -->
    <!-- Bản Máy tính / Tablet -->
    <div class="hidden sm:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
        <a href="https://zalo.me/0934404345" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <span class="font-extrabold text-xs bg-white text-[#0068FF] w-6 h-6 rounded-full flex items-center justify-center">Z</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100090619152134" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <i class="fa-brands fa-facebook-messenger text-base"></i>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>
        <a href="tel:0934404345" class="pulse-hotline flex items-center gap-2 bg-brand-primary hover:bg-brand-primaryDark text-white px-4 py-2.5 rounded-full shadow-xl transition">
            <i class="fa-solid fa-phone-volume text-sm"></i>
            <span class="text-xs font-extrabold whitespace-nowrap">0934.404.345</span>
        </a>
    </div>

    <!-- Bản Điện thoại (Thanh cố định đáy màn hình, cân đối 3 nút không tràn viền) -->
    <div class="sm:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-1.5">
        <div class="grid grid-cols-3 gap-1.5">
            <a href="tel:0934404345" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-primary text-white text-xs font-bold shadow-sm active:scale-95 transition">
                <i class="fa-solid fa-phone-volume"></i>
                <span>Hotline</span>
            </a>
            <a href="https://zalo.me/0934404345" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold shadow-sm active:scale-95 transition">
                <span class="font-extrabold text-[10px] bg-white text-[#0068FF] px-1 rounded">Zalo</span>
                <span>Chat Zalo</span>
            </a>
            <a href="https://www.facebook.com/profile.php?id=100090619152134" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold shadow-sm active:scale-95 transition">
                <i class="fa-brands fa-facebook"></i>
                <span>Facebook</span>
            </a>
        </div>
    </div>

    <!-- =========================================================
         GIỎ HÀNG TRƯỢT BÊN PHẢI (FLATSOME CART DRAWER)
    ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 z-50 bg-black/50 hidden opacity-0 transition-opacity duration-300"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 z-50 h-full w-[330px] max-w-[92vw] bg-white shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200 bg-brand-navy text-white">
            <h3 class="text-sm font-bold uppercase">Giỏ hàng &amp; Dự toán</h3>
            <button type="button" id="closeCartBtn" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cartTotalLabel" class="font-extrabold text-brand-primary text-base">0đ</span>
            </div>
            <button type="button" id="checkoutCartBtn" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-xs uppercase transition">
                Gửi đơn yêu cầu báo giá
            </button>
            <a href="https://zalo.me/0934404345" target="_blank" rel="noopener noreferrer" class="block w-full text-center py-2.5 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white font-bold text-xs uppercase transition">
                Tư vấn trực tiếp qua Zalo
            </a>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT / DỰ ÁN
    ========================================================= -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 bg-black/60 backdrop-blur-[2px]">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
            <button type="button" id="closeDetailModalBtn" aria-label="Đóng cửa sổ" class="sticky top-2 float-right mr-2 mt-2 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-slate-700 flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- TOAST THÔNG BÁO (Không dùng alert) -->
    <div id="toastBox" class="fixed top-20 right-4 z-50 hidden bg-brand-navy text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-gold max-w-[300px]"></div>

    <!-- =========================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, TIN TỨC, SLIDER 3S, GIỎ HÀNG
    ========================================================= -->
    <script>
        /**
         * Hàm tạo URL ảnh Google Drive tối ưu hiển thị ổn định
         * Kết hợp cơ chế fallback tự động 2 tầng khi tải ảnh
         */
        function getDriveImgUrl(id, size = 800) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        function handleImgError(imgEl, driveId, fallbackText) {
            try {
                const attempt = parseInt(imgEl.dataset.retry || '0', 10);
                if (attempt === 0) {
                    imgEl.dataset.retry = '1';
                    imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}`;
                } else if (attempt === 1) {
                    imgEl.dataset.retry = '2';
                    imgEl.src = `https://drive.google.com/uc?export=view&id=${driveId}`;
                } else {
                    imgEl.onerror = null;
                    const safeText = encodeURIComponent(fallbackText || 'Tan Minh Hao');
                    imgEl.src = `https://placehold.co/600x450/0F2A56/FFFFFF?text=${safeText}`;
                }
            } catch (e) {
                imgEl.onerror = null;
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + 'đ';
        }

        // =========================================================
        // 1. DỮ LIỆU 18 SẢN PHẨM CHUẨN DANH MỤC & ẢNH THỰC TẾ
        // =========================================================
        const PRODUCTS = [
            // --- Nhóm 1: Bảng hiệu chữ nổi ---
            {
                id: 'p1',
                category: 'chu-noi',
                subType: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1850000,
                price: 1550000,
                unit: '/m²',
                discount: 16,
                desc: 'Chữ nổi mặt Mica Đài Loan màu vàng kết hợp viền Inox vàng gương sang trọng, có tùy chọn gắn LED sáng mặt hoặc hắt chân nổi bật ban đêm.'
            },
            {
                id: 'p2',
                category: 'chu-noi',
                subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 2800000,
                price: 2380000,
                unit: '/m²',
                discount: 15,
                desc: 'Gia công từ chất liệu Inox 304 cao cấp chống oxy hóa tuyệt đối, bề mặt sáng bóng đẳng cấp, phù hợp bảng hiệu công ty, showroom, spa.'
            },
            {
                id: 'p3',
                category: 'chu-noi',
                subType: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1450000,
                price: 1250000,
                unit: '/m²',
                discount: 14,
                desc: 'Chữ nổi gia công bằng tôn mạ kẽm sơn tĩnh điện nhiều màu theo nhận diện thương hiệu, độ cứng cáp vượt trội cho bảng hiệu khổ lớn ngoài trời.'
            },
            {
                id: 'p4',
                category: 'chu-noi',
                subType: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1100000,
                price: 950000,
                unit: '/m²',
                discount: 14,
                desc: 'Chữ nổi Aluminium nhẹ, bền màu, chống chịu nắng mưa tốt, chi phí tiết kiệm, phù hợp cho cửa hàng, nhà xưởng và tòa nhà.'
            },

            // --- Nhóm 2: Bảng hiệu hộp đèn ---
            {
                id: 'p5',
                category: 'hop-den',
                subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 850000,
                price: 680000,
                unit: '/m²',
                discount: 20,
                desc: 'Khung sắt mạ kẽm chắc chắn, in bạt Hiflex / bạt 3M xuyên sáng sắc nét kết hợp hệ thống đèn LED chiếu sáng đều, tiết kiệm điện.'
            },
            {
                id: 'p6',
                category: 'hop-den',
                subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1450000,
                price: 1190000,
                unit: '/bộ',
                discount: 18,
                desc: 'Hộp đèn Mica hút nổi 2 mặt kích thước 40x60cm viền nhôm định hình sơn tĩnh điện, in UV sắc nét, tăng khả năng thu hút khách từ hai chiều.'
            },
            {
                id: 'p7',
                category: 'hop-den',
                subType: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1200000,
                price: 990000,
                unit: '/bộ',
                discount: 18,
                desc: 'Thiết kế siêu mỏng tinh tế dạng nắp hít hoặc nắp bật, ánh sáng LED thanh tỏa đều, dễ dàng thay thế hình ảnh menu cho quán trà sữa, spa, rạp phim.'
            },
            {
                id: 'p8',
                category: 'hop-den',
                subType: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1650000,
                price: 1390000,
                unit: '/bộ',
                discount: 16,
                desc: 'Biển LED vẫy 2 mặt hiệu ứng chớp nháy linh hoạt, cường độ sáng cao giúp cửa hàng cực kỳ nổi bật vào buổi tối.'
            },

            // --- Nhóm 3: Bảng hiệu đèn LED & Điện tử ---
            {
                id: 'p9',
                category: 'led',
                subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6800000,
                price: 5800000,
                unit: '/m²',
                discount: 15,
                desc: 'Bảng LED ma trận P10/P5 đơn sắc hoặc full color, thay đổi nội dung chạy chữ quảng cáo nhanh chóng qua điện thoại WiFi.'
            },
            {
                id: 'p10',
                category: 'led',
                subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1500000,
                price: 1250000,
                unit: '/bộ',
                discount: 17,
                desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon dẻo an toàn, nguồn 12V tiết kiệm điện, màu sắc rực rỡ cho quán cafe, bar, studio, shop.'
            },
            {
                id: 'p11',
                category: 'led',
                subType: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                price: 12500000,
                unit: '/m²',
                discount: 14,
                desc: 'Thi công màn hình LED indoor & outdoor độ phân giải cao, trình chiếu video sắc nét phục vụ hội trường, showroom và quảng cáo ngoài trời.'
            },

            // --- Nhóm 4: Mặt dựng & Trang trí nội ngoại thất ---
            {
                id: 'p12',
                category: 'mat-dung',
                subType: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 750000,
                price: 620000,
                unit: '/m²',
                discount: 17,
                desc: 'Ốp mặt dựng Aluminium phẳng đẹp, phay rãnh gấp góc chuẩn xác, chống thấm và cách nhiệt hiệu quả cho mặt tiền tòa nhà, showroom.'
            },
            {
                id: 'p13',
                category: 'mat-dung',
                subType: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                price: 1120000,
                unit: '/m²',
                discount: 17,
                desc: 'Cắt khắc hoa văn CNC tinh xảo trên tấm PVC Foam, MDF, Alu hoặc Mica, tạo điểm nhấn sang trọng cho văn phòng, phòng khách, spa.'
            },
            {
                id: 'p14',
                category: 'mat-dung',
                subType: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 380000,
                price: 310000,
                unit: '/m²',
                discount: 18,
                desc: 'In UV tranh dán tường 3D sắc nét, độ bền màu cao cùng dịch vụ dán decal mờ, decal logo kính văn phòng chuyên nghiệp.'
            },

            // --- Nhóm 5: Dịch vụ theo ngành nghề ---
            {
                id: 'p15',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6500000,
                price: 5490000,
                unit: '/trọn gói',
                discount: 16,
                desc: 'Thiết kế sang trọng tôn lên đẳng cấp ngành làm đẹp, kết hợp mặt dựng Alu/Lam sóng và chữ nổi Inox vàng gương phát sáng tinh tế.'
            },
            {
                id: 'p16',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 5200000,
                price: 4390000,
                unit: '/trọn gói',
                discount: 16,
                desc: 'Phong cách trẻ trung, thu hút ánh nhìn cả ngày lẫn đêm với chữ nổi đèn LED, hộp đèn hút nổi và đèn Neon Sign trang trí.'
            },
            {
                id: 'p17',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 5800000,
                price: 4890000,
                unit: '/trọn gói',
                discount: 16,
                desc: 'Thi công bảng hiệu mặt tiền ấn tượng cho shop quần áo, mỹ phẩm, showroom theo đúng bộ nhận diện thương hiệu.'
            },
            {
                id: 'p18',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 1200000,
                price: 950000,
                unit: '/bộ',
                discount: 21,
                desc: 'Gia công bảng tên công ty Mica, Inox ăn mòn, chữ nổi mặt tiền nhà xưởng và backdrop quầy lễ tân đúng quy chuẩn doanh nghiệp.'
            }
        ];

        // =========================================================
        // 2. DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM THỰC TẾ
        // =========================================================
        const PROJECTS = [
            {
                id: 'pr1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Thi công trọn gói mặt dựng Alu mặt tiền kết hợp chữ nổi Mica phát sáng rực rỡ, tạo nhận diện nổi bật cho Quán sữa chua cô Tây.'
            },
            {
                id: 'pr2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và lắp đặt hệ thống bảng hộp đèn, đèn LED vẫy chuẩn màu sắc nhận diện thương hiệu doanh nghiệp Hàn Quốc.'
            },
            {
                id: 'pr3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thi công vách backdrop quầy lễ tân văn phòng sang trọng kết hợp logo chữ nổi sắc nét, nâng tầm uy tín tiếp đón đối tác.'
            },
            {
                id: 'pr4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công chữ nổi nghệ thuật và hệ thống ánh sáng trang trí điểm nhấn ấn tượng, sắc sảo đến từng đường nét.'
            }
        ];

        // =========================================================
        // 3. DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
        // =========================================================
        const NEWS_POSTS = [
            {
                id: 'n1',
                title: 'Nên chọn chữ nổi Mica hay Inox 304 khi làm bảng hiệu tại Đà Nẵng?',
                date: '20/12/2026',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                excerpt: 'So sánh ưu nhược điểm, độ bền trước gió biển miền Trung và chi phí đầu tư giữa chữ nổi Mica và Inox 304.',
                content: 'Khí hậu ven biển Đà Nẵng đòi hỏi vật liệu bảng hiệu phải có độ bền cao, không gỉ sét và giữ màu lâu. Chữ nổi Inox 304 vàng đồng hay trắng gương mang lại vẻ sang trọng, tuổi thọ trên 5 năm; trong khi chữ nổi Mica Đài Loan đa dạng màu sắc, xuyên sáng tốt vào ban đêm với mức giá tiết kiệm hơn. Tùy theo phong cách ngành nghề và ngân sách, Tân Minh Hào sẽ tư vấn phương án kết hợp mặt Mica viền Inox tối ưu nhất.'
            },
            {
                id: 'n2',
                title: 'Kinh nghiệm làm bảng hiệu Spa và Quán Cafe thu hút khách hàng',
                date: '15/12/2026',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Bí quyết chọn tông màu, ánh sáng đèn LED và bố cục chữ nổi giúp mặt tiền Spa, quán Cafe nổi bật cả ngày lẫn đêm.',
                content: 'Đối với Spa và Quán Cafe, mặt tiền đẹp chính là yếu tố quyết định 60% ấn tượng ban đầu. Nên ưu tiên nền mặt dựng Alu hoặc lam sóng tông màu hài hòa, kết hợp chữ nổi sáng chân và thêm 1 hộp đèn hút nổi hoặc biển LED vẫy đặt vuông góc mặt đường để khách đi từ xa dễ dàng nhận diện.'
            },
            {
                id: 'n3',
                title: 'Quy trình ốp mặt dựng Alu và thi công bảng hiệu đúng kỹ thuật',
                date: '08/12/2026',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu 5 bước khảo sát, hàn khung sắt mạ kẽm, phay rãnh gấp Alu và bắn keo chống thấm chuẩn xưởng Tân Minh Hào.',
                content: 'Một mặt dựng Alu bền đẹp cần bắt đầu từ hệ khung xương sắt hộp mạ kẽm hàn đúng khẩu độ, đo đạc cắt phay góc tấm Alu chính xác bằng máy CNC, sử dụng keo chuyên dụng kết hợp silicon chống thấm đường ron kỹ lưỡng. Toàn bộ quá trình thi công tại Tân Minh Hào đều được nghiệm thu chặt chẽ và bảo hành dài hạn.'
            },
            {
                id: 'n4',
                title: 'Dịch vụ khắc dấu công ty, dấu tên lấy ngay tại Thanh Khê, Đà Nẵng',
                date: '02/12/2026',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                excerpt: 'Khắc dấu tròn doanh nghiệp, dấu chức danh, dấu hoàn công, dấu logo sắc nét bằng công nghệ Laser hiện đại.',
                content: 'Bên cạnh thi công bảng hiệu quảng cáo, Công ty Tân Minh Hào tại 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng cung cấp dịch vụ khắc dấu lấy ngay: dấu tròn công ty, dấu chức danh, dấu chữ ký, dấu mã số thuế, dấu đã thu tiền. Mặt dấu khắc Laser sắc nét, sử dụng cán dấu chính hãng bền bỉ, giao tận nơi nhanh chóng.'
            }
        ];

        // =========================================================
        // 4. HIỂN THỊ DANH SÁCH SẢN PHẨM CHUẨN FLATSOME
        // =========================================================
        function createProductCardHTML(item) {
            return `
                <article class="flatsome-product-card group">
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductDetail('${item.id}')">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img
                            src="${getDriveImgUrl(item.driveId, 700)}"
                            alt="${item.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                            onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] text-slate-400 uppercase tracking-wide mb-0.5 leading-tight">${item.subType}</p>
                            <h3
                                onclick="openProductDetail('${item.id}')"
                                class="text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug cursor-pointer break-words"
                            >
                                ${item.name}
                            </h3>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-100">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-[13px] sm:text-[14.5px] font-bold text-brand-primary">${formatVND(item.price)}<span class="text-[10.5px] font-normal text-slate-500">${item.unit}</span></span>
                            </div>
                            <div class="mt-2 flex items-center gap-1.5">
                                <button
                                    type="button"
                                    onclick="addToCart('${item.id}')"
                                    class="flex-1 py-1.5 px-2 rounded-md bg-brand-navy hover:bg-brand-primary text-white text-[11px] sm:text-xs font-semibold transition text-center"
                                >
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button
                                    type="button"
                                    onclick="openProductDetail('${item.id}')"
                                    aria-label="Xem nhanh ${item.name}"
                                    class="py-1.5 px-2.5 rounded-md border border-slate-200 hover:border-brand-navy text-slate-600 hover:text-brand-navy text-[11px] sm:text-xs transition"
                                >
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllSections() {
            const catMap = {
                'chu-noi': 'grid-chu-noi',
                'hop-den': 'grid-hop-den',
                'led': 'grid-led',
                'mat-dung': 'grid-mat-dung',
                'nganh-nghe': 'grid-nganh-nghe'
            };

            Object.keys(catMap).forEach(catKey => {
                const container = document.getElementById(catMap[catKey]);
                if (!container) return;
                const list = PRODUCTS.filter(p => p.category === catKey);
                container.innerHTML = list.map(createProductCardHTML).join('');
            });

            // Render Dự án đã làm
            const projectContainer = document.getElementById('grid-du-an');
            if (projectContainer) {
                projectContainer.innerHTML = PROJECTS.map(pr => `
                    <article onclick="openProjectDetail('${pr.id}')" class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer group flex flex-col">
                        <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveImgUrl(pr.driveId, 700)}"
                                alt="${pr.name}"
                                loading="lazy"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] sm:text-[11px] font-semibold text-brand-primary uppercase mb-1 leading-tight">${pr.category}</p>
                                <h3 class="text-[12.5px] sm:text-[14px] font-bold text-brand-navy group-hover:text-brand-primary transition leading-snug break-words">${pr.name}</h3>
                            </div>
                            <p class="mt-2 text-[11px] text-slate-500 flex items-center gap-1">
                                <i class="fa-solid fa-location-dot text-brand-primary"></i> ${pr.location}
                            </p>
                        </div>
                    </article>
                `).join('');
            }

            // Render Tin tức trang chủ
            const newsContainer = document.getElementById('grid-tin-tuc');
            if (newsContainer) {
                newsContainer.innerHTML = NEWS_POSTS.map(post => `
                    <article onclick="openNewsDetail('${post.id}')" class="bg-white rounded-xl border border-slate-200 overflow-hidden hover:shadow-md transition cursor-pointer group flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveImgUrl(post.driveId, 600)}"
                                alt="${post.title}"
                                loading="lazy"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                onerror="handleImgError(this, '${post.driveId}', 'Tin tuc Tan Minh Hao')"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                                <h3 class="text-[12.5px] sm:text-[13.5px] font-bold text-brand-navy group-hover:text-brand-primary transition leading-snug break-words">${post.title}</h3>
                                <p class="hidden sm:block text-xs text-slate-600 mt-1.5 line-clamp-2">${post.excerpt}</p>
                            </div>
                            <span class="mt-2 inline-block text-[11px] font-semibold text-brand-primary">Đọc tiếp →</span>
                        </div>
                    </article>
                `).join('');
            }
        }

        // =========================================================
        // 5. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT MOBILE)
        // =========================================================
        let currentSlide = 0;
        const totalSlides = 2;
        let slideTimer = null;

        function updateBannerSlider(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('bannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-6', 'bg-white');
                    dot.classList.remove('w-2', 'bg-white/50');
                } else {
                    dot.classList.add('w-2', 'bg-white/50');
                    dot.classList.remove('w-6', 'bg-white');
                }
            });
        }

        function startBannerAutoSlide() {
            stopBannerAutoSlide();
            slideTimer = setInterval(() => {
                updateBannerSlider(currentSlide + 1);
            }, 3000); // Tự động trượt đúng 3 giây
        }

        function stopBannerAutoSlide() {
            if (slideTimer) {
                clearInterval(slideTimer);
                slideTimer = null;
            }
        }

        // =========================================================
        // 6. TÌM KIẾM SẢN PHẨM TRỰC TIẾP
        // =========================================================
        function normalizeText(str) {
            return (str || '').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
        }

        function performSearch(keyword) {
            const trimmed = keyword.trim();
            const resultSection = document.getElementById('searchResultSection');
            const resultGrid = document.getElementById('searchResultGrid');
            const emptyMsg = document.getElementById('searchEmptyMsg');
            const label = document.getElementById('searchKeywordLabel');

            if (!trimmed) {
                resultSection.classList.add('hidden');
                return;
            }

            const q = normalizeText(trimmed);
            const matched = PRODUCTS.filter(p =>
                normalizeText(p.name).includes(q) ||
                normalizeText(p.subType).includes(q) ||
                normalizeText(p.desc).includes(q)
            );

            label.textContent = `"${trimmed}" (${matched.length} kết quả)`;
            resultSection.classList.remove('hidden');

            if (matched.length === 0) {
                resultGrid.innerHTML = '';
                emptyMsg.classList.remove('hidden');
            } else {
                emptyMsg.classList.add('hidden');
                resultGrid.innerHTML = matched.map(createProductCardHTML).join('');
            }

            resultSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        // =========================================================
        // 7. GIỎ HÀNG & THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
        // =========================================================
        let cart = [];

        function showToast(message) {
            const box = document.getElementById('toastBox');
            box.textContent = message;
            box.classList.remove('hidden');
            clearTimeout(box._timer);
            box._timer = setTimeout(() => {
                box.classList.add('hidden');
            }, 2800);
        }

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;

            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalLabel = document.getElementById('cartTotalLabel');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalAmount = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalLabel.textContent = formatVND(totalAmount);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400">
                        <i class="fa-solid fa-cart-shopping text-3xl mb-2 opacity-40"></i>
                        <p class="text-xs">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img
                        src="${getDriveImgUrl(item.driveId, 200)}"
                        alt="${item.name}"
                        class="w-16 h-14 object-cover rounded shrink-0 bg-slate-100"
                        onerror="handleImgError(this, '${item.driveId}', 'TMH')"
                    >
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-semibold text-brand-navy leading-snug break-words">${item.name}</h4>
                        <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.price)} <span class="font-normal text-slate-400">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            overlay.classList.remove('hidden');
            setTimeout(() => {
                overlay.classList.remove('opacity-0');
                drawer.classList.remove('translate-x-full');
            }, 10);
        }

        function closeCartDrawer() {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('translate-x-full');
            setTimeout(() => {
                overlay.classList.add('hidden');
            }, 300);
        }

        // =========================================================
        // 8. MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / TIN TỨC
        // =========================================================
        function openDetailModal(htmlContent) {
            const modal = document.getElementById('detailModal');
            document.getElementById('detailModalContent').innerHTML = htmlContent;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductDetail(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            openDetailModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img
                            src="${getDriveImgUrl(p.driveId, 900)}"
                            alt="${p.name}"
                            class="w-full h-full object-cover"
                            onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                        >
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-slate-400">${p.subType}</p>
                        <h3 class="text-base sm:text-lg font-bold text-brand-navy leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-primary">${formatVND(p.price)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
                            <p>• Khảo sát, đo đạc miễn phí tại Đà Nẵng</p>
                            <p>• Thi công trực tiếp tại xưởng Tân Minh Hào</p>
                            <p>• Hotline/Zalo hỗ trợ: <strong class="text-brand-navy">0934.404.345</strong></p>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-3 rounded-lg bg-brand-navy hover:bg-brand-primary text-white text-xs font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0934404345" target="_blank" rel="noopener noreferrer" class="flex-1 py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-bold text-center transition">
                                Báo giá qua Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectDetail(projectId) {
            const pr = PROJECTS.find(item => item.id === projectId);
            if (!pr) return;
            openDetailModal(`
                <div class="space-y-3">
                    <p class="text-xs font-bold uppercase text-brand-primary">${pr.category}</p>
                    <h3 class="text-lg font-extrabold text-brand-navy">${pr.name}</h3>
                    <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
                        <img
                            src="${getDriveImgUrl(pr.driveId, 1000)}"
                            alt="${pr.name}"
                            class="w-full max-h-[380px] object-cover"
                            onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                        >
                    </div>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${pr.desc}</p>
                    <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-100">
                        <span class="text-xs text-slate-500"><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>Thi công bởi Quảng Cáo Tân Minh Hào - Đà Nẵng</span>
                        <a href="#bao-gia-form" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold">Làm bảng hiệu tương tự</a>
                    </div>
                </div>
            `);
        }

        function openNewsDetail(newsId) {
            const post = NEWS_POSTS.find(item => item.id === newsId);
            if (!post) return;
            openDetailModal(`
                <div class="space-y-3">
                    <p class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Tin tức Tân Minh Hào</p>
                    <h3 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">${post.title}</h3>
                    <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
                        <img
                            src="${getDriveImgUrl(post.driveId, 900)}"
                            alt="${post.title}"
                            class="w-full max-h-[320px] object-cover"
                            onerror="handleImgError(this, '${post.driveId}', 'Tin tuc Tan Minh Hao')"
                        >
                    </div>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600">
                        Cần tư vấn chi tiết hơn? Liên hệ <strong>CÔNG TY QUẢNG CÁO - KHẮC DẤU TÂN MINH HÀO</strong> tại 35 Đặng Thai Mai, Thanh Khê, Đà Nẵng hoặc gọi <a href="tel:0934404345" class="text-brand-primary font-bold">0934.404.345</a>.
                    </div>
                </div>
            `);
        }

        // =========================================================
        // 9. MENU MOBILE DRAWER
        // =========================================================
        function openMobileDrawer() {
            const overlay = document.getElementById('mobileDrawerOverlay');
            const drawer = document.getElementById('mobileDrawer');
            overlay.classList.remove('hidden');
            setTimeout(() => {
                overlay.classList.remove('opacity-0');
                drawer.classList.remove('-translate-x-full');
            }, 10);
        }

        function closeMobileDrawer() {
            const overlay = document.getElementById('mobileDrawerOverlay');
            const drawer = document.getElementById('mobileDrawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('-translate-x-full');
            setTimeout(() => {
                overlay.classList.add('hidden');
            }, 300);
        }

        function toggleMobileSubmenu(id, btn) {
            const panel = document.getElementById(id);
            const icon = btn.querySelector('i');
            if (!panel) return;
            panel.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        // =========================================================
        // 10. KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
        // =========================================================
        document.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            updateCartUI();
            startBannerAutoSlide();

            // Nút điều hướng banner
            document.getElementById('prevSlideBtn').addEventListener('click', () => {
                updateBannerSlider(currentSlide - 1);
                startBannerAutoSlide();
            });
            document.getElementById('nextSlideBtn').addEventListener('click', () => {
                updateBannerSlider(currentSlide + 1);
                startBannerAutoSlide();
            });
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    updateBannerSlider(parseInt(dot.dataset.slide, 10));
                    startBannerAutoSlide();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên banner mobile
            const heroSlider = document.getElementById('heroSlider');
            let touchStartX = 0;
            heroSlider.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
                stopBannerAutoSlide();
            }, { passive: true });
            heroSlider.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    updateBannerSlider(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startBannerAutoSlide();
            }, { passive: true });

            // Tìm kiếm header
            const searchForm = document.getElementById('headerSearchForm');
            const searchInput = document.getElementById('searchInput');
            searchForm.addEventListener('submit', e => {
                e.preventDefault();
                performSearch(searchInput.value);
            });
            document.getElementById('clearSearchBtn').addEventListener('click', () => {
                searchInput.value = '';
                document.getElementById('searchResultSection').classList.add('hidden');
            });

            // Giỏ hàng
            document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
            document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
            document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);
            document.getElementById('checkoutCartBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước.');
                    return;
                }
                const summaryText = cart.map(c => `${c.name} (SL: ${c.qty})`).join(', ');
                const noteField = document.getElementById('qNote');
                if (noteField) {
                    noteField.value = `Yêu cầu báo giá các sản phẩm trong giỏ: ${summaryText}`;
                }
                closeCartDrawer();
                document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã chuyển danh sách sản phẩm vào form báo giá!');
            });

            // Menu Mobile
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
            document.getElementById('closeMobileDrawerBtn').addEventListener('click', closeMobileDrawer);
            document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileDrawer);
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', closeMobileDrawer);
            });

            // Đóng Modal chi tiết
            document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
            document.getElementById('detailModal').addEventListener('click', e => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            // Gửi Form yêu cầu báo giá
            document.getElementById('quoteRequestForm').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) return;
                document.getElementById('quoteSuccessBox').classList.remove('hidden');
                showToast('Gửi yêu cầu báo giá thành công!');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
