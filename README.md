<!DOCTYPE html>
<html lang="zh-HK">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>私人房間管理系統 & 入房公約</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --danger: #ef4444;
            --warning: #f59e0b;
            --success: #10b981;
            --border: #334155;
        }
        * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Microsoft JhengHei", sans-serif; }
        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            line-height: 1.6;
        }
        .container { max-width: 800px; margin: 0 auto; }
        
        /* 門禁警告橫幅 */
        .curfew-banner {
            padding: 15px 20px;
            border-radius: 12px;
            margin-bottom: 20px;
            font-weight: bold;
            text-align: center;
            font-size: 1.1rem;
            transition: all 0.3s ease;
        }
        .curfew-normal { background-color: rgba(16, 185, 129, 0.2); border: 2px solid var(--success); color: #6ee7b7; }
        .curfew-active { 
            background-color: rgba(239, 68, 68, 0.25); 
            border: 2px solid var(--danger); 
            color: #fca5a5;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.5); }
            70% { box-shadow: 0 0 0 10px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        /* 卡片區塊 */
        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 24px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
        }
        h1, h2 { margin-top: 0; color: var(--accent); }
        h1 { font-size: 1.6rem; margin-bottom: 8px; }
        h2 { font-size: 1.25rem; border-bottom: 1px solid var(--border); padding-bottom: 10px; }

        /* 醒目大時鐘 */
        .clock-box {
            background: rgba(15, 23, 42, 0.7);
            border: 1px solid var(--border);
            padding: 10px 16px;
            border-radius: 10px;
            margin-bottom: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
        }
        .clock-time {
            font-size: 1.3rem;
            font-weight: bold;
            color: #38bdf8;
            font-variant-numeric: tabular-nums;
        }

        /* 狀態選擇器 */
        .status-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
            flex-wrap: wrap;
            gap: 8px;
        }
        .lock-badge {
            font-size: 0.85rem;
            padding: 4px 10px;
            border-radius: 20px;
            background: rgba(245, 158, 11, 0.2);
            border: 1px solid var(--warning);
            color: #fcd34d;
        }
        .lock-badge.unlocked {
            background: rgba(16, 185, 129, 0.2);
            border-color: var(--success);
            color: #6ee7b7;
        }
        .status-box {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-top: 10px;
        }
        .status-btn {
            padding: 10px 14px;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: #0f172a;
            color: var(--text-muted);
            cursor: pointer;
            font-weight: bold;
            font-size: 0.95rem;
        }
        .status-btn.active { border-color: var(--accent); background: rgba(56, 189, 248, 0.2); color: white; }

        /* 條例清單 */
        .rule-list { list-style: none; padding: 0; margin: 0; }
        .rule-item {
            background: rgba(15, 23, 42, 0.6);
            border-left: 4px solid var(--accent);
            padding: 12px 16px;
            margin-bottom: 12px;
            border-radius: 0 8px 8px 0;
        }
        .rule-item.strict { border-left-color: var(--danger); }
        .rule-title { font-weight: bold; color: #fff; display: block; margin-bottom: 4px; }
        .rule-desc { color: var(--text-muted); font-size: 0.95rem; }
        .highlight { color: #fca5a5; font-weight: bold; }

        /* 表單設計 */
        .form-row {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }
        .form-row .form-group {
            flex: 1;
            min-width: 140px;
        }
        .form-group { margin-bottom: 16px; }
        label { display: block; margin-bottom: 8px; font-weight: bold; }
        select, input[type="date"], input[type="time"] {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid var(--border);
            background-color: #0f172a;
            color: white;
            font-size: 1rem;
            color-scheme: dark;
        }
        .checkbox-group {
            background: rgba(239, 68, 68, 0.1);
            border: 1px solid rgba(239, 68, 68, 0.4);
            padding: 14px;
            border-radius: 8px;
        }
        .checkbox-label {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 10px;
            font-weight: normal;
            cursor: pointer;
        }
        .checkbox-label:last-child { margin-bottom: 0; }
        input[type="checkbox"] { width: 20px; height: 20px; accent-color: var(--success); }

        button.submit-btn {
            width: 100%;
            padding: 14px;
            background-color: var(--accent);
            color: #0f172a;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.2s;
        }
        button.submit-btn:hover { background-color: #7dd3fc; }

        /* 紀錄表格 */
        table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.9rem; }
        th, td { padding: 12px 8px; text-align: left; border-bottom: 1px solid var(--border); }
        th { color: var(--accent); }
        .action-bar { display: flex; gap: 10px; margin-top: 15px; justify-content: flex-end; flex-wrap: wrap; }
        .btn-small {
            padding: 8px 12px;
            border-radius: 6px;
            border: 1px solid var(--border);
            background: #334155;
            color: white;
            cursor: pointer;
            font-size: 0.85rem;
        }
        .btn-danger { background: rgba(239, 68, 68, 0.2); border-color: var(--danger); color: #fca5a5; }
    </style>
</head>
<body>

<div class="container">
    <!-- 實時時間與門禁警告 -->
    <div id="curfewBanner" class="curfew-banner curfew-normal">
        正在載入系統時間...
    </div>

    <!-- 標題與房主狀態 -->
    <div class="card">
        <h1>🚪 私人房間管理系統</h1>
        <div class="clock-box">
            <span style="color: var(--text-muted);">🕒 現在系統時間：</span>
            <span id="liveClock" class="clock-time">--/--/---- --:--:--</span>
        </div>

        <div class="status-header">
            <span style="color: var(--text-muted);">房主當前狀態（需密碼切換）：</span>
            <span id="lockBadge" class="lock-badge">🔒 房主模式已上鎖</span>
        </div>
        <div class="status-box" id="statusBox">
            <button class="status-btn active" id="btn-normal" onclick="setStatus('normal', this)">🟢 正常時段</button>
            <button class="status-btn" id="btn-study" onclick="setStatus('study', this)">📚 溫書專注中</button>
            <button class="status-btn" id="btn-sleep" onclick="setStatus('sleep', this)">😴 瞓覺休息中</button>
        </div>
    </div>

    <!-- 八大入房公約 -->
    <div class="card">
        <h2>📜 房間入房公約（潔癖及作息守則）</h2>
        <ul class="rule-list">
            <li class="rule-item">
                <span class="rule-title">第一條：入房先敲門</span>
                <span class="rule-desc">任何屋企人入房前必須先敲門，等房內有人應聲（如「請進」）先可以開門。房內無人時，除緊急情況外請勿隨便入內。</span>
            </li>
            <li class="rule-item strict">
                <span class="rule-title">第二條：絕對嚴禁著波鞋入房（零例外）</span>
                <span class="rule-desc">本人有潔癖，<span class="highlight">無論任何情況（就算急尿都好），絕對唔可以著住波鞋或出街鞋踏入房間半步</span>。趕時間請先喺房門口踢甩對鞋。</span>
            </li>
            <li class="rule-item strict">
                <span class="rule-title">第三條：床鋪潔淨原則（潔癖底線）</span>
                <span class="rule-desc"><span class="highlight">嚴禁著住出街衫坐或瞓喺我張床度</span>，亦<span class="highlight">嚴禁將隻腳擺上床</span>（無論有冇著拖鞋或赤腳）。傾計請坐凳。</span>
            </li>
            <li class="rule-item strict">
                <span class="rule-title">第四條：書枱整潔原則（嚴禁擺雜物）</span>
                <span class="rule-desc"><span class="highlight">任何人入房都唔可以隨便擺嘢（例如水杯、紙巾、雜物、衫褲等）喺我張書枱度</span>，必須保持書枱乾淨整齊。</span>
            </li>
            <li class="rule-item strict">
                <span class="rule-title">第五條：晚上 10:00 後門禁／睇電視限制</span>
                <span class="rule-desc"><span class="highlight">每晚 10:00 之後，除同房住嘅阿嫲外，其他屋企人一律唔可以入房（特別係唔可以入房睇電視）</span>，想睇電視請喺客廳睇。</span>
            </li>
            <li class="rule-item">
                <span class="rule-title">第六條：夜晚借用廁所守則</span>
                <span class="rule-desc">夜晚 10:00 後或熄燈瞓覺期間，請優先使用出面客廁。<strong>【緊急例外】</strong>若客廁有人用緊又真係好急，可輕手輕腳入房借用，用完請沖廁及保持乾淨。</span>
            </li>
            <li class="rule-item strict">
                <span class="rule-title">第七條：睡眠時間絕對勿擾／嚴禁整醒</span>
                <span class="rule-desc"><span class="highlight">當我瞓緊覺（夜晚或日間補眠）時，嚴禁專登整我、撩我玩或整醒我</span>。除非極緊急事件，否則請等我自己瞓醒。</span>
            </li>
            <li class="rule-item">
