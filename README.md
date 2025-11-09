<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>موقع العروض</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%); /* خلفية مميزة متدرجة */
            margin: 0;
            padding: 20px;
            text-align: center;
            line-height: 1.6;
            min-height: 100vh;
        }
        header {
            background-color: rgba(255, 255, 255, 0.9); /* شفافية خفيفة للهيدر */
            padding: 20px;
            border-bottom: 2px solid #ddd;
            margin-bottom: 20px;
            border-radius: 10px;
        }
        .service, .special-section {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 20px 0;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            cursor: pointer;
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.5s ease, transform 0.5s ease;
            font-size: 18px;
            font-weight: bold;
            color: white;
        }
        .service:hover, .special-section:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
        }
        .service.visible, .special-section.visible {
            opacity: 1;
            transform: translateY(0);
        }
        .service img {
            width: 50px;
            height: auto;
            margin-left: 10px;
        }
        #orange-service {
            background-color: #FF6600; /* برتقالي لأورنج */
        }
        #vodafone-service {
            background-color: #FF0000; /* أحمر لفودافون */
        }
        #we-service {
            background-color: #8A2BE2; /* بنفسجي لخدمات وي */
        }
        #etisalat-service {
            background-color: #C8102E; /* أحمر لاتصالات */
        }
        #offer-60k-header {
            background: #FF6600; /* برتقالي لعرض 60 ألف */
        }
        #internet-header {
            background: #8A2BE2; /* بنفسجي للإنترنت ليتناسب مع وي */
        }
        .offer-section {
            display: none;
            margin: 20px 0;
            padding: 20px;
            background: linear-gradient(to right, #f8f9fa, #e9ecef); /* خلفية متدرجة مميزة للعروض */
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            text-align: right;
            border-left: 5px solid #FF6600; /* خط جانبي برتقالي للتميز */
        }
        .offer-item {
            margin: 10px 0;
            padding: 12px;
            background: rgba(255, 255, 255, 0.7);
            border-radius: 8px;
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.5s ease, transform 0.5s ease;
            font-size: 16px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        .offer-item.visible {
            opacity: 1;
            transform: translateY(0);
        }
        #whatsapp {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
        }
        #whatsapp img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }
    </style>
</head>
<body>
    <header>
        <h1>اهلا بيك نورتنا في موقعنا المتواضع</h1>
    </header>

    <main id="home">
        <div class="service" id="orange-service">
            خدمات أورنج
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Orange_logo.svg/240px-Orange_logo.svg.png" alt="Orange Logo">
        </div>
        <div class="service" id="vodafone-service">
            خدمات فودافون
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/95/Vodafone_logo_2017.png/240px-Vodafone_logo_2017.png" alt="Vodafone Logo"> <!-- PNG عالي الجودة للوضوح -->
        </div>
        <div class="service" id="we-service">
            خدمات وي
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0f/We_logo.svg/512px-We_logo.svg.png" alt="WE Logo">
        </div>
        <div class="service" id="etisalat-service">
            خدمات اتصالات
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b9/Etisalat_eand_Logo_EN.svg/240px-Etisalat_eand_Logo_EN.svg.png" alt="Etisalat Logo">
        </div>

        <!-- الأقسام الخاصة -->
        <div class="special-section" id="offer-60k-header">
            عرض الـ ٦٠ الف
        </div>
        <div id="offer-60k" class="offer-section">
            <div class="offer-item">1- 🌟 لو إنت عميل لأي شبكة غير أورنج هنحول خطك دلوقتي لأورنج وهنديك 60.000 وحده لمدة 6 شهور 🧡✨</div>
            <div class="offer-item">⚡عرض التحويل اللي بنقدمهولك:</div>
            <div class="offer-item">* 60 الف وحدة كل شهر</div>
            <div class="offer-item">* مكالمات اورانچ مجاني طول فترة العرض</div>
            <div class="offer-item">* باقة فري ماكس بنجددهالك أول شهر 1700 وحده</div>
            <div class="offer-item">* بنفعلك محفظة اورنچ كاش</div>
            <div class="offer-item">⭕شروط التحويل:- 👉</div>
            <div class="offer-item">1️⃣مر عليه في الشركة الي هتحول منها 4 شهور</div>
            <div class="offer-item">2️⃣ الخط يكون افراد مش شركات</div>
            <div class="offer-item">3️⃣ الخط يكون بأسم صاحب البطاقه</div>
            <div class="offer-item">⭕المطلوب :- 👇🏻👇🏻</div>
            <div class="offer-item">1️⃣صورة البطاقة الشخصية وش وضهر ، تكون على ورقة بيضه</div>
            <div class="offer-item">2️⃣الرقم المُراد تحويلة..</div>
            <div class="offer-item">3️⃣الشبكة الحالية أي..</div>
            <div class="offer-item">⭕ ‏ الخط بيتحول خلال 72 ساعة عمل أو اكتر أو اقلل ذي ما ربنا يسهلل</div>
            <div class="offer-item">*عدا الجمعه والسبت إجازة*</div>
            <div class="offer-item">عشان لو حد مستعجل ميبعتليش كدا كدا الخط شغال معاك لحد م يتحول مش هيقف ، يعني مش مستاهله ان الناس تبعتلي مسدجات كل شويه عشان حرفيا بيبقي عندي ضغط مسدجات رهيب ،</div>
            <div class="offer-item">*واخيراً الخط بيشتغل بالباقة بالـ 60 الف وحده .*</div>
        </div>

        <div class="special-section" id="internet-header">
            الإنترنت الأرضي
        </div>
        <div id="internet-section" class="offer-section">
            <div class="offer-item">*لو انت عميل انترنت ارضي ، we او vodafone او e&egypt*</div>
            <div class="offer-item">* كلمنا نحولك لـ اورنج Dsl وانت ف بيتك بعروض دايمه معاك ✅️🟠</div>
            <div class="offer-item">اول 6 شهور هتستفاد بـ👇🏻</div>
            <div class="offer-item">200 جيجا بسعر 185 جنيه</div>
            <div class="offer-item">250 جيجا بسعر 240 جنيه</div>
            <div class="offer-item">300 جيجا بسعر 270 جنيه</div>
            <div class="offer-item">500 جيجا بسعر 440 جنيه</div>
            <div class="offer-item">بعد 6 شهور بتستفاد بعروض دايمه ذي👇🏻</div>
            <div class="offer-item">باقة 400 جيجا بسعر 301ج</div>
            <div class="offer-item">باقة 500 جيجا بسعر 320 ج</div>
            <div class="offer-item">باقه 600 جيجا بسعر 375 ج</div>
            <div class="offer-item">باقه 1000 جيجا بسعر 610 ج</div>
            <div class="offer-item">سعر الباقات بيكون محسوب بعد الضريبه (بتكون كاش مش رصيد) ومستمر معاك وليست عروض لفتره محدوده</div>
            <div class="offer-item">التشغيل فـ خلال ساعـــ ٢٤ ـــه عمل</div>
        </div>
    </main>

    <a id="whatsapp" href="https://wa.me/201558296625" target="_blank">
        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/WhatsApp.svg/240px-WhatsApp.svg.png" alt="WhatsApp">
    </a>

    <script>
        // ظهور متسلسل للخدمات والأقسام الخاصة (كلها معًا)
        const allSections = document.querySelectorAll('.service, .special-section');
        allSections.forEach((section, index) => {
            setTimeout(() => {
                section.classList.add('visible');
            }, index * 500); // نصف ثانية بين كل قسم
        });

        // كليك على خدمات أورنج (مؤقت بدون عرض الـ60 ألف أو الإنترنت)
        document.getElementById('orange-service').addEventListener('click', () => {
            alert('عروض أورنج قادمة قريباً');
        });

        // الأقسام الخاصة تظهر/تختفي عند الكليك على عناوينها
        document.getElementById('offer-60k-header').addEventListener('click', () => {
            const section = document.getElementById('offer-60k');
            section.style.display = section.style.display === 'none' ? 'block' : 'none';
            if (section.style.display === 'block') {
                animateOffers('#offer-60k .offer-item');
            }
        });

        document.getElementById('internet-header').addEventListener('click', () => {
            const section = document.getElementById('internet-section');
            section.style.display = section.style.display === 'none' ? 'block' : 'none';
            if (section.style.display === 'block') {
                animateOffers('#internet-section .offer-item');
            }
        });

        // للخدمات الأخرى (مؤقت)
        document.getElementById('vodafone-service').addEventListener('click', () => {
            alert('عروض فودافون قادمة قريباً');
        });
        document.getElementById('we-service').addEventListener('click', () => {
            alert('عروض وي قادمة قريباً');
        });
        document.getElementById('etisalat-service').addEventListener('click', () => {
            alert('عروض اتصالات قادمة قريباً');
        });

        function animateOffers(selector) {
            const items = document.querySelectorAll(selector);
            items.forEach((item, index) => {
                setTimeout(() => {
                    item.classList.add('visible');
                }, index * 300);
            });
        }
    </script>
</body>
</html>
