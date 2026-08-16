<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SalesTone - 営業マンの声の壁打ちアプリ</title>
    <!-- Tone.js の読み込み -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        :root {
            --primary: #5c7cfa;
            --bg: #f8f9fa;
            --card-bg: #ffffff;
            --text: #343a40;
            --border: #e9ecef;
        }
        body {
            font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', Meiryo, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .container {
            background-color: var(--card-bg);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            max-width: 500px;
            width: 100%;
            text-align: center;
        }
        h1 { font-size: 24px; color: var(--text); margin-bottom: 10px; }
        p.subtitle { color: #868e96; font-size: 14px; margin-bottom: 30px; }
        
        .controls { display: flex; gap: 15px; justify-content: center; margin-bottom: 30px; }
        button {
            padding: 12px 24px;
            border: none;
            border-radius: 30px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        #recordBtn { background-color: #ff6b6b; color: white; }
        #recordBtn.recording { background-color: #c92a2a; animation: pulse 1.5s infinite; }
        #playBtn { background-color: var(--primary); color: white; display: none; }
        #playBtn:disabled { background-color: #a5d8ff; cursor: not-allowed; }
        
        .feedback-box {
            background-color: var(--bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 30px;
            display: none;
        }
        .feedback-title { font-weight: bold; margin-bottom: 10px; font-size: 18px; }
        #feedbackText { font-size: 15px; line-height: 1.6; }
        
        .pitch-control { display: none; text-align: left; margin-top: 20px; }
        .pitch-control label { font-size: 14px; font-weight: bold; display: block; margin-bottom: 10px; }
        input[type=range] { width: 100%; cursor: pointer; }

        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(255, 107, 107, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(255, 107, 107, 0); }
            100% { box-shadow: 0 0 0 0 rgba(255, 107, 107, 0); }
        }
    </style>
</head>
<body>

<div class="container">
    <h1>SalesTone</h1>
    <p class="subtitle">相手に響く「声のトーン」を科学する</p>

    <div class="controls">
        <button id="recordBtn">録音開始</button>
        <button id="playBtn">再生する</button>
    </div>

    <div id="feedbackBox" class="feedback-box">
        <div class="feedback-title" id="feedbackTitle">分析結果</div>
        <div id="feedbackText"></div>
    </div>

    <div id="pitchControl" class="pitch-control">
        <label for="pitchSlider">自分の声のピッチを変えてみる (半音単位: <span id="pitchValue">0</span>)</label>
        <input type="range" id="pitchSlider" min="-12" max="12" value="0" step="1">
        <p style="font-size: 12px; color: #868e96; margin-top: 8px;">
            ※スライダーを動かしてから「再生」を押すと、声の印象がどう変わるか体験できます。
        </p>
    </div>
</div>

<script>
    let mediaRecorder;
    let audioChunks = [];
    let isRecording = false;
    let player;
    let pitchShift;
    
    // Web Audio APIのコンテキスト（解析用）
    let audioCtx;
    let analyser;
    let frequencyData;
    let avgFrequencies = [];

    const recordBtn = document.getElementById('recordBtn');
    const playBtn = document.getElementById('playBtn');
    const feedbackBox = document.getElementById('feedbackBox');
    const feedbackTitle = document.getElementById('feedbackTitle');
    const feedbackText = document.getElementById('feedbackText');
    const pitchControl = document.getElementById('pitchControl');
    const pitchSlider = document.getElementById('pitchSlider');
    const pitchValue = document.getElementById('pitchValue');

    // Tone.jsのセットアップ
    pitchShift = new Tone.PitchShift(0).toDestination();

    recordBtn.addEventListener('click', async () => {
        if (!isRecording) {
            await startRecording();
        } else {
            stopRecording();
        }
    });

    pitchSlider.addEventListener('input', (e) => {
        pitchValue.textContent = e.target.value;
        pitchShift.pitch = parseInt(e.target.value);
    });

    playBtn.addEventListener('click', async () => {
        await Tone.start();
        if (player && player.loaded) {
            player.start();
        }
    });

    async function startRecording() {
        try {
            // マイクへのアクセス要求
            const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
            
            // 解析用のAudioContext設定
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            const source = audioCtx.createMediaStreamSource(stream);
            analyser = audioCtx.createAnalyser();
            analyser.fftSize = 2048;
            source.connect(analyser);
            frequencyData = new Uint8Array(analyser.frequencyBinCount);
            avgFrequencies = [];

            // 録音用のMediaRecorder設定
            mediaRecorder = new MediaRecorder(stream);
            audioChunks = [];

            mediaRecorder.ondataavailable = event => {
                if (event.data.size > 0) {
                    audioChunks.push(event.data);
                }
            };

            mediaRecorder.onstop = processAudio;

            mediaRecorder.start();
            isRecording = true;
            recordBtn.textContent = "録音停止";
            recordBtn.classList.add("recording");
            playBtn.style.display = "none";
            feedbackBox.style.display = "none";
            pitchControl.style.display = "none";
            
            // 録音中の周波数をモニタリング
            analyzeFrequency();

        } catch (err) {
            alert("マイクのアクセスが許可されていません。設定を確認してください。");
            console.error(err);
        }
    }

    function stopRecording() {
        mediaRecorder.stop();
        isRecording = false;
        recordBtn.textContent = "再録音";
        recordBtn.classList.remove("recording");
        
        // 解析を停止
        if (audioCtx) {
            audioCtx.close();
        }
    }

    function analyzeFrequency() {
        if (!isRecording) return;
        requestAnimationFrame(analyzeFrequency);
        analyser.getByteFrequencyData(frequencyData);
        
        // 簡易的に全体のエネルギー（音の強さ）の平均を取得
        let sum = 0;
        for (let i = 0; i < frequencyData.length; i++) {
            sum += frequencyData[i];
        }
        let average = sum / frequencyData.length;
        if (average > 0) {
            avgFrequencies.push(average);
        }
    }

    async function processAudio() {
        const audioBlob = new Blob(audioChunks, { type: 'audio/webm' });
        const audioUrl = URL.createObjectURL(audioBlob);

        // Tone.jsのPlayerに読み込む
        if (player) {
            player.dispose();
        }
        player = new Tone.Player(audioUrl).connect(pitchShift);

        // 音声の解析結果からフィードバックを生成
        generateFeedback();

        playBtn.style.display = "inline-block";
        feedbackBox.style.display = "block";
        pitchControl.style.display = "block";
    }

    function generateFeedback() {
        // 声の「張り（エネルギー）」を計算
        if (avgFrequencies.length === 0) {
            feedbackTitle.textContent = "測定エラー";
            feedbackTitle.style.color = "#495057";
            feedbackText.innerHTML = "声が小さすぎるか、マイクが音声を拾えませんでした。もう少しマイクに近づいて話してください。";
            return;
        }

        const totalEnergy = avgFrequencies.reduce((a, b) => a + b, 0) / avgFrequencies.length;

        // B2B営業・CXO向けを想定した簡易ロジック
        if (totalEnergy < 15) {
            feedbackTitle.textContent = "少し自信なげに聞こえるかもしれません";
            feedbackTitle.style.color = "#495057";
            feedbackText.innerHTML = "声の張りが弱めです。CXOクラスにアプローチする際は、落ち着きつつも「肚（はら）から声を出す」ことで、信頼感と説得力がぐっと増します。<br><br><b>💡Tip:</b> 自分の声を少し高く設定して再生してみてください。明るい印象の感覚が掴めます。";
        } else if (totalEnergy > 45) {
            feedbackTitle.textContent = "少し圧が強いかもしれません";
            feedbackTitle.style.color = "#ff6b6b";
            feedbackText.innerHTML = "声の張りが非常に強いです。熱意は伝わりますが、エグゼクティブ相手には少し威圧感を与える可能性があります。手書きの手紙のような「温かみ」と「余白」を声にも持たせてみましょう。<br><br><b>💡Tip:</b> 自分の声を少し低く（-2程度）して再生し、落ち着いたトーンを確認してみてください。";
        } else {
            feedbackTitle.textContent = "素晴らしい「セールストーン」です！";
            feedbackTitle.style.color = "#2b8a3e";
            feedbackText.innerHTML = "程よい張りと落ち着きがあります。このトーンなら、相手に警戒されず、スムーズに言葉が届くはずです。この感覚を維持してください。<br><br><b>💡Tip:</b> さらに親しみやすさを出したい場合はピッチを+1に、より重厚感を出したい場合は-1にして違いを試してください。";
        }
    }
</script>

</body>
</html>
