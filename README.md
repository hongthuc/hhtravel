<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH H&H HỘI AN | Thuê Xe Tự Lái & Du Lịch Hội An - Đà Nẵng | hhtravel.com</title>
    <meta name="description" content="CÔNG TY TNHH H&H HỘI AN (hhtravel.com) - Dịch vụ thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài xế và đưa đón sân bay Đà Nẵng - Hội An uy tín. Hotline: 0905.869.136.">

    <!-- THUMBNAIL CHIA SẺ LINK WEBSITE (OPEN GRAPH & TWITTER CARD DÙNG LOGO CÔNG TY) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="CÔNG TY TNHH H&H HỘI AN - hhtravel.com">
    <meta property="og:title" content="CÔNG TY TNHH H&H HỘI AN | Thuê Xe Tự Lái & Có Tài Xế Hội An - Đà Nẵng">
    <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài 4-7-16-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng - Hội An. Địa chỉ: 566 Cửa Đại, Hội An. SĐT: 0905.869.136">
    <meta property="og:url" content="https://hhtravel.com">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w1200">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w1200">
    <meta property="og:image:alt" content="Logo CÔNG TY TNHH H&H HỘI AN">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH H&H HỘI AN - hhtravel.com">
    <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái & có tài xế chuyên nghiệp tại Hội An - Đà Nẵng. Hotline: 0905.869.136">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w128">

    <!-- GOOGLE FONT INTER & FONT AWESOME ICONS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- TAILWIND CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- CẤU HÌNH MÀU SẮC THEO LOGO & STYLE CHUẨN FLATSOME -->
    <style>
        :root {
            --hh-primary: #0B3D6B;        /* Xanh Navy đậm chủ đạo theo thương hiệu H&H */
            --hh-primary-dark: #07294A;   /* Xanh đậm hover */
            --hh-accent: #D97706;         /* Vàng cam Hội An nổi bật */
            --hh-accent-hover: #B45309;   /* Vàng cam đậm */
            --hh-sale: #C81E1E;           /* Đỏ giảm giá chuẩn Flatsome */
            --hh-bg: #F6F7F9;
            --hh-text: #222222;
            --hh-muted: #666666;
            --hh-border: #E5E7EB;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--hh-text);
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* KHUNG GIAO DIỆN 98% MÀN HÌNH MÁY TÍNH, KHÔNG TRÀN VIỀN */
        .hh-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .hh-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* MENU HÀNG DƯỚI CHUẨN FLATSOME - 1 HÀNG NGANG KHÔNG XUỐNG DÒNG */
        .hh-nav-list {
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: nowrap;
            list-style: none;
            margin: 0;
            padding: 0;
            gap: 2px;
        }

        .hh-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .hh-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.01em;
            color: #FFFFFF;
            padding: 11px 9px;
            text-decoration: none;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }

        @media (min-width: 1280px) {
            .hh-nav-link {
                font-size: 13px;
                padding: 12px 14px;
            }
        }

        .hh-nav-item:hover > .hh-nav-link,
        .hh-nav-link.active {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FCD34D;
        }

        /* DROPDOWN SUBMENU CHUẨN FLATSOME */
        .hh-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 3px solid var(--hh-accent);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(11, 61, 107, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .hh-nav-item:hover > .hh-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .hh-dropdown a {
            display: block;
            padding: 9px 15px;
            font-size: 13px;
            font-weight: 500;
            color: #333333;
            text-decoration: none;
            white-space: nowrap;
            transition: background 0.15s ease, color 0.15s ease;
        }

        .hh-dropdown a:hover {
            background-color: #F3F6FA;
            color: var(--hh-primary);
            padding-left: 19px;
        }

        /* =========================================================
           BANNER SLIDER TỰ TRƯỢT 3 GIÂY
           - Điện thoại: đúng tỷ lệ 300 × 250 px
           - Máy tính: đúng tỷ lệ 1920 × 1000 px
           - Chữ nổi bật, cách xa viền, không bị cắt hay thiếu chữ
           ========================================================= */
        .hh-banner-viewport {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: var(--hh-primary-dark);
            /* Tỷ lệ mặc định trên điện thoại: 300 x 250 */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .hh-banner-viewport {
                /* Tỷ lệ chuẩn trên máy tính: 1920 x 1000 */
                aspect-ratio: 1920 / 1000;
                max-height: 78vh;
            }
        }

        @media (min-width: 1440px) {
            .hh-banner-viewport {
                aspect-ratio: 1920 / 1000;
                max-height: 82vh;
            }
        }

        .hh-banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hh-banner-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        .hh-banner-bg {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center;
        }

        .hh-banner-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(
                100deg,
                rgba(7, 41, 74, 0.88) 0%,
                rgba(11, 61, 107, 0.72) 52%,
                rgba(7, 41, 74, 0.38) 100%
            );
        }

        /* Khoảng cách an toàn tuyệt đối để chữ cách xa mọi viền banner & mũi tên */
        .hh-banner-safe-box {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
            /* Điện thoại: cách xa viền 26px trên dưới và 40px trái phải */
            padding: 26px 40px 34px 40px;
        }

        @media (min-width: 768px) {
            .hh-banner-safe-box {
                /* Máy tính: cách xa viền rất thoáng và sang trọng */
                padding: 56px 96px 64px 96px;
            }
        }

        @media (min-width: 1280px) {
            .hh-banner-safe-box {
                padding: 72px 130px 80px 130px;
            }
        }

        .hh-banner-title {
            color: #FFFFFF;
            font-weight: 800;
            line-height: 1.25;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.45);
            font-size: clamp(15px, 4.2vw, 20px);
            margin: 6px 0 8px 0;
            max-width: 100%;
        }

        @media (min-width: 768px) {
            .hh-banner-title {
                font-size: clamp(26px, 3.1vw, 48px);
                margin: 12px 0 14px 0;
                max-width: 740px;
            }
        }

        .hh-banner-desc {
            color: #F1F5F9;
            line-height: 1.45;
            text-shadow: 0 1px 6px rgba(0, 0, 0, 0.45);
            font-size: clamp(11px, 2.8vw, 13px);
            margin: 0 0 12px 0;
            max-width: 100%;
        }

        @media (min-width: 768px) {
            .hh-banner-desc {
                font-size: clamp(14px, 1.3vw, 18px);
                margin: 0 0 24px 0;
                max-width: 640px;
            }
        }

        /* TIÊU ĐỀ DANH MỤC CHUẨN FLATSOME (SECTION TITLE) */
        .flatsome-section-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ECECEC;
            margin-bottom: 16px;
            padding-bottom: 8px;
            gap: 10px;
        }

        .flatsome-section-title {
            position: relative;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--hh-primary);
            margin: 0;
            letter-spacing: 0.02em;
            line-height: 1.35;
        }

        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 16px;
            }
        }

        .flatsome-section-title::after {
            content: "";
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: var(--hh-accent);
        }

        /* CARD SẢN PHẨM CHUẨN FLATSOME */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #EAECEF;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
            position: relative;
        }

        .flatsome-product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 22px rgba(11, 61, 107, 0.1);
            border-color: #CBD5E1;
        }

        /* % GIẢM GIÁ GÓC TRÁI BÊN TRÊN CHUẨN FLATSOME */
        .flatsome-badge-sale {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: var(--hh-sale);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 3px 8px rgba(200, 30, 30, 0.35);
            pointer-events: none;
        }

        @media (max-width: 639px) {
            .flatsome-badge-sale {
                width: 33px;
                height: 33px;
                font-size: 10px;
                top: 6px;
                left: 6px;
            }
        }

        .flatsome-product-thumb {
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #F3F4F6;
            cursor: pointer;
        }

        .flatsome-product-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
            display: block;
        }

        .flatsome-product-card:hover .flatsome-product-thumb img {
            transform: scale(1.06);
        }

        /* TÊN SẢN PHẨM CHỮ NHỎ CHUẨN FLATSOME - KHÔNG TRÀN, KHÔNG THIẾU CHỮ */
        .flatsome-product-name {
            font-size: 12.5px;
            font-weight: 600;
            color: #1F2937;
            line-height: 1.4;
            margin: 0 0 6px 0;
            word-break: break-word;
            overflow-wrap: break-word;
            min-height: 35px;
            cursor: pointer;
            transition: color 0.15s ease;
        }

        @media (min-width: 768px) {
            .flatsome-product-name {
                font-size: 13.5px;
                min-height: 38px;
            }
        }

        .flatsome-product-name:hover {
            color: var(--hh-primary);
        }

        /* GIÁ & GIÁ GIẢM CHUẨN FLATSOME */
        .flatsome-price-wrap {
            display: flex;
            flex-wrap: wrap;
            align-items: baseline;
            gap: 5px;
            margin-bottom: 8px;
        }

        .flatsome-price-old {
            font-size: 11px;
            color: #9CA3AF;
            text-decoration: line-through;
            white-space: nowrap;
        }

        .flatsome-price-new {
            font-size: 13px;
            font-weight: 700;
            color: var(--hh-sale);
            white-space: nowrap;
        }

        @media (min-width: 768px) {
            .flatsome-price-old { font-size: 12px; }
            .flatsome-price-new { font-size: 14px; }
        }

        /* THANH DANH MỤC NHỎ GỌN Ở TRANG CHỦ */
        .hh-cat-pills {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            justify-content: center;
        }

        .hh-cat-pill {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            font-size: 11.5px;
            font-weight: 600;
            color: var(--hh-primary);
            background: #F1F5F9;
            border: 1px solid #DBEAFE;
            padding: 6px 11px;
            border-radius: 9999px;
            text-decoration: none;
            white-space: nowrap;
            transition: all 0.2s ease;
        }

        .hh-cat-pill:hover,
        .hh-cat-pill.active {
            background: var(--hh-primary);
            color: #FFFFFF;
            border-color: var(--hh-primary);
        }

        @media (min-width: 768px) {
            .hh-cat-pill {
                font-size: 12.5px;
                padding: 7px 14px;
            }
        }

        /* NÚT LIÊN HỆ NỔI ZALO - FACEBOOK - HOTLINE */
        .hh-floating-contact {
            position: fixed;
            right: 12px;
            bottom: 16px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center;
        }

        @media (min-width: 768px) {
            .hh-floating-contact {
                right: 20px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .hh-float-btn {
            width: 44px;
            height: 44px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #FFFFFF;
            text-decoration: none;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.24);
            position: relative;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        @media (min-width: 768px) {
            .hh-float-btn {
                width: 48px;
                height: 48px;
            }
        }

        .hh-float-btn:hover {
            transform: scale(1.09);
        }

        .hh-pulse-ring::before {
            content: "";
            position: absolute;
            inset: -4px;
            border-radius: 9999px;
            border: 2px solid currentColor;
            opacity: 0.55;
            animation: hhPulse 1.8s infinite ease-out;
        }

        @keyframes hhPulse {
            0% { transform: scale(0.95); opacity: 0.7; }
            100% { transform: scale(1.38); opacity: 0; }
        }

        .hh-float-tooltip {
            display: none;
        }

        @media (min-width: 1024px) {
            .hh-float-btn:hover .hh-float-tooltip {
                display: block;
                position: absolute;
                right: 58px;
                top: 50%;
                transform: translateY(-50%);
                background: #111827;
                color: #FFFFFF;
                font-size: 12px;
                font-weight: 600;
                padding: 5px 10px;
                border-radius: 6px;
                white-space: nowrap;
                box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            }
        }

        /* THANH CUỘN BẢNG GIÁ TRÊN ĐIỆN THOẠI */
        .hh-table-scroll {
            width: 100%;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
        }
    </style>
</head>
<body>

    <!-- =========================================================
         HEADER CHUẨN FLATSOME:
         - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
         - Hàng dưới: Danh mục 1 hàng ngang gọn đẹp, không xuống dòng
         ========================================================= -->
    <header class="sticky top-0 z-50 bg-white shadow-sm w-full">
        <!-- HEADER HÀNG TRÊN -->
        <div class="border-b border-gray-100">
            <div class="hh-container py-2.5 flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút Menu Mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                        class="lg:hidden w-9 h-9 rounded-lg border border-gray-200 flex items-center justify-center text-[#0B3D6B] hover:bg-gray-50 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 no-underline group">
                        <img
                            src="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w400"
                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql&sz=w400';"
                            alt="Logo CÔNG TY TNHH H&H HỘI AN"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] md:max-w-[140px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-xs md:text-sm font-extrabold text-[#0B3D6B] tracking-tight">H&amp;H HỘI AN</span>
                            <span class="text-[10px] md:text-[11px] font-medium text-[#D97706]">hhtravel.com</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm ở giữa -->
                <div class="flex-1 max-w-xl mx-1">
                    <form id="headerSearchForm" class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm xe Vios, Carnival, VinFast, sân bay..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-gray-50 border border-gray-200 rounded-full focus:outline-none focus:border-[#0B3D6B] focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 w-7 h-7 md:w-8 md:h-8 rounded-full bg-[#0B3D6B] hover:bg-[#D97706] text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Giỏ hàng bên phải (không để nút gọi ngay để tránh tràn viền) -->
                <div class="flex items-center shrink-0">
                    <button id="openCartBtn" type="button"
                        class="relative inline-flex items-center gap-2 px-2.5 py-2 md:px-3.5 md:py-2 rounded-full border border-gray-200 bg-white hover:border-[#0B3D6B] hover:bg-blue-50/40 text-[#0B3D6B] transition">
                        <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
                        <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                        <span id="cartCountBadge"
                            class="inline-flex items-center justify-center min-w-[19px] h-[19px] px-1 text-[10px] font-bold bg-[#D97706] text-white rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HEADER HÀNG DƯỚI: DANH MỤC TRÊN MÁY TÍNH (1 HÀNG NGANG DUY NHẤT) -->
        <nav class="hidden lg:block bg-[#0B3D6B] w-full" aria-label="Danh mục chính">
            <div class="hh-container">
                <ul class="hh-nav-list">
                    <li class="hh-nav-item">
                        <a href="#trang-chu" class="hh-nav-link active">Trang chủ</a>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#gioi-thieu" class="hh-nav-link">Giới thiệu</a>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#thue-xe-tu-lai" class="hh-nav-link">
                            Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="hh-dropdown">
                            <a href="#xe-4-cho-tu-lai">Thuê xe 4 chỗ tự lái</a>
                            <a href="#xe-5-cho-tu-lai">Thuê xe 5 chỗ tự lái</a>
                            <a href="#xe-7-cho-tu-lai">Thuê xe 7 chỗ tự lái</a>
                            <a href="#xe-dien-vinfast">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#thue-xe-tu-lai" onclick="filterTransmission('all')">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#thue-xe-co-tai" class="hh-nav-link">
                            Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="hh-dropdown">
                            <a href="#thue-xe-co-tai">Thuê xe 4 chỗ có tài</a>
                            <a href="#thue-xe-co-tai">Thuê xe 7 chỗ có tài</a>
                            <a href="#thue-xe-co-tai">Thuê xe 16 chỗ</a>
                            <a href="#thue-xe-co-tai">Thuê xe 29 chỗ</a>
                            <a href="#thue-xe-co-tai">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#dich-vu-tuyen-diem" class="hh-nav-link">
                            Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="hh-dropdown">
                            <a href="#dich-vu-tuyen-diem">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#dich-vu-tuyen-diem">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#dich-vu-tuyen-diem">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#dich-vu-tuyen-diem">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#dich-vu-tuyen-diem">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#dich-vu-tuyen-diem">Thuê xe theo tháng</a>
                        </div>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#bang-gia" class="hh-nav-link">Bảng giá</a>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#tin-tuc" class="hh-nav-link">Tin tức</a>
                    </li>
                    <li class="hh-nav-item">
                        <a href="#lien-he" class="hh-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- DRAWER MENU CHO ĐIỆN THOẠI -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="mobileDrawer"
        class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-[#0B3D6B] text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w200"
                     alt="H&H Hội An" class="h-7 w-auto bg-white rounded p-0.5 object-contain">
                <span class="font-bold text-xs uppercase">Danh mục H&amp;H Hội An</span>
            </div>
            <button id="closeMobileDrawer" type="button" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 font-semibold text-[#0B3D6B]">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800">Giới thiệu</a>

            <!-- Accordion: Thuê xe tự lái -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#xe-4-cho-tu-lai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 4 chỗ tự lái</a>
                    <a href="#xe-5-cho-tu-lai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 5 chỗ tự lái</a>
                    <a href="#xe-7-cho-tu-lai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 7 chỗ tự lái</a>
                    <a href="#xe-dien-vinfast" class="mobile-nav-link block py-2 text-gray-700">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#thue-xe-tu-lai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion: Thuê xe có tài xế -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-gray-700">Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion: Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-gray-700">Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800">Liên hệ</a>
        </div>

        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-[#0B3D6B]">CÔNG TY TNHH H&amp;H HỘI AN</p>
            <p><i class="fa-solid fa-location-dot text-[#D97706] mr-1"></i> 566 Cửa Đại, Hội An, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-[#D97706] mr-1"></i> Hotline: <a href="tel:0905869136" class="font-bold text-[#0B3D6B]">0905.869.136</a></p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
         ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250) -->
        <section class="hh-container pt-2.5 md:pt-3 pb-4">
            <div class="hh-banner-viewport shadow-md" id="heroBannerSlider">
                <div class="hh-banner-track" id="bannerTrack">

                    <!-- BANNER 1 -->
                    <div class="hh-banner-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1920"
                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600';"
                            alt="Thuê xe tự lái Hội An Đà Nẵng H&H Travel"
                            class="hh-banner-bg"
                        >
                        <div class="hh-banner-overlay"></div>
                        <div class="hh-banner-safe-box">
                            <span class="inline-block px-2.5 py-1 rounded bg-[#D97706] text-white text-[10px] md:text-xs font-bold uppercase tracking-wider">
                                H&amp;H HỘI AN • HHTRAVEL.COM
                            </span>
                            <h1 class="hh-banner-title">
                                THUÊ XE TỰ LÁI &amp; XE ĐIỆN VINFAST ĐỜI MỚI
                            </h1>
                            <p class="hh-banner-desc">
                                Đa dạng dòng xe 4 chỗ, 5 chỗ, 7 chỗ số tự động &amp; số sàn. Giao xe tận nơi tại Hội An – Đà Nẵng, thủ tục nhanh gọn, giá minh bạch.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#thue-xe-tu-lai"
                                   class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-[#D97706] hover:bg-[#B45309] text-white font-bold text-[11px] md:text-sm transition shadow">
                                    <span>Xem Đội Xe Ngay</span>
                                    <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#form-bao-gia"
                                   class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white font-semibold text-[11px] md:text-sm backdrop-blur-sm transition">
                                    <span>Nhận Báo Giá</span>
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hh-banner-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1920"
                            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600';"
                            alt="Đưa đón sân bay Đà Nẵng Hội An Limousine cao cấp"
                            class="hh-banner-bg"
                        >
                        <div class="hh-banner-overlay"></div>
                        <div class="hh-banner-safe-box">
                            <span class="inline-block px-2.5 py-1 rounded bg-[#D97706] text-white text-[10px] md:text-xs font-bold uppercase tracking-wider">
                                DỊCH VỤ DU LỊCH CHUYÊN NGHIỆP
                            </span>
                            <h2 class="hh-banner-title">
                                ĐƯA ĐÓN SÂN BAY ĐÀ NẴNG – HỘI AN – BÀ NÀ – HUẾ
                            </h2>
                            <p class="hh-banner-desc">
                                Đội xe 4, 7, 16, 29 chỗ &amp; Limousine cao cấp có tài xế kinh nghiệm. Đón đúng giờ, giá trọn gói, hỗ trợ 24/7 qua Hotline 0905.869.136.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#dich-vu-tuyen-diem"
                                   class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-[#D97706] hover:bg-[#B45309] text-white font-bold text-[11px] md:text-sm transition shadow">
                                    <span>Xem Tuyến Điểm</span>
                                    <i class="fa-solid fa-route text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#bang-gia"
                                   class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white font-semibold text-[11px] md:text-sm backdrop-blur-sm transition">
                                    <span>Xem Bảng Giá</span>
                                </a>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút chuyển slide Trái / Phải đặt gọn sát mép, không đè chữ -->
                <button id="bannerPrev" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-[#D97706] text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button id="bannerNext" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-[#D97706] text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Chấm tròn điều hướng banner -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="banner-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-[#D97706] transition-all" data-index="0" aria-label="Slide 1"></button>
                    <button type="button" class="banner-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/60 hover:bg-white transition-all" data-index="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </section>

        <!-- SECTION 2: THANH DANH MỤC NHỎ GỌN Ở TRANG CHỦ -->
        <section class="hh-container py-2 md:py-3">
            <div class="hh-cat-pills">
                <a href="#xe-4-cho-tu-lai" class="hh-cat-pill"><i class="fa-solid fa-car"></i> Xe 4 chỗ tự lái</a>
                <a href="#xe-5-cho-tu-lai" class="hh-cat-pill"><i class="fa-solid fa-car-side"></i> Xe 5 chỗ tự lái</a>
                <a href="#xe-7-cho-tu-lai" class="hh-cat-pill"><i class="fa-solid fa-van-shuttle"></i> Xe 7 chỗ tự lái</a>
                <a href="#xe-dien-vinfast" class="hh-cat-pill"><i class="fa-solid fa-bolt"></i> Xe điện VinFast</a>
                <a href="#thue-xe-co-tai" class="hh-cat-pill"><i class="fa-solid fa-user-tie"></i> Xe có tài xế</a>
                <a href="#dich-vu-tuyen-diem" class="hh-cat-pill"><i class="fa-solid fa-map-location-dot"></i> Dịch vụ &amp; Tuyến điểm</a>
                <a href="#bang-gia" class="hh-cat-pill"><i class="fa-solid fa-tags"></i> Bảng giá</a>
            </div>
        </section>

        <!-- KẾT QUẢ TÌM KIẾM NHANH (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) -->
        <section id="searchResultsSection" class="hh-container py-4 hidden">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title" id="searchResultsTitle">Kết quả tìm kiếm</h2>
                <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-[#C81E1E] hover:underline">
                    <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
                </button>
            </div>
            <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
        </section>

        <!-- =========================================================
             SECTION 3: THUÊ XE TỰ LÁI (4 CHỖ, 5 CHỖ, 7 CHỖ, XE ĐIỆN, SỐ SÀN / SỐ TỰ ĐỘNG)
             ========================================================= -->
        <div id="thue-xe-tu-lai" class="w-full">

            <!-- Bộ lọc nhanh Số tự động / Số sàn cho Thuê xe tự lái -->
            <div class="hh-container pt-3 pb-1 flex flex-wrap items-center justify-between gap-2">
                <div class="text-xs text-gray-600 font-medium">
                    <i class="fa-solid fa-gears text-[#D97706] mr-1"></i> Lọc hộp số xe tự lái:
                </div>
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="filterTransmission('all')" data-filter="all"
                        class="trans-filter-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#0B3D6B] text-white transition">
                        Tất cả
                    </button>
                    <button type="button" onclick="filterTransmission('AT')" data-filter="AT"
                        class="trans-filter-btn px-3 py-1 rounded-full text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">
                        Số tự động (AT)
                    </button>
                    <button type="button" onclick="filterTransmission('MT')" data-filter="MT"
                        class="trans-filter-btn px-3 py-1 rounded-full text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition">
                        Số sàn (MT) / Hỗ trợ đặt
                    </button>
                </div>
            </div>

            <!-- 3.1 THUÊ XE 4 CHỖ TỰ LÁI -->
            <section id="xe-4-cho-tu-lai" class="hh-container py-4">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Thuê xe 4 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Đặt xe ngay <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-4-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </section>

            <!-- 3.2 THUÊ XE 5 CHỖ TỰ LÁI -->
            <section id="xe-5-cho-tu-lai" class="hh-container py-4">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Thuê xe 5 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Đặt xe ngay <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-5-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </section>

            <!-- 3.3 THUÊ XE 7 CHỖ TỰ LÁI -->
            <section id="xe-7-cho-tu-lai" class="hh-container py-4">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Thuê xe 7 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Đặt xe ngay <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-7-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </section>

            <!-- 3.4 THUÊ XE ĐIỆN VINFAST -->
            <section id="xe-dien-vinfast" class="hh-container py-4">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Đặt xe ngay <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
            </section>
        </div>

        <!-- =========================================================
             SECTION 4: THUÊ XE CÓ TÀI XẾ
             ========================================================= -->
        <section id="thue-xe-co-tai" class="bg-[#F6F7F9] py-6 mt-2">
            <div class="hh-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Thuê xe có tài xế</h2>
                    <a href="#bang-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Xem bảng giá <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 5: DỊCH VỤ & TUYẾN ĐIỂM
             ========================================================= -->
        <section id="dich-vu-tuyen-diem" class="hh-container py-6">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">Dịch vụ &amp; Tuyến điểm du lịch</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B3D6B] hover:text-[#D97706] whitespace-nowrap">
                        Tư vấn lịch trình <i class="fa-solid fa-angle-right"></i>
                    </a>
            </div>
            <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-2.5 md:gap-4"></div>
        </section>

        <!-- =========================================================
             SECTION 6: BẢNG GIÁ THAM KHẢO
             ========================================================= -->
        <section id="bang-gia" class="bg-[#F6F7F9] py-6">
            <div class="hh-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bảng giá thuê xe tham khảo H&amp;H Hội An</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Giá đã bao gồm xăng dầu, cầu đường cho tuyến có tài</span>
                </div>

                <div class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm">
                    <div class="hh-table-scroll">
                        <table class="w-full text-left border-collapse min-w-[620px]">
                            <thead>
                                <tr class="bg-[#0B3D6B] text-white text-xs md:text-sm">
                                    <th class="py-3 px-4 font-semibold">Tuyến điểm / Dịch vụ</th>
                                    <th class="py-3 px-3 font-semibold text-center">Xe 4 chỗ</th>
                                    <th class="py-3 px-3 font-semibold text-center">Xe 7 chỗ</th>
                                    <th class="py-3 px-3 font-semibold text-center">Xe 16 chỗ</th>
                                    <th class="py-3 px-3 font-semibold text-center">Limousine / 29 chỗ</th>
                                    <th class="py-3 px-4 font-semibold text-center">Đặt xe</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100 text-xs md:text-sm">
                                <tr class="hover:bg-blue-50/30">
                                    <td class="py-3 px-4 font-semibold text-gray-800">Đưa đón Sân bay Đà Nẵng ↔ Hội An</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">250.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">300.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">450.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">900.000₫</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="prefillQuote('Đưa đón Sân bay Đà Nẵng ↔ Hội An')" class="px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">Đặt</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-blue-50/30 bg-gray-50/40">
                                    <td class="py-3 px-4 font-semibold text-gray-800">Hội An ↔ Cù Lao Chàm (Bến Cửa Đại)</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">200.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">250.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">400.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">750.000₫</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="prefillQuote('Hội An ↔ Cù Lao Chàm')" class="px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">Đặt</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-blue-50/30">
                                    <td class="py-3 px-4 font-semibold text-gray-800">Hội An ↔ Bà Nà Hills / Núi Thần Tài (2 chiều)</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">900.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">1.000.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">1.200.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">2.000.000₫</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="prefillQuote('Hội An ↔ Bà Nà Hills / Núi Thần Tài')" class="px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">Đặt</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-blue-50/30 bg-gray-50/40">
                                    <td class="py-3 px-4 font-semibold text-gray-800">Hội An ↔ Huế – Lăng Cô (1 chiều / khứ hồi)</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">1.300.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">1.500.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">2.200.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#C81E1E]">3.000.000₫</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="prefillQuote('Hội An ↔ Huế – Lăng Cô')" class="px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">Đặt</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-blue-50/30">
                                    <td class="py-3 px-4 font-semibold text-gray-800">Thuê xe tự lái theo ngày (24h)</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#0B3D6B]">Từ 650.000₫</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#0B3D6B]">Từ 850.000₫</td>
                                    <td class="py-3 px-3 text-center text-gray-500">Liên hệ</td>
                                    <td class="py-3 px-3 text-center font-bold text-[#0B3D6B]">Xe điện từ 700K</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="prefillQuote('Thuê xe tự lái theo ngày')" class="px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">Đặt</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 7: GIỚI THIỆU CÔNG TY & FORM YÊU CẦU BÁO GIÁ TRANG CHỦ
             ========================================================= -->
        <section id="gioi-thieu" class="hh-container py-7">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                <!-- Cột Trái: Giới thiệu CÔNG TY TNHH H&H HỘI AN -->
                <div class="lg:col-span-6 bg-white rounded-lg border border-gray-200 p-5 md:p-6 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="flatsome-section-header">
                            <h2 class="flatsome-section-title">Về CÔNG TY TNHH H&amp;H HỘI AN</h2>
                        </div>
                        <p class="text-xs md:text-sm text-gray-700 leading-relaxed mb-3">
                            <strong>CÔNG TY TNHH H&amp;H HỘI AN (hhtravel.com)</strong> là đơn vị uy tín hàng đầu chuyên cung cấp dịch vụ <strong>cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast</strong> và <strong>thuê xe du lịch có tài xế</strong> tại Hội An – Đà Nẵng – Huế.
                        </p>
                        <p class="text-xs md:text-sm text-gray-700 leading-relaxed mb-4">
                            Toàn bộ đội xe của chúng tôi đều là xe đời mới, được bảo dưỡng định kỳ và vệ sinh sạch sẽ trước mỗi hành trình. Cam kết giá công khai, không phát sinh chi phí ẩn, hỗ trợ xuất hóa đơn VAT và giao nhận xe tận nơi nhanh chóng.
                        </p>

                        <div class="grid grid-cols-2 gap-3 text-xs">
                            <div class="p-3 rounded-lg bg-[#F6F8FB] border border-blue-100">
                                <i class="fa-solid fa-shield-halved text-[#D97706] text-base mb-1"></i>
                                <p class="font-bold text-[#0B3D6B]">Xe Đời Mới 100%</p>
                                <p class="text-gray-600 mt-0.5">Kiểm tra an toàn &amp; bảo hiểm đầy đủ</p>
                            </div>
                            <div class="p-3 rounded-lg bg-[#F6F8FB] border border-blue-100">
                                <i class="fa-solid fa-clock text-[#D97706] text-base mb-1"></i>
                                <p class="font-bold text-[#0B3D6B]">Giao Xe 24/7</p>
                                <p class="text-gray-600 mt-0.5">Nhận xe tại sân bay, khách sạn Hội An</p>
                            </div>
                            <div class="p-3 rounded-lg bg-[#F6F8FB] border border-blue-100">
                                <i class="fa-solid fa-file-invoice-dollar text-[#D97706] text-base mb-1"></i>
                                <p class="font-bold text-[#0B3D6B]">Giá Minh Bạch</p>
                                <p class="text-gray-600 mt-0.5">Báo giá trọn gói, hỗ trợ hóa đơn VAT</p>
                            </div>
                            <div class="p-3 rounded-lg bg-[#F6F8FB] border border-blue-100">
                                <i class="fa-solid fa-headset text-[#D97706] text-base mb-1"></i>
                                <p class="font-bold text-[#0B3D6B]">Tư Vấn Tận Tâm</p>
                                <p class="text-gray-600 mt-0.5">Hotline &amp; Zalo: 0905.869.136</p>
                            </div>
                        </div>
                    </div>

                    <div class="mt-4 pt-3 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2 text-xs text-gray-600">
                        <span><i class="fa-solid fa-location-dot text-[#D97706] mr-1"></i> 566 Cửa Đại, Hội An, Đà Nẵng</span>
                        <span class="font-semibold text-[#0B3D6B]">MST: 4001283037</span>
                    </div>
                </div>

                <!-- Cột Phải: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
                <div id="form-bao-gia" class="lg:col-span-6 bg-[#0B3D6B] rounded-lg p-5 md:p-6 text-white shadow-sm">
                    <div class="border-b border-white/20 pb-3 mb-4">
                        <h2 class="text-sm md:text-base font-bold uppercase tracking-wide text-[#FCD34D]">
                            <i class="fa-solid fa-paper-plane mr-1.5"></i> Form Yêu Cầu &amp; Báo Giá Nhanh
                        </h2>
                        <p class="text-xs text-blue-100 mt-1">
                            Điền thông tin lịch trình của bạn, nhân viên H&amp;H Hội An sẽ báo giá tốt nhất trong 5 phút.
                        </p>
                    </div>

                    <form id="quoteForm" class="space-y-3 text-xs md:text-sm">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-medium text-blue-100 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nguyễn Văn A"
                                    class="w-full px-3 py-2 rounded-md bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-[#D97706]">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-blue-100 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="0905 xxx xxx"
                                    class="w-full px-3 py-2 rounded-md bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-[#D97706]">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-medium text-blue-100 mb-1">Dịch vụ / Dòng xe quan tâm</label>
                                <select id="qService"
                                    class="w-full px-3 py-2 rounded-md bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-[#D97706]">
                                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                                    <option value="Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)">Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)</option>
                                    <option value="Đưa đón Sân bay Đà Nẵng ↔ Hội An">Đưa đón Sân bay Đà Nẵng ↔ Hội An</option>
                                    <option value="Thuê xe đi Bà Nà / Huế / Cù Lao Chàm">Thuê xe đi Bà Nà / Huế / Cù Lao Chàm</option>
                                    <option value="Thuê xe cưới hỏi / Thuê xe theo tháng">Thuê xe cưới hỏi / Thuê xe theo tháng</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-blue-100 mb-1">Ngày nhận xe / Khởi hành</label>
                                <input id="qDate" type="date"
                                    class="w-full px-3 py-2 rounded-md bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-[#D97706]">
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-medium text-blue-100 mb-1">Điểm đón – Điểm đến &amp; Ghi chú</label>
                            <textarea id="qNote" rows="3" placeholder="Ví dụ: Đón tại sân bay Đà Nẵng lúc 14h, về khách sạn đường Cửa Đại, Hội An..."
                                class="w-full px-3 py-2 rounded-md bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-[#D97706]"></textarea>
                        </div>

                        <button type="submit"
                            class="w-full py-2.5 px-4 rounded-md bg-[#D97706] hover:bg-[#B45309] text-white font-bold uppercase tracking-wide text-xs md:text-sm transition shadow">
                            Gửi Yêu Cầu Báo Giá Ngay
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 8: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
             ========================================================= -->
        <section id="tin-tuc" class="bg-[#F6F7F9] py-6">
            <div class="hh-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Tin tức &amp; Cẩm nang du lịch Hội An</h2>
                    <span class="text-xs font-semibold text-[#0B3D6B]">Cập nhật mới nhất</span>
                </div>
                <div id="grid-tin-tuc" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 9: GOOGLE MAPS & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
             ========================================================= -->
        <section id="lien-he" class="hh-container py-7">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột Trái: Google Maps 566 Cửa Đại, Hội An -->
                <div class="lg:col-span-7 bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-[#F8FAFC] border-b border-gray-200 flex flex-wrap items-center justify-between gap-2">
                        <div class="text-xs md:text-sm font-bold text-[#0B3D6B]">
                            <i class="fa-solid fa-map-location-dot text-[#D97706] mr-1.5"></i>
                            566 Cửa Đại, Hội An, Đà Nẵng
                        </div>
                        <a href="https://share.google/Wwh6K7p1RfqVyE5SP" target="_blank" rel="noopener noreferrer"
                           class="inline-flex items-center gap-1.5 px-3 py-1 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-xs font-semibold transition">
                            <i class="fa-solid fa-diamond-turn-right"></i> Mở trên Google Maps
                        </a>
                    </div>
                    <div class="w-full h-[300px] md:h-[340px] bg-gray-100 relative">
                        <iframe
                            title="Bản đồ CÔNG TY TNHH H&H HỘI AN - 566 Cửa Đại, Hội An"
                            src="https://maps.google.com/maps?q=566%20C%E1%BB%ADa%20%C4%90%E1%BA%A1i,%20H%E1%BB%99i%20An&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Cột Phải: Fanpage Facebook H&H Hội An ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-lg"></i>
                                <span class="text-xs md:text-sm font-bold">Fanpage Facebook Chính Thức</span>
                            </div>
                            <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded-full">Phản hồi nhanh</span>
                        </div>

                        <!-- Khung giao diện Fanpage chuẩn trực quan -->
                        <div class="p-4">
                            <div class="relative rounded-lg overflow-hidden h-28 bg-[#0B3D6B] mb-3">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs=w800"
                                    onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w800';"
                                    alt="Ảnh bìa Fanpage H&H Hội An"
                                    class="w-full h-full object-cover opacity-80"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w200"
                                        alt="Avatar Fanpage H&H Hội An"
                                        class="w-12 h-12 rounded-full bg-white p-1 border-2 border-white object-contain shrink-0"
                                    >
                                    <div class="text-white min-w-0">
                                        <p class="font-bold text-sm truncate">CÔNG TY TNHH H&amp;H HỘI AN - H&amp;H Travel</p>
                                        <p class="text-[11px] text-gray-200">Thuê xe tự lái &amp; Du lịch Hội An - Đà Nẵng</p>
                                    </div>
                                </div>
                            </div>

                            <div class="space-y-2 text-xs text-gray-700 bg-gray-50 rounded-lg p-3 border border-gray-100">
                                <p class="font-semibold text-[#0B3D6B]">
                                    <i class="fa-solid fa-bullhorn text-[#D97706] mr-1"></i> Ưu đãi đặt xe trực tuyến trên Fanpage:
                                </p>
                                <p class="leading-relaxed">
                                    Giảm ngay đến <strong>15%</strong> khi đặt trước xe tự lái 4-5-7 chỗ, xe điện VinFast hoặc xe đưa đón sân bay Đà Nẵng ↔ Hội An. Nhắn tin ngay để xem ảnh xe thực tế!
                                </p>
                                <div class="flex flex-wrap gap-2 pt-1 text-[11px] text-gray-500">
                                    <span><i class="fa-solid fa-star text-amber-500"></i> 5.0/5 đánh giá</span>
                                    <span>•</span>
                                    <span><i class="fa-solid fa-phone text-[#1877F2]"></i> 0905.869.136</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="px-4 pb-4 flex items-center gap-2.5">
                        <a href="https://www.facebook.com/search/top?q=C%C3%94NG%20TY%20TNHH%20H%26H%20H%E1%BB%98I%20AN" target="_blank" rel="noopener noreferrer"
                           class="flex-1 inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-md bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs font-bold transition">
                            <i class="fa-brands fa-facebook-f"></i> Thích Fanpage
                        </a>
                        <a href="https://zalo.me/0905869136" target="_blank" rel="noopener noreferrer"
                           class="flex-1 inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-md bg-[#0068FF] hover:bg-[#0052CC] text-white text-xs font-bold transition">
                            <i class="fa-solid fa-comment-dots"></i> Nhắn Zalo Ngay
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
         ========================================================= -->
    <footer class="bg-[#07294A] text-gray-200 pt-8 pb-6 w-full">
        <div class="hh-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/15 text-xs md:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div>
                    <div class="flex items-center gap-2.5 mb-3">
                        <img src="https://lh3.googleusercontent.com/d/1EX76Ld5YaitwIdqtUdMjbPw22IOdpGql=w300"
                             alt="Logo CÔNG TY TNHH H&H HỘI AN"
                             class="h-10 w-auto bg-white rounded p-1 object-contain">
                        <div>
                            <p class="font-extrabold text-white text-sm">CÔNG TY TNHH H&amp;H HỘI AN</p>
                            <p class="text-[#FCD34D] text-xs font-semibold">hhtravel.com</p>
                        </div>
                    </div>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><i class="fa-solid fa-location-dot text-[#FCD34D] w-4"></i> 566 Cửa Đại, Hội An, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-[#FCD34D] w-4"></i> Hotline/Zalo: <a href="tel:0905869136" class="font-bold text-white hover:text-[#FCD34D]">0905.869.136</a></li>
                        <li><i class="fa-solid fa-globe text-[#FCD34D] w-4"></i> Website: hhtravel.com</li>
                        <li><i class="fa-solid fa-building text-[#FCD34D] w-4"></i> MST: 4001283037</li>
                    </ul>
                </div>

                <!-- Cột 2: Thuê xe tự lái -->
                <div>
                    <h3 class="text-white font-bold uppercase text-xs md:text-sm mb-3 pb-1.5 border-b border-[#D97706] inline-block">
                        Thuê xe tự lái
                    </h3>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#xe-4-cho-tu-lai" class="hover:text-[#FCD34D] transition">Thuê xe 4 chỗ tự lái</a></li>
                        <li><a href="#xe-5-cho-tu-lai" class="hover:text-[#FCD34D] transition">Thuê xe 5 chỗ tự lái</a></li>
                        <li><a href="#xe-7-cho-tu-lai" class="hover:text-[#FCD34D] transition">Thuê xe 7 chỗ tự lái</a></li>
                        <li><a href="#xe-dien-vinfast" class="hover:text-[#FCD34D] transition">Thuê xe điện VinFast</a></li>
                        <li><a href="#thue-xe-tu-lai" class="hover:text-[#FCD34D] transition">Thuê xe số sàn / Số tự động</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Xe có tài & Tuyến điểm -->
                <div>
                    <h3 class="text-white font-bold uppercase text-xs md:text-sm mb-3 pb-1.5 border-b border-[#D97706] inline-block">
                        Xe có tài &amp; Tuyến điểm
                    </h3>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#thue-xe-co-tai" class="hover:text-[#FCD34D] transition">Thuê xe 4 - 7 - 16 - 29 chỗ có tài</a></li>
                        <li><a href="#thue-xe-co-tai" class="hover:text-[#FCD34D] transition">Thuê xe Limousine cao cấp</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-[#FCD34D] transition">Đưa đón sân bay Đà Nẵng</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-[#FCD34D] transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-[#FCD34D] transition">Thuê xe đi Bà Nà Hills – Huế</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div>
                    <h3 class="text-white font-bold uppercase text-xs md:text-sm mb-3 pb-1.5 border-b border-[#D97706] inline-block">
                        Hỗ trợ khách hàng
                    </h3>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li><a href="#bang-gia" class="hover:text-[#FCD34D] transition">Bảng giá thuê xe mới nhất</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-[#FCD34D] transition">Đăng ký báo giá nhanh</a></li>
                        <li><a href="#tin-tuc" class="hover:text-[#FCD34D] transition">Cẩm nang &amp; Thủ tục thuê xe</a></li>
                        <li><a href="https://share.google/Wwh6K7p1RfqVyE5SP" target="_blank" rel="noopener noreferrer" class="hover:text-[#FCD34D] transition">Chỉ đường trên Google Maps</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
                <p>© 2026 CÔNG TY TNHH H&amp;H HỘI AN (hhtravel.com). Bảo lưu mọi quyền.</p>
                <p>Hotline hỗ trợ 24/7: <strong class="text-white">0905.869.136</strong></p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         ========================================================= -->
    <div class="hh-floating-contact">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=C%C3%94NG%20TY%20TNHH%20H%26H%20H%E1%BB%98I%20AN"
           target="_blank" rel="noopener noreferrer" aria-label="Facebook H&H Hội An"
           class="hh-float-btn bg-[#1877F2]">
            <i class="fa-brands fa-facebook-f text-lg"></i>
            <span class="hh-float-tooltip">Fanpage Facebook H&amp;H Hội An</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905869136"
           target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0905.869.136"
           class="hh-float-btn bg-[#0068FF] font-extrabold text-[11px] tracking-tight">
            <span>Zalo</span>
            <span class="hh-float-tooltip">Chat Zalo: 0905.869.136</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905869136" aria-label="Gọi Hotline 0905.869.136"
           class="hh-float-btn bg-[#C81E1E] hh-pulse-ring text-[#C81E1E]">
            <i class="fa-solid fa-phone-volume text-white text-base"></i>
            <span class="hh-float-tooltip">Gọi ngay: 0905.869.136</span>
        </a>
    </div>

    <!-- =========================================================
         MODAL XEM CHI TIẾT SẢN PHẨM / ĐẶT XE NHANH
         ========================================================= -->
    <div id="productModal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl max-h-[92vh] flex flex-col">
            <div class="px-4 py-3 bg-[#0B3D6B] text-white flex items-center justify-between">
                <h3 id="modalTitle" class="font-bold text-sm md:text-base truncate pr-2">Chi tiết xe</h3>
                <button type="button" onclick="closeProductModal()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 md:p-5 overflow-y-auto grid grid-cols-1 md:grid-cols-2 gap-4">
                <div class="relative rounded-lg overflow-hidden bg-gray-100 aspect-[4/3]">
                    <span id="modalBadge" class="flatsome-badge-sale">-12%</span>
                    <img id="modalImg" src="" alt="" class="w-full h-full object-cover">
                </div>
                <div class="flex flex-col justify-between text-xs md:text-sm">
                    <div>
                        <p id="modalCat" class="text-[11px] uppercase font-bold text-[#D97706] mb-1"></p>
                        <h4 id="modalName" class="text-base md:text-lg font-extrabold text-[#0B3D6B] mb-2"></h4>
                        <div class="flex items-baseline gap-2 mb-3">
                            <span id="modalOldPrice" class="text-xs text-gray-400 line-through"></span>
                            <span id="modalPrice" class="text-lg font-extrabold text-[#C81E1E]"></span>
                            <span id="modalUnit" class="text-xs text-gray-500"></span>
                        </div>
                        <ul id="modalSpecs" class="space-y-1.5 text-xs text-gray-700 bg-gray-50 p-3 rounded-lg border border-gray-100 mb-3"></ul>
                    </div>

                    <div class="flex flex-col gap-2">
                        <button id="modalAddCartBtn" type="button"
                            class="w-full py-2.5 rounded-md bg-[#0B3D6B] hover:bg-[#07294A] text-white font-bold text-xs md:text-sm transition">
                            <i class="fa-solid fa-cart-plus mr-1.5"></i> Thêm vào giỏ hàng
                        </button>
                        <div class="grid grid-cols-2 gap-2">
                            <a href="tel:0905869136"
                               class="py-2 rounded-md bg-[#C81E1E] hover:bg-red-800 text-white font-bold text-xs text-center transition">
                                <i class="fa-solid fa-phone mr-1"></i> Gọi 0905.869.136
                            </a>
                            <a href="https://zalo.me/0905869136" target="_blank" rel="noopener noreferrer"
                               class="py-2 rounded-md bg-[#0068FF] hover:bg-blue-700 text-white font-bold text-xs text-center transition">
                                <i class="fa-solid fa-comment-dots mr-1"></i> Nhắn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- =========================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
         ========================================================= -->
    <div id="articleModal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl max-h-[90vh] flex flex-col">
            <div class="px-4 py-3 bg-[#0B3D6B] text-white flex items-center justify-between">
                <h3 class="font-bold text-sm uppercase">Cẩm nang H&amp;H Hội An</h3>
                <button type="button" onclick="closeArticleModal()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 md:p-6 overflow-y-auto">
                <img id="articleModalImg" src="" alt="" class="w-full h-48 md:h-60 object-cover rounded-lg mb-4">
                <p id="articleModalDate" class="text-xs text-[#D97706] font-semibold mb-1"></p>
                <h4 id="articleModalTitle" class="text-base md:text-xl font-extrabold text-[#0B3D6B] mb-3"></h4>
                <div id="articleModalBody" class="text-xs md:text-sm text-gray-700 leading-relaxed space-y-2.5"></div>
            </div>
        </div>
    </div>

    <!-- =========================================================
         DRAWER GIỎ HÀNG THUÊ XE
         ========================================================= -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-[95] hidden"></div>
    <aside id="cartDrawer"
        class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[100] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="px-4 py-3.5 bg-[#0B3D6B] text-white flex items-center justify-between">
            <h3 class="font-bold text-sm uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping text-[#FCD34D]"></i> Giỏ hàng đặt xe
            </h3>
            <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cartTotalText" class="text-base font-extrabold text-[#C81E1E]">0₫</span>
            </div>
            <button type="button" onclick="checkoutCart()"
                class="w-full py-2.5 rounded-md bg-[#D97706] hover:bg-[#B45309] text-white font-bold text-xs md:text-sm uppercase transition">
                Gửi Đơn Đặt Xe Ngay
            </button>
        </div>
    </aside>

    <!-- THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) -->
    <div id="toastBox"
        class="fixed top-5 left-1/2 -translate-x-1/2 z-[120] hidden max-w-[92vw] bg-[#0B3D6B] text-white px-4 py-2.5 rounded-lg shadow-xl text-xs md:text-sm font-medium border-l-4 border-[#D97706]">
    </div>

    <!-- =========================================================
         JAVASCRIPT XỬ LÝ DỮ LIỆU, BANNER 3 GIÂY, TÌM KIẾM & GIỎ HÀNG
         ========================================================= -->
    <script>
        /**
         * Tạo URL ảnh trực tiếp từ Google Drive ID + fallback an toàn
         */
        function driveImg(id) {
            return `https://lh3.googleusercontent.com/d/${id}=w800`;
        }

        function driveFallback(id, label) {
            return `this.onerror=null;this.src='https://drive.google.com/thumbnail?id=${id}&sz=w800';this.onerror=function(){this.src='https://placehold.co/600x450/0B3D6B/FFFFFF?text=${encodeURIComponent(label)}';};`;
        }

        /**
         * DANH SÁCH ĐẦY ĐỦ SẢN PHẨM & DỊCH VỤ CỦA CÔNG TY TNHH H&H HỘI AN
         */
        const PRODUCTS = [
            // 1. THUÊ XE 4 CHỖ TỰ LÁI
            {
                id: 'vios-2021',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE VIOS 2021 AT',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 750000,
                price: 650000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Hộp số: Tự động (AT) • Có hỗ trợ số sàn', 'Nhiên liệu: Xăng tiết kiệm 5.5L/100km', 'Giao xe tận nơi Hội An – Đà Nẵng', 'Thủ tục: CCCD + GPLX hạng B1/B2']
            },
            {
                id: 'cerato-2020',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE KIA CERATO 2020 AT',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 850000,
                price: 750000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Hộp số: Tự động (AT) êm ái', 'Nội thất ghế da rộng rãi, màn hình giải trí', 'Giao xe tận nơi Hội An – Đà Nẵng', 'Thủ tục nhanh gọn, minh bạch']
            },
            {
                id: 'mazda3-2019',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE MAZDA 3 2019',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 850000,
                price: 750000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Hộp số: Tự động (AT) thể thao', 'Thiết kế KODO sang trọng, camera lùi sắc nét', 'Giao xe tận nơi Hội An – Đà Nẵng', 'Vệ sinh khử khuẩn sạch sẽ trước khi giao']
            },
            {
                id: 'elantra-2020',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE ELANTRA 2020 AT',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 850000,
                price: 750000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Hộp số: Tự động (AT) mượt mà', 'Khoang hành khách rộng, điều hòa mát sâu', 'Giao xe tận nơi Hội An – Đà Nẵng', 'Hỗ trợ kỹ thuật 24/7 suốt hành trình']
            },

            // 2. THUÊ XE 5 CHỖ TỰ LÁI
            {
                id: 'peugeot-3008',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE PEUGEOT 3008 2020',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1200000,
                price: 1050000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV 5 chỗ châu Âu sang trọng, cửa sổ trời', 'Hộp số: Tự động 6 cấp, vận hành đầm chắc', 'Phù hợp đi gia đình, công tác, du lịch dài ngày', 'Giao xe tận nơi Hội An – Đà Nẵng']
            },
            {
                id: 'cx5-2021',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE CX5 2021',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1100000,
                price: 950000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV 5 chỗ gầm cao rộng rãi, cốp lớn', 'Hộp số: Tự động (AT), màn hình HUD & loa Bose', 'Đi đường đèo Hải Vân, Bà Nà cực kỳ an toàn', 'Giao xe nhanh tại Hội An – Đà Nẵng']
            },
            {
                id: 'cx3-2023',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE MAZDA CX-3 2023',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 950000,
                price: 850000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Đời mới 2023, gầm cao linh hoạt trong phố', 'Hộp số: Tự động (AT), tiết kiệm nhiên liệu', 'Trang bị an toàn i-Activsense hiện đại', 'Giao xe tận nơi Hội An – Đà Nẵng']
            },
            {
                id: 'sonet-2023',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE KIA SONET 2023',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 900000,
                price: 800000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV đô thị 5 chỗ đời 2023 trẻ trung', 'Hộp số: Tự động, Apple CarPlay / Android Auto', 'Dễ lái, gọn gàng khi di chuyển phố cổ Hội An', 'Giao xe tận nơi, thủ tục đơn giản']
            },

            // 3. THUÊ XE 7 CHỖ TỰ LÁI
            {
                id: 'sedona-2019',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE SEDONA 2019',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['MPV 7 chỗ cỡ lớn, cửa trượt điện tiện lợi', 'Khoang hành lý cực rộng cho gia đình đông người', 'Hộp số tự động, điều hòa 3 vùng độc lập', 'Giao xe tận nơi Hội An – Đà Nẵng']
            },
            {
                id: 'xpander-2022',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE XPANDER 2022 AT',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 950000,
                price: 850000,
                unit: '/ngày',
                transmission: 'MT',
                specs: ['7 chỗ thực dụng, cực kỳ tiết kiệm xăng', 'Có sẵn bản Tự động (AT) & hỗ trợ Số sàn (MT)', 'Gầm cao thoáng, dễ vận hành mọi cung đường', 'Giao xe nhanh tại 566 Cửa Đại hoặc tận nơi']
            },
            {
                id: 'carnival-2022',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE CARNIVAL 2022',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 1900000,
                price: 1650000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Chuyên cơ mặt đất 7 chỗ hạng sang đời 2022', 'Ghế thương gia chỉnh điện, cửa lùa tự động', 'Không gian siêu rộng, cách âm tuyệt vời', 'Phục vụ gia đình VIP, đối tác doanh nghiệp']
            },
            {
                id: 'sorento-2021',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE KIA SORENTO 2021',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1350000,
                price: 1150000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV 7 chỗ thế hệ mới mạnh mẽ & sang trọng', 'Camera 360 độ, cảnh báo điểm mù an toàn', 'Hộp số tự động mượt mà, gầm cao vững chắc', 'Giao xe tận nơi Hội An – Đà Nẵng']
            },

            // 4. THUÊ XE ĐIỆN VINFAST
            {
                id: 'vinfast-vf5',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'VinFast VF5',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 800000,
                price: 700000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['Xe điện 5 chỗ nhỏ gọn, vận hành êm ái không mùi xăng', 'Tiết kiệm chi phí sạc tối đa cho chuyến du lịch', 'Trạm sạc phủ khắp Hội An – Đà Nẵng – Huế', 'Giao xe đầy pin, hướng dẫn sử dụng chi tiết']
            },
            {
                id: 'vinfast-vf6',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'VinFast VF6',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 1000000,
                price: 890000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV điện hạng B thiết kế Ý hiện đại, mạnh mẽ', 'Trợ lý ảo thông minh, màn hình cảm ứng lớn', 'Vận hành êm ái, tăng tốc mượt mà', 'Giao xe tận nơi Hội An – Đà Nẵng']
            },
            {
                id: 'vinfast-vf7',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'VinFast VF7',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1250000,
                price: 1100000,
                unit: '/ngày',
                transmission: 'AT',
                specs: ['SUV điện hạng C thể thao đẳng cấp, nội thất rộng', 'Quãng đường di chuyển xa, công nghệ ADAS an toàn', 'Trải nghiệm lái xe xanh cực kỳ ấn tượng', 'Hỗ trợ đặt thêm VinFast VF8 theo nhu cầu']
            },

            // 5. THUÊ XE CÓ TÀI XẾ
            {
                id: 'co-tai-4-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 4 chỗ có tài',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 300000,
                price: 250000,
                unit: '/chuyến',
                transmission: 'AT',
                specs: ['Phù hợp nhóm 1–3 khách kèm hành lý', 'Xe sedan đời mới máy lạnh mát sâu', 'Tài xế địa phương rành đường, lịch sự, đúng giờ', 'Giá đã gồm xăng xe, cầu đường, bến bãi']
            },
            {
                id: 'co-tai-7-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 7 chỗ có tài',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 350000,
                price: 300000,
                unit: '/chuyến',
                transmission: 'AT',
                specs: ['Phù hợp gia đình 4–6 khách thoải mái', 'Các dòng xe Xpander, Veloz, Fortuner, Carnival', 'Đón tận cửa khách sạn, sân bay có bảng tên', 'Hỗ trợ ghế trẻ em miễn phí khi báo trước']
            },
            {
                id: 'co-tai-16-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 16 chỗ',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 550000,
                price: 450000,
                unit: '/chuyến',
                transmission: 'MT',
                specs: ['Ford Transit / Hyundai Solati 16 chỗ đời mới', 'Khoang rộng rãi cho đoàn 8–14 khách', 'Điều hòa trần mát lạnh từng hàng ghế', 'Xuất hóa đơn VAT cho công ty, đoàn tour']
            },
            {
                id: 'co-tai-29-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 29 chỗ',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/chuyến',
                transmission: 'MT',
                specs: ['Thaco / Samco / Hyundai County 29 chỗ cao cấp', 'Hầm hành lý lớn, micro hướng dẫn viên đầy đủ', 'Phục vụ đoàn công ty, trường học, tour du lịch', 'Tài xế kinh nghiệm đường dài trên 10 năm']
            },
            {
                id: 'co-tai-limousine',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe Limousine cao cấp',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 1100000,
                price: 900000,
                unit: '/chuyến',
                transmission: 'AT',
                specs: ['D-Car Limousine VIP 9 chỗ ghế massage thương gia', 'Trang bị TV, Wifi tốc độ cao, cổng sạc USB', 'Phục vụ đón VIP, đối tác, gia đình nghỉ dưỡng', 'Đón trả tận nơi tại Hội An – Đà Nẵng – Huế']
            },

            // 6. DỊCH VỤ & TUYẾN ĐIỂM
            {
                id: 'dv-san-bay',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Đưa đón sân bay Đà Nẵng',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 300000,
                price: 250000,
                unit: '/lượt',
                transmission: 'AT',
                specs: ['Đưa đón 2 chiều Sân bay Đà Nẵng ↔ Hội An', 'Theo dõi giờ bay thực tế, không tính phí chờ trễ chuyến', 'Đón tận sảnh ga đến, hỗ trợ hành lý tận tình', 'Giá trọn gói đã bao gồm vé vào cổng sân bay']
            },
            {
                id: 'dv-cu-lao-cham',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 550000,
                price: 450000,
                unit: '/tuyến',
                transmission: 'AT',
                specs: ['Đưa đón từ Đà Nẵng / Hội An đến cảng Cửa Đại đi Cù Lao Chàm', 'Đón đúng giờ tàu cano xuất bến & đón chiều về', 'Tư vấn miễn phí đặt vé cano & nhà hàng hải sản', 'Xe riêng sạch sẽ, không ghép khách']
            },
            {
                id: 'dv-ba-na',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 1050000,
                price: 900000,
                unit: '/khứ hồi',
                transmission: 'AT',
                specs: ['Xe riêng đi và về trong ngày, thời gian linh hoạt', 'Tài xế chờ sẵn tại bãi đỗ chân núi Bà Nà / Núi Thần Tài', 'Thoải mái nghỉ ngơi trên xe sau ngày dài vui chơi', 'Hỗ trợ mua vé cáp treo giá ưu đãi']
            },
            {
                id: 'dv-hue-lang-co',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Huế – Lăng Cô',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1500000,
                price: 1300000,
                unit: '/chuyến',
                transmission: 'AT',
                specs: ['Hành trình qua Đèo Hải Vân – Đầm Lập An – Vịnh Lăng Cô', 'Ghé check-in điểm đẹp theo yêu cầu miễn phí', 'Có gói 1 chiều hoặc tham quan Đại Nội Huế trong ngày', 'Xe đời mới 4-7-16 chỗ, tài xế am hiểu cung đường']
            },
            {
                id: 'dv-cuoi-hoi',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1800000,
                price: 1500000,
                unit: '/gói',
                transmission: 'AT',
                specs: ['Xe hoa rước dâu đời mới bóng đẹp & dàn xe đưa đón họ hàng', 'Hỗ trợ trang trí hoa cưới đồng bộ theo yêu cầu', 'Tài xế ăn mặc lịch sự, đúng giờ hoàng đạo', 'Nhận hợp đồng hội nghị, sự kiện doanh nghiệp']
            },
            {
                id: 'dv-theo-thang',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe theo tháng',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 16000000,
                price: 14000000,
                unit: '/tháng',
                transmission: 'AT',
                specs: ['Cho thuê xe tự lái hoặc có tài theo tháng cho chuyên gia & công ty', 'Hợp đồng rõ ràng, xuất hóa đơn VAT đầy đủ', 'Miễn phí bảo dưỡng định kỳ, đổi xe ngay nếu có sự cố', 'Chiết khấu cao khi ký hợp đồng từ 3–12 tháng']
            }
        ];

        /**
         * DANH SÁCH BÀI VIẾT TIN TỨC TRANG CHỦ
         */
        const ARTICLES = [
            {
                title: 'Kinh nghiệm thuê xe tự lái Hội An – Đà Nẵng tiết kiệm & an toàn 2026',
                date: '15/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp giấy tờ cần chuẩn bị, mẹo kiểm tra xe trước khi nhận và các lưu ý khi tự lái tham quan Hội An – Đà Nẵng.',
                content: [
                    'Thuê xe tự lái đang là lựa chọn yêu thích của các gia đình và nhóm bạn khi du lịch Hội An – Đà Nẵng nhờ sự chủ động về thời gian và không gian riêng tư.',
                    '1. Thủ tục đơn giản tại H&H Hội An: Bạn chỉ cần chuẩn bị CCCD gắn chip, Giấy phép lái xe hợp lệ và đặt cọc linh hoạt.',
                    '2. Kiểm tra kỹ tình trạng xe: Trước khi xuất phát, nhân viên H&H Hội An sẽ cùng bạn quay video ngoại thất, kiểm tra mức nhiên liệu/pin và hướng dẫn sử dụng các tính năng trên xe.',
                    '3. Đặt sớm dịp cuối tuần & lễ Tết qua Hotline/Zalo 0905.869.136 để chọn được dòng xe ưng ý với mức giá ưu đãi nhất.'
                ]
            },
            {
                title: 'Bảng giá đưa đón sân bay Đà Nẵng về Hội An mới nhất không phát sinh',
                date: '10/12/2026',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                excerpt: 'Cập nhật giá trọn gói xe 4 chỗ từ 250K, xe 7 chỗ từ 300K đón tận sảnh sân bay Đà Nẵng về phố cổ Hội An.',
                content: [
                    'Quãng đường từ sân bay quốc tế Đà Nẵng về trung tâm Hội An khoảng 30km, thời gian di chuyển trung bình 45 – 50 phút.',
                    'Với dịch vụ xe riêng của CÔNG TY TNHH H&H HỘI AN, giá niêm yết trọn gói chỉ từ 250.000₫ cho xe 4 chỗ và 300.000₫ cho xe 7 chỗ — đã bao gồm phí vào cổng sân bay và cầu đường.',
                    'Tài xế sẽ chủ động theo dõi mã chuyến bay để đón bạn đúng giờ dù máy bay hạ cánh sớm hay trễ, đảm bảo hành trình khởi đầu trọn vẹn nhất.'
                ]
            },
            {
                title: 'Lịch trình du lịch Hội An – Bà Nà Hills – Huế 3 ngày 2 đêm bằng xe riêng',
                date: '04/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý cung đường khám phá trọn vẹn miền Trung với lịch trình tối ưu thời gian di chuyển và chi phí hợp lý.',
                content: [
                    'Ngày 1: Đón tại sân bay Đà Nẵng – tham quan Ngũ Hành Sơn – nhận phòng khách sạn và dạo phố cổ Hội An về đêm.',
                    'Ngày 2: Khởi hành đi Sun World Bà Nà Hills check-in Cầu Vàng, Làng Pháp – chiều về tắm biển An Bàng / Cửa Đại.',
                    'Ngày 3: Vượt Đèo Hải Vân hùng vĩ, dừng chân tại Vịnh Lăng Cô, khám phá Đại Nội Huế và Chùa Thiên Mụ.',
                    'Liên hệ H&H Hội An (0905.869.136) để được tư vấn gói thuê xe riêng hoặc tự lái phù hợp nhất cho lịch trình của gia đình bạn.'
                ]
            },
            {
                title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 vi vu phố cổ Hội An',
                date: '28/11/2026',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                excerpt: 'Xu hướng du lịch xanh với dàn xe điện VinFast vận hành êm ái, không mùi xăng và trạm sạc thuận tiện khắp miền Trung.',
                content: [
                    'Dàn xe điện VinFast VF5, VF6, VF7 tại H&H Hội An được rất nhiều du khách lựa chọn nhờ cảm giác lái mượt mà, khoang xe yên tĩnh và thân thiện môi trường.',
                    'Hệ thống trạm sạc nhanh VinFast hiện đã phủ dày đặc tại Hội An, Đà Nẵng và Huế giúp bạn hoàn toàn yên tâm di chuyển mọi cung đường.',
                    'Mỗi chiếc xe điện trước khi giao đều được H&H Hội An sạc đầy pin, vệ sinh sạch đẹp và hỗ trợ kỹ thuật 24/7.'
                ]
            }
        ];

        // Trạng thái giỏ hàng & bộ lọc
        let cart = [];
        let currentTransmissionFilter = 'all';

        /**
         * Định dạng tiền VNĐ
         */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /**
         * Tính phần trăm giảm giá chuẩn Flatsome
         */
        function calcDiscount(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        /**
         * Tạo HTML cho 1 Card sản phẩm chuẩn Flatsome
         */
        function createProductCardHTML(p) {
            const discount = calcDiscount(p.oldPrice, p.price);
            return `
                <article class="flatsome-product-card">
                    ${discount > 0 ? `<span class="flatsome-badge-sale">-${discount}%</span>` : ''}
                    <div class="flatsome-product-thumb" onclick="openProductModal('${p.id}')">
                        <img
                            src="${driveImg(p.driveId)}"
                            onerror="${driveFallback(p.driveId, p.name)}"
                            alt="${p.name}"
                            loading="lazy"
                        >
                    </div>
                    <div class="p-2.5 md:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] text-gray-400 uppercase font-medium truncate mb-0.5">${p.categoryLabel}</p>
                            <h3 class="flatsome-product-name" onclick="openProductModal('${p.id}')">${p.name}</h3>
                        </div>
                        <div>
                            <div class="flatsome-price-wrap">
                                ${p.oldPrice ? `<span class="flatsome-price-old">${formatVND(p.oldPrice)}</span>` : ''}
                                <span class="flatsome-price-new">${formatVND(p.price)}<span class="text-[10px] font-normal text-gray-500">${p.unit}</span></span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                    class="flex-1 py-1.5 px-2 rounded bg-[#0B3D6B] hover:bg-[#D97706] text-white text-[11px] font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Đặt xe
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')"
                                    class="py-1.5 px-2.5 rounded border border-gray-200 hover:border-[#0B3D6B] text-[#0B3D6B] text-[11px] font-semibold transition"
                                    title="Xem chi tiết">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Hiển thị toàn bộ các danh mục sản phẩm ra trang chủ
         */
        function renderAllSections() {
            const selfDriveFilter = (p) => {
                if (currentTransmissionFilter === 'all') return true;
                if (currentTransmissionFilter === 'MT') return p.transmission === 'MT' || p.id === 'vios-2021';
                return p.transmission === 'AT';
            };

            const mapGrids = [
                { cat: '4-cho', el: 'grid-4-cho', useFilter: true },
                { cat: '5-cho', el: 'grid-5-cho', useFilter: true },
                { cat: '7-cho', el: 'grid-7-cho', useFilter: true },
                { cat: 'xe-dien', el: 'grid-xe-dien', useFilter: true },
                { cat: 'co-tai', el: 'grid-co-tai', useFilter: false },
                { cat: 'dich-vu', el: 'grid-dich-vu', useFilter: false }
            ];

            mapGrids.forEach(({ cat, el, useFilter }) => {
                const container = document.getElementById(el);
                if (!container) return;
                let items = PRODUCTS.filter(p => p.category === cat);
                if (useFilter) items = items.filter(selfDriveFilter);

                if (items.length === 0) {
                    container.innerHTML = `<div class="col-span-full text-xs text-gray-500 py-3 bg-gray-50 rounded-lg text-center">Hiện đang lọc theo tùy chọn hộp số. Liên hệ 0905.869.136 để đặt xe số sàn theo yêu cầu!</div>`;
                } else {
                    container.innerHTML = items.map(createProductCardHTML).join('');
                }
            });
        }

        /**
         * Lọc hộp số xe tự lái (Số tự động AT / Số sàn MT)
         */
        function filterTransmission(type) {
            currentTransmissionFilter = type;
            document.querySelectorAll('.trans-filter-btn').forEach(btn => {
                const isActive = btn.dataset.filter === type;
                btn.className = isActive
                    ? 'trans-filter-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#0B3D6B] text-white transition'
                    : 'trans-filter-btn px-3 py-1 rounded-full text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 transition';
            });
            renderAllSections();
        }

        /**
         * Render danh mục bài viết trang chủ
         */
        function renderArticles() {
            const container = document.getElementById('grid-tin-tuc');
            if (!container) return;
            container.innerHTML = ARTICLES.map((art, idx) => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col shadow-sm hover:shadow-md transition cursor-pointer"
                         onclick="openArticleModal(${idx})">
                    <div class="w-full aspect-[16/10] overflow-hidden bg-gray-100">
                        <img
                            src="${driveImg(art.driveId)}"
                            onerror="${driveFallback(art.driveId, 'Tin tức H&H')}"
                            alt="${art.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <span class="text-[10px] font-semibold text-[#D97706]">${art.date}</span>
                            <h3 class="text-xs md:text-[13.5px] font-bold text-[#0B3D6B] leading-snug mt-1 mb-1.5 line-clamp-2">
                                ${art.title}
                            </h3>
                            <p class="text-[11px] text-gray-600 leading-relaxed line-clamp-2 hidden sm:block">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="inline-flex items-center gap-1 text-[11px] font-semibold text-[#0B3D6B] hover:text-[#D97706] mt-2">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[9px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT ĐIỆN THOẠI
           ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerTimer = null;

        function updateBannerUI() {
            const track = document.getElementById('bannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.className = 'banner-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-[#D97706] transition-all';
                } else {
                    dot.className = 'banner-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/60 hover:bg-white transition-all';
                }
            });
        }

        function goToSlide(idx) {
            currentSlide = (idx + totalSlides) % totalSlides;
            updateBannerUI();
            restartBannerAutoplay();
        }

        function restartBannerAutoplay() {
            if (bannerTimer) clearInterval(bannerTimer);
            // Tự trượt đúng 3 giây (3000ms)
            bannerTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateBannerUI();
            }, 3000);
        }

        function initBannerSlider() {
            document.getElementById('bannerPrev')?.addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('bannerNext')?.addEventListener('click', () => goToSlide(currentSlide + 1));
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => goToSlide(Number(dot.dataset.index)));
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại
            const viewport = document.getElementById('heroBannerSlider');
            let touchStartX = 0;
            viewport?.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            viewport?.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
            }, { passive: true });

            restartBannerAutoplay();
        }

        /* =========================================================
           TÌM KIẾM SẢN PHẨM TRÊN HEADER
           ========================================================= */
        function handleSearch(query) {
            const q = query.trim().toLowerCase();
            const sec = document.getElementById('searchResultsSection');
            const grid = document.getElementById('searchResultsGrid');
            const title = document.getElementById('searchResultsTitle');

            if (!q) {
                sec.classList.add('hidden');
                return;
            }

            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.categoryLabel.toLowerCase().includes(q)
            );

            sec.classList.remove('hidden');
            title.textContent = `Kết quả tìm kiếm cho "${query.trim()}" (${matched.length})`;

            if (matched.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-6 text-center text-xs md:text-sm text-gray-500 bg-gray-50 rounded-lg">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0905.869.136</strong> để được hỗ trợ ngay!</div>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            document.getElementById('searchResultsSection').classList.add('hidden');
        }

        /* =========================================================
           GIỎ HÀNG & MODAL SẢN PHẨM
           ========================================================= */
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => box.classList.add('hidden'), 3200);
        }

        function openProductModal(id) {
            const p = PRODUCTS.find(x => x.id === id);
            if (!p) return;
            const discount = calcDiscount(p.oldPrice, p.price);

            document.getElementById('modalTitle').textContent = p.name;
            document.getElementById('modalCat').textContent = p.categoryLabel;
            document.getElementById('modalName').textContent = p.name;
            document.getElementById('modalOldPrice').textContent = p.oldPrice ? formatVND(p.oldPrice) : '';
            document.getElementById('modalPrice').textContent = formatVND(p.price);
            document.getElementById('modalUnit').textContent = p.unit;
            document.getElementById('modalBadge').textContent = `-${discount}%`;
            document.getElementById('modalBadge').style.display = discount > 0 ? 'flex' : 'none';

            const img = document.getElementById('modalImg');
            img.src = driveImg(p.driveId);
            img.alt = p.name;
            img.onerror = function() {
                this.onerror = null;
                this.src = `https://drive.google.com/thumbnail?id=${p.driveId}&sz=w800`;
            };

            document.getElementById('modalSpecs').innerHTML = p.specs
                .map(s => `<li><i class="fa-solid fa-check text-[#D97706] mr-1.5"></i>${s}</li>`)
                .join('');

            document.getElementById('modalAddCartBtn').onclick = () => {
                addToCart(p.id);
                closeProductModal();
            };

            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openArticleModal(idx) {
            const art = ARTICLES[idx];
            if (!art) return;
            const img = document.getElementById('articleModalImg');
            img.src = driveImg(art.driveId);
            img.alt = art.title;
            document.getElementById('articleModalDate').textContent = `Đăng ngày ${art.date} • CÔNG TY TNHH H&H HỘI AN`;
            document.getElementById('articleModalTitle').textContent = art.title;
            document.getElementById('articleModalBody').innerHTML = art.content.map(p => `<p>${p}</p>`).join('');

            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function addToCart(id) {
            const p = PRODUCTS.find(x => x.id === id);
            if (!p) return;
            const existing = cart.find(c => c.id === id);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...p, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${p.name}" vào giỏ hàng đặt xe!`);
        }

        function updateCartQty(id, delta) {
            const item = cart.find(c => c.id === id);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== id);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            document.getElementById('cartCountBadge').textContent = totalQty;
            document.getElementById('cartTotalText').textContent = formatVND(totalMoney);

            const container = document.getElementById('cartItemsContainer');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-gray-400 text-xs">
                        <i class="fa-solid fa-car-side text-3xl mb-2 text-gray-300"></i>
                        <p>Giỏ hàng đặt xe của bạn đang trống.</p>
                        <p class="mt-1">Hãy chọn dòng xe hoặc tuyến điểm bạn muốn đặt!</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${driveImg(item.driveId)}" alt="${item.name}" class="w-16 h-14 rounded object-cover shrink-0 bg-gray-100">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-[#0B3D6B] truncate">${item.name}</p>
                        <p class="text-xs font-bold text-[#C81E1E] mt-0.5">${formatVND(item.price)} <span class="text-[10px] font-normal text-gray-500">${item.unit}</span></p>
                        <div class="flex items-center justify-between mt-1.5">
                            <div class="inline-flex items-center border border-gray-200 rounded">
                                <button type="button" onclick="updateCartQty('${item.id}', -1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">-</button>
                                <span class="px-2.5 py-0.5 text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="updateCartQty('${item.id}', 1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">+</button>
                            </div>
                            <button type="button" onclick="updateCartQty('${item.id}', -999)" class="text-[11px] text-gray-400 hover:text-red-600">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function checkoutCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 dòng xe trước khi gửi đơn!');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            closeCart();
            prefillQuote(`Đặt xe từ giỏ hàng: ${summary}`);
        }

        function prefillQuote(text) {
            const note = document.getElementById('qNote');
            if (note) note.value = text;
            document.getElementById('form-bao-gia')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
            showToast('Đã điền thông tin vào form báo giá bên dưới!');
        }

        /* =========================================================
           MENU MOBILE DRAWER & KHỞI TẠO TRANG
           ========================================================= */
        function initMobileDrawer() {
            const drawer = document.getElementById('mobileDrawer');
            const backdrop = document.getElementById('mobileDrawerBackdrop');

            const openFn = () => {
                backdrop.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            };
            const closeFn = () => {
                backdrop.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            };

            document.getElementById('mobileMenuBtn')?.addEventListener('click', openFn);
            document.getElementById('closeMobileDrawer')?.addEventListener('click', closeFn);
            backdrop?.addEventListener('click', closeFn);

            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', closeFn);
            });

            document.querySelectorAll('.mobile-accordion-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const panel = btn.nextElementSibling;
                    const icon = btn.querySelector('i');
                    panel.classList.toggle('hidden');
                    icon?.classList.toggle('rotate-180');
                });
            });
        }

        window.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            renderArticles();
            updateCartUI();
            initBannerSlider();
            initMobileDrawer();

            // Sự kiện Giỏ hàng
            document.getElementById('openCartBtn')?.addEventListener('click', openCart);
            document.getElementById('closeCartBtn')?.addEventListener('click', closeCart);
            document.getElementById('cartBackdrop')?.addEventListener('click', closeCart);

            // Sự kiện Tìm kiếm
            document.getElementById('headerSearchForm')?.addEventListener('submit', (e) => {
                e.preventDefault();
                handleSearch(document.getElementById('searchInput').value);
            });

            // Sự kiện đóng Modal khi bấm ra ngoài
            document.getElementById('productModal')?.addEventListener('click', (e) => {
                if (e.target.id === 'productModal') closeProductModal();
            });
            document.getElementById('articleModal')?.addEventListener('click', (e) => {
                if (e.target.id === 'articleModal') closeArticleModal();
            });

            // Sự kiện gửi Form yêu cầu báo giá
            document.getElementById('quoteForm')?.addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
                    return;
                }
                showToast(`Cảm ơn ${name}! Yêu cầu báo giá đã được gửi, H&H Hội An sẽ liên hệ số ${phone} ngay.`);
                e.target.reset();
            });
        });
    </script>
</body>
</html>
