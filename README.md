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
      title: " 나루사와 슈이치의 효도 모음 ",
      subtitle: "이게 효도냐는 말은 ㄴㄴ",
      password: "0828",
      items: [
        { title: "후보 1 : 하하... 하하! 그 점이 좋다고요. ⋯그리고 병원은 원래 잘 다니고 있었어요. 이상하게 첫 출근했을 당시부터 씻은 듯이 괜찮아지긴 했지만, 어쨌든 걱정마세요. ⋯저도 살고 싶어졌지만요, 역시 사람들을 먼저 구할 수 있으면 좋겠어요. 그렇죠?", desc: "プルガトリウムの夜" },
        { title: "후보 2 : ⋯난. 당신이 잘못된 선택을 하지 않길 바라요. ⋯함께 마주해주세요.", desc: "プルガトリウムの夜" },
        { title: "후보 3 : 제가, 지금까지 보고 싶었던 감정이라서요. 절 배신했다는 생각을 하면 분하고 또 당했다는 생각에 견딜수가 없는데, 이상하게 당신의 그런 모습을 보니까 좋은거 있죠. 역시 저는 당신이 좋습니다. 마음에 들어요. ⋯아직도 죽고 싶으세요?", desc: "プルガトリウムの夜" },
        { title: "후보 4 : 음~, 이럴 땐 한번 안아줘야하는거 아니에요? 그거야 당연히... 카무이 안도 때문이니까~.", desc: "プルガトリウムの夜" },
        { title: "후보 5 : (키득거리며 웃는다. 꽈악 끌어안고 몸을 공중에 띄웠다가 내려놓는다.) 하하하! 먼저 안아주셨는데, 이런 것도 생각 못했어요? 앞으론 물어볼까요?
", desc: "プルガトリウムの夜" },
        { title: "후보 6 : 왜요~, 우리 나름 하우스 메이트~? 그런 거 잖아요~. 아하하~. 저보다 일찍 죽으려고요? 안되는데. ", desc: "손없음" },
        { title: "후보 7 : 그래도 항상 안 떠나시네요. 제가 너무 좋으니까? ", desc: "손없음" },
        { title: "후보 8 : 그러게요~. 누구는 혼자 살기 적적해서 나 같은 거 집에 두고 있는데~!", desc: "손없음" },
        { title: "후보 9 : 반장님이 절 이렇게 만든거라고요~. 그래도 좋으시죠? 자자-, 이리오라고 하셨으니까 제가 안아드릴게요~. 오라면서요!(꿋꿋하게 양팔을 벌린다.)", desc: "손없음" },
        { title: "후보 10 : 안 그래요? 형. 으음, 형아?", desc: "JUNKRUSH" },
        { title: "후보 11 : 카무이가 제 걱정을 너무해서 이상한 꿈이라도 꾼 거 아니에요? ... 정말 제가 없으면 안되겠네요. (머리 위에 올린 손을 내려 카무이의 손을 끌어잡았다 놓는다.)
", desc: "JUNKRUSH" },
        { title: "후보 12 : 지금의 나에겐 우습게도 당신 뿐이에요. 알기도 전의 나를 붙잡은 순간부터 당신 밖에 없단말이에요. 별 수 있겠어요?", desc: "JUNKRUSH" },
        { title: "후보 13 : 아마도, 나는 당신이 행복해져야 행복할 수 있는 사람일것 같다.", desc: "JUNKRUSH" },
        { title: "후보 14 : 처음에는 불친절한 당신이 마음에 들었어요. 만사 투덜거리는 주제에 자신의 신념이 확고한 당신이 나쁘지 않았던거같아요. 그렇기에 지금까지 제 인생에 스며드는 걸 놔둔거예요. 그래서, 저는요... 자꾸 괜찮을지도 모르겠다는 생각을 하게 돼요. 내가 과도한 망상에 빠진 것 같다고. 자기 좋을대로 거짓을 꾸며내고 있다고 착각할 만큼요. 그게 너무 불안해요.", desc: "斗家三間" },
        { title: "후보 15 : 당신이 언제까지 내 곁에 남아줄지 모르겠지만요~... 모든게 내 착각이라도 해도, 곁에 있어주는게 당신이라 다행이에요. 그러니까... 이렇게 된 이상 계속 남아있어줘야한다고요. 본인 스스로도 잘 챙겨주세요. 건강해야, 카무이가 행복해줘야 제가 안심하고 살... 수 있을지도요. 으음~, 미안하게 됐네요. 하필 당신에게 걸린게 나라서.", desc: "斗家三間" },
        { title: "후보 16 : 누구한테 이런 짓 해보겠어요. 안도에게만 하는 거라구요. 그만큼 좋다는 거니까 기뻐하세요~. 이런 거... 가끔 하고 싶잖아요.", desc: "斗家三間" },
        { title: "후보 17 : 이건 조금 행복하지 않은가. 나를 믿어주는 사람이, 내가 믿을 수 있는 사람이라는게. 함께 하고 있다는 기분이 뼈저리게 느껴진다. 사람과 함께있음이 따듯하다고 느낀 건 얼마만이지. 카무이를 꼼꼼히 관찰하듯 시선에 담는다.  이렇게나 성격나쁘고 융통성 없는 파트너라니!", desc: "斗家三間" },
        { title: "후보 18 : 이제와선 당신이 아니라면 누가 날 어떻게 생각해도... 솔직히 상관없어요.", desc: "斗家三間" },
        { title: "후보 18 : 그렇게 떠날 사람처럼 굴지 말아주세요. 내가 안도에게 잡혀주고 있는 것처럼, 당신도 내게 잡혀주세요.", desc: "斗家三間" },
        { title: "후보 18 : ⋯⋯안도가 괴로워지면 난 영원히 여기있을거예요. 당신 뜻대로 평범해지지 않을거야. 나한테... 안도는 소중한 사람이라고요. 당신이 사람을 조금이라도 좋아할 수 있게 만들어줬잖아. 모든걸 포기할 수 있을만큼 당신이랑 함께있고 싶은데... 왜 자꾸 당신은... 나를 바보 취급하는거야.", desc: "P.S. Good Luck" },
        { title: "후보 18 : 나는 그런 당신이라 좋았어요. 솔직하게 나를 대해주는 당신이, 언제나 나를 바로 잡아주는 카무이가 좋았던 거예요.", desc: "P.S. Good Luck" },
        { title: "후보 18 : 거짓말 뿐인 세상에서 차갑게 내민 카무이의 손이 바보처럼 서툴고 따듯했어요. 내가 무슨 짓을 해도 나를 믿어줄거라는 확신이 당신의 행동을 통해 느껴졌으니까. 그래서⋯ ⋯, 되도 않는 아양도 떨어보고 당신이 허락하는 만큼 다가간거예요. 사람을 믿는 것에, 당신을 좋아하는 것에 그렇게 방대한 이유가 필요해요? 어려우면 제가 원하는 걸 이뤄주면 되는 거잖아요. 안도, 바보예요? 왜 그 쉬운걸 몰라요? 알려고 하지도 않아. 당신의 노력이 이정도 밖에 안되는거예요? 나는 카무이를 위해 이렇게나 살려고 노력했는데.", desc: "P.S. Good Luck" },
        { title: "후보 18 : 내가 모르는 일을 하고, 나를 위한 거라고 하면 좋아할 사람이 어딨는데요. 그게 문제야. 그저 내 옆에 있는, 육체적인 걸 바라는 게 아니잖아요. 그게 얼마나 쉬운 일인데. 나는 단지... 심리적으로... 마음도 함께 카무이와 있고 싶다고요. 단순히 카무이가 좋은 제 마음에 의문 좀 갖지 마세요. 나만 당신을 생각한다고 착각하게 만들지 말고⋯.
", desc: "P.S. Good Luck" },
        { title: "후보 18 : 제가 그랬잖아요. 난 당신이 행복해지는 걸 바란다고... 제 이기심이에요. 나는 나와 같이 있을때 행복해진 당신이 보고싶어요. 당신이 나를 속이려 들때, 당신 스스로를 불행하게 만들때 제일 상처 받았어요. 그러니까... 이보다 더 불행할 수 있을까요. ⋯그래도. 이 불행보다 더 행복한 일이 있을거라고 생각하거든요. 비록 당신이 모르는 제가 될 지도 모르지만... 제가 계속 말했죠. 카무이와 있을 수 있다면 뭐든 괜찮다고. 좋아요. 다 좋다구요... 안도라면 좋아요.", desc: "P.S. Good Luck" },
        { title: "후보 18 : (가끔, 혹은 자주 그런 꿈을 상상했다. 죽음과는 멀게만 느껴지게 따듯했던 몸과 편안한 표정으로 아무렇지 않게 일어나 나를 안아주며 괜찮다고 말해주는 꿈. 그 품은 이토록 생기가 도는구나. 심장이 뛰고 나를 쓸어준다. 고개를 품은 어깨가 젖어들어갈때까지 꾹 끌어안는다. 실실 웃음을 흘린다.) 응—, 좋아요.", desc: "P.S. Good Luck" },
        { title: "후보 18 : 미안, 미안... 미안해요. 카무이? ⋯안도오... 나 한번만 더, 안아줘요⋯. 그럼 좀 괜찮을 것 같아⋯.", desc: "P.S. Good Luck" },
        { title: "후보 18 : (나의 죄책감은 어디를 향했더라. 카무이를 만나기전에는 이런 감정 느끼지 않았는데. 왜 카무이의 존재가 비참한 미련으로 남게 되었을까. 아마도 그 사람은 모르겠지.) 안도, 있잖아요... 나는 더이상 다른 사람들을 믿지 않을 거예요. 오직 당신에게만 허락할 수 있어요. 그러니까, 포기해요. 당신의 멍청한 생각. ", desc: "P.S. Good Luck" },
        { title: "후보 18 : 아무리 해봤자 나는 당신만 볼 테니까. 아직 나에게 기회가 남았을 것이라고, 당신이 나를 더 살고 싶게 만들어줬다.", desc: "P.S. Good Luck" },
        { title: "후보 18 : 당신이 나를 떠나기 전에, 내가 미움 받기 전에 다 포기하고 싶어요. 당신이 날 싫어하면 더 힘들어질테니까. ", desc: "애정은 병열" },
        { title: "후보 18 : 카무이는 이럴 때도 가라는 말을 해주지 않는 구나. 이기적인 사람. 그게 참 마음에 든다.", desc: "애정은 병열" },
        { title: "후보 18 : 분명한 건... 난 여전히 카무이랑 있고 싶다는 건 진심이에요. 아직은, 당신과 있을때 행복했던 순간이 더 많으니까... 나도 절대 놔주지 않을거란 말이에요. 그러니까... 또 내 옆에 있어줄래요?", desc: "애정은 병열" },
        { title: "후보 18 : 마음에 드는 사람이랑 같이 보니까 더 좋아하는 것 같아요. (카무이와 함께하면서 깨달은 방식은, 같은 행동으로 기억을 덮어씌우는 것이다. 더 좋은 기억으로 기억 위에 쌓아가면 즐거움만 남지 않을까, 하는 믿음.) ⋯정말로 좋아요.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 카무이는 가끔, 남의 애정 표현을 보고 기어오른다는 말을 한단말이죠. 알아요, 좋으면서 그러는 거~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 그렇게까지 어려운 말이에요? 네! 저도 엄청엄청 좋아요~. (엄지손가락으로 이마를 꾸욱! 누른다. 칭찬도장처럼!)", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 당연히 좋죠. 설마 싫어서 이러겠어요? ⋯⋯있잖아요. 솔직히~... 직장 상사가 부하한테 이렇게까지 구는 것도 이상한 거 아니에요? 카무이가 백 날 직장 상사니 반장이니 뭐라고 해도 우리는 처음부터 이상했어요. 이제와서 그런 말 해봤자 정상이 될 순 없다구요?", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 말했잖아요? 카무이가 나에게 간섭하지 않았다면 그냥 함께하는 동안 의심하면 그만이니까 개선할 필요가 없었을거예요. 하지만 아니잖아요. 그래서 계속 확인 받고 싶어져요. 난... 사람의 마음을 읽을 순 없으니까요. 아무리 말하지 않아도 안다고 해도, 무슨 수로 믿죠? 불안하단말이에요. 카무이도 노력하겠다고 했으니 약속 지켜줘야죠. 안 그래요? 가끔은... 행동이나 말이 더 크게 다가온다구요~.
", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 느리게 몸을 맡긴다. 천천히 품에 몸을 더욱 움츠리며 가만히 눈을 감았다. 여전히 등 위로 손을 올리지 않았지만 그저 그대로 몸을 기울일 뿐이다. 그렇게 나에게 져주는 카무이 안도라는 사람이 좋아서, 목소리를 기다리며 둘만 있는 듯한 착각에 빠져든다.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : ⋯저도요. 진심이에요. 아~, 이거 정말 참을 수 없네요. 내가 원했지마안... 솔직히, 네에⋯, 처음 말해줬잖아요.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 제 소원은요~. 카무이가 허튼 생각 좀 안하게 해주시면 안될까요. 버릴 생각 못하게요. 그리고 건강할 수 있게, 계속 함께 할 수 있게 해주세요. 내게 주셨으면 빼앗아 가지 말아주세요. 부탁드리겠습니다~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 생각 해봐요~. 이미 한참 전에 철이 들었는데, 카무이가 아쉬워할까봐 애처럼 구는 걸지도 모르죠. 카무이는 항상 아닌 척 하지만 제가 어리광부릴 때를 더 좋아하는 것 같구~. 절 얼마나 귀엽게 보는지 아세요?", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : (계속 아쉬워해주면 좋겠다, 나를 기다리면 좋겠다. 내가 항상 함께 있어주길 바라면 좋겠다. 그것을 당연하게 생각해주면 좋겠는데. 그래, 카무이에게 이야기했던 것들을 원하는 건 나였을 것이다. 머리카락 끝이 젖어가는 감각을 느끼며 입꼬리를 당긴다.) 어떤 모습이어도 제가 원하는 건 카무이겠죠~. 카무이가 원하지 않더라도 내가 돌아갈 곳은 당신 뿐이니까. 나는 당신을 시작점이라 생각하지 않아요.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 그때 멈췄으면 이렇게 되지도 않았을텐데 말이에요~. 나를 잡아두고 싶었던 건 카무이였지만, 이제 놓지고 싶지 않은건 저라구요. 알겠어요? 계속 그렇게 만들거니까~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 카무이는 내가 좋아하는 걸 하고 싶어하잖아요. 저도 마찬가지예요. 저도 카무이가 좋아하는 걸 더 많이 하고 싶어진다구요~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 으음~. 그렇다면 방법은 간단하잖아요~. 잘 묶어주는 카무이 계속 끼고 살기? 카무이가 계속 예쁘게 묶어줄텐데 뭐가 걱정이에요~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 귓등으로 들어먹지도 않으면서 놀려먹기까지하고 매번 귀찮게 부탁하는데도 함께 있어주는 사람은 카무이 밖에 없을거예요. 그거만 충분하지 않나~. 또 누구한테 그런 짓하겠어요. 사람 가려가면서 모르는 척, 못하는 척 아양떠는 거라구요. ⋯앞으로도 계속~? 맨날 같은 말만 하면 진정성이 떨어지려나요? 그래도 있죠~. 카무이가 좋아요, 어떤 순간이든.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 그런데 카무이 앞에서는 그게 더 어렵더라구요. 물론, 처음에는 아무렇지만 나중엔 당신의 눈이 나를 향하지 않을까봐 그게 무서워서 진심을 내어서 당신을 붙잡아두고 싶었던 걸지도요~? (과하게 나를 걱정하는 듯한 눈. 내가 아닌 사람을 바라보는 시선이 두려웠다. 나를 끌어내고 계속 날 봐주지 않을까봐 두려웠다. 아마도 그렇게 되는 순간부터 놓치고 싶지 않았던 것이겠지.) 그러니까~, 지금 내 말 이해하겠어요? 언제나 하나의 거짓도 없는 진심이었다니까요.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 그럼 제 마음대로 생각해도 되겠네요? 카무이가 저를 얼마나~. 아끼는지 깨달았다고 생각하면 될 것 같아서요? 대충 그런 줄 알고 있으라고 했으니까 내가 맞는 거죠~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 카무이의 이런 점이 좋다. 항상 나를 걱정하고도 나를 위한다. 솔직하려 노력하는 따스한 마음이 느껴지면 자꾸만 욕심이 커지는 기분이 든다. 당신이 가지고 있는 그것이 미묘한 의무감 섞인 감정이 아닌, 그저 함께하고 싶음에 자연스러운 책임감이었으면 좋겠다는 욕심. 카무이는 그럴리없을거라 이야기하겠지만, 이미 이렇게나 잘 느껴지는데. ", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 서로가 뭘 좋아하는지 알게 되는 이런 여행, 정말 좋거든요. 살아만 있다면 몇번이든 계속 여행할 수 있는 기회는 있을테니까요? 계속 어울려주기로 약속~.", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : ⋯카무이, 좋은 꿈 꿔요. 이왕이면 내 꿈~?", desc: "ただ旅行を過ごす" },
        { title: "후보 18 : 솔직히? 예전 같았으면 어떤 것도 너무나 싫었을 것 같지만 말이에요? 저 카무이라는 사람만 있으면 어디든 상관 없을 것 같아요. 고통스러운 현실이라도?", desc: "デストルドーの使者" },
        { title: "후보 18 : 저는 나를 아끼고~ 좋아하는 카무이가 좋은 거라구요. 남은 게 없으면 제가 살 이유가 없는데.", desc: "デストルドーの使者" },
        { title: "후보 18 : 위로를 하기엔 너무 가식적이고 안타까운 마음을 전하기엔 너무나 형식적이다. 당신만큼은 떠나려 하지 않았으면 좋겠어. 입을 꾹 눌러 다문다.
", desc: "デストルドーの使者" },
        { title: "후보 18 : 당신이 바라보는 사람이 나를 너머로 그 누구여도 상관없다고, 그런 생각이 들었다. 손을 놓고 싶지 않아서, 그것이 무엇이든 좋겠다고.", desc: "デストルドーの使者" },
        { title: "후보 18 : ⋯봐요, 괜찮아요. 저 여기 잘만 있는 걸요. 다 괜찮을 거예요. 절대 혼자 두지 않을게요⋯. (항상 쉽게 회피하며 죽길 간절히 소망했지만 지금만큼은 그 말에 한치의 망설임도 없었다. 붙잡은 손에 힘을 준다.)", desc: "デストルドーの使者" },
        { title: "후보 18 : 카무이가 나와 함께 살아보고 싶다고 말했다. 그거 하나면 충분해. 그것만으로 지금 여기서 당당히 설 수 있다.", desc: "デストルドーの使者" },
        { title: "후보 18 : 무슨 말을 했던가, 그건 아무래도 좋다. 곧 끝에 도달한다. 내가 기다리던 마지막. 그곳에 카무이 안도라는 사람만 있다면 어디라도 좋았다. 그러니까, 당신이 원하는 곳이 그곳이라면⋯.", desc: "デストルドーの使者" },
        { title: "후보 18 : ⋯좋아한다는 소리 한번만 더 해주면 안돼요? 그때처럼.", desc: "デストルドーの使者" },
        { title: "후보 18 : 카무이가 있으면 지옥이든 천국이든 상관 없었는데―, 안타깝게 됐죠. 여긴 천국도 지옥도 아니라서. 이럴 줄 알았으면 더 자주 좋아한다고 말해달라 부탁할 걸, 카무이한테 말대꾸 그만할 걸 그랬나봐요. 아, 역시 마지막은 취소. ⋯제가 거짓말 하나는 정말 잘하는 거 알죠? 근데 지금의 당신한테는 못하겠어요. 바보. 장난으로도 못하겠는데요~.", desc: "デストルドーの使者" },
        { title: "후보 18 : 좋은사람, 그렇죠. 알아요. (누군가에겐 좋은 사람이었다. 그러니까 본인은 몰라도 상관없다. 나는 그런 사람에게 구원 받은 기분이다. 이젠, 더이상 괴롭고 싶지 않다. 더 잃고 싶지가 않아서, 더이상은⋯.) 차라리 다정함을 모르는 채 살아가는게 더 좋았을텐데~. 이미 늦었어요. 카무이가 아는 것처럼, 나는 강하지가 않아서. 어쩔 수 없잖아요? 네~, 괜찮아요. 저 괜찮다고요.", desc: "デストルドーの使者" },
        { title: "후보 18 : 후회하는 일 하나도 없어요. 단지 아쉬울 뿐이죠. 그냥 그것만 알아주세요. 지금까지도 당신을 미워하지 못할만큼 좋다고. 이건 진―심.", desc: "デストルドーの使者" },
        { title: "후보 18 : 당신은 틀렸다 이야기해주고 싶다. 당신이 바라는 구원같은 건 하나도 없을 것이라고 그러니 평생 나를 그리워하라고 이야기 해주고 싶다. 당신이 떠나보낸 나는 이제 어디에도 없을 것이라고.", desc: "デストルドーの使者" },
        { title: "후보 18 : 원래는 당신이 마냥 행복하길 원했어요. 그런데, 이젠 글쎄. (그래, 저주라면 저주다.) 내가 없는 곳에서 행복하지 않으면 좋겠어.", desc: "デストルドーの使者" },
        { title: "후보 18 : 그러니까, 많이 고마웠고요~. 많이 좋아했어요.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 18 : 그래. 원하는 죽음. 하지만 거기에 내가 사랑하는 사람이 있는지부터 물어봐야지. 그리고 그 사람이 원하는지. 내겐 그게 가장 중요해. 가끔은 사소한 행복이 죽음보다 더 나을 때가 있어. 그쪽이 알리가 없지만.", desc: "デストルドーの使者" },
        { title: "후보 18 : 그걸 그 사람이 원하니까. 카무이가 내게 하고 싶은말. 나를 이곳으로 보낸 것도, 자신의 품에서부터 내보낸 것도 전부.그러나 나의 소소한 행복. 그건 이미 제 곁에 있었다. ⋯있었을텐데.", desc: "デストルドーの使者" },
        { title: "후보 18 : 얼마나 보고 싶었는지 알아요? 너무 힘들었다구요. ⋯정말 힘들었어요.", desc: "시날 제목이 여기에 들어갑니다." },
        { title: "후보 18 : 안 괜찮아요. 안아줘요. 저 이렇게나 힘냈는데. 잘했다고 해주세요. 응?", desc: "デストルドーの使者" },
        { title: "후보 18 : ⋯ ⋯그럼 카무이도. 나 버리지 않겠다고 해줘요. 홀로 보내지 않겠다고 해주면 안되나요. 이제 정말 당신 없으면 안 될 것 같아서. 나 못하겠어요.", desc: "デストルドーの使者" },
        { title: "후보 18 : ⋯절대 손 놓지마요. 그거 하나면 나는 계속 당신을 붙잡으며 살아갈테니까. 당신이 원하면 얼마든지 살아줄거라고요. (이제는 확신이 든다. 나는 소소한 행복해 갇혀 살것이다. 소소하기 짝이 없는 당신이 있기에.)
", desc: "デストルドーの使者" },
        { title: "후보 18 : 나는, 죽을만큼 당신이 보고 싶었는데. 꼭 나를 만나러 올 것 같아서. 그 마지막 말조차 없었잖아요.
", desc: "The Stillness of Dawn" },
        { title: "후보 18 : ⋯카무이는요? 저 좋아하잖아요⋯. 계속 여기 있어주면 안되나요.", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 어땠는지, 다 알고 싶어요. 내가 모르는 카무이가 없으면 좋겠어요. ⋯안돼요?
", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 진짜 바보다. ⋯카무이는 항상 나를 좋아했으면서. ", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 한번만 더 이야기 해줄래요? 아니다, 여러번. 여러번 더 이야기해주세요. 좋아한다고. ", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 하고 싶은대로 마음껏 하세요. (누가 그랬다. 그럴 자격있다고~? 그러니까, 당신도.) ―당신도 그럴 자격 있으니까. (장난스럽게 웃으면서 양팔을 넓게 펼쳐보인다.)", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 보고싶고, 그립고, 상대도 나와 같으면 좋겠고. 그런거면 충분하지 않아요?", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 당신이 없으면 행복해질 수 없다는게. 큰 의미가 될 수 없는 거냐구요⋯.", desc: "The Stillness of Dawn" },
        { title: "후보 18 : ⋯무슨 정의를 내려도, 나는 그 이상으로 카무이를 좋아해요.", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 내가 아는 카무이가 아니라면, 그 누구와도 가까워질 수 없고, 대신 할 수 없으니까. ⋯그게 사랑이라고도 해요.", desc: "The Stillness of Dawn" },
        { title: "후보 18 : 그래, 대신할 수 없는 존재⋯. 어떤 것도 그 자리를 대신할 수 없는 존재가, 내겐 당신이에요.", desc: "The Stillness of Dawn" },
        { title: "후보 18 : ⋯저언, 그 기준을 모르겠단 말이에요. 이렇게 카무이가 좋다는 마음을 표현하면 꼭 기어오른다고 하잖아요? 나는 그냥 카무이가 너무너무 좋아서 못 참겠는 것 뿐인데.", desc: "どっちが好きなの?" },
        { title: "후보 18 : 그럼요~. 정말 맛있는데요? 카무이, 연습하는 것 같더니 진짜루 그 진가가 발휘되는 거 아니에요? 다 먹을 수 있을 것 같은데에.", desc: "どっちが好きなの?" },
        { title: "후보 18 : 흠~, 세상에 카무이보다 소중한 게 어디 있어요? 아, 카무이는 아니라는 건가?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 나는 정말로 카무이가 하고 싶은 거면 아무래도 좋은데. 카무이가 좋아하는 걸 보고 싶은 거니까. 괜한 심술이 난다.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 :  카무이가 좋아하면 저도 좋다는 거. 진심인데, 아직도 잘 모르겠어요?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 결국엔 난 어떤 일이 있어도 내가 돌아갈 곳은 당신 뿐이에요. 카무이가 내가 정말 싫어진대도 떠나지 않을거라구요.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 으음~, 내가 세상 유일하게 믿을 수 있는 사람은 카무이 단 한 사람뿐이라구요. 세상에 배신 당했던 기억에 묶여 살던 저를 끈질기게 구해준 카무이만을 지금까지 믿은걸요. 한순간도 빠짐없이.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 카무이는 고양이도 아니면서, 자꾸 쑥스러워지면 도망간단 말이죠.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 숨 막힌다는 말에도 내색하지 않고 강하게 끌어안았다. 내가 그러고 싶은걸. 금방까지 속상했던 탓일지도 모르겠다. 난 카무이를 얼마나 좋아하는지 계속 얘기해 주고 싶은데 자꾸만 카무이가 도와주질 않아서. 복수라도 해주고 싶었던 걸지도?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 있잖아요~. 어디서 본 건데요. 시계를 선물해주는 건 당신의 시간을 갖고 싶다는 뜻이 있대요~. 그러니까, 카무이의 시간은 제 거예요. 알겠죠~? 아, 환불은 안 돼요! 이미 받아준 거니까?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 실실 웃는 소리를 흘리며 잡은 손목을 풀어주고 그대로 꾸-욱 껴안는다. 지금까지 살살 눈치보면서 못했던 만큼!", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 됐다, 카무이 충전 완료~. 지금까지 돌아다니느라 가까이 붙어있지 못했잖아요? 길거리에서는 안고 있을 수도 없구. 완전 카무이 부족 현상~. 조금만 안고 있어도 기력까지 꽉 차서 좋아요~. 카무이도 엄청 바라고 있었으면서? 아니에요?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 감정 하나 제대로 숨기지 못해서 솔직한 점이 좋거든요~. 아, 물론 그런 주제에 감춰보겠다고 아닌 척 하는 건 조금, 마음에 안들지만?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 완전 싫어요! 전 다 물어보고 싶단 말이에요. 뭐가 얼마나 맛있고, 뭐는 별로였고, 얼마나 배부르고 뭘 더 먹으면 좋겠는지 다 물어보고 싶다구요!", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 항상 말하지만, 별로 미안하다는 소리 듣고 싶어서 그런 말 한 거 아니에요~. 그냥 조옴, 제 마음을 알아주면 좋겠어서요. 카무이를 먼저 생각하는 게 제게 있어서 엄청 큰 부분이거든요. 마찬가지잖아요, 솔직히. 그래서, 그래서⋯. 제 진심을 몰라주는 것 같은 게 조금 슬펐을 뿐이에요~. 알죠?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 카무이가 가지고 있는 마음도, 생각도. 분명 그게 맞는데 확신하지 못하고 도려내듯이 잘라내지 않아요? 그게 저에게는⋯. 저를 몰라주는 것 같이 느껴져요. 내가 지금까지 카무이에게 보여줬던 건 다 장난처럼 느껴진 건가 싶어서.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 저에 대한 생각이나 감정 정도는 스스로를 믿어도 괜찮은 거 아니에요? 자신감을 쪼옴~, 가져도 되잖아요. 젊은 나이에 형사가 된 이런 완벽한 사람이 자진해서 카무이 옆에 있겠다는데. 카무이가 쟁취했는데―?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 저야말로, 카무이가 없었으면 다 포기했을거라구요. 그런 대단한 사람이 바로 카무이니까~. 그 부분에서는 본인을 조금이라도 믿으면 되는게 아닌가⋯, 해서. ", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 남들 만나는 시간보다 카무이랑 있는 시간이 더 좋고 소중해요. 카무이가 원하는 대로 해주고 싶구, 항상 같이 있고 싶고⋯. 그렇게 이야기하면 저만 마음대로 해도 되고 카무이는 제 말만 들었으면 좋겠다고 하는 사람처럼 보이잖아요? 일방적인 게 아닌데! 그래서, 저는 카무이가 자주 욕심부려주면 좋겠다구요~.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 항상 제가 먼저 안아주고, 손도 잡아주잖아요? 그치만, 자주 이렇게 먼저 해주길 원할 때도 많았거든요.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 있죠~. 말을 안하면 모른다고 제가 늘 말하잖아요. 내가 괜한 말을 꺼낸 게 아니구나, 사실 같은 마음을 가지고 있었구나―, 하는게. 저는 정말 좋았는걸요. 그래서 진심으로 좋아요. 괜찮지 않을 이유 있어요?
", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 나는 그래서 욕심이 났던 모양이다. 되돌려 받지 않아도 된다 생각했던 것들이 당신만 보면 자꾸만 욕심이 나서. 내 진심을 이해하려는 당신에게, 모든 것을 보상받고 싶어졌던 걸지도 모른다. 그렇기에 내가 당신의 마음을 갈구하는 것은, 당신 때문이라고. 그때나 지금나 다시 잃어버릴지도 모른다는 불안감에 후회하고 싶지 않았다. 기다림이 익숙하다 이야기하는 주제에 조바심이나 내고 있으니. 이토록 볼품없이 어지럽힌 감정을 이야기하는 것이 좋았다. 온기가 머무는 손을 돌려 맞잡는다.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 :  일주일 동안~, 엄청 재밌었던 거 알아요? 카무이, 제가 모르는 곳에서 엄청 귀여운 짓 하고 있었더라구요? 한번 저지르면 끝나는 일인데~, 왜 그리 한참 걸리는지.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : (평소에 내가 하는 짓이라고 생각할 정도면 굳이 스스로를 막을 이유도 없으니까. 반대쪽 뺨에 여러번 입을 찍어누른다. 실실 웃어대는 소리가 샌다.) 이 정도면 대답이 됐어요? 좋은데, 엄―청.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 늘 남들의 눈치나 살살 살피며 듣기 좋은 말만 골라 떠들어대는게 제 인생인걸요. 어렵지 않잖아요. 그치만, 있죠~. 그런 거짓말로 가득 찬 인생에 유일한 진실이 당신 하나뿐이라면 믿을 수 있어요? 그 사람을 앞에 두고 제가 거짓말을 할리가 없잖아요.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 내 세상에 하나 밖에 없는 사람이라는 건, 누구에게도 허락하지 않으려고 했다는 거니까. 당신이 나를 이렇게 만든 거예요. 그러니 당신에게만 허락하는 거라구요. 카무이, 안도가 아니면 누가 나를 누릴 수 있겠어요?", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 싫을리가 없잖아요⋯. 조금 놀랐을 뿐이고, 그리고⋯. 진심이 잘 느껴져서, 그게 너무 좋아서⋯. 어쩔 줄 모르겠을 뿐인데⋯.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : ⋯나는 카무이가 정말 좋아요. 모든 것이 오답투성이에, 혹시라도 하는 마음을 염두해두는 겁쟁이. 떠나기 싫은 사람을 먼저 내보내려는 것도, 스스로 보호하는 꼴이 티가 나거든요. 그런~, 솔직한 사람이라 마음에 들었어요. 지금은, 나를 생각해서 양보해 주고 내가 원한다면 욕심도 내어주구요. 어디에 견주어보지 못할 만큼~, 제게 중요한 존재예요. ", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 저 이제 당신에 대한 거라면, 아무것도 잊어버리고 싶지 않아요. 잃어버리고 싶지 않아도 않구요. 이 시간들, 내 이름을 꾹꾹 담아 불러주는 모든 순간들, 전부. 당신이 행복이라 말하는 모든 시간 속에 내가 있으면 좋겠어. 나를 보며 웃거나, 화내거나, 울거나 하는 것조차 모두 내 시간의 일부였으면 하는 욕심이 들 정도로 그만큼 모든게 소중해요. 그러니까⋯. 지금이 마음에 든다고 혹시 모르는 일에 나를 걸고 싶지 않아요. 정말 아무런 문제가 없는 건 아닐까 싶을때 꼭 문제가 일어나는거 알죠?그런 위험을 감수할 정도로 원하지는 않는다구요. 지금의 나에겐 당신이 있는 것 하나로 충분한 거 같아요", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : ⋯나도, 내 모든 건 당신으로부터 나온 것이니까요. 살고 싶다는 감정도, 살아서 더 많은 것들을 함께 경험하고 싶다는 생각도 전부.", desc: "네가 회피형이면 나는 추격형이다" },
        { title: "후보 18 : 엄~청, 가슴이 답답해서. 지금 말하지 않으면 안 될 것 같았어요. ⋯이 정도로 끈질기게 살아있어서 다행이라고 생각해 본 게, 처음이라. 당신을 이렇게나 좋아한다는 감정을⋯. 지금은 빠짐없이 전해질 수 있다는 게 기뻐서 견딜 수가 없잖아요. 그래서 꼭 얘기해주고 싶었어요. 당신 덕에 내가 이렇게나 살고 있다구.", desc: "네가 회피형이면 나는 추격형이다" },   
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
