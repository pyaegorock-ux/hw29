# hw29
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>HW23 - 圖片效果實作</title>
    <style>
        body { font-family: sans-serif; text-align: center; background: #f6f6f6; padding: 40px; }
        .gallery { display: flex; justify-content: space-around; align-items: center; margin-top: 30px; }
        
        /* 基礎樣式：比照截圖中的白底黑框感覺 */
        img { border: 1px solid #ddd; background: white; padding: 5px; }

        /* 左邊：鐵塔 (圓角 18px，使用 cover 確保比例跟原圖一樣) */
        .left-tower {
            width: 300px;
            height: 300px;
            border-radius: 18px;
            object-fit: cover; 
        }

        /* 中間：地球 (50% 圓形) */
        .center-earth {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
        }

        /* 右邊：鐵塔 (寬度 33%，高度 300px，使用 fill 造成拉伸形變) */
        .right-tower {
            width: 33%;
            height: 300px;
            object-fit: fill; 
        }

        p { font-size: 13px; color: #666; margin-top: 10px; }
    </style>
</head>
<body>

    <h2>CSS Image Styling (HW23)</h2>

    <div class="gallery">
        <div>
            <img src="paris.jpg" class="left-tower">
            <p>Radius 18px (No Distortion)</p>
        </div>

        <div>
            <img src="earth.jpg" class="center-earth">
            <p>Circle (150x150)</p>
        </div>

        <div>
            <img src="paris.jpg" class="right-tower">
            <p>Width 33% / Height 300px (Distortion)</p>
        </div>
    </div>

</body>
</html>
