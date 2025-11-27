<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Love Messages • Untuk Meilaa</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;700&family=Playfair+Display:wght@400;500;600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
            font-family: 'Inter', sans-serif;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
            color: #555;
            transition: background 1s ease;
        }

        /* LOCK SCREEN STYLES */
        .lock-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            transition: opacity 1s ease, transform 1s ease;
        }

        .lock-screen.hidden {
            opacity: 0;
            pointer-events: none;
            transform: translateY(-20px);
        }

        .lock-icon {
            font-size: 80px;
            margin-bottom: 30px;
            animation: pulse 2s infinite;
        }

        .lock-title {
            font-family: 'Playfair Display', serif;
            font-size: 42px;
            color: white;
            margin-bottom: 10px;
            text-align: center;
            text-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .lock-subtitle {
            font-size: 18px;
            color: rgba(255,255,255,0.8);
            margin-bottom: 40px;
            text-align: center;
        }

        .password-container {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .password-inputs {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 20px;
        }

        .password-input {
            width: 50px;
            height: 50px;
            border: 2px solid rgba(255,255,255,0.3);
            border-radius: 10px;
            background: rgba(255,255,255,0.1);
            color: white;
            font-size: 24px;
            text-align: center;
            outline: none;
            transition: all 0.3s ease;
        }

        .password-input:focus {
            border-color: white;
            background: rgba(255,255,255,0.2);
        }

        .unlock-btn {
            background: linear-gradient(135deg, #ff9a9e, #fecfef);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
            margin-top: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .unlock-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }

        .typing-container {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            width: 90%;
            max-width: 500px;
            margin-top: 20px;
            display: none;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .typing-container.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }

        .typing-instruction {
            color: white;
            text-align: center;
            margin-bottom: 20px;
            font-size: 18px;
        }

        .typing-input {
            width: 100%;
            padding: 15px;
            border: 2px solid rgba(255,255,255,0.3);
            border-radius: 10px;
            background: rgba(255,255,255,0.1);
            color: white;
            font-size: 18px;
            text-align: center;
            outline: none;
            transition: all 0.3s ease;
        }

        .typing-input:focus {
            border-color: white;
            background: rgba(255,255,255,0.2);
        }

        .typing-input::placeholder {
            color: rgba(255,255,255,0.6);
        }

        /* MAIN CONTENT STYLES */
        .container {
            max-width: 480px;
            margin: 0 auto;
            padding: 40px 24px;
            position: relative;
            z-index: 2;
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 1s ease, transform 1s ease;
        }

        .container.active {
            opacity: 1;
            transform: translateY(0);
        }

        .header {
            text-align: center;
            margin-bottom: 48px;
            position: relative;
        }

        .crown {
            font-size: 42px;
            margin-bottom: 16px;
            animation: float 3s ease-in-out infinite;
            filter: drop-shadow(0 4px 8px rgba(255, 105, 180, 0.3));
        }

        .title {
            font-family: 'Playfair Display', serif;
            font-size: 32px;
            font-weight: 600;
            color: #e75480;
            margin-bottom: 8px;
            letter-spacing: -0.5px;
        }

        .subtitle {
            font-size: 16px;
            color: #888;
            font-weight: 300;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .message-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.8);
            border-radius: 24px;
            padding: 32px;
            margin-bottom: 24px;
            box-shadow: 
                0 8px 32px rgba(255, 182, 193, 0.15),
                0 2px 8px rgba(255, 182, 193, 0.1);
            position: relative;
            overflow: hidden;
        }

        .message-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 2px;
            background: linear-gradient(90deg, #ff69b4, #ffb6c1, #ff69b4);
        }

        .greeting {
            font-family: 'Playfair Display', serif;
            font-size: 20px;
            color: #e75480;
            margin-bottom: 16px;
            text-align: center;
            font-weight: 500;
        }

        .princess-name {
            font-family: 'Playfair Display', serif;
            font-size: 28px;
            color: #ff69b4;
            text-align: center;
            margin-bottom: 24px;
            font-weight: 600;
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .message-content {
            font-family: 'Dancing Script', cursive;
            font-size: 22px;
            line-height: 1.6;
            text-align: center;
            color: #666;
            margin: 24px 0;
            padding: 0 10px;
        }

        .reminders-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin: 24px 0;
        }

        .reminder {
            background: linear-gradient(135deg, #fff8f8, #fff0f5);
            border: 1px solid rgba(255, 182, 193, 0.3);
            border-radius: 16px;
            padding: 16px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .reminder:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 12px rgba(255, 182, 193, 0.2);
        }

        .reminder-title {
            display: flex;
            align-items: center;
            font-weight: 500;
            color: #e75480;
            margin-bottom: 8px;
        }

        .reminder-title span {
            margin-right: 10px;
            font-size: 20px;
        }

        .reminder-advice {
            font-size: 14px;
            color: #888;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease, opacity 0.3s ease;
            opacity: 0;
        }

        .reminder.active .reminder-advice {
            max-height: 100px;
            opacity: 1;
            margin-top: 8px;
        }

        .spotify-player {
            background: linear-gradient(135deg, #1db954, #1ed760);
            border-radius: 25px;
            padding: 15px;
            margin: 20px 0;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .spotify-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 10px;
        }

        .spotify-title {
            font-weight: 600;
            font-size: 14px;
        }

        .spotify-now-playing {
            font-size: 12px;
            opacity: 0.8;
        }

        .spotify-controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 10px;
        }

        .spotify-btn {
            background: none;
            border: none;
            color: white;
            font-size: 18px;
            cursor: pointer;
            transition: transform 0.2s ease;
        }

        .spotify-btn:hover {
            transform: scale(1.2);
        }

        .game-buttons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin: 20px 0;
        }

        .game-btn {
            background: linear-gradient(135deg, #ff9a9e, #fecfef);
            color: white;
            border: none;
            padding: 16px;
            border-radius: 16px;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 105, 180, 0.3);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
        }

        .game-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 105, 180, 0.4);
        }

        .game-btn span:first-child {
            font-size: 24px;
        }

        .floating-elements {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .floating-element {
            position: absolute;
            opacity: 0.1;
            font-size: 24px;
            animation: floatRandom 8s ease-in-out infinite;
        }

        .signature {
            text-align: center;
            margin-top: 32px;
            color: #999;
            font-size: 14px;
        }

        /* GAME PAGES STYLES */
        .game-page {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
            z-index: 2000;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow-y: auto;
        }

        .game-page.active {
            display: flex;
        }

        .game-container {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            border-radius: 24px;
            padding: 30px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
        }

        .game-title {
            font-family: 'Playfair Display', serif;
            font-size: 28px;
            color: #e75480;
            margin-bottom: 20px;
        }

        /* Coloring Game Styles */
        .coloring-area {
            margin: 20px auto;
            border: 3px solid #ffb6c1;
            border-radius: 15px;
            overflow: hidden;
            background: white;
            position: relative;
        }

        #heartCanvas {
            display: block;
            width: 100%;
            max-width: 400px;
            height: auto;
            cursor: crosshair;
            touch-action: none;
        }

        .color-palette {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 15px 0;
            flex-wrap: wrap;
        }

        .color-option {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 3px solid white;
            cursor: pointer;
            transition: transform 0.2s ease;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .color-option:hover, .color-option.active {
            transform: scale(1.2);
            border-color: #333;
        }

        .brush-controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 15px 0;
            align-items: center;
        }

        .brush-size {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: currentColor;
            border: 2px solid #333;
        }

        .game-controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 20px;
        }

        .control-btn {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 14px;
        }

        .control-btn:hover {
            transform: translateY(-2px);
        }

        /* Puzzle Game Styles - FIXED */
        .puzzle-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 5px;
            margin: 20px auto;
            max-width: 300px;
        }

        .puzzle-piece {
            width: 90px;
            height: 90px;
            background: #ffb6c1;
            border: 2px solid #ff69b4;
            border-radius: 8px;
            cursor: grab;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            transition: all 0.3s ease;
            user-select: none;
            position: relative;
        }

        .puzzle-piece img {
            width: 100%;
            height: 100%;
            border-radius: 6px;
            object-fit: cover;
        }

        .puzzle-piece:hover {
            transform: scale(1.05);
        }

        .puzzle-piece.correct {
            background: #90ee90;
            border-color: #32cd32;
        }

        .puzzle-completion {
            margin: 15px 0;
            font-weight: 500;
            color: #e75480;
        }

        /* Snake Ladder Game Styles */
        .snake-ladder-board {
            display: grid;
            grid-template-columns: repeat(10, 1fr);
            gap: 2px;
            margin: 20px auto;
            max-width: 400px;
            background: #f8f0f5;
            padding: 10px;
            border-radius: 10px;
            border: 3px solid #ffb6c1;
        }

        .cell {
            aspect-ratio: 1;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            font-weight: bold;
            border-radius: 4px;
            position: relative;
            border: 1px solid #ffe4e1;
        }

        .cell.snake {
            background: linear-gradient(135deg, #ff6b6b, #ee5a52);
            color: white;
        }

        .cell.ladder {
            background: linear-gradient(135deg, #4ecdc4, #44a08d);
            color: white;
        }

        .player {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #ff69b4;
            position: absolute;
            z-index: 2;
            transition: all 0.5s ease;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .dice-container {
            margin: 20px 0;
        }

        .dice {
            width: 60px;
            height: 60px;
            background: white;
            border-radius: 10px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: bold;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            border: 2px solid #ffb6c1;
        }

        .roll-btn {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 10px;
            box-shadow: 0 4px 8px rgba(255, 105, 180, 0.3);
        }

        .roll-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(255, 105, 180, 0.4);
        }

        .game-status {
            margin: 10px 0;
            font-weight: 500;
            color: #e75480;
        }

        /* Dapur Cinta Game Styles */
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: #ff69b4;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s ease;
        }

        .back-button:hover {
            background: #ff1493;
            transform: translateX(-3px);
        }

        .menu-selection {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 30px;
        }

        .menu-item {
            background: linear-gradient(135deg, #fff8f8, #fff0f5);
            border: 2px solid #ffb6c1;
            border-radius: 15px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }

        .menu-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(255, 182, 193, 0.4);
        }

        .menu-item.active {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border-color: #ff1493;
        }

        .menu-emoji {
            font-size: 40px;
        }

        .cooking-area {
            display: none;
            margin-bottom: 20px;
        }

        .kitchen {
            background: #fff8f8;
            border: 3px solid #ffb6c1;
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            position: relative;
            min-height: 300px;
        }

        .ingredients {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .ingredient {
            width: 60px;
            height: 60px;
            background: white;
            border: 2px solid #ff69b4;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            cursor: grab;
            transition: all 0.3s ease;
            user-select: none;
            position: relative;
        }

        .ingredient.used {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .ingredient:hover:not(.used) {
            transform: scale(1.1);
        }

        .cooking-area-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
            margin-top: 20px;
        }

        .cooking-pot {
            width: 120px;
            height: 100px;
            background: #8B4513;
            border-radius: 0 0 60px 60px;
            position: relative;
            border: 3px solid #654321;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            overflow: hidden;
        }

        .cooking-pot::before {
            content: '';
            position: absolute;
            top: -10px;
            left: -10px;
            right: -10px;
            height: 20px;
            background: #A0522D;
            border-radius: 50%;
        }

        .ingredients-in-pot {
            display: flex;
            flex-wrap: wrap;
            gap: 5px;
            justify-content: center;
            max-width: 100px;
        }

        .progress-container {
            margin: 20px 0;
        }

        .progress-bar {
            width: 100%;
            height: 20px;
            background: #ffe4e1;
            border-radius: 10px;
            overflow: hidden;
            border: 2px solid #ffb6c1;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #ff69b4, #ff1493);
            width: 0%;
            transition: width 0.5s ease;
        }

        .step-indicator {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            font-weight: 500;
            color: #e75480;
            flex-wrap: wrap;
            gap: 5px;
        }

        .step {
            padding: 5px 15px;
            background: #fff0f5;
            border-radius: 20px;
            border: 2px solid #ffb6c1;
            font-size: 12px;
        }

        .step.active {
            background: #ff69b4;
            color: white;
        }

        .instructions {
            background: #fff0f5;
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            border-left: 4px solid #ff69b4;
        }

        .romantic-message {
            font-family: 'Dancing Script', cursive;
            font-size: 18px;
            color: #e75480;
            margin: 10px 0;
            min-height: 50px;
        }

        .timer-container {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            margin: 15px 0;
            display: inline-block;
            font-weight: bold;
        }

        .controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .control-btn {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 16px;
        }

        .control-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 105, 180, 0.4);
        }

        .control-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }

        .control-btn.secondary {
            background: linear-gradient(135deg, #ff9a9e, #fecfef);
        }

        .result-screen {
            display: none;
            text-align: center;
        }

        .final-dish-container {
            background: #fff0f5;
            border-radius: 20px;
            padding: 30px;
            margin: 20px 0;
            border: 3px solid #ffb6c1;
        }

        .final-dish {
            font-size: 100px;
            margin: 20px 0;
            animation: bounce 2s infinite;
        }

        .completion-message {
            font-family: 'Dancing Script', cursive;
            font-size: 24px;
            color: #e75480;
            margin: 20px 0;
        }

        .love-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
            display: none;
        }

        .love-particle {
            position: absolute;
            font-size: 24px;
            opacity: 0;
            animation: loveFloat 2s ease-out forwards;
        }

        .cooking-animation {
            animation: pulse 1s ease-in-out infinite;
        }

        .fire-animation {
            animation: flicker 0.5s ease-in-out infinite alternate;
        }

        .ingredient-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #ff69b4;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Victory Screen */
        .victory-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 3000;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .victory-screen.active {
            display: flex;
        }

        .victory-content {
            background: white;
            border-radius: 20px;
            padding: 40px;
            text-align: center;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .trophy {
            font-size: 80px;
            margin-bottom: 20px;
            animation: bounce 2s infinite;
        }

        .victory-message {
            font-family: 'Dancing Script', cursive;
            font-size: 24px;
            color: #e75480;
            margin-bottom: 20px;
        }

        .back-btn {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .back-btn:hover {
            transform: translateY(-2px);
        }

        /* Love explosion animation */
        .love-explosion {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
            display: none;
        }
        
        .love-particle {
            position: absolute;
            font-size: 24px;
            opacity: 0;
            animation: loveFloat 2s ease-out forwards;
        }
        
        @keyframes loveFloat {
            0% {
                transform: translate(0, 0) scale(0.5);
                opacity: 1;
            }
            100% {
                transform: translate(var(--tx), var(--ty)) scale(1);
                opacity: 0;
            }
        }
        
        /* Romantic message popup */
        .romantic-message-popup {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0);
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(255, 105, 180, 0.3);
            z-index: 1001;
            text-align: center;
            max-width: 300px;
            transition: transform 0.5s ease;
            border: 2px solid #ffb6c1;
        }
        
        .romantic-message-popup.show {
            transform: translate(-50%, -50%) scale(1);
        }
        
        .romantic-message-popup h3 {
            font-family: 'Dancing Script', cursive;
            font-size: 28px;
            color: #ff69b4;
            margin-bottom: 15px;
        }
        
        .romantic-message-popup p {
            font-size: 18px;
            color: #666;
            margin-bottom: 20px;
        }
        
        .close-message {
            background: #ff69b4;
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
        }

        /* Improved Virtual Hug Button */
        .cta-button {
            background: linear-gradient(135deg, #ff69b4, #ff1493);
            color: white;
            border: none;
            padding: 20px 40px;
            border-radius: 50px;
            font-size: 20px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
            margin-top: 20px;
            box-shadow: 0 6px 20px rgba(255, 105, 180, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255, 105, 180, 0.5);
        }

        /* ANIMATIONS */
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(5deg); }
        }

        @keyframes floatRandom {
            0%, 100% { 
                transform: translate(0, 0) rotate(0deg) scale(1); 
                opacity: 0.1;
            }
            25% { 
                transform: translate(20px, -30px) rotate(90deg) scale(1.1); 
                opacity: 0.15;
            }
            50% { 
                transform: translate(-15px, -50px) rotate(180deg) scale(0.9); 
                opacity: 0.2;
            }
            75% { 
                transform: translate(25px, -20px) rotate(270deg) scale(1.05); 
                opacity: 0.15;
            }
        }

        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        @keyframes flicker {
            0% { opacity: 0.7; transform: scale(1); }
            100% { opacity: 1; transform: scale(1.1); }
        }

        .message-content span {
            opacity: 0;
            animation: fadeInWord 0.5s ease forwards;
            animation-delay: calc(var(--word-index) * 0.1s);
        }
        
        @keyframes fadeInWord {
            to {
                opacity: 1;
            }
        }
    </style>
</head>
<body>
    <!-- LOCK SCREEN -->
    <div class="lock-screen" id="lockScreen">
        <div class="lock-icon">🔒</div>
        <h1 class="lock-title">Love Messages</h1>
        <p class="lock-subtitle">Pesan spesial untuk seseorang yang spesial</p>
        
        <div class="password-container">
            <div class="password-inputs">
                <input type="text" class="password-input" maxlength="1" data-index="0">
                <input type="text" class="password-input" maxlength="1" data-index="1">
                <input type="text" class="password-input" maxlength="1" data-index="2">
                <input type="text" class="password-input" maxlength="1" data-index="3">
                <input type="text" class="password-input" maxlength="1" data-index="4">
                <input type="text" class="password-input" maxlength="1" data-index="5">
            </div>
            <button class="unlock-btn" onclick="checkPassword()">Buka Pesan Cinta</button>
        </div>
        
        <div class="typing-container" id="typingContainer">
            <p class="typing-instruction">Ketik "i love you" untuk melanjutkan...</p>
            <input type="text" class="typing-input" placeholder="Ketik di sini..." id="typingInput">
        </div>
    </div>

    <!-- MAIN CONTENT -->
    <div class="container" id="mainContent">
        <div class="floating-elements" id="floatingElements"></div>
        
        <div class="header">
            <div class="crown">👑</div>
            <h1 class="title">Untuk Kekasihku</h1>
            <div class="subtitle">Pesan Spesial di Hari-Harimu</div>
        </div>

        <div class="message-card">
            <div class="greeting">Sayangku Tercinta</div>
            <div class="princess-name">Meilaa</div>
            
            <div class="message-content" id="messageText">
                <!-- Text akan diisi oleh JavaScript -->
            </div>

            <div class="spotify-player">
                <div class="spotify-header">
                    <div class="spotify-title">Song We Listening 💖</div>
                    <div class="spotify-now-playing">Lagu Romantis</div>
                </div>
                <div class="spotify-controls">
                    <button class="spotify-btn">⏮</button>
                    <button class="spotify-btn">▶</button>
                    <button class="spotify-btn">⏭</button>
                </div>
            </div>

            <div class="reminders-container">
                <div class="reminder" onclick="toggleReminder(this)">
                    <div class="reminder-title">
                        <span>💧</span> Minum Air Hangat
                    </div>
                    <div class="reminder-advice">
                        Minimal 8 gelas per hari ya sayang! Air hangat bisa bantu redakan kram dan bikin tubuh lebih rileks.
                    </div>
                </div>
                
                <div class="reminder" onclick="toggleReminder(this)">
                    <div class="reminder-title">
                        <span>😴</span> Istirahat yang Cukup
                    </div>
                    <div class="reminder-advice">
                        Jangan kecapean ya! Tidur 7-8 jam sehari dan jangan begadang. Tubuh butuh istirahat buat recovery.
                    </div>
                </div>
                
                <div class="reminder" onclick="toggleReminder(this)">
                    <div class="reminder-title">
                        <span>🍲</span> Makan Makanan Bergizi
                    </div>
                    <div class="reminder-advice">
                        Jangan lupa makan yang ada protein (telur, ikan), karbohidrat (nasi, roti), dan serat (sayur, buah)!
                    </div>
                </div>
                
                <div class="reminder" onclick="toggleReminder(this)">
                    <div class="reminder-title">
                        <span>🧘‍♀️</span> Jangan Banyak Mikir
                    </div>
                    <div class="reminder-advice">
                        Tenang aja yaa sayanggg, jangan pikirin yang berat-berat. Santai dan rileks, semua akan baik-baik saja.
                    </div>
                </div>
                
                <div class="reminder" onclick="showRomanticMessage()">
                    <div class="reminder-title">
                        <span>💌</span> INGETTT AELLLL AJAAAA
                    </div>
                    <div class="reminder-advice">
                        Klik aku kalau Meilaa butuh diingetin betapa berharganya Meilaa untuk Aell! 💖
                    </div>
                </div>
            </div>

            <div class="game-buttons">
                <button class="game-btn" onclick="openGame('coloring')">
                    <span>🎨</span>
                    <span>Color Our Love</span>
                </button>
                <button class="game-btn" onclick="openGame('puzzle')">
                    <span>🧩</span>
                    <span>Puzzle Love</span>
                </button>
                <button class="game-btn" onclick="openGame('snake')">
                    <span>🎲</span>
                    <span>Ular Tangga</span>
                </button>
                <button class="game-btn" onclick="openGame('cooking')">
                    <span>🍳</span>
                    <span>Dapur Cinta</span>
                </button>
            </div>

            <button class="cta-button" onclick="sendLove()">
                🫂 KIRIM PELUKAN VIRTUAL 🫂
            </button>
        </div>

        <div class="signature">
            Dibuat dengan 💖 untuk Meilaa
        </div>
    </div>

    <!-- COLORING GAME -->
    <div class="game-page" id="coloringGame">
        <div class="game-container">
            <h2 class="game-title">Warnai Cinta Kita 🎨</h2>
            <p>Pilih warna dan warnai hati untuk kita berdua!</p>
            
            <div class="coloring-area">
                <canvas id="heartCanvas" width="400" height="400"></canvas>
            </div>
            
            <div class="color-palette" id="colorPalette">
                <!-- Colors will be generated by JavaScript -->
            </div>
            
            <div class="brush-controls">
                <span>Brush Size:</span>
                <div class="brush-size" id="brushSize"></div>
                <input type="range" id="brushSlider" min="5" max="30" value="15" style="width: 100px;">
            </div>
            
            <div class="game-controls">
                <button class="control-btn" onclick="clearCanvas()">🧹 Bersihkan</button>
                <button class="control-btn" onclick="saveDrawing()">💾 Simpan</button>
                <button class="back-btn" onclick="closeGame()">Kembali</button>
            </div>
        </div>
    </div>

    <!-- PUZZLE GAME - FIXED -->
    <div class="game-page" id="puzzleGame">
        <div class="game-container">
            <h2 class="game-title">Puzzle Love 💕</h2>
            <p>Susun potongan puzzle menjadi bentuk hati yang sempurna!</p>
            
            <div class="puzzle-container" id="puzzleContainer">
                <!-- Puzzle pieces will be generated here -->
            </div>
            
            <div class="puzzle-completion" id="puzzleCompletion">
                Klik puzzle untuk menyusunnya!
            </div>
            
            <button class="back-btn" onclick="closeGame()">Kembali ke Pesan</button>
        </div>
    </div>

    <!-- SNAKE LADDER GAME -->
    <div class="game-page" id="snakeGame">
        <div class="game-container">
            <h2 class="game-title">Ular Tangga Cinta 💖</h2>
            <div class="game-status" id="gameStatus">Giliran Meilaa! Lempar dadu...</div>
            
            <div class="dice-container">
                <div class="dice" id="dice">🎲</div>
                <button class="roll-btn" onclick="rollDice()">Lempar Dadu</button>
            </div>
            
            <div class="snake-ladder-board" id="gameBoard">
                <!-- Board will be generated by JavaScript -->
            </div>
            
            <button class="back-btn" onclick="closeGame()">Kembali ke Pesan</button>
        </div>
    </div>

    <!-- DAPUR CINTA GAME -->
    <div class="game-page" id="cookingGame">
        <div class="game-container">
            <button class="back-button" onclick="closeGame()">⬅️ Kembali</button>
            
            <h2 class="game-title">Dapur Cinta Meilaa dan Aell</h2>
            <p>Masak makanan spesial untuk kekasih tersayang! 💖</p>
            
            <!-- Menu Selection -->
            <div class="menu-selection" id="menuSelection">
                <div class="menu-item" data-menu="mieayam">
                    <div class="menu-emoji">🍜</div>
                    <div>Mie Ayam</div>
                    <small>Favorit Aell & Meilaa!</small>
                </div>
                <div class="menu-item" data-menu="ayamgoreng">
                    <div class="menu-emoji">🍗</div>
                    <div>Ayam Goreng</div>
                    <small>Crispy & Gurih</small>
                </div>
                <div class="menu-item" data-menu="brownies">
                    <div class="menu-emoji">🍫</div>
                    <div>Brownies</div>
                    <small>Manis & Lembut</small>
                </div>
                <div class="menu-item" data-menu="cookies">
                    <div class="menu-emoji">🍪</div>
                    <div>Cookies</div>
                    <small>Renyah & Nikmat</small>
                </div>
            </div>

            <!-- Cooking Area -->
            <div class="cooking-area" id="cookingArea">
                <div class="step-indicator">
                    <div class="step active" data-step="1">1. Siapkan Bahan</div>
                    <div class="step" data-step="2">2. Potong & Siapkan</div>
                    <div class="step" data-step="3">3. Masak</div>
                    <div class="step" data-step="4">4. Plating</div>
                    <div class="step" data-step="5">5. Sajikan</div>
                </div>

                <div class="progress-container">
                    <div class="progress-bar">
                        <div class="progress-fill" id="progressFill"></div>
                    </div>
                </div>

                <div class="instructions" id="instructions">
                    Pilih bahan-bahan yang diperlukan untuk memulai!
                </div>

                <div class="romantic-message" id="romanticMessage">
                    💖 Aell pasti senang kalau Meilaa yang masakin! 💖
                </div>

                <div class="timer-container" id="timer" style="display: none;">
                    ⏰ Waktu Memasak: <span id="timerValue">60</span> detik
                </div>

                <div class="kitchen">
                    <div class="ingredients" id="ingredientsArea">
                        <!-- Ingredients will be dynamically added -->
                    </div>
                    
                    <div class="cooking-area-container">
                        <div class="cooking-pot" id="cookingPot">
                            <div class="ingredients-in-pot" id="ingredientsInPot"></div>
                        </div>
                        <div id="cookingStatus"></div>
                    </div>
                </div>

                <div class="controls">
                    <button class="control-btn secondary" id="resetBtn" onclick="resetStep()">🔄 Ulangi Step</button>
                    <button class="control-btn" id="prevBtn" disabled>⬅️ Sebelumnya</button>
                    <button class="control-btn" id="nextBtn">Lanjutkan ➡️</button>
                </div>
            </div>

            <!-- Result Screen -->
            <div class="result-screen" id="resultScreen">
                <div class="final-dish-container">
                    <div class="final-dish" id="finalDish">🍜</div>
                </div>
                <h2 class="completion-message" id="completionMessage">Masakan Siap Disajikan! 🎉</h2>
                <p>Special untuk Aell tersayang! 😘</p>
                <div class="controls">
                    <button class="control-btn secondary" onclick="restartGame()">🍳 Masak Menu Lain</button>
                    <button class="control-btn" onclick="playAgain()">🔄 Masak Lagi</button>
                </div>
            </div>
        </div>
    </div>

    <!-- VICTORY SCREEN -->
    <div class="victory-screen" id="victoryScreen">
        <div class="victory-content">
            <div class="trophy">🏆</div>
            <h2 class="victory-message">Congratulations Honeyyy!</h2>
            <p>I will always loveee youuu cintakuuuu meilaaa! 💖</p>
            <p>Kamu adalah pemenang di hatiku selamanya!</p>
            <button class="back-btn" onclick="closeVictory()">Lanjutkan</button>
        </div>
    </div>

    <!-- ROMANTIC ELEMENTS -->
    <div class="love-explosion" id="loveExplosion"></div>
    <div class="love-animation" id="loveAnimation"></div>
    
    <div class="romantic-message-popup" id="romanticMessagePopup">
        <h3>I Love Youuuu</h3>
        <p>Selalu ingat bahwa Aell sayang banget sama Meilaa! 💖</p>
        <button class="close-message" onclick="closeRomanticMessage()">Tutup</button>
    </div>

    <script>
        // Teks pesan yang akan ditampilkan
        const message = "hello my dear, my love of my life meilaaa, i just want you to know how much you truly mean to me, you're not just someone i care about, you're someone i carry with me in every thought, every quiet moment, every hope for the future, you pessence in my life brings warmth, comfort and sense of calm that's hard to put into words. Even on your thoughest day, please remember that you're never alone, i see your strenght, and i'll always be here for youu babe, cheering for you, supporting you, and loving you in every way i can...you matter more than you know honeyyy, ~with love, your lovely husband, aell";
        
        // Password yang benar
        const correctPassword = "060825";
        const correctTyping = "i love you";
        
        // Game state
        let currentColor = '#ff69b4';
        let isDrawing = false;
        let brushSize = 15;
        let canvas, ctx;
        let currentPlayerPosition = 1;
        let puzzlePieces = [];
        let correctPuzzleOrder = [];
        
        // Dapur Cinta Game State
        let currentMenu = '';
        let currentStep = 1;
        let totalSteps = 5;
        let usedIngredients = new Set();
        let cookingTimer;
        let timeLeft = 60;
        const romanticMessages = {
            mieayam: [
                "Mie ayam favorit kita berdua! Aell & Meilaa suka banget! 🍜",
                "Bumbunya spesial karena dimasak dengan cinta Meilaa 💖",
                "Aell selalu bilang mie ayam Meilaa yang terenak sedunia! 😊",
                "Dimasak dengan kasih sayang untuk Aell tersayang 🌸",
                "Special mie ayam untuk momen romantis kita berdua! 💝"
            ],
            ayamgoreng: [
                "Ayam goreng crispy kesukaan Aell! 🍗",
                "Gurih dan renyah kayak personality Meilaa 💕",
                "Digoreng dengan kehangatan cinta Meilaa 🔥",
                "Sempurna buat makan bareng Aell sambil nonton film! 💑",
                "Ayam goreng spesial dari Meilaa dengan love! 🌹"
            ],
            brownies: [
                "Brownies coklat manis untuk Aell! 🍫",
                "Selembut perasaan Meilaa ke Aell 💚",
                "Dibakar dengan cinta dan perhatian 💫",
                "Semanis hubungan kita berdua 🌈",
                "Brownies cinta dari Meilaa untuk Aell! 💖"
            ],
            cookies: [
                "Cookies renyah buatan Meilaa! 🍪",
                "Serenyah tawa kita berdua ☀️",
                "Dipanggang dengan kasih sayang 🥞",
                "Perfect untuk cemilan Aell yang workaholic! 🌅",
                "Cookies spesial full of love dari Meilaa! 💕"
            ]
        };

        const menuIngredients = {
            mieayam: [
                { emoji: '🍜', name: 'Mie' },
                { emoji: '🍗', name: 'Ayam' },
                { emoji: '🥬', name: 'Sawi' },
                { emoji: '🧅', name: 'Bawang' },
                { emoji: '💖', name: 'Love' }
            ],
            ayamgoreng: [
                { emoji: '🍗', name: 'Ayam' },
                { emoji: '🧂', name: 'Bumbu' },
                { emoji: '🍋', name: 'Lemon' },
                { emoji: '🌿', name: 'Daun' },
                { emoji: '💕', name: 'Cinta' }
            ],
            brownies: [
                { emoji: '🍫', name: 'Coklat' },
                { emoji: '🥚', name: 'Telur' },
                { emoji: '🧈', name: 'Butter' },
                { emoji: '🍯', name: 'Gula' },
                { emoji: '💗', name: 'Kasih' }
            ],
            cookies: [
                { emoji: '🍪', name: 'Adonan' },
                { emoji: '🧈', name: 'Butter' },
                { emoji: '🍯', name: 'Gula' },
                { emoji: '🍫', name: 'Coklat' },
                { emoji: '💝', name: 'Sayang' }
            ]
        };

        const finalDishes = {
            mieayam: '🍜🥢',
            ayamgoreng: '🍗🍚',
            brownies: '🍫🧁',
            cookies: '🍪🥛'
        };
        
        // DOM Elements
        const lockScreen = document.getElementById('lockScreen');
        const mainContent = document.getElementById('mainContent');
        const passwordInputs = document.querySelectorAll('.password-input');
        const typingContainer = document.getElementById('typingContainer');
        const typingInput = document.getElementById('typingInput');
        
        // Initialize password inputs
        passwordInputs.forEach((input, index) => {
            input.addEventListener('input', (e) => {
                if (e.target.value.length === 1 && index < passwordInputs.length - 1) {
                    passwordInputs[index + 1].focus();
                }
            });
            
            input.addEventListener('keydown', (e) => {
                if (e.key === 'Backspace' && !e.target.value && index > 0) {
                    passwordInputs[index - 1].focus();
                }
            });
        });
        
        // Check password function
        function checkPassword() {
            let enteredPassword = '';
            passwordInputs.forEach(input => {
                enteredPassword += input.value;
            });
            
            if (enteredPassword === correctPassword) {
                // Show typing container
                typingContainer.classList.add('active');
                typingInput.focus();
            } else {
                // Shake animation for wrong password
                passwordInputs.forEach(input => {
                    input.style.borderColor = '#ff4757';
                });
                
                setTimeout(() => {
                    passwordInputs.forEach(input => {
                        input.style.borderColor = 'rgba(255,255,255,0.3)';
                        input.value = '';
                    });
                    passwordInputs[0].focus();
                }, 1000);
            }
        }
        
        // Check typing input
        typingInput.addEventListener('input', (e) => {
            if (e.target.value.toLowerCase() === correctTyping) {
                // Success! Show main content
                lockScreen.classList.add('hidden');
                setTimeout(() => {
                    mainContent.classList.add('active');
                    displayMessage();
                    createFloatingElements();
                    
                    // Auto-show romantic message after 10 seconds
                    setTimeout(() => {
                        showRomanticMessage();
                    }, 10000);
                }, 1000);
            }
        });
        
        // Display message with word-by-word animation
        function displayMessage() {
            const messageElement = document.getElementById('messageText');
            const words = message.split(' ');
            
            messageElement.innerHTML = '';
            
            words.forEach((word, index) => {
                const wordSpan = document.createElement('span');
                wordSpan.textContent = word + ' ';
                wordSpan.style.setProperty('--word-index', index);
                messageElement.appendChild(wordSpan);
            });
        }
        
        // Create floating elements
        function createFloatingElements() {
            const container = document.getElementById('floatingElements');
            const elements = ['🌸', '💖', '✨', '🦋', '🌺', '💫', '🩷', '💐'];
            
            for (let i = 0; i < 25; i++) {
                const element = document.createElement('div');
                element.className = 'floating-element';
                element.innerHTML = elements[Math.floor(Math.random() * elements.length)];
                element.style.left = Math.random() * 100 + 'vw';
                element.style.top = Math.random() * 100 + 'vh';
                element.style.animationDelay = Math.random() * 5 + 's';
                element.style.fontSize = (Math.random() * 20 + 16) + 'px';
                element.style.opacity = Math.random() * 0.15 + 0.05;
                container.appendChild(element);
            }
        }
        
        // Toggle reminder
        function toggleReminder(element) {
            element.classList.toggle('active');
        }
        
        // Show romantic message with animations
        function showRomanticMessage() {
            document.getElementById('romanticMessagePopup').classList.add('show');
            createLoveExplosion();
        }
        
        function closeRomanticMessage() {
            document.getElementById('romanticMessagePopup').classList.remove('show');
        }
        
        // Create love explosion animation
        function createLoveExplosion() {
            const explosion = document.getElementById('loveExplosion');
            explosion.innerHTML = '';
            explosion.style.display = 'block';
            
            const hearts = ['💖', '💕', '💗', '💓', '💞', '💝', '🩷', '❤️'];
            
            for (let i = 0; i < 50; i++) {
                const particle = document.createElement('div');
                particle.className = 'love-particle';
                particle.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];
                
                const angle = Math.random() * Math.PI * 2;
                const distance = 100 + Math.random() * 200;
                const tx = Math.cos(angle) * distance;
                const ty = Math.sin(angle) * distance;
                
                particle.style.setProperty('--tx', `${tx}px`);
                particle.style.setProperty('--ty', `${ty}px`);
                particle.style.left = '50%';
                particle.style.top = '50%';
                particle.style.animationDelay = Math.random() * 0.5 + 's';
                
                explosion.appendChild(particle);
            }
            
            setTimeout(() => {
                explosion.style.display = 'none';
            }, 2000);
        }
        
        // Send love interaction
        function sendLove() {
            createLoveExplosion();
            showRomanticMessage();
        }

        // Game functions
        function openGame(type) {
            mainContent.classList.remove('active');
            
            if (type === 'coloring') {
                document.getElementById('coloringGame').classList.add('active');
                initializeColoringGame();
            } else if (type === 'puzzle') {
                document.getElementById('puzzleGame').classList.add('active');
                initializePuzzleGame();
            } else if (type === 'snake') {
                document.getElementById('snakeGame').classList.add('active');
                initializeSnakeGame();
            } else if (type === 'cooking') {
                document.getElementById('cookingGame').classList.add('active');
                initializeCookingGame();
            }
        }
        
        function closeGame() {
            document.querySelectorAll('.game-page').forEach(page => {
                page.classList.remove('active');
            });
            mainContent.classList.add('active');
        }
        
        // Coloring Game Functions
        function initializeColoringGame() {
            canvas = document.getElementById('heartCanvas');
            ctx = canvas.getContext('2d');
            
            // Set canvas size for high DPI displays
            const dpr = window.devicePixelRatio || 1;
            canvas.width = 400 * dpr;
            canvas.height = 400 * dpr;
            ctx.scale(dpr, dpr);
            canvas.style.width = '400px';
            canvas.style.height = '400px';
            
            // Draw heart outline
            drawHeartOutline();
            
            // Create color palette
            const colors = [
                '#ff69b4', '#ff1493', '#dc143c', '#ffb6c1', '#ffa07a',
                '#ff6347', '#ff4500', '#ffd700', '#32cd32', '#1e90ff',
                '#9370db', '#000000', '#ffffff', '#808080', '#a9a9a9'
            ];
            
            const palette = document.getElementById('colorPalette');
            palette.innerHTML = '';
            
            colors.forEach(color => {
                const colorOption = document.createElement('div');
                colorOption.className = 'color-option';
                colorOption.style.background = color;
                colorOption.addEventListener('click', () => {
                    currentColor = color;
                    document.querySelectorAll('.color-option').forEach(opt => {
                        opt.classList.remove('active');
                    });
                    colorOption.classList.add('active');
                });
                palette.appendChild(colorOption);
            });
            
            // Set first color as active
            palette.firstChild.classList.add('active');
            
            // Brush size control
            const brushSlider = document.getElementById('brushSlider');
            const brushSizeDisplay = document.getElementById('brushSize');
            
            brushSlider.addEventListener('input', (e) => {
                brushSize = parseInt(e.target.value);
                brushSizeDisplay.style.width = brushSize + 'px';
                brushSizeDisplay.style.height = brushSize + 'px';
                brushSizeDisplay.style.background = currentColor;
            });
            
            // Initialize brush display
            brushSizeDisplay.style.background = currentColor;
            
            // Drawing events
            canvas.addEventListener('mousedown', startDrawing);
            canvas.addEventListener('mousemove', draw);
            canvas.addEventListener('mouseup', stopDrawing);
            canvas.addEventListener('mouseout', stopDrawing);
            
            // Touch events for mobile
            canvas.addEventListener('touchstart', handleTouch);
            canvas.addEventListener('touchmove', handleTouch);
            canvas.addEventListener('touchend', stopDrawing);
        }
        
        function drawHeartOutline() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Draw a beautiful heart outline
            ctx.beginPath();
            ctx.moveTo(200, 100);
            ctx.bezierCurveTo(200, 50, 100, 50, 100, 100);
            ctx.bezierCurveTo(100, 150, 200, 250, 200, 300);
            ctx.bezierCurveTo(200, 250, 300, 150, 300, 100);
            ctx.bezierCurveTo(300, 50, 200, 50, 200, 100);
            ctx.closePath();
            ctx.strokeStyle = '#ff69b4';
            ctx.lineWidth = 3;
            ctx.stroke();
            
            // Add "Aell ❤️ Meilaa" text
            ctx.font = '20px Dancing Script';
            ctx.fillStyle = '#ff69b4';
            ctx.textAlign = 'center';
            ctx.fillText('Aell ❤️ Meilaa', 200, 350);
        }
        
        function startDrawing(e) {
            isDrawing = true;
            draw(e);
        }
        
        function draw(e) {
            if (!isDrawing) return;
            
            const rect = canvas.getBoundingClientRect();
            const x = (e.clientX || e.touches[0].clientX) - rect.left;
            const y = (e.clientY || e.touches[0].clientY) - rect.top;
            
            ctx.beginPath();
            ctx.arc(x, y, brushSize / 2, 0, Math.PI * 2);
            ctx.fillStyle = currentColor;
            ctx.fill();
        }
        
        function handleTouch(e) {
            e.preventDefault();
            if (e.type === 'touchstart') {
                isDrawing = true;
            }
            draw(e);
        }
        
        function stopDrawing() {
            isDrawing = false;
        }
        
        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            drawHeartOutline();
        }
        
        function saveDrawing() {
            const link = document.createElement('a');
            link.download = 'love-drawing-meilaa.png';
            link.href = canvas.toDataURL();
            link.click();
        }
        
        // Puzzle Game Functions - FIXED
        function initializePuzzleGame() {
            const puzzleContainer = document.getElementById('puzzleContainer');
            puzzleContainer.innerHTML = '';
            
            // Create 9 puzzle pieces with heart parts
            const heartPieces = ['💖', '💕', '💗', '💓', '💞', '💝', '🩷', '❤️', '💘'];
            
            // Shuffle the pieces
            puzzlePieces = [...heartPieces];
            correctPuzzleOrder = [...heartPieces];
            
            for (let i = puzzlePieces.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [puzzlePieces[i], puzzlePieces[j]] = [puzzlePieces[j], puzzlePieces[i]];
            }
            
            // Create puzzle pieces
            puzzlePieces.forEach((piece, index) => {
                const puzzlePiece = document.createElement('div');
                puzzlePiece.className = 'puzzle-piece';
                puzzlePiece.textContent = piece;
                puzzlePiece.dataset.index = index;
                puzzlePiece.dataset.correctPiece = correctPuzzleOrder.indexOf(piece);
                
                puzzlePiece.addEventListener('click', () => {
                    // Simple puzzle logic - just check if clicked in order
                    checkPuzzleProgress(index);
                });
                
                puzzleContainer.appendChild(puzzlePiece);
            });
            
            updatePuzzleCompletion();
        }
        
        function checkPuzzleProgress(clickedIndex) {
            const piece = puzzlePieces[clickedIndex];
            const correctPosition = correctPuzzleOrder.indexOf(piece);
            
            if (clickedIndex === correctPosition) {
                // Correct position!
                const puzzlePiece = document.querySelector(`.puzzle-piece[data-index="${clickedIndex}"]`);
                puzzlePiece.classList.add('correct');
                puzzlePiece.style.background = '#90ee90';
                
                // Check if puzzle is complete
                checkPuzzleCompletion();
            } else {
                // Wrong position - give hint
                const puzzlePiece = document.querySelector(`.puzzle-piece[data-index="${clickedIndex}"]`);
                puzzlePiece.style.animation = 'shake 0.5s ease';
                setTimeout(() => {
                    puzzlePiece.style.animation = '';
                }, 500);
            }
            
            updatePuzzleCompletion();
        }
        
        function updatePuzzleCompletion() {
            const completionElement = document.getElementById('puzzleCompletion');
            const correctPieces = document.querySelectorAll('.puzzle-piece.correct').length;
            const totalPieces = puzzlePieces.length;
            const percentage = Math.round((correctPieces / totalPieces) * 100);
            
            completionElement.textContent = `Progress: ${correctPieces}/${totalPieces} (${percentage}%)`;
            
            if (percentage === 100) {
                completionElement.innerHTML = '🎉 Puzzle Selesai! Kamu Hebat! 🎉';
                setTimeout(() => {
                    showVictory();
                }, 1000);
            }
        }
        
        function checkPuzzleCompletion() {
            const correctPieces = document.querySelectorAll('.puzzle-piece.correct').length;
            if (correctPieces === puzzlePieces.length) {
                showVictory();
            }
        }
        
        // Snake Ladder Game Functions
        function initializeSnakeGame() {
            const board = document.getElementById('gameBoard');
            board.innerHTML = '';
            currentPlayerPosition = 1;
            
            document.getElementById('gameStatus').textContent = 'Giliran Meilaa! Lempar dadu...';
            
            // Create board cells (100 cells in reverse order for snake and ladder)
            for (let i = 100; i >= 1; i--) {
                const cell = document.createElement('div');
                cell.className = 'cell';
                cell.textContent = i;
                
                // Add snakes and ladders
                if (i === 16 || i === 47 || i === 64 || i === 86) {
                    cell.classList.add('snake');
                    cell.innerHTML = i + '🐍';
                } else if (i === 6 || i === 19 || i === 28 || i === 52 || i === 71) {
                    cell.classList.add('ladder');
                    cell.innerHTML = i + '🪜';
                }
                
                board.appendChild(cell);
            }
            
            // Add player
            updatePlayerPosition();
        }
        
        function rollDice() {
            const dice = document.getElementById('dice');
            const roll = Math.floor(Math.random() * 6) + 1;
            
            // Dice animation
            dice.style.animation = 'none';
            setTimeout(() => {
                dice.style.animation = 'pulse 0.5s ease';
                dice.textContent = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'][roll - 1];
                
                // Move player
                setTimeout(() => {
                    movePlayer(roll);
                }, 500);
            }, 10);
        }
        
        function movePlayer(steps) {
            const newPosition = currentPlayerPosition + steps;
            document.getElementById('gameStatus').textContent = `Meilaa dapat ${steps}! Bergerak ke ${newPosition}`;
            
            if (newPosition <= 100) {
                currentPlayerPosition = newPosition;
                
                // Check for snakes and ladders
                const specialMoves = {
                    // Snakes (go down)
                    16: 6, 47: 26, 64: 60, 86: 24,
                    // Ladders (go up)
                    6: 27, 19: 38, 28: 53, 52: 72, 71: 91
                };
                
                if (specialMoves[currentPlayerPosition]) {
                    const oldPosition = currentPlayerPosition;
                    currentPlayerPosition = specialMoves[currentPlayerPosition];
                    
                    if (oldPosition > currentPlayerPosition) {
                        document.getElementById('gameStatus').textContent = `Aduh kena ular! Turun ke ${currentPlayerPosition}`;
                    } else {
                        document.getElementById('gameStatus').textContent = `Wih dapat tangga! Naik ke ${currentPlayerPosition}`;
                    }
                }
                
                updatePlayerPosition();
                
                // Check for win with 90% chance after reaching 100
                if (currentPlayerPosition === 100) {
                    setTimeout(() => {
                        if (Math.random() < 0.9) { // 90% win chance
                            document.getElementById('gameStatus').textContent = 'Selamat! Meilaa Menang! 🎉';
                            showVictory();
                        } else {
                            document.getElementById('gameStatus').textContent = 'Hampir menang! Coba lagi ya sayang! 💖';
                            currentPlayerPosition = 95; // Set back a bit
                            updatePlayerPosition();
                        }
                    }, 1000);
                }
            } else {
                // If overshoot, stay in current position
                document.getElementById('gameStatus').textContent = `Butuh tepat ${100 - currentPlayerPosition} untuk menang!`;
            }
        }
        
        function updatePlayerPosition() {
            // Remove existing player
            document.querySelectorAll('.player').forEach(player => player.remove());
            
            // Add player to current position
            const cells = document.querySelectorAll('.cell');
            const cellIndex = 100 - currentPlayerPosition; // Reverse index
            const cell = cells[cellIndex];
            
            const player = document.createElement('div');
            player.className = 'player';
            player.title = `Posisi: ${currentPlayerPosition}`;
            cell.appendChild(player);
        }
        
        // Dapur Cinta Game Functions
        function initializeCookingGame() {
            const menuSelection = document.getElementById('menuSelection');
            const cookingArea = document.getElementById('cookingArea');
            const resultScreen = document.getElementById('resultScreen');
            
            // Reset game state
            currentMenu = '';
            currentStep = 1;
            usedIngredients.clear();
            
            // Show menu selection
            menuSelection.style.display = 'grid';
            cookingArea.style.display = 'none';
            resultScreen.style.display = 'none';
            
            // Menu selection event
            menuSelection.addEventListener('click', (e) => {
                const menuItem = e.target.closest('.menu-item');
                if (menuItem) {
                    currentMenu = menuItem.dataset.menu;
                    startCooking();
                }
            });
        }
        
        function startCooking() {
            const menuSelection = document.getElementById('menuSelection');
            const cookingArea = document.getElementById('cookingArea');
            
            menuSelection.style.display = 'none';
            cookingArea.style.display = 'block';
            usedIngredients.clear();
            updateStep();
        }
        
        function updateStep() {
            const progressFill = document.getElementById('progressFill');
            const instructions = document.getElementById('instructions');
            const romanticMessage = document.getElementById('romanticMessage');
            const ingredientsArea = document.getElementById('ingredientsArea');
            const ingredientsInPot = document.getElementById('ingredientsInPot');
            const prevBtn = document.getElementById('prevBtn');
            const nextBtn = document.getElementById('nextBtn');
            const resetBtn = document.getElementById('resetBtn');
            const timer = document.getElementById('timer');
            const cookingStatus = document.getElementById('cookingStatus');
            const cookingPot = document.getElementById('cookingPot');
            
            // Update progress
            const progress = ((currentStep - 1) / (totalSteps - 1)) * 100;
            progressFill.style.width = progress + '%';
            
            // Update steps indicator
            document.querySelectorAll('.step').forEach((step, index) => {
                if (index + 1 === currentStep) {
                    step.classList.add('active');
                } else {
                    step.classList.remove('active');
                }
            });
            
            // Update buttons
            prevBtn.disabled = currentStep === 1;
            nextBtn.disabled = currentStep === totalSteps;
            resetBtn.style.display = currentStep === 1 ? 'none' : 'block';
            
            // Update content based on step and menu
            updateStepContent();
        }
        
        function updateStepContent() {
            const instructions = document.getElementById('instructions');
            const romanticMessage = document.getElementById('romanticMessage');
            const ingredientsArea = document.getElementById('ingredientsArea');
            const ingredientsInPot = document.getElementById('ingredientsInPot');
            const cookingStatus = document.getElementById('cookingStatus');
            const cookingPot = document.getElementById('cookingPot');
            const timer = document.getElementById('timer');
            
            const stepInstructions = {
                1: "Taruh semua bahan ke dalam panci! Drag & drop semua bahan.",
                2: "Aduk dan siapkan bahan-bahannya!",
                3: "Masak dengan api sedang dan penuh perhatian!",
                4: "Tata di piring dengan cantik dan kreatif!",
                5: "Beri sentuhan akhir yang romantis!"
            };
            
            instructions.textContent = stepInstructions[currentStep];
            
            // Update romantic message
            if (romanticMessages[currentMenu] && romanticMessages[currentMenu][currentStep - 1]) {
                romanticMessage.textContent = romanticMessages[currentMenu][currentStep - 1];
            }
            
            // Update ingredients and interactions
            ingredientsArea.innerHTML = '';
            ingredientsInPot.innerHTML = '';
            cookingStatus.innerHTML = '';
            timer.style.display = 'none';
            
            if (currentStep === 1) {
                // Show all ingredients
                menuIngredients[currentMenu].forEach((ingredient, index) => {
                    const ing = document.createElement('div');
                    ing.className = `ingredient ${usedIngredients.has(index) ? 'used' : ''}`;
                    ing.innerHTML = `
                        ${ingredient.emoji}
                        ${!usedIngredients.has(index) ? `<div class="ingredient-count">${index + 1}</div>` : ''}
                    `;
                    ing.dataset.index = index;
                    
                    if (!usedIngredients.has(index)) {
                        ing.draggable = true;
                        ing.addEventListener('dragstart', handleDragStart);
                    }
                    
                    ingredientsArea.appendChild(ing);
                });
                
                cookingPot.innerHTML = '<div class="ingredients-in-pot" id="ingredientsInPot"></div>';
                cookingPot.addEventListener('dragover', handleDragOver);
                cookingPot.addEventListener('drop', handleDrop);
                
                // Check if all ingredients are used to enable next button
                checkAllIngredientsUsed();
                
            } else if (currentStep === 2) {
                // Preparation step
                cookingPot.innerHTML = '🔪';
                cookingPot.classList.add('cooking-animation');
                cookingStatus.innerHTML = '<div style="color: #e75480; font-weight: bold;">Sedang memotong dan menyiapkan bahan...</div>';
                setTimeout(() => {
                    cookingStatus.innerHTML = '<div style="color: #32cd32; font-weight: bold;">✓ Bahan siap dimasak!</div>';
                    createLoveAnimation();
                }, 2000);
                
            } else if (currentStep === 3) {
                // Cooking step
                startCookingTimer();
                cookingPot.innerHTML = '🔥';
                cookingPot.classList.add('fire-animation');
                cookingStatus.innerHTML = '<div style="color: #ff4500; font-weight: bold;">Sedang memasak... Tunggu sampai timer selesai!</div>';
                
            } else if (currentStep === 4) {
                // Plating step
                cookingPot.innerHTML = '🍽️';
                cookingPot.classList.remove('fire-animation', 'cooking-animation');
                cookingStatus.innerHTML = '<div style="color: #e75480; font-weight: bold;">Menata makanan di piring...</div>';
                setTimeout(() => {
                    cookingStatus.innerHTML = '<div style="color: #32cd32; font-weight: bold;">✓ Plating selesai! Cantik banget!</div>';
                    createLoveAnimation();
                }, 1500);
                
            } else if (currentStep === 5) {
                // Final touch
                cookingPot.innerHTML = '✨';
                cookingStatus.innerHTML = '<div style="color: #ff69b4; font-weight: bold;">Memberi sentuhan akhir yang romantis...</div>';
                setTimeout(() => {
                    cookingStatus.innerHTML = '<div style="color: #32cd32; font-weight: bold;">✓ Siap disajikan untuk Aell!</div>';
                    createLoveAnimation();
                }, 1500);
            }
        }
        
        function handleDragStart(e) {
            e.dataTransfer.setData('text/plain', e.target.dataset.index);
        }
        
        function handleDragOver(e) {
            e.preventDefault();
        }
        
        function handleDrop(e) {
            e.preventDefault();
            const ingredientIndex = e.dataTransfer.getData('text/plain');
            
            if (!usedIngredients.has(parseInt(ingredientIndex))) {
                usedIngredients.add(parseInt(ingredientIndex));
                
                // Add ingredient to pot
                const ingredient = menuIngredients[currentMenu][ingredientIndex];
                const ingInPot = document.createElement('span');
                ingInPot.textContent = ingredient.emoji;
                ingInPot.style.fontSize = '20px';
                ingredientsInPot.appendChild(ingInPot);
                
                // Update ingredient in list
                const ingredientElement = document.querySelector(`.ingredient[data-index="${ingredientIndex}"]`);
                ingredientElement.classList.add('used');
                ingredientElement.draggable = false;
                ingredientElement.querySelector('.ingredient-count').remove();
                
                // Romantic feedback
                const romanticMessage = document.getElementById('romanticMessage');
                romanticMessage.textContent = `Bagus! ${ingredient.name} sudah dimasukkan! 💖`;
                createLoveAnimation(3);
                
                // Check if all ingredients are used
                checkAllIngredientsUsed();
            }
        }
        
        function checkAllIngredientsUsed() {
            const allUsed = usedIngredients.size === menuIngredients[currentMenu].length;
            if (allUsed && currentStep === 1) {
                const romanticMessage = document.getElementById('romanticMessage');
                romanticMessage.textContent = "Hebat! Semua bahan sudah siap! 🎉";
                createLoveAnimation(5);
            }
        }
        
        function startCookingTimer() {
            timeLeft = 60;
            const timer = document.getElementById('timer');
            const timerValue = document.getElementById('timerValue');
            const romanticMessage = document.getElementById('romanticMessage');
            
            timer.style.display = 'inline-block';
            timerValue.textContent = timeLeft;
            
            cookingTimer = setInterval(() => {
                timeLeft--;
                timerValue.textContent = timeLeft;
                
                if (timeLeft <= 0) {
                    clearInterval(cookingTimer);
                    timer.style.display = 'none';
                    const cookingStatus = document.getElementById('cookingStatus');
                    cookingStatus.innerHTML = '<div style="color: #32cd32; font-weight: bold;">✓ Masakan matang sempurna! 😋</div>';
                    createLoveAnimation(10);
                } else if (timeLeft <= 10) {
                    timer.style.background = 'linear-gradient(135deg, #ff4500, #dc143c)';
                    romanticMessage.textContent = "Hampir matang! Aell pasti suka! 💝";
                }
            }, 1000);
        }
        
        function nextStep() {
            if (currentStep === 1 && usedIngredients.size !== menuIngredients[currentMenu].length) {
                const romanticMessage = document.getElementById('romanticMessage');
                romanticMessage.textContent = "Masukkan semua bahan dulu ya sayang! 💖";
                return;
            }
            
            if (currentStep === 3 && timeLeft > 0) {
                const romanticMessage = document.getElementById('romanticMessage');
                romanticMessage.textContent = "Tunggu masakan matang dulu ya! ⏰";
                return;
            }
            
            if (currentStep < totalSteps) {
                if (currentStep === 3) {
                    clearInterval(cookingTimer);
                    const timer = document.getElementById('timer');
                    timer.style.display = 'none';
                }
                
                currentStep++;
                updateStep();
                
                // Create love animation
                createLoveAnimation();
            } else {
                finishCooking();
            }
        }
        
        function prevStep() {
            if (currentStep > 1) {
                if (currentStep === 3) {
                    clearInterval(cookingTimer);
                    const timer = document.getElementById('timer');
                    timer.style.display = 'none';
                }
                
                currentStep--;
                updateStep();
            }
        }
        
        function resetStep() {
            if (currentStep === 1) {
                usedIngredients.clear();
                updateStepContent();
            } else if (currentStep === 3) {
                clearInterval(cookingTimer);
                const timer = document.getElementById('timer');
                timer.style.display = 'none';
                updateStepContent();
            } else {
                updateStepContent();
            }
        }
        
        function finishCooking() {
            const cookingArea = document.getElementById('cookingArea');
            const resultScreen = document.getElementById('resultScreen');
            const finalDish = document.getElementById('finalDish');
            const completionMessage = document.getElementById('completionMessage');
            
            cookingArea.style.display = 'none';
            resultScreen.style.display = 'block';
            
            // Set final dish
            finalDish.textContent = finalDishes[currentMenu];
            completionMessage.textContent = `Selamat! ${getMenuName(currentMenu)} untuk Aell siap disajikan! 💖`;
            
            // Big love animation
            createLoveAnimation(20);
        }
        
        function getMenuName(menu) {
            const names = {
                mieayam: 'Mie Ayam',
                ayamgoreng: 'Ayam Goreng',
                brownies: 'Brownies Coklat',
                cookies: 'Cookies Renyah'
            };
            return names[menu];
        }
        
        function createLoveAnimation(count = 10) {
            const animation = document.getElementById('loveAnimation');
            animation.innerHTML = '';
            animation.style.display = 'block';
            
            const hearts = ['💖', '💕', '💗', '💓', '💞', '💝', '🩷', '❤️'];
            
            for (let i = 0; i < count; i++) {
                const particle = document.createElement('div');
                particle.className = 'love-particle';
                particle.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];
                
                const angle = Math.random() * Math.PI * 2;
                const distance = 50 + Math.random() * 150;
                const tx = Math.cos(angle) * distance;
                const ty = Math.sin(angle) * distance;
                
                particle.style.setProperty('--tx', `${tx}px`);
                particle.style.setProperty('--ty', `${ty}px`);
                particle.style.left = '50%';
                particle.style.top = '50%';
                particle.style.animationDelay = Math.random() * 0.5 + 's';
                
                animation.appendChild(particle);
            }
            
            setTimeout(() => {
                animation.style.display = 'none';
            }, 2000);
        }
        
        function restartGame() {
            currentStep = 1;
            currentMenu = '';
            usedIngredients.clear();
            const resultScreen = document.getElementById('resultScreen');
            const menuSelection = document.getElementById('menuSelection');
            
            resultScreen.style.display = 'none';
            menuSelection.style.display = 'grid';
            clearInterval(cookingTimer);
            const timer = document.getElementById('timer');
            timer.style.display = 'none';
        }
        
        function playAgain() {
            currentStep = 1;
            usedIngredients.clear();
            const resultScreen = document.getElementById('resultScreen');
            const cookingArea = document.getElementById('cookingArea');
            
            resultScreen.style.display = 'none';
            cookingArea.style.display = 'block';
            clearInterval(cookingTimer);
            const timer = document.getElementById('timer');
            timer.style.display = 'none';
            updateStep();
        }
        
        // Victory screen
        function showVictory() {
            document.getElementById('victoryScreen').classList.add('active');
        }
        
        function closeVictory() {
            document.getElementById('victoryScreen').classList.remove('active');
            closeGame();
        }
        
        // Event Listeners for Dapur Cinta
        document.addEventListener('DOMContentLoaded', function() {
            const nextBtn = document.getElementById('nextBtn');
            const prevBtn = document.getElementById('prevBtn');
            
            if (nextBtn) nextBtn.addEventListener('click', nextStep);
            if (prevBtn) prevBtn.addEventListener('click', prevStep);
        });
    </script>
</body>
</html>
