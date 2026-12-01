 Write(/c/Users/S533/vocab-website/index.html)

Wrote 130 lines to /c/Users/S533/vocab-website/index.html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>高英 8000 單字庫 | 高中英文單字整理網站</title>
  <link rel="stylesheet" href="css/style.css">
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 10
0'><text y='0.9em' font-size='90'>📖</text></svg>">
</head>
<body>
  <!-- ===== Header ===== -->
  <header class="site-header">
    <div class="header-inner">
      <div class="logo">
        <span class="logo-icon">🎯</span>
        <div>
          <h1>高中英文 8000 單字</h1>
          <p>High School English Vocabulary</p>
        </div>
      </div>
      <div class="search-box">
        <input type="text" id="searchInput" placeholder="輸入單字關鍵字搜尋，例如：abandon..." autocomp
lete="off">
        <button id="searchBtn">🔍 搜尋</button>
      </div>
    </div>
    <div class="letter-nav" id="letterNav">
      <button class="letter-btn active" data-letter="全部">全部</button>
      <button class="letter-btn" data-letter="A">A</button>
      <button class="letter-btn" data-letter="B">B</button>
      <button class="letter-btn" data-letter="C">C</button>
      <button class="letter-btn" data-letter="D">D</button>
      <button class="letter-btn" data-letter="E">E</button>
      <button class="letter-btn" data-letter="F">F</button>
      <button class="letter-btn" data-letter="G">G</button>
      <button class="letter-btn" data-letter="H">H</button>
      <button class="letter-btn" data-letter="I">I</button>
      <button class="letter-btn" data-letter="J">J</button>
      <button class="letter-btn" data-letter="K">K</button>
      <button class="letter-btn" data-letter="L">L</button>
      <button class="letter-btn" data-letter="M">M</button>
      <button class="letter-btn" data-letter="N">N</button>
      <button class="letter-btn" data-letter="O">O</button>
      <button class="letter-btn" data-letter="P">P</button>
      <button class="letter-btn" data-letter="Q">Q</button>
      <button class="letter-btn" data-letter="R">R</button>
      <button class="letter-btn" data-letter="S">S</button>
      <button class="letter-btn" data-letter="T">T</button>
      <button class="letter-btn" data-letter="U">U</button>
      <button class="letter-btn" data-letter="V">V</button>
      <button class="letter-btn" data-letter="W">W</button>
      <button class="letter-btn" data-letter="X">X</button>
      <button class="letter-btn" data-letter="Y">Y</button>
      <button class="letter-btn" data-letter="Z">Z</button>
    </div>
  </header>

  <!-- ===== Stats bar ===== -->
  <div class="stats-bar">
    <div class="stat-card">
      <span class="stat-number" id="statTotal">0</span>
      <span class="stat-label">單字總數</span>
    </div>
    <div class="stat-card">
      <span class="stat-number" id="statGroup">0</span>
      <span class="stat-label">已載入資料</span>
    </div>
    <div class="stat-card">
      <span class="stat-number" id="statA">0</span>
      <span class="stat-label">A-Z 詞彙</span>
    </div>
  </div>

  <!-- ===== Word grid ===== -->
  <main class="container">
    <div class="word-grid" id="wordGrid"></div>
    <div class="empty-state" id="emptyState" style="display:none;">
      <span class="empty-icon">🔍</span>
      <p>找不到符合的單字</p>
      <p class="empty-sub">試著搜尋其他拼寫，或點擊上方字母快速跳轉</p>
    </div>
    <div class="pagination" id="pagination">
      <button class="page-btn" id="prevBtn">← 上一頁</button>
      <span class="page-info" id="pageInfo">第 1 頁</span>
      <button class="page-btn" id="nextBtn">下一頁 →</button>
    </div>
  </main>

  <!-- ===== Word Detail Modal ===== -->
  <div class="modal-overlay" id="wordModal" style="display:none;">
    <div class="modal-content">
      <button class="modal-close" id="modalClose">✕</button>
      <div class="modal-word-header">
        <h2 class="word-title" id="wordTitle">—</h2>
        <button class="audio-btn" id="audioBtn">🔊 播放發音</button>
      </div>
      <div class="phonetic-row">
        <span class="phonetic" id="wordPhonetic">—</span>
        <span class="pos" id="wordPOS">—</span>
      </div>
      <div class="chinese-meaning">
        <span class="label">中文釋義</span>
        <p id="wordChinese">—</p>
      </div>

      <div class="detail-section">
        <h3 class="section-title">📝 相關片語 / 例句</h3>
        <div class="phrase-list" id="wordPhrases">—</div>
      </div>

      <div class="detail-section">
        <h3 class="section-title">💡 特殊用法</h3>
        <p class="special-usage" id="wordSpecial">—</p>
      </div>

      <div class="detail-section">
        <h3 class="section-title">🔀 相似單字比較</h3>
        <div class="similar-boxes" id="wordSimilar">—</div>
      </div>
    </div>
  </div>

  <footer class="site-footer">
    <p>📚 高中英文 8000 單字庫 · High School English Vocabulary</p>
    <p class="footer-sub">使用瀏覽器語音合成引擎提供發音 · 資料會持續擴充中</p>
  </footer>

  <script src="js/data.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
