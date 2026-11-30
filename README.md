<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>關卡二：陸地生態 —— 宮燈大道的里山共生</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 FontAwesome 圖示庫 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Microsoft JhengHei"', '"微軟正黑體"', 'sans-serif'],
                        serif: ['"Microsoft JhengHei"', '"微軟正黑體"', 'sans-serif'],
                    },
                    colors: {
                        'primary-teal': '#006D6F',    /* 主色一：深藍綠 */
                        'primary-blue': '#007BA7',    /* 主色二：天青藍 */
                        'surface-bg': '#F4F8F9',      /* 清爽淺藍灰底色 */
                    }
                }
            }
        }
    </script>
    <style>
        /* 自定義平滑過渡與簡約背景紋理 */
        body {
            font-family: "Microsoft JhengHei", "微軟正黑體", sans-serif;
            background-color: #F4F8F9;
            background-image: radial-gradient(#006D6F15 1px, transparent 1px);
            background-size: 20px 20px;
        }
        .page-section {
            display: none;
            animation: fadeIn 0.4s ease-out forwards;
        }
        .page-section.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* 雙主色裝飾邊框 */
        .theme-border {
            border-top: 6px solid #006D6F;
            border-bottom: 4px solid #007BA7;
        }
    </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col justify-between">

    <!-- 頂部導覽列 (進度指示與快速切換) -->
    <header class="bg-white/95 backdrop-blur-md shadow-sm sticky top-0 z-40 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center space-x-2 cursor-pointer" onclick="navigateTo('home')">
                <span class="bg-primary-blue text-white text-xs font-bold px-2.5 py-1 rounded-full">STAGE 02</span>
                <h1 class="font-serif font-bold text-base sm:text-lg text-primary-teal truncate">宮燈大道的里山共生</h1>
            </div>
            
            <!-- 步驟進度指示器 -->
            <nav class="flex items-center space-x-1 sm:space-x-2 text-xs sm:text-sm">
                <button onclick="navigateTo('home')" id="nav-home" class="nav-btn px-2.5 py-1.5 rounded-lg font-medium transition bg-primary-teal text-white">首頁</button>
                <span class="text-slate-300"><i class="fa-solid fa-chevron-right text-xs"></i></span>
                <button onclick="navigateTo('hint')" id="nav-hint" class="nav-btn px-2.5 py-1.5 rounded-lg font-medium transition text-slate-600 hover:bg-slate-100">提示</button>
                <span class="text-slate-300"><i class="fa-solid fa-chevron-right text-xs"></i></span>
                <button onclick="navigateTo('learn')" id="nav-learn" class="nav-btn px-2.5 py-1.5 rounded-lg font-medium transition text-slate-600 hover:bg-slate-100">教學</button>
                <span class="text-slate-300"><i class="fa-solid fa-chevron-right text-xs"></i></span>
                <button onclick="navigateTo('game')" id="nav-game" class="nav-btn px-2.5 py-1.5 rounded-lg font-medium transition text-slate-600 hover:bg-slate-100">挑戰</button>
            </nav>
        </div>
    </header>

    <!-- 主要內容區 -->
    <main class="flex-grow max-w-4xl w-full mx-auto px-4 py-6 sm:py-10">

        <!-- ========================================== -->
        <!-- 頁面 1：首頁 (Home Page)                    -->
        <!-- ========================================== -->
        <section id="page-home" class="page-section active">
            <div class="bg-white rounded-3xl shadow-lg overflow-hidden theme-border">
                <!-- 視覺橫幅 -->
                <div class="relative h-64 sm:h-80 bg-gradient-to-br from-primary-teal to-primary-blue flex items-center justify-center p-6 text-center overflow-hidden">
                    <!-- 簡約幾何裝飾 SVG -->
                    <svg class="absolute inset-0 w-full h-full opacity-15" viewBox="0 0 800 400" fill="none">
                        <circle cx="150" cy="100" r="140" fill="#ffffff"/>
                        <circle cx="680" cy="320" r="180" fill="#ffffff"/>
                        <path d="M0 350 Q 400 250 800 350 L 800 400 L 0 400 Z" fill="#ffffff"/>
                    </svg>
                    
                    <div class="relative z-10 max-w-2xl">
                        <div class="inline-flex items-center space-x-2 bg-white/15 backdrop-blur-sm text-white px-4 py-1.5 rounded-full text-sm font-medium mb-4 border border-white/25">
                            <i class="fa-solid fa-leaf"></i>
                            <span>校園實境生態探索計畫 • 第二關</span>
                        </div>
                        <h2 class="font-serif text-3xl sm:text-5xl font-bold text-white tracking-wide mb-3">
                            陸地生態
                        </h2>
                        <p class="font-serif text-xl sm:text-2xl text-white/90 font-medium">
                            —— 宮燈大道的里山共生 ——
                        </p>
                    </div>
                </div>

                <!-- 首頁導讀內容 -->
                <div class="p-6 sm:p-10">
                    <div class="flex flex-col md:flex-row gap-6 items-center mb-8">
                        <div class="flex-1 space-y-4">
                            <h3 class="text-xl font-bold text-primary-teal flex items-center gap-2">
                                <i class="fa-solid fa-compass text-primary-blue"></i> 探索任務簡介
                            </h3>
                            <p class="text-slate-600 leading-relaxed">
                                歡迎來到校園中最具歷史韻味的「宮燈大道」。在紅磚綠瓦的古典建築之間，不僅承載著歲月的記憶，更隱藏著人與自然和諧共存的<strong class="text-primary-teal">「里山（Satoyama）」</strong>生態智慧。
                            </p>
                            <p class="text-slate-600 leading-relaxed">
                                在本關卡中，你將跟隨線索尋找躲藏的黃色小鴨，認識校園原生伴生植物與昆蟲，並化身<strong class="text-primary-blue">「生態攝影師」</strong>完成實地拍攝挑戰！
                            </p>
                        </div>
                        
                        <!-- 關卡流程小卡 -->
                        <div class="w-full md:w-72 bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-3">
                            <h4 class="font-bold text-primary-teal text-sm uppercase tracking-wider border-b border-slate-200 pb-2">探索四部曲</h4>
                            <div class="flex items-center gap-3 text-sm">
                                <span class="w-6 h-6 rounded-full bg-primary-teal text-white flex items-center justify-center font-bold text-xs">1</span>
                                <span>閱讀破關提示，鎖定探索地點</span>
                            </div>
                            <div class="flex items-center gap-3 text-sm">
                                <span class="w-6 h-6 rounded-full bg-primary-teal text-white flex items-center justify-center font-bold text-xs">2</span>
                                <span>學習里山概念與物種資料集</span>
                            </div>
                            <div class="flex items-center gap-3 text-sm">
                                <span class="w-6 h-6 rounded-full bg-primary-blue text-white flex items-center justify-center font-bold text-xs">3</span>
                                <span>啟動相機拍攝薔薇花叢或葉片</span>
                            </div>
                            <div class="flex items-center gap-3 text-sm">
                                <span class="w-6 h-6 rounded-full bg-primary-blue text-white flex items-center justify-center font-bold text-xs">4</span>
                                <span>回答生態謎題，取得下一關線索</span>
                            </div>
                        </div>
                    </div>

                    <div class="flex justify-center pt-2">
                        <button onclick="navigateTo('hint')" class="w-full sm:w-auto bg-primary-blue hover:bg-[#006285] text-white font-bold text-lg px-8 py-4 rounded-2xl shadow-md hover:shadow-lg transition transform hover:-translate-y-0.5 flex items-center justify-center gap-3">
                            <span>開始探索：查看破關提示</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- 頁面 2：破關提示頁 (Hint Page)              -->
        <!-- ========================================== -->
        <section id="page-hint" class="page-section">
            <div class="bg-white rounded-3xl shadow-lg overflow-hidden theme-border p-6 sm:p-10">
                <div class="flex items-center justify-between border-b border-slate-200 pb-4 mb-6">
                    <div class="flex items-center gap-3">
                        <div class="w-12 h-12 rounded-2xl bg-primary-teal/10 text-primary-teal flex items-center justify-center text-2xl">
                            <i class="fa-solid fa-map-location-dot"></i>
                        </div>
                        <div>
                            <span class="text-xs font-bold text-primary-blue uppercase tracking-wider">LOCATION CLUE</span>
                            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-800">關卡二：破關提示</h2>
                        </div>
                    </div>
                    <!-- 黃色小鴨提示標籤 -->
                    <div class="bg-primary-blue/10 border border-primary-blue/30 px-3 py-1.5 rounded-full flex items-center gap-2 text-primary-blue text-sm font-bold animate-bounce">
                        <span>🦆</span>
                        <span class="hidden sm:inline">尋找黃色小鴨</span>
                    </div>
                </div>

                <!-- 核心提示卷軸卡片 -->
                <div class="bg-primary-teal/5 border-2 border-primary-teal/20 rounded-2xl p-6 sm:p-8 mb-8 relative">
                    <i class="fa-solid fa-quote-left text-3xl text-primary-teal/20 absolute top-4 left-4"></i>
                    <p class="font-serif text-lg sm:text-2xl text-slate-800 leading-relaxed text-center px-4 py-2 font-medium">
                        「離開水域，沿著<span class="text-primary-teal font-bold underline decoration-primary-teal/40">紅磚</span>與<span class="text-primary-teal font-bold underline decoration-primary-teal/40">綠瓦</span>交織的長廊前進。在最具歷史氣息的步道旁，注意那些與昆蟲共生的原生植物。<span class="bg-primary-blue/15 text-primary-blue px-2.5 py-0.5 rounded-lg font-bold">黃色小鴨</span>正躲在某棵大樹下。」
                    </p>
                    <i class="fa-solid fa-quote-right text-3xl text-primary-teal/20 absolute bottom-4 right-4"></i>
                </div>

                <!-- 線索拆解引導 -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-start gap-3">
                        <div class="w-8 h-8 rounded-lg bg-primary-teal/10 text-primary-teal flex items-center justify-center shrink-0 mt-0.5">
                            <i class="fa-solid fa-torii-gate"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-800 text-sm">建築特徵</h4>
                            <p class="text-xs text-slate-600 mt-1">紅磚牆面、綠色琉璃瓦與古典宮燈造型的長廊步道。</p>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-start gap-3">
                        <div class="w-8 h-8 rounded-lg bg-primary-teal/10 text-primary-teal flex items-center justify-center shrink-0 mt-0.5">
                            <i class="fa-solid fa-seedling"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-800 text-sm">觀察重點</h4>
                            <p class="text-xs text-slate-600 mt-1">留意步道兩側灌木叢（如薔薇花）與老樹下的昆蟲活動。</p>
                        </div>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-start gap-3">
                        <div class="w-8 h-8 rounded-lg bg-primary-blue/10 text-primary-blue flex items-center justify-center shrink-0 mt-0.5">
                            <i class="fa-solid fa-magnifying-glass"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-800 text-sm">隱藏目標</h4>
                            <p class="text-xs text-slate-600 mt-1">找到大樹樹蔭下的黃色小鴨標記，確認抵達正確地點！</p>
                        </div>
                    </div>
                </div>

                <!-- 導覽按鈕 -->
                <div class="flex flex-col sm:flex-row justify-between items-center gap-4 pt-4 border-t border-slate-100">
                    <button onclick="navigateTo('home')" class="w-full sm:w-auto px-6 py-3 rounded-xl border border-slate-300 text-slate-600 hover:bg-slate-100 font-medium transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-arrow-left"></i> 返回首頁
                    </button>
                    <button onclick="navigateTo('learn')" class="w-full sm:w-auto bg-primary-teal hover:bg-[#005557] text-white font-bold px-8 py-3.5 rounded-xl shadow-md hover:shadow-lg transition flex items-center justify-center gap-2">
                        <span>我抵達現場了！進入生態教學</span>
                        <i class="fa-solid fa-book-open"></i>
                    </button>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- 頁面 3：教學頁面 (Learning & Dataset Page)   -->
        <!-- ========================================== -->
        <section id="page-learn" class="page-section">
            <div class="space-y-6">
                
                <!-- 區塊 A：里山概念講解 -->
                <div class="bg-white rounded-3xl shadow-lg overflow-hidden theme-border p-6 sm:p-8">
                    <div class="flex items-center gap-3 mb-4">
                        <span class="bg-primary-teal text-white text-xs font-bold px-3 py-1 rounded-full">知識講堂</span>
                        <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-800">什麼是「里山（Satoyama）」共生？</h2>
                    </div>
                    
                    <p class="text-slate-600 leading-relaxed mb-6">
                        <strong class="text-primary-teal">「里山」</strong>源自日本，指的是介於高山森林與都市平原之間的過渡地帶——包含村落、農田、池塘與次生林。在這個環境中，人類適度地維護與利用自然資源，反而創造出多樣化的棲地，讓野生動植物得以與人類和諧共存。
                    </p>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 bg-primary-teal/5 p-5 rounded-2xl border border-primary-teal/20">
                        <div class="space-y-2">
                            <h3 class="font-bold text-primary-teal flex items-center gap-2">
                                <i class="fa-solid fa-tree"></i> 宮燈大道的微縮里山生態
                            </h3>
                            <p class="text-sm text-slate-700 leading-relaxed">
                                校園裡的宮燈大道就像是都市中的「微縮里山」。高大的喬木（如樟樹、榕樹）提供遮蔭與鳥類棲息；中層的灌木叢（如薔薇花）則成為傳粉昆蟲與小型節肢動物的庇護所與食草來源。
                            </p>
                        </div>
                        <div class="space-y-2">
                            <h3 class="font-bold text-primary-blue flex items-center gap-2">
                                <i class="fa-solid fa-handshake-angle"></i> 伴生植物與昆蟲的互利關係
                            </h3>
                            <p class="text-sm text-slate-700 leading-relaxed">
                                <strong>伴生植物</strong>是指在特定環境中自然共同生長、彼此支持的植物群落。它們透過花蜜吸引蜜蜂與蝴蝶授粉，同時也為食草昆蟲（如蝶蛾幼蟲）提供食物，維持校園食物網的穩定平衡。
                            </p>
                        </div>
                    </div>
                </div>

                <!-- 區塊 B：校園陸地生態物種數位資料集 -->
                <div class="bg-white rounded-3xl shadow-lg p-6 sm:p-8 border border-slate-200">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                        <div>
                            <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-800 flex items-center gap-2">
                                <i class="fa-solid fa-database text-primary-teal"></i> 校園陸地生態數位資料集
                            </h3>
                            <p class="text-sm text-slate-500 mt-1">點擊下方分類標籤，瀏覽宮燈大道常見的伴生植物與共生昆蟲檔案</p>
                        </div>

                        <!-- 資料集篩選按鈕 -->
                        <div class="flex bg-slate-100 p-1 rounded-xl self-start">
                            <button onclick="filterDataset('all')" id="filter-all" class="filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-primary-teal shadow-sm transition">全部物種 (6)</button>
                            <button onclick="filterDataset('plant')" id="filter-plant" class="filter-btn px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition">伴生植物 (3)</button>
                            <button onclick="filterDataset('insect')" id="filter-insect" class="filter-btn px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition">常見昆蟲 (3)</button>
                        </div>
                    </div>

                    <!-- 物種卡片網格 (由 JS 動態渲染) -->
                    <div id="dataset-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                        <!-- 卡片內容由 JavaScript 生成 -->
                    </div>
                </div>

                <!-- 前往遊戲按鈕 -->
                <div class="bg-white rounded-2xl p-5 shadow-md border border-slate-200 flex flex-col sm:flex-row justify-between items-center gap-4">
                    <button onclick="navigateTo('hint')" class="w-full sm:w-auto px-5 py-3 rounded-xl border border-slate-300 text-slate-600 hover:bg-slate-100 font-medium transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-arrow-left"></i> 回看破關提示
                    </button>
                    <div class="text-center sm:text-right">
                        <p class="text-xs text-slate-500 mb-1">已完成知識學習？準備好你的手機相機！</p>
                        <button onclick="navigateTo('game')" class="w-full sm:w-auto bg-primary-blue hover:bg-[#006285] text-white font-bold px-8 py-3.5 rounded-xl shadow-md hover:shadow-lg transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-camera"></i>
                            <span>前往互動小遊戲：生態攝影師</span>
                        </button>
                    </div>
                </div>

            </div>
        </section>

        <!-- ========================================== -->
        <!-- 頁面 4：互動小遊戲 (Eco Photographer Game)   -->
        <!-- ========================================== -->
        <section id="page-game" class="page-section">
            <div class="bg-white rounded-3xl shadow-lg overflow-hidden theme-border p-6 sm:p-10">
                
                <!-- 遊戲標題 -->
                <div class="text-center max-w-xl mx-auto mb-8">
                    <span class="inline-block bg-primary-blue/10 text-primary-blue font-bold text-xs px-3 py-1 rounded-full mb-2">
                        <i class="fa-solid fa-camera-retro mr-1"></i> 實境互動挑戰
                    </span>
                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-800">生態攝影師</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2">
                        請在宮燈大道現場尋找<strong class="text-primary-teal">「薔薇花叢」</strong>或<strong class="text-primary-teal">「薔薇葉片」</strong>，拍下清晰照片並上傳，即可解鎖生態知識考驗！
                    </p>
                </div>

                <!-- 步驟一：相機拍照與上傳區塊 -->
                <div id="step-upload" class="max-w-lg mx-auto">
                    <div class="border-2 border-dashed border-primary-teal/40 bg-primary-teal/5 rounded-3xl p-6 text-center transition hover:border-primary-teal">
                        
                        <!-- 圖片預覽框 -->
                        <div id="image-preview-container" class="hidden mb-4 relative rounded-2xl overflow-hidden shadow-md bg-slate-900 aspect-video flex items-center justify-center">
                            <img id="preview-img" src="" alt="拍攝的薔薇花照片" class="max-h-64 w-auto object-contain">
                            <button onclick="resetPhoto()" class="absolute top-2 right-2 bg-black/60 hover:bg-black text-white text-xs px-3 py-1.5 rounded-full backdrop-blur-sm transition">
                                <i class="fa-solid fa-rotate-right mr-1"></i> 重新拍攝
                            </button>
                        </div>

                        <!-- 預設上傳引導圖示 -->
                        <div id="upload-placeholder" class="py-6 space-y-3">
                            <div class="w-16 h-16 bg-primary-teal/15 text-primary-teal rounded-full flex items-center justify-center mx-auto text-3xl">
                                <i class="fa-solid fa-camera"></i>
                            </div>
                            <h3 class="font-bold text-slate-800">拍攝或上傳薔薇花照片</h3>
                            <p class="text-xs text-slate-500 max-w-xs mx-auto">
                                支援手機直接開啟相機拍照，或從相簿選取現場拍攝的薔薇花叢 / 葉子圖片。
                            </p>
                        </div>

                        <!-- 隱藏的檔案輸入框 (支援手機直接呼叫相機 capture="environment") -->
                        <input type="file" id="camera-input" accept="image/*" capture="environment" class="hidden" onchange="handleImageUpload(event)">
                        <input type="file" id="gallery-input" accept="image/*" class="hidden" onchange="handleImageUpload(event)">

                        <!-- 操作按鈕組 -->
                        <div id="upload-buttons" class="flex flex-col sm:flex-row gap-3 justify-center mt-4">
                            <button onclick="document.getElementById('camera-input').click()" class="bg-primary-teal hover:bg-[#005557] text-white font-bold px-6 py-3 rounded-xl shadow transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-camera"></i> 開啟相機拍照
                            </button>
                            <button onclick="document.getElementById('gallery-input').click()" class="bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 font-medium px-5 py-3 rounded-xl transition flex items-center justify-center gap-2">
                                <i class="fa-regular fa-image"></i> 從相簿上傳
                            </button>
                        </div>

                        <!-- 照片分析/確認按鈕 -->
                        <div id="analyze-btn-container" class="hidden mt-4">
                            <button onclick="triggerQuiz()" class="w-full bg-primary-blue hover:bg-[#006285] text-white font-bold py-3.5 px-6 rounded-xl shadow-md transition flex items-center justify-center gap-2 animate-pulse">
                                <i class="fa-solid fa-wand-magic-sparkles"></i> 辨識植物並開啟生態謎題
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 步驟二：客製化選擇題區塊 (上傳照片後顯示) -->
                <div id="step-quiz" class="hidden max-w-xl mx-auto mt-8 pt-8 border-t border-slate-200 animate-[fadeIn_0.5s_ease-out]">
                    <div class="bg-primary-blue/10 border border-primary-blue/25 rounded-2xl p-5 mb-6 flex items-center gap-4">
                        <div class="w-12 h-12 rounded-xl bg-primary-blue text-white flex items-center justify-center text-xl shrink-0">
                            <i class="fa-solid fa-spa"></i>
                        </div>
                        <div>
                            <span class="text-xs font-bold text-primary-blue uppercase">影像辨識成功：薔薇花 (Rosa)</span>
                            <h3 class="font-bold text-slate-800 text-base sm:text-lg">客製化生態考驗</h3>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <!-- 題目進度指示列 -->
                        <div class="flex items-center justify-between text-xs font-bold text-slate-500 bg-slate-100 px-4 py-2.5 rounded-xl">
                            <span id="quiz-progress-text" class="text-primary-teal">第 1 題 / 共 5 題</span>
                            <div class="flex gap-1.5" id="quiz-dots">
                                <span class="w-2.5 h-2.5 rounded-full bg-primary-teal"></span>
                                <span class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                                <span class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                                <span class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                                <span class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                            </div>
                        </div>

                        <p id="quiz-question-text" class="font-serif font-bold text-lg sm:text-xl text-slate-800">
                            題目載入中...
                        </p>

                        <!-- 選項列表 (由 JS 動態渲染) -->
                        <div class="space-y-3" id="quiz-options"></div>

                        <!-- 答題回饋訊息框 (取代 alert) -->
                        <div id="quiz-feedback" class="hidden p-4 rounded-2xl text-sm font-medium"></div>

                        <!-- 下一題按鈕 -->
                        <div id="next-question-container" class="hidden pt-2 flex justify-end">
                            <button onclick="nextQuestion()" id="next-question-btn" class="bg-primary-teal hover:bg-[#005557] text-white font-bold px-6 py-3 rounded-xl shadow transition flex items-center gap-2">
                                <span>前往下一題</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 步驟三：通關成功與下一關提示區塊 -->
                <div id="step-complete" class="hidden max-w-xl mx-auto mt-8 pt-8 border-t-2 border-primary-teal/30 animate-[fadeIn_0.6s_ease-out]">
                    <div class="bg-gradient-to-br from-primary-teal to-primary-blue text-white rounded-3xl p-6 sm:p-8 shadow-xl text-center relative overflow-hidden">
                        <div class="w-16 h-16 bg-white text-primary-teal rounded-full flex items-center justify-center text-3xl mx-auto mb-4 shadow-md">
                            <i class="fa-solid fa-trophy"></i>
                        </div>
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold mb-2">恭喜通過關卡二！</h3>
                        <p class="text-white/90 text-sm mb-6">
                            你已成功完成「宮燈大道的里山共生」生態攝影與五道生態知識考驗！薔薇花叢不僅美化校園，更是都市里山生態系中不可或缺的昆蟲補給站。
                        </p>

                        <!-- 下一關地點提示卡 -->
                        <div class="bg-white/15 backdrop-blur-md border border-white/25 rounded-2xl p-5 text-left">
                            <div class="flex items-center gap-2 text-white font-bold text-sm mb-2">
                                <i class="fa-solid fa-compass"></i>
                                <span>【解鎖第三關地點提示】</span>
                            </div>
                            <p class="text-white text-sm sm:text-base leading-relaxed font-medium">
                                「抬頭仰望，巨大的船艦守護著淡水河的入海口。尋找那隻眺望著淡水海岸線的黃色小鴨。」
                            </p>
                        </div>

                        <div class="mt-6 flex justify-center gap-3">
                            <button onclick="navigateTo('home')" class="bg-white text-primary-teal hover:bg-slate-100 font-bold px-6 py-2.5 rounded-xl text-sm transition">
                                返回關卡首頁
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 底部返回按鈕 -->
                <div class="mt-8 pt-4 border-t border-slate-100 flex justify-start">
                    <button onclick="navigateTo('learn')" class="px-5 py-2.5 rounded-xl border border-slate-300 text-slate-600 hover:bg-slate-100 text-sm font-medium transition flex items-center gap-2">
                        <i class="fa-solid fa-arrow-left"></i> 返回教學與資料集
                    </button>
                </div>

            </div>
        </section>

    </main>

    <!-- 頁尾資訊 -->
    <footer class="bg-primary-teal text-white/80 text-xs py-6 px-4 mt-10">
        <div class="max-w-4xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
            <p class="font-serif text-white">校園實境生態探索 • 關卡二：宮燈大道的里山共生</p>
            <p>GitHub Pages 靜態互動教學網站展示版</p>
        </div>
    </footer>

    <!-- 物種詳細資訊 Modal 視窗 -->
    <div id="species-modal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4" onclick="closeModal(event)">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl transform transition-all" onclick="event.stopPropagation()">
            <div id="modal-header" class="p-6 text-white bg-primary-teal relative">
                <button onclick="closeModal()" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-black/20 hover:bg-black/40 flex items-center justify-center text-white transition">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <span id="modal-category" class="text-xs font-bold uppercase tracking-wider bg-white/20 px-2.5 py-1 rounded-full">伴生植物</span>
                <h3 id="modal-title" class="font-serif text-2xl font-bold mt-2">物種名稱</h3>
                <p id="modal-scientific" class="text-xs italic opacity-85 mt-0.5">Scientific Name</p>
            </div>
            <div class="p-6 space-y-4">
                <div>
                    <h4 class="text-xs font-bold text-slate-400 uppercase">生態特徵與習性</h4>
                    <p id="modal-desc" class="text-sm text-slate-700 mt-1 leading-relaxed"></p>
                </div>
                <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200">
                    <h4 class="text-xs font-bold text-primary-blue uppercase flex items-center gap-1.5">
                        <i class="fa-solid fa-link"></i> 里山共生關係
                    </h4>
                    <p id="modal-symbiosis" class="text-sm text-slate-700 mt-1 leading-relaxed"></p>
                </div>
                <div class="flex justify-between items-center text-xs text-slate-500 pt-2 border-t">
                    <span><i class="fa-solid fa-location-dot text-primary-teal mr-1"></i> 觀察熱點：<strong id="modal-location" class="text-slate-700"></strong></span>
                    <button onclick="closeModal()" class="bg-primary-teal text-white px-4 py-2 rounded-lg font-medium hover:bg-[#005557]">關閉檔案</button>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript 互動邏輯 -->
    <script>
        // ==========================================
        // 1. 校園陸地生態數位資料集 (Dataset)
        // ==========================================
        const ecosystemDataset = [
            {
                id: 'rose',
                type: 'plant',
                typeLabel: '伴生植物',
                name: '校園薔薇 (薔薇花叢)',
                scientific: 'Rosa spp.',
                icon: '🌹',
                badgeColor: 'bg-primary-teal',
                summary: '宮燈大道步道旁常見的開花灌木，花朵具香氣，枝幹帶有皮刺與茂密複葉。',
                description: '落葉或半常綠灌木，枝幹具有鉤狀皮刺，羽狀複葉邊緣有鋸齒。花朵多為粉紅、桃紅或白色，花蕊豐富且能散發淡雅花香吸引昆蟲。',
                symbiosis: '花朵提供豐富的蜜源與花粉吸引蜜蜂、食蚜蠅與蝴蝶前來授粉；帶刺且交織茂密的枝葉則是螳螂、蜘蛛與小型昆蟲躲避鳥類捕食的天然安全堡壘。',
                location: '宮燈大道兩側花圃'
            },
            {
                id: 'camphor',
                type: 'plant',
                typeLabel: '伴生植物',
                name: '樟樹',
                scientific: 'Cinnamomum camphora',
                icon: '🌳',
                badgeColor: 'bg-primary-teal',
                summary: '台灣原生常綠大喬木，全株散發獨特樟腦香氣，構成步道高層樹冠。',
                description: '樹冠濃密呈廣卵形，樹皮有深縱裂紋，葉片揉碎後有清香。其含有的樟腦成分是天然的防蟲物質，能抵抗多數害蟲啃食。',
                symbiosis: '雖然具有防蟲氣味，但卻是「青帶鳳蝶」幼蟲的專屬食草！樹冠層也為五色鳥、白頭翁提供築巢與休憩空間。',
                location: '宮燈教室旁老樹區'
            },
            {
                id: 'banyan',
                type: 'plant',
                typeLabel: '伴生植物',
                name: '正榕 (榕樹)',
                scientific: 'Ficus microcarpa',
                icon: '🌿',
                badgeColor: 'bg-primary-teal',
                summary: '生命力極強的原生喬木，擁有獨特的氣生根與隱頭果結構。',
                description: '樹幹常長出褐色氣生根，垂落地面後可形成支柱根。果實為隱頭果，花朵隱藏在果實內部，需靠特定昆蟲才能完成授粉。',
                symbiosis: '與「榕小蜂」演化出絕對專一的互利共生關係；成熟的紫黑色榕果更是校園鳥類與松鼠在秋冬季節的重要糧倉。',
                location: '紅磚長廊轉角處'
            },
            {
                id: 'swallowtail',
                type: 'insect',
                typeLabel: '常見昆蟲',
                name: '青帶鳳蝶',
                scientific: 'Graphium sarpedon',
                icon: '🦋',
                badgeColor: 'bg-primary-blue',
                summary: '飛行速度極快的鳳蝶，黑色翅膀中央有一道亮麗的青綠色帶狀斑紋。',
                description: '展翅約 55-65 毫米，雙翅狹長呈三角形，無尾突。喜歡在陽光充足的花叢間快速穿梭吸食花蜜，雄蝶常在潮濕地面吸水。',
                symbiosis: '成蟲常造訪宮燈大道的薔薇花叢吸蜜並協助授粉；雌蝶則將卵產在旁邊樟樹的嫩葉上，展現跨植物層的生態連結。',
                location: '薔薇花叢與樟樹樹冠間'
            },
            {
                id: 'carpenter-bee',
                type: 'insect',
                typeLabel: '常見昆蟲',
                name: '台灣熊蜂 / 木蜂',
                scientific: 'Xylocopa ruficeps',
                icon: '🐝',
                badgeColor: 'bg-primary-blue',
                summary: '體型圓胖、飛行時發出低沉嗡嗡聲的勤勞傳粉者。',
                description: '體型碩大且全身覆蓋濃密絨毛，腳部具有特化的花粉籃結構，能夠在氣溫較低的清晨就開始外出採集花蜜與花粉。',
                symbiosis: '薔薇花擁有豐富的花粉與花藥，熊蜂透過高頻率的「震動授粉（Buzz Pollination）」能有效採集花粉並幫助薔薇完成授粉。',
                location: '盛開的薔薇花叢內部'
            },
            {
                id: 'mantis',
                type: 'insect',
                typeLabel: '常見昆蟲',
                name: '寬腹螳螂',
                scientific: 'Hierodula patellifera',
                icon: '🦗',
                badgeColor: 'bg-primary-blue',
                summary: '潛伏在綠葉間的肉食性昆蟲，擁有鐮刀狀的前足與絕佳保護色。',
                description: '體色多為翠綠色或褐色，前足腿節內側有明顯的黃白色顆粒突起，能精準捕捉靠近的獵物。',
                symbiosis: '棲息在薔薇花與灌木叢中，負責捕食過度繁殖的蚜蟲、葉蟬與蛾類，是維護校園植物健康的「天然生物防治專家」。',
                location: '灌木叢葉片背面與枝條'
            }
        ];

        // ==========================================
        // 2. 頁面導覽切換控制 (SPA Routing)
        // ==========================================
        function navigateTo(pageId) {
            // 隱藏所有頁面
            document.querySelectorAll('.page-section').forEach(section => {
                section.classList.remove('active');
            });
            // 顯示目標頁面
            const targetSection = document.getElementById(`page-${pageId}`);
            if (targetSection) {
                targetSection.classList.add('active');
            }

            // 更新頂部導覽列按鈕樣式
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-primary-teal', 'text-white');
                btn.classList.add('text-slate-600', 'hover:bg-slate-100');
            });
            const activeBtn = document.getElementById(`nav-${pageId}`);
            if (activeBtn) {
                activeBtn.classList.remove('text-slate-600', 'hover:bg-slate-100');
                activeBtn.classList.add('bg-primary-teal', 'text-white');
            }

            // 平滑捲動至頂部
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==========================================
        // 3. 數位資料集渲染與篩選邏輯
        // ==========================================
        function renderDataset(filterType = 'all') {
            const grid = document.getElementById('dataset-grid');
            if (!grid) return;
            grid.innerHTML = '';

            const filteredData = filterType === 'all' 
                ? ecosystemDataset 
                : ecosystemDataset.filter(item => item.type === filterType);

            filteredData.forEach(item => {
                const card = document.createElement('div');
                card.className = `rounded-2xl border border-slate-200 p-5 transition hover:shadow-lg hover:border-primary-teal/50 cursor-pointer flex flex-col justify-between bg-white hover:-translate-y-1`;
                card.onclick = () => openSpeciesModal(item);

                const linkColor = item.type === 'plant' ? 'text-primary-teal' : 'text-primary-blue';

                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-3xl">${item.icon}</span>
                            <span class="${item.badgeColor} text-white text-xs font-bold px-2.5 py-1 rounded-full">${item.typeLabel}</span>
                        </div>
                        <h4 class="font-serif font-bold text-lg text-slate-800">${item.name}</h4>
                        <p class="text-xs italic text-slate-400 mb-2">${item.scientific}</p>
                        <p class="text-xs text-slate-600 leading-relaxed line-clamp-3">${item.summary}</p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs font-bold ${linkColor}">
                        <span>點擊查看生態檔案</span>
                        <i class="fa-solid fa-arrow-up-right-from-square"></i>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function filterDataset(type) {
            // 更新篩選按鈕狀態
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('bg-white', 'text-primary-teal', 'shadow-sm');
                btn.classList.add('text-slate-600');
            });
            const activeFilter = document.getElementById(`filter-${type}`);
            if (activeFilter) {
                activeFilter.classList.remove('text-slate-600');
                activeFilter.classList.add('bg-white', 'text-primary-teal', 'shadow-sm');
            }
            renderDataset(type);
        }

        // 開啟物種詳細 Modal
        function openSpeciesModal(item) {
            document.getElementById('modal-category').textContent = item.typeLabel;
            document.getElementById('modal-title').textContent = `${item.icon} ${item.name}`;
            document.getElementById('modal-scientific').textContent = item.scientific;
            document.getElementById('modal-desc').textContent = item.description;
            document.getElementById('modal-symbiosis').textContent = item.symbiosis;
            document.getElementById('modal-location').textContent = item.location;

            const header = document.getElementById('modal-header');
            header.className = `p-6 text-white relative ${item.badgeColor}`;

            const modal = document.getElementById('species-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('species-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // ==========================================
        // 4. 互動小遊戲：生態攝影師邏輯 (五題選擇題)
        // ==========================================
        const quizQuestions = [
            {
                question: "第 1 題：這種植物（薔薇花）在早期校園中扮演什麼生態角色？",
                options: [
                    "作為主要的木材建材，用來建造宮燈大道的紅磚與梁柱",
                    "作為校園水生植物，負責淨化池塘水質與提供魚類產卵",
                    "提供傳粉昆蟲（如蜜蜂、蝴蝶）花蜜食源，並作為灌木層庇護所與綠籬防塵",
                    "屬於高大喬木，主要負責阻擋颱風與提供老鷹築巢"
                ],
                correctIndex: 2,
                correctMsg: "回答正確！薔薇花叢不僅是蜜蜂與蝴蝶的重要蜜源，帶刺且茂密的枝葉更是小型昆蟲的庇護所與天然綠籬。",
                hintMsg: "提示：薔薇花屬於低矮灌木，且花朵富含花蜜與香氣，對昆蟲與校園環境有什麼幫助呢？"
            },
            {
                question: "第 2 題：教學中提到的「里山（Satoyama）」概念，核心精神為何？",
                options: [
                    "將所有人類活動完全趕出自然環境，建立無人禁區",
                    "人與自然適度互動、和諧共存，創造多樣化的生物棲地",
                    "只種植單一經濟作物，以追求最高農業產量為目標",
                    "將山林全部開發成現代化高樓與水泥步道"
                ],
                correctIndex: 1,
                correctMsg: "回答正確！里山精神強調人類適度維護與利用自然，進而維持生物多樣性與生態平衡。",
                hintMsg: "提示：想想宮燈大道是如何讓人類步道與動植物棲地共存的呢？"
            },
            {
                question: "第 3 題：薔薇花枝幹上的「皮刺」以及茂密枝葉，對校園生態有什麼正面幫助？",
                options: [
                    "能分泌劇毒殺死所有靠近的蝴蝶與蜜蜂",
                    "形成天然防護屏障，讓小型昆蟲與鳥類能躲避天敵",
                    "用來吸收地下水並引發土壤流失",
                    "讓薔薇花能夠在深海中順利呼吸"
                ],
                correctIndex: 1,
                correctMsg: "回答正確！帶刺且交織的灌木叢能阻擋較大型掠食者，成為小型生物的安全堡壘。",
                hintMsg: "提示：在生態資料集中，薔薇的枝幹結構能為小型生物提供什麼樣的功能？"
            },
            {
                question: "第 4 題：在宮燈大道的微縮生態系中，「青帶鳳蝶」展現了哪種跨植物層的連結？",
                options: [
                    "成蟲在薔薇花叢吸蜜授粉，雌蝶則將卵產在旁邊樟樹的嫩葉上",
                    "幼蟲專吃紅磚牆的青苔，成蟲則躲在池塘水底",
                    "一生都只停留在榕樹的氣生根上，從不飛行",
                    "只吃石頭上的灰塵，不需要任何植物"
                ],
                correctIndex: 0,
                correctMsg: "回答正確！成蟲訪花吸蜜、幼蟲以特定食草（樟樹）為食，展現了多層次植物群落的重要性。",
                hintMsg: "提示：青帶鳳蝶成蟲需要花蜜，而它的幼蟲專屬食草是宮燈大道旁哪一種有香氣的大樹呢？"
            },
            {
                question: "第 5 題：潛伏在薔薇與灌木葉片間的「寬腹螳螂」，在生態系中扮演什麼重要角色？",
                options: [
                    "負責幫薔薇花搬運種子到遠方播種",
                    "捕食過度繁殖的蚜蟲與葉蟬，擔任天然生物防治專家",
                    "專門啃食樟樹樹幹，加速老樹枯萎",
                    "在土壤中挖掘地道，幫助蚯蚓冬眠"
                ],
                correctIndex: 1,
                correctMsg: "太棒了！寬腹螳螂是肉食性益蟲，能有效控制害蟲數量，維持校園植物的健康！",
                hintMsg: "提示：螳螂擁有鐮刀狀前足與綠色保護色，在葉片間主要是為了捕食什麼呢？"
            }
        ];

        let currentQuestionIndex = 0;

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const previewImg = document.getElementById('preview-img');
                previewImg.src = e.target.result;

                // 切換顯示狀態
                document.getElementById('upload-placeholder').classList.add('hidden');
                document.getElementById('upload-buttons').classList.add('hidden');
                document.getElementById('image-preview-container').classList.remove('hidden');
                document.getElementById('analyze-btn-container').classList.remove('hidden');
            };
            reader.readAsDataURL(file);
        }

        function resetPhoto() {
            document.getElementById('camera-input').value = '';
            document.getElementById('gallery-input').value = '';
            document.getElementById('preview-img').src = '';

            document.getElementById('upload-placeholder').classList.remove('hidden');
            document.getElementById('upload-buttons').classList.remove('hidden');
            document.getElementById('image-preview-container').classList.add('hidden');
            document.getElementById('analyze-btn-container').classList.add('hidden');
            
            // 重置測驗狀態並隱藏題目與通關畫面
            currentQuestionIndex = 0;
            document.getElementById('step-quiz').classList.add('hidden');
            document.getElementById('step-complete').classList.add('hidden');
        }

        function triggerQuiz() {
            // 隱藏分析按鈕，初始化並顯示第一題選擇題
            document.getElementById('analyze-btn-container').classList.add('hidden');
            currentQuestionIndex = 0;
            renderQuestion(currentQuestionIndex);

            const quizSection = document.getElementById('step-quiz');
            quizSection.classList.remove('hidden');
            quizSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function renderQuestion(index) {
            const qData = quizQuestions[index];
            const labels = ['A', 'B', 'C', 'D'];

            // 更新進度文字與圓點
            document.getElementById('quiz-progress-text').textContent = `第 ${index + 1} 題 / 共 ${quizQuestions.length} 題`;
            const dotsContainer = document.getElementById('quiz-dots');
            dotsContainer.innerHTML = quizQuestions.map((_, i) => {
                if (i < index) return `<span class="w-2.5 h-2.5 rounded-full bg-primary-blue"></span>`;
                if (i === index) return `<span class="w-2.5 h-2.5 rounded-full bg-primary-teal ring-2 ring-primary-teal/30"></span>`;
                return `<span class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>`;
            }).join('');

            // 更新題目文字
            document.getElementById('quiz-question-text').textContent = qData.question;

            // 渲染選項按鈕
            const optionsContainer = document.getElementById('quiz-options');
            optionsContainer.innerHTML = qData.options.map((optText, i) => `
                <button onclick="checkAnswer(${i})" class="quiz-option w-full text-left p-4 rounded-2xl border-2 border-slate-200 hover:border-primary-teal hover:bg-primary-teal/5 transition flex items-start gap-3">
                    <span class="w-7 h-7 rounded-full bg-slate-100 text-slate-700 font-bold flex items-center justify-center shrink-0 text-sm">${labels[i]}</span>
                    <span class="text-slate-700 font-medium pt-0.5">${optText}</span>
                </button>
            `).join('');

            // 隱藏回饋與下一題按鈕
            const feedback = document.getElementById('quiz-feedback');
            feedback.classList.add('hidden');
            document.getElementById('next-question-container').classList.add('hidden');
        }

        function checkAnswer(selectedIndex) {
            const qData = quizQuestions[currentQuestionIndex];
            const options = document.querySelectorAll('.quiz-option');
            const feedback = document.getElementById('quiz-feedback');

            // 重置所有選項樣式
            options.forEach(opt => {
                opt.classList.remove('border-rose-500', 'bg-rose-50', 'border-primary-teal', 'bg-primary-teal/10');
            });

            feedback.classList.remove('hidden', 'bg-rose-100', 'text-rose-800', 'bg-primary-teal/15', 'text-primary-teal');

            if (selectedIndex === qData.correctIndex) {
                // 答對邏輯
                options[selectedIndex].classList.add('border-primary-teal', 'bg-primary-teal/10');
                feedback.classList.add('bg-primary-teal/15', 'text-primary-teal');
                feedback.innerHTML = `<i class="fa-solid fa-circle-check mr-1.5"></i> <strong>回答正確！</strong>${qData.correctMsg}`;
                
                // 鎖定選項按鈕避免重複點擊
                options.forEach(opt => opt.disabled = true);

                // 判斷是否還有下一題
                if (currentQuestionIndex < quizQuestions.length - 1) {
                    const nextContainer = document.getElementById('next-question-container');
                    nextContainer.classList.remove('hidden');
                } else {
                    // 五題全數答對，顯示通關與第三關提示
                    setTimeout(() => {
                        const completeSection = document.getElementById('step-complete');
                        completeSection.classList.remove('hidden');
                        completeSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    }, 600);
                }

            } else {
                // 答錯邏輯
                options[selectedIndex].classList.add('border-rose-500', 'bg-rose-50');
                feedback.classList.add('bg-rose-100', 'text-rose-800');
                feedback.innerHTML = `<i class="fa-solid fa-circle-xmark mr-1.5"></i> <strong>再想一想喔！</strong>${qData.hintMsg} 請重新選擇！`;
            }
        }

        function nextQuestion() {
            if (currentQuestionIndex < quizQuestions.length - 1) {
                currentQuestionIndex++;
                renderQuestion(currentQuestionIndex);
            }
        }

        // 頁面載入完成後初始化資料集
        window.addEventListener('DOMContentLoaded', () => {
            renderDataset('all');
        });
    </script>
</body>
</html>
