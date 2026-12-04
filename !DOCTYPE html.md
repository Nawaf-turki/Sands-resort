<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />  
  <meta name="apple-mobile-web-app-title" content="شاليهات ساندس" />  
  <title>شاليهات ساندس</title>  
  <style>  
    :root {  
      --bg: #f3efe8;  
      --surface: #ffffff;  
      --surface-soft: #faf7f2;  
      --primary: #7c532c;  
      --primary-dark: #4e3217;  
      --primary-light: #efe5d8;  
      --text: #1c1917;  
      --muted: #78716c;  
      --border: #e6dfd5;  
      --income: #15803d;  
      --income-bg: #dcfce7;  
      --expense: #b91c1c;  
      --expense-bg: #fee2e2;  
      --booked-bg: #7c532c;  
      --booked-text: #ffffff;  
      --avail-bg: #f0fdf4;  
      --avail-border: #bbf7d0;  
      --shadow: 0 8px 24px rgba(45, 30, 15, 0.06);  
    }  
  
    * {  
      box-sizing: border-box;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    body {  
      margin: 0;  
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Arabic", "Segoe UI", Tahoma, sans-serif;  
      background: var(--bg);  
      color: var(--text);  
      padding-top: 68px;  
      padding-bottom: 92px;  
    }  
  
    /* الشريط العلوي */  
    .top-bar {  
      position: fixed;  
      top: 0;  
      right: 0;  
      left: 0;  
      height: 64px;  
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));  
      color: #fff;  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      padding: 0 14px;  
      z-index: 100;  
      box-shadow: 0 4px 16px rgba(78, 50, 23, 0.25);  
    }  
  
    .brand {  
      display: flex;  
      align-items: center;  
      gap: 9px;  
    }  
  
    .brand-icon {  
      width: 34px;  
      height: 34px;  
      border-radius: 10px;  
      background: rgba(255, 255, 255, 0.16);  
      display: grid;  
      place-items: center;  
      font-weight: 800;  
      font-size: 1rem;  
      border: 1px solid rgba(255, 255, 255, 0.28);  
    }  
  
    .brand-title {  
      font-size: 1.05rem;  
      font-weight: 800;  
      margin: 0;  
    }  
  
    .brand-sub {  
      font-size: 0.68rem;  
      opacity: 0.85;  
      margin: 0;  
    }  
  
    .top-actions {  
      display: flex;  
      gap: 4px;  
      align-items: center;  
    }  
  
    .icon-btn {  
      background: rgba(255, 255, 255, 0.14);  
      border: 1px solid rgba(255, 255, 255, 0.22);  
      color: #fff;  
      border-radius: 9px;  
      padding: 6px 8px;  
      font-size: 0.72rem;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    .container {  
      max-width: 820px;  
      margin: 0 auto;  
      padding: 12px 15px;  
    }  
  
    /* شريط اختيار السنة العام */  
    .year-bar {  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: 14px;  
      padding: 6px 10px;  
      margin-bottom: 12px;  
      box-shadow: 0 2px 8px rgba(0,0,0,0.03);  
    }  
  
    .year-pills {  
      display: flex;  
      gap: 6px;  
      overflow-x: auto;  
    }  
  
    .year-pill {  
      border: 1px solid var(--border);  
      background: var(--surface-soft);  
      color: var(--muted);  
      padding: 6px 14px;  
      border-radius: 9px;  
      font-size: 0.84rem;  
      font-weight: 800;  
      cursor: pointer;  
    }  
  
    .year-pill.active {  
      background: var(--primary);  
      color: #fff;  
      border-color: var(--primary);  
    }  
  
    .add-year-btn {  
      border: 1px dashed #cbb8a2;  
      background: transparent;  
      color: var(--primary);  
      padding: 6px 10px;  
      border-radius: 9px;  
      font-size: 0.76rem;  
      font-weight: 800;  
      cursor: pointer;  
      white-space: nowrap;  
    }  
  
    .screen {  
      display: none;  
      animation: fadeIn 0.2s ease;  
    }  
  
    .screen.active {  
      display: block;  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(5px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  
    /* البطاقة الرئيسية */  
    .hero-card {  
      background: linear-gradient(145deg, #291f16, #473321);  
      color: #fff;  
      border-radius: 22px;  
      padding: 20px;  
      box-shadow: var(--shadow);  
      margin-bottom: 14px;  
    }  
  
    .hero-label {  
      font-size: 0.8rem;  
      color: #dfd3c3;  
      margin-bottom: 4px;  
    }  
  
    .hero-amount {  
      font-size: 1.85rem;  
      font-weight: 800;  
      margin: 0 0 14px;  
    }  
  
    .hero-grid {  
      display: grid;  
      grid-template-columns: repeat(3, 1fr);  
      gap: 8px;  
      padding-top: 12px;  
      border-top: 1px solid rgba(255, 255, 255, 0.12);  
    }  
  
    .hero-stat span {  
      display: block;  
      font-size: 0.72rem;  
      color: #d6c8b6;  
    }  
  
    .hero-stat strong {  
      font-size: 0.96rem;  
    }  
  
    /* التنبيهات */  
    .alert-box {  
      background: #fef2f2;  
      border: 1px solid #f87171;  
      color: var(--expense);  
      border-radius: 14px;  
      padding: 12px 14px;  
      font-size: 0.85rem;  
      font-weight: 600;  
      margin-bottom: 12px;  
      display: flex;  
      align-items: flex-start;  
      gap: 9px;  
    }  
  
    .section-title {  
      font-size: 0.98rem;  
      font-weight: 800;  
      margin: 16px 0 10px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
    }  
  
    .section-title span {  
      font-size: 0.76rem;  
      color: var(--muted);  
      font-weight: 600;  
    }  
  
    /* شريط اختيار القسم في التقويم */  
    .pill-switch {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      background: var(--surface);  
      border: 1px solid var(--border);  
      padding: 5px;  
      border-radius: 14px;  
      margin-bottom: 12px;  
    }  
  
    .pill-btn {  
      border: none;  
      background: transparent;  
      padding: 10px;  
      border-radius: 10px;  
      font-weight: 800;  
      font-size: 0.88rem;  
      color: var(--muted);  
      cursor: pointer;  
    }  
  
    .pill-btn.active {  
      background: var(--primary);  
      color: #fff;  
    }  
  
    /* رأس التقويم */  
    .cal-header-card {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: 18px;  
      padding: 14px;  
      box-shadow: var(--shadow);  
      margin-bottom: 12px;  
    }  
  
    .cal-nav {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 12px;  
      gap: 6px;  
      flex-wrap: wrap;  
    }  
  
    .cal-selects {  
      display: flex;  
      gap: 6px;  
      align-items: center;  
    }  
  
    .cal-month-select {  
      font-size: 0.92rem;  
      font-weight: 800;  
      padding: 7px 10px;  
      border-radius: 10px;  
      border: 1px solid var(--border);  
      background: var(--surface-soft);  
      color: var(--text);  
      font-family: inherit;  
    }  
  
    .rates-btn {  
      background: var(--primary-light);  
      color: var(--primary-dark);  
      border: 1px solid #dccab5;  
      padding: 8px 11px;  
      border-radius: 10px;  
      font-weight: 800;  
      font-size: 0.78rem;  
      cursor: pointer;  
    }  
  
    .cal-stats-bar {  
      display: grid;  
      grid-template-columns: repeat(3, 1fr);  
      gap: 8px;  
      text-align: center;  
    }  
  
    .cal-stat {  
      background: var(--surface-soft);  
      border-radius: 12px;  
      padding: 8px 6px;  
      border: 1px solid var(--border);  
    }  
  
    .cal-stat small {  
      display: block;  
      font-size: 0.72rem;  
      color: var(--muted);  
    }  
  
    .cal-stat strong {  
      font-size: 0.92rem;  
    }  
  
    /* شبكة التقويم */  
    .calendar-card {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: 20px;  
      padding: 12px;  
      box-shadow: var(--shadow);  
    }  
  
    .weekdays-row {  
      display: grid;  
      grid-template-columns: repeat(7, 1fr);  
      text-align: center;  
      font-size: 0.74rem;  
      font-weight: 800;  
      color: var(--muted);  
      padding-bottom: 8px;  
      border-bottom: 1px solid var(--border);  
      margin-bottom: 8px;  
    }  
  
    .days-grid {  
      display: grid;  
      grid-template-columns: repeat(7, 1fr);  
      gap: 6px;  
    }  
  
    .day-cell {  
      aspect-ratio: 1 / 1.15;  
      border-radius: 12px;  
      border: 1px solid var(--avail-border);  
      background: var(--avail-bg);  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      padding: 4px 2px;  
      cursor: pointer;  
      transition: transform 0.12s ease;  
      position: relative;  
    }  
  
    .day-cell:active {  
      transform: scale(0.94);  
    }  
  
    .day-cell.empty {  
      background: transparent;  
      border: none;  
      cursor: default;  
    }  
  
    .day-cell.booked {  
      background: var(--booked-bg);  
      border-color: var(--primary-dark);  
      color: var(--booked-text);  
    }  
  
    .day-num {  
      font-size: 0.95rem;  
      font-weight: 800;  
      line-height: 1.1;  
    }  
  
    .day-price {  
      font-size: 0.64rem;  
      font-weight: 700;  
      margin-top: 3px;  
      opacity: 0.92;  
    }  
  
    .day-status {  
      font-size: 0.56rem;  
      margin-top: 2px;  
      font-weight: 700;  
      max-width: 95%;  
      overflow: hidden;  
      text-overflow: ellipsis;  
      white-space: nowrap;  
    }  
  
    .legend-row {  
      display: flex;  
      justify-content: center;  
      gap: 16px;  
      margin-top: 12px;  
      font-size: 0.78rem;  
      color: var(--muted);  
    }  
  
    .dot {  
      display: inline-block;  
      width: 10px;  
      height: 10px;  
      border-radius: 3px;  
      margin-left: 5px;  
    }  
  
    /* بطاقات الأشهر */  
    .month-list {  
      display: grid;  
      gap: 10px;  
    }  
  
    .month-card {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: 16px;  
      padding: 14px 16px;  
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.03);  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      gap: 12px;  
      cursor: pointer;  
    }  
  
    .month-card.static-card {  
      cursor: default;  
    }  
  
    .month-card.high-expense {  
      border-color: #f87171;  
      background: #fffafa;  
    }  
  
    .month-info h4 {  
      margin: 0 0 5px;  
      font-size: 0.96rem;  
      display: flex;  
      flex-wrap: wrap;  
      align-items: center;  
      gap: 6px;  
    }  
  
    .tag {  
      font-size: 0.7rem;  
      padding: 2px 8px;  
      border-radius: 999px;  
      font-weight: 700;  
    }  
  
    .tag-share { background: var(--primary-light); color: var(--primary-dark); }  
    .tag-occ { background: #e0f2fe; color: #0369a1; }  
    .tag-warn { background: var(--expense-bg); color: var(--expense); }  
  
    .month-sub {  
      font-size: 0.78rem;  
      color: var(--muted);  
      display: flex;  
      flex-wrap: wrap;  
      gap: 10px;  
    }  
  
    .inc-txt { color: var(--income); font-weight: 700; }  
    .exp-txt { color: var(--expense); font-weight: 700; }  
  
    .bar-track {  
      width: 100%;  
      height: 5px;  
      background: #eee8df;  
      border-radius: 999px;  
      overflow: hidden;  
      margin-top: 8px;  
    }  
  
    .bar-fill {  
      height: 100%;  
      background: var(--primary);  
    }  
  
    /* شاشة التوقعات والرسوم البيانية */  
    .card-box {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: 18px;  
      padding: 16px;  
      box-shadow: var(--shadow);  
      margin-bottom: 14px;  
    }  
  
    .chart-bars {  
      display: grid;  
      grid-template-columns: repeat(12, 1fr);  
      gap: 6px;  
      align-items: end;  
      height: 150px;  
      padding-top: 16px;  
      border-bottom: 1px solid var(--border);  
    }  
  
    .chart-col {  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      height: 100%;  
      justify-content: flex-end;  
      gap: 4px;  
    }  
  
    .bar-pair {  
      display: flex;  
      gap: 2px;  
      align-items: flex-end;  
      height: 115px;  
      width: 100%;  
      justify-content: center;  
    }  
  
    .b-ev {  
      width: 42%;  
      background: var(--primary);  
      border-radius: 4px 4px 0 0;  
      min-height: 2px;  
    }  
  
    .b-ch {  
      width: 42%;  
      background: #16a34a;  
      border-radius: 4px 4px 0 0;  
      min-height: 2px;  
    }  
  
    .chart-lbl {  
      font-size: 0.65rem;  
      color: var(--muted);  
      font-weight: 700;  
    }  
  
    .compare-grid {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 10px;  
    }  
  
    .mini-box {  
      background: var(--surface-soft);  
      border: 1px solid var(--border);  
      border-radius: 14px;  
      padding: 12px;  
    }  
  
    .mini-box h4 {  
      margin: 0 0 6px;  
      color: var(--primary);  
      font-size: 0.9rem;  
    }  
  
    .mini-box p {  
      margin: 4px 0;  
      font-size: 0.78rem;  
      color: var(--muted);  
    }  
  
    /* شريط التنقل السفلي */  
    .bottom-nav {  
      position: fixed;  
      bottom: 0;  
      right: 0;  
      left: 0;  
      height: 78px;  
      background: rgba(255, 255, 255, 0.97);  
      backdrop-filter: blur(12px);  
      border-top: 1px solid var(--border);  
      display: grid;  
      grid-template-columns: repeat(5, 1fr);  
      padding: 6px 6px 12px;  
      z-index: 100;  
    }  
  
    .nav-item {  
      border: none;  
      background: transparent;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      gap: 3px;  
      color: var(--muted);  
      font-size: 0.7rem;  
      font-weight: 800;  
      cursor: pointer;  
      border-radius: 12px;  
    }  
  
    .nav-item.active {  
      color: var(--primary);  
      background: var(--primary-light);  
    }  
  
    .nav-icon {  
      font-size: 1.15rem;  
      line-height: 1;  
    }  
  
    /* النوافذ المنبثقة */  
    .modal-backdrop {  
      position: fixed;  
      inset: 0;  
      background: rgba(20, 15, 10, 0.48);  
      display: none;  
      align-items: flex-end;  
      justify-content: center;  
      z-index: 200;  
    }  
  
    .modal-backdrop.open {  
      display: flex;  
    }  
  
    .modal-sheet {  
      width: 100%;  
      max-width: 560px;  
      max-height: 90vh;  
      overflow-y: auto;  
      background: var(--surface);  
      border-radius: 24px 24px 0 0;  
      padding: 20px 20px 30px;  
      animation: slideUp 0.2s ease;  
    }  
  
    @keyframes slideUp {  
      from { transform: translateY(100%); }  
      to { transform: translateY(0); }  
    }  
  
    .modal-header {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 14px;  
    }  
  
    .modal-header h3 {  
      margin: 0;  
      font-size: 1.05rem;  
    }  
  
    .close-btn {  
      border: none;  
      background: var(--surface-soft);  
      width: 32px;  
      height: 32px;  
      border-radius: 50%;  
      font-weight: 800;  
      cursor: pointer;  
    }  
  
    .field-group {  
      margin-bottom: 11px;  
    }  
  
    .field-group label {  
      display: block;  
      font-size: 0.78rem;  
      font-weight: 700;  
      margin-bottom: 5px;  
      color: var(--muted);  
    }  
  
    .field-group input {  
      width: 100%;  
      padding: 10px 12px;  
      border: 1px solid var(--border);  
      border-radius: 11px;  
      font-size: 0.95rem;  
      font-weight: 700;  
      font-family: inherit;  
    }  
  
    .grid-2 {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 10px;  
    }  
  
    /* بطاقة الملخص داخل نافذة الحجز */  
    .calc-summary-box {  
      background: var(--surface-soft);  
      border: 1px solid #dccab5;  
      border-radius: 14px;  
      padding: 12px 14px;  
      margin: 12px 0;  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 10px;  
    }  
  
    .calc-item small {  
      display: block;  
      font-size: 0.74rem;  
      color: var(--muted);  
    }  
  
    .calc-item strong {  
      font-size: 1.12rem;  
    }  
  
    /* قوائم البنود الديناميكية (الرواتب، الصيانة، المشتريات) */  
    .dyn-section {  
      background: var(--surface-soft);  
      border: 1px solid var(--border);  
      border-radius: 14px;  
      padding: 12px;  
      margin-bottom: 12px;  
    }  
  
    .dyn-header {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 8px;  
    }  
  
    .dyn-header span {  
      font-size: 0.85rem;  
      font-weight: 800;  
      color: var(--primary-dark);  
    }  
  
    .dyn-total-badge {  
      background: var(--primary-light);  
      color: var(--primary-dark);  
      padding: 3px 9px;  
      border-radius: 999px;  
      font-size: 0.76rem;  
      font-weight: 800;  
    }  
  
    .dyn-list {  
      display: grid;  
      gap: 7px;  
      margin-bottom: 8px;  
    }  
  
    .dyn-row {  
      display: grid;  
      grid-template-columns: 1.4fr 0.9fr 34px;  
      gap: 6px;  
      align-items: center;  
    }  
  
    .dyn-row input {  
      width: 100%;  
      padding: 9px 10px;  
      border: 1px solid var(--border);  
      border-radius: 10px;  
      background: #fff;  
      font-size: 0.86rem;  
      font-weight: 700;  
      font-family: inherit;  
    }  
  
    .del-row-btn {  
      width: 34px;  
      height: 36px;  
      border: 1px solid #fecaca;  
      background: #fff5f5;  
      color: var(--expense);  
      border-radius: 10px;  
      font-weight: 800;  
      cursor: pointer;  
    }  
  
    .add-row-btn {  
      width: 100%;  
      padding: 8px;  
      border: 1px dashed #bfa78a;  
      background: #fff;  
      color: var(--primary);  
      border-radius: 10px;  
      font-size: 0.82rem;  
      font-weight: 800;  
      cursor: pointer;  
    }  
  
    .month-total-bar {  
      background: var(--primary-light);  
      border-radius: 12px;  
      padding: 10px 14px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 10px;  
      font-weight: 800;  
      font-size: 0.92rem;  
    }  
  
    .btn-primary {  
      width: 100%;  
      padding: 13px;  
      border: none;  
      border-radius: 13px;  
      background: var(--primary);  
      color: #fff;  
      font-size: 0.95rem;  
      font-weight: 800;  
      cursor: pointer;  
      margin-top: 4px;  
    }  
  
    .btn-danger-outline {  
      width: 100%;  
      padding: 11px;  
      border: 1px solid #fca5a5;  
      border-radius: 13px;  
      background: #fef2f2;  
      color: var(--expense);  
      font-size: 0.9rem;  
      font-weight: 800;  
      cursor: pointer;  
      margin-top: 8px;  
    }  
  </style>  
</head>  
<body>  
  
  <!-- الشريط العلوي -->  
  <header class="top-bar">  
    <div class="brand">  
      <div class="brand-icon">س</div>  
      <div>  
        <h1 class="brand-title">شاليهات ساندس</h1>  
        <p class="brand-sub">إدارة الحجوزات والمالية</p>  
      </div>  
    </div>  
    <div class="top-actions">  
      <button class="icon-btn" id="excelBtn">Excel</button>  
      <button class="icon-btn" id="exportBtn">حفظ</button>  
      <label class="icon-btn">  
        استعادة  
        <input type="file" id="importInput" accept=".json" hidden />  
      </label>  
      <button class="icon-btn" id="resetBtn">تصفير</button>  
    </div>  
  </header>  
  
  <main class="container">  
  
    <!-- شريط اختيار السنة -->  
    <div class="year-bar">  
      <div class="year-pills" id="yearPillsContainer"></div>  
      <button class="add-year-btn" id="addNextYearBtn">+ سنة جديدة</button>  
    </div>  
  
    <!-- 1. الرئيسية (صافي ساندس + مصاريف ساندس الموحدة) -->  
    <section class="screen active" id="screen-home">  
      <div class="hero-card">  
        <div class="hero-label" id="homeHeroLabel">صافي ربح شاليهات ساندس — 2026</div>  
        <h2 class="hero-amount" id="homeNet">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>إجمالي الدخل</span>  
            <strong id="homeIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>مصاريف ساندس</span>  
            <strong id="homeExpense">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>توقع السنة</span>  
            <strong id="homeForecast">0 ر.س</strong>  
          </div>  
        </div>  
      </div>  
  
      <div id="homeAlerts"></div>  
  
      <div class="section-title">  
        <span id="homeListTitle" style="font-size:0.98rem; color:var(--text); font-weight:800;">مصاريف وملخص ساندس (2026)</span>  
        <span>اضغط لتعديل مصاريف الشهر</span>  
      </div>  
      <div class="month-list" id="homeMonthList"></div>  
    </section>  
  
    <!-- 2. تقويم الحجوزات -->  
    <section class="screen" id="screen-calendar">  
      <div class="pill-switch">  
        <button class="pill-btn active" data-cal-sec="events">قسم المناسبات</button>  
        <button class="pill-btn" data-cal-sec="chalet">قسم الشاليه</button>  
      </div>  
  
      <div class="cal-header-card">  
        <div class="cal-nav">  
          <div class="cal-selects">  
            <select id="calMonthSelect" class="cal-month-select"></select>  
            <select id="calYearSelect" class="cal-month-select"></select>  
          </div>  
          <button class="rates-btn" id="openRatesBtn">⚙ أسعار الأيام</button>  
        </div>  
        <div class="cal-stats-bar">  
          <div class="cal-stat">  
            <small>أيام محجوزة</small>  
            <strong style="color:var(--primary);" id="calBookedCount">0</strong>  
          </div>  
          <div class="cal-stat">  
            <small>أيام متاحة</small>  
            <strong style="color:var(--income);" id="calAvailCount">0</strong>  
          </div>  
          <div class="cal-stat">  
            <small>دخل حجوزات الشهر</small>  
            <strong id="calMonthRevenue">0 ر.س</strong>  
          </div>  
        </div>  
      </div>  
  
      <div class="calendar-card">  
        <div class="weekdays-row">  
          <div>الأحد</div>  
          <div>الإثنين</div>  
          <div>الثلاثاء</div>  
          <div>الأربعاء</div>  
          <div>الخميس</div>  
          <div>الجمعة</div>  
          <div>السبت</div>  
        </div>  
        <div class="days-grid" id="calendarDaysGrid"></div>  
        <div class="legend-row">  
          <span><i class="dot" style="background:var(--avail-bg); border:1px solid var(--avail-border);"></i>متاح (يظهر سعر اليوم)</span>  
          <span><i class="dot" style="background:var(--booked-bg);"></i>محجوز ومقفل</span>  
        </div>  
      </div>  
    </section>  
  
    <!-- 3. قسم المناسبات (الدخل والحجوزات فقط) -->  
    <section class="screen" id="screen-events">  
      <div class="hero-card">  
        <div class="hero-label" id="eventsHeroLabel">دخل قسم المناسبات — 2026</div>  
        <h2 class="hero-amount" id="eventsIncomeHero">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>دخل التقويم</span>  
            <strong id="eventsCalIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>إيراد إضافي</span>  
            <strong id="eventsManualIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>أيام محجوزة</span>  
            <strong id="eventsBookedDays">0</strong>  
          </div>  
        </div>  
      </div>  
  
      <div class="section-title">  
        <span id="eventsListTitle" style="font-size:0.98rem; color:var(--text); font-weight:800;">دخل المناسبات الشهري</span>  
        <span>اضغط لإضافة إيراد يدوي</span>  
      </div>  
      <div class="month-list" id="eventsMonthList"></div>  
    </section>  
  
    <!-- 4. قسم الشاليه (الدخل والحجوزات فقط) -->  
    <section class="screen" id="screen-chalet">  
      <div class="hero-card">  
        <div class="hero-label" id="chaletHeroLabel">دخل قسم الشاليه — 2026</div>  
        <h2 class="hero-amount" id="chaletIncomeHero">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>دخل التقويم</span>  
            <strong id="chaletCalIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>إيراد إضافي</span>  
            <strong id="chaletManualIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>أيام محجوزة</span>  
            <strong id="chaletBookedDays">0</strong>  
          </div>  
        </div>  
      </div>  
  
      <div class="section-title">  
        <span id="chaletListTitle" style="font-size:0.98rem; color:var(--text); font-weight:800;">دخل الشاليه الشهري</span>  
        <span>اضغط لإضافة إيراد يدوي</span>  
      </div>  
      <div class="month-list" id="chaletMonthList"></div>  
    </section>  
  
    <!-- 5. التوقعات والرسوم -->  
    <section class="screen" id="screen-analytics">  
      <div class="card-box">  
        <div style="display:flex; justify-content:space-between; font-weight:800; margin-bottom:8px;">  
          <span id="anaSeasonTitle">معامل الموسمية لسنة 2026</span>  
          <span id="seasonVal">1.00x</span>  
        </div>  
        <input type="range" id="seasonRange" min="0.7" max="1.6" step="0.05" value="1" style="width:100%; accent-color:var(--primary);" />  
        <div style="display:flex; justify-content:space-between; margin-top:14px; padding-top:12px; border-top:1px solid var(--border);">  
          <div>  
            <small style="color:var(--muted); display:block;">الدخل السنوي المتوقع</small>  
            <strong style="font-size:1.15rem; color:var(--primary);" id="anaProjInc">0 ر.س</strong>  
          </div>  
          <div style="text-align:left;">  
            <small style="color:var(--muted); display:block;">الصافي السنوي المتوقع</small>  
            <strong style="font-size:1.15rem; color:var(--income);" id="anaProjNet">0 ر.س</strong>  
          </div>  
        </div>  
      </div>  
  
      <div class="card-box">  
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">  
          <strong style="font-size:0.92rem;" id="chartTitle">مقارنة الدخل الشهري (2026)</strong>  
          <span style="font-size:0.74rem; color:var(--muted);">  
            <i class="dot" style="background:var(--primary);"></i>المناسبات  
            <i class="dot" style="background:#16a34a; margin-right:8px;"></i>الشاليه  
          </span>  
        </div>  
        <div class="chart-bars" id="incomeChartBars"></div>  
      </div>  
  
      <div class="compare-grid">  
        <div class="mini-box">  
          <h4>قسم المناسبات</h4>  
          <p>إجمالي الدخل: <strong id="cmpEvInc">0 ر.س</strong></p>  
          <p>الأيام المحجوزة: <strong id="cmpEvDays">0 يوم</strong></p>  
          <p>متوسط الليلة: <strong id="cmpEvAvgNight">0 ر.س</strong></p>  
        </div>  
        <div class="mini-box">  
          <h4>قسم الشاليه</h4>  
          <p>إجمالي الدخل: <strong id="cmpChInc">0 ر.س</strong></p>  
          <p>الأيام المحجوزة: <strong id="cmpChDays">0 يوم</strong></p>  
          <p>متوسط الليلة: <strong id="cmpChAvgNight">0 ر.س</strong></p>  
        </div>  
      </div>  
    </section>  
  
  </main>  
  
  <!-- شريط التنقل السفلي -->  
  <nav class="bottom-nav">  
    <button class="nav-item active" data-target="home">  
      <span class="nav-icon">⌂</span>  
      <span>الرئيسية</span>  
    </button>  
    <button class="nav-item" data-target="calendar">  
      <span class="nav-icon">📅</span>  
      <span>التقويم</span>  
    </button>  
    <button class="nav-item" data-target="events">  
      <span class="nav-icon">✦</span>  
      <span>المناسبات</span>  
    </button>  
    <button class="nav-item" data-target="chalet">  
      <span class="nav-icon">🏖</span>  
      <span>الشاليه</span>  
    </button>  
    <button class="nav-item" data-target="analytics">  
      <span class="nav-icon">↗</span>  
      <span>التوقعات</span>  
    </button>  
  </nav>  
  
  <!-- نافذة حجز قسم المناسبات (مفصلة) -->  
  <div class="modal-backdrop" id="eventDayModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="eventDayTitle">حجز مناسبة</h3>  
        <button class="close-btn" onclick="closeModal('eventDayModal')">✕</button>  
      </div>  
      <div class="field-group">  
        <label for="evGuestName">الاسم</label>  
        <input type="text" id="evGuestName" placeholder="مثلاً: نواف" />  
      </div>  
      <div class="grid-2">  
        <div class="field-group">  
          <label for="evRent">سعر الإيجار (ر.س)</label>  
          <input type="number" id="evRent" min="0" step="50" placeholder="0" oninput="updateEventCalc()" />  
        </div>  
        <div class="field-group">  
          <label for="evRestaurant">مطعم (ر.س)</label>  
          <input type="number" id="evRestaurant" min="0" step="50" placeholder="0" oninput="updateEventCalc()" />  
        </div>  
        <div class="field-group">  
          <label for="evCoffee">قهوجية (ر.س)</label>  
          <input type="number" id="evCoffee" min="0" step="50" placeholder="0" oninput="updateEventCalc()" />  
        </div>  
        <div class="field-group">  
          <label for="evDeposit">عربون مدفوع (ر.س)</label>  
          <input type="number" id="evDeposit" min="0" step="50" placeholder="0" oninput="updateEventCalc()" />  
        </div>  
      </div>  
  
      <div class="calc-summary-box">  
        <div class="calc-item">  
          <small>الإجمالي</small>  
          <strong style="color:var(--primary);" id="evTotalDisplay">0 ر.س</strong>  
        </div>  
        <div class="calc-item">  
          <small>المتبقي</small>  
          <strong style="color:var(--expense);" id="evRemainingDisplay">0 ر.س</strong>  
        </div>  
      </div>  
  
      <button class="btn-primary" id="confirmEventBookBtn">تأكيد الحجز وإقفال اليوم</button>  
      <button class="btn-danger-outline" id="cancelEventBookBtn" style="display:none;">إلغاء الحجز وفتح اليوم</button>  
    </div>  
  </div>  
  
  <!-- نافذة حجز قسم الشاليه -->  
  <div class="modal-backdrop" id="chaletDayModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="chaletDayTitle">حجز شاليه</h3>  
        <button class="close-btn" onclick="closeModal('chaletDayModal')">✕</button>  
      </div>  
      <div class="field-group">  
        <label for="chGuestName">اسم المستأجر أو ملاحظة (اختياري)</label>  
        <input type="text" id="chGuestName" placeholder="مثلاً: أبو محمد" />  
      </div>  
      <div class="grid-2">  
        <div class="field-group">  
          <label for="chRent">سعر الإيجار (ر.س)</label>  
          <input type="number" id="chRent" min="0" step="50" placeholder="0" oninput="updateChaletCalc()" />  
        </div>  
        <div class="field-group">  
          <label for="chDeposit">العربون (ر.س)</label>  
          <input type="number" id="chDeposit" min="0" step="50" placeholder="0" oninput="updateChaletCalc()" />  
        </div>  
      </div>  
  
      <div class="calc-summary-box">  
        <div class="calc-item">  
          <small>سعر الإيجار</small>  
          <strong style="color:var(--primary);" id="chTotalDisplay">0 ر.س</strong>  
        </div>  
        <div class="calc-item">  
          <small>المتبقي</small>  
          <strong style="color:var(--expense);" id="chRemainingDisplay">0 ر.س</strong>  
        </div>  
      </div>  
  
      <button class="btn-primary" id="confirmChaletBookBtn">تأكيد الحجز وإقفال اليوم</button>  
      <button class="btn-danger-outline" id="cancelChaletBookBtn" style="display:none;">إلغاء الحجز وفتح اليوم</button>  
    </div>  
  </div>  
  
  <!-- نافذة ضبط أسعار أيام الأسبوع -->  
  <div class="modal-backdrop" id="ratesModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="ratesModalTitle">أسعار أيام الأسبوع</h3>  
        <button class="close-btn" onclick="closeModal('ratesModal')">✕</button>  
      </div>  
      <div class="grid-2">  
        <div class="field-group"><label>الأحد</label><input type="number" id="rate_0" min="0" step="50" /></div>  
        <div class="field-group"><label>الإثنين</label><input type="number" id="rate_1" min="0" step="50" /></div>  
        <div class="field-group"><label>الثلاثاء</label><input type="number" id="rate_2" min="0" step="50" /></div>  
        <div class="field-group"><label>الأربعاء</label><input type="number" id="rate_3" min="0" step="50" /></div>  
        <div class="field-group"><label>الخميس</label><input type="number" id="rate_4" min="0" step="50" /></div>  
        <div class="field-group"><label>الجمعة</label><input type="number" id="rate_5" min="0" step="50" /></div>  
        <div class="field-group"><label>السبت</label><input type="number" id="rate_6" min="0" step="50" /></div>  
      </div>  
      <button class="btn-primary" id="saveRatesBtn">حفظ الأسعار</button>  
    </div>  
  </div>  
  
  <!-- نافذة مصاريف شاليهات ساندس الموحدة للشهر -->  
  <div class="modal-backdrop" id="sandsExpenseModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="sandsExpenseTitle">مصاريف ساندس</h3>  
        <button class="close-btn" onclick="closeModal('sandsExpenseModal')">✕</button>  
      </div>  
  
      <div style="font-size:0.84rem; font-weight:800; margin:4px 0 8px; color:var(--primary);">الكهرباء والماء:</div>  
      <div class="grid-2">  
        <div class="field-group">  
          <label>الكهرباء</label>  
          <input type="number" id="expElec" min="0" step="10" placeholder="0" oninput="recalcSandsExpenseTotal()" />  
        </div>  
        <div class="field-group">  
          <label>الماء</label>  
          <input type="number" id="expWater" min="0" step="10" placeholder="0" oninput="recalcSandsExpenseTotal()" />  
        </div>  
      </div>  
  
      <!-- الرواتب الديناميكية -->  
      <div class="dyn-section">  
        <div class="dyn-header">  
          <span>تفصيل الرواتب</span>  
          <span class="dyn-total-badge" id="salaryTotalBadge">إجمالي الرواتب: 0 ر.س</span>  
        </div>  
        <div class="dyn-list" id="salaryItemsList"></div>  
        <button type="button" class="add-row-btn" onclick="addDynRow('salary')">+ إضافة راتب</button>  
      </div>  
  
      <!-- الصيانة الديناميكية -->  
      <div class="dyn-section">  
        <div class="dyn-header">  
          <span>تفصيل الصيانة</span>  
          <span class="dyn-total-badge" id="maintTotalBadge">إجمالي الصيانة: 0 ر.س</span>  
        </div>  
        <div class="dyn-list" id="maintItemsList"></div>  
        <button type="button" class="add-row-btn" onclick="addDynRow('maint')">+ إضافة صيانة</button>  
      </div>  
  
      <!-- المشتريات الديناميكية -->  
      <div class="dyn-section">  
        <div class="dyn-header">  
          <span>تفصيل المشتريات</span>  
          <span class="dyn-total-badge" id="purchTotalBadge">إجمالي المشتريات: 0 ر.س</span>  
        </div>  
        <div class="dyn-list" id="purchItemsList"></div>  
        <button type="button" class="add-row-btn" onclick="addDynRow('purch')">+ إضافة مشترى</button>  
      </div>  
  
      <div class="month-total-bar">  
        <span>إجمالي مصاريف ساندس للشهر:</span>  
        <span style="color:var(--expense);" id="sandsGrandExpenseDisplay">0 ر.س</span>  
      </div>  
  
      <button class="btn-primary" id="saveSandsExpenseBtn">حفظ مصاريف الشهر</button>  
    </div>  
  </div>  
  
  <!-- نافذة الإيراد اليدوي الإضافي للقسم -->  
  <div class="modal-backdrop" id="sectionIncomeModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="secIncomeModalTitle">إيراد إضافي للشهر</h3>  
        <button class="close-btn" onclick="closeModal('sectionIncomeModal')">✕</button>  
      </div>  
      <div class="field-group">  
        <label>إيرادات إضافية يدوية غير التقويم (ر.س)</label>  
        <input type="number" id="secManualIncomeInput" min="0" step="100" placeholder="0" />  
      </div>  
      <button class="btn-primary" id="saveSecIncomeBtn">حفظ الإيراد</button>  
    </div>  
  </div>  
  
  <script>  
    const STORAGE_KEY = "sands_chalets_unified_v7";  
    const PREV_KEY = "sands_chalets_v6";  
    const MONTHS = [  
      "يناير (1)", "فبراير (2)", "مارس (3)", "أبريل (4)",  
      "مايو (5)", "يونيو (6)", "يوليو (7)", "أغسطس (8)",  
      "سبتمبر (9)", "أكتوبر (10)", "نوفمبر (11)", "ديسمبر (12)"  
    ];  
    const DAY_NAMES = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];  
  
    function createEmptyExpenseObj(name, idx) {  
      return {  
        month: idx + 1,  
        name,  
        expElec: 0,  
        expWater: 0,  
        salaryItems: [],  
        maintItems: [],  
        purchItems: []  
      };  
    }  
  
    function createEmptyIncomeObj(name, idx) {  
      return {  
        month: idx + 1,  
        name,  
        manualIncome: 0  
      };  
    }  
  
    function createEmptyExpenseYear() {  
      return MONTHS.map((name, i) => createEmptyExpenseObj(name, i));  
    }  
  
    function createEmptyIncomeYear() {  
      return MONTHS.map((name, i) => createEmptyIncomeObj(name, i));  
    }  
  
    function createSectionData(yearsList) {  
      const yearsObj = {};  
      yearsList.forEach(y => {  
        yearsObj[y] = createEmptyIncomeYear();  
      });  
      return {  
        rates: { 0: 0, 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 },  
        bookings: {},  
        years: yearsObj  
      };  
    }  
  
    function createDefaultState() {  
      const years = [2026, 2027];  
      const expensesYears = {};  
      years.forEach(y => {  
        expensesYears[y] = createEmptyExpenseYear();  
      });  
      return {  
        years,  
        activeYear: 2026,  
        seasonality: { 2026: 1.0, 2027: 1.0 },  
        sandsExpenses: { years: expensesYears },  
        events: createSectionData(years),  
        chalet: createSectionData(years)  
      };  
    }  
  
    function normalizeExpenseObj(m, idx) {  
      const base = createEmptyExpenseObj(MONTHS[idx], idx);  
      base.expElec = Number(m.expElec || 0);  
      base.expWater = Number(m.expWater || 0);  
      base.salaryItems = Array.isArray(m.salaryItems)  
        ? m.salaryItems.map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }))  
        : [];  
      base.maintItems = Array.isArray(m.maintItems)  
        ? m.maintItems.map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }))  
        : [];  
      base.purchItems = Array.isArray(m.purchItems)  
        ? m.purchItems.map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }))  
        : [];  
      return base;  
    }  
  
    function mergeLegacyExpensesIntoUnified(st, y) {  
      const target = st.sandsExpenses.years[y];  
      ["events", "chalet"].forEach(secKey => {  
        const legacyArr = st[secKey]?.years?.[y];  
        if (!Array.isArray(legacyArr)) return;  
        legacyArr.forEach((lm, idx) => {  
          const hasLegacyExp =  
            Number(lm.expElec || 0) > 0 ||  
            Number(lm.expWater || 0) > 0 ||  
            (Array.isArray(lm.salaryItems) && lm.salaryItems.some(x => Number(x.amount || 0) > 0)) ||  
            (Array.isArray(lm.maintItems) && lm.maintItems.some(x => Number(x.amount || 0) > 0)) ||  
            (Array.isArray(lm.purchItems) && lm.purchItems.some(x => Number(x.amount || 0) > 0));  
  
          if (!hasLegacyExp) return;  
          const tm = target[idx];  
          tm.expElec += Number(lm.expElec || 0);  
          tm.expWater += Number(lm.expWater || 0);  
          if (Array.isArray(lm.salaryItems)) {  
            lm.salaryItems.forEach(x => {  
              if (x.name || Number(x.amount || 0) > 0) {  
                tm.salaryItems.push({ name: x.name || "راتب", amount: Number(x.amount || 0) });  
              }  
            });  
          }  
          if (Array.isArray(lm.maintItems)) {  
            lm.maintItems.forEach(x => {  
              if (x.name || Number(x.amount || 0) > 0) {  
                tm.maintItems.push({ name: x.name || "صيانة", amount: Number(x.amount || 0) });  
              }  
            });  
          }  
          if (Array.isArray(lm.purchItems)) {  
            lm.purchItems.forEach(x => {  
              if (x.name || Number(x.amount || 0) > 0) {  
                tm.purchItems.push({ name: x.name || "مشتريات", amount: Number(x.amount || 0) });  
              }  
            });  
          }  
          // مسح المصروفات القديمة من القسم بعد دمجها في ساندس الموحدة  
          lm.expElec = 0;  
          lm.expWater = 0;  
          lm.salaryItems = [];  
          lm.maintItems = [];  
          lm.purchItems = [];  
        });  
      });  
    }  
  
    function ensureYearStructure(st, y) {  
      if (!st.years.includes(y)) st.years.push(y);  
      st.years.sort((a, b) => a - b);  
      if (!st.seasonality) st.seasonality = {};  
      if (!st.seasonality[y]) st.seasonality[y] = 1.0;  
  
      if (!st.sandsExpenses) st.sandsExpenses = { years: {} };  
      if (!st.sandsExpenses.years) st.sandsExpenses.years = {};  
      if (!st.sandsExpenses.years[y]) {  
        st.sandsExpenses.years[y] = createEmptyExpenseYear();  
      } else {  
        st.sandsExpenses.years[y] = st.sandsExpenses.years[y].map((m, idx) => normalizeExpenseObj(m, idx));  
      }  
      mergeLegacyExpensesIntoUnified(st, y);  
  
      ["events", "chalet"].forEach(sec => {  
        if (!st[sec].years) st[sec].years = {};  
        if (!st[sec].years[y]) {  
          st[sec].years[y] = createEmptyIncomeYear();  
        } else {  
          st[sec].years[y] = st[sec].years[y].map((m, idx) => ({  
            month: idx + 1,  
            name: MONTHS[idx],  
            manualIncome: Number(m.manualIncome || 0)  
          }));  
        }  
      });  
    }  
  
    function loadState() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEY) || localStorage.getItem(PREV_KEY);  
        if (raw) {  
          const p = JSON.parse(raw);  
          if (p.events && p.chalet && Array.isArray(p.years)) {  
            ensureYearStructure(p, 2026);  
            ensureYearStructure(p, 2027);  
            return p;  
          }  
        }  
        return createDefaultState();  
      } catch {  
        return createDefaultState();  
      }  
    }  
  
    let state = loadState();  
    let calSection = "events";  
    let calMonthIdx = 11;  
    let selectedDateKey = null;  
    let editingExpenseMonthIdx = null;  
    let editingIncomeSec = null;  
    let editingIncomeMonthIdx = null;  
    let tempSalaryItems = [];  
    let tempMaintItems = [];  
    let tempPurchItems = [];  
  
    function saveState() {  
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));  
    }  
  
    function sar(n) {  
      return `${Math.round(n).toLocaleString("en-US")} ر.س`;  
    }  
  
    function dateKey(y, mIdx, d) {  
      return `${y}-${String(mIdx + 1).padStart(2, "0")}-${String(d).padStart(2, "0")}`;  
    }  
  
    function getBookingTotal(b) {  
      if (!b) return 0;  
      if (typeof b.total === "number") return Number(b.total || 0);  
      if (typeof b.rent === "number") {  
        return Number(b.rent || 0) + Number(b.restaurant || 0) + Number(b.coffee || 0);  
      }  
      return Number(b.price || 0);  
    }  
  
    function getBookingRemaining(b) {  
      if (!b) return 0;  
      if (typeof b.remaining === "number") return Number(b.remaining || 0);  
      if (typeof b.rent === "number" || typeof b.deposit === "number") {  
        return Math.max(0, getBookingTotal(b) - Number(b.deposit || 0));  
      }  
      return 0;  
    }  
  
    function getSectionMonthIncome(secKey, year, mIdx) {  
      ensureYearStructure(state, year);  
      const sec = state[secKey];  
      const m = sec.years[year][mIdx];  
      const prefix = `${year}-${String(mIdx + 1).padStart(2, "0")}-`;  
      let calIncome = 0;  
      let bookedDays = 0;  
  
      Object.entries(sec.bookings).forEach(([k, b]) => {  
        if (k.startsWith(prefix)) {  
          calIncome += getBookingTotal(b);  
          bookedDays += 1;  
        }  
      });  
  
      const manualIncome = Number(m.manualIncome || 0);  
      const income = calIncome + manualIncome;  
      const totalDaysInMonth = new Date(year, mIdx + 1, 0).getDate();  
  
      return {  
        month: mIdx + 1,  
        name: m.name,  
        income,  
        calIncome,  
        manualIncome,  
        bookedDays,  
        totalDaysInMonth  
      };  
    }  
  
    function summarizeIncomeSection(secKey, year) {  
      const rows = MONTHS.map((_, i) => getSectionMonthIncome(secKey, year, i));  
      const totalIncome = rows.reduce((s, r) => s + r.income, 0);  
      const totalCalIncome = rows.reduce((s, r) => s + r.calIncome, 0);  
      const totalManualIncome = rows.reduce((s, r) => s + r.manualIncome, 0);  
      const totalBooked = rows.reduce((s, r) => s + r.bookedDays, 0);  
      return { rows, totalIncome, totalCalIncome, totalManualIncome, totalBooked };  
    }  
  
    function getSandsMonthExpense(year, mIdx) {  
      ensureYearStructure(state, year);  
      const m = state.sandsExpenses.years[year][mIdx];  
      const salarySum = (m.salaryItems || []).reduce((s, x) => s + Number(x.amount || 0), 0);  
      const maintSum = (m.maintItems || []).reduce((s, x) => s + Number(x.amount || 0), 0);  
      const purchSum = (m.purchItems || []).reduce((s, x) => s + Number(x.amount || 0), 0);  
      const expense = Number(m.expElec || 0) + Number(m.expWater || 0) + salarySum + maintSum + purchSum;  
  
      return {  
        month: mIdx + 1,  
        name: m.name,  
        expense,  
        salarySum,  
        maintSum,  
        purchSum,  
        raw: m  
      };  
    }  
  
    function renderAlerts(id, highMonths, avgExpense) {  
      const el = document.getElementById(id);  
      if (!highMonths.length) {  
        el.innerHTML = "";  
        return;  
      }  
      el.innerHTML = highMonths.map(m => {  
        const parts = [];  
        if (m.raw?.expElec) parts.push(`كهرباء ${sar(m.raw.expElec)}`);  
        if (m.raw?.expWater) parts.push(`ماء ${sar(m.raw.expWater)}`);  
        if (m.salarySum) parts.push(`رواتب ${sar(m.salarySum)}`);  
        if (m.maintSum) parts.push(`صيانة ${sar(m.maintSum)}`);  
        if (m.purchSum) parts.push(`مشتريات ${sar(m.purchSum)}`);  
        const detail = parts.length ? ` (${parts.join("، ")})` : "";  
        return `  
          <div class="alert-box">  
            <span>⚠️</span>  
            <div>تنبيه: مصاريف ساندس في <strong>${m.name}</strong> بلغت <strong>${sar(m.expense)}</strong>${detail} وهو مرتفع مقارنة بالمتوسط (${sar(avgExpense)}).</div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderHomeSandsList(rows, totalIncome, avgExpense, threshold, activeCount) {  
      const el = document.getElementById("homeMonthList");  
      el.innerHTML = rows.map((r, idx) => {  
        const net = r.income - r.expense;  
        const share = totalIncome > 0 ? ((r.income / totalIncome) * 100).toFixed(1) : "0.0";  
        const isHigh = activeCount > 1 && r.expense > threshold && r.expense > 0;  
  
        return `  
          <div class="month-card ${isHigh ? "high-expense" : ""}" onclick="openSandsExpenseEdit(${idx})">  
            <div class="month-info" style="flex:1;">  
              <h4>  
                ${r.name}  
                <span class="tag tag-share">${share}% من الدخل</span>  
                ${r.bookedDays > 0 ? `<span class="tag tag-occ">${r.bookedDays} حجز</span>` : ""}  
                ${isHigh ? `<span class="tag tag-warn">صرف مرتفع</span>` : ""}  
              </h4>  
              <div class="month-sub">  
                <span>دخل ساندس: <span class="inc-txt">${sar(r.income)}</span></span>  
                <span>مصاريف ساندس: <span class="exp-txt">${sar(r.expense)}</span></span>  
              </div>  
              <div class="bar-track">  
                <div class="bar-fill" style="width:${Math.min(100, Number(share))}%"></div>  
              </div>  
            </div>  
            <div style="text-align:left;">  
              <strong style="display:block; font-size:0.96rem;">${sar(net)}</strong>  
              <small style="color:var(--primary); font-size:0.72rem; font-weight:700;">مصاريف الشهر ✎</small>  
            </div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderSectionIncomeList(containerId, rows, totalIncome, secKey) {  
      const el = document.getElementById(containerId);  
      el.innerHTML = rows.map((r, idx) => {  
        const share = totalIncome > 0 ? ((r.income / totalIncome) * 100).toFixed(1) : "0.0";  
        const occ = Math.round((r.bookedDays / r.totalDaysInMonth) * 100);  
  
        return `  
          <div class="month-card" onclick="openSectionIncomeEdit('${secKey}', ${idx})">  
            <div class="month-info" style="flex:1;">  
              <h4>  
                ${r.name}  
                <span class="tag tag-share">${share}% من القسم</span>  
                ${r.bookedDays > 0 ? `<span class="tag tag-occ">${r.bookedDays} يوم (${occ}%)</span>` : ""}  
              </h4>  
              <div class="month-sub">  
                <span>التقويم: <span class="inc-txt">${sar(r.calIncome)}</span></span>  
                <span>إضافي: <strong>${sar(r.manualIncome)}</strong></span>  
              </div>  
              <div class="bar-track">  
                <div class="bar-fill" style="width:${Math.min(100, Number(share))}%"></div>  
              </div>  
            </div>  
            <div style="text-align:left;">  
              <strong style="display:block; font-size:0.96rem; color:var(--income);">${sar(r.income)}</strong>  
              <small style="color:var(--primary); font-size:0.72rem; font-weight:700;">إيراد إضافي ✎</small>  
            </div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderYearSelectors() {  
      const pillsEl = document.getElementById("yearPillsContainer");  
      pillsEl.innerHTML = state.years.map(y => `  
        <button class="year-pill ${y === state.activeYear ? "active" : ""}" onclick="selectYear(${y})">${y}</button>  
      `).join("");  
  
      const calYearSel = document.getElementById("calYearSelect");  
      calYearSel.innerHTML = state.years.map(y => `  
        <option value="${y}" ${y === state.activeYear ? "selected" : ""}>${y}</option>  
      `).join("");  
    }  
  
    window.selectYear = function(y) {  
      state.activeYear = Number(y);  
      renderAll();  
    };  
  
    function renderCalendar() {  
      const y = state.activeYear;  
      const sec = state[calSection];  
      const daysInMonth = new Date(y, calMonthIdx + 1, 0).getDate();  
      const firstDayOfWeek = new Date(y, calMonthIdx, 1).getDay();  
  
      let bookedCount = 0;  
      let monthRev = 0;  
      let cellsHtml = "";  
  
      for (let e = 0; e < firstDayOfWeek; e++) {  
        cellsHtml += `<div class="day-cell empty"></div>`;  
      }  
  
      for (let d = 1; d <= daysInMonth; d++) {  
        const k = dateKey(y, calMonthIdx, d);  
        const dow = new Date(y, calMonthIdx, d).getDay();  
        const booking = sec.bookings[k];  
        const defaultRate = Number(sec.rates[dow] || 0);  
  
        if (booking) {  
          bookedCount++;  
          const total = getBookingTotal(booking);  
          monthRev += total;  
          const rem = getBookingRemaining(booking);  
          const namePart = booking.guestName || booking.note || "محجوز";  
          const statusTxt = rem > 0 ? `${namePart} (باقي ${rem})` : namePart;  
  
          cellsHtml += `  
            <div class="day-cell booked" onclick="openDayModal('${k}', ${dow})">  
              <span class="day-num">${d}</span>  
              <span class="day-price">${total.toLocaleString("en-US")}</span>  
              <span class="day-status">${statusTxt}</span>  
            </div>  
          `;  
        } else {  
          cellsHtml += `  
            <div class="day-cell" onclick="openDayModal('${k}', ${dow})">  
              <span class="day-num">${d}</span>  
              <span class="day-price">${defaultRate > 0 ? defaultRate.toLocaleString("en-US") : "متاح"}</span>  
              <span class="day-status" style="color:var(--income);">متاح</span>  
            </div>  
          `;  
        }  
      }  
  
      document.getElementById("calendarDaysGrid").innerHTML = cellsHtml;  
      document.getElementById("calBookedCount").textContent = bookedCount;  
      document.getElementById("calAvailCount").textContent = daysInMonth - bookedCount;  
      document.getElementById("calMonthRevenue").textContent = sar(monthRev);  
    }  
  
    function renderAll() {  
      saveState();  
      const y = state.activeYear;  
      ensureYearStructure(state, y);  
      renderYearSelectors();  
  
      const s = Number(state.seasonality[y] || 1);  
      const evSum = summarizeIncomeSection("events", y);  
      const chSum = summarizeIncomeSection("chalet", y);  
      const expRows = MONTHS.map((_, i) => getSandsMonthExpense(y, i));  
  
      const combinedRows = MONTHS.map((name, i) => {  
        const inc = evSum.rows[i].income + chSum.rows[i].income;  
        const exp = expRows[i].expense;  
        const bookedDays = evSum.rows[i].bookedDays + chSum.rows[i].bookedDays;  
        return {  
          month: i + 1,  
          name,  
          income: inc,  
          expense: exp,  
          salarySum: expRows[i].salarySum,  
          maintSum: expRows[i].maintSum,  
          purchSum: expRows[i].purchSum,  
          raw: expRows[i].raw,  
          bookedDays  
        };  
      });  
  
      const activeMonths = combinedRows.filter(r => r.income > 0 || r.expense > 0);  
      const activeCount = activeMonths.length || 1;  
      const totalIncome = evSum.totalIncome + chSum.totalIncome;  
      const totalExpense = expRows.reduce((s, r) => s + r.expense, 0);  
      const net = totalIncome - totalExpense;  
      const avgExpense = totalExpense / activeCount;  
      const projInc = (totalIncome / activeCount) * 12 * s;  
      const projNet = projInc - avgExpense * 12;  
      const threshold = avgExpense * 1.75;  
      const highMonths = activeMonths.length > 1  
        ? activeMonths.filter(r => r.expense > threshold && r.expense > 0)  
        : [];  
  
      // 1. الرئيسية (ساندس الموحدة)  
      document.getElementById("homeHeroLabel").textContent = `صافي ربح شاليهات ساندس — ${y}`;  
      document.getElementById("homeListTitle").textContent = `مصاريف وملخص ساندس (${y})`;  
      document.getElementById("homeNet").textContent = sar(net);  
      document.getElementById("homeIncome").textContent = sar(totalIncome);  
      document.getElementById("homeExpense").textContent = sar(totalExpense);  
      document.getElementById("homeForecast").textContent = sar(projInc);  
      renderAlerts("homeAlerts", highMonths, avgExpense);  
      renderHomeSandsList(combinedRows, totalIncome, avgExpense, threshold, activeMonths.length);  
  
      // 2. قسم المناسبات (دخل فقط)  
      document.getElementById("eventsHeroLabel").textContent = `دخل قسم المناسبات — ${y}`;  
      document.getElementById("eventsListTitle").textContent = `دخل المناسبات الشهري (${y})`;  
      document.getElementById("eventsIncomeHero").textContent = sar(evSum.totalIncome);  
      document.getElementById("eventsCalIncome").textContent = sar(evSum.totalCalIncome);  
      document.getElementById("eventsManualIncome").textContent = sar(evSum.totalManualIncome);  
      document.getElementById("eventsBookedDays").textContent = evSum.totalBooked;  
      renderSectionIncomeList("eventsMonthList", evSum.rows, evSum.totalIncome, "events");  
  
      // 3. قسم الشاليه (دخل فقط)  
      document.getElementById("chaletHeroLabel").textContent = `دخل قسم الشاليه — ${y}`;  
      document.getElementById("chaletListTitle").textContent = `دخل الشاليه الشهري (${y})`;  
      document.getElementById("chaletIncomeHero").textContent = sar(chSum.totalIncome);  
      document.getElementById("chaletCalIncome").textContent = sar(chSum.totalCalIncome);  
      document.getElementById("chaletManualIncome").textContent = sar(chSum.totalManualIncome);  
      document.getElementById("chaletBookedDays").textContent = chSum.totalBooked;  
      renderSectionIncomeList("chaletMonthList", chSum.rows, chSum.totalIncome, "chalet");  
  
      // 4. التوقعات والرسوم البيانية  
      document.getElementById("anaSeasonTitle").textContent = `معامل الموسمية لسنة ${y}`;  
      document.getElementById("chartTitle").textContent = `مقارنة الدخل الشهري (${y})`;  
      document.getElementById("seasonRange").value = s;  
      document.getElementById("seasonVal").textContent = `${s.toFixed(2)}x`;  
      document.getElementById("anaProjInc").textContent = sar(projInc);  
      document.getElementById("anaProjNet").textContent = sar(projNet);  
  
      document.getElementById("cmpEvInc").textContent = sar(evSum.totalIncome);  
      document.getElementById("cmpEvDays").textContent = `${evSum.totalBooked} يوم`;  
      document.getElementById("cmpEvAvgNight").textContent = evSum.totalBooked ? sar(evSum.totalIncome / evSum.totalBooked) : "0 ر.س";  
  
      document.getElementById("cmpChInc").textContent = sar(chSum.totalIncome);  
      document.getElementById("cmpChDays").textContent = `${chSum.totalBooked} يوم`;  
      document.getElementById("cmpChAvgNight").textContent = chSum.totalBooked ? sar(chSum.totalIncome / chSum.totalBooked) : "0 ر.س";  
  
      const maxVal = Math.max(1, ...evSum.rows.map(r => r.income), ...chSum.rows.map(r => r.income));  
      document.getElementById("incomeChartBars").innerHTML = MONTHS.map((_, i) => {  
        const evH = Math.round((evSum.rows[i].income / maxVal) * 100);  
        const chH = Math.round((chSum.rows[i].income / maxVal) * 100);  
        return `  
          <div class="chart-col">  
            <div class="bar-pair">  
              <div class="b-ev" style="height:${evH}%"></div>  
              <div class="b-ch" style="height:${chH}%"></div>  
            </div>  
            <span class="chart-lbl">${i + 1}</span>  
          </div>  
        `;  
      }).join("");  
  
      renderCalendar();  
    }  
  
    // قوائم التقويم  
    const monthSelect = document.getElementById("calMonthSelect");  
    MONTHS.forEach((name, idx) => {  
      const opt = document.createElement("option");  
      opt.value = idx;  
      opt.textContent = name;  
      if (idx === calMonthIdx) opt.selected = true;  
      monthSelect.appendChild(opt);  
    });  
  
    monthSelect.addEventListener("change", (e) => {  
      calMonthIdx = Number(e.target.value);  
      renderCalendar();  
    });  
  
    document.getElementById("calYearSelect").addEventListener("change", (e) => {  
      state.activeYear = Number(e.target.value);  
      renderAll();  
    });  
  
    document.getElementById("addNextYearBtn").addEventListener("click", () => {  
      const nextY = Math.max(...state.years) + 1;  
      ensureYearStructure(state, nextY);  
      state.activeYear = nextY;  
      renderAll();  
    });  
  
    document.querySelectorAll(".pill-btn").forEach(btn => {  
      btn.addEventListener("click", () => {  
        document.querySelectorAll(".pill-btn").forEach(b => b.classList.remove("active"));  
        btn.classList.add("active");  
        calSection = btn.dataset.calSec;  
        renderCalendar();  
      });  
    });  
  
    window.closeModal = function(id) {  
      document.getElementById(id).classList.remove("open");  
    };  
  
    // حساب الإجمالي والمتبقي في نافذة المناسبات  
    window.updateEventCalc = function() {  
      const rent = Math.max(0, Number(document.getElementById("evRent").value || 0));  
      const rest = Math.max(0, Number(document.getElementById("evRestaurant").value || 0));  
      const coffee = Math.max(0, Number(document.getElementById("evCoffee").value || 0));  
      const deposit = Math.max(0, Number(document.getElementById("evDeposit").value || 0));  
      const total = rent + rest + coffee;  
      const remaining = Math.max(0, total - deposit);  
  
      document.getElementById("evTotalDisplay").textContent = sar(total);  
      document.getElementById("evRemainingDisplay").textContent = sar(remaining);  
    };  
  
    // حساب الإيجار والمتبقي في نافذة الشاليه  
    window.updateChaletCalc = function() {  
      const rent = Math.max(0, Number(document.getElementById("chRent").value || 0));  
      const deposit = Math.max(0, Number(document.getElementById("chDeposit").value || 0));  
      const remaining = Math.max(0, rent - deposit);  
  
      document.getElementById("chTotalDisplay").textContent = sar(rent);  
      document.getElementById("chRemainingDisplay").textContent = sar(remaining);  
    };  
  
    window.openDayModal = function(dKey, dow) {  
      selectedDateKey = dKey;  
      const sec = state[calSection];  
      const existing = sec.bookings[dKey];  
      const [yStr, mStr, dStr] = dKey.split("-");  
      const dateLabel = `${DAY_NAMES[dow]} ${Number(dStr)}/${Number(mStr)}/${yStr}`;  
  
      if (calSection === "events") {  
        document.getElementById("eventDayTitle").textContent = `قسم المناسبات — ${dateLabel}`;  
        document.getElementById("evGuestName").value = existing ? (existing.guestName || existing.note || "") : "";  
        document.getElementById("evRent").value = existing  
          ? (existing.rent !== undefined ? existing.rent : (existing.price || ""))  
          : (sec.rates[dow] || "");  
        document.getElementById("evRestaurant").value = existing && existing.restaurant ? existing.restaurant : "";  
        document.getElementById("evCoffee").value = existing && existing.coffee ? existing.coffee : "";  
        document.getElementById("evDeposit").value = existing && existing.deposit ? existing.deposit : "";  
        document.getElementById("cancelEventBookBtn").style.display = existing ? "block" : "none";  
        updateEventCalc();  
        document.getElementById("eventDayModal").classList.add("open");  
      } else {  
        document.getElementById("chaletDayTitle").textContent = `قسم الشاليه — ${dateLabel}`;  
        document.getElementById("chGuestName").value = existing ? (existing.guestName || existing.note || "") : "";  
        document.getElementById("chRent").value = existing  
          ? (existing.rent !== undefined ? existing.rent : getBookingTotal(existing))  
          : (sec.rates[dow] || "");  
        document.getElementById("chDeposit").value = existing && existing.deposit ? existing.deposit : "";  
        document.getElementById("cancelChaletBookBtn").style.display = existing ? "block" : "none";  
        updateChaletCalc();  
        document.getElementById("chaletDayModal").classList.add("open");  
      }  
    };  
  
    document.getElementById("confirmEventBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      const guestName = document.getElementById("evGuestName").value.trim();  
      const rent = Math.max(0, Number(document.getElementById("evRent").value || 0));  
      const restaurant = Math.max(0, Number(document.getElementById("evRestaurant").value || 0));  
      const coffee = Math.max(0, Number(document.getElementById("evCoffee").value || 0));  
      const deposit = Math.max(0, Number(document.getElementById("evDeposit").value || 0));  
      const total = rent + restaurant + coffee;  
      const remaining = Math.max(0, total - deposit);  
  
      state.events.bookings[selectedDateKey] = {  
        guestName,  
        rent,  
        restaurant,  
        coffee,  
        deposit,  
        total,  
        remaining,  
        price: total  
      };  
      closeModal("eventDayModal");  
      renderAll();  
    });  
  
    document.getElementById("cancelEventBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      delete state.events.bookings[selectedDateKey];  
      closeModal("eventDayModal");  
      renderAll();  
    });  
  
    document.getElementById("confirmChaletBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      const guestName = document.getElementById("chGuestName").value.trim();  
      const rent = Math.max(0, Number(document.getElementById("chRent").value || 0));  
      const deposit = Math.max(0, Number(document.getElementById("chDeposit").value || 0));  
      const remaining = Math.max(0, rent - deposit);  
  
      state.chalet.bookings[selectedDateKey] = {  
        guestName,  
        note: guestName,  
        rent,  
        deposit,  
        total: rent,  
        remaining,  
        price: rent  
      };  
      closeModal("chaletDayModal");  
      renderAll();  
    });  
  
    document.getElementById("cancelChaletBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      delete state.chalet.bookings[selectedDateKey];  
      closeModal("chaletDayModal");  
      renderAll();  
    });  
  
    // أسعار الأيام  
    document.getElementById("openRatesBtn").addEventListener("click", () => {  
      const secTitle = calSection === "events" ? "قسم المناسبات" : "قسم الشاليه";  
      document.getElementById("ratesModalTitle").textContent = `أسعار الأيام — ${secTitle}`;  
      for (let i = 0; i < 7; i++) {  
        document.getElementById(`rate_${i}`).value = state[calSection].rates[i] || "";  
      }  
      document.getElementById("ratesModal").classList.add("open");  
    });  
  
    document.getElementById("saveRatesBtn").addEventListener("click", () => {  
      for (let i = 0; i < 7; i++) {  
        state[calSection].rates[i] = Math.max(0, Number(document.getElementById(`rate_${i}`).value || 0));  
      }  
      closeModal("ratesModal");  
      renderAll();  
    });  
  
    // مصاريف ساندس الموحدة للشهر  
    function getDynConfig(type) {  
      if (type === "salary") {  
        return {  
          list: tempSalaryItems,  
          containerId: "salaryItemsList",  
          ph: "مسمى الراتب (مثل: عامل، حارس)"  
        };  
      }  
      if (type === "maint") {  
        return {  
          list: tempMaintItems,  
          containerId: "maintItemsList",  
          ph: "نوع الصيانة (مثل: كنب، مسبح)"  
        };  
      }  
      return {  
        list: tempPurchItems,  
        containerId: "purchItemsList",  
        ph: "اسم المشترى"  
      };  
    }  
  
    function renderDynList(type) {  
      const cfg = getDynConfig(type);  
      const container = document.getElementById(cfg.containerId);  
  
      container.innerHTML = cfg.list.map((item, idx) => `  
        <div class="dyn-row">  
          <input type="text" placeholder="${cfg.ph}" value="${item.name.replace(/"/g, "&quot;")}" oninput="updateDynField('${type}', ${idx}, 'name', this.value)" />  
          <input type="number" min="0" step="10" placeholder="المبلغ" value="${item.amount || ""}" oninput="updateDynField('${type}', ${idx}, 'amount', this.value)" />  
          <button type="button" class="del-row-btn" onclick="removeDynRow('${type}', ${idx})">✕</button>  
        </div>  
      `).join("");  
      recalcSandsExpenseTotal();  
    }  
  
    window.addDynRow = function(type) {  
      const cfg = getDynConfig(type);  
      cfg.list.push({ name: "", amount: 0 });  
      renderDynList(type);  
    };  
  
    window.removeDynRow = function(type, idx) {  
      const cfg = getDynConfig(type);  
      cfg.list.splice(idx, 1);  
      renderDynList(type);  
    };  
  
    window.updateDynField = function(type, idx, field, val) {  
      const cfg = getDynConfig(type);  
      if (!cfg.list[idx]) return;  
      cfg.list[idx][field] = field === "amount" ? Math.max(0, Number(val || 0)) : val;  
      recalcSandsExpenseTotal();  
    };  
  
    window.recalcSandsExpenseTotal = function() {  
      const elec = Math.max(0, Number(document.getElementById("expElec").value || 0));  
      const water = Math.max(0, Number(document.getElementById("expWater").value || 0));  
      const salarySum = tempSalaryItems.reduce((s, x) => s + Number(x.amount || 0), 0);  
      const maintSum = tempMaintItems.reduce((s, x) => s + Number(x.amount || 0), 0);  
      const purchSum = tempPurchItems.reduce((s, x) => s + Number(x.amount || 0), 0);  
      const grand = elec + water + salarySum + maintSum + purchSum;  
  
      document.getElementById("salaryTotalBadge").textContent = `إجمالي الرواتب: ${sar(salarySum)}`;  
      document.getElementById("maintTotalBadge").textContent = `إجمالي الصيانة: ${sar(maintSum)}`;  
      document.getElementById("purchTotalBadge").textContent = `إجمالي المشتريات: ${sar(purchSum)}`;  
      document.getElementById("sandsGrandExpenseDisplay").textContent = sar(grand);  
    };  
  
    window.openSandsExpenseEdit = function(idx) {  
      editingExpenseMonthIdx = idx;  
      const y = state.activeYear;  
      ensureYearStructure(state, y);  
      const m = state.sandsExpenses.years[y][idx];  
  
      document.getElementById("sandsExpenseTitle").textContent = `مصاريف ساندس — ${m.name} (${y})`;  
      document.getElementById("expElec").value = m.expElec || "";  
      document.getElementById("expWater").value = m.expWater || "";  
  
      tempSalaryItems = (m.salaryItems || []).map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }));  
      tempMaintItems = (m.maintItems || []).map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }));  
      tempPurchItems = (m.purchItems || []).map(x => ({ name: x.name || "", amount: Number(x.amount || 0) }));  
  
      if (tempSalaryItems.length === 0) tempSalaryItems.push({ name: "", amount: 0 });  
      if (tempMaintItems.length === 0) tempMaintItems.push({ name: "", amount: 0 });  
      if (tempPurchItems.length === 0) tempPurchItems.push({ name: "", amount: 0 });  
  
      renderDynList("salary");  
      renderDynList("maint");  
      renderDynList("purch");  
      document.getElementById("sandsExpenseModal").classList.add("open");  
    };  
  
    document.getElementById("saveSandsExpenseBtn").addEventListener("click", () => {  
      if (editingExpenseMonthIdx === null) return;  
      const y = state.activeYear;  
      const m = state.sandsExpenses.years[y][editingExpenseMonthIdx];  
      m.expElec = Math.max(0, Number(document.getElementById("expElec").value || 0));  
      m.expWater = Math.max(0, Number(document.getElementById("expWater").value || 0));  
      m.salaryItems = tempSalaryItems  
        .filter(x => x.name.trim() !== "" || Number(x.amount || 0) > 0)  
        .map(x => ({ name: x.name.trim() || "راتب", amount: Math.max(0, Number(x.amount || 0)) }));  
      m.maintItems = tempMaintItems  
        .filter(x => x.name.trim() !== "" || Number(x.amount || 0) > 0)  
        .map(x => ({ name: x.name.trim() || "صيانة", amount: Math.max(0, Number(x.amount || 0)) }));  
      m.purchItems = tempPurchItems  
        .filter(x => x.name.trim() !== "" || Number(x.amount || 0) > 0)  
        .map(x => ({ name: x.name.trim() || "مشتريات", amount: Math.max(0, Number(x.amount || 0)) }));  
  
      closeModal("sandsExpenseModal");  
      renderAll();  
    });  
  
    // الإيراد الإضافي اليدوي لكل قسم  
    window.openSectionIncomeEdit = function(secKey, idx) {  
      editingIncomeSec = secKey;  
      editingIncomeMonthIdx = idx;  
      const y = state.activeYear;  
      const m = state[secKey].years[y][idx];  
      const secTitle = secKey === "events" ? "قسم المناسبات" : "قسم الشاليه";  
      document.getElementById("secIncomeModalTitle").textContent = `${secTitle} — ${m.name} (${y})`;  
      document.getElementById("secManualIncomeInput").value = m.manualIncome || "";  
      document.getElementById("sectionIncomeModal").classList.add("open");  
    };  
  
    document.getElementById("saveSecIncomeBtn").addEventListener("click", () => {  
      if (!editingIncomeSec || editingIncomeMonthIdx === null) return;  
      const y = state.activeYear;  
      state[editingIncomeSec].years[y][editingIncomeMonthIdx].manualIncome = Math.max(  
        0,  
        Number(document.getElementById("secManualIncomeInput").value || 0)  
      );  
      closeModal("sectionIncomeModal");  
      renderAll();  
    });  
  
    // التنقل السفلي  
    document.querySelectorAll(".nav-item").forEach(btn => {  
      btn.addEventListener("click", () => {  
        document.querySelectorAll(".nav-item").forEach(b => b.classList.remove("active"));  
        document.querySelectorAll(".screen").forEach(sc => sc.classList.remove("active"));  
        btn.classList.add("active");  
        document.getElementById(`screen-${btn.dataset.target}`).classList.add("active");  
        window.scrollTo({ top: 0, behavior: "smooth" });  
      });  
    });  
  
    document.getElementById("seasonRange").addEventListener("input", (e) => {  
      state.seasonality[state.activeYear] = Number(e.target.value);  
      renderAll();  
    });  
  
    // تصدير Excel (CSV)  
    document.getElementById("excelBtn").addEventListener("click", () => {  
      const y = state.activeYear;  
      const ev = summarizeIncomeSection("events", y).rows;  
      const ch = summarizeIncomeSection("chalet", y).rows;  
      let csv = `\uFEFFالسنة (${y}) - الشهر,دخل المناسبات,دخل الشاليه,إجمالي الدخل,كهرباء ساندس,ماء ساندس,رواتب ساندس,صيانة ساندس,مشتريات ساندس,إجمالي مصاريف ساندس,صافي الربح\n`;  
      MONTHS.forEach((name, i) => {  
        const exp = getSandsMonthExpense(y, i);  
        const inc = ev[i].income + ch[i].income;  
        const net = inc - exp.expense;  
        csv += `${name},${ev[i].income},${ch[i].income},${inc},${exp.raw.expElec},${exp.raw.expWater},${exp.salarySum},${exp.maintSum},${exp.purchSum},${exp.expense},${net}\n`;  
      });  
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });  
      const url = URL.createObjectURL(blob);  
      const a = document.createElement("a");  
      a.href = url;  
      a.download = `sands-chalets-${y}.csv`;  
      a.click();  
      URL.revokeObjectURL(url);  
    });  
  
    document.getElementById("exportBtn").addEventListener("click", () => {  
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });  
      const url = URL.createObjectURL(blob);  
      const a = document.createElement("a");  
      a.href = url;  
      a.download = "sands-chalets-backup.json";  
      a.click();  
      URL.revokeObjectURL(url);  
    });  
  
    document.getElementById("importInput").addEventListener("change", (e) => {  
      const file = e.target.files?.[0];  
      if (!file) return;  
      const reader = new FileReader();  
      reader.onload = () => {  
        try {  
          const data = JSON.parse(reader.result);  
          if (data.events && data.chalet && Array.isArray(data.years)) {  
            state = data;  
            ensureYearStructure(state, 2026);  
            ensureYearStructure(state, 2027);  
            renderAll();  
            alert("تمت استعادة البيانات بنجاح.");  
          } else {  
            alert("ملف غير مطابق.");  
          }  
        } catch {  
          alert("ملف غير صالح.");  
        }  
      };  
      reader.readAsText(file);  
      e.target.value = "";  
    });  
  
    document.getElementById("resetBtn").addEventListener("click", () => {  
      if (confirm("هل أنت متأكد من تصفير جميع حجوزات وحسابات شاليهات ساندس؟")) {  
        state = createDefaultState();  
        renderAll();  
      }  
    });  
  
    renderAll();  
  </script>  
</body>  
</html>  
