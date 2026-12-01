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
      padding: 0 16px;  
      z-index: 100;  
      box-shadow: 0 4px 16px rgba(78, 50, 23, 0.25);  
    }  
  
    .brand {  
      display: flex;  
      align-items: center;  
      gap: 10px;  
    }  
  
    .brand-icon {  
      width: 36px;  
      height: 36px;  
      border-radius: 11px;  
      background: rgba(255, 255, 255, 0.16);  
      display: grid;  
      place-items: center;  
      font-weight: 800;  
      font-size: 1.05rem;  
      border: 1px solid rgba(255, 255, 255, 0.28);  
    }  
  
    .brand-title {  
      font-size: 1.12rem;  
      font-weight: 800;  
      margin: 0;  
    }  
  
    .brand-sub {  
      font-size: 0.7rem;  
      opacity: 0.85;  
      margin: 0;  
    }  
  
    .top-actions {  
      display: flex;  
      gap: 5px;  
    }  
  
    .icon-btn {  
      background: rgba(255, 255, 255, 0.14);  
      border: 1px solid rgba(255, 255, 255, 0.22);  
      color: #fff;  
      border-radius: 9px;  
      padding: 6px 9px;  
      font-size: 0.74rem;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    .container {  
      max-width: 820px;  
      margin: 0 auto;  
      padding: 14px 15px;  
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
      gap: 8px;  
    }  
  
    .cal-month-select {  
      font-size: 1rem;  
      font-weight: 800;  
      padding: 7px 12px;  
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
      padding: 8px 12px;  
      border-radius: 10px;  
      font-weight: 800;  
      font-size: 0.8rem;  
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
      aspect-ratio: 1 / 1.12;  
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
      opacity: 0.9;  
    }  
  
    .day-status {  
      font-size: 0.58rem;  
      margin-top: 2px;  
      font-weight: 700;  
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
      max-width: 540px;  
      max-height: 88vh;  
      overflow-y: auto;  
      background: var(--surface);  
      border-radius: 24px 24px 0 0;  
      padding: 20px 20px 28px;  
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
      margin-bottom: 12px;  
    }  
  
    .field-group label {  
      display: block;  
      font-size: 0.8rem;  
      font-weight: 700;  
      margin-bottom: 5px;  
      color: var(--muted);  
    }  
  
    .field-group input {  
      width: 100%;  
      padding: 11px 12px;  
      border: 1px solid var(--border);  
      border-radius: 11px;  
      font-size: 0.98rem;  
      font-weight: 700;  
      font-family: inherit;  
    }  
  
    .grid-2 {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 10px;  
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
      margin-top: 6px;  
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
  
    <!-- 1. الرئيسية -->  
    <section class="screen active" id="screen-home">  
      <div class="hero-card">  
        <div class="hero-label">صافي ربح شاليهات ساندس (الإجمالي العام)</div>  
        <h2 class="hero-amount" id="homeNet">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>إجمالي الدخل</span>  
            <strong id="homeIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>إجمالي الصرف</span>  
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
        ملخص الأشهر (الإجمالي للقسمين)  
        <span>النسبة والإشغال</span>  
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
          <select id="calMonthSelect" class="cal-month-select"></select>  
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
  
    <!-- 3. قسم المناسبات -->  
    <section class="screen" id="screen-events">  
      <div class="hero-card">  
        <div class="hero-label">صافي ربح قسم المناسبات</div>  
        <h2 class="hero-amount" id="eventsNet">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>الدخل</span>  
            <strong id="eventsIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>المصروفات</span>  
            <strong id="eventsExpense">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>توقع السنة</span>  
            <strong id="eventsForecast">0 ر.س</strong>  
          </div>  
        </div>  
      </div>  
  
      <div id="eventsAlerts"></div>  
  
      <div class="section-title">  
        أشهر قسم المناسبات  
        <span>اضغط لتفصيل المصروفات أو تعديل الدخل</span>  
      </div>  
      <div class="month-list" id="eventsMonthList"></div>  
    </section>  
  
    <!-- 4. قسم الشاليه -->  
    <section class="screen" id="screen-chalet">  
      <div class="hero-card">  
        <div class="hero-label">صافي ربح قسم الشاليه</div>  
        <h2 class="hero-amount" id="chaletNet">0 ر.س</h2>  
        <div class="hero-grid">  
          <div class="hero-stat">  
            <span>الدخل</span>  
            <strong id="chaletIncome">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>المصروفات</span>  
            <strong id="chaletExpense">0 ر.س</strong>  
          </div>  
          <div class="hero-stat">  
            <span>توقع السنة</span>  
            <strong id="chaletForecast">0 ر.س</strong>  
          </div>  
        </div>  
      </div>  
  
      <div id="chaletAlerts"></div>  
  
      <div class="section-title">  
        أشهر قسم الشاليه  
        <span>اضغط لتفصيل المصروفات أو تعديل الدخل</span>  
      </div>  
      <div class="month-list" id="chaletMonthList"></div>  
    </section>  
  
    <!-- 5. التوقعات والرسوم -->  
    <section class="screen" id="screen-analytics">  
      <div class="card-box">  
        <div style="display:flex; justify-content:space-between; font-weight:800; margin-bottom:8px;">  
          <span>معامل الموسمية لنهاية السنة</span>  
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
          <strong style="font-size:0.92rem;">مقارنة الدخل الشهري للقسمين</strong>  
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
          <p>الدخل: <strong id="cmpEvInc">0 ر.س</strong></p>  
          <p>الصرف: <strong id="cmpEvExp">0 ر.س</strong></p>  
          <p>متوسط الليلة: <strong id="cmpEvAvgNight">0 ر.س</strong></p>  
        </div>  
        <div class="mini-box">  
          <h4>قسم الشاليه</h4>  
          <p>الدخل: <strong id="cmpChInc">0 ر.س</strong></p>  
          <p>الصرف: <strong id="cmpChExp">0 ر.س</strong></p>  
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
  
  <!-- نافذة حجز / إلغاء يوم في التقويم -->  
  <div class="modal-backdrop" id="dayModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="dayModalTitle">حجز يوم</h3>  
        <button class="close-btn" onclick="closeModal('dayModal')">✕</button>  
      </div>  
      <div class="field-group">  
        <label for="dayPriceInput">سعر الحجز لهذا اليوم (ر.س)</label>  
        <input type="number" id="dayPriceInput" min="0" step="50" />  
      </div>  
      <div class="field-group">  
        <label for="dayNoteInput">اسم المستأجر أو ملاحظة (اختياري)</label>  
        <input type="text" id="dayNoteInput" placeholder="مثلاً: أبو محمد - عربون مدفوع" />  
      </div>  
      <button class="btn-primary" id="confirmBookBtn">تأكيد الحجز وإقفال اليوم</button>  
      <button class="btn-danger-outline" id="cancelBookBtn" style="display:none;">إلغاء الحجز وفتح اليوم</button>  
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
  
  <!-- نافذة تعديل مالية الشهر وتفصيل المصروفات -->  
  <div class="modal-backdrop" id="monthModal">  
    <div class="modal-sheet">  
      <div class="modal-header">  
        <h3 id="monthModalTitle">مالية الشهر</h3>  
        <button class="close-btn" onclick="closeModal('monthModal')">✕</button>  
      </div>  
      <div class="field-group">  
        <label>إيرادات إضافية يدوية غير التقويم (ر.س)</label>  
        <input type="number" id="mManualIncome" min="0" step="100" placeholder="0" />  
      </div>  
      <div style="font-size:0.84rem; font-weight:800; margin:12px 0 8px; color:var(--primary);">تفصيل مصروفات الشهر:</div>  
      <div class="grid-2">  
        <div class="field-group"><label>صيانة وإصلاحات</label><input type="number" id="expMaint" min="0" step="50" placeholder="0" /></div>  
        <div class="field-group"><label>كهرباء ومياه</label><input type="number" id="expUtil" min="0" step="50" placeholder="0" /></div>  
        <div class="field-group"><label>نظافة وضيافة</label><input type="number" id="expClean" min="0" step="50" placeholder="0" /></div>  
        <div class="field-group"><label>تسويق ومشتريات</label><input type="number" id="expOther" min="0" step="50" placeholder="0" /></div>  
      </div>  
      <button class="btn-primary" id="saveMonthBtn">حفظ بيانات الشهر</button>  
    </div>  
  </div>  
  
  <script>  
    const STORAGE_KEY = "sands_chalets_pro_v3";  
    const YEAR = 2026;  
    const MONTHS = [  
      "يناير (1)", "فبراير (2)", "مارس (3)", "أبريل (4)",  
      "مايو (5)", "يونيو (6)", "يوليو (7)", "أغسطس (8)",  
      "سبتمبر (9)", "أكتوبر (10)", "نوفمبر (11)", "ديسمبر (12)"  
    ];  
    const DAY_NAMES = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];  
  
    function createSectionData() {  
      return {  
        rates: { 0: 0, 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 },  
        bookings: {}, // key: "YYYY-MM-DD" -> { price, note }  
        months: MONTHS.map((name, i) => ({  
          month: i + 1,  
          name,  
          manualIncome: 0,  
          expMaint: 0,  
          expUtil: 0,  
          expClean: 0,  
          expOther: 0  
        }))  
      };  
    }  
  
    function emptyState() {  
      return {  
        seasonality: 1.0,  
        events: createSectionData(),  
        chalet: createSectionData()  
      };  
    }  
  
    let state = loadState();  
    let calSection = "events";  
    let calMonthIdx = 11; // ديسمبر افتراضياً  
    let selectedDateKey = null;  
    let editingMonthSec = null;  
    let editingMonthIdx = null;  
  
    function loadState() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEY);  
        if (!raw) return emptyState();  
        const p = JSON.parse(raw);  
        return p.events && p.chalet ? p : emptyState();  
      } catch {  
        return emptyState();  
      }  
    }  
  
    function saveState() {  
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));  
    }  
  
    function sar(n) {  
      return `${Math.round(n).toLocaleString("en-US")} ر.س`;  
    }  
  
    function dateKey(y, mIdx, d) {  
      return `${y}-${String(mIdx + 1).padStart(2, "0")}-${String(d).padStart(2, "0")}`;  
    }  
  
    function getMonthFinance(secKey, mIdx) {  
      const sec = state[secKey];  
      const m = sec.months[mIdx];  
      const prefix = `${YEAR}-${String(mIdx + 1).padStart(2, "0")}-`;  
      let calIncome = 0;  
      let bookedDays = 0;  
  
      Object.entries(sec.bookings).forEach(([k, b]) => {  
        if (k.startsWith(prefix)) {  
          calIncome += Number(b.price || 0);  
          bookedDays += 1;  
        }  
      });  
  
      const income = calIncome + Number(m.manualIncome || 0);  
      const expense = Number(m.expMaint || 0) + Number(m.expUtil || 0) + Number(m.expClean || 0) + Number(m.expOther || 0);  
      const totalDaysInMonth = new Date(YEAR, mIdx + 1, 0).getDate();  
  
      return {  
        month: mIdx + 1,  
        name: m.name,  
        income,  
        calIncome,  
        expense,  
        bookedDays,  
        totalDaysInMonth,  
        raw: m  
      };  
    }  
  
    function summarizeSection(secKey) {  
      const rows = MONTHS.map((_, i) => getMonthFinance(secKey, i));  
      const active = rows.filter(r => r.income > 0 || r.expense > 0);  
      const count = active.length || 1;  
      const totalIncome = rows.reduce((s, r) => s + r.income, 0);  
      const totalExpense = rows.reduce((s, r) => s + r.expense, 0);  
      const totalBooked = rows.reduce((s, r) => s + r.bookedDays, 0);  
      const net = totalIncome - totalExpense;  
      const avgIncome = totalIncome / count;  
      const avgExpense = totalExpense / count;  
      const projIncome = avgIncome * 12 * Number(state.seasonality || 1);  
      const projNet = projIncome - avgExpense * 12;  
      const threshold = avgExpense * 1.75;  
      const highMonths = active.length > 1 ? active.filter(r => r.expense > threshold && r.expense > 0) : [];  
  
      return { rows, totalIncome, totalExpense, net, avgExpense, projIncome, projNet, threshold, highMonths, activeCount: active.length, totalBooked };  
    }  
  
    function renderAlerts(id, summary) {  
      const el = document.getElementById(id);  
      if (!summary.highMonths.length) {  
        el.innerHTML = "";  
        return;  
      }  
      el.innerHTML = summary.highMonths.map(m => {  
        const parts = [];  
        if (m.raw?.expMaint) parts.push(`صيانة ${sar(m.raw.expMaint)}`);  
        if (m.raw?.expUtil) parts.push(`كهرباء/مياه ${sar(m.raw.expUtil)}`);  
        if (m.raw?.expClean) parts.push(`نظافة ${sar(m.raw.expClean)}`);  
        if (m.raw?.expOther) parts.push(`أخرى ${sar(m.raw.expOther)}`);  
        const detail = parts.length ? ` (${parts.join("، ")})` : "";  
        return `  
          <div class="alert-box">  
            <span>⚠️</span>  
            <div>تنبيه: مصروف <strong>${m.name}</strong> بلغ <strong>${sar(m.expense)}</strong>${detail} وهو مرتفع مقارنة بالمتوسط (${sar(summary.avgExpense)}).</div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderMonthList(containerId, rows, summary, secKey) {  
      const el = document.getElementById(containerId);  
      el.innerHTML = rows.map((r, idx) => {  
        const net = r.income - r.expense;  
        const share = summary.totalIncome > 0 ? ((r.income / summary.totalIncome) * 100).toFixed(1) : "0.0";  
        const occ = Math.round((r.bookedDays / r.totalDaysInMonth) * 100);  
        const isHigh = summary.activeCount > 1 && r.expense > summary.threshold && r.expense > 0;  
        const editable = secKey !== "all";  
  
        return `  
          <div class="month-card ${isHigh ? "high-expense" : ""}" ${editable ? `onclick="openMonthEdit('${secKey}', ${idx})"` : ""}>  
            <div class="month-info" style="flex:1;">  
              <h4>  
                ${r.name}  
                <span class="tag tag-share">${share}% من الدخل</span>  
                ${r.bookedDays > 0 ? `<span class="tag tag-occ">${r.bookedDays} يوم (${occ}%)</span>` : ""}  
                ${isHigh ? `<span class="tag tag-warn">صرف مرتفع</span>` : ""}  
              </h4>  
              <div class="month-sub">  
                <span>دخل: <span class="inc-txt">${sar(r.income)}</span></span>  
                <span>صرف: <span class="exp-txt">${sar(r.expense)}</span></span>  
              </div>  
              <div class="bar-track">  
                <div class="bar-fill" style="width:${Math.min(100, Number(share))}%"></div>  
              </div>  
            </div>  
            <div style="text-align:left;">  
              <strong style="display:block; font-size:0.96rem;">${sar(net)}</strong>  
              <small style="color:var(--primary); font-size:0.72rem; font-weight:700;">${editable ? "تفصيل ✎" : "إجمالي"}</small>  
            </div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderCalendar() {  
      const sec = state[calSection];  
      const daysInMonth = new Date(YEAR, calMonthIdx + 1, 0).getDate();  
      const firstDayOfWeek = new Date(YEAR, calMonthIdx, 1).getDay(); // 0 = الأحد  
  
      let bookedCount = 0;  
      let monthRev = 0;  
      let cellsHtml = "";  
  
      for (let e = 0; e < firstDayOfWeek; e++) {  
        cellsHtml += `<div class="day-cell empty"></div>`;  
      }  
  
      for (let d = 1; d <= daysInMonth; d++) {  
        const k = dateKey(YEAR, calMonthIdx, d);  
        const dow = new Date(YEAR, calMonthIdx, d).getDay();  
        const booking = sec.bookings[k];  
        const defaultRate = Number(sec.rates[dow] || 0);  
  
        if (booking) {  
          bookedCount++;  
          monthRev += Number(booking.price || 0);  
          cellsHtml += `  
            <div class="day-cell booked" onclick="openDayModal('${k}', ${dow})">  
              <span class="day-num">${d}</span>  
              <span class="day-price">${Number(booking.price).toLocaleString("en-US")}</span>  
              <span class="day-status">محجوز</span>  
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
      const s = Number(state.seasonality || 1);  
      const evSum = summarizeSection("events");  
      const chSum = summarizeSection("chalet");  
  
      const allRows = MONTHS.map((name, i) => ({  
        month: i + 1,  
        name,  
        income: evSum.rows[i].income + chSum.rows[i].income,  
        expense: evSum.rows[i].expense + chSum.rows[i].expense,  
        bookedDays: evSum.rows[i].bookedDays + chSum.rows[i].bookedDays,  
        totalDaysInMonth: evSum.rows[i].totalDaysInMonth * 2  
      }));  
  
      const allActive = allRows.filter(r => r.income > 0 || r.expense > 0);  
      const allCount = allActive.length || 1;  
      const allIncome = evSum.totalIncome + chSum.totalIncome;  
      const allExpense = evSum.totalExpense + chSum.totalExpense;  
      const allNet = allIncome - allExpense;  
      const allAvgExp = allExpense / allCount;  
      const allProjInc = (allIncome / allCount) * 12 * s;  
      const allProjNet = allProjInc - allAvgExp * 12;  
      const allSummary = {  
        totalIncome: allIncome,  
        totalExpense: allExpense,  
        avgExpense: allAvgExp,  
        threshold: allAvgExp * 1.75,  
        activeCount: allActive.length,  
        highMonths: allActive.length > 1 ? allActive.filter(r => r.expense > allAvgExp * 1.75 && r.expense > 0) : []  
      };  
  
      // الرئيسية  
      document.getElementById("homeNet").textContent = sar(allNet);  
      document.getElementById("homeIncome").textContent = sar(allIncome);  
      document.getElementById("homeExpense").textContent = sar(allExpense);  
      document.getElementById("homeForecast").textContent = sar(allProjInc);  
      renderAlerts("homeAlerts", allSummary);  
      renderMonthList("homeMonthList", allRows, allSummary, "all");  
  
      // المناسبات  
      document.getElementById("eventsNet").textContent = sar(evSum.net);  
      document.getElementById("eventsIncome").textContent = sar(evSum.totalIncome);  
      document.getElementById("eventsExpense").textContent = sar(evSum.totalExpense);  
      document.getElementById("eventsForecast").textContent = sar(evSum.projIncome);  
      renderAlerts("eventsAlerts", evSum);  
      renderMonthList("eventsMonthList", evSum.rows, evSum, "events");  
  
      // الشاليه  
      document.getElementById("chaletNet").textContent = sar(chSum.net);  
      document.getElementById("chaletIncome").textContent = sar(chSum.totalIncome);  
      document.getElementById("chaletExpense").textContent = sar(chSum.totalExpense);  
      document.getElementById("chaletForecast").textContent = sar(chSum.projIncome);  
      renderAlerts("chaletAlerts", chSum);  
      renderMonthList("chaletMonthList", chSum.rows, chSum, "chalet");  
  
      // التوقعات والرسم البياني  
      document.getElementById("seasonRange").value = s;  
      document.getElementById("seasonVal").textContent = `${s.toFixed(2)}x`;  
      document.getElementById("anaProjInc").textContent = sar(allProjInc);  
      document.getElementById("anaProjNet").textContent = sar(allProjNet);  
  
      document.getElementById("cmpEvInc").textContent = sar(evSum.totalIncome);  
      document.getElementById("cmpEvExp").textContent = sar(evSum.totalExpense);  
      document.getElementById("cmpEvAvgNight").textContent = evSum.totalBooked ? sar(evSum.totalIncome / evSum.totalBooked) : "0 ر.س";  
  
      document.getElementById("cmpChInc").textContent = sar(chSum.totalIncome);  
      document.getElementById("cmpChExp").textContent = sar(chSum.totalExpense);  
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
  
    // تهيئة قائمة الأشهر في التقويم  
    const monthSelect = document.getElementById("calMonthSelect");  
    MONTHS.forEach((name, idx) => {  
      const opt = document.createElement("option");  
      opt.value = idx;  
      opt.textContent = `${name} — ${YEAR}`;  
      if (idx === calMonthIdx) opt.selected = true;  
      monthSelect.appendChild(opt);  
    });  
  
    monthSelect.addEventListener("change", (e) => {  
      calMonthIdx = Number(e.target.value);  
      renderCalendar();  
    });  
  
    document.querySelectorAll(".pill-btn").forEach(btn => {  
      btn.addEventListener("click", () => {  
        document.querySelectorAll(".pill-btn").forEach(b => b.classList.remove("active"));  
        btn.classList.add("active");  
        calSection = btn.dataset.calSec;  
        renderCalendar();  
      });  
    });  
  
    // نوافذ الحجز  
    window.closeModal = function(id) {  
      document.getElementById(id).classList.remove("open");  
    };  
  
    window.openDayModal = function(dKey, dow) {  
      selectedDateKey = dKey;  
      const sec = state[calSection];  
      const existing = sec.bookings[dKey];  
      const secTitle = calSection === "events" ? "قسم المناسبات" : "قسم الشاليه";  
      const [, mStr, dStr] = dKey.split("-");  
  
      document.getElementById("dayModalTitle").textContent = `${secTitle} — ${DAY_NAMES[dow]} ${Number(dStr)}/${Number(mStr)}`;  
      document.getElementById("dayPriceInput").value = existing ? existing.price : (sec.rates[dow] || "");  
      document.getElementById("dayNoteInput").value = existing ? existing.note : "";  
      document.getElementById("cancelBookBtn").style.display = existing ? "block" : "none";  
      document.getElementById("dayModal").classList.add("open");  
    };  
  
    document.getElementById("confirmBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      const price = Math.max(0, Number(document.getElementById("dayPriceInput").value || 0));  
      const note = document.getElementById("dayNoteInput").value.trim();  
      state[calSection].bookings[selectedDateKey] = { price, note };  
      closeModal("dayModal");  
      renderAll();  
    });  
  
    document.getElementById("cancelBookBtn").addEventListener("click", () => {  
      if (!selectedDateKey) return;  
      delete state[calSection].bookings[selectedDateKey];  
      closeModal("dayModal");  
      renderAll();  
    });  
  
    // نافذة أسعار الأيام  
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
  
    // نافذة تفصيل الشهر  
    window.openMonthEdit = function(secKey, idx) {  
      editingMonthSec = secKey;  
      editingMonthIdx = idx;  
      const m = state[secKey].months[idx];  
      const title = secKey === "events" ? "قسم المناسبات" : "قسم الشاليه";  
      document.getElementById("monthModalTitle").textContent = `${title} — ${m.name}`;  
      document.getElementById("mManualIncome").value = m.manualIncome || "";  
      document.getElementById("expMaint").value = m.expMaint || "";  
      document.getElementById("expUtil").value = m.expUtil || "";  
      document.getElementById("expClean").value = m.expClean || "";  
      document.getElementById("expOther").value = m.expOther || "";  
      document.getElementById("monthModal").classList.add("open");  
    };  
  
    document.getElementById("saveMonthBtn").addEventListener("click", () => {  
      if (editingMonthSec === null) return;  
      const m = state[editingMonthSec].months[editingMonthIdx];  
      m.manualIncome = Math.max(0, Number(document.getElementById("mManualIncome").value || 0));  
      m.expMaint = Math.max(0, Number(document.getElementById("expMaint").value || 0));  
      m.expUtil = Math.max(0, Number(document.getElementById("expUtil").value || 0));  
      m.expClean = Math.max(0, Number(document.getElementById("expClean").value || 0));  
      m.expOther = Math.max(0, Number(document.getElementById("expOther").value || 0));  
      closeModal("monthModal");  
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
      state.seasonality = Number(e.target.value);  
      renderAll();  
    });  
  
    // تصدير Excel (CSV)  
    document.getElementById("excelBtn").addEventListener("click", () => {  
      const ev = summarizeSection("events").rows;  
      const ch = summarizeSection("chalet").rows;  
      let csv = "\uFEFFالشهر,دخل المناسبات,مصروف المناسبات,أيام المناسبات,دخل الشاليه,مصروف الشاليه,أيام الشاليه,الإجمالي الصافي\n";  
      MONTHS.forEach((name, i) => {  
        const net = (ev[i].income + ch[i].income) - (ev[i].expense + ch[i].expense);  
        csv += `${name},${ev[i].income},${ev[i].expense},${ev[i].bookedDays},${ch[i].income},${ch[i].expense},${ch[i].bookedDays},${net}\n`;  
      });  
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });  
      const url = URL.createObjectURL(blob);  
      const a = document.createElement("a");  
      a.href = url;  
      a.download = "sands-chalets-report.csv";  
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
          if (data.events && data.chalet) {  
            state = data;  
            renderAll();  
            alert("تمت استعادة البيانات بنجاح.");  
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
        state = emptyState();  
        renderAll();  
      }  
    });  
  
    renderAll();  
  </script>  
</body>  
</html>  
