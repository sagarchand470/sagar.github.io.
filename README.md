
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sagar Electronic | 電気工事・修理サービス</title>
<meta name="description" content="電球交換、LED照明、コンセント修理、エアコン取り付け。電気の困りごとはSagar Electronicにおまかせ！">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --navy: #0b1f4b;
  --blue: #15366f;
  --yellow: #ffd400;
  --light: #f5f7fc;
  --text: #26334b;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  font-family: 'Noto Sans JP', sans-serif;
  color: var(--text);
  background: white;
}

a { text-decoration: none; color: inherit; }

.container {
  max-width: 1150px;
  margin: auto;
  padding: 0 25px;
}

header {
  background: rgba(11,31,75,.97);
  color: white;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 3px 15px #07152e30;
}

.nav {
  min-height: 76px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.logo {
  font-size: 27px;
  font-weight: 900;
  letter-spacing: 1px;
}

.logo span { color: var(--yellow); }

.nav-links {
  display: flex;
  gap: 25px;
  align-items: center;
  font-size: 14px;
}

.nav-links a:hover { color: var(--yellow); }

.phone {
  background: var(--yellow);
  color: var(--navy);
  padding: 12px 20px;
  border-radius: 50px;
  font-weight: 800;
}

.hero {
  background:
    radial-gradient(circle at 85% 25%, #254b8b 0, transparent 35%),
    linear-gradient(120deg, #091a40, #15366f);
  color: white;
  overflow: hidden;
  position: relative;
}

.hero-content {
  min-height: 540px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
  padding-top: 65px;
  padding-bottom: 65px;
}

.hero-text { flex: 1.2; }

.tag {
  display: inline-block;
  background: var(--yellow);
  color: var(--navy);
  padding: 9px 17px;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 800;
  margin-bottom: 25px;
}

.hero h1 {
  font-size: clamp(36px, 5vw, 59px);
  line-height: 1.4;
  font-weight: 900;
  margin-bottom: 20px;
}

.hero h1 span { color: var(--yellow); }

.hero p {
  color: #d8e3fa;
  font-size: 17px;
  line-height: 2;
  margin-bottom: 30px;
}

.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
}

.btn {
  padding: 15px 27px;
  border-radius: 9px;
  font-weight: 800;
  display: inline-block;
  transition: .25s;
}

.btn:hover {
  transform: translateY(-4px);
  filter: brightness(1.08);
}

.btn-yellow {
  background: var(--yellow);
  color: var(--navy);
}

.btn-outline {
  border: 2px solid white;
  color: white;
}

.hero-visual {
  flex: .8;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 350px;
}

.visual-circle {
  width: min(340px, 85vw);
  aspect-ratio: 1;
  border-radius: 50%;
  background: linear-gradient(145deg, #244c8e, #0b1f4b);
  border: 2px solid #ffffff35;
  box-shadow: 0 0 70px #ffd40025, inset 0 0 50px #ffffff12;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.bulb {
  font-size: 145px;
  filter: drop-shadow(0 0 25px #ffd400);
  animation: glow 2s infinite alternate;
}

@keyframes glow {
  from { filter: drop-shadow(0 0 12px #ffd400); }
  to { filter: drop-shadow(0 0 38px #ffd400); }
}

.float-icon {
  position: absolute;
  background: white;
  color: var(--navy);
  width: 65px;
  height: 65px;
  display: grid;
  place-items: center;
  font-size: 30px;
  border-radius: 18px;
  box-shadow: 0 10px 30px #0004;
}

.icon-one { top: 5%; right: 2%; }
.icon-two { bottom: 5%; left: 0; }

.section {
  padding: 85px 0;
}

.section-title {
  text-align: center;
  margin-bottom: 45px;
}

.section-title small {
  color: #b38d00;
  font-weight: 900;
  letter-spacing: 3px;
}

.section-title h2 {
  color: var(--navy);
  font-size: 34px;
  font-weight: 900;
  margin: 10px 0;
}

.section-title p {
  color: #6c7588;
  font-size: 15px;
}

.services { background: var(--light); }

.service-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.service-card {
  background: white;
  border-radius: 18px;
  padding: 32px 27px;
  border: 1px solid #e6eaf2;
  box-shadow: 0 8px 25px #142c5710;
  transition: .3s;
}

.service-card:hover {
  transform: translateY(-9px);
  box-shadow: 0 18px 35px #142c5720;
  border-color: var(--yellow);
}

.service-icon {
  width: 70px;
  height: 70px;
  border-radius: 18px;
  display: grid;
  place-items: center;
  background: #fff5bf;
  font-size: 35px;
  margin-bottom: 23px;
}

.service-card h3 {
  font-size: 19px;
  color: var(--navy);
  margin-bottom: 12px;
}

.service-card p {
  color: #697386;
  line-height: 1.9;
  font-size: 14px;
}

.more {
  display: inline-block;
  color: #a17d00;
  font-size: 13px;
  font-weight: 800;
  margin-top: 20px;
}

.price-box {
  max-width: 850px;
  margin: auto;
  border-radius: 18px;
  overflow: hidden;
  border: 1px solid #e5e8ef;
  box-shadow: 0 12px 35px #142c5710;
}

.price-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 23px 30px;
  border-bottom: 1px solid #edf0f5;
}

.price-row:last-child { border: none; }

.price-row:nth-child(odd) { background: #fffbea; }

.price-row span { font-weight: 600; }

.price-row strong {
  color: #b34e00;
  font-size: 21px;
  white-space: nowrap;
}

.price-note {
  text-align: center;
  color: #8b93a2;
  font-size: 12px;
  margin-top: 20px;
}

.process { background: var(--light); }

.steps {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.step {
  background: white;
  text-align: center;
  padding: 32px 20px;
  border-radius: 18px;
  box-shadow: 0 7px 25px #142c570d;
}

.step-number {
  width: 55px;
  height: 55px;
  background: var(--yellow);
  color: var(--navy);
  border-radius: 50%;
  display: grid;
  place-items: center;
  margin: 0 auto 17px;
  font-size: 22px;
  font-weight: 900;
}

.step h3 {
  color: var(--navy);
  font-size: 19px;
  margin-bottom: 10px;
}

.step p {
  color: #788194;
  font-size: 14px;
}

.contact {
  background: linear-gradient(120deg, #091a40, #15366f);
  color: white;
  text-align: center;
  padding: 85px 20px;
}

.contact h2 {
  color: var(--yellow);
  font-size: 34px;
  margin-bottom: 15px;
}

.contact p {
  color: #d5e0f5;
  margin-bottom: 25px;
  line-height: 1.8;
}

.contact-number {
  font-size: clamp(29px, 5vw, 46px);
  font-weight: 900;
  color: white;
  display: block;
  margin: 15px 0 25px;
}

.contact-details {
  line-height: 2.2;
  color: #d8e3fa;
  margin-top: 30px;
}

footer {
  background: #07152e;
  color: #9caac6;
  text-align: center;
  padding: 24px;
  font-size: 13px;
}

.floating-call {
  position: fixed;
  right: 22px;
  bottom: 22px;
  z-index: 99;
  background: var(--yellow);
  color: var(--navy);
  padding: 16px 22px;
  border-radius: 50px;
  font-weight: 900;
  box-shadow: 0 7px 25px #0003;
  transition: .25s;
}

.floating-call:hover { transform: scale(1.06); }

@media(max-width:800px) {
  .nav-links { display: none; }
  .hero-content {
    flex-direction: column;
    text-align: center;
  }
  .hero-buttons { justify-content: center; }
  .hero-visual { width: 100%; min-height: 280px; }
  .visual-circle { width: 260px; }
  .bulb { font-size: 110px; }
  .service-grid { grid-template-columns: repeat(2, 1fr); }
  .steps { grid-template-columns: 1fr; }
}

@media(max-width:520px) {
  .logo { font-size: 21px; }
  .phone { font-size: 12px; padding: 11px 13px; }
  .service-grid { grid-template-columns: 1fr; }
  .section { padding: 65px 0; }
  .section-title h2 { font-size: 27px; }
  .price-row { padding: 20px 15px; }
  .price-row span { font-size: 13px; }
  .price-row strong { font-size: 17px; }
  .floating-call { right: 12px; bottom: 12px; }
}
</style>
</head>

<body>

<header>
  <div class="container nav">
    <a href="#" class="logo">SAGAR<span>.ELECTRONIC</span></a>

    <nav class="nav-links">
      <a href="#services">サービス</a>
      <a href="#prices">料金</a>
      <a href="#process">ご利用の流れ</a>
      <a href="#contact">お問い合わせ</a>
    </nav>

    <a class="phone" href="tel:07090769440">☎ 070-9076-9440</a>
  </div>
</header>

<main>

<section class="hero">
  <div class="container hero-content">

    <div class="hero-text">
      <div class="tag">⚡ 新規のお客様限定キャンペーン実施中</div>

      <h1>
        電気の困りごと、<br>
        <span>Sagar</span>におまかせ！
      </h1>

      <p>
        電球の交換からエアコンの取り付けまで。<br>
        あなたの暮らしの電気トラブルをサポートします。
      </p>

      <div class="hero-buttons">
        <a href="tel:07090769440" class="btn btn-yellow">
          ☎ 今すぐ電話する
        </a>
        <a href="mailto:sagarelectronic@gmail.com" class="btn btn-outline">
          ✉ メールで相談
        </a>
      </div>
    </div>

    <div class="hero-visual">
      <div class="visual-circle">
        <div class="bulb">💡</div>
        <div class="float-icon icon-one">⚡</div>
        <div class="float-icon icon-two">🔌</div>
      </div>
    </div>

  </div>
</section>

<section class="section services" id="services">
  <div class="container">

    <div class="section-title">
      <small>OUR SERVICES</small>
      <h2>商品 / サービス</h2>
      <p>電気のことなら、なんでもご相談ください。</p>
    </div>

    <div class="service-grid">

      <div class="service-card">
        <div class="service-icon">💡</div>
        <h3>LED照明・電球の交換</h3>
        <p>古くなった電球を新しいLED照明へ。明るく快適な空間づくりをサポートします。</p>
        <a href="#contact" class="more">お問い合わせ →</a>
      </div>

      <div class="service-card">
        <div class="service-icon">🔌</div>
        <h3>コンセント・スイッチ修理</h3>
        <p>コンセントの不具合やスイッチの交換・増設など、お気軽にご相談ください。</p>
        <a href="#contact" class="more">お問い合わせ →</a>
      </div>

      <div class="service-card">
        <div class="service-icon">❄️</div>
        <h3>エアコン・家電の取り付け</h3>
        <p>エアコンや家電の設置について、ご希望に合わせてご相談を承ります。</p>
        <a href="#contact" class="more">お問い合わせ →</a>
      </div>

    </div>
  </div>
</section>

<section class="section" id="prices">
  <div class="container">

    <div class="section-title">
      <small>PRICE LIST</small>
      <h2>料金のご案内</h2>
      <p>安心してご利用いただける料金設定を目指しています。</p>
    </div>

    <div class="price-box">

      <div class="price-row">
        <span>💡 電球・LED交換</span>
        <strong>500円〜</strong>
      </div>

      <div class="price-row">
        <span>🔌 コンセント増設</span>
        <strong>5,000円〜</strong>
      </div>

      <div class="price-row">
        <span>❄️ エアコン取り付け</span>
        <strong>12,000円〜</strong>
      </div>

      <div class="price-row">
        <span>📋 出張お見積もり</span>
        <strong>無料</strong>
      </div>

    </div>

    <p class="price-note">
      ※表示価格は目安です。部品代・出張費・作業内容などにより変動する場合があります。事前にお見積もりいたします。
    </p>

  </div>
</section>

<section class="section process" id="process">
  <div class="container">

    <div class="section-title">
      <small>HOW IT WORKS</small>
      <h2>ご利用の流れ</h2>
      <p>お問い合わせから作業完了まで、簡単3ステップ。</p>
    </div>

    <div class="steps">

      <div class="step">
        <div class="step-number">01</div>
        <h3>お電話・メール</h3>
        <p>まずはお気軽にお問い合わせください。</p>
      </div>

      <div class="step">
        <div class="step-number">02</div>
        <h3>訪問・お見積もり</h3>
        <p>作業内容と料金をご説明いたします。</p>
      </div>

      <div class="step">
        <div class="step-number">03</div>
        <h3>作業・お支払い</h3>
        <p>お見積もりにご納得いただいてから作業します。</p>
      </div>

    </div>
  </div>
</section>

<section class="contact" id="contact">
  <div class="container">

    <h2>電気のお困りごとはありませんか？</h2>

    <p>
      まずはお気軽にご相談ください。<br>
      Sagar Electronicがお手伝いします！
    </p>

    <a href="tel:07090769440" class="contact-number">
      ☎ 070-9076-9440
    </a>

    <a href="mailto:sagarelectronic@gmail.com" class="btn btn-yellow">
      ✉ メールでお問い合わせ
    </a>

    <div class="contact-details">
      ✉ sagarelectronic@gmail.com<br>
      📱 Instagram: @thakuri.void<br>
      📍 〒230-0015 神奈川県
    </div>

  </div>
</section>

</main>

<footer>
  <div class="logo">SAGAR<span style="color:#ffd400">.ELECTRONIC</span></div>
  <p style="margin-top:12px;">© 2026 Sagar Electronic. All Rights Reserved.</p>
</footer>

<a href="tel:07090769440" class="floating-call">
  ☎ 電話する
</a>

</body>
</html>
