<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>業務拜訪紀錄</title>
    <!-- 引入 Tailwind CSS 確保響應式設計與美觀 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        .form-label {
            @apply block text-sm font-semibold text-gray-700 mb-1;
        }
        .form-input {
            @apply w-full px-4 py-2 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-indigo-500 transition-all duration-200;
        }
        .record-card {
            @apply bg-white p-6 rounded-lg shadow-md border border-gray-200;
        }
        .record-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
    </style>
</head>
<body class="p-6 md:p-10">

    <div class="max-w-4xl mx-auto bg-white rounded-2xl shadow-xl overflow-hidden p-6 md:p-10">
        <h1 class="text-3xl md:text-4xl font-bold text-center text-indigo-600 mb-6">團隊拜訪紀錄</h1>
        <p class="text-center text-gray-500 mb-8">請在此填寫業務拜訪資訊，團隊成員將同步看到。</p>

        <!-- 顯示用戶 ID，方便團隊追蹤 -->
        <div class="mb-6 p-4 bg-gray-100 rounded-lg text-sm text-gray-600">
            您的用戶 ID：<span id="userIdDisplay" class="font-mono text-xs break-all"></span>
        </div>

        <!-- 儲存狀態訊息 -->
        <div id="statusMessage" class="hidden mb-4 p-3 rounded-lg text-center font-medium"></div>

        <form id="visitForm" class="space-y-6">
            <!-- 客戶名稱 -->
            <div>
                <label for="clientName" class="form-label">客戶名稱</label>
                <input type="text" id="clientName" name="clientName" class="form-input" required>
            </div>

            <!-- 拜訪人員及職稱 -->
            <div>
                <label for="visitorInfo" class="form-label">拜訪客戶人員及職稱</label>
                <input type="text" id="visitorInfo" name="visitorInfo" class="form-input" placeholder="例：王小明, 業務經理" required>
            </div>

            <!-- 客戶地址 -->
            <div>
                <label for="clientAddress" class="form-label">客戶地址</label>
                <input type="text" id="clientAddress" name="clientAddress" class="form-input">
            </div>

            <!-- 客戶聯絡電話 -->
            <div>
                <label for="clientPhone" class="form-label">客戶聯絡電話</label>
                <input type="tel" id="clientPhone" name="clientPhone" class="form-input">
            </div>

            <!-- 客戶網頁 -->
            <div>
                <label for="clientWebsite" class="form-label">客戶網頁</label>
                <input type="url" id="clientWebsite" name="clientWebsite" class="form-input" placeholder="例：http://www.example.com">
            </div>

            <!-- 客戶使用到電池的產品 -->
            <div>
                <label for="batteryProducts" class="form-label">客戶使用到電池的產品</label>
                <textarea id="batteryProducts" name="batteryProducts" rows="3" class="form-input resize-y" placeholder="請列出客戶產品中需要用到電池的項目"></textarea>
            </div>

            <!-- 客戶該案件進度 -->
            <div>
                <label for="caseProgress" class="form-label">客戶該案件進度</label>
                <select id="caseProgress" name="caseProgress" class="form-input">
                    <option value="初次拜訪" selected>初次拜訪</option>
                    <option value="後續追蹤">後續追蹤</option>
                    <option value="洽談中">洽談中</option>
                    <option value="成交">成交</option>
                    <option value="未成交">未成交</option>
                </select>
            </div>

            <!-- 對應到的使用電池 -->
            <div>
                <label for="correspondingBattery" class="form-label">對應到的使用電池</label>
                <input type="text" id="correspondingBattery" name="correspondingBattery" class="form-input" placeholder="例：鋰電池, CR2032鈕扣電池">
            </div>

            <!-- 該次拜訪詳細內容 -->
            <div>
                <label for="visitNotes" class="form-label">該次拜訪詳細內容</label>
                <textarea id="visitNotes" name="visitNotes" rows="6" class="form-input resize-y" placeholder="請詳細描述本次拜訪的內容、討論重點、客戶需求與後續行動計畫"></textarea>
            </div>

            <!-- 送出按鈕和取消按鈕 -->
            <div class="pt-4 flex space-x-4">
                <button type="submit" id="submitBtn" class="w-full bg-indigo-600 text-white font-bold py-3 px-6 rounded-xl hover:bg-indigo-700 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 shadow-md hover:shadow-lg">
                    儲存新紀錄
                </button>
                <button type="button" id="cancelEditBtn" class="w-full bg-gray-300 text-gray-800 font-bold py-3 px-6 rounded-xl hover:bg-gray-400 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-gray-500 focus:ring-offset-2 shadow-md hidden">
                    取消編輯
                </button>
            </div>
        </form>

        <!-- 過去的拜訪紀錄 -->
        <div class="mt-12 border-t pt-8 border-gray-200">
            <h2 class="text-2xl font-bold text-gray-700 mb-6 text-center">歷史拜訪紀錄與數據</h2>

            <!-- 報表匯出按鈕 -->
            <div class="flex justify-center mb-8">
                <button id="exportBtn" class="bg-emerald-500 text-white font-bold py-2 px-6 rounded-xl hover:bg-emerald-600 transition-colors duration-200 shadow-md">
                    匯出報表 (CSV)
                </button>
            </div>

            <!-- 搜尋與過濾區塊 -->
            <div class="mb-8 flex flex-col md:flex-row md:space-x-4 space-y-4 md:space-y-0">
                <div class="relative flex-grow">
                    <input type="text" id="searchBar" placeholder="搜尋客戶名稱或內容..." class="form-input pl-10">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-gray-400 absolute left-3 top-1/2 transform -translate-y-1/2" viewBox="0 0 20 20" fill="currentColor">
                        <path fill-rule="evenodd" d="M8 4a4 4 0 100 8 4 4 0 000-8zM2 8a6 6 0 1110.89 3.476l4.817 4.817a1 1 0 01-1.414 1.414l-4.816-4.816A6 6 0 012 8z" clip-rule="evenodd" />
                    </svg>
                </div>
                <div class="relative w-full md:w-1/3">
                    <select id="filterProgress" class="form-input appearance-none pr-10">
                        <option value="">所有進度</option>
                        <option value="初次拜訪">初次拜訪</option>
                        <option value="後續追蹤">後續追蹤</option>
                        <option value="洽談中">洽談中</option>
                        <option value="成交">成交</option>
                        <option value="未成交">未成交</option>
                    </select>
                    <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-2 text-gray-700">
                        <svg class="h-4 w-4 fill-current" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20"><path d="M9.293 12.95l.707.707L15 9.293V2h-1.414l-4.817 4.816a1 1 0 01-1.414-1.414l4.816-4.817zM2 8a6 6 0 1112 0A6 6 0 012 8z"/></svg>
                    </div>
                </div>
            </div>

            <!-- 圖表區塊 -->
            <div class="mb-8 p-6 bg-white rounded-lg shadow-md border border-gray-200">
                <h3 class="text-lg font-semibold text-center text-gray-700 mb-4">案件進度分佈</h3>
                <canvas id="progressChart"></canvas>
            </div>
            
            <div class="mb-8 p-6 bg-white rounded-lg shadow-md border border-gray-200">
                <h3 class="text-lg font-semibold text-center text-gray-700 mb-4">團隊成員案件數量</h3>
                <canvas id="teamChart"></canvas>
            </div>

            <!-- 紀錄列表 -->
            <div id="recordsContainer" class="space-y-6">
                <!-- 紀錄將由 JavaScript 動態顯示 -->
            </div>
        </div>
    </div>

    <!-- Firebase SDKs & Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, onSnapshot, query, orderBy, serverTimestamp, doc, updateDoc, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // 設定 Firebase
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let app, db, auth, userId;
        const statusMessage = document.getElementById('statusMessage');
        const userIdDisplay = document.getElementById('userIdDisplay');
        const form = document.getElementById('visitForm');
        const recordsContainer = document.getElementById('recordsContainer');
        const searchBar = document.getElementById('searchBar');
        const filterProgress = document.getElementById('filterProgress');
        const submitBtn = document.getElementById('submitBtn');
        const cancelEditBtn = document.getElementById('cancelEditBtn');
        const exportBtn = document.getElementById('exportBtn');
        let editDocId = null;
        let allRecords = []; // 儲存從資料庫讀取的所有紀錄
        let progressChart = null; // 儲存圖表實例
        let teamChart = null;

        // 初始化 Firebase
        try {
            app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);
            console.log("Firebase initialized.");
        } catch (e) {
