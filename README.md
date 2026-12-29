# ai-mera-dost-

<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mera AI Dost - Live Video Call</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body { background: #0f172a; color: #fff; height: 100vh; overflow: hidden; display: flex; flex-direction: column; }

    /* Live Camera Background */
    #videoContainer { position: relative; flex: 1; width: 100%; background: #000; overflow: hidden; }
    video { width: 100%; height: 100%; object-fit: cover; }

    /* Top Bar */
    .top-bar {
      position: absolute; top: 0; left: 0; right: 0; padding: 15px;
      display: flex; justify-content: space-between; align-items: center;
      background: linear-gradient(to bottom, rgba(0,0,0,0.7), transparent); z-index: 10;
    }
    .brand { font-weight: bold; font-size: 16px; display: flex; align-items: center; gap: 8px; }
    .dot { width: 10px; height: 10px; background: #22c55e; border-radius: 50%; display: inline-block; }
    .icon-btn {
      background: rgba(255,255,255,0.2); border: none; color: #fff;
      padding: 8px 12px; border-radius: 20px; font-size: 14px; cursor: pointer; backdrop-filter: blur(5px);
    }

    /* AI Avatar Orb */
    .ai-orb-wrapper {
      position: absolute; top: 70px; right: 15px; width: 100px; height: 120px;
      background: rgba(15, 23, 42, 0.85); border: 2px solid #38bdf8; border-radius: 16px;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      z-index: 10; box-shadow: 0 4px 15px rgba(0,0,0,0.5);
    }
    .orb {
      width: 50px; height: 50px; border-radius: 50%;
      background: radial-gradient(circle, #38bdf8, #0284c7);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .orb.speaking {
      animation: pulse 0.8s infinite alternate;
      box-shadow: 0 0 20px #38bdf8, 0 0 40px #0284c7;
    }
    @keyframes pulse { from { transform: scale(0.95); } to { transform: scale(1.15); } }
    .ai-label { font-size: 11px; margin-top: 8px; color: #bae6fd; font-weight: 600; }

    /* Subtitles / Chat Bubble */
    .subtitle-box {
      position: absolute; bottom: 130px; left: 15px; right: 15px;
      background: rgba(0, 0, 0, 0.72); padding: 12px 15px; border-radius: 12px;
      font-size: 14px; line-height: 1.4; max-height: 130px; overflow-y: auto;
      backdrop-filter: blur(6px); border: 1px solid rgba(255,255,255,0.15); z-index: 10;
    }
    .status-text { font-size: 12px; color: #94a3b8; margin-bottom: 4px; }

    /* Bottom Controls */
    .controls {
      position: absolute; bottom: 0; left: 0; right: 0; padding: 15px;
      background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
      display: flex; flex-direction: column; gap: 10px; z-index: 10;
    }
    .input-row { display: flex; gap: 8px; }
    input[type="text"] {
      flex: 1; padding: 10px 14px; border-radius: 25px; border: none;
      background: rgba(255,255,255,0.9); color: #0f172a; font-size: 14px; outline: none;
    }
    .mic-btn {
      width: 54px; height: 54px; border-radius: 50%; border: none;
      background: #ef4444; color: #fff; font-size: 22px; cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 12px rgba(239, 68, 68, 0.5); margin: 0 auto;
    }
    .mic-btn.listening { background: #22c55e; animation: pulse 0.6s infinite alternate; }
    .send-btn {
      background: #0284c7; color: #fff; border: none; padding: 0 18px;
      border-radius: 25px; font-weight: bold; cursor: pointer;
    }

    /* Settings Modal */
    .modal {
      display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85);
      z-index: 50; align-items: center; justify-content: center; padding: 20px;
    }
    .modal-content {
      background: #1e293b; padding: 20px; border-radius: 16px; width: 100%; max-width: 400px;
    }
    .modal-content h3 { margin-bottom: 10px; color: #38bdf8; }
    .modal-content p { font-size: 13px; color: #cbd5e1; margin-bottom: 12px; line-height: 1.4; }
    .modal-content input { width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #fff; margin-bottom: 15px; }
    .modal-actions { display: flex; justify-content: flex-end; gap: 10px; }
  </style>
</head>
<body>

  <div id="videoContainer">
    <video id="cameraFeed" autoplay playsinline muted></video>
    <canvas id="snapshotCanvas" style="display:none;"></canvas>

    <div class="top-bar">
      <div class="brand"><span class="dot"></span> Mera AI Dost</div>
      <div style="display:flex; gap:8px;">
        <button class="icon-btn" onclick="switchCamera()">🔄 कैमरा</button>
        <button class="icon-btn" onclick="openSettings()">⚙️ API Key</button>
      </div>
    </div>

    <div class="ai-orb-wrapper">
      <div id="aiOrb" class="orb"></div>
      <div class="ai-label">AI दोस्त लाइव</div>
    </div>

    <div class="subtitle-box">
      <div id="statusText" class="status-text">तैयार है! माइक दबाएं या नीचे लिखें...</div>
      <div id="aiResponse">नमस्ते दोस्त! मैं तुम्हारा पर्सनल AI असिस्टेंट हूँ। मुझे कैमरा दिखाओ या कुछ भी पूछो—चाहे 'Abhyas Mantra 36' के लिए वीडियो आइडिया हो या कोई भी सवाल!</div>
    </div>

    <div class="controls">
      <button id="micBtn" class="mic-btn" onclick="toggleListening()">🎤</button>
      <div class="input-row">
        <input type="text" id="textInput" placeholder="यहाँ लिखकर भी पूछ सकते हैं..." onkeypress="if(event.key==='Enter') sendText()" />
        <button class="send-btn" onclick="sendText()">भेजें</button>
      </div>
    </div>
  </div>

  <!-- Settings Modal -->
  <div id="settingsModal" class="modal">
    <div class="modal-content">
      <h3>Google Gemini API Key डालें</h3>
      <p>Google AI Studio से अपनी फ्री API Key कॉपी करके यहाँ पेस्ट करें ताकि आपका AI दोस्त आपको देख और सुन सके:</p>
      <input type="password" id="apiKeyInput" placeholder="AIzaSy..." />
      <div class="modal-actions">
        <button class="icon-btn" onclick="closeSettings()">बंद करें</button>
        <button class="send-btn" style="padding:8px 16px;" onclick="saveApiKey()">सेव करें</button>
      </div>
    </div>
  </div>

  <script>
    let currentFacingMode = "user";
    let stream = null;
    let recognition = null;
    let isListening = false;

    const video = document.getElementById("cameraFeed");
    const canvas = document.getElementById("snapshotCanvas");
    const statusText = document.getElementById("statusText");
    const aiResponseEl = document.getElementById("aiResponse");
    const aiOrb = document.getElementById("aiOrb");
    const micBtn = document.getElementById("micBtn");

    // 1. Start Camera
    async function startCamera() {
      if (stream) {
        stream.getTracks().forEach(track => track.stop());
      }
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: currentFacingMode },
          audio: false
        });
        video.srcObject = stream;
      } catch (err) {
        statusText.innerText = "कैमरा परमिशन नहीं मिली। ब्राउज़र में Camera Allow करें।";
      }
    }

    function switchCamera() {
      currentFacingMode = currentFacingMode === "user" ? "environment" : "user";
      startCamera();
    }

    // 2. Capture Frame from Video
    function captureFrameBase64() {
      if (!video.videoWidth) return null;
      canvas.width = 480;
      canvas.height = (video.videoHeight / video.videoWidth) * 480;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
      return canvas.toDataURL("image/jpeg", 0.7).split(",")[1];
    }

    // 3. Speech Recognition (Hindi)
    function setupSpeechRecognition() {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRecognition) {
        statusText.innerText = "आपका ब्राउज़र वॉइस इनपुट सपोर्ट नहीं करता, कृपया टाइप करें।";
        return;
      }
      recognition = new SpeechRecognition();
      recognition.lang = "hi-IN";
      recognition.interimResults = false;

      recognition.onstart = () => {
        isListening = true;
        micBtn.classList.add("listening");
        statusText.innerText = "सुन रहा हूँ... बोलिए दोस्त!";
      };

      recognition.onresult = (event) => {
        const transcript = event.results[0][0].transcript;
        statusText.innerText = "आपने कहा: " + transcript;
        askGemini(transcript);
      };

      recognition.onerror = () => {
        statusText.innerText = "आवाज़ साफ़ नहीं आई, फिर से माइक दबाएं।";
      };

      recognition.onend = () => {
        isListening = false;
        micBtn.classList.remove("listening");
      };
    }

    function toggleListening() {
      window.speechSynthesis.cancel();
      if (!recognition) setupSpeechRecognition();
      if (isListening) {
        recognition.stop();
      } else {
        recognition.start();
      }
    }

    function sendText() {
      const input = document.getElementById("textInput");
      const text = input.value.trim();
      if (!text) return;
      input.value = "";
      statusText.innerText = "आपने पूछा: " + text;
      askGemini(text);
    }

    // 4. Ask Gemini API with Camera Image
    async function askGemini(userMessage) {
      const apiKey = localStorage.getItem("gemini_api_key");
      if (!apiKey) {
        openSettings();
        statusText.innerText = "कृपया पहले ऊपर '⚙️ API Key' में अपनी चाबी डालें।";
        return;
      }

      statusText.innerText = "AI दोस्त सोच रहा है...";
      const imageBase64 = captureFrameBase64();

