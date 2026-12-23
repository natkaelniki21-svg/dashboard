<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Дашборд руководителя образовательного отдела</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: #f5f7fa;
            color: #1a1a1a;
        }

        .container {
            display: flex;
            min-height: 100vh;
        }

        /* Sidebar */
        .sidebar {
            width: 260px;
            background: #fff;
            border-right: 1px solid #e5e7eb;
            padding: 20px 0;
            position: fixed;
            height: 100vh;
            overflow-y: auto;
        }

        .logo {
            padding: 0 20px 20px;
            border-bottom: 1px solid #e5e7eb;
            margin-bottom: 20px;
        }

        .logo h2 {
            color: #10b981;
            font-size: 20px;
        }

        .nav-section {
            margin-bottom: 20px;
        }

        .nav-title {
            padding: 0 20px 10px;
            font-size: 11px;
            text-transform: uppercase;
            color: #9ca3af;
            font-weight: 600;
        }

        .nav-item {
            padding: 12px 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: all 0.2s;
            border-left: 3px solid transparent;
        }

        .nav-item:hover {
            background: #f9fafb;
        }

        .nav-item.active {
            background: #ecfdf5;
            border-left-color: #10b981;
            color: #10b981;
        }

        .nav-icon {
            width: 20px;
            height: 20px;
            opacity: 0.7;
        }

        .nav-item.active .nav-icon {
            opacity: 1;
        }

        /* Main Content */
        .main-content {
            flex: 1;
            margin-left: 260px;
            padding: 30px;
        }

        /* Header */
        .header {
            margin-bottom: 30px;
        }

        .greeting {
            font-size: 28px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .subtitle {
            color: #6b7280;
            font-size: 14px;
            margin-bottom: 20px;
        }

        .header-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }

        .period-selector {
            display: flex;
            gap: 8px;
            background: #fff;
            padding: 4px;
            border-radius: 8px;
            border: 1px solid #e5e7eb;
        }

        .period-btn {
            padding: 8px 16px;
            border: none;
            background: transparent;
            cursor: pointer;
            border-radius: 6px;
            font-size: 13px;
            transition: all 0.2s;
        }

        .period-btn.active {
            background: #10b981;
            color: white;
        }

        .filters {
            display: flex;
            gap: 10px;
        }

        .filter-select {
            padding: 8px 12px;
            border: 1px solid #e5e7eb;
            border-radius: 6px;
            background: #fff;
            font-size: 13px;
            cursor: pointer;
        }

        /* KPI Cards */
        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .kpi-card {
            background: #fff;
            border-radius: 12px;
            padding: 20px;
            border: 1px solid #e5e7eb;
            position: relative;
            transition: all 0.2s;
        }

        .kpi-card:hover {
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .kpi-header {
            display: flex;
            justify-content: space-between;
            align-items: start;
            margin-bottom: 12px;
        }

        .kpi-label {
            font-size: 13px;
            color: #6b7280;
            font-weight: 500;
        }

        .kpi-icon {
            width: 36px;
            height: 36px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
        }

        .kpi-icon.green { background: #d1fae5; }
        .kpi-icon.blue { background: #dbeafe; }
        .kpi-icon.orange { background: #fed7aa; }
        .kpi-icon.red { background: #fee2e2; }

        .kpi-value {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .kpi-target {
            font-size: 12px;
            color: #9ca3af;
            margin-bottom: 8px;
        }

        .kpi-delta {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 13px;
            font-weight: 600;
        }

        .kpi-delta.positive { color: #10b981; }
        .kpi-delta.negative { color: #ef4444; }
        .kpi-delta.neutral { color: #f59e0b; }

        .kpi-sparkline {
            margin-top: 12px;
            height: 40px;
        }

        .status-indicator {
            position: absolute;
            top: 12px;
            right: 12px;
            width: 8px;
            height: 8px;
            border-radius: 50%;
        }

        .status-green { background: #10b981; }
        .status-yellow { background: #f59e0b; }
        .status-red { background: #ef4444; }

        /* Charts Section */
        .charts-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        .chart-card {
            background: #fff;
            border-radius: 12px;
            padding: 24px;
            border: 1px solid #e5e7eb;
        }

        .chart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .chart-title {
            font-size: 16px;
            font-weight: 600;
        }

        .chart-subtitle {
            font-size: 12px;
            color: #9ca3af;
            margin-top: 4px;
        }

        .chart-controls {
            display: flex;
            gap: 8px;
        }

        .chart-btn {
            padding: 6px 12px;
            border: 1px solid #e5e7eb;
            background: #fff;
            border-radius: 6px;
            font-size: 12px;
            cursor: pointer;
        }

        .chart-btn.active {
            background: #10b981;
            color: white;
            border-color: #10b981;
        }

        .chart-container {
            position: relative;
            height: 280px;
        }

        /* Funnel */
        .funnel-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .funnel-stage {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .funnel-bar {
            flex: 1;
            height: 40px;
            background: linear-gradient(90deg, #10b981 0%, #34d399 100%);
            border-radius: 6px;
            display: flex;
            align-items: center;
            padding: 0 12px;
            color: white;
            font-size: 13px;
            font-weight: 600;
            position: relative;
        }

        .funnel-label {
            width: 120px;
            font-size: 13px;
            font-weight: 500;
        }

        .funnel-value {
            width: 80px;
            text-align: right;
            font-size: 13px;
            font-weight: 600;
        }

        .funnel-conversion {
            width: 60px;
            text-align: right;
            font-size: 12px;
            color: #10b981;
            font-weight: 600;
        }

        /* Table */
        .table-card {
            background: #fff;
            border-radius: 12px;
            padding: 24px;
            border: 1px solid #e5e7eb;
            margin-bottom: 30px;
            overflow-x: auto;
        }

        .data-table {
            width: 100%;
            border-collapse: collapse;
        }

        .data-table th {
            text-align: left;
            padding: 12px;
            font-size: 12px;
            text-transform: uppercase;
            color: #9ca3af;
            font-weight: 600;
            border-bottom: 2px solid #e5e7eb;
        }

        .data-table td {
            padding: 16px 12px;
            border-bottom: 1px solid #f3f4f6;
            font-size: 14px;
        }

        .data-table tr:hover {
            background: #f9fafb;
        }

        .badge {
            display: inline-block;
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 600;
        }

        .badge-green { background: #d1fae5; color: #065f46; }
        .badge-yellow { background: #fef3c7; color: #92400e; }
        .badge-red { background: #fee2e2; color: #991b1b; }

        /* Actions Section */
        .actions-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        .action-card {
            background: #fff;
            border-radius: 12px;
            padding: 24px;
            border: 1px solid #e5e7eb;
        }

        .action-item {
            display: flex;
            align-items: start;
            gap: 12px;
            padding: 12px 0;
            border-bottom: 1px solid #f3f4f6;
        }

        .action-item:last-child {
            border-bottom: none;
        }

        .action-priority {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            margin-top: 6px;
            flex-shrink: 0;
        }

        .priority-high { background: #ef4444; }
        .priority-medium { background: #f59e0b; }
        .priority-low { background: #10b981; }

        .action-content {
            flex: 1;
        }

        .action-title {
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 4px;
        }

        .action-meta {
            font-size: 12px;
            color: #9ca3af;
        }

        .action-status {
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 11px;
            font-weight: 600;
            background: #f3f4f6;
            color: #6b7280;
        }

        .action-status.new { background: #dbeafe; color: #1e40af; }
        .action-status.in-progress { background: #fef3c7; color: #92400e; }
        .action-status.done { background: #d1fae5; color: #065f46; }

        /* Calendar */
        .calendar-card {
            background: #fff;
            border-radius: 12px;
            padding: 24px;
            border: 1px solid #e5e7eb;
        }

        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 8px;
            margin-top: 20px;
        }

        .calendar-day {
            aspect-ratio: 1;
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 8px;
            font-size: 12px;
            position: relative;
            cursor: pointer;
        }

        .calendar-day:hover {
            background: #f9fafb;
        }

        .calendar-day.has-event {
            background: #ecfdf5;
            border-color: #10b981;
        }

        .calendar-day-number {
            font-weight: 600;
            margin-bottom: 4px;
        }

        .calendar-event {
            font-size: 10px;
            padding: 2px 4px;
            border-radius: 3px;
            margin-bottom: 2px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .event-main { background: #10b981; color: white; }
        .event-live { background: #3b82f6; color: white; }
        .event-workshop { background: #f59e0b; color: white; }

        /* Tooltip */
        .tooltip {
            position: relative;
            cursor: help;
        }

        .tooltip::after {
            content: attr(data-tooltip);
            position: absolute;
            bottom: 100%;
            left: 50%;
            transform: translateX(-50%);
            background: #1f2937;
            color: white;
            padding: 6px 10px;
            border-radius: 6px;
            font-size: 11px;
            white-space: nowrap;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s;
            z-index: 1000;
        }

        .tooltip:hover::after {
            opacity: 1;
        }

        /* Responsive */
        @media (max-width: 1200px) {
            .charts-grid,
            .actions-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 768px) {
            .sidebar {
                display: none;
            }
            .main-content {
                margin-left: 0;
            }
            .kpi-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }

        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }

        ::-webkit-scrollbar-thumb {
            background: #c1c1c1;
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: #a8a8a8;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Sidebar -->
        <aside class="sidebar">
            <div class="logo">
                <h2>📚 EduDashboard</h2>
            </div>
            
            <div class="nav-section">
                <div class="nav-title">Основное</div>
                <div class="nav-item active">
                    <span class="nav-icon">🏠</span>
                    <span>Главная</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">👥</span>
                    <span>Группы</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">📅</span>
                    <span>Встречи и оценки</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">🎯</span>
                    <span>Доп. активности</span>
                </div>
            </div>

            <div class="nav-section">
                <div class="nav-title">Участники</div>
                <div class="nav-item">
                    <span class="nav-icon">👤</span>
                    <span>Участники</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">📆</span>
                    <span>Расписание</span>
                </div>
            </div>

            <div class="nav-section">
                <div class="nav-title">Команда</div>
                <div class="nav-item">
                    <span class="nav-icon">👨‍🏫</span>
                    <span>Кураторы и наставники</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">📊</span>
                    <span>Качество данных</span>
                </div>
                <div class="nav-item">
                    <span class="nav-icon">📖</span>
                    <span>Методология</span>
                </div>
            </div>
        </aside>

        <!-- Main Content -->
        <main class="main-content">
            <!-- Header -->
            <div class="header">
                <h1 class="greeting">Доброе утро, Анна 👋</h1>
                <p class="subtitle">Вот ключевые показатели на сегодня. Обновлено: 24 декабря 2026, 09:15</p>
                
                <div class="header-controls">
                    <div class="period-selector">
                        <button class="period-btn">Сегодня</button>
                        <button class="period-btn">7 дней</button>
                        <button class="period-btn active">30 дней</button>
                        <button class="period-btn">Квартал</button>
                        <button class="period-btn">Год</button>
                    </div>
                    
                    <div class="filters">
                        <select class="filter-select">
                            <option>Все группы</option>
                            <option>Группа A</option>
                            <option>Группа B</option>
                            <option>Группа C</option>
                        </select>
                        <select class="filter-select">
                            <option>Все кураторы</option>
                            <option>Иван Петров</option>
                            <option>Мария Сидорова</option>
                        </select>
                        <select class="filter-select">
                            <option>Все треки</option>
                            <option>Разработка</option>
                            <option>Дизайн</option>
                            <option>Аналитика</option>
                        </select>
                    </div>
                </div>
            </div>

            <!-- KPI Cards -->
            <div class="kpi-grid">
                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Количество активных групп в текущем периоде">Активные группы</div>
                        <div class="kpi-icon green">👥</div>
                    </div>
                    <div class="kpi-value">6</div>
                    <div class="kpi-target">Цель: 8 групп</div>
                    <div class="kpi-delta neutral">
                        <span>—</span>
                        <span>0% к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Средняя посещаемость основных встреч">Посещаемость</div>
                        <div class="kpi-icon green">📊</div>
                    </div>
                    <div class="kpi-value">78%</div>
                    <div class="kpi-target">Цель: 80%</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+3% к прошлому периоду</span>
                    </div>
                    <div class="kpi-sparkline">
                        <canvas id="sparkline1"></canvas>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Средняя оценка встреч по 10-балльной шкале">Оценка встреч</div>
                        <div class="kpi-icon blue">⭐</div>
                    </div>
                    <div class="kpi-value">8.4</div>
                    <div class="kpi-target">Цель: 8.0</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+0.3 к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-yellow"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Доля участников, ответивших на опрос">Покрытие опросов</div>
                        <div class="kpi-icon orange">📝</div>
                    </div>
                    <div class="kpi-value">62%</div>
                    <div class="kpi-target">Цель: 70%</div>
                    <div class="kpi-delta negative">
                        <span>↓</span>
                        <span>-5% к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Net Promoter Score: % промоутеров - % критиков">NPS</div>
                        <div class="kpi-icon green">💚</div>
                    </div>
                    <div class="kpi-value">+42</div>
                    <div class="kpi-target">Цель: +50</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+8 к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Customer Satisfaction Score">CSAT</div>
                        <div class="kpi-icon green">😊</div>
                    </div>
                    <div class="kpi-value">4.3</div>
                    <div class="kpi-target">Цель: 4.0 / 5.0</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+0.2 к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-yellow"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Customer Effort Score (ниже = лучше)">CES</div>
                        <div class="kpi-icon orange">⚡</div>
                    </div>
                    <div class="kpi-value">2.8</div>
                    <div class="kpi-target">Цель: ≤ 2.5</div>
                    <div class="kpi-delta negative">
                        <span>↑</span>
                        <span>+0.3 (ухудшение)</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Сводный индекс удовлетворённости (0-100)">CSI</div>
                        <div class="kpi-icon green">📈</div>
                    </div>
                    <div class="kpi-value">76</div>
                    <div class="kpi-target">Цель: 80</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+4 к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Completion Rate: доля дошедших до завершения">COR</div>
                        <div class="kpi-icon green">✅</div>
                    </div>
                    <div class="kpi-value">85%</div>
                    <div class="kpi-target">Цель: 80%</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+5% к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-green"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Success Rate: доля выполнивших критерий успеха">Success Rate</div>
                        <div class="kpi-icon green">🎯</div>
                    </div>
                    <div class="kpi-value">72%</div>
                    <div class="kpi-target">Цель: 70%</div>
                    <div class="kpi-delta positive">
                        <span>↑</span>
                        <span>+7% к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-red"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Группы с посещаемостью < 60% или оценкой < 7.0">Группы в риске</div>
                        <div class="kpi-icon red">⚠️</div>
                    </div>
                    <div class="kpi-value">2</div>
                    <div class="kpi-target">Цель: 0</div>
                    <div class="kpi-delta negative">
                        <span>↑</span>
                        <span>+1 к прошлому периоду</span>
                    </div>
                </div>

                <div class="kpi-card">
                    <div class="status-indicator status-yellow"></div>
                    <div class="kpi-header">
                        <div class="kpi-label tooltip" data-tooltip="Участники без контакта > 14 дней">Участники без контакта</div>
                        <div class="kpi-icon orange">🔔</div>
                    </div>
                    <div class="kpi-value">12</div>
                    <div class="kpi-target">Цель: < 5</div>
                    <div class="kpi-delta negative">
                        <span>↑</span>
                        <span>+4 к прошлому периоду</span>
                    </div>
                </div>
            </div>

            <!-- Charts Row -->
            <div class="charts-grid">
                <div class="chart-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Динамика посещаемости</div>
                            <div class="chart-subtitle">Основные встречи по неделям</div>
                        </div>
                        <div class="chart-controls">
                            <button class="chart-btn active">Посещаемость %</button>
                            <button class="chart-btn">Количество</button>
                            <button class="chart-btn">Оценки</button>
                        </div>
                    </div>
                    <div class="chart-container">
                        <canvas id="attendanceChart"></canvas>
                    </div>
                </div>

                <div class="chart-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Воронка этапов</div>
                            <div class="chart-subtitle">Конверсия и отвал</div>
                        </div>
                    </div>
                    <div class="funnel-container">
                        <div class="funnel-stage">
                            <div class="funnel-label">Старт</div>
                            <div class="funnel-bar" style="width: 100%;">180</div>
                            <div class="funnel-value">100%</div>
                            <div class="funnel-conversion">—</div>
                        </div>
                        <div class="funnel-stage">
                            <div class="funnel-label">Встреча 1.1</div>
                            <div class="funnel-bar" style="width: 85%;">153</div>
                            <div class="funnel-value">85%</div>
                            <div class="funnel-conversion">-15%</div>
                        </div>
                        <div class="funnel-stage">
                            <div class="funnel-label">Встреча 1.2</div>
                            <div class="funnel-bar" style="width: 78%;">140</div>
                            <div class="funnel-value">78%</div>
                            <div class="funnel-conversion">-8%</div>
                        </div>
                        <div class="funnel-stage">
                            <div class="funnel-label">Встреча 1.3</div>
                            <div class="funnel-bar" style="width: 72%;">130</div>
                            <div class="funnel-value">72%</div>
                            <div class="funnel-conversion">-7%</div>
                        </div>
                        <div class="funnel-stage">
                            <div class="funnel-label">Встреча 1.4</div>
                            <div class="funnel-bar" style="width: 68%;">122</div>
                            <div class="funnel-value">68%</div>
                            <div class="funnel-conversion">-6%</div>
                        </div>
                        <div class="funnel-stage">
                            <div class="funnel-label">Завершение</div>
                            <div class="funnel-bar" style="width: 65%; background: linear-gradient(90deg, #059669 0%, #10b981 100%);">117</div>
                            <div class="funnel-value">65%</div>
                            <div class="funnel-conversion">-5%</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Causes and Details -->
            <div class="charts-grid">
                <div class="chart-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Драйверы изменений</div>
                            <div class="chart-subtitle">Что повлияло на посещаемость</div>
                        </div>
                    </div>
                    <div style="padding: 20px 0;">
                        <div style="margin-bottom: 16px;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                                <span style="font-size: 13px; font-weight: 500;">Пропуски встречи 1.4 (Группа C)</span>
                                <span style="font-size: 13px; color: #ef4444; font-weight: 600;">-12 п.п.</span>
                            </div>
                            <div style="height: 8px; background: #fee2e2; border-radius: 4px; overflow: hidden;">
                                <div style="width: 60%; height: 100%; background: #ef4444;"></div>
                            </div>
                        </div>
                        <div style="margin-bottom: 16px;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                                <span style="font-size: 13px; font-weight: 500;">Отмена мероприятия (праздники)</span>
                                <span style="font-size: 13px; color: #ef4444; font-weight: 600;">-8 п.п.</span>
                            </div>
                            <div style="height: 8px; background: #fee2e2; border-radius: 4px; overflow: hidden;">
                                <div style="width: 40%; height: 100%; background: #ef4444;"></div>
                            </div>
                        </div>
                        <div style="margin-bottom: 16px;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                                <span style="font-size: 13px; font-weight: 500;">Низкая регистрация на эфир</span>
                                <span style="font-size: 13px; color: #ef4444; font-weight: 600;">-5 п.п.</span>
                            </div>
                            <div style="height: 8px; background: #fee2e2; border-radius: 4px; overflow: hidden;">
                                <div style="width: 25%; height: 100%; background: #ef4444;"></div>
                            </div>
                        </div>
                        <div style="margin-bottom: 16px;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                                <span style="font-size: 13px; font-weight: 500;">Улучшение напоминаний (Группа A)</span>
                                <span style="font-size: 13px; color: #10b981; font-weight: 600;">+6 п.п.</span>
                            </div>
                            <div style="height: 8px; background: #d1fae5; border-radius: 4px; overflow: hidden;">
                                <div style="width: 30%; height: 100%; background: #10b981;"></div>
                            </div>
                        </div>
                        <div style="margin-bottom: 16px;">
                            <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                                <span style="font-size: 13px; font-weight: 500;">Перенос на удобное время (Группа B)</span>
                                <span style="font-size: 13px; color: #10b981; font-weight: 600;">+4 п.п.</span>
                            </div>
                            <div style="height: 8px; background: #d1fae5; border-radius: 4px; overflow: hidden;">
                                <div style="width: 20%; height: 100%; background: #10b981;"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="chart-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Heatmap: Группа × Встреча</div>
                            <div class="chart-subtitle">Посещаемость по группам</div>
                        </div>
                    </div>
                    <div style="padding: 20px 0;">
                        <div style="display: grid; grid-template-columns: 80px repeat(4, 1fr); gap: 8px; margin-bottom: 8px;">
                            <div></div>
                            <div style="text-align: center; font-size: 11px; color: #9ca3af;">1.1</div>
                            <div style="text-align: center; font-size: 11px; color: #9ca3af;">1.2</div>
                            <div style="text-align: center; font-size: 11px; color: #9ca3af;">1.3</div>
                            <div style="text-align: center; font-size: 11px; color: #9ca3af;">1.4</div>
                        </div>
                        <div style="display: grid; grid-template-columns: 80px repeat(4, 1fr); gap: 8px; margin-bottom: 8px;">
                            <div style="font-size: 12px; font-weight: 500;">Группа A</div>
                            <div style="background: #10b981; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">92%</div>
                            <div style="background: #10b981; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">88%</div>
                            <div style="background: #34d399; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">85%</div>
                            <div style="background: #34d399; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">82%</div>
                        </div>
                        <div style="display: grid; grid-template-columns: 80px repeat(4, 1fr); gap: 8px; margin-bottom: 8px;">
                            <div style="font-size: 12px; font-weight: 500;">Группа B</div>
                            <div style="background: #10b981; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">85%</div>
                            <div style="background: #34d399; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">80%</div>
                            <div style="background: #6ee7b7; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">75%</div>
                            <div style="background: #6ee7b7; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">78%</div>
                        </div>
                        <div style="display: grid; grid-template-columns: 80px repeat(4, 1fr); gap: 8px; margin-bottom: 8px;">
                            <div style="font-size: 12px; font-weight: 500;">Группа C</div>
                            <div style="background: #f59e0b; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">70%</div>
                            <div style="background: #f59e0b; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">65%</div>
                            <div style="background: #ef4444; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">58%</div>
                            <div style="background: #ef4444; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">52%</div>
                        </div>
                        <div style="display: grid; grid-template-columns: 80px repeat(4, 1fr); gap: 8px;">
                            <div style="font-size: 12px; font-weight: 500;">Группа D</div>
                            <div style="background: #34d399; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">80%</div>
                            <div style="background: #34d399; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">78%</div>
                            <div style="background: #6ee7b7; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">75%</div>
                            <div style="background: #6ee7b7; height: 40px; border-radius: 4px; display: flex; align-items: center; justify-content: center; color: white; font-size: 11px;">72%</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Detail Table -->
            <div class="table-card">
                <div class="chart-header">
                    <div>
                        <div class="chart-title">Детализация по группам</div>
                        <div class="chart-subtitle">Кликните на строку для drill-down</div>
                    </div>
                    <div class="chart-controls">
                        <button class="chart-btn">Экспорт</button>
                        <button class="chart-btn">Фильтры</button>
                    </div>
                </div>
                <table class="data-table">
                    <thead>
                        <tr>
                            <th>Группа</th>
                            <th>Куратор</th>
                            <th>Численность</th>
                            <th>Посещаемость</th>
                            <th>Оценка</th>
                            <th>COR</th>
                            <th>Участники в риске</th>
                            <th>Статус</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>Группа A</strong><br><span style="font-size: 12px; color: #9ca3af;">Разработка</span></td>
                            <td>Иван Петров</td>
                            <td>32</td>
                            <td>87%</td>
                            <td>8.9</td>
                            <td>92%</td>
                            <td>2</td>
                            <td><span class="badge badge-green">Норма</span></td>
                        </tr>
                        <tr>
                            <td><strong>Группа B</strong><br><span style="font-size: 12px; color: #9ca3af;">Дизайн</span></td>
                            <td>Мария Сидорова</td>
                            <td>28</td>
                            <td>80%</td>
                            <td>8.2</td>
                            <td>85%</td>
                            <td>4</td>
                            <td><span class="badge badge-green">Норма</span></td>
                        </tr>
                        <tr>
                            <td><strong>Группа C</strong><br><span style="font-size: 12px; color: #9ca3af;">Аналитика</span></td>
                            <td>Алексей Иванов</td>
                            <td>30</td>
                            <td style="color: #ef4444; font-weight: 600;">61%</td>
                            <td style="color: #ef4444; font-weight: 600;">6.8</td>
                            <td>68%</td>
                            <td style="color: #ef4444; font-weight: 600;">12</td>
                            <td><span class="badge badge-red">Риск</span></td>
                        </tr>
                        <tr>
                            <td><strong>Группа D</strong><br><span style="font-size: 12px; color: #9ca3af;">Разработка</span></td>
                            <td>Елена Козлова</td>
                            <td>26</td>
                            <td>76%</td>
                            <td>7.9</td>
                            <td>78%</td>
                            <td>6</td>
                            <td><span class="badge badge-yellow">Внимание</span></td>
                        </tr>
                        <tr>
                            <td><strong>Группа E</strong><br><span style="font-size: 12px; color: #9ca3af;">Дизайн</span></td>
                            <td>Дмитрий Смирнов</td>
                            <td>34</td>
                            <td>82%</td>
                            <td>8.5</td>
                            <td>88%</td>
                            <td>3</td>
                            <td><span class="badge badge-green">Норма</span></td>
                        </tr>
                        <tr>
                            <td><strong>Группа F</strong><br><span style="font-size: 12px; color: #9ca3af;">Аналитика</span></td>
                            <td>Ольга Новикова</td>
                            <td>30</td>
                            <td style="color: #f59e0b; font-weight: 600;">68%</td>
                            <td>7.5</td>
                            <td>75%</td>
                            <td style="color: #f59e0b; font-weight: 600;">8</td>
                            <td><span class="badge badge-yellow">Внимание</span></td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Actions Section -->
            <div class="actions-grid">
                <div class="action-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Риски и действия</div>
                            <div class="chart-subtitle">Требуют внимания сегодня</div>
                        </div>
                    </div>
                    
                    <div class="action-item">
                        <div class="action-priority priority-high"></div>
                        <div class="action-content">
                            <div class="action-title">Связаться с Группой C</div>
                            <div class="action-meta">Посещаемость упала до 52%. Ответственный: Алексей Иванов. Срок: сегодня</div>
                        </div>
                        <span class="action-status new">Новая</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-high"></div>
                        <div class="action-content">
                            <div class="action-title">12 участников без контакта > 14 дней</div>
                            <div class="action-meta">Распределить по кураторам для звонка. Срок: 2 дня</div>
                        </div>
                        <span class="action-status in-progress">В работе</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-medium"></div>
                        <div class="action-content">
                            <div class="action-title">Перераспределить нагрузку куратора</div>
                            <div class="action-meta">Алексей Иванов: 8 групп (норма 5). Передать 2 группы. Срок: неделя</div>
                        </div>
                        <span class="action-status new">Новая</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-medium"></div>
                        <div class="action-content">
                            <div class="action-title">Разобрать пропуски встречи 1.4</div>
                            <div class="action-meta">Группа C: 14 пропусков без уважительной причины. Срок: 3 дня</div>
                        </div>
                        <span class="action-status new">Новая</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-low"></div>
                        <div class="action-content">
                            <div class="action-title">Улучшить покрытие опросов</div>
                            <div class="action-meta">Текущее: 62%, цель: 70%. Добавить напоминания. Срок: 2 недели</div>
                        </div>
                        <span class="action-status in-progress">В работе</span>
                    </div>
                </div>

                <div class="action-card">
                    <div class="chart-header">
                        <div>
                            <div class="chart-title">Рекомендуемые эксперименты</div>
                            <div class="chart-subtitle">Гипотезы для проверки</div>
                        </div>
                    </div>
                    
                    <div class="action-item">
                        <div class="action-priority priority-medium"></div>
                        <div class="action-content">
                            <div class="action-title">Тест: SMS-напоминания vs Email</div>
                            <div class="action-meta">Гипотеза: SMS увеличит посещаемость на 10%. Группа: A и B. Срок: 1 месяц</div>
                        </div>
                        <span class="action-status new">Запустить</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-medium"></div>
                        <div class="action-content">
                            <div class="action-title">Упростить онбординг для новых участников</div>
                            <div class="action-meta">Гипотеза: сократит отвал на старте на 15%. Группа: все новые. Срок: 2 месяца</div>
                        </div>
                        <span class="action-status new">Запустить</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-low"></div>
                        <div class="action-content">
                            <div class="action-title">Геймификация посещаемости</div>
                            <div class="action-meta">Гипотеза: бейджи за 100% посещаемость увеличат engagement. Группа: D. Срок: 3 месяца</div>
                        </div>
                        <span class="action-status new">Запустить</span>
                    </div>

                    <div class="action-item">
                        <div class="action-priority priority-low"></div>
                        <div class="action-content">
                            <div class="action-title">Перенос встреч на вечер</div>
                            <div class="action-meta">Гипотеза: увеличит посещаемость работающих участников на 20%. Группа: E. Срок: 1 месяц</div>
                        </div>
                        <span class="action-status new">Запустить</span>
                    </div>
                </div>
            </div>

            <!-- Calendar -->
            <div class="calendar-card">
                <div class="chart-header">
                    <div>
                        <div class="chart-title">Расписание мероприятий — Декабрь 2026</div>
                        <div class="chart-subtitle">Цветовая кодировка: 🟢 Основные | 🔵 Эфиры | 🟡 Воркшопы</div>
                    </div>
                    <div class="chart-controls">
                        <button class="chart-btn">← Назад</button>
                        <button class="chart-btn active">Декабрь</button>
                        <button class="chart-btn">Вперёд →</button>
                    </div>
                </div>

                <div style="display: grid; grid-template-columns: repeat(7, 1fr); gap: 8px; margin-bottom: 8px;">
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Пн</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Вт</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Ср</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Чт</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Пт</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Сб</div>
                    <div style="text-align: center; font-size: 12px; font-weight: 600; color: #9ca3af;">Вс</div>
                </div>

                <div class="calendar-grid">
                    <div class="calendar-day">
                        <div class="calendar-day-number">1</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">2</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">3</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">4</div>
                        <div class="calendar-event event-main">Гр.A: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">5</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">6</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">7</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">8</div>
                        <div class="calendar-event event-live">Эфир: IT</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">9</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">10</div>
                        <div class="calendar-event event-main">Гр.B: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">11</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">12</div>
                        <div class="calendar-event event-workshop">Воркшоп</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">13</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">14</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">15</div>
                        <div class="calendar-event event-main">Гр.C: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">16</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">17</div>
                        <div class="calendar-event event-live">Эфир: Design</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">18</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">19</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">20</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">21</div>
                        <div class="calendar-event event-main">Гр.D: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">22</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">23</div>
                        <div class="calendar-event event-workshop">Воркшоп 2</div>
                    </div>
                    <div class="calendar-day has-event" style="background: #fef3c7; border-color: #f59e0b;">
                        <div class="calendar-day-number">24</div>
                        <div class="calendar-event event-main">Гр.E: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">25</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">26</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">27</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">28</div>
                        <div class="calendar-event event-main">Гр.F: 1.4</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">29</div>
                    </div>
                    <div class="calendar-day has-event">
                        <div class="calendar-day-number">30</div>
                        <div class="calendar-event event-live">Эфир: Analytics</div>
                    </div>
                    <div class="calendar-day">
                        <div class="calendar-day-number">31</div>
                    </div>
                </div>

                <div style="margin-top: 24px; padding-top: 20px; border-top: 1px solid #e5e7eb;">
                    <div style="font-size: 14px; font-weight: 600; margin-bottom: 12px;">Ближайшие мероприятия</div>
                    <div style="display: flex; flex-direction: column; gap: 8px;">
                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #f9fafb; border-radius: 8px;">
                            <div>
                                <div style="font-size: 13px; font-weight: 600;">Группа E: Встреча 1.4</div>
                                <div style="font-size: 12px; color: #9ca3af;">Сегодня, 18:00 | Куратор: Дмитрий Смирнов</div>
                            </div>
                            <span class="badge badge-green">Подтверждено</span>
                        </div>
                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #f9fafb; border-radius: 8px;">
                            <div>
                                <div style="font-size: 13px; font-weight: 600;">Эфир: Аналитика данных</div>
                                <div style="font-size: 12px; color: #9ca3af;">30 декабря, 19:00 | Регистрация: 45/60</div>
                            </div>
                            <span class="badge badge-yellow">75% регистрация</span>
                        </div>
                        <div style="display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #f9fafb; border-radius: 8px;">
                            <div>
                                <div style="font-size: 13px; font-weight: 600;">Группа F: Встреча 1.4</div>
                                <div style="font-size: 12px; color: #9ca3af;">28 декабря, 17:00 | Куратор: Ольга Новикова</div>
                            </div>
                            <span class="badge badge-green">Подтверждено</span>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        // Sparkline chart
        const sparklineCtx = document.getElementById('sparkline1').getContext('2d');
        new Chart(sparklineCtx, {
            type: 'line',
            data: {
                labels: ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10'],
                datasets: [{
                    data: [72, 74, 73, 75, 76, 75, 77, 76, 78, 78],
                    borderColor: '#10b981',
                    backgroundColor: 'rgba(16, 185, 129, 0.1)',
                    borderWidth: 2,
                    fill: true,
                    tension: 0.4,
                    pointRadius: 0
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false }
                },
                scales: {
                    x: { display: false },
                    y: { display: false }
                }
            }
        });

        // Attendance chart
        const attendanceCtx = document.getElementById('attendanceChart').getContext('2d');
        new Chart(attendanceCtx, {
            type: 'line',
            data: {
                labels: ['Нед 1', 'Нед 2', 'Нед 3', 'Нед 4', 'Нед 5', 'Нед 6', 'Нед 7', 'Нед 8', 'Нед 9', 'Нед 10', 'Нед 11', 'Нед 12'],
                datasets: [
                    {
                        label: 'Группа A',
                        data: [90, 88, 92, 85, 87, 90, 88, 91, 89, 92, 88, 87],
                        borderColor: '#10b981',
                        backgroundColor: 'rgba(16, 185, 129, 0.1)',
                        borderWidth: 2,
                        tension: 0.4,
                        pointRadius: 3
                    },
                    {
                        label: 'Группа B',
                        data: [82, 80, 83, 78, 81, 79, 82, 80, 81, 83, 80, 80],
                        borderColor: '#3b82f6',
                        backgroundColor: 'rgba(59, 130, 246, 0.1)',
                        borderWidth: 2,
                        tension: 0.4,
                        pointRadius: 3
                    },
                    {
                        label: 'Группа C',
                        data: [75, 72, 70, 68, 65, 62, 60, 58, 61, 59, 57, 52],
                        borderColor: '#ef4444',
                        backgroundColor: 'rgba(239, 68, 68, 0.1)',
                        borderWidth: 2,
                        tension: 0.4,
                        pointRadius: 3
                    },
                    {
                        label: 'Целевое значение',
                        data: [80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80],
                        borderColor: '#f59e0b',
                        borderWidth: 2,
                        borderDash: [5, 5],
                        pointRadius: 0,
                        fill: false
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            usePointStyle: true,
                            padding: 20
                        }
                    },
                    annotation: {
                        annotations: {
                            line1: {
                                type: 'line',
                                yMin: 80,
                                yMax: 80,
                                borderColor: '#f59e0b',
                                borderWidth: 2,
                                borderDash: [5, 5]
                            }
                        }
                    }
                },
                scales: {
                    y: {
                        beginAtZero: false,
                        min: 40,
                        max: 100,
                        ticks: {
                            callback: function(value) {
                                return value + '%';
                            }
                        }
                    }
                }
            }
        });

        // Period selector interaction
        document.querySelectorAll('.period-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                document.querySelectorAll('.period-btn').forEach(b => b.classList.remove('active'));
                this.classList.add('active');
            });
        });

        // Chart controls interaction
        document.querySelectorAll('.chart-controls .chart-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                const parent = this.parentElement;
                parent.querySelectorAll('.chart-btn').forEach(b => b.classList.remove('active'));
                this.classList.add('active');
            });
        });

        // Nav item interaction
        document.querySelectorAll('.nav-item').forEach(item => {
            item.addEventListener('click', function() {
                document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
                this.classList.add('active');
            });
        });
    </script>
</body>
</html>
