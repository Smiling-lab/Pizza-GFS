# Pizza-GFS
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pizza Builder 🍕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            padding: 40px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            width: 100%;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 10px;
            font-size: 2.5em;
        }

        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 0.95em;
        }

        .pizza-display {
            display: flex;
            justify-content: center;
            margin: 30px 0;
        }

        .pizza {
            width: 250px;
            height: 250px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, #ffb347, #ff9900);
            position: relative;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 120px;
            overflow: hidden;
        }

        .toppings-container {
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: wrap;
            gap: 5px;
            padding: 20px;
        }

        .topping {
            font-size: 24px;
            animation: popIn 0.3s ease-out;
        }

        @keyframes popIn {
            0% {
                transform: scale(0) rotate(-180deg);
                opacity: 0;
            }
            100% {
                transform: scale(1) rotate(0);
                opacity: 1;
            }
        }

        .section {
            margin-bottom: 25px;
        }

        .section-title {
            font-weight: bold;
            color: #333;
            margin-bottom: 12px;
            font-size: 1.1em;
            border-bottom: 2px solid #667eea;
            padding-bottom: 8px;
        }

        .topping-options {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
        }

        .topping-btn {
            padding: 12px;
            border: 2px solid #ddd;
            background: #f9f9f9;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.95em;
            transition: all 0.2s;
            text-align: left;
        }

        .topping-btn:hover {
            background: #f0f0f0;
            border-color: #667eea;
        }

        .topping-btn.active {
            background: #667eea;
            color: white;
            border-color: #667eea;
        }

        .controls {
            display: flex;
            gap: 10px;
            margin-top: 25px;
        }

        button {
            flex: 1;
            padding: 12px;
            font-size: 1em;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }

        .reset-btn {
            background: #ff6b6b;
            color: white;
        }

        .reset-btn:hover {
            background: #ee5a52;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
        }

        .save-btn {
            background: #51cf66;
            color: white;
        }

        .save-btn:hover {
            background: #40c057;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(81, 207, 102, 0.4);
        }

        .stats {
            text-align: center;
            margin-top: 20px;
            padding: 15px;
            background: #f9f9f9;
            border-radius: 8px;
        }

        .stats-text {
            color: #666;
            font-size: 0.95em;
        }

        .stats-number {
            font-weight: bold;
            color: #667eea;
            font-size: 1.3em;
        }

        .message {
            text-align: center;
            margin-top: 15px;
            padding: 10px;
            border-radius: 8px;
            min-height: 20px;
            font-weight: bold;
        }

        .success {
            background: #d3f9d8;
            color: #2f9e44;
        }

        .info {
            background: #d0ebff;
            color: #1971c2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🍕 Pizza Builder</h1>
        <p class="subtitle">Belege deine Pizza mit deinen Lieblings-Toppings!</p>

        <div class="pizza-display">
            <div class="pizza">
                <div class="toppings-container" id="toppingsList"></div>
            </div>
        </div>

        <div class="section">
            <div class="section-title">🥕 Gemüse</div>
            <div class="topping-options" id="vegetables"></div>
        </div>

        <div class="section">
            <div class="section-title">🥩 Fleisch</div>
            <div class="topping-options" id="meat"></div>
        </div>

        <div class="section">
            <div class="section-title">🧀 Käse & Mehr</div>
            <div class="topping-options" id="cheese"></div>
        </div>

        <div class="controls">
            <button class="reset-btn" onclick="resetPizza()">🔄 Zurücksetzen</button>
            <button class="save-btn" onclick="savePizza()">💾 Pizza speichern</button>
        </div>

        <div class="stats">
            <div class="stats-text">Toppings auf deiner Pizza:</div>
            <div class="stats-number" id="toppingCount">0</div>
        </div>

        <div class="message" id="message"></div>
    </div>

    <script>
        const toppings = {
            vegetables: [
                { emoji: '🍅', name: 'Tomaten' },
                { emoji: '🌶️', name: 'Paprika' },
                { emoji: '🧅', name: 'Zwiebeln' },
                { emoji: '🍄', name: 'Pilze' },
                { emoji: '🥦', name: 'Broccoli' },
                { emoji: '🌽', name: 'Mais' }
            ],
            meat: [
                { emoji: '🍝', name: 'Salami' },
                { emoji: '🥓', name: 'Speck' },
                { emoji: '🍖', name: 'Hähnchen' },
                { emoji: '🥩', name: 'Rindfleisch' }
            ],
            cheese: [
                { emoji: '🧀', name: 'Mozzarella' },
                { emoji: '🫒', name: 'Olivenöl' },
                { emoji: '🌿', name: 'Oregano' },
                { emoji: '🧄', name: 'Knoblauch' }
            ]
        };

        let selectedToppings = [];

        // Initialisiere die Buttons
        function initializeButtons() {
            Object.keys(toppings).forEach(category => {
                const container = document.getElementById(category);
                toppings[category].forEach((topping, index) => {
                    const btn = document.createElement('button');
                    btn.className = 'topping-btn';
                    btn.innerHTML = `${topping.emoji} ${topping.name}`;
                    btn.onclick = () => toggleTopping(category, index);
                    container.appendChild(btn);
                });
            });
        }

        // Toggle Topping
        function toggleTopping(category, index) {
            const topping = toppings[category][index];
            const toppingId = `${category}-${index}`;
            const btn = event.target;

            if (selectedToppings.some(t => t.id === toppingId)) {
                selectedToppings = selectedToppings.filter(t => t.id !== toppingId);
                btn.classList.remove('active');
            } else {
                if (selectedToppings.length < 8) {
                    selectedToppings.push({ id: toppingId, ...topping });
                    btn.classList.add('active');
                } else {
                    showMessage('Maximum 8 Toppings! Entferne erst eines.', 'info');
                    return;
                }
            }

            updatePizza();
        }

        // Update Pizza Display
        function updatePizza() {
            const toppingsList = document.getElementById('toppingsList');
            toppingsList.innerHTML = '';
            selectedToppings.forEach(topping => {
                const div = document.createElement('div');
                div.className = 'topping';
                div.textContent = topping.emoji;
                toppingsList.appendChild(div);
            });

            document.getElementById('toppingCount').textContent = selectedToppings.length;
        }

        // Reset Pizza
        function resetPizza() {
            selectedToppings = [];
            document.querySelectorAll('.topping-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            updatePizza();
            showMessage('Pizza wurde zurückgesetzt! 🍕', 'info');
        }

        // Save Pizza
        function savePizza() {
            if (selectedToppings.length === 0) {
                showMessage('Belege zuerst deine Pizza!', 'info');
                return;
            }

            const pizzaList = JSON.parse(localStorage.getItem('savedPizzas')) || [];
            const newPizza = {
                id: Date.now(),
                toppings: selectedToppings,
                date: new Date().toLocaleString('de-DE')
            };

            pizzaList.push(newPizza);
            localStorage.setItem('savedPizzas', JSON.stringify(pizzaList));
            showMessage(`Pizza gespeichert! Du hast ${pizzaList.length} Pizza(s) insgesamt.`, 'success');
        }

        // Show Message
        function showMessage(text, type) {
            const messageEl = document.getElementById('message');
            messageEl.textContent = text;
            messageEl.className = `message ${type}`;
            setTimeout(() => {
                messageEl.className = 'message';
                messageEl.textContent = '';
            }, 3000);
        }

        // Initialize
        initializeButtons();
    </script>
</body>
</html>
