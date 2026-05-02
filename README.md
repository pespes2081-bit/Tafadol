# Tafadol
تفاضل 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظرية الوجود ووحدانية الحل</title>
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.8;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            background-color: #fff;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        h1 {
            color: #2c3e50;
            text-align: center;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
            margin-bottom: 30px;
        }
        h2 {
            color: #2980b9;
            margin-top: 30px;
        }
        h3 {
            color: #16a085;
        }
        ul {
            padding-right: 20px;
        }
        li {
            margin-bottom: 10px;
        }
        .step-box {
            background-color: #f9f9f9;
            border-right: 4px solid #3498db;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
        }
        .note {
            background-color: #fff3cd;
            border-right: 4px solid #ffc107;
            padding: 15px;
            margin-top: 30px;
            border-radius: 5px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>ملخص وخطوات برهان نظرية الوجود ووحدانية الحل</h1>
    <p style="text-align: center;">(باستخدام طريقة بيكارد للتقريب المتتالي)</p>

    <h2>المعطيات الأساسية</h2>
    <ul>
        <li>المعادلة التفاضلية والشرط الابتدائي: \( \frac{dy}{dx} = F(x,y) \) و \( y(x_0) = y_0 \).</li>
        <li>الدالة \( F(x,y) \) متصلة ومقيدة في المنطقة \( D \) بحيث \( |F(x,y)| \le M \).</li>
        <li>تحقق الدالة "شرط ليبشتز" (Lipschitz Condition): \( |F(x,y_1) - F(x,y_2)| \le K|y_1 - y_2| \) حيث \( K \) ثابت.</li>
        <li>يتم تعريف مستطيل \( R \) داخل \( D \) بالعلاقات: \( |x - x_0| \le a \) و \( |y - y_0| \le b \).</li>
        <li>نفرض أن \( h = \min(a, b/M) \).</li>
        <li>تعتمد طريقة الإثبات على متتابعة التقريب المتتالي (Picard's iteration) المعرفة كالتالي:
            \[ y_n(x) = y_0 + \int_{x_0}^{x} F(s, y_{n-1}(s)) ds \]
        </li>
    </ul>

    <h2>خطوات البرهان</h2>

    <div class="step-box">
        <h3>الخطوة الأولى: إثبات أن المنحنى \( y = y_n(x) \) يقع داخل المستطيل \( R \)</h3>
        <ul>
            <li>يتم إثبات ذلك لتأكيد أن المتتابعة معرفة في المنطقة الصحيحة.</li>
            <li>باستخدام التكامل والقيمة المطلقة نجد أن:
                \[ |y_n(x) - y_0| \le \int_{x_0}^{x} |F(s, y_{n-1}(s))| ds \le M|x - x_0| \le Mh < b \]
            </li>
            <li>هذا يثبت أن الدالة \( y_n(x) \) معرفة ومتصلة ولا تخرج عن حدود المستطيل \( R \).</li>
        </ul>
    </div>

    <div class="step-box">
        <h3>الخطوة الثانية: إثبات متباينة التقارب باستخدام الاستقراء الرياضي</h3>
        <ul>
            <li>الهدف هو إثبات أن الفرق بين أي تقريبين متتاليين يحقق المتباينة:
                \[ |y_n - y_{n-1}| \le \frac{M K^{n-1}}{n!} |x - x_0|^n \]
            </li>
            <li>الخطوة الأساسية (عند \( n=1 \)): من الخطوة الأولى أثبتنا صحة \( |y_1 - y_0| \le M|x - x_0| \).</li>
            <li>خطوة الاستقراء: نفرض صحة العلاقة عند \( n-1 \) ونستخدم شرط ليبشتز للوصول للخطوة \( n \):
                \[ |y_n - y_{n-1}| \le \int_{x_0}^{x} K|y_{n-1} - y_{n-2}| ds \le K \frac{M K^{n-2}}{(n-1)!} \frac{|x - x_0|^n}{n} \]
            </li>
        </ul>
    </div>

    <div class="step-box">
        <h3>الخطوة الثالثة: إثبات التقارب بانتظام</h3>
        <ul>
            <li>بناءً على الخطوة الثانية، المتسلسلة اللانهائية الناتجة عن التقريبات هي متسلسلة متقاربة.</li>
            <li>بالتالي، متتابعة الدوال \( y_n(x) \) تتقارب بانتظام إلى نهاية معينة على الفترة المغلقة \( x_0 - h \le x \le x_0 + h \).</li>
        </ul>
    </div>

    <div class="step-box">
        <h3>الخطوة الرابعة: إثبات الوجود (النهاية تحقق المعادلة التفاضلية)</h3>
        <ul>
            <li>نفرض أن النهاية هي \( y(x) = \lim_{n \to \infty} y_n(x) \).</li>
            <li>بسبب التقارب المنتظم، يمكننا تمرير النهاية إلى داخل التكامل لنحصل على:
                \[ y(x) = y_0 + \int_{x_0}^{x} F(s, y(s)) ds \]
            </li>
            <li>باشتقاق الطرفين، نجد أن \( \frac{dy}{dx} = F(x,y) \)، مما يثبت أن \( y(x) \) هو حل فعلي للمعادلة ويحقق الشرط الابتدائي \( y(x_0) = y_0 \).</li>
        </ul>
    </div>

    <div class="step-box">
        <h3>الخطوة الخامسة: إثبات وحدانية الحل</h3>
        <ul>
            <li>نفرض وجود حل آخر للمسألة الابتدائية، وليكن \( w(x) \)، بحيث يكون \( |w(x) - y(x)| \le B \).</li>
            <li>باستخدام شرط ليبشتز والتكامل المتكرر بين الحلين \( w(x) \) و \( y(x) \)، نحصل على المتباينة:
                \[ |w(x) - y(x)| \le B \frac{(Kh)^n}{n!} \]
            </li>
            <li>بأخذ النهاية عندما \( n \to \infty \)، فإن المقدار المضروب في الثابت \( B \) يؤول إلى الصفر:
                \[ \lim_{n \to \infty} B \frac{(Kh)^n}{n!} = 0 \]
            </li>
            <li>هذا يعني أن الفرق \( |w(x) - y(x)| = 0 \)، مما يثبت أن \( w(x) = y(x) \)، وأن الحل وحيد لا غير.</li>
        </ul>
    </div>

    <div class="note">
        <strong>ملاحظة هامة:</strong><br>
        يمكن استبدال "شرط ليبشتز" في المعطيات بشرط أقوى، وهو أن تكون المشتقة الجزئية للدالة بالنسبة لـ \( y \) مقيدة في الفترة المعطاة: \( |\frac{\partial F}{\partial y}| \le K \). يُثبت ذلك باستخدام "نظرية القيمة المتوسطة"، حيث أن \( |F(x,y_1) - F(x,y_2)| = |\frac{\partial F}{\partial y}| |y_1 - y_2| \)، وهو ما يؤدي مباشرة إلى شرط ليبشتز.
    </div>

</div>

</body>
</html>
