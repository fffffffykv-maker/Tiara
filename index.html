<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سامانه بانکی</title>
    <style>
        body { font-family: 'Tahoma', sans-serif; background-color: #f0f2f5; margin: 0; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .app-container { width: 100%; max-width: 400px; background: white; min-height: 100vh; box-shadow: 0 0 10px rgba(0,0,0,0.1); position: relative; overflow: hidden; }
        .header { background: #1a237e; color: white; padding: 20px; text-align: center; font-size: 1.1em; font-weight: bold; }
        .content { padding: 20px; }
        input, select { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; font-size: 16px; }
        button { width: 100%; padding: 15px; background: #1a237e; color: white; border: none; border-radius: 8px; font-size: 18px; cursor: pointer; margin-top: 10px; }
        .hidden { display: none; }
        
        /* انیمیشن لودینگ */
        .loader { border: 5px solid #f3f3f3; border-top: 5px solid #1a237e; border-radius: 50%; width: 50px; height: 50px; animation: spin 1s linear infinite; margin: 50px auto; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        
        .result-card { text-align: center; padding: 40px 20px; animation: fadeIn 1s; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .success-icon { font-size: 50px; color: #2e7d32; margin-bottom: 20px; }
        .punchline { color: #d32f2f; font-size: 22px; font-weight: bold; margin-top: 20px; line-height: 1.6; }
    </style>
</head>
<body>

<div class="app-container">
    <!-- مرحله ۱: ورود -->
    <div id="step1" class="content">
        <div class="header">سامانه هوشمند اعتبارسنجی</div>
        <p style="text-align: center; color: #666;">لطفاً جهت ورود، کد ملی و شماره موبایل خود را وارد نمایید</p>
        <input type="text" id="national_id" placeholder="کد ملی (۱۰ رقم)">
        <input type="tel" id="phone" placeholder="شماره همراه">
        <button onclick="goToStep2()">ورود به سامانه</button>
    </div>

    <!-- مرحله ۲: پرسشنامه -->
    <div id="step2" class="content hidden">
        <div class="header">تکمیل فرم صلاحیت مالی</div>
        <input type="text" id="full_name" placeholder="نام و نام خانوادگی">
        <input type="number" id="income" placeholder="درآمد ماهانه (ریال)">
        <select id="house">
            <option value="">وضعیت مالکیت منزل</option>
            <option>مالک</option>
            <option>مستاجر</option>
        </select>
        <select id="car">
            <option value="">وضعیت مالکیت خودرو</option>
            <option>دارد</option>
            <option>ندارد</option>
        </select>
        <button onclick="processData()">ارسال جهت استعلام نهایی</button>
    </div>

    <!-- مرحله ۳: لودینگ -->
    <div id="step3" class="content hidden" style="text-align: center;">
        <div class="header">در حال بررسی...</div>
        <p style="margin-top: 40px;">در حال استعلام از سامانه جامع اطلاعات بانکی...</p>
        <div class="loader"></div>
        <p style="color: #888; font-size: 14px;">لطفاً از بستن صفحه خودداری کنید</p>
    </div>

    <!-- مرحله ۴: نتیجه نهایی -->
    <div id="step4" class="content hidden">
        <div class="result-card">
            <div class="success-icon">✔</div>
            <h2 id="welcome_msg"></h2>
            <p style="font-size: 18px; color: #333;">تاییدیه صلاحیت مالی شما صادر شد.</p>
            <div class="punchline" id="final_text"></div>
        </div>
    </div>
</div>

<script>
    let userName = "";

    function goToStep2() {
        const id = document.getElementById('national_id').value;
        const phone = document.getElementById('phone').value;
        if(id.length < 10 || phone.length < 11) {
            alert("لطفاً اطلاعات را به درستی وارد کنید");
            return;
        }
        document.getElementById('step1').classList.add('hidden');
        document.getElementById('step2').classList.remove('hidden');
    }

    function processData() {
        userName = document.getElementById('full_name').value || "کاربر";
        if(userName === "") {
            alert("نام خود را وارد کنید");
            return;
        }
        document.getElementById('step2').classList.add('hidden');
        document.getElementById('step3').classList.remove('hidden');

        // شبیه‌سازی زمان بررسی (۳ ثانیه)
        setTimeout(() => {
            showResult();
        }, 3500);
    }

    function showResult() {
        document.getElementById('step3').classList.add('hidden');
        document.getElementById('step4').classList.remove('hidden');
        
        document.getElementById('welcome_msg').innerText = "جناب آقای/سرکار خانم " + userName;
        document.getElementById('final_text').innerText = "شما شرایط دریافت وام ۳۰۰ میلیونی را دارید. پس فردا صبح به بانک سپه مراجعه نمایید! (دیگه جمعه نری بانک! 😂)";
    }
</script>

</body>
</html>
