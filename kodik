<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Турнир персонажей 🏆</title>
  <style>
    :root {
      --bg: #0a0c16;
      --panel: #12162a;
      --card: #171c33;
      --card-border: #2a3154;
      --accent: #8b5cf6;
      --accent2: #ec4899;
      --gold: #fbbf24;
      --green: #22c55e;
      --text: #eef2ff;
      --muted: #8b93b5;
      --line: #3a4370;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background:
        radial-gradient(circle at 15% -10%, #241b52 0%, transparent 45%),
        radial-gradient(circle at 100% 0%, #3b1040 0%, transparent 40%),
        var(--bg);
      min-height: 100vh;
      color: var(--text);
      padding: 16px 14px 40px;
    }
    #app { max-width: 900px; margin: 0 auto; }

    header { text-align: center; margin-bottom: 18px; }
    header h1 {
      font-size: 27px;
      background: linear-gradient(90deg, var(--accent), var(--accent2), var(--gold));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      letter-spacing: 0.5px;
    }
    #round-info {
      color: var(--muted);
      font-size: 13px;
      margin-top: 6px;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    #game-area {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      animation: fadeIn 0.35s ease;
    }
    .card {
      background: linear-gradient(180deg, rgba(139,92,246,0.10), var(--card) 35%);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 18px 16px 16px;
      position: relative;
      overflow: hidden;
      animation: popIn 0.35s ease;
      display: flex;
      flex-direction: column;
    }
    .card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
    }
    .badge {
      align-self: center;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      padding: 5px 14px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 1.5px;
      margin-bottom: 12px;
    }
    .hidden-label {
      text-align: center;
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 10px;
    }
    .facts { display: flex; flex-direction: column; gap: 10px; margin-bottom: 16px; flex: 1; }
    .fact {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 12px;
      padding: 11px 12px;
      font-size: 14.5px;
      line-height: 1.45;
      color: #dfe5ff;
    }
    .fact.secret {
      border: 1px dashed var(--gold);
      background: rgba(251,191,36,0.10);
    }
    .fact-tag {
      display: block;
      font-size: 10.5px;
      letter-spacing: 1.2px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 4px;
      font-weight: 700;
    }
    .fact.secret .fact-tag { color: var(--gold); }

    .choose-btn {
      width: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      color: #fff;
      border: none;
      padding: 13px;
      border-radius: 14px;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }
    .choose-btn:active { transform: scale(0.97); }

    #reveal-area { text-align: center; animation: fadeIn 0.35s ease; }
    #reveal-area h2 { font-size: 20px; margin-bottom: 14px; color: var(--accent2); }
    .reveal-card {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 22px 18px;
      max-width: 340px;
      margin: 0 auto 10px;
    }
    .reveal-photo {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      margin: 8px auto 12px;
      overflow: hidden;
      border: 2px solid var(--accent);
      box-shadow: 0 0 20px rgba(139,92,246,0.4);
      background: #12162a;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .reveal-photo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center 30%;
    }
    .reveal-card h3 { font-size: 21px; margin-bottom: 4px; }
    .reveal-sub { font-size: 12px; color: var(--muted); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 1px; }
    .reveal-card p { color: #cbd5e1; font-size: 14.5px; line-height: 1.5; }
    .winner-note { font-size: 13.5px; color: var(--accent); margin: 10px 0 2px; }

    #next-btn {
      display: block;
      margin: 14px auto 0;
      background: linear-gradient(90deg, var(--green), #15803d);
      color: #fff;
      border: none;
      padding: 14px 34px;
      border-radius: 14px;
      font-size: 15.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(34,197,94,0.28);
    }
    #next-btn:active { transform: scale(0.97); }

    #final-area { text-align: center; animation: fadeIn 0.4s ease; }
    #final-area h2 {
      font-size: 25px;
      margin-bottom: 12px;
      background: linear-gradient(90deg, var(--gold), #f97316);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .final-card { border-color: var(--gold); box-shadow: 0 0 40px rgba(251,191,36,0.16); }
    .final-card .reveal-photo { border-color: var(--gold); box-shadow: 0 0 20px rgba(251,191,36,0.5); }

    #bracket-wrap {
      margin-top: 26px;
      background: rgba(18,22,42,0.78);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 16px 8px 20px;
      overflow-x: auto;
    }
    #bracket-wrap h3 {
      text-align: center;
      font-size: 12px;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 16px;
      font-weight: 700;
    }
    .bracket {
      display: grid;
      grid-template-columns: 1fr 44px 1fr 44px 1fr 44px 1fr;
      align-items: stretch;
      min-width: 620px;
      padding: 0 6px;
    }
    .bcol {
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      gap: 10px;
    }
    .slot {
      width: 72px;
      height: 72px;
      border-radius: 12px;
      border: 1px solid var(--line);
      background: #0f1325;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      flex-shrink: 0;
      transition: all 0.3s ease;
      margin: 0 auto;
      overflow: hidden;
    }
    .slot .num {
      position: absolute;
      top: 4px;
      left: 4px;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: rgba(10,12,22,0.85);
      border: 1px solid var(--line);
      color: var(--muted);
      font-size: 11px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 2;
    }
    .slot img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center 30%;
    }
    .slot.lost {
      border-color: var(--accent2);
      box-shadow: 0 0 14px rgba(236,72,153,0.35);
    }
    .slot.lost .num { border-color: var(--accent2); color: #fff; background: var(--accent2); }
    .slot.alive {
      border-style: dashed;
      color: var(--muted);
      background: repeating-linear-gradient(45deg, #101428, #101428 5px, #131832 5px, #131832 10px);
    }
    .slot.alive .silhouette {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      color: #3d4670;
      background: #12162a;
    }
    .slot.champion {
      border-color: var(--gold);
      box-shadow: 0 0 20px rgba(251,191,36,0.5);
    }
    .slot.champion .num { border-color: var(--gold); color: #000; background: var(--gold); }
    .slot.unknown { color: #3d4670; font-size: 18px; }

    .connector { position: relative; display: flex; align-items: center; }
    .connector svg { width: 100%; height: 100%; overflow: visible; }
    .connector path { stroke: var(--line); stroke-width: 1.6; fill: none; }

    .hidden { display: none !important; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes popIn {
      from { opacity: 0; transform: scale(0.96); }
      to { opacity: 1; transform: scale(1); }
    }

    @media (max-width: 560px) {
      #game-area { grid-template-columns: 1fr; }
      header h1 { font-size: 22px; }
      .slot { width: 62px; height: 62px; }
      .bracket { min-width: 560px; }
    }
  </style>
</head>
<body>
  <div id="app">
    <header>
      <h1>🏆 Турнир персонажей</h1>
      <p id="round-info">1/4 финала</p>
    </header>

    <main id="game-area"></main>
    <div id="reveal-area" class="hidden"></div>
    <button id="next-btn" class="hidden">Дальше →</button>
    <div id="final-area" class="hidden"></div>

    <div id="bracket-wrap">
      <h3>Турнирная сетка</h3>
      <div class="bracket" id="bracket"></div>
    </div>
  </div>

  <script>
    const GAME_DATA = {
      items: [
        {
          id: 1, number: 1, name: "Годжо Сатору", emoji: "🤞",
          photo: "1.jpg",
          description: "Сильнейший маг современности. Любит сладкое и подшучивать над всеми.",
          rounds: [
            "Маг высшего класса Токийского магического техникума. Носит повязку на глазах.",
            "Очень любит сладкое и конфеты. Не выносит, когда ему указывают, что делать.",
            "Его цель — воспитать сильных магов и изменить мир."
          ],
          secret: "Его техника — «Бесконечность», а глаза видят всё насквозь."
        },
        {
          id: 2, number: 2, name: "Итадори Юдзи", emoji: "👊",
          photo: "2.jpg",
          description: "Добрый парень с огромной физической силой. Всегда защищает друзей.",
          rounds: [
            "Учится в магическом техникуме. Обладает огромной физической силой.",
            "Очень любит поесть, особенно мясо. Не терпит несправедливость.",
            "Всегда помогает слабым, даже рискуя собой."
          ],
          secret: "В его теле живёт древний проклятый дух, которого он подчинил своей воле."
        },
        {
          id: 3, number: 3, name: "Оккоцу Юта", emoji: "🗡️",
          photo: "3.jpg",
          description: "Тихий и мягкий юноша с огромным потенциалом. Дружит с детства с Рикой.",
          rounds: [
            "Обладает очень мягким характером. У него есть подруга детства.",
            "Стеснительный и замкнутый. Не любит быть в центре внимания.",
            "Всегда защитит близких, даже если это опасно."
          ],
          secret: "Связан с самой сильной проклятой энергией — Рикой, которая всегда рядом."
        },
        {
          id: 4, number: 4, name: "Фусигуро Мэгуми", emoji: "🖤",
          photo: "4.jpg",
          description: "Спокойный и рассудительный маг. Всегда сохраняет хладнокровие.",
          rounds: [
            "Спокойный и серьёзный маг. Сохраняет хладнокровие в опасных ситуациях.",
            "Ценит справедливость. Обожает животных.",
            "Не любит, когда кто-то переходит границы."
          ],
          secret: "Его техника — призыв теневых существ, и он идёт по стопам отца."
        },
        {
          id: 5, number: 5, name: "Кугисаки Нобара", emoji: "🔨",
          photo: "5.jpg",
          description: "Энергичная и смелая девушка-маг. Всегда говорит то, что думает.",
          rounds: [
            "Энергичная и уверенная в себе девушка-маг.",
            "Не любит, когда её недооценивают. Любит моду и красивые вещи.",
            "Всегда говорит то, что думает."
          ],
          secret: "Её мотивация — защищать людей и доказать, что она сильный маг."
        },
        {
          id: 6, number: 6, name: "Нанами Кэнто", emoji: "💼",
          photo: "6.jpg",
          description: "Взрослый и ответственный маг. Работает ради зарплаты и спокойствия.",
          rounds: [
            "Взрослый и ответственный маг, серьёзно относится к работе.",
            "Любит порядок и планирование. Не терпит суеты и безответственности.",
            "Работает ради зарплаты и спокойной жизни."
          ],
          secret: "Несмотря на строгость, он очень заботится о своих учениках."
        },
        {
          id: 7, number: 7, name: "Сукуна", emoji: "👹",
          photo: "7.jpg",
          description: "Древний проклятый дух. Высокомерный, сильный и очень опасный.",
          rounds: [
            "Обладает божественной силой и красными глазами. Его татуировки — знак силы.",
            "Очень гордый и высокомерный. Не любит слабых и не терпит неповиновения.",
            "Ищет развлечений и наслаждается битвой."
          ],
          secret: "Его истинная цель — уничтожить человечество и править миром."
        },
        {
          id: 8, number: 8, name: "Инумаки Тогэ", emoji: "🗣️",
          photo: "8.jpg",
          description: "Маг с резким языком, но добрым сердцем. Гордый и принципиальный.",
          rounds: [
            "Гордый и принципиальный маг. Говорит очень прямо.",
            "Не любит слабость и нерешительность. Уважает тех, кто держит слово.",
            "Иногда говорит резко, но всегда по делу."
          ],
          secret: "За резкостью скрывается искренняя забота о друзьях и чувство справедливости."
        }
      ]
    };

    const state = {
      round: 1,
      pairIndex: 0,
      pairs: [],
      alive: [...GAME_DATA.items],
      eliminated: [],
      currentPair: [],
      winner: null,
      loser: null,
      champion: null
    };

    const gameArea = document.getElementById('game-area');
    const revealArea = document.getElementById('reveal-area');
    const nextBtn = document.getElementById('next-btn');
    const finalArea = document.getElementById('final-area');
    const roundInfo = document.getElementById('round-info');
    const bracket = document.getElementById('bracket');

    const ROUND_NAMES = ['1/4 финала', '1/2 финала', 'Финал'];

    function getFacts(item, round) {
      if (round === 3) {
        return [
          { text: item.rounds[0], tag: 'Факт 1' },
          { text: item.rounds[1], tag: 'Факт 2' },
          { text: item.rounds[2], tag: 'Факт 3' },
          { text: item.secret, tag: '🔒 Секрет', secret: true }
        ];
      }
      if (round === 2) {
        return [
          { text: item.rounds[0], tag: 'Факт 1' },
          { text: item.rounds[1], tag: 'Факт 2' }
        ];
      }
      return [{ text: item.rounds[0], tag: 'Факт 1' }];
    }

    function buildPairs() {
      const sorted = [...state.alive].sort((a, b) => a.number - b.number);
      state.pairs = [];
      for (let i = 0; i < sorted.length; i += 2) {
        state.pairs.push([sorted[i], sorted[i + 1]]);
      }
      state.pairIndex = 0;
    }

    function startRound() {
      revealArea.classList.add('hidden');
      nextBtn.classList.add('hidden');
      finalArea.classList.add('hidden');
      gameArea.classList.remove('hidden');
      roundInfo.textContent = ROUND_NAMES[state.round - 1];
      buildPairs();
      showNextPair();
    }

    function showNextPair() {
      if (state.pairIndex >= state.pairs.length) {
        state.round++;
        startRound();
        return;
      }
      state.currentPair = state.pairs[state.pairIndex];
      renderPair();
    }

    function renderPair() {
      gameArea.innerHTML = '';
      state.currentPair.forEach(item => {
        const facts = getFacts(item, state.round);
        const card = document.createElement('div');
        card.className = 'card';
        card.innerHTML = `
          <div class="badge">Участник №${item.number}</div>
          <div class="hidden-label">Личность скрыта ❓</div>
          <div class="facts">
            ${facts.map(f => `
              <div class="fact ${f.secret ? 'secret' : ''}">
                <span class="fact-tag">${f.tag}</span>
                ${f.text}
              </div>
            `).join('')}
          </div>
          <button class="choose-btn" data-id="${item.id}">Выбрать этого</button>
        `;
        gameArea.appendChild(card);
      });

      gameArea.querySelectorAll('.choose-btn').forEach(btn => {
        btn.addEventListener('click', () => chooseWinner(Number(btn.dataset.id)));
      });
    }

    function chooseWinner(id) {
      state.winner = state.currentPair.find(p => p.id === id);
      state.loser = state.currentPair.find(p => p.id !== id);
      state.eliminated.push(state.loser);
      state.alive = state.alive.filter(p => p.id !== state.loser.id);
      showReveal();
      renderBracket();
    }

    function showReveal() {
      gameArea.classList.add('hidden');
      revealArea.classList.remove('hidden');
      revealArea.innerHTML = `
        <h2>💔 Проигравший раскрыт!</h2>
        <div class="reveal-card">
          <div class="badge">Участник №${state.loser.number}</div>
          <div class="reveal-photo">
            <img src="${state.loser.photo}" alt="${state.loser.name}" 
                 onerror="this.style.display='none'; this.parentElement.innerHTML='<span style=\\'font-size:48px\\'>${state.loser.emoji}</span>';">
          </div>
          <h3>${state.loser.name}</h3>
          <div class="reveal-sub">Личность раскрыта</div>
          <p>${state.loser.description}</p>
        </div>
        <p class="winner-note">🏅 Победитель остаётся в тайне и проходит дальше!</p>
      `;
      nextBtn.classList.remove('hidden');
      const isLastPair = state.pairIndex === state.pairs.length - 1;
      if (state.round === 3) {
        nextBtn.textContent = 'Раскрыть чемпиона 🏆';
      } else if (isLastPair) {
        nextBtn.textContent = state.round === 1 ? 'К полуфиналам →' : 'К финалу →';
      } else {
        nextBtn.textContent = 'Следующая пара →';
      }
    }

    nextBtn.addEventListener('click', () => {
      if (state.round === 3 && state.pairIndex === state.pairs.length - 1) {
        revealChampion();
        return;
      }
      state.pairIndex++;
      if (state.pairIndex >= state.pairs.length) {
        state.round++;
        startRound();
      } else {
        revealArea.classList.add('hidden');
        nextBtn.classList.add('hidden');
        gameArea.classList.remove('hidden');
        showNextPair();
      }
    });

    function revealChampion() {
      state.champion = state.winner;
      gameArea.classList.add('hidden');
      revealArea.classList.add('hidden');
      nextBtn.classList.add('hidden');
      finalArea.classList.remove('hidden');

      finalArea.innerHTML = `
        <h2>🏆 Чемпион турнира!</h2>
        <div class="reveal-card final-card">
          <div class="badge">Участник №${state.champion.number}</div>
          <div class="reveal-photo">
            <img src="${state.champion.photo}" alt="${state.champion.name}" 
                 onerror="this.style.display='none'; this.parentElement.innerHTML='<span style=\\'font-size:48px\\'>${state.champion.emoji}</span>';">
          </div>
          <h3>${state.champion.name}</h3>
          <div class="reveal-sub">Личность раскрыта</div>
          <p>${state.champion.description}</p>
        </div>
        <button onclick="location.reload()">Играть снова 🔄</button>
      `;
      renderBracket();
      window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
    }

    function renderBracket() {
      const eliminatedIds = state.eliminated.map(p => p.id);
      const champion = state.champion;

      function slot(item, status) {
        if (!item) return `<div class="slot unknown">·</div>`;
        const revealed = status === 'lost' || status === 'champion';
        
        const content = revealed 
          ? `<img src="${item.photo}" alt="${item.name}" 
                  onerror="this.style.display='none'; this.parentElement.innerHTML='<span style=\\'font-size:28px\\'>${item.emoji}</span>';">`
          : `<div class="silhouette">👤</div>`;

        return `
          <div class="slot ${status}">
            <span class="num">${item.number}</span>
            ${content}
          </div>
        `;
      }

      const col1 = GAME_DATA.items.sort((a,b)=>a.number-b.number).map(item => {
        const lost = eliminatedIds.includes(item.id);
        return slot(item, lost ? 'lost' : 'alive');
      });

      const lostRound1 = state.eliminated.slice(0, 4).map(p => p.id);
      const passers1 = GAME_DATA.items
        .filter(p => !lostRound1.includes(p.id))
        .sort((a,b)=>a.number-b.number);

      const lostRound2 = state.eliminated.slice(4, 6).map(p => p.id);

      const col2 = passers1.map(item => {
        const lost = lostRound2.includes(item.id);
        return slot(item, lost ? 'lost' : 'alive');
      });

      const passers2 = passers1.filter(p => !lostRound2.includes(p.id));
      const lostRound3 = state.eliminated.slice(6, 7).map(p => p.id);

      const col3 = passers2.map(item => {
        const lost = lostRound3.includes(item.id);
        if (lost) return slot(item, 'lost');
        if (champion && item.id === champion.id) return slot(item, 'champion');
        return slot(item, 'alive');
      });

      const col4 = champion ? slot(champion, 'champion') : `<div class="slot unknown">?</div>`;

      const conn1 = `
        <svg viewBox="0 0 100 100" preserveAspectRatio="none">
          <path d="M0 6 H50 V19 H0" />
          <path d="M0 31 H50 V44 H0" />
          <path d="M0 56 H50 V69 H0" />
          <path d="M0 81 H50 V94 H0" />
        </svg>`;
      const conn2 = `
        <svg viewBox="0 0 100 100" preserveAspectRatio="none">
          <path d="M0 25 H50 V75 H0" />
          <path d="M0 75 H50 V25 H0" />
        </svg>`;
      const conn3 = `
        <svg viewBox="0 0 100 100" preserveAspectRatio="none">
          <path d="M0 25 H50 V75 H0" />
        </svg>`;

      bracket.innerHTML = `
        <div class="bcol">${col1.join('')}</div>
        <div class="connector">${conn1}</div>
        <div class="bcol">${col2.join('')}</div>
        <div class="connector">${conn2}</div>
        <div class="bcol">${col3.join('')}</div>
        <div class="connector">${conn3}</div>
        <div class="bcol">${col4}</div>
      `;
    }

    startRound();
    renderBracket();
  </script>
</body>
</html>
