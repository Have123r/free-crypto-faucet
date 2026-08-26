# free-crypto-faucet<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة التعدين السريع المجانية</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #121212; color: #fff; text-align: center; padding: 50px; }
        .container { max-width: 500px; margin: 0 auto; background: #1e1e1e; padding: 30px; border-radius: 10px; border: 1px solid #333; }
        .btn { background-color: #00ff88; color: #000; padding: 12px 25px; border: none; border-radius: 5px; cursor: pointer; font-size: 18px; font-weight: bold; }
        .btn:hover { background-color: #00cc6e; }
        input { width: 90%; padding: 10px; margin: 15px 0; border-radius: 5px; border: 1px solid #444; background: #2a2a2a; color: #fff; text-align: center; }
        .ad-box { background: #222; margin: 20px 0; padding: 15px; border: 1px dashed #555; color: #aaa; min-height: 250px; display: flex; justify-content: center; align-items: center; }
    </style>
</head>
<body>

<div class="container">
    <h2>🚀 محاكي التعدين السحابي المجاني</h2>
    <p>قم بتشغيل المحاكي واجمع العملات مجاناً كل 15 دقيقة!</p>
    
    <!-- مساحة الإعلان الأول الخاص بك -->
    <div class="ad-box">
        <div id="frame" style="width: 300px; margin: auto; z-index: 99998; height: auto;">
            <iframe data-aa='2453356' src='//://a-ads.com' style='border:0; padding:0; width:300px; height:250px; overflow:hidden; background-color:transparent;'></iframe>
        </div>
    </div>

    <input type="text" id="wallet" placeholder="أدخل عنوان محفظة FaucetPay الخاصة بك">
    
    <br><br>
    <button class="btn" onclick="claimCoins()">⚡ تشغيل التعدين وسحب الأرباح</button>

    <!-- مساحة الإعلان الثاني المكرر لمضاعفة أرباحك -->
    <div class="ad-box">
        <div id="frame2" style="width: 300px; margin: auto; z-index: 99998; height: auto;">
            <iframe data-aa='2453356' src='//://a-ads.com' style='border:0; padding:0; width:300px; height:250px; overflow:hidden; background-color:transparent;'></iframe>
        </div>
    </div>
</div>

<script>
function claimCoins() {
    let wallet = document.getElementById('wallet').value;
    if(!wallet) {
        alert('الرجاء إدخال عنوان المحفظة أولاً!');
        return;
    }
    alert('جاري التحقق من الإعلانات وتحويل العملة إلى محفظتك على FaucetPay...');
}
</script>

</body>
</html>
