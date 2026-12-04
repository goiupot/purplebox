[index.html](https://github.com/user-attachments/files/35871501/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PURPLEBOX — Официальный автодонат BoxPvP (1.21.4 — 1.21.11)</title>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #05020a;
            --card-bg: rgba(18, 10, 34, 0.78);
            --card-border: rgba(168, 85, 247, 0.45);
            --accent: #a855f7;
            --accent-pink: #ec4899;
            --text-main: #ffffff;
            --text-muted: #a19bb3;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Montserrat', sans-serif; }
        body {
            background-color: var(--bg-dark);
            background-image:
                linear-gradient(rgba(168, 85, 247, 0.05) 1px, transparent 1px),
                linear-gradient(90deg, rgba(168, 85, 247, 0.05) 1px, transparent 1px),
                radial-gradient(circle at 15% 10%, rgba(147, 51, 234, 0.35) 0%, transparent 45%),
                radial-gradient(circle at 85% 20%, rgba(236, 72, 153, 0.25) 0%, transparent 45%),
                radial-gradient(circle at 50% 90%, rgba(88, 28, 135, 0.35) 0%, transparent 55%);
            background-size: 45px 45px, 45px 45px, 100% 100%, 100% 100%, 100% 100%;
            color: var(--text-main);
            min-height: 100vh;
            padding-bottom: 100px;
            overflow-x: hidden;
            position: relative;
        }
        #particles-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; }
        .wrapper { position: relative; z-index: 1; }
        .live-bar { background: rgba(12, 6, 24, 0.92); border-bottom: 1px solid rgba(168, 85, 247, 0.3); backdrop-filter: blur(12px); padding: 10px 0; overflow: hidden; white-space: nowrap; }
        .live-track { display: inline-flex; gap: 22px; animation: marquee 32s linear infinite; }
        .live-track:hover { animation-play-state: paused; }
        @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
        .live-item { display: inline-flex; align-items: center; gap: 8px; background: rgba(168, 85, 247, 0.15); border: 1px solid rgba(168, 85, 247, 0.35); padding: 5px 15px; border-radius: 50px; font-size: 12px; font-weight: 600; }
        .live-item img { width: 18px; height: 18px; border-radius: 4px; }
        .live-rank { color: #f0abfc; font-weight: 800; }
        header { max-width: 1360px; margin: 0 auto; padding: 24px 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px; }
        .logo { font-size: 32px; font-weight: 900; letter-spacing: 1.5px; background: linear-gradient(90deg, #ffffff, #e879f9, #a855f7); -webkit-background-clip: text; -webkit-text-fill-color: transparent; filter: drop-shadow(0 0 22px rgba(168, 85, 247, 0.55)); }
        .header-actions { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
        .promo-pill { background: rgba(236, 72, 153, 0.16); border: 1px dashed #ec4899; padding: 10px 18px; border-radius: 50px; font-size: 12.5px; font-weight: 700; color: #fbcfe8; cursor: pointer; transition: 0.3s; box-shadow: 0 0 15px rgba(236, 72, 153, 0.2); }
        .promo-pill:hover { background: rgba(236, 72, 153, 0.32); transform: translateY(-2px); }
        .server-ip { background: rgba(24, 14, 44, 0.85); border: 1px solid rgba(168, 85, 247, 0.5); padding: 11px 22px; border-radius: 50px; font-weight: 800; font-size: 14px; cursor: pointer; transition: all 0.3s ease; display: flex; align-items: center; gap: 10px; box-shadow: 0 0 25px rgba(168, 85, 247, 0.3); backdrop-filter: blur(10px); }
        .server-ip:hover { border-color: #ec4899; box-shadow: 0 0 32px rgba(236, 72, 153, 0.6); transform: translateY(-2px); }
        .online-dot { width: 10px; height: 10px; background: #22c55e; border-radius: 50%; box-shadow: 0 0 12px #22c55e; animation: pulse 1.8s infinite; }
        @keyframes pulse { 0%, 100% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.45); opacity: 0.6; } }
        .hero { text-align: center; padding: 15px 20px 28px; max-width: 850px; margin: 0 auto; }
        .hero-tag { display: inline-block; padding: 7px 18px; border-radius: 50px; background: linear-gradient(90deg, rgba(168, 85, 247, 0.22), rgba(236, 72, 153, 0.22)); border: 1px solid rgba(232, 121, 249, 0.5); color: #f5d0fe; font-size: 12px; font-weight: 800; letter-spacing: 1px; margin-bottom: 14px; text-transform: uppercase; }
        .hero h1 { font-size: 48px; font-weight: 900; margin-bottom: 12px; line-height: 1.12; background: linear-gradient(180deg, #ffffff 25%, #d8b4fe 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; filter: drop-shadow(0 0 30px rgba(168, 85, 247, 0.5)); }
        .hero p { color: var(--text-muted); font-size: 15px; line-height: 1.6; }
        .controls-bar { max-width: 1360px; margin: 0 auto 36px; padding: 0 20px; display: flex; flex-direction: column; align-items: center; gap: 16px; }
        .tabs-container { display: flex; justify-content: center; flex-wrap: wrap; gap: 12px; }
        .tab-btn { background: var(--card-bg); border: 1px solid var(--card-border); color: var(--text-muted); padding: 14px 26px; border-radius: 50px; font-size: 14.5px; font-weight: 800; cursor: pointer; transition: all 0.3s ease; display: flex; align-items: center; gap: 8px; backdrop-filter: blur(12px); box-shadow: 0 0 15px rgba(168, 85, 247, 0.15); }
        .tab-btn:hover { border-color: #d946ef; color: #fff; transform: translateY(-3px); box-shadow: 0 8px 25px rgba(168, 85, 247, 0.4); }
        .tab-btn.active { background: linear-gradient(135deg, #9333ea 0%, #db2777 100%); border-color: rgba(255,255,255,0.45); color: #fff; box-shadow: 0 8px 30px rgba(219, 39, 119, 0.6); }
        .duration-bar { display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: 8px; background: rgba(16, 9, 32, 0.88); padding: 7px; border-radius: 50px; border: 1px solid rgba(168, 85, 247, 0.45); backdrop-filter: blur(10px); box-shadow: 0 0 22px rgba(168, 85, 247, 0.22); }
        .dur-btn { background: transparent; border: none; color: var(--text-muted); padding: 10px 20px; border-radius: 50px; font-size: 13px; font-weight: 800; cursor: pointer; transition: 0.25s; }
        .dur-btn:hover { color: #fff; }
        .dur-btn.active { background: linear-gradient(135deg, #7e22ce, #c026d3); color: #fff; box-shadow: 0 0 18px rgba(192, 38, 211, 0.6); }
        .search-box { width: 100%; max-width: 420px; }
        .search-box input { width: 100%; padding: 13px 20px; border-radius: 50px; border: 1px solid rgba(168, 85, 247, 0.45); background: rgba(16, 9, 32, 0.88); color: #fff; font-size: 13.5px; font-weight: 600; outline: none; backdrop-filter: blur(10px); transition: 0.3s; }
        .search-box input:focus { border-color: #e879f9; box-shadow: 0 0 25px rgba(232, 121, 249, 0.45); }
        .container { max-width: 1360px; margin: 0 auto; padding: 0 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(285px, 1fr)); gap: 26px; perspective: 1000px; }
        .card {
            background: linear-gradient(160deg, rgba(34, 18, 64, 0.9) 0%, rgba(12, 6, 26, 0.95) 100%);
            border: 1.5px solid rgba(168, 85, 247, 0.55);
            border-radius: 28px;
            padding: 26px 22px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            backdrop-filter: blur(16px);
            transition: transform 0.15s ease, border-color 0.3s ease, box-shadow 0.3s ease;
            position: relative;
            overflow: hidden;
            transform-style: preserve-3d;
            box-shadow: 0 0 22px rgba(168, 85, 247, 0.24), inset 0 0 16px rgba(168, 85, 247, 0.12);
        }
        .card.legendary { border: 2px solid #e879f9; box-shadow: 0 0 34px rgba(232, 121, 249, 0.38), inset 0 0 24px rgba(217, 70, 239, 0.2); }
        .card::before { content: ""; position: absolute; top: 0; left: -100%; width: 60%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.12), transparent); transform: skewX(-25deg); transition: 0.65s; pointer-events: none; }
        .card:hover::before { left: 150%; }
        .card:hover { border-color: #f472b6; box-shadow: 0 0 38px rgba(217, 70, 239, 0.52), inset 0 0 22px rgba(168, 85, 247, 0.22); }
        .card-badge { position: absolute; top: 18px; right: 18px; font-size: 10.5px; font-weight: 800; padding: 5px 12px; border-radius: 50px; background: linear-gradient(135deg, rgba(168, 85, 247, 0.45), rgba(236, 72, 153, 0.45)); border: 1px solid rgba(236, 72, 153, 0.7); color: #fbcfe8; text-transform: uppercase; box-shadow: 0 0 12px rgba(236, 72, 153, 0.35); }
        .item-icon { font-size: 38px; margin-bottom: 10px; filter: drop-shadow(0 0 12px rgba(168, 85, 247, 0.5)); }
        .rank-title { font-size: 22px; font-weight: 900; margin-bottom: 4px; letter-spacing: 0.5px; text-shadow: 0 0 14px rgba(255, 255, 255, 0.22); }
        .rank-sub { font-size: 12.5px; color: var(--text-muted); margin-bottom: 16px; }
        .perks { list-style: none; margin-bottom: 22px; flex-grow: 1; }
        .perks li { font-size: 12.5px; color: #e2e8f0; margin-bottom: 8px; padding-left: 17px; position: relative; line-height: 1.4; }
        .perks li::before { content: "◆"; position: absolute; left: 0; color: #d8b4fe; font-size: 9.5px; top: 2px; text-shadow: 0 0 8px #d8b4fe; }
        .price-row { display: flex; align-items: baseline; justify-content: space-between; margin-bottom: 15px; padding-top: 12px; border-top: 1px solid rgba(168, 85, 247, 0.25); }
        .price { font-size: 27px; font-weight: 900; color: #fff; text-shadow: 0 0 16px rgba(216, 180, 254, 0.45); }
        .forever { font-size: 12px; color: #e879f9; font-weight: 700; }
        .buy-btn { width: 100%; padding: 14px; border: none; border-radius: 18px; background: linear-gradient(135deg, #9333ea 0%, #db2777 100%); color: white; font-size: 14.5px; font-weight: 800; cursor: pointer; transition: all 0.3s ease; box-shadow: 0 0 20px rgba(168, 85, 247, 0.5); letter-spacing: 0.5px; }
        .buy-btn:hover { filter: brightness(1.18); box-shadow: 0 0 32px rgba(219, 39, 119, 0.85); transform: translateY(-2px); }
        .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(4, 2, 10, 0.9); backdrop-filter: blur(14px); display: none; justify-content: center; align-items: center; z-index: 1000; padding: 20px; }
        .modal { background: linear-gradient(165deg, #1d103b 0%, #0b0517 100%); border: 1.5px solid rgba(217, 70, 239, 0.7); border-radius: 32px; width: 100%; max-width: 560px; padding: 28px; position: relative; box-shadow: 0 0 55px rgba(168, 85, 247, 0.45); animation: popIn 0.25s ease; max-height: 95vh; overflow-y: auto; }
        @keyframes popIn { from { transform: scale(0.88); opacity: 0; } to { transform: scale(1); opacity: 1; } }
        .close-modal { position: absolute; top: 20px; right: 22px; font-size: 24px; color: var(--text-muted); cursor: pointer; transition: 0.2s; }
        .close-modal:hover { color: #fff; transform: rotate(90deg); }
        .modal-top { display: flex; align-items: center; gap: 18px; margin-bottom: 18px; background: rgba(168, 85, 247, 0.12); padding: 14px; border-radius: 22px; border: 1px solid rgba(168, 85, 247, 0.35); }
        .skin-preview { width: 52px; height: 90px; object-fit: contain; filter: drop-shadow(0 0 12px rgba(168, 85, 247, 0.5)); }
        .modal h2 { font-size: 22px; font-weight: 900; margin-bottom: 4px; }
        .modal-desc { color: #f0abfc; font-size: 15px; font-weight: 700; }
        .input-group { margin-bottom: 14px; }
        .input-group label { display: block; font-size: 12px; font-weight: 700; margin-bottom: 6px; color: #d8b4fe; }
        .input-group input { width: 100%; padding: 12px 16px; border-radius: 15px; border: 1px solid rgba(168, 85, 247, 0.4); background: rgba(9, 5, 18, 0.92); color: #fff; font-size: 14px; font-weight: 600; outline: none; }
        .input-group input:focus { border-color: #e879f9; box-shadow: 0 0 20px rgba(232, 121, 249, 0.45); }
        .modal-durations { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
        .m-dur-btn { background: rgba(9, 5, 18, 0.92); border: 1px solid rgba(168, 85, 247, 0.35); color: #a19bb3; padding: 9px 4px; border-radius: 12px; font-size: 11.5px; font-weight: 800; cursor: pointer; text-align: center; }
        .m-dur-btn.active { border-color: #e879f9; background: rgba(217, 70, 239, 0.28); color: #fff; }
        .promo-row { display: flex; gap: 8px; }
        .promo-btn { padding: 0 18px; border-radius: 15px; border: 1px solid rgba(168, 85, 247, 0.5); background: rgba(168, 85, 247, 0.25); color: #fff; font-weight: 700; font-size: 13px; cursor: pointer; }
        .payment-methods { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 18px; }
        .pay-method { background: rgba(9, 5, 18, 0.92); border: 2px solid rgba(168, 85, 247, 0.3); border-radius: 14px; padding: 10px; cursor: pointer; display: flex; align-items: center; gap: 8px; font-size: 12px; font-weight: 700; }
        .pay-method:last-child { grid-column: span 2; justify-content: center; }
        .pay-method.active { border-color: #e879f9; background: rgba(217, 70, 239, 0.25); box-shadow: 0 0 18px rgba(217, 70, 239, 0.4); }
        .pay-icon { font-size: 16px; }
    </style>
</head>
<body>
    <canvas id="particles-canvas"></canvas>

    <div class="wrapper">
        <div class="live-bar"><div class="live-track" id="live-track"></div></div>

        <header>
            <div class="logo">⚡ PURPLEBOX</div>
            <div class="header-actions">
                <div class="promo-pill" id="promo-pill" onclick="copyPromo()">🎁 Промокод: <b>PURPLE</b> (-15%, одноразовый)</div>
                <div class="server-ip" onclick="copyIP()">
                    <span class="online-dot"></span>
                    <span id="ip-text">play.purplebox.rustix.cc</span>
                    <span style="font-size: 12px; color: #e879f9;">(Копировать)</span>
                </div>
            </div>
        </header>

        <div class="hero">
            <div class="hero-tag">🔥 Лучший BoxPvP Сервер 1.21.4 — 1.21.11</div>
            <h1>МЕГА-МАГАЗИН СЕРВЕРА</h1>
            <p>20 уникальных привилегий на любой срок, 15 видов кейсов, 8 пакетов рубинов и 10 эксклюзивных услуг. Мгновенная выдача за 5 секунд!</p>
        </div>
        <div class="controls-bar">
            <div class="tabs-container">
                <button class="tab-btn active" onclick="switchCategory('ranks', this)">👑 Привилегии (20)</button>
                <button class="tab-btn" onclick="switchCategory('cases', this)">📦 Кейсы (15)</button>
                <button class="tab-btn" onclick="switchCategory('rubies', this)">💎 Рубины (8)</button>
                <button class="tab-btn" onclick="switchCategory('services', this)">🛡️ Услуги (10)</button>
            </div>

            <div class="duration-bar" id="duration-bar">
                <button class="dur-btn" onclick="setDuration('1m', this)">На 1 месяц</button>
                <button class="dur-btn" onclick="setDuration('3m', this)">На 3 месяца</button>
                <button class="dur-btn" onclick="setDuration('6m', this)">На 6 месяцев</button>
                <button class="dur-btn active" onclick="setDuration('perm', this)">Навсегда</button>
            </div>

            <div class="search-box">
                <input type="text" id="search-input" oninput="filterItems(this.value)" placeholder="🔍 Быстрый поиск по названию или команде...">
            </div>
        </div>

        <div class="container"><div class="grid" id="items-grid"></div></div>
    </div>
    <div class="modal-overlay" id="modal">
        <div class="modal">
            <span class="close-modal" onclick="closeModal()">✕</span>
            <div class="modal-top">
                <img id="skin-preview" class="skin-preview" src="https://mc-heads.net" alt="3D Скин">
                <div>
                    <h2 id="modal-title">Покупка</h2>
                    <p class="modal-desc" id="modal-price">К оплате: 0 ₽</p>
                    <p style="font-size: 11.5px; color: #9ca3af; margin-top: 4px;">Введи свой ник ниже, чтобы увидеть свой 3D-скин!</p>
                </div>
            </div>

            <div class="input-group" id="modal-dur-group">
                <label>Срок действия привилегии:</label>
                <div class="modal-durations">
                    <div class="m-dur-btn" data-dur="1m" onclick="changeModalDuration('1m')">1 месяц</div>
                    <div class="m-dur-btn" data-dur="3m" onclick="changeModalDuration('3m')">3 месяца</div>
                    <div class="m-dur-btn" data-dur="6m" onclick="changeModalDuration('6m')">6 месяцев</div>
                    <div class="m-dur-btn active" data-dur="perm" onclick="changeModalDuration('perm')">Навсегда</div>
                </div>
            </div>
            <div class="input-group">
                <label>Ваш игровой никнейм:</label>
                <input type="text" id="nickname" oninput="updateSkin(this.value)" placeholder="Например: Steve_PvP">
            </div>

            <div class="input-group">
                <label>Одноразовый промокод на скидку:</label>
                <div class="promo-row">
                    <input type="text" id="promo-input" placeholder="Введите промокод (PURPLE)">
                    <button class="promo-btn" onclick="applyPromo()">ОК</button>
                </div>
            </div>

            <div class="input-group">
                <label>Выберите способ оплаты (5 вариантов):</label>
                <div class="payment-methods">
                    <div class="pay-method active" onclick="selectPay(this)"><span class="pay-icon">⚡</span> СБП (Быстрый платеж)</div>
                    <div class="pay-method" onclick="selectPay(this)"><span class="pay-icon">💳</span> Банковская карта</div>
                    <div class="pay-method" onclick="selectPay(this)"><span class="pay-icon">🎮</span> Скины Steam</div>
                    <div class="pay-method" onclick="selectPay(this)"><span class="pay-icon">📱</span> SberPay / T-Pay</div>
                    <div class="pay-method" onclick="selectPay(this)"><span class="pay-icon">🪙</span> Криптовалюта (USDT / TON)</div>
                </div>
            </div>

            <button class="buy-btn" onclick="processPayment()">Перейти к оплате</button>
        </div>
    </div>
    <script>
        const catalog = {
            ranks: [
                { id: "1001", icon: "🪨", name: "SHARD", color: "#94a3b8", sub: "Осколок пустоты", price: 29, isRank: true, badge: "Старт", perks: ["Набор /kit shard (Стартовый сет + 2 гепла)", "Открыть верстак: /wb", "Узнать крафт: /recipe", "Слотов на аукционе: 3 шт."] },
                { id: "1002", icon: "🕯️", name: "SPARK", color: "#a1a1aa", sub: "Фиолетовая искра", price: 59, isRank: true, badge: "", perks: ["Усиленный /kit shard (Тот же сет + 6 геплов и перлы)", "Эндер-сундук в любом месте: /ec", "Надеть блок на голову: /hat", "Слотов на аукционе: 4 шт.", "+ Команды SHARD"] },
                { id: "1003", icon: "🌫️", name: "MIST", color: "#38bdf8", sub: "Туманный странник", price: 99, isRank: true, badge: "", perks: ["Набор /kit mist (Железно-алмазный сет + 1 тотем)", "Утолить голод: /feed", "Очистить инвентарь: /clear", "Слотов на аукционе: 5 шт.", "+ Команды SPARK"] },
                { id: "1004", icon: "🔮", name: "QUARTZ", color: "#22d3ee", sub: "Кварцевый боец", price: 149, isRank: true, badge: "", perks: ["Усиленный /kit mist (Тот же сет + 2 тотема и 8 геплов)", "Игнорировать игрока: /ignore", "Опыт в пузырьки: /exp", "Множитель монет: x1.2", "+ Команды MIST"] },
                { id: "1005", icon: "⚡", name: "PULSE", color: "#facc15", sub: "Импульс арены", price: 219, isRank: true, badge: "", perks: ["Набор /kit pulse (Зачарованный сет + 2 тотема + чарка)", "Восстановить здоровье: /heal", "Потушить себя от огня: /ext", "Личное время: /ptime", "+ Команды QUARTZ"] },
                { id: "1006", icon: "🌌", name: "NEBULA", color: "#fb923c", sub: "Туманность космоса", price: 299, isRank: true, badge: "Выбор игроков", perks: ["Усиленный /kit pulse (Тот же сет + 3 тотема + 2 чарки + зелья)", "Переносная наковальня: /anvil", "Руду в блоки: /condense", "Слотов на аукционе: 8 шт.", "+ Команды PULSE"] },
                { id: "1007", icon: "🌑", name: "ECLIPSE", color: "#4ade80", sub: "Затмение шахты", price: 399, isRank: true, badge: "", perks: ["Набор /kit eclipse (Незеритовый сет + 3 тотема + 2 чарки)", "Починка предмета: /repair", "Поиск игроков рядом: /near", "Сохранение опыта при смерти", "+ Команды NEBULA"] },
                { id: "1008", icon: "🌀", name: "VORTEX", color: "#34d399", sub: "Вихрь клинков", price: 499, isRank: true, badge: "", perks: ["Усиленный /kit eclipse (Тот же сет + 4 тотема + 4 чарки + кристаллы)", "Ночное зрение: /nv", "Просмотр инвентаря: /invsee", "Личная погода: /pweather", "+ Команды ECLIPSE"] },
                { id: "1009", icon: "💫", name: "ASTRAL", color: "#818cf8", sub: "Астральный воин", price: 619, isRank: true, badge: "", perks: ["Набор /kit astral (Топ-незерит + 4 тотема + 4 чарки)", "Починка всего: /repair all", "Быстрая сортировка: /sort", "Множитель монет: x1.7", "+ Команды VORTEX"] },
                { id: "1007", icon: "🌑", name: "ECLIPSE", color: "#4ade80", sub: "Затмение шахты", price: 399, isRank: true, badge: "", perks: ["Набор /kit eclipse (Незеритовый сет + 3 тотема + 2 чарки)", "Починка предмета: /repair", "Поиск игроков рядом: /near", "Сохранение опыта при смерти", "+ Команды NEBULA"] },
                { id: "1008", icon: "🌀", name: "VORTEX", color: "#34d399", sub: "Вихрь клинков", price: 499, isRank: true, badge: "", perks: ["Усиленный /kit eclipse (Тот же сет + 4 тотема + 4 чарки + кристаллы)", "Ночное зрение: /nv", "Просмотр инвентаря: /invsee", "Личная погода: /pweather", "+ Команды ECLIPSE"] },
                { id: "1009", icon: "💫", name: "ASTRAL", color: "#818cf8", sub: "Астральный воин", price: 619, isRank: true, badge: "", perks: ["Набор /kit astral (Топ-незерит + 4 тотема + 4 чарки)", "Починка всего: /repair all", "Быстрая сортировка: /sort", "Множитель монет: x1.7", "+ Команды VORTEX"] },
                { id: "1010", icon: "☄️", name: "ZENITH", color: "#a78bfa", sub: "Вершина силы", price: 749, isRank: true, badge: "Новинка", perks: ["Усиленный /kit astral (Тот же сет + 6 тотемов + 6 чарок + хорусы)", "Просмотр эндер-сундука: /ecsee", "Возврат на место смерти: /back", "Слотов на аукционе: 12 шт.", "+ Команды ASTRAL"] },
                { id: "1011", icon: "🧿", name: "ORACLE", color: "#2dd4bf", sub: "Хранитель тайн", price: 879, isRank: true, badge: "", perks: ["Набор /kit oracle (Сет Оракула + 5 тотемов + 6 чарок)", "Безопасный полет в лобби: /fly", "Переименование предмета: /rename", "Отключить ЛС: /msgtoggle", "+ Команды ZENITH"] },
                { id: "1012", icon: "💎", name: "AMETHYST", color: "#60a5fa", sub: "Сердце кристалла", price: 999, isRank: true, badge: "Популярно", perks: ["Усиленный /kit oracle (Тот же сет + 7 тотемов + 8 чарок + талисман)", "Скорость бега: /speed", "Подсветка игрока: /glow", "Вход на полный сервер", "+ Команды ORACLE"] },
                { id: "1013", icon: "👁️", name: "WARDEN", color: "#10b981", sub: "Страж глубин", price: 1149, isRank: true, badge: "", perks: ["Набор /kit warden (Броня Стража + 6 тотемов + 8 чарок)", "След из частиц при ходьбе", "Доступ к Аметист-шахте", "Слотов на аукционе: 16 шт.", "+ Команды AMETHYST"] },
                { id: "1014", icon: "🌪️", name: "TEMPEST", color: "#c084fc", sub: "Повелитель бури", price: 1299, isRank: true, badge: "", perks: ["Усиленный /kit warden (Та же броня + 8 тотемов + 10 чарок + сфера)", "Доступ в закрытую VIP-шахту", "Цветной чат (&-коды)", "Заморозка голода навсегда", "+ Команды WARDEN"] },
                { id: "1015", icon: "🌟", name: "NOVA", color: "#06b6d4", sub: "Вспышка сверхновой", price: 1449, isRank: true, badge: "Имба", perks: ["Набор /kit nova (Звездный сет + 8 тотемов + 10 чарок)", "Бесплатное создание клана", "Бустер монет x2.5", "Узнать реальный ник: /realname", "+ Команды TEMPEST"] },
                { id: "1016", icon: "🕳️", name: "VOID", color: "#f97316", sub: "Повелитель бездны", price: 1599, isRank: true, badge: "", perks: ["Усиленный /kit nova (Тот же сет + 10 тотемов + 12 чарок + 2 сферы)", "Анти-выброс вещей: /drop", "Уникальный вход в чат", "Слотов на аукционе: 22 шт.", "+ Команды NOVA"] },
                { id: "1017", icon: "🪐", name: "CHRONOS", color: "#f472b6", sub: "Властелин времени", price: 1749, isRank: true, badge: "", perks: ["Набор /kit chronos (Сет Времени + 10 тотемов + 12 чарок)", "Невидимость в лобби: /vanish", "Доступ ко всем шахтам", "Слотов на аукционе: 28 шт.", "+ Команды VOID"] },
                { id: "1018", icon: "🌠", name: "CELESTIAL", color: "#fb7185", sub: "Небесный судья", price: 1899, isRank: true, badge: "Легенда", legendary: true, perks: ["Усиленный /kit chronos (Тот же сет + 12 тотемов + 16 чарок + 3 сферы)", "Полет на драконе в лобби", "Личный варп: /setwarp", "Множитель монет x3.5", "+ Команды CHRONOS"] },
                { id: "1019", icon: "⚡", name: "ARCHON", color: "#ef4444", sub: "Высший архонт", price: 2049, isRank: true, badge: "Элита", legendary: true, perks: ["Набор /kit archon (Бог-сет + 14 тотемов + 16 чарок + редкие сферы)", "Свой префикс: /prefix", "Смена цвета ника: /nickcolor", "Телепортация без КД", "+ Команды CELESTIAL"] },
                { id: "1020", icon: "👑", name: "SINGULARITY", color: "#f43f5e", sub: "Абсолют вселенной", price: 2199, isRank: true, badge: "МАКС. РАНГ", legendary: true, perks: ["Усиленный /kit archon (Макс. сет + 20 тотемов + 24 чарки + все сферы)", "Крылья и аура вокруг игрока", "Безлимит слотов на аукционе", "Максимальный множитель x4.5", "+ Абсолютно все права"] }
            ],
            cases: [
                { id: "2001", icon: "🎁", name: "Донат-Кейс (1 шт.)", color: "#c084fc", sub: "Испытай свою удачу", price: 59, term: "за 1 ключ", badge: "Хит", perks: ["Выпадает ранг от SHARD до SINGULARITY", "Гарантированный приз без пустышек", "Открытие на спавне /warp cases"] },
                { id: "2002", icon: "🎁", name: "Донат-Кейс (3 шт.)", color: "#c084fc", sub: "Выгодный набор ключей", price: 149, term: "за 3 ключа", badge: "Выгода 10%", perks: ["3 ключа от Донат-Кейса", "Повышенный шанс на AMETHYST и выше", "Моментальная выдача в /cases"] },
                { id: "2003", icon: "👑", name: "Донат-Кейс (5 шт.)", color: "#e879f9", sub: "Шанс на топовые ранги", price: 229, term: "за 5 ключей", badge: "Выгода 18%", legendary: true, perks: ["5 ключей от Донат-Кейса", "Высокий шанс на CELESTIAL и SINGULARITY", "Компенсация рубинами за повторку"] },
                { id: "2004", icon: "🔥", name: "Донат-Кейс (10 шт.)", color: "#f43f5e", sub: "Мега-пак для открытия", price: 419, term: "за 10 ключей", badge: "Выгода 25%", legendary: true, perks: ["10 ключей от Донат-Кейса", "Максимальный шанс выбить ARCHON", "Попадание в топ открытий на спавне"] },
                { id: "2005", icon: "🎒", name: "Кейс с Наборами (1 шт.)", color: "#38bdf8", sub: "Мощные киты привилегий", price: 45, term: "за 1 ключ", badge: "", perks: ["Выпадают готовые /kit от NEBULA до SINGULARITY", "Топ-снаряжение без покупки ранга", "Выдается в виде шалкера"] },
                { id: "2006", icon: "🎒", name: "Кейс с Наборами (5 шт.)", color: "#38bdf8", sub: "Запас на все вайпы", price: 179, term: "за 5 ключей", badge: "Выгода 15%", perks: ["5 ключей от Кейса с Наборами", "Отлично для клановых замесов", "Хранится на аккаунте"] },
                { id: "2007", icon: "🎒", name: "Кейс с Наборами (10 шт.)", color: "#0ea5e9", sub: "Арсенал победителя", price: 349, term: "за 10 ключей", badge: "Выгода 22%", perks: ["10 ключей от Кейса с Наборами", "Повышенный шанс на /kit singularity", "Мгновенная выдача ключей"] },
                { id: "2008", icon: "✨", name: "Косметический Кейс (1 шт.)", color: "#f472b6", sub: "Выделяйся на спавне", price: 35, term: "за 1 ключ", badge: "Стиль", perks: ["Уникальные частицы при ходьбе", "Эффекты при убийстве на арене", "Питомцы и крылья в лобби"] },
                { id: "2009", icon: "✨", name: "Косметический Кейс (5 шт.)", color: "#f472b6", sub: "Коллекция эффектов", price: 139, term: "за 5 ключей", badge: "Выгода 15%", perks: ["5 ключей от Косметического Кейса", "Шанс выбить мифические крылья", "Повторки меняются на рубины"] },
                { id: "2010", icon: "🏷️", name: "Кейс с Титулами (1 шт.)", color: "#a78bfa", sub: "Редкие надписи в чат", price: 39, term: "за 1 ключ", badge: "", perks: ["Выпадают эксклюзивные титулы в таб", "Более 40 уникальных дизайнов", "Меняются в меню /titles"] },
                { id: "2011", icon: "🏷️", name: "Кейс с Титулами (5 шт.)", color: "#a78bfa", sub: "Набор редких статусов", price: 159, term: "за 5 ключей", badge: "Выгода 18%", perks: ["5 ключей от Кейса с Титулами", "Шанс на анимированный титул", "Мгновенная активация"] },
                { id: "2012", icon: "💎", name: "Рубиновый Кейс (1 шт.)", color: "#fb7185", sub: "Выигрывай донат-валюту", price: 49, term: "за 1 ключ", badge: "", perks: ["Выпадает от 50 до 1500 рубинов", "Шанс окупить ключ в 10 раз", "Зачисление сразу на /rubies"] },
                { id: "2013", icon: "💎", name: "Рубиновый Кейс (5 шт.)", color: "#fb7185", sub: "Крупный улов рубинов", price: 199, term: "за 5 ключей", badge: "Выгода 15%", perks: ["5 ключей от Рубинового Кейса", "Гарантированный куш рубинов", "Открытие на /warp cases"] },
                { id: "2014", icon: "🔮", name: "Аметистовый Кейс (1 шт.)", color: "#d946ef", sub: "Фирменный кейс PurpleBox", price: 89, term: "за 1 ключ", badge: "Эксклюзив", perks: ["Смешанный супер-кейс сервера", "Выпадают: ранги, рубины, титулы и ключи", "Без проигрышных слотов"] },
                { id: "2015", icon: "🌌", name: "Кейс Сингулярности (1 шт.)", color: "#f43f5e", sub: "Только топовые награды", price: 199, term: "за 1 ключ", badge: "УЛЬТРА", legendary: true, perks: ["Выпадают ТОЛЬКО ранги от AMETHYST до SINGULARITY", "Или от 1000 до 3000 рубинов на счет", "Самый жирный кейс на сервере"] }
            ],
            rubies: [
                { id: "3001", icon: "💎", name: "100 Рубинов", color: "#fb7185", sub: "Пробный пакет валюты", price: 49, term: "на баланс", badge: "", perks: ["Мгновенное зачисление на /rubies", "Тратятся в магазине /shop"] },
                { id: "3002", icon: "💎", name: "250 Рубинов", color: "#fb7185", sub: "+25 рубинов в подарок", price: 119, term: "на баланс", badge: "+10% бонус", perks: ["Итого придет: 275 рубинов", "Хватит на редкие кейсы и бустеры"] },
                { id: "3003", icon: "💎", name: "500 Рубинов", color: "#f43f5e", sub: "+75 рубинов в подарок", price: 229, term: "на баланс", badge: "+15% бонус", perks: ["Итого придет: 575 рубинов", "Можно передавать друзьям /pay"] },
                { id: "3004", icon: "💎", name: "1000 Рубинов", color: "#f43f5e", sub: "+200 рубинов в подарок", price: 449, term: "на баланс", badge: "+20% бонус", perks: ["Итого придет: 1200 рубинов", "Самый популярный пакет среди игроков"] },
                { id: "3005", icon: "👑", name: "2500 Рубинов", color: "#e11d48", sub: "+625 рубинов в подарок", price: 990, term: "на баланс", badge: "+25% бонус", perks: ["Итого придет: 3125 рубинов", "Хватит на любые сферы в /shop"] },
                { id: "3006", icon: "👑", name: "5000 Рубинов", color: "#e11d48", sub: "+1500 рубинов в подарок", price: 1890, term: "на баланс", badge: "+30% бонус", legendary: true, perks: ["Итого придет: 6500 рубинов", "Можно скупить весь магазин /shop"] },
                { id: "3007", icon: "🔥", name: "10000 Рубинов", color: "#d946ef", sub: "+3500 рубинов в подарок", price: 3490, term: "на баланс", badge: "+35% бонус", legendary: true, perks: ["Итого придет: 13500 рубинов", "Для лидеров кланов и топ-игроков"] },
                { id: "3008", icon: "🌌", name: "15000 Рубинов", color: "#a855f7", sub: "+6750 рубинов в подарок", price: 4990, term: "на баланс", badge: "МАКС. +45%", legendary: true, perks: ["Итого придет: 21750 рубинов", "Максимально возможный бонус +45%"] }
            ],
            services: [
                { id: "4001", icon: "🔓", name: "Разбан аккаунта", color: "#4ade80", sub: "Снятие блокировки на сервере", price: 199, term: "разово", badge: "Авто-снятие", perks: ["Моментально снимает бан по нику", "Работает сразу после оплаты", "Не действует на бан за вредительство"] },
                { id: "4002", icon: "🔇", name: "Размут чата", color: "#facc15", sub: "Возврат доступа к общению", price: 79, term: "разово", badge: "", perks: ["Моментально снимает мут в чате", "Снова можно писать в /msg и торговать"] },
                { id: "4003", icon: "🔄", name: "Сброс статистики", color: "#38bdf8", sub: "Начни карьеру с чистого листа", price: 99, term: "разово", badge: "", perks: ["Обнуляет счетчик смертей и У/С (K/D)", "Привилегия и рубины сохраняются"] },
                { id: "4004", icon: "🏷️", name: "Свой уникальный титул", color: "#c084fc", sub: "Любая надпись рядом с ником", price: 149, term: "навсегда", badge: "Эксклюзив", perks: ["Свой текст в табе и чате (/title)", "Поддержка красивых HEX-градиентов"] },
                { id: "4005", icon: "🎨", name: "Личный префикс в табе", color: "#e879f9", sub: "Свой ранг перед ником", price: 249, term: "навсегда", badge: "Стиль", perks: ["Создай свой префикс через /prefix", "Видно в чате, над головой и в TAB"] },
                { id: "4006", icon: "🌈", name: "Градиентный ник", color: "#38bdf8", sub: "Переливающийся цвет имени", price: 129, term: "навсегда", badge: "", perks: ["Выбор из 15 готовых градиентов", "Команда /nickcolor навсегда"] },
                { id: "4007", icon: "🛡️", name: "Анти-дроп на 30 дней", color: "#fbbf24", sub: "Вещи не выпадают при смерти", price: 299, term: "на 30 дней", badge: "Топ для PvP", legendary: true, perks: ["Сохраняет весь инвентарь при гибели", "Работает в любом замесе BoxPvP"] },
                { id: "4008", icon: "🚀", name: "Личный бустер монет x2", color: "#4ade80", sub: "Двойной доход в шахтах на 7 дней", price: 179, term: "на 7 дней", badge: "Фарм", perks: ["Умножает заработок монет в 2 раза", "Суммируется с множителем ранга"] },
                { id: "4009", icon: "⛏️", name: "Пропуск в Неон-Шахту", color: "#2dd4bf", sub: "Доступ к закрытой VIP-шахте", price: 159, term: "навсегда", badge: "", perks: ["Открывает вход в /warp neon", "В 2 раза больше дорогих блоков"] },
                { id: "4010", icon: "📦", name: "Перенос доната на твинк", color: "#f472b6", sub: "Передача прав на другой ник", price: 149, term: "разово", badge: "", perks: ["Полный перенос привилегии и рубинов", "Оформляется через техподдержку после чека"] }
            ]
        };
        const grid = document.getElementById('items-grid');
        let currentCategory = 'ranks';
        let currentDuration = 'perm';
        let selectedItem = null;
        let discountApplied = false;

        const durationConfig = {
            '1m': { mult: 0.35, label: 'на 1 месяц' },
            '3m': { mult: 0.55, label: 'на 3 месяца' },
            '6m': { mult: 0.75, label: 'на 6 месяцев' },
            'perm': { mult: 1.0, label: 'навсегда' }
        };

        function getCalcPrice(item) {
            if (!item.isRank) return { price: item.price, term: item.term };
            const cfg = durationConfig[currentDuration];
            const calc = Math.max(15, Math.round(item.price * cfg.mult));
            return { price: calc, term: cfg.label };
        }

        function setDuration(durKey, btnEl) {
            currentDuration = durKey;
            document.querySelectorAll('.dur-btn').forEach(b => b.classList.remove('active'));
            btnEl.classList.add('active');
            filterItems(document.getElementById('search-input').value);
        }
        function renderItems(itemsList) {
            grid.innerHTML = '';
            if (itemsList.length === 0) {
                grid.innerHTML = '<p style="grid-column: 1/-1; text-align: center; color: #9ca3af; padding: 40px;">Ничего не найдено по вашему запросу 😔</p>';
                return;
            }
            itemsList.forEach(item => {
                const badgeHTML = item.badge ? `<div class="card-badge">${item.badge}</div>` : '';
                const perksHTML = item.perks.map(p => `<li>${p}</li>`).join('');
                const legClass = item.legendary ? 'legendary' : '';
                const { price, term } = getCalcPrice(item);
                grid.innerHTML += `
                    <div class="card ${legClass}" onmousemove="tiltCard(event, this)" onmouseleave="resetTilt(this)">
                        ${badgeHTML}
                        <div>
                            <div class="item-icon">${item.icon}</div>
                            <div class="rank-title" style="color: ${item.color}">${item.name}</div>
                            <div class="rank-sub">${item.sub}</div>
                            <ul class="perks">${perksHTML}</ul>
                        </div>
                        <div>
                            <div class="price-row">
                                <span class="price">${price} ₽</span>
                                <span class="forever">${term}</span>
                            </div>
                            <button class="buy-btn" onclick="openModal('${item.id}', '${item.name}', ${item.price}, '${item.term || ''}', ${!!item.isRank})">Купить</button>
                        </div>
                    </div>
                `;
            });
        }
        function filterItems(query) {
            const q = query.trim().toLowerCase();
            if (!q) { renderItems(catalog[currentCategory]); return; }
            const allItems = [...catalog.ranks, ...catalog.cases, ...catalog.rubies, ...catalog.services];
            const filtered = allItems.filter(item =>
                item.name.toLowerCase().includes(q) ||
                item.sub.toLowerCase().includes(q) ||
                item.perks.some(p => p.toLowerCase().includes(q))
            );
            renderItems(filtered);
        }

        function tiltCard(e, card) {
            const rect = card.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            const rotateX = ((y / rect.height) - 0.5) * -10;
            const rotateY = ((x / rect.width) - 0.5) * 10;
            card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) translateY(-6px)`;
        }
        function resetTilt(card) { card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateY(0)'; }

        function switchCategory(categoryKey, btnElement) {
            currentCategory = categoryKey;
            document.getElementById('search-input').value = '';
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            btnElement.classList.add('active');
            document.getElementById('duration-bar').style.display = (categoryKey === 'ranks') ? 'flex' : 'none';
            renderItems(catalog[categoryKey]);
        }
        function copyIP() {
            const ip = "play.purplebox.rustix.cc";
            navigator.clipboard.writeText(ip);
            const ipText = document.getElementById('ip-text');
            ipText.innerText = "IP СКОПИРОВАН!";
            setTimeout(() => { ipText.innerText = ip; }, 2000);
        }

        function copyPromo() {
            if (localStorage.getItem('purple_promo_used') === 'true') {
                alert("Вы уже использовали одноразовый промокод PURPLE!");
                return;
            }
            navigator.clipboard.writeText("PURPLE");
            alert("Одноразовый промокод PURPLE скопирован! Действует 1 раз на скидку 15%.");
        }

        function updateSkin(nick) {
            const cleanNick = nick.trim() || "Steve";
            document.getElementById('skin-preview').src = `https://mc-heads.net{encodeURIComponent(cleanNick)}/100`;
        }

        function updateModalPriceText() {
            const base = selectedItem.isRank
                ? Math.max(15, Math.round(selectedItem.basePrice * durationConfig[selectedItem.dur].mult))
                : selectedItem.basePrice;
            const termLabel = selectedItem.isRank ? durationConfig[selectedItem.dur].label : selectedItem.term;
            selectedItem.finalPrice = discountApplied ? Math.round(base * 0.85) : base;
            const discText = discountApplied ? ' — Скидка 15% (одноразовая)!' : '';
            document.getElementById('modal-price').innerText = `К оплате: ${selectedItem.finalPrice} ₽ (${termLabel}${discText})`;
        }
        function openModal(id, name, basePrice, term, isRank) {
            selectedItem = { id, name, basePrice, term, isRank, dur: currentDuration, finalPrice: basePrice };
            discountApplied = false;
            document.getElementById('promo-input').value = '';
            document.getElementById('modal-title').innerText = name;
            document.getElementById('modal-dur-group').style.display = isRank ? 'block' : 'none';
            document.querySelectorAll('.m-dur-btn').forEach(b => {
                b.classList.toggle('active', b.dataset.dur === currentDuration);
            });
            updateModalPriceText();
            document.getElementById('modal').style.display = 'flex';
        }

        function changeModalDuration(durKey) {
            selectedItem.dur = durKey;
            document.querySelectorAll('.m-dur-btn').forEach(b => {
                b.classList.toggle('active', b.dataset.dur === durKey);
            });
            updateModalPriceText();
        }

        function applyPromo() {
            const code = document.getElementById('promo-input').value.trim().toUpperCase();
            if (localStorage.getItem('purple_promo_used') === 'true') {
                alert("Этот промокод одноразовый — вы его уже активировали ранее!");
                return;
            }
            if (code === "PURPLE" && !discountApplied) {
                discountApplied = true;
                localStorage.setItem('purple_promo_used', 'true');
                const pill = document.getElementById('promo-pill');
                if (pill) pill.innerHTML = "🔒 Промокод <b>PURPLE</b> использован";
                updateModalPriceText();
                alert("Промокод PURPLE активирован! Это одноразовая скидка 15%.");
            } else if (discountApplied) {
                alert("Промокод уже применен к этому заказу!");
            } else {
                alert("Неверный промокод!");
            }
        }
        function closeModal() { document.getElementById('modal').style.display = 'none'; }

        function selectPay(el) {
            document.querySelectorAll('.pay-method').forEach(item => item.classList.remove('active'));
            el.classList.add('active');
        }

        function processPayment() {
            const nick = document.getElementById('nickname').value.trim();
            if (!nick) { alert("Пожалуйста, введите ваш игровой ник!"); return; }
            const shopId = "246136";
            window.location.href = `https://trademc.org{shopId}&items=${selectedItem.id}:1&buyer=${encodeURIComponent(nick)}`;
        }

        const fakeBuys = [
            { nick: "Killaura_PvP", item: "SINGULARITY" }, { nick: "DarkShadow", item: "Донат-Кейс (5 шт.)" },
            { nick: "MistikYT", item: "CELESTIAL" }, { nick: "FlexMaster", item: "2500 Рубинов" },
            { nick: "Zxc_Ghoul", item: "ARCHON" }, { nick: "NetherKing", item: "CHRONOS" },
            { nick: "CrystalBox", item: "Анти-дроп на 30 дней" }, { nick: "SniperPro", item: "Кейс Сингулярности" }
        ];
        const track = document.getElementById('live-track');
        [...fakeBuys, ...fakeBuys].forEach(b => {
            track.innerHTML += `<div class="live-item"><img src="https://minotar.net{b.nick}/24" alt=""><span>${b.nick}</span> купил <span class="live-rank">${b.item}</span></div>`;
        });
        const canvas = document.getElementById('particles-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];
        function resizeCanvas() { canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();
        for (let i = 0; i < 60; i++) {
            particles.push({
                x: Math.random() * canvas.width, y: Math.random() * canvas.height,
                r: Math.random() * 2.5 + 0.8, dx: (Math.random() - 0.5) * 0.4, dy: -Math.random() * 0.65 - 0.2
            });
        }
        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
                ctx.fillStyle = "rgba(216, 180, 254, 0.5)"; ctx.fill();
                p.x += p.dx; p.y += p.dy;
                if (p.y < 0) { p.y = canvas.height; p.x = Math.random() * canvas.width; }
            });
            requestAnimationFrame(animateParticles);
        }
        animateParticles();
        if (localStorage.getItem('purple_promo_used') === 'true') {
            const pill = document.getElementById('promo-pill');
            if (pill) pill.innerHTML = "🔒 Промокод <b>PURPLE</b> использован";
        }

        window.onclick = function(e) { if (e.target === document.getElementById('modal')) closeModal(); }
        renderItems(catalog.ranks);
    </script>
</body>
</html>
