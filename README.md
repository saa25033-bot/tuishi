<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>幻の伝統茶「石鎚黒茶」- 愛媛県西条市の至宝</title>
    <style>
        :root {
            --primary-color: #2c4c38; /* 深みのある黒茶・緑茶の緑 */
            --accent-color: #a67c52;  /* 焙煎や伝統を感じる茶色 */
            --bg-color: #faf8f5;      /* 落ち着いた和の生成り色 */
            --text-color: #2b2b2b;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        body {
            font-family: 'Hiragino Mincho ProN', 'Georgia', serif;
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.8;
        }

        header {
            /* ヘッダー背景画像（kurocha.jpg） */
            background: linear-gradient(rgba(44, 76, 56, 0.7), rgba(44, 76, 56, 0.9)), url('kurocha.jpg') center/cover;
            color: white;
            text-align: center;
            padding: 10rem 1rem; /* 高さを少し調整 */
        }

        .header-content h1 {
            font-size: 3.5rem; /* サイズアップ */
            margin: 0;
            font-weight: 700;
            letter-spacing: 0.2em;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.4);
        }

        .header-content p {
            font-size: 1.3rem; /* サイズアップ */
            margin: 1.5rem 0 0 0;
            letter-spacing: 0.1em;
            font-family: sans-serif;
            font-weight: 300;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 5rem 1.5rem;
        }

        section {
            margin-bottom: 6rem;
        }

        h2 {
            font-size: 2.2rem; /* サイズアップ */
            color: var(--primary-color);
            border-bottom: 2px solid var(--accent-color);
            padding-bottom: 0.5rem;
            margin-bottom: 3rem;
            letter-spacing: 0.1em;
        }

        .intro-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            align-items: center;
        }

        .intro-text {
            font-size: 1.1rem;
            text-align: justify;
        }

        .section-img {
            width: 100%;
            height: auto;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature-card {
            background: white;
            padding: 2rem;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.03);
            border-top: 4px solid var(--primary-color);
        }

        .feature-card h3 {
            color: var(--primary-color);
            margin-top: 0;
            font-size: 1.3rem;
        }

        .recipe-steps {
            background-color: #f0ede6;
            padding: 2.5rem;
            border-radius: 4px;
        }

        .recipe-steps ol {
            padding-left: 1.5rem;
            margin: 0;
        }

        .recipe-steps li {
            margin-bottom: 1rem;
            font-size: 1.05rem;
        }

        .other-products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .product-card-content {
            padding: 1.5rem;
            flex-grow: 1;
        }

        .product-card-content h3 {
            font-size: 1.4rem;
            color: var(--primary-color);
            margin-top: 0;
            margin-bottom: 0.5rem;
        }

        .product-card-content p {
            font-size: 0.95rem;
            line-height: 1.6;
            color: #4a5568;
            margin: 0;
        }

        .info-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 2rem;
            background: white;
        }

        .info-table th, .info-table td {
            padding: 1rem 1.5rem;
            text-align: left;
            border-bottom: 1px solid #e0e0e0;
        }

        .info-table th {
            background-color: var(--primary-color);
            color: white;
            width: 30%;
            font-weight: normal;
        }

        footer {
            background-color: var(--primary-color);
            color: #d0d7d2;
            text-align: center;
            padding: 3rem 1rem;
            font-size: 0.9rem;
            font-family: sans-serif;
        }

        footer p {
            margin: 0;
        }

        @media (max-width: 768px) {
            .header-content h1 { font-size: 2.5rem; }
            .header-content p { font-size: 1.1rem; }
            .intro-container { grid-template-columns: 1fr; }
            h2 { font-size: 1.8rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="header-content">
            <h1>石鎚黒茶</h1>
            <p>― 四国・西条の地が守り抜いた、日本を代表する幻の後発酵茶 ―</p>
        </div>
    </header>

    <div class="container">
        <section id="about">
            <h2>石鎚黒茶とは</h2>
            <div class="intro-container">
                <p class="intro-text">
                    愛媛県西条市の石鎚山麓で古くから作られてきた「石鎚黒茶（いしづちくろちゃ）」は、日本にわずか4つしか現存しない極めて希少な**「後発酵茶（くろちゃ）」**の一つです。二段階の発酵プロセス（糸状菌による好気性発酵と、乳酸菌による嫌気性発酵）という独特な伝統製法によって作られており、一度は生産者が途絶えかけたことから「幻のお茶」とも呼ばれています。
                </p>
                <!-- 石鎚黒茶の画像（kurocha.jpg） -->
                <img src="kurocha.jpg" alt="石鎚黒茶のセット" class="section-img">
            </div>
        </section>

        <section id="features">
            <h2>3つの大きな特徴</h2>
            <div class="features">
                <div class="feature-card">
                    <h3>独特の黄金色と味わい</h3>
                    <p>一般的な黒茶と異なり、お湯を注ぐと美しい黄金色（こがねいろ）をしています。独特の爽やかな酸味と、ほのかな甘みが調和した奥深い味わいです。</p>
                </div>
                <div class="feature-card">
                    <h3>乳酸菌による健康の恵み</h3>
                    <p>伝統的な二段階発酵によって乳酸菌が豊富に含まれており、お腹に優しく健康や美容維持に嬉しいお茶として注目されています。</p>
                </div>
                <div class="feature-card">
                    <h3>匠の技による手作り</h3>
                    <p>茶葉の刈り取りから、蒸し、手もみ、発酵、そして天日干しに至るまで、西条の自然のなかで職人たちが手間暇をかけて手作業で仕上げています。</p>
                </div>
            </div>
        </section>

        <section id="other-products">
            <h2>西条市のその他自慢の特産品</h2>
            <p style="margin-bottom: 2rem;">石鎚黒茶のほかにも、西条市には魅力的な特産品が豊富です。</p>
            <div class="other-products">
                <!-- 絹皮なす（kinukawa.jpg） -->
                <div class="product-card">
                    <img src="kinukawa.jpg" alt="西条市産 特産絹皮ナス">
                    <div class="product-card-content">
                        <h3>絹皮なす</h3>
                        <p>「絹かわなす」は、その名の通り絹のような薄い皮と、柔らかく甘みのある果肉が特徴です。アクが少なく、生のままサラダや浅漬けにしても美味しくいただけます。西条市の豊かな水が育んだ逸品です。</p>
                    </div>
                </div>
                <!-- 愛宕柿（kaki.jpg） -->
                <div class="product-card">
                    <img src="kaki.jpg" alt="干し柿が並ぶ日本の秋の風景">
                    <div class="product-card-content">
                        <h3>愛宕柿</h3>
                        <p>「愛宕柿」は、西条市が日本一の生産量を誇る、渋柿の王様です。非常に大きく、釣鐘のような形が特徴です。渋抜きをすることで驚くほど甘くなり、生食はもちろん、干し柿にするとその甘みと旨みが凝縮されます。</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="details">
            <h2>石鎚黒茶 基本情報</h2>
            <table class="info-table">
                <tr>
                    <th>名称</th>
                    <td>石鎚黒茶（いしづちくろちゃ）</td>
                </tr>
                <tr>
                    <th>生産地</th>
                    <td>愛媛県西条市（石鎚山麓エリア）</td>
                </tr>
                <tr>
                    <th>分類</th>
                    <td>後発酵茶（微生物による二段階発酵茶）</td>
                </tr>
                <tr>
                    <th>おすすめのペアリング</th>
                    <td>西条名物の和菓子、さっぱりとしたお食事など</td>
                </tr>
            </table>
        </section>
    </div>

    <footer>
        <p>&copy; 2026 西条市特産品紹介プロジェクト - 幻の銘茶を世界へ</p>
    </footer>

</body>
</html>
