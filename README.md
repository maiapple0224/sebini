<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>페이지 제목이 여기에 들어갑니다.</title>
  <style>
    :root {
      --bg: #0d1117;
      --card: #161b22;
      --card-hover: #1f2937;
      --border: #30363d;
      --accent: #3b82f6;
      --accent-hover: #2563eb;
      --text: #f0f6fc;
      --muted: #8b949e;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 820px;
      text-align: center;
    }

    h1 {
      font-size: 1.8rem;
      margin-bottom: 8px;
      word-break: keep-all;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 28px;
      word-break: keep-all;
    }

    .screen { display: none; }
    .screen.active { display: block; }

    .box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 32px 24px;
      max-width: 440px;
      margin: 0 auto;
    }

    input[type="password"], select {
      width: 100%;
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #090c10;
      color: var(--text);
      font-size: 1rem;
      margin-bottom: 14px;
      outline: none;
    }

    input[type="password"]:focus, select:focus {
      border-color: var(--accent);
    }

    button {
      width: 100%;
      padding: 13px 18px;
      border: none;
      border-radius: 8px;
      background: var(--accent);
      color: #fff;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    button:hover { background: var(--accent-hover); }

    .error-msg {
      color: #f85149;
      font-size: 0.85rem;
      margin-top: 10px;
      min-height: 20px;
    }

    .round-badge {
      display: inline-block;
      background: #1f2937;
      border: 1px solid var(--accent);
      color: #93c5fd;
      padding: 6px 16px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.95rem;
      margin-bottom: 20px;
    }

    .arena {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 16px;
      align-items: stretch;
    }

    .choice-card {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 16px;
      padding: 36px 24px;
      min-height: 240px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
      user-select: none;
    }

    .choice-card:hover {
      transform: translateY(-4px);
      border-color: var(--accent);
      background: var(--card-hover);
    }

    .choice-title {
      font-size: 0.95rem;
      font-weight: 700;
      line-height: 1.6;
      word-break: keep-all;
    }

    .choice-desc {
      margin-top: 12px;
      font-size: 0.78rem;
      color: var(--muted);
      line-height: 1.6;
      word-break: keep-all;
    }

    .vs {
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 1.3rem;
      color: var(--muted);
    }

    .winner-card {
      background: var(--card);
      border: 2px solid var(--accent);
      border-radius: 16px;
      padding: 32px 24px;
      margin-bottom: 20px;
    }

    .winner-label {
      color: #93c5fd;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .winner-title {
      font-size: 1.15rem;
      font-weight: 800;
      margin-bottom: 8px;
      word-break: keep-all;
    }

    .ranking-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      text-align: left;
      margin-bottom: 20px;
    }

    .ranking-box h3 {
      font-size: 1rem;
      margin-bottom: 12px;
      color: var(--muted);
    }

    .ranking-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .rank-item {
      display: flex;
      align-items: center;
      background: #0d1117;
      border: 1px solid #21262d;
      border-radius: 8px;
      padding: 10px 14px;
      font-size: 0.82rem;
    }

    .rank-left {
      display: flex;
      align-items: center;
      gap: 10px;
      word-break: keep-all;
    }

    .rank-num {
      font-weight: 800;
      color: #93c5fd;
      min-width: 38px;
    }

    .btn-row {
      display: flex;
      gap: 10px;
    }

    .btn-secondary {
      background: #21262d;
      border: 1px solid var(--border);
    }

    .btn-secondary:hover { background: #30363d; }

    @media (max-width: 640px) {
      .arena {
        grid-template-columns: 1fr;
      }
      .choice-card {
        min-height: 150px;
        padding: 24px 18px;
      }
      .vs {
        padding: 4px 0;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1 id="main-title"></h1>
    <p class="subtitle" id="main-subtitle"></p>

    <!-- 1. 비밀번호 화면 -->
    <div id="screen-lock" class="screen">
      <div class="box">
        <p style="margin-bottom: 16px; color: var(--muted);">비밀번호를 입력하세요.</p>
        <input type="password" id="pw-input" placeholder="힌트 : 페어 기념일 4자리" onkeyup="if(event.key==='Enter') checkPassword()" />
        <button onclick="checkPassword()">입장하기</button>
        <div class="error-msg" id="pw-error"></div>
      </div>
    </div>

    <!-- 2. 시작 화면 -->
    <div id="screen-start" class="screen">
      <div class="box">
        <p style="margin-bottom: 12px; color: var(--muted);">진행할 강수를 선택하세요</p>
        <select id="round-select"></select>
        <button onclick="startTournament()">월드컵 시작하기</button>
      </div>
    </div>

    <!-- 3. 대결 화면 -->
    <div id="screen-game" class="screen">
      <div class="round-badge" id="round-info"></div>
      <div class="arena">
        <div class="choice-card" onclick="pick(0)">
          <div class="choice-title" id="left-title"></div>
          <div class="choice-desc" id="left-desc"></div>
        </div>
        <div class="vs">VS</div>
        <div class="choice-card" onclick="pick(1)">
          <div class="choice-title" id="right-title"></div>
          <div class="choice-desc" id="right-desc"></div>
        </div>
      </div>
    </div>

    <!-- 4. 결과 화면 -->
    <div id="screen-result" class="screen">
      <div class="winner-card">
        <div class="winner-label">1위 · 최종 우승</div>
        <div class="winner-title" id="winner-title"></div>
        <div class="choice-desc" id="winner-desc"></div>
      </div>
      <div class="ranking-box">
        <h3 id="ranking-heading">후보 순위</h3>
        <ul class="ranking-list" id="ranking-list"></ul>
      </div>
      <div class="btn-row">
        <button class="btn-secondary" onclick="copyResult()">순위 텍스트 복사하기</button>
        <button onclick="resetGame()">다시 하기</button>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // [여기만 수정해서 사용하세요]
    // ==========================================
    const CONFIG = {
      title: "여기에 타이틀이 들어갑니다11.",
      subtitle: "여기에 서브 타이틀이 들어갑니다111.",
      password: "0828",
      items: [
        { title: "후보 1 : 하하... 하하! 그 점이 좋다고요. ⋯그리고 병원은 원래 잘 다니고 있었어요. 이상하게 첫 출근했을 당시부터 씻은 듯이 괜찮아지긴 했지만, 어쨌든 걱정마세요. ⋯저도 살고 싶어졌지만요, 역시 사람들을 먼저 구할 수 있으면 좋겠어요. 그렇죠?", desc: "プルガトリウムの夜" },
        { title: "후보 2 : ⋯난. 당신이 잘못된 선택을 하지 않길 바라요. ⋯함께 마주해주세요.", desc: "プルガトリウムの夜" },
        { title: "후보 3 : 제가, 지금까지 보고 싶었던 감정이라서요. 절 배신했다는 생각을 하면 분하고 또 당했다는 생각에 견딜수가 없는데, 이상하게 당신의 그런 모습을 보니까 좋은거 있죠. 역시 저는 당신이 좋습니다. 마음에 들어요. ⋯아직도 죽고 싶으세요?", desc: "プルガトリウムの夜" },
        { title: "후보 4 : 음~, 이럴 땐 한번 안아줘야하는거 아니에요? 그거야 당연히... 카무이 안도 때문이니까~.", desc: "プルガトリウムの夜" },
        { title: "후보 5 : (키득거리며 웃는다. 꽈악 끌어안고 몸을 공중에 띄웠다가 내려놓는다.) 하하하! 먼저 안아주셨는데, 이런 것도 생각 못했어요? 앞으론 물어볼까요?
", desc: "プルガトリウムの夜" },
        { title: "후보 6 : 왜요~, 우리 나름 하우스 메이트~? 그런 거 잖아요~. 아하하~. 저보다 일찍 죽으려고요? 안되는데. ", desc: "손없음" },
        { title: "후보 6 : 그래도 항상 안 떠나시네요. 제가 너무 좋으니까? ", desc: "손없음" },
        { title: "후보 6 : 그러게요~. 누구는 혼자 살기 적적해서 나 같은 거 집에 두고 있는데~!", desc: "손없음" },
        { title: "후보 6 : 반장님이 절 이렇게 만든거라고요~. 그래도 좋으시죠? 자자-, 이리오라고 하셨으니까 제가 안아드릴게요~. 오라면서요!(꿋꿋하게 양팔을 벌린다.)", desc: "손없음" },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 6 : 로그 내용이 여기에 들어갑니다.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보가 더 늘어나도 이 줄 복사해서 쭉쭉 늘리시면 됩니다.", desc: "시날 제목이 여기에 들어갑니다." },
      ]
    };
    // ==========================================

    let currentRoundItems = [];
    let nextRoundItems = [];
    let matchIndex = 0;
    let statsMap = new Map();
    let computedRanking = [];

    document.getElementById("main-title").textContent = CONFIG.title;
    document.getElementById("main-subtitle").textContent = CONFIG.subtitle;

    function showScreen(id) {
      document.querySelectorAll(".screen").forEach(el => el.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    function init() {
      setupRoundOptions();
      if (CONFIG.password && CONFIG.password.trim() !== "") {
        showScreen("screen-lock");
      } else {
        showScreen("screen-start");
      }
    }

    function checkPassword() {
      const input = document.getElementById("pw-input").value;
      if (input === CONFIG.password) {
        document.getElementById("pw-error").textContent = "";
        showScreen("screen-start");
      } else {
        document.getElementById("pw-error").textContent = "비밀번호가 일치하지 않습니다.";
      }
    }

    function setupRoundOptions() {
      const select = document.getElementById("round-select");
      select.innerHTML = "";
      const total = CONFIG.items.length;
      const powers = [2, 4, 8, 16, 32, 64, 128];
      const available = powers.filter(p => p <= total).reverse();

      if (available.length === 0) {
        const opt = document.createElement("option");
        opt.value = total;
        opt.textContent = `전체 (${total}개)`;
        select.appendChild(opt);
        return;
      }

      available.forEach(num => {
        const opt = document.createElement("option");
        opt.value = num;
        opt.textContent = num === 2 ? "결승 (2강)" : `${num}강 (전체 ${total}개 중 무작위 선발)`;
        select.appendChild(opt);
      });
    }

    function shuffle(array) {
      const arr = [...array];
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function startTournament() {
      const count = parseInt(document.getElementById("round-select").value, 10);
      const selected = shuffle(CONFIG.items).slice(0, count);

      statsMap = new Map();
      selected.forEach((item, idx) => {
        statsMap.set(item.title, {
          title: item.title,
          desc: item.desc || "",
          wins: 0,
          eliminatedRoundSize: 0,
          eliminatedOrder: 9999,
          seed: idx
        });
      });

      currentRoundItems = selected;
      nextRoundItems = [];
      matchIndex = 0;
      computedRanking = [];
      showScreen("screen-game");
      renderMatch();
    }

    function renderMatch() {
      const totalInRound = currentRoundItems.length;
      const totalMatches = totalInRound / 2;
      const roundName = totalInRound === 2 ? "결승전" : `${totalInRound}강`;

      document.getElementById("round-info").textContent =
        `${roundName} (${matchIndex + 1} / ${totalMatches})`;

      const left = currentRoundItems[matchIndex * 2];
      const right = currentRoundItems[matchIndex * 2 + 1];

      document.getElementById("left-title").textContent = left.title;
      document.getElementById("left-desc").textContent = left.desc || "";
      document.getElementById("right-title").textContent = right.title;
      document.getElementById("right-desc").textContent = right.desc || "";
    }

    function pick(side) {
      const roundSize = currentRoundItems.length;
      const left = currentRoundItems[matchIndex * 2];
      const right = currentRoundItems[matchIndex * 2 + 1];
      const winner = side === 0 ? left : right;
      const loser = side === 0 ? right : left;

      const winStat = statsMap.get(winner.title);
      const loseStat = statsMap.get(loser.title);

      winStat.wins += 1;
      loseStat.eliminatedRoundSize = roundSize;
      loseStat.eliminatedOrder = matchIndex;

      nextRoundItems.push(winner);
      matchIndex++;

      if (matchIndex * 2 >= currentRoundItems.length) {
        if (nextRoundItems.length === 1) {
          showResult(nextRoundItems[0]);
        } else {
          currentRoundItems = shuffle(nextRoundItems);
          nextRoundItems = [];
          matchIndex = 0;
          renderMatch();
        }
      } else {
        renderMatch();
      }
    }

    function buildRanking() {
      const all = Array.from(statsMap.values());
      all.sort((a, b) => {
        const aChamp = a.eliminatedRoundSize === 0 ? -1 : a.eliminatedRoundSize;
        const bChamp = b.eliminatedRoundSize === 0 ? -1 : b.eliminatedRoundSize;
        if (aChamp !== bChamp) return aChamp - bChamp;
        if (b.wins !== a.wins) return b.wins - a.wins;
        return a.eliminatedOrder - b.eliminatedOrder;
      });

      const limit = Math.min(10, all.length);
      return all.slice(0, limit).map((item, idx) => ({
        rank: idx + 1,
        ...item
      }));
    }

    function showResult(winner) {
      document.getElementById("winner-title").textContent = winner.title;
      document.getElementById("winner-desc").textContent = winner.desc || "";

      computedRanking = buildRanking();
      document.getElementById("ranking-heading").textContent =
        `후보 순위 (상위 ${computedRanking.length}위)`;

      const list = document.getElementById("ranking-list");
      list.innerHTML = "";

      computedRanking.forEach(entry => {
        const li = document.createElement("li");
        li.className = "rank-item";
        li.innerHTML = `
          <div class="rank-left">
            <span class="rank-num">${entry.rank}위</span>
            <span>${entry.title}</span>
          </div>
        `;
        list.appendChild(li);
      });

      showScreen("screen-result");
    }

    function copyResult() {
      const winner = document.getElementById("winner-title").textContent;
      const lines = computedRanking.map(r => `${r.rank}위. ${r.title}`);
      const text = `[${CONFIG.title}] 결과\n🏆 1위: ${winner}\n\n` + lines.join("\n");
      navigator.clipboard.writeText(text).then(() => {
        alert("순위가 클립보드에 복사되었습니다!");
      });
    }

    function resetGame() {
      showScreen("screen-start");
    }

    init();
  </script>
</body>
</html>
