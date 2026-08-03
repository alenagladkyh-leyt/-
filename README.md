[deepseel_index.html.html](https://github.com/user-attachments/files/30675965/deepseel_index.html.html)
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Математична пригода 🌟</title>
    <style>
        /* === Загальні стилі === */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Comic Sans MS', 'Chalkboard SE', 'Segoe UI', cursive, sans-serif;
            background: linear-gradient(145deg, #fde9f0 0%, #fff4e6 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            margin: 0;
        }

        .game-wrapper {
            width: 100%;
            max-width: 720px;
            background: rgba(255, 255, 255, 0.70);
            backdrop-filter: blur(8px);
            border-radius: 56px 56px 48px 48px;
            padding: 16px 24px 32px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08), 0 8px 16px rgba(255, 180, 200, 0.20);
            border: 2px solid rgba(255, 255, 255, 0.6);
            transition: all 0.2s;
            position: relative;
        }

        /* === Верхній напис (канал + проект) === */
        .brand-header {
            text-align: center;
            font-size: 16px;
            font-weight: 500;
            color: #b08a9c;
            background: rgba(255, 240, 245, 0.6);
            padding: 6px 12px;
            border-radius: 40px;
            margin-bottom: 10px;
            letter-spacing: 0.3px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 200, 215, 0.3);
            line-height: 1.3;
            word-break: break-word;
        }

        .brand-header a {
            color: #b08a9c;
            text-decoration: none;
            font-weight: 600;
            border-bottom: 1px dashed #dbbcc8;
        }

        .brand-header a:hover {
            color: #ff7b9c;
            border-bottom-color: #ff7b9c;
        }

        .brand-header .project {
            color: #ff7b9c;
            font-weight: 700;
        }

        /* === Екрани === */
        .screen {
            display: none;
            flex-direction: column;
            align-items: center;
            width: 100%;
        }

        .screen.active {
            display: flex;
        }

        /* === Привітальний екран === */
        .welcome-title {
            font-size: 44px;
            font-weight: 700;
            color: #ff7b9c;
            text-shadow: 0 4px 0 #ffb3c6, 0 8px 20px rgba(255, 120, 160, 0.25);
            margin-top: 4px;
            margin-bottom: 6px;
            letter-spacing: 1px;
            text-align: center;
            line-height: 1.2;
        }

        .welcome-sub {
            font-size: 28px;
            color: #9b7b8c;
            font-weight: 500;
            margin-bottom: 6px;
            text-align: center;
        }

        .welcome-emoji-row {
            font-size: 68px;
            line-height: 1.4;
            margin: 10px 0 8px;
            letter-spacing: 10px;
        }

        .welcome-desc {
            font-size: 22px;
            color: #5d4a5a;
            background: rgba(255, 215, 215, 0.30);
            padding: 16px 24px;
            border-radius: 60px;
            margin: 6px 0 16px;
            text-align: center;
            border: 2px dashed #ffb3c6;
        }

        .btn-start {
            background: linear-gradient(145deg, #ff8fab, #ff6b8a);
            border: none;
            border-radius: 80px;
            padding: 20px 56px;
            font-size: 34px;
            font-weight: 700;
            color: #fff;
            box-shadow: 0 8px 0 #cc4e6e, 0 12px 30px rgba(255, 80, 120, 0.35);
            cursor: pointer;
            transition: 0.08s linear;
            letter-spacing: 1px;
            margin-top: 8px;
            font-family: inherit;
        }

        .btn-start:active {
            transform: translateY(6px);
            box-shadow: 0 2px 0 #cc4e6e;
        }

        .btn-start:hover {
            background: linear-gradient(145deg, #ff9db5, #ff7a9a);
        }

        /* === Екран гри === */
        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 100%;
            margin-bottom: 12px;
            flex-wrap: wrap;
            gap: 8px;
        }

        .question-counter {
            font-size: 26px;
            font-weight: 600;
            color: #6a4f62;
            background: #fff0f2;
            padding: 4px 20px;
            border-radius: 60px;
            box-shadow: inset 0 2px 6px rgba(255, 180, 200, 0.3);
        }

        .progress-container {
            width: 100%;
            height: 16px;
            background: #f5dce4;
            border-radius: 60px;
            margin: 2px 0 14px;
            overflow: hidden;
            box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.06);
        }

        .progress-bar {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #f9a8b8, #ff7b9c, #ff5f7e);
            border-radius: 60px;
            transition: width 0.5s ease;
        }

        .question-card {
            background: #ffffffdd;
            border-radius: 48px;
            padding: 28px 24px 24px;
            width: 100%;
            box-shadow: 0 8px 24px rgba(255, 150, 180, 0.12);
            border: 2px solid rgba(255, 255, 255, 0.7);
            margin-bottom: 12px;
        }

        .question-text {
            font-size: 30px;
            color: #2d1f2a;
            line-height: 1.4;
            font-weight: 600;
            margin-bottom: 20px;
            text-align: center;
            word-break: break-word;
        }

        .question-text .highlight {
            background: #ffdce8;
            padding: 0 10px;
            border-radius: 20px;
        }

        .options-grid {
            display: flex;
            flex-direction: column;
            gap: 14px;
            width: 100%;
        }

        .option-btn {
            background: #faf3f6;
            border: 3px solid #f5dce4;
            border-radius: 40px;
            padding: 16px 24px;
            font-size: 28px;
            font-weight: 500;
            color: #2d1f2a;
            cursor: pointer;
            transition: 0.12s ease;
            text-align: left;
            display: flex;
            align-items: center;
            gap: 12px;
            font-family: inherit;
            box-shadow: 0 4px 0 #dbbcc8;
            width: 100%;
        }

        .option-btn .letter {
            background: #ffb3c6;
            color: #fff;
            width: 44px;
            height: 44px;
            border-radius: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 26px;
            flex-shrink: 0;
            box-shadow: 0 3px 0 #b37b8a;
        }

        .option-btn:hover:not(.disabled) {
            transform: scale(1.02);
            border-color: #ff8fab;
            background: #fff5f8;
        }

        .option-btn:active:not(.disabled) {
            transform: translateY(3px);
            box-shadow: 0 1px 0 #dbbcc8;
        }

        .option-btn.correct {
            border-color: #6bcb7a;
            background: #e3f7e6;
            box-shadow: 0 4px 0 #4a9e58;
        }

        .option-btn.correct .letter {
            background: #6bcb7a;
            box-shadow: 0 3px 0 #4a9e58;
        }

        .option-btn.wrong {
            border-color: #f77b7b;
            background: #fde8e8;
            box-shadow: 0 4px 0 #c95a5a;
        }

        .option-btn.wrong .letter {
            background: #f77b7b;
            box-shadow: 0 3px 0 #c95a5a;
        }

        .option-btn.disabled {
            cursor: default;
            opacity: 0.7;
        }

        .option-btn.disabled:hover {
            transform: none;
        }

        /* === Зворотний зв'язок === */
        .feedback-area {
            width: 100%;
            margin-top: 16px;
            padding: 16px 20px;
            border-radius: 60px;
            text-align: center;
            font-size: 30px;
            font-weight: 600;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            transition: 0.2s;
            background: transparent;
        }

        .feedback-area.success {
            background: #e3f7e6;
            color: #2c7a3a;
            border: 3px solid #6bcb7a;
        }

        .feedback-area.error {
            background: #fde8e8;
            color: #b34040;
            border: 3px solid #f77b7b;
        }

        .feedback-area .btn-retry {
            background: #f77b7b;
            border: none;
            border-radius: 60px;
            padding: 8px 28px;
            font-size: 28px;
            font-weight: 600;
            color: #fff;
            cursor: pointer;
            box-shadow: 0 5px 0 #b34a4a;
            transition: 0.08s linear;
            font-family: inherit;
            margin-left: 8px;
        }

        .feedback-area .btn-retry:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #b34a4a;
        }

        .feedback-area .btn-next {
            background: #6bcb7a;
            border: none;
            border-radius: 60px;
            padding: 8px 32px;
            font-size: 28px;
            font-weight: 600;
            color: #fff;
            cursor: pointer;
            box-shadow: 0 5px 0 #4a9e58;
            transition: 0.08s linear;
            font-family: inherit;
            margin-left: 8px;
        }

        .feedback-area .btn-next:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #4a9e58;
        }

        /* === Екран результатів === */
        .results-title {
            font-size: 48px;
            font-weight: 700;
            color: #ff7b9c;
            text-shadow: 0 4px 0 #ffb3c6;
            text-align: center;
            margin-bottom: 6px;
        }

        .results-sub {
            font-size: 28px;
            color: #6a4f62;
            text-align: center;
            margin-bottom: 16px;
        }

        .results-grid {
            width: 100%;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin: 12px 0 20px;
            max-height: 380px;
            overflow-y: auto;
            padding-right: 4px;
        }

        .result-item {
            background: #fff5f8;
            border-radius: 30px;
            padding: 14px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            border: 2px solid #f5dce4;
            font-size: 20px;
            font-weight: 500;
            color: #2d1f2a;
            transition: 0.15s;
        }

        .result-item .icon {
            font-size: 32px;
            flex-shrink: 0;
        }

        .result-item .qnum {
            font-weight: 700;
            color: #7a5f72;
            flex-shrink: 0;
        }

        .result-item .qtext {
            font-size: 17px;
            flex: 1;
            line-height: 1.2;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .result-item .status {
            font-size: 28px;
            flex-shrink: 0;
        }

        .result-item.pass {
            border-color: #6bcb7a;
            background: #eef9f0;
        }

        .result-item.fail {
            border-color: #f77b7b;
            background: #fdeeec;
        }

        .results-stats {
            font-size: 26px;
            color: #3d2a38;
            background: #fff0f2;
            padding: 12px 28px;
            border-radius: 60px;
            margin: 4px 0 12px;
            text-align: center;
            width: 100%;
            border: 2px dashed #ffb3c6;
        }

        .btn-play-again {
            background: linear-gradient(145deg, #ff8fab, #ff6b8a);
            border: none;
            border-radius: 80px;
            padding: 18px 48px;
            font-size: 32px;
            font-weight: 700;
            color: #fff;
            box-shadow: 0 8px 0 #cc4e6e, 0 12px 30px rgba(255, 80, 120, 0.30);
            cursor: pointer;
            transition: 0.08s linear;
            font-family: inherit;
            margin-top: 4px;
        }

        .btn-play-again:active {
            transform: translateY(6px);
            box-shadow: 0 2px 0 #cc4e6e;
        }

        /* === Стрічка з емодзі === */
        .emoji-strip {
            font-size: 34px;
            letter-spacing: 8px;
            margin: 2px 0 8px;
            opacity: 0.8;
        }

        /* === Адаптивність === */
        @media (max-width: 600px) {
            .game-wrapper {
                padding: 12px 14px 22px;
                border-radius: 40px;
            }

            .brand-header {
                font-size: 14px;
                padding: 4px 10px;
                margin-bottom: 6px;
            }

            .welcome-title {
                font-size: 32px;
            }

            .welcome-sub {
                font-size: 22px;
            }

            .welcome-emoji-row {
                font-size: 48px;
            }

            .welcome-desc {
                font-size: 18px;
                padding: 12px 16px;
            }

            .btn-start {
                font-size: 28px;
                padding: 16px 40px;
            }

            .question-text {
                font-size: 24px;
            }

            .option-btn {
                font-size: 22px;
                padding: 14px 18px;
            }

            .option-btn .letter {
                width: 36px;
                height: 36px;
                font-size: 20px;
            }

            .question-counter {
                font-size: 20px;
                padding: 2px 14px;
            }

            .feedback-area {
                font-size: 24px;
                min-height: 64px;
                padding: 12px 16px;
            }

            .feedback-area .btn-retry,
            .feedback-area .btn-next {
                font-size: 22px;
                padding: 6px 20px;
            }

            .results-title {
                font-size: 34px;
            }

            .results-sub {
                font-size: 22px;
            }

            .results-grid {
                grid-template-columns: 1fr;
                max-height: 280px;
            }

            .result-item {
                font-size: 17px;
                padding: 10px 14px;
            }

            .result-item .qtext {
                font-size: 15px;
                white-space: normal;
            }

            .results-stats {
                font-size: 20px;
                padding: 10px 16px;
            }

            .btn-play-again {
                font-size: 26px;
                padding: 14px 36px;
            }

            .emoji-strip {
                font-size: 26px;
                letter-spacing: 6px;
            }
        }

        @media (max-width: 400px) {
            .question-text {
                font-size: 20px;
            }

            .option-btn {
                font-size: 18px;
                padding: 10px 14px;
            }

            .option-btn .letter {
                width: 30px;
                height: 30px;
                font-size: 18px;
            }

            .feedback-area {
                font-size: 20px;
            }

            .welcome-title {
                font-size: 26px;
            }

            .brand-header {
                font-size: 12px;
            }
        }

        /* Прокрутка для результатів */
        .results-grid::-webkit-scrollbar {
            width: 6px;
        }

        .results-grid::-webkit-scrollbar-track {
            background: #f5dce4;
            border-radius: 10px;
        }

        .results-grid::-webkit-scrollbar-thumb {
            background: #ff8fab;
            border-radius: 10px;
        }
    </style>
</head>
<body>

    <div class="game-wrapper">

        <!-- ===== Верхній напис ===== -->
        <div class="brand-header">
            📱 ТГ-канал <a href="https://t.me/OlenaLeytschool" target="_blank">«Все для інтерактивних занять»</a> 
            у рамках проекту <span class="project">ПроGame</span> 🎮
        </div>

        <!-- ===================== ПРИВІТАЛЬНИЙ ЕКРАН ===================== -->
        <div id="welcomeScreen" class="screen active">
            <div class="welcome-emoji-row">🧸✨📚</div>
            <div class="welcome-title">Математична пригода!</div>
            <div class="welcome-sub">для 1–2 класу</div>
            <div class="welcome-desc">
                🌈 Розв’яжи 13 цікавих завдань<br />
                та отримай нагороду!
            </div>
            <button class="btn-start" id="startBtn">Почати гру 🚀</button>
            <div class="emoji-strip" style="margin-top:14px;">⭐ 🐼 🌸 🦄 🌟</div>
        </div>

        <!-- ===================== ЕКРАН ГРИ ===================== -->
        <div id="gameScreen" class="screen">
            <div class="game-header">
                <span class="question-counter" id="questionCounter">1 / 13</span>
                <span style="font-size:26px;" id="starsDisplay">⭐ 0</span>
            </div>
            <div class="progress-container">
                <div class="progress-bar" id="progressBar"></div>
            </div>

            <div class="question-card">
                <div class="question-text" id="questionText">
                    Завантаження…
                </div>
                <div class="options-grid" id="optionsContainer">
                    <!-- опції генеруються JS -->
                </div>
            </div>

            <div class="feedback-area" id="feedbackArea">
                <!-- тут буде повідомлення та кнопки -->
            </div>
        </div>

        <!-- ===================== ЕКРАН РЕЗУЛЬТАТІВ ===================== -->
        <div id="resultsScreen" class="screen">
            <div class="emoji-strip">🏆 🎉 🌟</div>
            <div class="results-title">Молодець!</div>
            <div class="results-sub">Ти виконав усі завдання!</div>

            <div class="results-stats" id="resultsStats">
                ⭐ 13 / 13 правильних
            </div>

            <div class="results-grid" id="resultsGrid">
                <!-- заповнюється JS -->
            </div>

            <button class="btn-play-again" id="playAgainBtn">Грати знову 🔄</button>
            <div class="emoji-strip" style="margin-top:10px;">🌈 🦋 🍭 🎈</div>
        </div>

    </div>

    <script>
        // ================================================================
        //  ДАНІ ЗАВДАНЬ
        // ================================================================
        const questions = [{
            id: 'q1',
            type: 'single',
            question: 'Познач доріжку, на якій числа розташовані у порядку <span class="highlight">зростання</span>:',
            options: [
                '25, 30, 10, 15, 20',
                '20, 19, 18, 17, 16',
                '15, 20, 25, 30, 35'
            ],
            correct: 2, // індекс правильної відповіді (0-based)
            category: 'Порядок чисел'
        }, {
            id: 'q2',
            type: 'single',
            question: 'Познач рядок, у якому <span class="highlight">всі</span> числа — <span class="highlight">круглі</span>:',
            options: [
                '90, 18, 20, 70',
                '70, 50, 10, 43',
                '10, 60, 30, 40'
            ],
            correct: 2,
            category: 'Круглі числа'
        }, {
            id: 'q3a',
            type: 'single',
            question: 'Щоб знайти <span class="highlight">невідомий від\'ємник</span>, потрібно:',
            options: [
                'до різниці додати відоме зменшуване',
                'від різниці відняти зменшуване',
                'від зменшуваного відняти різницю'
            ],
            correct: 2,
            category: 'Правила (від\'ємник)'
        }, {
            id: 'q3b',
            type: 'single',
            question: 'Щоб знайти <span class="highlight">невідоме зменшуване</span>, потрібно:',
            options: [
                'до різниці додати від\'ємник',
                'від різниці відняти від\'ємник',
                'від зменшуваного відняти різницю'
            ],
            correct: 0,
            category: 'Правила (зменшуване)'
        }, {
            id: 'q3c',
            type: 'single',
            question: 'Щоб знайти <span class="highlight">невідомий доданок</span>, потрібно:',
            options: [
                'від суми відняти відомий доданок',
                'до суми додати відомий доданок',
                'від доданка відняти суму'
            ],
            correct: 0,
            category: 'Правила (доданок)'
        }, {
            id: 'q4a',
            type: 'single',
            question: 'Обчисли: <span class="highlight">(90 − 50) + 29 − 55</span> = ?',
            options: ['14', '25', '24'],
            correct: 0,
            category: 'Обчислення'
        }, {
            id: 'q4b',
            type: 'single',
            question: 'Обчисли: <span class="highlight">78 − 53 + (46 − 11)</span> = ?',
            options: ['60', '80', '95'],
            correct: 0,
            category: 'Обчислення'
        }, {
            id: 'q4c',
            type: 'single',
            question: 'Обчисли: <span class="highlight">(60 − 30) + 45 − 20</span> = ?',
            options: ['55', '45', '65'],
            correct: 0,
            category: 'Обчислення'
        }, {
            id: 'q5a',
            type: 'single',
            question: 'Обери пропущене число: <span class="highlight">___ + 40 = 50</span>',
            options: ['40', '90', '10'],
            correct: 2,
            category: 'Пропущене число'
        }, {
            id: 'q5b',
            type: 'single',
            question: 'Обери пропущене число: <span class="highlight">85 − ___ = 43</span>',
            options: ['55', '42', '52'],
            correct: 1,
            category: 'Пропущене число'
        }, {
            id: 'q5c',
            type: 'single',
            question: 'Обери пропущене число: <span class="highlight">___ − 35 = 35</span>',
            options: ['35', '70', '0'],
            correct: 1,
            category: 'Пропущене число'
        }, {
            id: 'q6',
            type: 'single',
            question: '📖 <span class="highlight">Задача:</span> У Оксани було 20 марок із серії «Мистецтво» і 7 марок із серії «Звірі». 5 марок вона подарувала подружці. Скільки марок лишилось у Оксани?',
            options: ['22', '27', '15'],
            correct: 0,
            category: 'Задача'
        }, {
            id: 'q7',
            type: 'single',
            question: '🌸 <span class="highlight">Задача:</span> В одній вазі 20 квіток, у другій – 9, а в третій – стільки ж, скільки в першій та другій разом. Скільки квіток у третій вазі?',
            options: ['29', '20', '11'],
            correct: 0,
            category: 'Задача'
        }];

        // ================================================================
        //  СТАН ГРИ
        // ================================================================
        let state = {
            currentIndex: 0,
            results: [], // для кожного питання: { correct: bool, attempts: number, selected: number }
            stars: 0,
            isAnswered: false,
            isWaitingForNext: false,
        };

        // ================================================================
        //  DOM-посилання
        // ================================================================
        const welcomeScreen = document.getElementById('welcomeScreen');
        const gameScreen = document.getElementById('gameScreen');
        const resultsScreen = document.getElementById('resultsScreen');

        const questionText = document.getElementById('questionText');
        const optionsContainer = document.getElementById('optionsContainer');
        const feedbackArea = document.getElementById('feedbackArea');
        const questionCounter = document.getElementById('questionCounter');
        const progressBar = document.getElementById('progressBar');
        const starsDisplay = document.getElementById('starsDisplay');

        const startBtn = document.getElementById('startBtn');
        const playAgainBtn = document.getElementById('playAgainBtn');

        // ================================================================
        //  ДОПОМІЖНІ
        // ================================================================
        function shuffleArray(arr) {
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        // Перемішуємо опції для кожного питання (зберігаючи correct)
        // Але щоб не плутати дитину – залишимо як є (вони вже в логічному порядку)
        // Для варіантів 3,4,5 вони вже перемішані автором

        // ================================================================
        //  ОСНОВНІ ФУНКЦІЇ
        // ================================================================

        function showScreen(screenId) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(screenId).classList.add('active');
        }

        function renderQuestion(index) {
            const q = questions[index];
            if (!q) return;

            state.isAnswered = false;
            state.isWaitingForNext = false;

            // Оновлюємо лічильник та прогрес
            questionCounter.textContent = `${index + 1} / ${questions.length}`;
            const pct = ((index) / questions.length) * 100;
            progressBar.style.width = pct + '%';

            // Текст питання
            questionText.innerHTML = q.question;

            // Опції
            optionsContainer.innerHTML = '';
            const letters = ['А', 'Б', 'В'];
            q.options.forEach((opt, i) => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.innerHTML = `<span class="letter">${letters[i]}</span><span>${opt}</span>`;
                btn.dataset.index = i;
                btn.addEventListener('click', () => handleOptionClick(i));
                optionsContainer.appendChild(btn);
            });

            // Очищуємо зворотний зв'язок
            feedbackArea.innerHTML = '';
            feedbackArea.className = 'feedback-area';

            // Оновлюємо зірочки
            starsDisplay.textContent = '⭐ ' + state.stars;
        }

        function handleOptionClick(selectedIndex) {
            if (state.isAnswered || state.isWaitingForNext) return;

            const q = questions[state.currentIndex];
            const isCorrect = (selectedIndex === q.correct);

            // Відключаємо всі кнопки
            const allBtns = optionsContainer.querySelectorAll('.option-btn');
            allBtns.forEach(btn => btn.classList.add('disabled'));

            // Позначаємо правильну (тільки якщо відповідь правильна) та обрану (якщо неправильна)
            allBtns.forEach((btn, i) => {
                // Зелений – лише коли вибрано правильну відповідь
                if (isCorrect && i === q.correct) {
                    btn.classList.add('correct');
                }
                // Червоний – якщо обрано неправильну відповідь
                if (!isCorrect && i === selectedIndex) {
                    btn.classList.add('wrong');
                }
            });

            // Зберігаємо результат
            if (!state.results[state.currentIndex]) {
                state.results[state.currentIndex] = { correct: false, attempts: 0, selected: -1 };
            }
            const rec = state.results[state.currentIndex];
            rec.attempts += 1;
            rec.selected = selectedIndex;

            if (isCorrect) {
                rec.correct = true;
                state.stars += 1;
                starsDisplay.textContent = '⭐ ' + state.stars;
                state.isAnswered = true;

                // Показуємо успіх
                feedbackArea.className = 'feedback-area success';
                feedbackArea.innerHTML = `
                    🎉 <span>Молодець!</span>
                    <button class="btn-next" id="nextBtn">Далі ➜</button>
                `;
                document.getElementById('nextBtn').addEventListener('click', goToNext);
            } else {
                // Неправильна відповідь – пропонуємо спробу ще раз
                state.isAnswered = true;
                feedbackArea.className = 'feedback-area error';
                feedbackArea.innerHTML = `
                    🤔 <span>Спробуй ще раз!</span>
                    <button class="btn-retry" id="retryBtn">🔄 Ще раз</button>
                `;
                document.getElementById('retryBtn').addEventListener('click', retryQuestion);
            }
        }

        function retryQuestion() {
            // Скидаємо стан для поточного питання
            state.isAnswered = false;
            const rec = state.results[state.currentIndex];
            if (rec) {
                // Не обнуляємо спроби, але дозволяємо вибрати знову
            }

            // Активуємо кнопки
            const allBtns = optionsContainer.querySelectorAll('.option-btn');
            allBtns.forEach(btn => {
                btn.classList.remove('correct', 'wrong', 'disabled');
            });

            feedbackArea.className = 'feedback-area';
            feedbackArea.innerHTML = '';

            // Показуємо підказку (ненав'язливо)
            // Можна додати емодзі
        }

        function goToNext() {
            if (state.isWaitingForNext) return;
            state.isWaitingForNext = true;

            const nextIndex = state.currentIndex + 1;
            if (nextIndex < questions.length) {
                state.currentIndex = nextIndex;
                renderQuestion(nextIndex);
            } else {
                // Всі питання виконані
                showResults();
            }
        }

        // ================================================================
        //  РЕЗУЛЬТАТИ
        // ================================================================
        function showResults() {
            showScreen('resultsScreen');

            const total = questions.length;
            let correctCount = 0;
            for (const r of state.results) {
                if (r && r.correct) correctCount++;
            }

            document.getElementById('resultsStats').textContent =
                `⭐ ${correctCount} / ${total} правильних`;

            const grid = document.getElementById('resultsGrid');
            grid.innerHTML = '';

            questions.forEach((q, i) => {
                const rec = state.results[i] || { correct: false, attempts: 0 };
                const isPass = rec.correct === true;
                const icon = isPass ? '✅' : '❌';
                const statusEmoji = isPass ? '🌟' : '🔄';

                const div = document.createElement('div');
                div.className = `result-item ${isPass ? 'pass' : 'fail'}`;
                div.innerHTML = `
                    <span class="icon">${icon}</span>
                    <span class="qnum">#${i + 1}</span>
                    <span class="qtext">${q.question.replace(/<[^>]*>/g, '').slice(0, 40)}…</span>
                    <span class="status">${statusEmoji}</span>
                `;
                grid.appendChild(div);
            });

            // Вітання
            const titleEl = document.querySelector('.results-title');
            if (correctCount === total) {
                titleEl.textContent = '🎉 Супер! Ти геній! 🎉';
            } else if (correctCount >= total - 2) {
                titleEl.textContent = '🌟 Чудово! Майже ідеально! 🌟';
            } else {
                titleEl.textContent = '💪 Молодець! Ти впорався! 💪';
            }

            progressBar.style.width = '100%';
        }

        // ================================================================
        //  ЗАПУСК ГРИ
        // ================================================================
        function startGame() {
            // Скидаємо стан
            state.currentIndex = 0;
            state.results = [];
            state.stars = 0;
            state.isAnswered = false;
            state.isWaitingForNext = false;

            // Ініціалізуємо результати
            questions.forEach(() => {
                state.results.push({ correct: false, attempts: 0, selected: -1 });
            });

            showScreen('gameScreen');
            renderQuestion(0);
        }

        // ================================================================
        //  ПОДІЇ
        // ================================================================
        startBtn.addEventListener('click', startGame);
        playAgainBtn.addEventListener('click', startGame);
    </script>

</body>
</html>
