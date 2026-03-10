<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elite Habit Tracker 2026</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root { --main-color: #000000; }
        
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f4f7f9; margin: 0; padding: 20px; transition: 0.3s; color: #333; }
        
        /* Header & Navigation */
        .banner { background: black; color: white; text-align: center; padding: 15px; font-size: 2rem; font-weight: bold; letter-spacing: 2px; margin-bottom: 20px; border-radius: 4px; }
        .nav-container { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 20px; justify-content: center; }
        .month-btn { padding: 8px 14px; border: 1px solid #ccc; background: white; cursor: pointer; font-size: 0.8rem; border-radius: 4px; font-weight: bold; transition: 0.2s; }
        .month-btn.active { background: var(--main-color); color: white; border-color: var(--main-color); }

        /* Main Tracker Table */
        .app-container { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); overflow-x: auto; margin-bottom: 20px; }
        .stats-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid var(--main-color); margin-bottom: 15px; padding-bottom: 10px; }
        .grade-badge { background: var(--main-color); color: #fff; padding: 5px 18px; border-radius: 20px; font-weight: bold; font-size: 1.1rem; }

        table { width: 100%; border-collapse: collapse; min-width: 800px; }
        th, td { border: 1px solid #e0e0e0; padding: 10px; text-align: center; font-size: 0.75rem; }
        th { background: #f9fafb; color: #666; }
        .habit-name { text-align: left; width: 200px; font-weight: 700; background: #fff; position: sticky; left: 0; z-index: 1; border-right: 2px solid #eee; }
        
        /* Inputs & Progress */
        input[type="checkbox"] { cursor: pointer; width: 17px; height: 17px; accent-color: var(--main-color); }
        .progress-bg { background: #eee; width: 60px; height: 8px; border-radius: 10px; display: inline-block; overflow: hidden; vertical-align: middle; }
        .progress-fill { background: var(--main-color); height: 100%; width: 0%; transition: 0.4s ease; }
        .footer-row { background: #f8fff9; font-weight: bold; }

        /* Dashboard Bottom Section */
        .dashboard-grid { display: grid; grid-template-columns: 1.5fr 1fr 0.8fr; gap: 20px; }
        .card { background: white; padding: 15px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
        .chart-wrapper { position: relative; height: 200px; width: 100%; }
        
        /* Achievement Icons */
        .trophy-list { display: flex; gap: 15px; justify-content: center; margin-top: 15px; }
        .trophy { font-size: 2.2rem; filter: grayscale(1); opacity: 0.2; transition: 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); cursor: help; }
        .trophy.unlocked { filter: grayscale(0); opacity: 1; transform: scale(1.1); }
        
        .color-input { width: 100%; height: 40px; cursor: pointer; border: 2px solid #eee; border-radius: 4px; background: none; }
        .reset-btn { margin-top: 15px; width: 100%; cursor: pointer; font-size: 0.7rem; color: #ff4d4d; border: 1px solid #ff4d4d; background: transparent; padding: 8px; border-radius: 4px; }
        .reset-btn:hover { background: #ff4d4d; color: white; }

        @media (max-width: 900px) { .dashboard-grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

    <div class="banner">2026 HABIT ARCHITECT</div>

    <div class="nav-container" id="monthNav"></div>

    <div class="app-container">
        <div class="stats-header">
            <h2 id="currentMonthLabel" style="margin:0; letter-spacing: 1px;">JANUARY</h2>
            <div>EFFICIENCY GRADE: <span id="monthlyGrade" class="grade-badge">-</span></div>
        </div>
        <table id="trackerTable">
            <thead><tr id="headRow"></tr></thead>
            <tbody id="habitBody"></tbody>
            <tfoot><tr class="footer-row" id="footRow"></tr></tfoot>
        </table>
    </div>

    <div class="dashboard-grid">
        <div class="card">
            <h4 style="margin:0 0 10px 0; color: #888; font-size: 0.8rem;">PERFORMANCE TREND</h4>
            <div class="chart-wrapper">
                <canvas id="performanceChart"></canvas>
            </div>
        </div>

        <div class="card" style="text-align: center;">
            <h4 style="margin:0 0 10px 0; color: #888; font-size: 0.8rem;">TROPHY CASE</h4>
            <div class="trophy-list">
                <span id="t-7" class="trophy" title="7-Day Streak (🌱)">🌱</span>
                <span id="t-15" class="trophy" title="15-Day Streak (🔥)">🔥</span>
                <span id="t-30" class="trophy" title="Monthly Mastery (👑)">👑</span>
                <span id="t-perfect" class="trophy" title="Perfect Score (💎)">💎</span>
            </div>
            <p id="streakText" style="font-size: 0.8rem; margin-top: 15px; color: #666;">Current best streak: 0 days</p>
        </div>

        <div class="card">
            <h4 style="margin:0 0 10px 0; color: #888; font-size: 0.8rem;">CUSTOMIZE</h4>
            <label style="font-size: 0.75rem; font-weight: bold;">Theme Color:</label>
            <input type="color" id="themePicker" class="color-input" onchange="updateTheme(this.value)">
            <button class="reset-btn" onclick="confirmReset()">WIPE ALL DATA</button>
        </div>
    </div>

    <script>
        const months = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
        const habits = ["WAKE UP AT 5 AM", "STUDY 5:30-7:00", "NO ❌", "DAILY BATH", "NO JUNK", "STUDY 3H NIGHT"];
        let currentMonth = "January";
        let performanceChart;
        let storageData = JSON.parse(localStorage.getItem('habitData_Final')) || {};

        // Theme Initialization
        const savedColor = localStorage.getItem('habitTheme') || '#000000';
        document.documentElement.style.setProperty('--main-color', savedColor);
        document.getElementById('themePicker').value = savedColor;

        function updateTheme(color) {
            document.documentElement.style.setProperty('--main-color', color);
            localStorage.setItem('habitTheme', color);
            if(performanceChart) {
                performanceChart.data.datasets[0].borderColor = color;
                performanceChart.data.datasets[0].pointBackgroundColor = color;
                performanceChart.update();
            }
        }

        function initNav() {
            const nav = document.getElementById('monthNav');
            months.forEach(m => {
                const btn = document.createElement('button');
                btn.className = `month-btn ${m === currentMonth ? 'active' : ''}`;
                btn.innerText = m.toUpperCase();
                btn.onclick = (e) => {
                    currentMonth = m;
                    document.querySelectorAll('.month-btn').forEach(b => b.classList.remove('active'));
                    e.target.classList.add('active');
                    document.getElementById('currentMonthLabel').innerText = m.toUpperCase();
                    renderTracker();
                };
                nav.appendChild(btn);
            });
        }

        function renderTracker() {
            const days = new Date(2026, months.indexOf(currentMonth) + 1, 0).getDate();
            const headRow = document.getElementById('headRow');
            const habitBody = document.getElementById('habitBody');
            const footRow = document.getElementById('footRow');

            headRow.innerHTML = '<th class="habit-name">HABITS</th>';
            for(let d=1; d<=days; d++) headRow.innerHTML += `<th>${d}</th>`;
            headRow.innerHTML += '<th>COUNT</th><th>%</th>';

            habitBody.innerHTML = '';
            habits.forEach(habit => {
                let rowHtml = `<td class="habit-name">${habit}</td>`;
                for(let d=1; d<=days; d++) {
                    const checked = storageData[currentMonth]?.[habit]?.[d] ? 'checked' : '';
                    rowHtml += `<td><input type="checkbox" onchange="save('${habit}', ${d}, this.checked)" ${checked}></td>`;
                }
                rowHtml += `<td class="row-count">0</td><td><div class="progress-bg"><div class="progress-fill"></div></div></td>`;
                const tr = document.createElement('tr'); tr.innerHTML = rowHtml;
                habitBody.appendChild(tr);
            });

            footRow.innerHTML = '<td class="habit-name">DAILY TOTAL</td>';
            for(let d=1; d<=days; d++) footRow.innerHTML += `<td id="sum-${d}">0</td>`;
            footRow.innerHTML += '<td colspan="2"></td>';

            calculate();
        }

        function save(habit, day, status) {
            if (!storageData[currentMonth]) storageData[currentMonth] = {};
            if (!storageData[currentMonth][habit]) storageData[currentMonth][habit] = {};
            storageData[currentMonth][habit][day] = status;
            localStorage.setItem('habitData_Final', JSON.stringify(storageData));
            calculate();
        }

        function calculate() {
            const days = new Date(2026, months.indexOf(currentMonth) + 1, 0).getDate();
            const dailyData = [];
            let totalDone = 0;
            let maxStreak = 0; let currentStreak = 0;

            // Row Updates
            document.querySelectorAll('#habitBody tr').forEach(row => {
                const checks = row.querySelectorAll('input:checked').length;
                totalDone += checks;
                row.querySelector('.row-count').innerText = checks;
                row.querySelector('.progress-fill').style.width = ((checks / days) * 100) + '%';
            });

            // Column Updates & Streak Logic
            for(let d=1; d<=days; d++) {
                let dayCount = 0;
                habits.forEach(h => { if(storageData[currentMonth]?.[h]?.[d]) dayCount++; });
                document.getElementById(`sum-${d}`).innerText = dayCount;
                dailyData.push(dayCount);
                
                if(dayCount > 0) { currentStreak++; if(currentStreak > maxStreak) maxStreak = currentStreak; }
                else { currentStreak = 0; }
            }

            // Grade & Achievement Updates
            const score = (totalDone / (days * habits.length)) * 100;
            let g = 'F'; 
            if(score > 85) g = 'A+'; else if(score > 70) g = 'A'; else if(score > 50) g = 'B'; else if(score > 30) g = 'C';
            document.getElementById('monthlyGrade').innerText = g;
            document.getElementById('streakText').innerText = `Current best streak: ${maxStreak} days`;

            updateAchievements(maxStreak, score === 100);
            updateChart(dailyData, days);
        }

        function updateAchievements(streak, perfect) {
            const trophies = document.querySelectorAll('.trophy');
            trophies.forEach(t => t.classList.remove('unlocked'));
            if(streak >= 7) document.getElementById('t-7').classList.add('unlocked');
            if(streak >= 15) document.getElementById('t-15').classList.add('unlocked');
            if(streak >= 30) document.getElementById('t-30').classList.add('unlocked');
            if(perfect) document.getElementById('t-perfect').classList.add('unlocked');
        }

        function updateChart(data, totalDays) {
            const labels = Array.from({length: totalDays}, (_, i) => i + 1);
            const color = document.documentElement.style.getPropertyValue('--main-color');
            if (performanceChart) {
                performanceChart.data.labels = labels;
                performanceChart.data.datasets[0].data = data;
                performanceChart.data.datasets[0].borderColor = color;
                performanceChart.update();
            } else {
                performanceChart = new Chart(document.getElementById('performanceChart'), {
                    type: 'line',
                    data: {
                        labels: labels,
                        datasets: [{
                            data: data, borderColor: color, borderWidth: 2, fill: true,
                            backgroundColor: 'rgba(0,0,0,0.02)', tension: 0.4, pointRadius: 2
                        }]
                    },
                    options: {
                        responsive: true, maintainAspectRatio: false,
                        scales: { y: { beginAtZero: true, max: habits.length, ticks: { stepSize: 1 } }, x: { grid: { display: false } } },
                        plugins: { legend: { display: false } }
                    }
                });
            }
        }

        function confirmReset() {
            if(confirm("Are you sure? This will delete all habits and streaks forever.")) {
                localStorage.clear();
                location.reload();
            }
        }

        initNav();
        renderTracker();
    </script>
</body>
</html>
