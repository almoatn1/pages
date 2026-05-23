# pages
بسم الله الرحمن الرحيم
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>مكتبة الأكواد البرمجية</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:#0f172a;
    color:#f1f5f9;
    font-family:Tahoma,sans-serif;
    padding:30px;
    line-height:1.8;
}

.container{
    max-width:1200px;
    margin:auto;
}

.page-title{
    text-align:center;
    font-size:38px;
    margin-bottom:40px;
    color:#38bdf8;
}

.code-box{
    background:#111827;
    border:1px solid #1e293b;
    border-radius:14px;
    margin-bottom:35px;
    overflow:hidden;
    box-shadow:0 0 15px rgba(0,0,0,.25);
}

.code-header{
    background:#1e293b;
    padding:15px 20px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
}

.code-title{
    font-size:20px;
    font-weight:bold;
    color:#f8fafc;
}

.copy-btn{
    background:#38bdf8;
    color:#fff;
    border:none;
    padding:10px 18px;
    border-radius:8px;
    cursor:pointer;
    font-size:14px;
    transition:.3s;
}

.copy-btn:hover{
    background:#0ea5e9;
}

.code-content{
    position:relative;
}

pre{
    margin:0;
    padding:25px;
    overflow:auto;
    max-height:500px;
    direction:ltr;
    text-align:left;
    font-size:14px;
    line-height:1.7;
    background:#020617;
}

code{
    color:#e2e8f0;
    white-space:pre;
}

/* Scrollbar */
pre::-webkit-scrollbar{
    width:10px;
    height:10px;
}

pre::-webkit-scrollbar-track{
    background:#0f172a;
}

pre::-webkit-scrollbar-thumb{
    background:#334155;
    border-radius:10px;
}

.category{
    margin-bottom:50px;
}

.category-title{
    font-size:28px;
    margin-bottom:25px;
    color:#facc15;
    border-right:5px solid #facc15;
    padding-right:15px;
}

.footer{
    text-align:center;
    margin-top:60px;
    color:#94a3b8;
    font-size:14px;
}
</style>
</head>

<body>

<div class="container">

<h1 class="page-title">مكتبة الأكواد البرمجية</h1>

<!-- قسم HTML -->
<div class="category">

<h2 class="category-title">أكواد HTML</h2>

<div class="code-box">

<div class="code-header">
<div class="code-title">كود زر احترافي</div>
<button class="copy-btn" onclick="copyCode('code1')">
نسخ الكود
</button>
</div>

<div class="code-content">
<pre><code id="code1">

&lt;button class="btn"&gt;
Click Here
&lt;/button&gt;

</code></pre>
</div>

</div>

</div>

<!-- قسم CSS -->
<div class="category">

<h2 class="category-title">أكواد CSS</h2>

<div class="code-box">

<div class="code-header">
<div class="code-title">ستايل زر متحرك</div>
<button class="copy-btn" onclick="copyCode('code2')">
نسخ الكود
</button>
</div>

<div class="code-content">
<pre><code id="code2">

.btn{
    background:#0ea5e9;
    color:#fff;
    padding:12px 25px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    transition:.3s;
}

.btn:hover{
    background:#0284c7;
}

</code></pre>
</div>

</div>

</div>

<!-- قسم JavaScript -->
<div class="category">

<h2 class="category-title">أكواد JavaScript</h2>

<div class="code-box">

<div class="code-header">
<div class="code-title">رسالة ترحيب</div>
<button class="copy-btn" onclick="copyCode('code3')">
نسخ الكود
</button>
</div>

<div class="code-content">
<pre><code id="code3">

function welcome(){
    alert("مرحبا بك");
}

welcome();

</code></pre>
</div>

</div>

</div>

<div class="footer">
جميع الأكواد محفوظة داخل صفحة واحدة ومتوافقة مع الهواتف
</div>

</div>

<script>
function copyCode(id){

    const code = document.getElementById(id).innerText;

    navigator.clipboard.writeText(code);

    event.target.innerText = "تم النسخ";

    setTimeout(() => {
        event.target.innerText = "نسخ الكود";
    },2000);
}
</script>

</body>
</html>
