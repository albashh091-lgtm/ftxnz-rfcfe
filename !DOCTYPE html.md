<!DOCTYPE html>  
<html lang=**"**ar**"** dir=**"**rtl**"**>  
<head>  
    <meta charset=**"**UTF-8**"**>  
    <meta name=**"**viewport**"** content=**"**width=device-width, initial-scale=1.0**"**>  
    <title>**كيك** **بركات** **الزهراء** | **القائمة** **الشاملة**</title>  
    <link href=**"**https**:**//fonts.googleapis.com/css2?family=Cairo**:**wght@400;700;900&display=swap**"** rel=**"**stylesheet**"**>  
    <style>  
        **:**root { --gold**:** #d4af37; --dark**:** #2d1b15; --cream**:** #fffaf5; --wa**:** #25D366; }  
        body { font-family**:** **'**Cairo**'**, sans-serif; background-color**:** var**(**--cream**)**; margin**:** 0; padding**:** 0; color**:** var**(**--dark**)**; }  
        header {   
            background**:** linear-gradient**(**rgba**(**0,0,0,0.6**)**, rgba**(**0,0,0,0.6**))**, url**('**https**:**//images.unsplash.com/photo-1578985545062-69928b1d9587?q=80&w=1500&auto=format&fit=crop**')**;   
            background-size**:** cover; background-position**:** center; color**:** var**(**--gold**)**;   
            padding**:** 50px 20px; text-align**:** center; border-bottom**:** 5px solid var**(**--gold**)**;   
        }  
        .container { max-width**:** 1100px; margin**:** auto; padding**:** 20px; }  
        .welcome-box { text-align**:** center; background**:** white; padding**:** 25px; border-radius**:** 20px; box-shadow**:** 0 5px 20px rgba**(**0,0,0,0.05**)**; margin-top**:** -40px; border**:** 1px solid var**(**--gold**)**; }  
        .grid { display**:** grid; grid-template-columns**:** repeat**(**auto-fit, minmax**(**240px, 1fr**))**; gap**:** 15px; margin-top**:** 30px; }  
        .card { background**:** white; border-radius**:** 15px; overflow**:** hidden; box-shadow**:** 0 5px 15px rgba**(**0,0,0,0.05**)**; border**:** 1px solid #eee; text-align**:** center; padding-bottom**:** 10px; }  
        .card img { width**:** 100%; height**:** 160px; object-fit**:** cover; }  
        .card h3 { font-size**:** 1rem; margin**:** 10px 0 5px; }  
        .price-tag { color**:** #c0392b; font-weight**:** 700; font-size**:** 1rem; }  
        .qty-control { display**:** flex; align-items**:** center; justify-content**:** center; gap**:** 10px; background**:** #fdf2e9; padding**:** 5px; border-radius**:** 50px; margin**:** 10px 15px; }  
        .qty-btn { background**:** var**(**--dark**)**; border**:** none; color**:** white; width**:** 25px; height**:** 25px; border-radius**:** 50%; cursor**:** pointer; }  
        .item-total { background**:** var**(**--gold**)**; color**:** white; padding**:** 2px 8px; border-radius**:** 5px; font-size**:** 0.8rem; font-weight**:** bold; }  
        .grand-total-bar { position**:** sticky; bottom**:** 10px; background**:** white; padding**:** 15px; border-radius**:** 15px; box-shadow**:** 0 -5px 20px rgba**(**0,0,0,0.1**)**; z-index**:** 1000; text-align**:** center; border**:** 2px solid var**(**--gold**)**; margin-top**:** 20px; }  
        .btn-whatsapp { display**:** inline-block; background**:** var**(**--wa**)**; color**:** white; text-decoration**:** none; padding**:** 12px 30px; border-radius**:** 50px; font-size**:** 1.1rem; font-weight**:** bold; margin-top**:** 10px; }  
        footer { text-align**:** center; padding**:** 30px; background**:** #1a1a1a; color**:** white; margin-top**:** 30px; }  
    </style>  
</head>  
<body>  
  
<header>  
    <h1>🎂 **كيك** **بركات** **الزهراء**</h1>  
    <p>**تشكيلة** **واسعة** **من** **الكيك** **الفاخر** **لكافة** **المناسبات** **بالحلة**</p>  
</header>  
  
<div class=**"**container**"**>  
    <div class=**"**welcome-box**"**>  
        <h3>**قائمة** **الأصناف** **الكاملة** ✨</h3>  
        <p>**اختاري** **ما** **يشتهيه** **قلبكِ** **وسنحسب** **لكِ** **الإجمالي**</p>  
    </div>  
  
    <div class=**"**grid**"**>  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1535231144453-677110191834?auto=format&w=400**"**>  
            <h3>**كيك** **عائلي**</h3>  
            <span class=**"**price-tag**"**>25,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**family**'**, -1**)"**>-</button>  
                <span id=**"**qty-family**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**family**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-family**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&w=400**"**>  
            <h3>**كيك** **حجم** **كبير**</h3>  
            <span class=**"**price-tag**"**>18,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**large**'**, -1**)"**>-</button>  
                <span id=**"**qty-large**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**large**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-large**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1464349095431-e9a21285b5f3?auto=format&w=400**"**>  
            <h3>**كيك** **حجم** **وسط**</h3>  
            <span class=**"**price-tag**"**>12,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**medium**'**, -1**)"**>-</button>  
                <span id=**"**qty-medium**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**medium**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-medium**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&w=400**"**>  
            <h3>**بر** **كيك** **(صحي)**</h3>  
            <span class=**"**price-tag**"**>10,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**bar**'**, -1**)"**>-</button>  
                <span id=**"**qty-bar**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**bar**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-bar**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&w=400**"**>  
            <h3>**كيك** **مقطع** **(لوينج)**</h3>  
            <span class=**"**price-tag**"**>15,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**sliced**'**, -1**)"**>-</button>  
                <span id=**"**qty-sliced**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**sliced**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-sliced**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1606890737304-57a1ca8a5b62?auto=format&w=400**"**>  
            <h3>**كيك** **نوتيلا** **فاخر**</h3>  
            <span class=**"**price-tag**"**>20,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**nutella**'**, -1**)"**>-</button>  
                <span id=**"**qty-nutella**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**nutella**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-nutella**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1530262198124-69970921a97d?auto=format&w=400**"**>  
            <h3>**كيك** **تخرج**</h3>  
            <span class=**"**price-tag**"**>30,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**grad**'**, -1**)"**>-</button>  
                <span id=**"**qty-grad**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**grad**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-grad**"**>0</span></div>  
        </div>  
  
        <div class=**"**card**"**>  
            <img src=**"**https**:**//images.unsplash.com/photo-1551893665-f843f600794e?auto=format&w=400**"**>  
            <h3>**ميني** **كيك** **(**12 **قطعة)**</h3>  
            <span class=**"**price-tag**"**>15,000 **د**.**ع**</span>  
            <div class=**"**qty-control**"**>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**mini**'**, -1**)"**>-</button>  
                <span id=**"**qty-mini**"**>0</span>  
                <button class=**"**qty-btn**"** onclick=**"**changeQty**('**mini**'**, 1**)"**>+</button>  
            </div>  
            <div class=**"**item-total**"**>**المجموع:** <span id=**"**total-mini**"**>0</span></div>  
        </div>  
    </div>  
  
    <div class=**"**grand-total-bar**"**>  
        **المجموع** **الكلي:** <span id=**"**grand-total**"**>0</span> **دينار** **عراقي** <br>  
        <a id=**"**wa-link**"** href=**"**https**:**//wa.me/9647858666046**"** class=**"**btn-whatsapp**"**>💬 **تثبيت** **الطلب** **عبر** **واتساب**</a>  
    </div>  
  
    <footer>**كيك** **بركات** **الزهراء** - **الحلة** | 07858666046</footer>  
</div>  
  
<script>  
    const prices = { family**:** 25000, large**:** 18000, medium**:** 12000, bar**:** 10000, sliced**:** 15000, nutella**:** 20000, grad**:** 30000, mini**:** 15000 };  
    let quantities = { family**:** 0, large**:** 0, medium**:** 0, bar**:** 0, sliced**:** 0, nutella**:** 0, grad**:** 0, mini**:** 0 };  
  
    function changeQty**(**item, change**)** {  
        quantities[item] = Math.max**(**0, quantities[item] + change**)**;  
        document.getElementById**(**`qty-${item}`**)**.innerText = quantities[item];  
        document.getElementById**(**`total-${item}`**)**.innerText = **(**quantities[item] * prices[item]**)**.toLocaleString**()**;  
        calculateGrandTotal**()**;  
    }  
  
    function calculateGrandTotal**()** {  
        let total = 0;  
        let details = **"مرحباً** **كيك** **بركات** **الزهراء،** **أريد** **طلب:**%0A**"**;  
        for **(**let key in quantities**)** {  
            if **(**quantities[key] > 0**)** {  
                total += quantities[key] * prices[key];  
                details += `- ${key}**:** ${quantities[key]}%0A`;  
            }  
        }  
        document.getElementById**('**grand-total**')**.innerText = total.toLocaleString**()**;  
        document.getElementById**('**wa-link**')**.href = `https**:**//wa.me/9647858666046?text=${details}%0A**الإجمالي:** ${total.toLocaleString**()**} **د**.**ع**`;  
    }  
</script>  
</body>  
</html>  
- [ ]   
