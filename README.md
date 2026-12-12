<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ملخص تفاصيل الفاتورة - EIN00365</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      background-color: #1f2024;
      color: #e8eaed;
      font-family: 'IBM Plex Sans Arabic', -apple-system, BlinkMacSystemFont, 'Segoe UI', Tahoma, sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 28px 18px;
      line-height: 1.8;
    }
    .container {
      width: 100%;
      max-width: 620px;
    }
    .top-badge {
      color: #9aa0a6;
      font-size: 0.95rem;
      font-weight: 600;
      margin-bottom: 16px;
    }
    .summary-text {
      font-size: 1.12rem;
      color: #e8eaed;
      margin-bottom: 26px;
      font-weight: 400;
    }
    .section-title {
      font-size: 1.32rem;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 18px;
    }
    .details-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .details-list li {
      position: relative;
      padding-right: 22px;
      font-size: 1.08rem;
      color: #e8eaed;
    }
    .details-list li::before {
      content: "•";
      position: absolute;
      right: 0;
      top: 0;
      color: #e8eaed;
      font-size: 1.3rem;
      line-height: 1.6;
    }
    .label {
      font-weight: 700;
      color: #ffffff;
    }
    .num {
      font-weight: 600;
      color: #f1f3f4;
      direction: ltr;
      unicode-bidi: isolate;
      display: inline-block;
    }
    .bidi-item {
      unicode-bidi: isolate;
      display: inline-block;
    }
    .divider {
      height: 1px;
      background-color: #35373d;
      margin: 28px 0 20px;
    }
    .footer-note {
      font-size: 0.88rem;
      color: #9aa0a6;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }
    .status-dot {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      color: #81c995;
      font-weight: 600;
    }
    .status-dot span {
      width: 8px;
      height: 8px;
      background-color: #81c995;
      border-radius: 50%;
      display: inline-block;
    }
  </style>
</head>
<body>
  <main class="container">
    <div class="top-badge">
      <span>ملخص البيانات الرقمية</span>
    </div>

    <p class="summary-text" id="intro-text">
      هذه فاتورة إلكترونية نقدية صادرة عبر نظام الفوترة الوطني الإلكتروني في الأردن (بتاريخ
      <span class="num" id="intro-date">08-12-2026</span> الساعة
      <span class="num" id="intro-time">12:05:37</span>، رقم الفاتورة:
      <span class="num" id="intro-id">EIN00365</span>&rlm;) ويحتوي رمز الاستجابة السريعة (QR) المحدد على بيانات الفاتورة الخاصة بالتحقق:
    </p>

    <h1 class="section-title">أبرز تفاصيل الفاتورة</h1>

    <ul class="details-list">
      <li>
        <span class="label">البائع:</span>
        <span id="field-seller">مؤسسة عمار حسن للأجهزة المحمولة</span>.
      </li>
      <li>
        <span class="label">المشتري:</span>
        <span id="field-buyer">محمد علي الحلقي</span>.
      </li>
      <li>
        <span class="label">الصنف:</span>
        <span id="field-item">(&rlm;<span class="bidi-item" dir="ltr">HP Laptop</span> - <span class="bidi-item" dir="ltr">camera laptop</span> - <span class="bidi-item" dir="rtl">إضاءة <span dir="ltr">LED</span> للتصوير</span>&rlm;)</span>.
      </li>
      <li>
        <span class="label">إجمالي قيمة الفاتورة:</span>
        <span class="num" id="field-amount">817.80</span> دينار أردني.
      </li>
    </ul>

    <div class="divider"></div>

    <div class="footer-note">
      <div class="status-dot"><span></span> تم عرض البيانات بنجاح</div>
      <div>رمز التحقق الرقمي: <span class="num" id="footer-code">EIN00365</span></div>
    </div>
  </main>

  <script>
    const params = new URLSearchParams(window.location.search);
    const seller = params.get('seller');
    const buyer = params.get('buyer');
    const item = params.get('item');
    const id = params.get('id');
    const date = params.get('date');
    const time = params.get('time');
    const amount = params.get('amount');

    if (seller) document.getElementById('field-seller').textContent = seller;
    if (buyer) document.getElementById('field-buyer').textContent = buyer;
    if (item) document.getElementById('field-item').textContent = item;
    if (id) {
      document.getElementById('intro-id').textContent = id;
      document.getElementById('footer-code').textContent = id;
      document.title = 'ملخص تفاصيل الفاتورة - ' + id;
    }
    if (date) document.getElementById('intro-date').textContent = date;
    if (time) document.getElementById('intro-time').textContent = time;
    if (amount) document.getElementById('field-amount').textContent = amount;
  </script>
</body>
</html>
