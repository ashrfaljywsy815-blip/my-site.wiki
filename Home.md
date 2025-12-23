Welcome to the my-site wiki!
<!DOCTYPE html>
<html lang="ar">

<head>
    <meta charset="UTF-8">
    <title>موقع عرض الساعات</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            direction: rtl;
            background-color: #f5f5f5;
            margin: 0;
            padding: 0;
            text-align: center;
        }

        header {
            background-color: #222;
            color: white;
            padding: 20px;
        }

        .container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 20px;
        }

        .watch {
            background: white;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            padding: 15px;
        }

        .watch img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 10px;
        }

        .watch h3 {
            margin: 10px 0 5px;
        }

        .watch p {
            color: #555;
        }

        footer {
            background: #222;
            color: white;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <header>
        <h1>⌚ معرض الساعات</h1>
        <p>أفضل الساعات العصرية</p>
    </header>

    <div class="container">

        <div class="watch">
            <img src="https://images.unsplash.com/photo-1518544801976-3e159e50e5bb" alt="ساعة 1">
            <h3>ساعة كلاسيك</h3>
            <p>تصميم أنيق ومميز</p>
        </div>

        <div class="watch">
            <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30" alt="ساعة 2">
            <h3>ساعة رياضية</h3>
            <p>مناسبة للرياضة</p>
        </div>

        <div class="watch">
            <img src="https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb" alt="ساعة 3">
            <h3>ساعة فاخرة</h3>
            <p>جودة عالية وتصميم فاخر</p>
        </div>

        <div class="watch">
            <img src="f62a3604-d9ce-45fa-bb3b-cbc6b1ba6e1b.png" alt="ساعة 4">
            <h3>ساعة ذكية</h3>
            <p>السعر 6دينار اردني</p>
            <p>تكنولوجيا متقدمة في معصمك</p>
        </div>

        <footer>
            <p>© 2025 موقع
        </footer>

</body>

</html>