# GTA-6<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Lecteur TikTok - Liste de visionnage</title>
  <style>
    :root {
      --bg: #0f0f13;
      --card: #1a1a22;
      --text: #ffffff;
      --muted: #8e8e9e;
      --accent: #fe2c55;
      --accent-hover: #e02046;
      --success: #00f2ea;
      --border: #2c2c38;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 16px;
    }

    .app-container {
      width: 100%;
      max-width: 480px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    header {
      background: var(--card);
      padding: 16px;
      border-radius: 16px;
      border: 1px solid var(--border);
    }

    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 1.1rem;
      font-weight: 700;
    }

    .stats {
      font-size: 0.85rem;
      color: var(--success);
      font-weight: 600;
    }

    .progress-bar {
      width: 100%;
      height: 6px;
      background: var(--border);
      border-radius: 99px;
      overflow: hidden;
      margin-bottom: 12px;
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--success), var(--accent));
      width: 0%;
      transition: width 0.3s ease;
    }

    .filter-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .filter-row label {
      display: flex;
      align-items: center;
      gap: 6px;
      cursor: pointer;
    }

    .reset-btn {
      background: none;
      border: none;
      color: var(--muted);
      text-decoration: underline;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .viewer-card {
      background: var(--card);
      border-radius: 16px;
      border: 1px solid var(--border);
      padding: 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 560px;
      justify-content: space-between;
    }

    .video-header {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .video-counter {
      font-weight: 700;
      font-size: 1rem;
      background: var(--border);
      padding: 4px 12px;
      border-radius: 99px;
    }

    .external-link {
      color: var(--success);
      text-decoration: none;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .embed-wrapper {
      width: 100%;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      border-radius: 12px;
      background: #000;
      min-height: 450px;
      position: relative;
    }

    .loader {
      color: var(--muted);
      font-size: 0.9rem;
      text-align: center;
      padding: 20px;
    }

    .fallback-box {
      text-align: center;
      padding: 24px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      align-items: center;
    }

    .fallback-btn {
      background: var(--accent);
      color: white;
      text-decoration: none;
      padding: 12px 20px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
    }

    .seen-toggle {
      width: 100%;
      margin-top: 14px;
      padding: 14px;
      border-radius: 12px;
      border: 2px solid var(--border);
      background: rgba(255, 255, 255, 0.03);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      cursor: pointer;
      transition: all 0.2s ease;
      user-select: none;
    }

    .seen-toggle.checked {
      border-color: var(--success);
      background: rgba(0, 242, 234, 0.1);
    }

    .seen-toggle input[type="checkbox"] {
      width: 20px;
      height: 20px;
      accent-color: var(--success);
      cursor: pointer;
    }

    .seen-toggle span {
      font-weight: 600;
      font-size: 1rem;
    }

    .nav-controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      width: 100%;
    }

    .nav-btn {
      padding: 14px;
      border: none;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: opacity 0.2s, transform 0.1s;
    }

    .nav-btn:active {
      transform: scale(0.98);
    }

    .nav-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    .btn-prev {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-next {
      background: var(--accent);
      color: white;
    }

    .empty-state {
      text-align: center;
      padding: 40px 20px;
      color: var(--muted);
    }
  </style>
</head>
<body>

  <div class="app-container">
    <header>
      <div class="header-top">
        <h1>Ma Liste TikTok</h1>
        <span class="stats" id="statsText">0 / 28 vues</span>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" id="progressFill"></div>
      </div>
      <div class="filter-row">
        <label>
          <input type="checkbox" id="hideSeenFilter">
          Masquer les déjà vues
        </label>
        <button class="reset-btn" id="resetBtn">Tout réinitialiser</button>
      </div>
    </header>

    <main class="viewer-card" id="viewerCard">
      <div class="video-header">
        <span class="video-counter" id="videoCounter">Vidéo 1 / 28</span>
        <a href="#" target="_blank" rel="noopener noreferrer" class="external-link" id="directLink">Ouvrir sur TikTok ↗</a>
      </div>

      <div class="embed-wrapper" id="embedWrapper">
        <div class="loader">Chargement de la vidéo...</div>
      </div>

      <label class="seen-toggle" id="seenLabel">
        <input type="checkbox" id="seenCheckbox">
        <span id="seenText">Marquer comme déjà vu</span>
      </label>
    </main>

    <div class="nav-controls">
      <button class="nav-btn btn-prev" id="prevBtn">← Précédent</button>
      <button class="nav-btn btn-next" id="nextBtn">Suivant →</button>
    </div>
  </div>

  <script>
    const videos = [
      "https://vm.tiktok.com/ZN8xVthtf/",
      "https://vm.tiktok.com/ZN8xVP6vA/",
      "https://vm.tiktok.com/ZN8xVfw3U/",
      "https://vm.tiktok.com/ZN8xVCTLH/",
      "https://vm.tiktok.com/ZN8xVpfaj/",
      "https://vm.tiktok.com/ZN8xV9nnr/",
      "https://vm.tiktok.com/ZN8xV43TK/",
      "https://vm.tiktok.com/ZN8xVHC2L/",
      "https://vm.tiktok.com/ZN8xVp9WN/",
      "https://vm.tiktok.com/ZN8xVHUe2/",
      "https://vm.tiktok.com/ZN8xVgEHf/",
      "https://vm.tiktok.com/ZN8xVmajR/",
      "https://vm.tiktok.com/ZN8xVCyGE/",
      "https://vm.tiktok.com/ZN8xVnnWW/",
      "https://vm.tiktok.com/ZN8xV9qGt/",
      "https://vm.tiktok.com/ZN8xVU2wb/",
      "https://vm.tiktok.com/ZN8xVUdVy/",
      "https://vm.tiktok.com/ZN8xVVroK/",
      "https://vm.tiktok.com/ZN8xVpBas/",
      "https://vm.tiktok.com/ZN8xVmxr2/",
      "https://vm.tiktok.com/ZN8xVDB1t/",
      "https://vm.tiktok.com/ZN8xVbEQs/",
      "https://vm.tiktok.com/ZN8xVu1DF/",
      "https://vm.tiktok.com/ZN8xVHwyk/",
      "https://vm.tiktok.com/ZN8xVgrRH/",
      "https://vm.tiktok.com/ZN8xVuS5d/",
      "https://vm.tiktok.com/ZN8xVtknN/",
      "https://vm.tiktok.com/ZN8xVqRGt/"
    ];

    const STORAGE_KEY_SEEN = "tiktok_viewer_seen_v1";
    const STORAGE_KEY_INDEX = "tiktok_viewer_index_v1";

    let seenMap = JSON.parse(localStorage.getItem(STORAGE_KEY_SEEN)) || {};
    let currentIndex = parseInt(localStorage.getItem(STORAGE_KEY_INDEX), 10) || 0;
    let hideSeen = false;

    const embedWrapper = document.getElementById("embedWrapper");
    const videoCounter = document.getElementById("videoCounter");
    const directLink = document.getElementById("directLink");
    const seenCheckbox = document.getElementById("seenCheckbox");
    const seenLabel = document.getElementById("seenLabel");
    const seenText = document.getElementById("seenText");
    const prevBtn = document.getElementById("prevBtn");
    const nextBtn = document.getElementById("nextBtn");
    const statsText = document.getElementById("statsText");
    const progressFill = document.getElementById("progressFill");
    const hideSeenFilter = document.getElementById("hideSeenFilter");
    const resetBtn = document.getElementById("resetBtn");

    function getFilteredIndices() {
      return videos
        .map((_, idx) => idx)
        .filter(idx => !hideSeen || !seenMap[videos[idx]]);
    }

    function updateStats() {
      const seenCount = videos.filter(url => seenMap[url]).length;
      statsText.textContent = `${seenCount} / ${videos.length} vues`;
      const percent = (seenCount / videos.length) * 100;
      progressFill.style.width = `${percent}%`;
    }

    function loadTikTokScript() {
      const oldScript = document.getElementById("tiktok-embed-script");
      if (oldScript) oldScript.remove();
      const script = document.createElement("script");
      script.id = "tiktok-embed-script";
      script.src = "https://www.tiktok.com/embed.js";
      script.async = true;
      document.body.appendChild(script);
    }

    async function renderCurrentVideo() {
      updateStats();
      const filteredIndices = getFilteredIndices();

      if (filteredIndices.length === 0) {
        videoCounter.textContent = "Terminé !";
        directLink.style.display = "none";
        seenLabel.style.display = "none";
        embedWrapper.innerHTML = `
          <div class="empty-state">
            <p style="font-size: 1.2rem; color: #fff; margin-bottom: 8px;">Toutes les vidéos ont été vues !</p>
            <p>Décoche "Masquer les déjà vues" pour les revoir.</p>
          </div>
        `;
        prevBtn.disabled = true;
        nextBtn.disabled = true;
        return;
      }

      directLink.style.display = "inline";
      seenLabel.style.display = "flex";

      if (!filteredIndices.includes(currentIndex)) {
        currentIndex = filteredIndices[0];
      }

      const posInFiltered = filteredIndices.indexOf(currentIndex);
      const currentUrl = videos[currentIndex];
      const isSeen = !!seenMap[currentUrl];

      localStorage.setItem(STORAGE_KEY_INDEX, currentIndex);

      videoCounter.textContent = `Vidéo ${currentIndex + 1} / ${videos.length}`;
      directLink.href = currentUrl;

      seenCheckbox.checked = isSeen;
      seenLabel.classList.toggle("checked", isSeen);
      seenText.textContent = isSeen ? "Déjà vu ✓" : "Marquer comme déjà vu";

      prevBtn.disabled = posInFiltered <= 0;
      nextBtn.disabled = posInFiltered >= filteredIndices.length - 1;

      embedWrapper.innerHTML = `<div class="loader">Chargement de la vidéo #${currentIndex + 1}...</div>`;

      try {
        const response = await fetch(`https://www.tiktok.com/oembed?url=${encodeURIComponent(currentUrl)}`);
        if (!response.ok) throw new Error("Erreur oEmbed");
        const data = await response.json();

        if (data && data.html) {
          embedWrapper.innerHTML = data.html;
          loadTikTokScript();
        } else {
          throw new Error("HTML manquant");
        }
      } catch (err) {
        embedWrapper.innerHTML = `
          <div class="fallback-box">
            <p style="color: #fff; font-weight: 600;">Aperçu direct bloqué par TikTok pour ce lien court</p>
            <p style="color: var(--muted); font-size: 0.85rem;">Clique sur le bouton ci-dessous pour la lire directement dans TikTok, puis coche "Déjà vu".</p>
            <a href="${currentUrl}" target="_blank" rel="noopener noreferrer" class="fallback-btn">Regarder la vidéo #${currentIndex + 1}</a>
          </div>
        `;
      }
    }

    seenCheckbox.addEventListener("change", () => {
      const currentUrl = videos[currentIndex];
      if (seenCheckbox.checked) {
        seenMap[currentUrl] = true;
      } else {
        delete seenMap[currentUrl];
      }
      localStorage.setItem(STORAGE_KEY_SEEN, JSON.stringify(seenMap));
      seenLabel.classList.toggle("checked", seenCheckbox.checked);
      seenText.textContent = seenCheckbox.checked ? "Déjà vu ✓" : "Marquer comme déjà vu";
      updateStats();

      if (hideSeen && seenCheckbox.checked) {
        setTimeout(() => renderCurrentVideo(), 250);
      }
    });

    prevBtn.addEventListener("click", () => {
      const filteredIndices = getFilteredIndices();
      const pos = filteredIndices.indexOf(currentIndex);
      if (pos > 0) {
        currentIndex = filteredIndices[pos - 1];
        renderCurrentVideo();
      }
    });

    nextBtn.addEventListener("click", () => {
      const filteredIndices = getFilteredIndices();
      const pos = filteredIndices.indexOf(currentIndex);
      if (pos < filteredIndices.length - 1) {
        currentIndex = filteredIndices[pos + 1];
        renderCurrentVideo();
      }
    });

    hideSeenFilter.addEventListener("change", (e) => {
      hideSeen = e.target.checked;
      renderCurrentVideo();
    });

    resetBtn.addEventListener("click", () => {
      if (confirm("Voulez-vous vraiment remettre toutes les vidéos en 'non vues' ?")) {
        seenMap = {};
        currentIndex = 0;
        localStorage.removeItem(STORAGE_KEY_SEEN);
        localStorage.removeItem(STORAGE_KEY_INDEX);
        renderCurrentVideo();
      }
    });

    renderCurrentVideo();
  </script>
</body>
</html>