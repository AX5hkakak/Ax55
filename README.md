<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إلى رنا ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&family=Amiri:ital,wght@0,700;1,400&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: linear-gradient(135deg, #1a0612 0%, #3d0c24 50%, #1a0612 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            position: relative;
        }

        /* قلوب عائمة في الخلفية */
        .hearts-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .heart-particle {
            position: absolute;
            bottom: -50px;
            color: rgba(255, 77, 109, 0.35);
            font-size: 20px;
            animation: floatUp linear infinite;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* شاشة الباسورد */
        #login-screen {
            position: relative;
            z-index: 10;
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 117, 143, 0.3);
            padding: 40px 30px;
            border-radius: 24px;
            text-align: center;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
            transition: all 0.5s ease;
        }

        #login-screen h2 {
            font-family: 'Amiri', serif;
            font-size: 2rem;
            color: #ff758f;
            margin-bottom: 10px;
        }

        #login-screen p {
            font-size: 0.95rem;
            color: #f8edeb;
            margin-bottom: 25px;
            opacity: 0.85;
        }

        .input-group input {
            width: 100%;
            padding: 14px 20px;
            border-radius: 12px;
            border: 1px solid rgba(255, 117, 143, 0.4);
            background: rgba(0, 0, 0, 0.3);
            color: #fff;
            font-size: 1.1rem;
            text-align: center;
            font-family: 'Cairo', sans-serif;
            outline: none;
            transition: 0.3s;
            margin-bottom: 15px;
        }

        .input-group input:focus {
            border-color: #ff4d6d;
            box-shadow: 0 0 15px rgba(255, 77, 109, 0.4);
        }

        .btn {
            background: linear-gradient(45deg, #ff4d6d, #ff758f);
            color: white;
            border: none;
            padding: 12px 35px;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: 700;
            font-family: 'Cairo', sans-serif;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            width: 100%;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(255, 77, 109, 0.5);
        }

        #error-msg {
            color: #ffccd5;
            font-size: 0.9rem;
            margin-top: 12px;
            min-height: 20px;
        }

        /* محتوى الموقع بعد فتح القفل */
        #main-content {
            display: none;
            position: relative;
            z-index: 10;
            width: 92%;
            max-width: 700px;
            margin: 40px auto;
            text-align: center;
            animation: fadeIn 1.2s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .card {
            background: rgba(255, 255, 255, 0.07);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 117, 143, 0.25);
            border-radius: 28px;
            padding: 40px 28px;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
        }

        .main-title {
            font-family: 'Amiri', serif;
            font-size: 3rem;
            color: #ff758f;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(255, 117, 143, 0.4);
        }

        .subtitle {
            color: #ffb3c1;
            font-size: 1.1rem;
            margin-bottom: 30px;
        }

        .love-letter {
            background: rgba(0, 0, 0, 0.25);
            border-right: 4px solid #ff4d6d;
            padding: 25px;
            border-radius: 16px;
            text-align: right;
            line-height: 2;
            font-size: 1.1rem;
            color: #fff0f3;
            margin-bottom: 30px;
        }

        .love-letter p {
            margin-bottom: 15px;
        }

        .love-letter p:last-child {
            margin-bottom: 0;
        }

        .reasons-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .reason-box {
            background: rgba(255, 77, 109, 0.12);
            border: 1px solid rgba(255, 117, 143, 0.2);
            padding: 18px;
            border-radius: 16px;
            transition: 0.3s;
        }

        .reason-box:hover {
            background: rgba(255, 77, 109, 0.22);
            transform: translateY(-4px);
        }

        .reason-box span {
            font-size: 1.8rem;
            display: block;
            margin-bottom: 8px;
        }

        .reason-box h4 {
            color: #ff8fa3;
            margin-bottom: 5px;
        }

        .reason-box p {
            font-size: 0.9rem;
            color: #f8edeb;
            opacity: 0.9;
        }

        .surprise-btn {
            background: transparent;
            border: 2px solid #ff758f;
            color: #ff758f;
            padding: 12px 30px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            font-family: 'Cairo', sans-serif;
            cursor: pointer;
            transition: 0.3s;
        }

        .surprise-btn:hover {
            background: #ff4d6d;
            border-color: #ff4d6d;
            color: #fff;
        }

        #hidden-note {
            display: none;
            margin-top: 20px;
            padding: 20px;
            background: linear-gradient(45deg, rgba(255, 77, 109, 0.25), rgba(255, 143, 163, 0.25));
            border-radius: 16px;
            font-family: 'Amiri', serif;
            font-size: 1.5rem;
            color: #fff;
            animation: fadeIn 0.8s ease;
        }
    </style>
</head>
<body>

    <!-- خلفية القلوب -->
    <div class="hearts-bg" id="hearts-bg"></div>

    <!-- شاشة الباسورد -->
    <div id="login-screen">
        <h2>مكان خاص لـ رنا ✨</h2>
        <p>اكتبي كلمة السر عشان تفتحي الرسالة</p>
        <div class="input-group">
            <!-- الباسورد الافتراضي: rana123 (تقدر تغيره من كود الجافاسكربت تحت) -->
            <input type="password" id="password-input" placeholder="كلمة السر..." onkeypress="handleEnter(event)">
        </div>
        <button class="btn" onclick="checkPassword()">دخول ❤️</button>
        <div id="error-msg"></div>
    </div>

    <!-- محتوى الصفحة -->
    <div id="main-content">
        <div class="card">
            <h1 class="main-title">إلى رنا ❤️</h1>
            <p class="subtitle">كل تفصيلة في الدنيا بتحلو بوجودك</p>

            <div class="love-letter">
                <p>يا رنا،</p>
                <p>يمكن الكلام العادي مبيعرفش يوصف قد إيه وجودك فرق في حياتي، بس حبيت أعملك المكان الصغير ده عشان يكون ليكي لوحدك، ويفكرك دايماً إنك أغلى حاجة عندي.</p>
                <p>من يوم ما عرفتك وكل حاجة بقت أهدى وأجمل.. ضحكتك بتخطف قلبي من أول ثانية، وكلامك بيهوّن أي تعب في اليوم. إنتي مش بس حبيبتي، إنتي صاحبتي وأماني وأحلى صدفة حصلتلي في الدنيا.</p>
                <p>ربنا يديمك نعمة في حياتي، ويخليكي ليا العمر كله.</p>
            </div>

            <div class="reasons-grid">
                <div class="reason-box">
                    <span>✨</span>
                    <h4>ضحكتك</h4>
                    <p>السبب الأول اللي بيخليني أنسى أي ضغط في يومي.</p>
                </div>
                <div class="reason-box">
                    <span>🤍</span>
                    <h4>قلبك</h4>
                    <p>أطيب وأحن قلب ممكن أقابله في حياتي كلها.</p>
                </div>
                <div class="reason-box">
                    <span>🌙</span>
                    <h4>وجودك</h4>
                    <p>بيخلي كل لحظة عادية تتحول لذكرى متتنسيش.</p>
                </div>
            </div>

            <button class="surprise-btn" onclick="showSurprise()">دوسي هنا يا رنا 💌</button>
            <div id="hidden-note">
                "بحبك النهاردة، وبكرة، وكل يوم جاي في عمري.. يا أحلى رنا في الدنيا ❤️"
            </div>
        </div>
    </div>

    <script>
        // --- إعدادات الباسورد ---
        // غير كلمة السر من هنا براحتك (حالياً: rana123)
        const SECRET_PASSWORD = "rana123";

        function checkPassword() {
            const input = document.getElementById("password-input").value.trim();
            const errorMsg = document.getElementById("error-msg");

            if (input === SECRET_PASSWORD) {
                document.getElementById("login-screen").style.display = "none";
                document.getElementById("main-content").style.display = "block";
                createBurstHearts();
            } else {
                errorMsg.textContent = "الباسورد غلط يا رنا.. جربي تاني 😉";
            }
        }

        function handleEnter(event) {
            if (event.key === "Enter") {
                checkPassword();
            }
        }

        function showSurprise() {
            const note = document.getElementById("hidden-note");
            note.style.display = "block";
            createBurstHearts();
        }

        // توليد القلوب العائمة في الخلفية
        function createHeart() {
            const heartsBg = document.getElementById("hearts-bg");
            const heart = document.createElement("div");
            heart.classList.add("heart-particle");
            heart.innerHTML = ["❤️", "💖", "✨", "🌸"][Math.floor(Math.random() * 4)];
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.fontSize = (Math.random() * 18 + 12) + "px";
            heart.style.animationDuration = (Math.random() * 5 + 5) + "s";
            heartsBg.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 10000);
        }

        function createBurstHearts() {
            for (let i = 0; i < 20; i++) {
                setTimeout(createHeart, i * 100);
            }
        }

        setInterval(createHeart, 600);
    </script>
</body>
</html>
