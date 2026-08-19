<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام التقاط صور الطلاب السحابي</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            background-color: #f4f6f9;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 500px;
            margin: 40px auto;
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.08);
        }
        h2 {
            color: #333;
            margin-bottom: 5px;
        }
        p {
            color: #666;
            font-size: 14px;
            margin-bottom: 20px;
        }
        video {
            width: 100%;
            max-width: 400px;
            border-radius: 10px;
            background-color: #222;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.2);
        }
        canvas {
            display: none; /* نستخدمه كعنصر مخفي لمعالجة وتحويل اللقطة خلف الكواليس */
        }
        button {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 14px 20px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 20px;
            width: 100%;
            transition: background 0.3s ease;
        }
        button:hover {
            background-color: #0056b3;
        }
        #status {
            margin-top: 15px;
            font-weight: bold;
            color: #555;
            font-size: 15px;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>التقاط صورة الطالب</h2>
    <p>يرجى السماح بصلاحية استخدام الكاميرا والنظر إليها مباشرة</p>
    
    <!-- عرض البث الحي لكاميرا الطالب -->
    <video id="webcam" autoplay playsinline></video>
    
    <canvas id="canvas"></canvas>
    
    <button id="capture-btn">التقاط وإرسال الصورة تلقائياً</button>
    
    <div id="status">جاري الاتصال بالكاميرا...</div>
</div>

<script>
    // ⚠️ استبدل النصوص بالقيم الحقيقية المستخرجة من شاشتك السابقة في سوبابيس
    const SUPABASE_URL = "ضع_هنا_رابط_المشروع_PROJECT_URL";
    const SUPABASE_ANON_KEY = "ضع_هنا_المفتاح_الذي_يبدأ_بـ_sb_publishable";

    const video = document.getElementById('webcam');
    const canvas = document.getElementById('canvas');
    const captureButton = document.getElementById('capture-btn');
    const statusText = document.getElementById('status');

    // 1. تشغيل الكاميرا الأمامية للطالب فور دخول الرابط
    navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" }, audio: false })
        .then(stream => { 
            video.srcObject = stream; 
            statusText.innerText = "الكاميرا جاهزة للالتقاط."; 
            statusText.style.color = "#28a745";
        })
        .catch(err => { 
            console.error("خطأ في تشغيل الكاميرا: ", err);
            statusText.innerText = "فشل تشغيل الكاميرا. يرجى إعطاء صلاحية الكاميرا للموقع."; 
            statusText.style.color = "#dc3545"; 
        });

    // 2. معالجة الضغط على زر التقاط وإرسال الصورة
    captureButton.addEventListener('click', () => {
        const context = canvas.getContext('2d');
        
        // مطابقة أبعاد الكانفاس بدقة مع أبعاد بث الفيديو المباشر
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        
        // رسم الإطار الحالي للفيديو داخل الكانفاس المخفي لإنشاء الصورة
        context.drawImage(video, 0, 0, canvas.width, canvas.height);
        
        // تحويل لوحة الرسم (Canvas) إلى ملف صورة مضغوط بصيغة JPEG
        canvas.toBlob((blob) => {
            if (blob) {
                statusText.innerText = "جاري رفع الصورة سحابياً إلى خادم المدرسة...";
                statusText.style.color = "#007bff";
                uploadImageToSupabase(blob);
            }
        }, 'image/jpeg', 0.9);
    });

    // 3. رفع ملف الصورة إلى مستودع التخزين السحابي (Bucket) في حسابك
    function uploadImageToSupabase(imageBlob) {
        // توليد اسم فريد لكل صورة يعتمد على وقت التقاطها بالملي ثانية لعدم حدوث تداخل بين أسماء صور الطلاب
        const fileName = 'student_' + Date.now() + '.jpg';
        
        // رابط مسار المجلد "photos" الذي قمنا بإنشائه سوياً
        const uploadUrl = `${SUPABASE_URL}/storage/v1/object/photos/${fileName}`;

        fetch(uploadUrl, {
            method: 'POST',
            body: imageBlob,
            headers: {
                'Authorization': `Bearer ${SUPABASE_ANON_KEY}`,
                'apikey': SUPABASE_ANON_KEY,
                'Content-Type': 'image/jpeg'
            }
        })
        .then(response => {
            if (response.ok) {
                statusText.innerText = "تم إرسال وحفظ صورتك بنجاح! شكراً لك.";
                statusText.style.color = "#28a745";
                
                // إيقاف عمل الكاميرا بعد نجاح الرفع للحفاظ على خصوصية الطالب والبطارية
                const stream = video.srcObject;
                if(stream) { 
                    stream.getTracks().forEach(track => track.stop()); 
                }
            } else {
                throw new Error('فشل الرفع السحابي');
            }
        })
        .catch(error => {
            console.error("خطأ أثناء الرفع: ", error);
            statusText.innerText = "حدث خطأ أثناء إرسال الصورة للمدرسة. أعد المحاولة مجدداً.";
            statusText.style.color = "#dc3545";
        });
    }
</script>

</body>
</html>
