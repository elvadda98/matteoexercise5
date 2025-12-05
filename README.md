<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Workplace & Sports English Vocabulary</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #009688 0%, #4CAF50 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #00796b, #009688);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #00796b, #009688);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 121, 107, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #e0f2f1, #e8f5e9);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #009688;
            box-shadow: 0 4px 15px rgba(0, 150, 136, 0.2);
        }

        .word-bank h3 {
            color: #00796b;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #009688, #00796b);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(0, 150, 136, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 150, 136, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #009688;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #00796b;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #FF9800;
            background: #FFF3E0;
        }

        .fill-blank.incorrect {
            border-color: #F44336;
            background: #FFEBEE;
        }

        .fill-blank-pron {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            display: inline-block;
        }

        .fill-blank-pron.correct {
            border-color: #FF9800;
            background: #FFF3E0;
        }

        .fill-blank-pron.incorrect {
            border-color: #F44336;
            background: #FFEBEE;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #00796b;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #009688;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(0, 150, 136, 0.2);
        }

        .match-item.selected {
            background: #e0f2f1;
            border-color: #009688;
        }

        .match-item.matched {
            background: #FF9800;
            color: white;
            border-color: #FF9800;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #009688, #00796b);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 150, 136, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 150, 136, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #F44336, #D32F2F);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #E8F5E9;
            color: #2E7D32;
            border: 1px solid #C8E6C9;
        }

        .feedback.incorrect {
            background: #FFEBEE;
            color: #C62828;
            border: 1px solid #FFCDD2;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #009688, #00796b);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(0, 150, 136, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #00796b;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #009688;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #009688;
            margin-top: 10px;
        }

        .italian-word {
            background-color: #FFF3E0;
            padding: 5px 10px;
            border-radius: 5px;
            font-weight: bold;
            color: #EF6C00;
            display: inline-block;
            margin-top: 5px;
        }

        .audio-btn {
            margin-top: 10px;
            padding: 8px 16px;
            border-radius: 20px;
            border: none;
            cursor: pointer;
            background: linear-gradient(135deg, #FF9800, #F57C00);
            color: white;
            font-weight: bold;
            font-size: 14px;
            box-shadow: 0 3px 10px rgba(255, 152, 0, 0.4);
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .audio-btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 5px 15px rgba(255, 152, 0, 0.5);
        }

        .pron-btn-mic {
            padding: 6px 12px;
            border-radius: 18px;
            border: none;
            cursor: pointer;
            background: linear-gradient(135deg, #009688, #00796b);
            color: white;
            font-weight: bold;
            font-size: 14px;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            margin-left: 5px;
        }

        .pron-btn-mic:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(0, 150, 136, 0.4);
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 220px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/27</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Workplace & Sports English</h1>
            <p>Practice useful English words for work and football matches!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary', event)">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps', event)">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching', event)">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('fill-gaps-pron', event)">Fill in the Gaps (Pronunciation)</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #00796b;">Vocabulary Words and Meanings</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>operation (operazione chirurgica)</h3>
                    <p><strong>Definition:</strong> A medical procedure in which a doctor cuts into the body to treat a problem.</p>
                    <p class="italian-word">Italian: operazione (chirurgica)</p>
                    <button class="audio-btn" data-word="operation" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Used when talking about surgery in a hospital.</p>
                    <p class="example"><strong>Example:</strong> "She had an operation on her knee last year."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>company (azienda)</h3>
                    <p><strong>Definition:</strong> A business or organization that sells products or services.</p>
                    <p class="italian-word">Italian: azienda</p>
                    <button class="audio-btn" data-word="company" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Used to talk about where you work or different businesses.</p>
                    <p class="example"><strong>Example:</strong> "He works for a big technology company."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>injury (infortunio)</h3>
                    <p><strong>Definition:</strong> Physical harm to someone's body.</p>
                    <p class="italian-word">Italian: infortunio</p>
                    <button class="audio-btn" data-word="injury" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Common in sports or accidents.</p>
                    <p class="example"><strong>Example:</strong> "He has a serious injury and can't play this week."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>at home (partita in casa)</h3>
                    <p><strong>Definition:</strong> When a team plays a match in its own stadium.</p>
                    <p class="italian-word">Italian: giocare in casa</p>
                    <button class="audio-btn" data-word="at home" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Used in sports, especially football.</p>
                    <p class="example"><strong>Example:</strong> "We are playing at home this Saturday."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>away (partita in trasferta)</h3>
                    <p><strong>Definition:</strong> When a team plays a match in the other team's stadium.</p>
                    <p class="italian-word">Italian: in trasferta / fuori casa</p>
                    <button class="audio-btn" data-word="away" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Opposite of "at home" in sports.</p>
                    <p class="example"><strong>Example:</strong> "Next week we have a difficult away match."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>owner (proprietario)</h3>
                    <p><strong>Definition:</strong> A person who owns something, for example a company, house, or restaurant.</p>
                    <p class="italian-word">Italian: proprietario</p>
                    <button class="audio-btn" data-word="owner" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Used to talk about the person who has legal control of something.</p>
                    <p class="example"><strong>Example:</strong> "The owner of the café is very friendly."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>canteen (mensa aziendale)</h3>
                    <p><strong>Definition:</strong> A place in a company, school, or factory where people eat meals.</p>
                    <p class="italian-word">Italian: mensa aziendale</p>
                    <button class="audio-btn" data-word="canteen" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Common in workplaces and schools.</p>
                    <p class="example"><strong>Example:</strong> "We have lunch at the company canteen every day."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>car park (parcheggio)</h3>
                    <p><strong>Definition:</strong> An area or building where people can leave their cars.</p>
                    <p class="italian-word">Italian: parcheggio</p>
                    <button class="audio-btn" data-word="car park" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Often used for public or company parking areas.</p>
                    <p class="example"><strong>Example:</strong> "There is a big car park behind the office."</p>
                </div>

                <div class="vocabulary-item">
                    <h3>cashless (senza contanti)</h3>
                    <p><strong>Definition:</strong> Using only cards or digital payments, not cash.</p>
                    <p class="italian-word">Italian: senza contanti</p>
                    <button class="audio-btn" data-word="cashless" onclick="speakEnglish(this.dataset.word)">
                        <i class="fas fa-volume-up"></i> Listen in English
                    </button>
                    <p><strong>Usage:</strong> Many modern shops, stadiums, or cafés are cashless.</p>
                    <p class="example"><strong>Example:</strong> "The stadium is completely cashless, so you must pay by card."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section (Writing) -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">operation</span>
                    <span class="word-option">company</span>
                    <span class="word-option">injury</span>
                    <span class="word-option">at home</span>
                    <span class="word-option">away</span>
                    <span class="word-option">owner</span>
                    <span class="word-option">canteen</span>
                    <span class="word-option">car park</span>
                    <span class="word-option">cashless</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #00796b;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="operation" onclick="selectMatch(this)">operation</div>
                    <div class="match-item" data-word="company" onclick="selectMatch(this)">company</div>
                    <div class="match-item" data-word="injury" onclick="selectMatch(this)">injury</div>
                    <div class="match-item" data-word="at home" onclick="selectMatch(this)">at home</div>
                    <div class="match-item" data-word="away" onclick="selectMatch(this)">away</div>
                    <div class="match-item" data-word="owner" onclick="selectMatch(this)">owner</div>
                    <div class="match-item" data-word="canteen" onclick="selectMatch(this)">canteen</div>
                    <div class="match-item" data-word="car park" onclick="selectMatch(this)">car park</div>
                    <div class="match-item" data-word="cashless" onclick="selectMatch(this)">cashless</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Fill in the Gaps (Pronunciation) Section -->
        <div id="fill-gaps-pron" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-microphone icon"></i> Pronunciation Gaps – Use these words:</h3>
                <div class="word-options">
                    <span class="word-option">operation</span>
                    <span class="word-option">company</span>
                    <span class="word-option">injury</span>
                    <span class="word-option">at home</span>
                    <span class="word-option">away</span>
                    <span class="word-option">owner</span>
                    <span class="word-option">canteen</span>
                    <span class="word-option">car park</span>
                    <span class="word-option">cashless</span>
                </div>
                <p style="margin-top: 10px; text-align:center;">
                    🎤 Say the correct word to fill each gap. You don't type, you speak!
                </p>
            </div>

            <div id="pron-gaps-container">
                <!-- Pronunciation sentences will be inserted here -->
            </div>

            <button class="reset-btn" onclick="resetPronunciation()">Reset Pronunciation Exercise</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let pronFillCorrect = 0;
        let pronCorrectFlags = [];

        // Text-to-speech for English
        function speakEnglish(text) {
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = "en-GB"; // or "en-US" if you prefer
            speechSynthesis.speak(utterance);
        }

        // Speech recognition for pronunciation gaps
        let recognition;
        if ("webkitSpeechRecognition" in window) {
            recognition = new webkitSpeechRecognition();
        } else if ("SpeechRecognition" in window) {
            recognition = new SpeechRecognition();
        }
        if (recognition) {
            recognition.lang = "en-GB";
            recognition.interimResults = false;
            recognition.maxAlternatives = 1;
        }

        // Definitions for the matching game
        const definitions = [
            { meaning: "operation", text: "A medical procedure in which a doctor cuts into the body to treat a problem." },
            { meaning: "company", text: "A business or organization that sells products or services." },
            { meaning: "injury", text: "Physical harm to someone's body, often from an accident or sport." },
            { meaning: "at home", text: "When a team plays a match in its own stadium." },
            { meaning: "away", text: "When a team plays a match in the other team's stadium." },
            { meaning: "owner", text: "A person who owns something, like a business or building." },
            { meaning: "canteen", text: "A place in a company or school where people eat meals." },
            { meaning: "car park", text: "An area or building where people can leave their cars." },
            { meaning: "cashless", text: "Using only cards or digital payments, not cash." }
        ];

        // Sentences for the fill-in-the-blanks (writing) game
        const sentences = [
            { 
                text: "The football player needed an <input type='text' class='fill-blank' data-answer='operation' placeholder='answer'> after his serious knee problem.", 
                answer: "operation" 
            },
            { 
                text: "I work for a small <input type='text' class='fill-blank' data-answer='company' placeholder='answer'> in Milan.", 
                answer: "company" 
            },
            { 
                text: "She can’t run because of an <input type='text' class='fill-blank' data-answer='injury' placeholder='answer'> she got last week.", 
                answer: "injury" 
            },
            { 
                text: "Our team is playing <input type='text' class='fill-blank' data-answer='at home' placeholder='answer'> this weekend.", 
                answer: "at home" 
            },
            { 
                text: "Next week we play <input type='text' class='fill-blank' data-answer='away' placeholder='answer'> against a strong team.", 
                answer: "away" 
            },
            { 
                text: "The <input type='text' class='fill-blank' data-answer='owner' placeholder='answer'> of the restaurant is very friendly.", 
                answer: "owner" 
            },
            { 
                text: "Employees usually eat lunch in the company <input type='text' class='fill-blank' data-answer='canteen' placeholder='answer'>.", 
                answer: "canteen" 
            },
            { 
                text: "You can park your car in the <input type='text' class='fill-blank' data-answer='car park' placeholder='answer'> behind the building.", 
                answer: "car park" 
            },
            { 
                text: "The café is completely <input type='text' class='fill-blank' data-answer='cashless' placeholder='answer'>, so you must pay by card.", 
                answer: "cashless" 
            }
        ];

        // Sentences for the pronunciation fill-in-the-gaps game (different contexts)
        const pronSentences = [
            {
                before: "The doctor said the ___ would take about three hours.",
                answer: "operation"
            },
            {
                before: "This ___ has offices in London, Rome, and Paris.",
                answer: "company"
            },
            {
                before: "Because of his ankle ___, he can't train this month.",
                answer: "injury"
            },
            {
                before: "We feel more confident when we play ___.",
                answer: "at home"
            },
            {
                before: "It's always harder to win when we play ___.",
                answer: "away"
            },
            {
                before: "The ___ of the football club invested a lot of money.",
                answer: "owner"
            },
            {
                before: "Most employees eat in the staff ___.",
                answer: "canteen"
            },
            {
                before: "The underground station has a big ___ next to it.",
                answer: "car park"
            },
            {
                before: "The stadium is now completely ___, so bring your card or phone.",
                answer: "cashless"
            }
        ];

        // Normalize user answers / transcripts
        function normalizeUserAnswer(answer) {
            const userAnswer = answer.toLowerCase().trim();

            if (userAnswer === "carpark" || userAnswer === "the car park") {
                return "car park";
            }
            if (userAnswer === "at home match" || userAnswer === "home" || userAnswer === "at home game") {
                return "at home";
            }
            if (userAnswer === "away match" || userAnswer === "away game") {
                return "away";
            }
            return userAnswer;
        }

        // Shuffle array (Fisher–Yates)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize fill-in-the-blanks (writing)
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            const shuffledSentences = shuffleArray([...sentences]); // use all 9

            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Fill in the blank ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize matching game
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        // Initialize pronunciation fill-in-the-blanks
        function initPronunciationBlanks() {
            const container = document.getElementById('pron-gaps-container');
            container.innerHTML = '';
            pronCorrectFlags = pronSentences.map(() => false);
            pronFillCorrect = 0;
            updateScore();

            pronSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Pronunciation blank ${index + 1}:</h3>
                    <p>
                        ${sentence.before.replace("___", `<span id="pron-blank-${index}" class="fill-blank-pron">______</span>`)}
                        <button class="pron-btn-mic" onclick="recordPronunciation(${index})">
                            <i class="fas fa-microphone"></i> Speak
                        </button>
                    </p>
                    <div class="feedback" id="pron-feedback-${index}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        function showSection(sectionId, evt) {
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            document.getElementById(sectionId).classList.add('active');
            
            if (evt && evt.target) {
                evt.target.classList.add('active');
            }
            
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
                fillBlanksCorrect = 0;
            }
            
            if (sectionId === 'matching') {
                initMatchingGame();
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                matchingCorrect = 0;
                document.getElementById('matching-feedback').style.display = 'none';
            }

            if (sectionId === 'fill-gaps-pron') {
                initPronunciationBlanks();
            }
            
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswerRaw = blank.value;
                const userAnswerNormalized = normalizeUserAnswer(userAnswerRaw);
                const correctAnswer = blank.dataset.answer.toLowerCase();
                const correctNormalized = correctAnswer.toLowerCase();

                if (userAnswerNormalized === correctNormalized) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswerNormalized === correctNormalized) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}".`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        // Pronunciation-based fill-in-the-gaps
        function recordPronunciation(index) {
            const expected = pronSentences[index].answer.toLowerCase();
            const blankEl = document.getElementById(`pron-blank-${index}`);
            const feedback = document.getElementById(`pron-feedback-${index}`);

            if (!recognition) {
                alert("Speech recognition is not supported in this browser.");
                return;
            }

            feedback.textContent = "Listening...";
            feedback.className = "";
            feedback.style.display = "block";

            recognition.start();

            recognition.onresult = function(event) {
                const transcriptRaw = event.results[0][0].transcript;
                const transcriptNorm = normalizeUserAnswer(transcriptRaw);
                const expectedNorm = expected.toLowerCase();

                if (transcriptNorm === expectedNorm) {
                    blankEl.textContent = pronSentences[index].answer;
                    blankEl.classList.remove('incorrect');
                    blankEl.classList.add('correct');

                    feedback.textContent = `✅ Correct! You said "${transcriptRaw}".`;
                    feedback.className = "feedback correct";

                    if (!pronCorrectFlags[index]) {
                        pronCorrectFlags[index] = true;
                        pronFillCorrect++;
                        updateScore();
                    }
                } else {
                    blankEl.classList.remove('correct');
                    blankEl.classList.add('incorrect');
                    feedback.textContent = `❌ Incorrect. You said "${transcriptRaw}". Try again.`;
                    feedback.className = "feedback incorrect";
                }
            };

            recognition.onerror = function() {
                feedback.textContent = "Error during recognition. Please try again.";
                feedback.className = "feedback incorrect";
                feedback.style.display = "block";
            };
        }

        function resetPronunciation() {
            initPronunciationBlanks();
        }

        function updateScore() {
            // 9 fill-blanks (writing) + 9 matching + 9 pronunciation = 27 max
            score = fillBlanksCorrect + matchingCorrect + pronFillCorrect;
            document.getElementById('score').textContent = score;
        }
        
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
            initPronunciationBlanks();
        }
    </script>
</body>
</html>
