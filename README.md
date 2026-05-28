<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>학교용 랜덤 팀 구성 프로그램</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- html2canvas for capturing results -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@300;400;500;600;700;800&display=swap');
    body {
      font-family: 'Pretendard', sans-serif;
    }
    .animate-spin-slow {
      animation: spin 8s linear infinite;
    }
    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
  </style>
</head>
<body class="bg-slate-50 min-h-screen text-slate-800">

  <div class="max-w-6xl mx-auto px-4 py-8">
    <!-- 헤더 -->
    <header class="text-center mb-10">
      <div class="inline-flex items-center justify-center bg-indigo-600 text-white p-3 rounded-2xl shadow-lg mb-4">
        <i class="fa-solid fa-users-rectangle text-3xl"></i>
      </div>
      <h1 class="text-3xl font-extrabold text-slate-900 tracking-tight sm:text-4xl">학급 랜덤 팀 생성기</h1>
      <p class="mt-2 text-base text-slate-500">성별 개별 지정, 결석자 분리, 기피 대상 분리 및 자유로운 수동 이동 기능까지</p>
    </header>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
      
      <!-- 왼쪽: 입력 및 설정 영역 (7단) -->
      <div class="lg:col-span-7 space-y-6">
        
        <!-- 1. 학생 정보 입력 및 성별 설정 카드 -->
        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 space-y-5">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <div class="flex items-center gap-2">
              <span class="flex items-center justify-center w-7 h-7 rounded-full bg-indigo-100 text-indigo-600 font-bold text-sm">1</span>
              <h2 class="text-lg font-bold text-slate-950">학생 정보 입력 및 성별 지정</h2>
            </div>
          </div>

          <!-- 라디오 탭 -->
          <div class="flex gap-4">
            <label class="flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-indigo-600 bg-indigo-50/50 text-indigo-700" id="tab-names-label">
              <input type="radio" name="inputType" value="names" checked class="sr-only" onchange="toggleInputType('names')">
              <i class="fa-solid fa-signature"></i>
              <span class="font-medium text-sm">이름으로 입력</span>
            </label>
            <label class="flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-slate-200 hover:border-slate-300 text-slate-600" id="tab-nums-label">
              <input type="radio" name="inputType" value="nums" class="sr-only" onchange="toggleInputType('nums')">
              <i class="fa-solid fa-list-ol"></i>
              <span class="font-medium text-sm">번호로 입력</span>
            </label>
          </div>

          <!-- 이름 입력 폼 -->
          <div id="input-names-box" class="space-y-3">
            <p class="text-xs text-slate-400">
              * 학생 이름을 <strong>띄어쓰기, 줄바꿈, 혹은 쉼표(,)</strong>로 구분하여 입력하세요.
            </p>
            <textarea id="rawNames" oninput="syncStudentList()" class="w-full h-28 p-4 border border-slate-200 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none text-sm resize-none" placeholder="김철수 이영희 박민수 홍길동 신사임당 ..."></textarea>
          </div>

          <!-- 번호 입력 폼 (숨겨짐) -->
          <div id="input-nums-box" class="hidden space-y-4">
            <p class="text-xs text-slate-400">
              * 번호 범위를 지정하면 자동으로 번호 명단이 생성됩니다.
            </p>
            <div class="flex items-center gap-3">
              <input type="number" id="numStart" min="1" value="1" oninput="syncStudentList()" class="w-20 p-2.5 border border-slate-200 rounded-lg text-center font-semibold focus:ring-2 focus:ring-indigo-500 outline-none">
              <span class="text-slate-400 font-bold">~</span>
              <input type="number" id="numEnd" min="1" value="25" oninput="syncStudentList()" class="w-20 p-2.5 border border-slate-200 rounded-lg text-center font-semibold focus:ring-2 focus:ring-indigo-500 outline-none">
              <span class="text-sm text-slate-500">번까지 생성</span>
            </div>
            
            <div class="bg-slate-50 p-4 rounded-xl space-y-2">
              <span class="text-xs font-semibold text-slate-600">성별 일괄 설정 도우미:</span>
              <div class="grid grid-cols-2 gap-2">
                <button onclick="setNumsGenderBulk('even')" class="px-3 py-2 bg-white border border-slate-200 text-slate-700 rounded-lg text-xs hover:bg-slate-100 font-medium active:scale-95 transition-transform">짝수(여), 홀수(남)</button>
                <button onclick="setNumsGenderBulk('odd')" class="px-3 py-2 bg-white border border-slate-200 text-slate-700 rounded-lg text-xs hover:bg-slate-100 font-medium active:scale-95 transition-transform">홀수(여), 짝수(남)</button>
              </div>
            </div>
          </div>

          <!-- 실시간 성별 클릭 지정 영역 -->
          <div class="border-t border-slate-100 pt-4">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-bold text-slate-900 flex items-center gap-1.5">
                <i class="fa-solid fa-user-check text-indigo-500"></i> 학생 목록 및 성별 지정 (클릭하여 전환)
              </span>
              <span id="student-count-badge" class="text-xs bg-indigo-50 text-indigo-600 font-semibold px-2 py-0.5 rounded-full">등록: 0명</span>
            </div>
            <p class="text-[11px] text-slate-400 mb-3">
              * 아래 학생 칩을 누르면 성별이 변경됩니다: <span class="inline-block w-2.5 h-2.5 bg-slate-200 rounded-full"></span> 미지정 ➡️ <span class="inline-block w-2.5 h-2.5 bg-sky-200 rounded-full"></span> 남성 ➡️ <span class="inline-block w-2.5 h-2.5 bg-rose-200 rounded-full"></span> 여성
            </p>
            
            <!-- 동적으로 생성되는 개별 성별 지정 리스트 -->
            <div id="gender-click-container" class="flex flex-wrap gap-2 max-h-56 overflow-y-auto p-3 bg-slate-50 rounded-xl border border-slate-150">
              <p class="text-xs text-slate-400 italic py-2 mx-auto">학생 정보가 입력되면 이곳에 이름이 표시됩니다.</p>
            </div>
          </div>
        </div>

        <!-- 2. 팀 조건 설정 카드 -->
        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 space-y-5">
          <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
            <span class="flex items-center justify-center w-7 h-7 rounded-full bg-indigo-100 text-indigo-600 font-bold text-sm">2</span>
            <h2 class="text-lg font-bold text-slate-950">팀 구성 옵션 설정</h2>
          </div>

          <!-- 팀 기준 방식 선택 -->
          <div>
            <span class="block text-sm font-semibold text-slate-700 mb-2">팀 분할 기준</span>
            <div class="grid grid-cols-2 gap-3">
              <button onclick="changeTeamCriteria('count')" id="btn-criteria-count" class="py-2.5 px-4 rounded-xl border-2 border-indigo-600 text-indigo-700 bg-indigo-50/50 text-sm font-semibold flex items-center justify-center gap-2">
                <i class="fa-solid fa-cubes"></i> 총 팀 개수 기준
              </button>
              <button onclick="changeTeamCriteria('size')" id="btn-criteria-size" class="py-2.5 px-4 rounded-xl border-2 border-slate-200 text-slate-600 text-sm font-medium flex items-center justify-center gap-2">
                <i class="fa-solid fa-user-group"></i> 팀당 인원수 기준
              </button>
            </div>
          </div>

          <!-- 인원 수 조절 -->
          <div class="flex items-center justify-between bg-slate-50 p-4 rounded-xl">
            <div>
              <span id="criteria-label" class="text-sm font-bold text-slate-800">만들고 싶은 총 팀의 개수</span>
              <p id="criteria-desc" class="text-xs text-slate-400 mt-1">입력된 학생 수에 맞춰 균등하게 팀이 배정됩니다.</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="adjustTeamValue(-1)" class="w-9 h-9 flex items-center justify-center bg-white border border-slate-200 rounded-lg hover:bg-slate-100 active:scale-95 text-slate-700 transition-transform"><i class="fa-solid fa-minus"></i></button>
              <input type="number" id="teamValue" value="4" min="1" class="w-12 text-center font-bold bg-transparent text-lg focus:outline-none">
              <button onclick="adjustTeamValue(1)" class="w-9 h-9 flex items-center justify-center bg-white border border-slate-200 rounded-lg hover:bg-slate-100 active:scale-95 text-slate-700 transition-transform"><i class="fa-solid fa-plus"></i></button>
            </div>
          </div>

          <!-- 3. 성별 배치 옵션 -->
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-semibold text-slate-700 flex items-center gap-1.5">
                <i class="fa-solid fa-venus-mars text-indigo-500"></i> 성별 조건 배치
              </span>
              <span class="text-xs bg-slate-100 text-slate-500 px-2 py-0.5 rounded-full">선택 사항</span>
            </div>
            <div class="grid grid-cols-3 gap-2">
              <label class="flex flex-col items-center justify-center p-3 rounded-xl border cursor-pointer text-center bg-indigo-50/40 border-indigo-500 text-indigo-800" id="gender-none-label">
                <input type="radio" name="genderOption" value="none" checked class="sr-only" onchange="toggleGenderOption('none')">
                <span class="text-sm font-bold">제한 없음</span>
                <span class="text-[10px] text-slate-400 mt-1">성별 무관하게 섞기</span>
              </label>
              <label class="flex flex-col items-center justify-center p-3 rounded-xl border cursor-pointer text-center border-slate-200 text-slate-600 hover:bg-slate-50" id="gender-mix-label">
                <input type="radio" name="genderOption" value="mix" class="sr-only" onchange="toggleGenderOption('mix')">
                <span class="text-sm font-bold">혼성 고루 분배</span>
                <span class="text-[10px] text-slate-400 mt-1">성별 비율 균등 배치</span>
              </label>
              <label class="flex flex-col items-center justify-center p-3 rounded-xl border cursor-pointer text-center border-slate-200 text-slate-600 hover:bg-slate-50" id="gender-same-label">
                <input type="radio" name="genderOption" value="same" class="sr-only" onchange="toggleGenderOption('same')">
                <span class="text-sm font-bold">동성 위주 배치</span>
                <span class="text-[10px] text-slate-400 mt-1">최대한 동성끼리 매칭</span>
              </label>
            </div>
          </div>
        </div>

        <!-- 4. 결석 학생 방지 -->
        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-4">
            <div class="flex items-center gap-2">
              <span class="flex items-center justify-center w-7 h-7 rounded-full bg-indigo-100 text-indigo-600 font-bold text-sm">3</span>
              <h2 class="text-lg font-bold text-slate-950 flex items-center gap-1.5">
                <i class="fa-solid fa-user-slash text-amber-500"></i> 자주 결석하는 학생들 지정
              </h2>
            </div>
            <span class="text-xs bg-slate-100 text-slate-500 px-2 py-0.5 rounded-full">선택 사항</span>
          </div>
          <p class="text-xs text-slate-400 mb-3">
            * 등록된 학생들은 모둠 학습 마비를 예방하기 위해 **각 조에 고르게 분배**되어 배치됩니다.<br>
            * 위 학생 명단에 존재하는 정확한 이름 혹은 번호로 작성해 주세요. (쉼표나 띄어쓰기로 여러 명 입력 가능)
          </p>
          <input type="text" id="absentInput" class="w-full p-3 border border-slate-200 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none text-sm" placeholder="예: 김철수, 이영희 (번호 입력 시: 3, 5)">
        </div>

        <!-- 5. 분리 학생 지정 카드 -->
        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-4">
            <div class="flex items-center gap-2">
              <span class="flex items-center justify-center w-7 h-7 rounded-full bg-indigo-100 text-indigo-600 font-bold text-sm">4</span>
              <h2 class="text-lg font-bold text-slate-950 flex items-center gap-1.5">
                <i class="fa-solid fa-user-group-slash text-rose-500"></i> 필수 분리 학생 쌍 설정
              </h2>
            </div>
            <span class="text-xs bg-indigo-50 text-indigo-600 px-2 py-0.5 rounded-full font-semibold">동시 배정 불가</span>
          </div>
          <p class="text-xs text-slate-400 mb-4">
            * 교우 관계상 **동일 모둠에 포함될 수 없는** 두 학생의 조합을 설정합니다.
          </p>

          <div class="flex gap-2 mb-4">
            <input type="text" id="splitStudentA" class="flex-1 p-3 border border-slate-200 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none text-sm" placeholder="학생 A">
            <span class="self-center text-slate-400 font-bold"><i class="fa-solid fa-arrows-left-right-to-line"></i></span>
            <input type="text" id="splitStudentB" class="flex-1 p-3 border border-slate-200 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none text-sm" placeholder="학생 B">
            <button onclick="addSplitPair()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-5 py-3 rounded-xl font-bold text-sm transition-all duration-200 flex items-center gap-1">
              <i class="fa-solid fa-plus"></i> 추가
            </button>
          </div>

          <!-- 등록된 분리 리스트 -->
          <div id="splitList" class="flex flex-wrap gap-2">
            <p class="text-xs text-slate-400 italic w-full" id="no-split-msg">현재 등록된 분리 학생 쌍이 없습니다.</p>
          </div>
        </div>

        <!-- 6. 생성하기 버튼 -->
        <button onclick="generateTeams()" class="w-full py-4 bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-extrabold text-lg rounded-2xl shadow-lg hover:shadow-xl hover:shadow-indigo-100 active:scale-[0.99] transition-all duration-150 flex items-center justify-center gap-2">
          <i class="fa-solid fa-dice text-2xl animate-spin-slow"></i> 배치가 완료되었습니다! 팀원 구성하기
        </button>

      </div>

      <!-- 오른쪽: 결과 출력 및 관리 영역 (5단) -->
      <div class="lg:col-span-5 space-y-6">
        
        <!-- 배치 결과 카드 -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden sticky top-6">
          <div class="bg-slate-900 px-6 py-4 flex items-center justify-between text-white">
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-puzzle-piece text-indigo-400"></i>
              <h2 class="font-bold">팀 생성 결과</h2>
            </div>
            <!-- 복사 / 캡처 버튼 -->
            <div class="flex items-center gap-1.5 text-xs">
              <button onclick="copyToClipboard()" class="hover:bg-slate-800 px-2.5 py-1.5 rounded-lg border border-slate-700 flex items-center gap-1 transition-colors">
                <i class="fa-regular fa-copy"></i> 복사
              </button>
              <button onclick="captureResult()" class="hover:bg-slate-800 px-2.5 py-1.5 rounded-lg border border-slate-700 flex items-center gap-1 transition-colors">
                <i class="fa-solid fa-camera"></i> 이미지 저장
              </button>
            </div>
          </div>

          <!-- 결과창 본문 -->
          <div id="result-container" class="p-6 min-h-[450px] flex flex-col justify-between">
            
            <!-- 초기 상태 가이드 메시지 -->
            <div id="empty-state" class="my-auto text-center py-12 space-y-4">
              <div class="w-20 h-20 bg-slate-50 border border-slate-100 text-slate-300 rounded-full flex items-center justify-center mx-auto text-3xl">
                <i class="fa-solid fa-wand-magic-sparkles"></i>
              </div>
              <div class="max-w-xs mx-auto">
                <p class="font-bold text-slate-700 text-base">팀 배치를 진행하세요</p>
                <p class="text-xs text-slate-400 mt-1">왼쪽에서 학생들을 입력하고 하단 칩을 클릭해 성별을 지정한 다음, 분리 조건 및 결석생을 설정하고 하단 버튼을 누르면 이 자리에 결과가 나타납니다.</p>
              </div>
            </div>

            <!-- 수동 자리 재조정 도움말 (배치 시에만 나타남) -->
            <div id="manual-adjust-tip" class="hidden mb-4 p-3 bg-amber-50 border border-amber-200 rounded-xl flex gap-2 text-[11px] text-amber-800 animate-fade-in">
              <span class="text-base">💡</span>
              <p class="leading-relaxed">
                <strong>수동 변경 꿀팁:</strong> 결과를 생성한 후, <strong>이동할 첫 번째 학생</strong>을 누른 뒤 <strong>교환할 두 번째 학생</strong>을 연속으로 클릭하면 서로 자리가 바뀝니다!
              </p>
            </div>

            <!-- 실제 렌더링될 결과 팀 카드 영역 -->
            <div id="team-grid-target" class="grid grid-cols-1 sm:grid-cols-2 gap-4 hidden">
              <!-- JS 동적 생성 -->
            </div>

            <!-- 알림 창 (임시 메시지 보관) -->
            <div id="status-bar" class="hidden mt-4 p-3 bg-indigo-50 border border-indigo-100 text-indigo-800 text-xs rounded-xl flex items-center justify-between">
              <span id="status-text">배치 완료</span>
              <button onclick="document.getElementById('status-bar').classList.add('hidden')" class="text-indigo-400 hover:text-indigo-600"><i class="fa-solid fa-xmark"></i></button>
            </div>

          </div>
        </div>

      </div>

    </div>
  </div>

  <!-- 토스트 안내 메시지 (얼럿 대체) -->
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white py-3 px-6 rounded-xl shadow-2xl flex items-center gap-2 opacity-0 pointer-events-none transition-all duration-300 transform translate-y-2">
    <span id="toast-icon" class="text-emerald-400"><i class="fa-solid fa-circle-check"></i></span>
    <span id="toast-msg" class="text-sm font-semibold"></span>
  </div>

  <script>
    // 전역 상태 객체
    const state = {
      inputType: 'names', // 'names' | 'nums'
      teamCriteria: 'count', // 'count' | 'size'
      genderOption: 'none', // 'none' | 'mix' | 'same'
      students: [], // [{ id: '김철수', name: '김철수', gender: 'none' | 'male' | 'female' }]
      splitPairs: [], // [{ a: '이름A', b: '이름B' }]
      selectedForSwap: null // { teamIdx: number, studentIdx: number } 수동 변경을 위한 첫 번째 선택 보관용
    };

    // 1. 입력 방식 토글
    function toggleInputType(type) {
      state.inputType = type;
      const tabNames = document.getElementById('tab-names-label');
      const tabNums = document.getElementById('tab-nums-label');
      const boxNames = document.getElementById('input-names-box');
      const boxNums = document.getElementById('input-nums-box');

      if (type === 'names') {
        tabNames.className = "flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-indigo-600 bg-indigo-50/50 text-indigo-700";
        tabNums.className = "flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-slate-200 hover:border-slate-300 text-slate-600";
        boxNames.classList.remove('hidden');
        boxNums.classList.add('hidden');
      } else {
        tabNums.className = "flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-indigo-600 bg-indigo-50/50 text-indigo-700";
        tabNames.className = "flex-1 flex items-center justify-center gap-2 p-3 rounded-xl border-2 cursor-pointer transition-all duration-200 border-slate-200 hover:border-slate-300 text-slate-600";
        boxNums.classList.remove('hidden');
        boxNames.classList.add('hidden');
      }
      syncStudentList();
    }

    // 2. 학생 이름/번호 입력 시 실시간 감지하여 학생 목록 동기화
    function syncStudentList() {
      let rawInput = [];
      
      if (state.inputType === 'names') {
        const text = document.getElementById('rawNames').value;
        rawInput = text.split(/[\s,\n]+/).map(s => s.trim()).filter(s => s.length > 0);
      } else {
        const start = parseInt(document.getElementById('numStart').value) || 1;
        const end = parseInt(document.getElementById('numEnd').value) || 25;
        if (start <= end) {
          for (let i = start; i <= end; i++) {
            rawInput.push(`${i}번`);
          }
        }
      }

      // 기존 등록되어 있던 성별 정보 보존하기 위해 매핑
      const oldGenders = {};
      state.students.forEach(st => {
        oldGenders[st.id] = st.gender;
      });

      // 새로운 리스트 조립
      state.students = rawInput.map(id => {
        // 이미 가지고 있던 성별이 있다면 가져오고 없으면 'none'
        const existingGender = oldGenders[id] || 'none';
        return {
          id: id,
          name: id,
          gender: existingGender
        };
      });

      renderStudentChips();
    }

    // 학생 개별 성별 토글 렌더링
    function renderStudentChips() {
      const container = document.getElementById('gender-click-container');
      const countBadge = document.getElementById('student-count-badge');
      container.innerHTML = '';

      if (state.students.length === 0) {
        container.innerHTML = `<p class="text-xs text-slate-400 italic py-2 mx-auto">학생 정보가 입력되면 이곳에 이름이 표시됩니다.</p>`;
        countBadge.innerText = `등록: 0명`;
        return;
      }

      countBadge.innerText = `등록: ${state.students.length}명`;

      state.students.forEach((st, index) => {
        const chip = document.createElement('button');
        chip.type = "button";
        chip.onclick = () => toggleIndividualGender(index);

        // 성별 스타일 지정
        let bgStyle = 'bg-slate-100 hover:bg-slate-200 text-slate-700 border-slate-200';
        let icon = '<i class="fa-regular fa-circle text-slate-400"></i>';
        
        if (st.gender === 'male') {
          bgStyle = 'bg-sky-50 hover:bg-sky-100 text-sky-800 border-sky-200';
          icon = '<i class="fa-solid fa-mars text-sky-500"></i>';
        } else if (st.gender === 'female') {
          bgStyle = 'bg-rose-50 hover:bg-rose-100 text-rose-800 border-rose-200';
          icon = '<i class="fa-solid fa-venus text-rose-500"></i>';
        }

        chip.className = `flex items-center gap-1.5 px-3 py-1.5 rounded-lg border text-xs font-semibold transition-all duration-150 active:scale-95 ${bgStyle}`;
        chip.innerHTML = `${st.name} ${icon}`;
        container.appendChild(chip);
      });
    }

    // 개별 클릭 시 성별 순환 토글 (none -> male -> female -> none)
    function toggleIndividualGender(index) {
      const current = state.students[index].gender;
      let next = 'none';
      if (current === 'none') next = 'male';
      else if (current === 'male') next = 'female';
      else next = 'none';

      state.students[index].gender = next;
      renderStudentChips();
    }

    // 번호 일괄 성별 부여 도우미
    function setNumsGenderBulk(type) {
      if (state.inputType !== 'nums') {
        showToast('info', '번호 입력 모드에서 사용할 수 있는 도우미 버튼입니다.');
        return;
      }

      state.students.forEach(st => {
        // 숫자 부분 파싱
        const numPart = parseInt(st.id.replace(/[^0-9]/g, ''));
        if (!isNaN(numPart)) {
          if (type === 'even') {
            st.gender = (numPart % 2 === 0) ? 'female' : 'male';
          } else if (type === 'odd') {
            st.gender = (numPart % 2 !== 0) ? 'female' : 'male';
          }
        }
      });
      renderStudentChips();
      showToast('success', '성별 일괄 설정이 완료되었습니다!');
    }

    // 3. 팀 구성 옵션 설정 조작
    function changeTeamCriteria(criteria) {
      state.teamCriteria = criteria;
      const btnCount = document.getElementById('btn-criteria-count');
      const btnSize = document.getElementById('btn-criteria-size');
      const label = document.getElementById('criteria-label');
      const desc = document.getElementById('criteria-desc');
      const valInput = document.getElementById('teamValue');

      if (criteria === 'count') {
        btnCount.className = "py-2.5 px-4 rounded-xl border-2 border-indigo-600 text-indigo-700 bg-indigo-50/50 text-sm font-semibold flex items-center justify-center gap-2";
        btnSize.className = "py-2.5 px-4 rounded-xl border-2 border-slate-200 text-slate-600 text-sm font-medium flex items-center justify-center gap-2";
        label.innerText = "만들고 싶은 총 팀의 개수";
        desc.innerText = "입력된 학생 수에 맞춰 균등하게 팀이 배정됩니다.";
        valInput.value = "4";
      } else {
        btnSize.className = "py-2.5 px-4 rounded-xl border-2 border-indigo-600 text-indigo-700 bg-indigo-50/50 text-sm font-semibold flex items-center justify-center gap-2";
        btnCount.className = "py-2.5 px-4 rounded-xl border-2 border-slate-200 text-slate-600 text-sm font-medium flex items-center justify-center gap-2";
        label.innerText = "팀 하나당 배정될 인원수";
        desc.innerText = "설정 인원수로 고르게 조를 나누고, 남는 인원도 적절히 조율됩니다.";
        valInput.value = "4";
      }
    }

    function adjustTeamValue(diff) {
      const input = document.getElementById('teamValue');
      let val = parseInt(input.value) || 2;
      val += diff;
      if (val < 1) val = 1;
      input.value = val;
    }

    // 4. 성별 배치 정책 변경
    function toggleGenderOption(opt) {
      state.genderOption = opt;
      const options = ['none', 'mix', 'same'];
      options.forEach(o => {
        const label = document.getElementById(`gender-${o}-label`);
        if (o === opt) {
          label.className = "flex flex-col items-center justify-center p-3 rounded-xl border-2 cursor-pointer text-center bg-indigo-50/40 border-indigo-500 text-indigo-800";
        } else {
          label.className = "flex flex-col items-center justify-center p-3 rounded-xl border border-slate-200 cursor-pointer text-center text-slate-600 hover:bg-slate-50";
        }
      });
    }

    // 5. 토스트 알림 메시지
    function showToast(type, msg) {
      const toast = document.getElementById('toast');
      const icon = document.getElementById('toast-icon');
      const text = document.getElementById('toast-msg');
      
      if (type === 'error') {
        icon.innerHTML = `<i class="fa-solid fa-triangle-exclamation text-rose-500"></i>`;
      } else if (type === 'info') {
        icon.innerHTML = `<i class="fa-solid fa-circle-info text-blue-500"></i>`;
      } else {
        icon.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-500"></i>`;
      }
      
      text.innerText = msg;
      toast.classList.remove('opacity-0', 'translate-y-2', 'pointer-events-none');
      toast.classList.add('opacity-100', 'translate-y-0');
      
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2', 'pointer-events-none');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 3000);
    }

    // 6. 분리 대상 관리
    function addSplitPair() {
      const rawA = document.getElementById('splitStudentA').value.trim();
      const rawB = document.getElementById('splitStudentB').value.trim();

      if (!rawA || !rawB) {
        showToast('error', '분리할 두 학생의 이름을 모두 채워주세요.');
        return;
      }
      if (rawA === rawB) {
        showToast('error', '동일 인물을 분리 지정할 수는 없습니다.');
        return;
      }

      // 중복 체크
      const duplicate = state.splitPairs.some(p => 
        (p.a === rawA && p.b === rawB) || (p.a === rawB && p.b === rawA)
      );

      if (duplicate) {
        showToast('error', '이미 등록된 분리 대상 페어입니다.');
        return;
      }

      state.splitPairs.push({ a: rawA, b: rawB });
      document.getElementById('splitStudentA').value = '';
      document.getElementById('splitStudentB').value = '';
      renderSplitList();
    }

    function renderSplitList() {
      const container = document.getElementById('splitList');
      const noMsg = document.getElementById('no-split-msg');
      container.innerHTML = '';

      if (state.splitPairs.length === 0) {
        container.appendChild(noMsg);
        return;
      }

      state.splitPairs.forEach((pair, idx) => {
        const item = document.createElement('div');
        item.className = "flex items-center gap-1.5 bg-rose-50 text-rose-700 border border-rose-100 px-3 py-1.5 rounded-lg text-xs font-semibold shadow-sm animate-fade-in";
        item.innerHTML = `
          <span>${pair.a} <i class="fa-solid fa-scissors mx-1 text-rose-300"></i> ${pair.b}</span>
          <button onclick="removeSplitPair(${idx})" class="text-rose-400 hover:text-rose-600 ml-1">
            <i class="fa-solid fa-circle-xmark"></i>
          </button>
        `;
        container.appendChild(item);
      });
    }

    function removeSplitPair(index) {
      state.splitPairs.splice(index, 1);
      renderSplitList();
    }

    // 배열 셔플 유틸리티
    function shuffleArray(arr) {
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }


    /* =======================================
       팀 빌딩 핵심 알고리즘 및 조건 연산
       ======================================= */
    function generateTeams() {
      if (state.students.length === 0) {
        showToast('error', '학생 명단이 비어 있습니다. 이름이나 번호를 먼저 입력하세요.');
        return;
      }

      // 수동 자리바꾸기 버퍼 초기화
      state.selectedForSwap = null;

      // 1. 목표 팀 개수 계산
      const configVal = parseInt(document.getElementById('teamValue').value) || 1;
      let targetTeamCount = 1;
      if (state.teamCriteria === 'count') {
        targetTeamCount = configVal;
      } else {
        targetTeamCount = Math.max(1, Math.round(state.students.length / configVal));
      }

      if (targetTeamCount > state.students.length) {
        showToast('error', `팀 개수(${targetTeamCount})가 총 학생 수(${state.students.length}명)보다 클 수 없습니다.`);
        return;
      }

      // 2. 결석 학생 정보 수집
      const absentRaw = document.getElementById('absentInput').value;
      const absentTokens = absentRaw.split(/[\s,\n]+/).map(s => s.trim()).filter(s => s.length > 0);
      
      const absentStudents = [];
      const regularStudents = [];

      state.students.forEach(st => {
        const isAbsent = absentTokens.some(tok => 
          st.id === tok || st.name === tok || st.id.replace('번', '') === tok
        );
        if (isAbsent) {
          absentStudents.push(st);
        } else {
          regularStudents.push(st);
        }
      });

      // 제약조건 검증 내부 헬퍼
      function checkConstraints(teams) {
        // 제약 1: 한 조에 결석 우려자가 여러명 겹치지 않는지 체크
        for (let team of teams) {
          let absentCount = team.filter(st => absentStudents.some(a => a.id === st.id)).length;
          if (absentCount > 1) return false;
        }

        // 제약 2: 필수 분리 쌍 상충 조건 체크
        for (let pair of state.splitPairs) {
          for (let team of teams) {
            const hasA = team.some(st => st.id === pair.a || st.name === pair.a);
            const hasB = team.some(st => st.id === pair.b || st.name === pair.b);
            if (hasA && hasB) return false;
          }
        }
        return true;
      }

      let finalTeams = null;
      let attempts = 0;
      const maxAttempts = 2000;

      while (attempts < maxAttempts) {
        attempts++;
        let tempTeams = Array.from({ length: targetTeamCount }, () => []);

        // 결석 학생 셔플 후 각 팀에 1명씩 우선 분산 배치
        const shuffAbsent = shuffleArray([...absentStudents]);
        shuffAbsent.forEach((st, idx) => {
          tempTeams[idx % targetTeamCount].push(st);
        });

        // 남은 학생 성별 분할
        let poolMale = [];
        let poolFemale = [];
        let poolNone = [];

        regularStudents.forEach(st => {
          if (st.gender === 'male') poolMale.push(st);
          else if (st.gender === 'female') poolFemale.push(st);
          else poolNone.push(st);
        });

        poolMale = shuffleArray(poolMale);
        poolFemale = shuffleArray(poolFemale);
        poolNone = shuffleArray(poolNone);

        if (state.genderOption === 'mix') {
          // [혼성 고루 분배]: 남/여 균등 배정
          poolMale.forEach(st => {
            let targetIdx = getSparseTeamIndex(tempTeams);
            tempTeams[targetIdx].push(st);
          });
          poolFemale.forEach(st => {
            let targetIdx = getSparseTeamIndex(tempTeams);
            tempTeams[targetIdx].push(st);
          });
          poolNone.forEach(st => {
            let targetIdx = getSparseTeamIndex(tempTeams);
            tempTeams[targetIdx].push(st);
          });

        } else if (state.genderOption === 'same') {
          // [동성 위주 배치]: 성별이 서로 같은 사람끼리 뭉칠 수 있도록 유도
          const combinedPool = [...poolMale, ...poolFemale, ...poolNone];
          combinedPool.forEach(st => {
            let targetIdx = getSparseTeamIndex(tempTeams);
            tempTeams[targetIdx].push(st);
          });
        } else {
          // [제한 없음] 무작위 단순 셔플 분배
          const fullPool = shuffleArray([...poolMale, ...poolFemale, ...poolNone]);
          fullPool.forEach(st => {
            let targetIdx = getSparseTeamIndex(tempTeams);
            tempTeams[targetIdx].push(st);
          });
        }

        // 제약 준수 여부 판별
        if (checkConstraints(tempTeams)) {
          finalTeams = tempTeams;
          break;
        }
      }

      if (!finalTeams) {
        showToast('error', '기피 및 결석 분리 제약 조건이 서로 너무 타이트하여 배치가 불가능합니다. 옵션을 약간 단순화해 주세요.');
        return;
      }

      window.lastGeneratedTeams = finalTeams;
      window.lastAbsentList = absentStudents;

      renderResult();
      showToast('success', `성공적으로 ${targetTeamCount}개의 팀을 완성하였습니다!`);
    }

    // 최소 인원을 가진 모둠 인덱스 추출기
    function getSparseTeamIndex(teams) {
      let minSize = Infinity;
      let minIndices = [];
      teams.forEach((team, idx) => {
        if (team.length < minSize) {
          minSize = team.length;
          minIndices = [idx];
        } else if (team.length === minSize) {
          minIndices.push(idx);
        }
      });
      return minIndices[Math.floor(Math.random() * minIndices.length)];
    }

    // 수동 맞교환 처리 함수
    function handleStudentClick(teamIdx, studentIdx) {
      if (state.selectedForSwap === null) {
        // 첫 번째 학생 선택
        state.selectedForSwap = { teamIdx, studentIdx };
        showToast('info', `${window.lastGeneratedTeams[teamIdx][studentIdx].name} 학생을 선택했습니다. 자리를 바꿀 상대 학생을 눌러주세요.`);
        renderResult();
      } else {
        const first = state.selectedForSwap;
        
        // 같은 학생을 다시 누른 경우 -> 선택 취소
        if (first.teamIdx === teamIdx && first.studentIdx === studentIdx) {
          state.selectedForSwap = null;
          showToast('info', '선택이 취소되었습니다.');
          renderResult();
          return;
        }

        // 다른 학생을 누른 경우 -> 맞바꾸기(Swap)
        const studentA = window.lastGeneratedTeams[first.teamIdx][first.studentIdx];
        const studentB = window.lastGeneratedTeams[teamIdx][studentIdx];

        // 대입 변경
        window.lastGeneratedTeams[first.teamIdx][first.studentIdx] = studentB;
        window.lastGeneratedTeams[teamIdx][studentIdx] = studentA;

        showToast('success', `${studentA.name} ↔️ ${studentB.name} 자리가 교환되었습니다!`);
        state.selectedForSwap = null;
        renderResult();
      }
    }

    // 결과물 카드 그리기
    function renderResult() {
      const teams = window.lastGeneratedTeams;
      const absentList = window.lastAbsentList || [];

      if (!teams) return;

      const emptyState = document.getElementById('empty-state');
      const targetGrid = document.getElementById('team-grid-target');
      const statusBar = document.getElementById('status-bar');
      const statusText = document.getElementById('status-text');
      const manualTip = document.getElementById('manual-adjust-tip');

      targetGrid.innerHTML = '';
      emptyState.classList.add('hidden');
      targetGrid.classList.remove('hidden');
      manualTip.classList.remove('hidden');

      teams.forEach((team, teamIdx) => {
        const card = document.createElement('div');
        card.className = "bg-slate-50 border border-slate-200/85 rounded-xl p-4 space-y-3 shadow-sm hover:border-indigo-300 transition-all duration-200";
        
        const header = document.createElement('div');
        header.className = "flex items-center justify-between border-b border-slate-200 pb-2 mb-2";
        header.innerHTML = `
          <span class="font-extrabold text-sm text-indigo-700 flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-full bg-indigo-500"></span> ${teamIdx + 1}모둠 <span class="font-normal text-slate-500 text-xs">(${team.length}명)</span>
          </span>
        `;
        card.appendChild(header);

        const memberList = document.createElement('div');
        memberList.className = "space-y-1.5";

        team.forEach((st, studentIdx) => {
          const isAbsent = absentList.some(a => a.id === st.id);
          
          let genderBadge = '';
          if (st.gender === 'male') {
            genderBadge = `<span class="text-[9px] bg-sky-50 text-sky-600 px-1.5 py-0.5 rounded border border-sky-200 font-medium"><i class="fa-solid fa-mars"></i> 남</span>`;
          } else if (st.gender === 'female') {
            genderBadge = `<span class="text-[9px] bg-rose-50 text-rose-600 px-1.5 py-0.5 rounded border border-rose-200 font-medium"><i class="fa-solid fa-venus"></i> 여</span>`;
          }

          let absentBadge = '';
          if (isAbsent) {
            absentBadge = `<span class="text-[8px] bg-amber-500 text-white px-1.5 py-0.5 rounded font-bold"><i class="fa-solid fa-user-slash"></i> 결석대비</span>`;
          }

          // 맞교환 활성화 선택상태 테두리 스타일 정의
          const isSelected = state.selectedForSwap && state.selectedForSwap.teamIdx === teamIdx && state.selectedForSwap.studentIdx === studentIdx;
          const borderStyle = isSelected 
            ? 'border-amber-400 ring-4 ring-amber-100 bg-amber-50' 
            : `border-slate-100 hover:border-indigo-300 hover:shadow-xs hover:bg-slate-50/50 ${isAbsent ? 'border-amber-200 bg-amber-50/20' : 'bg-white'}`;

          const memRow = document.createElement('div');
          memRow.className = `flex items-center justify-between p-2 rounded-lg border shadow-2xs transition-all duration-150 cursor-pointer ${borderStyle}`;
          memRow.onclick = () => handleStudentClick(teamIdx, studentIdx);
          
          memRow.innerHTML = `
            <span class="font-bold text-xs text-slate-800 flex items-center gap-1.5">
              ${isSelected ? '<span class="w-1.5 h-1.5 bg-amber-500 rounded-full animate-ping"></span>' : ''}
              ${st.name}
            </span>
            <div class="flex items-center gap-1">
              ${absentBadge}
              ${genderBadge}
            </div>
          `;
          memberList.appendChild(memRow);
        });

        card.appendChild(memberList);
        targetGrid.appendChild(card);
      });

      statusBar.classList.remove('hidden');
      statusText.innerHTML = `배치 성공! 총 <strong class="text-indigo-600">${teams.length}개</strong>의 모둠이 안전하게 배정 완료되었습니다. (학생 클릭 시 수동 조율 가능)`;
    }

    // 결과 텍스트 내보내기 및 복사
    function copyToClipboard() {
      if (!window.lastGeneratedTeams) {
        showToast('error', '복사할 생성 결과가 없습니다. 먼저 팀을 생성하세요.');
        return;
      }

      let textResult = `[학급 랜덤 팀 구성 결과]\n\n`;
      window.lastGeneratedTeams.forEach((team, idx) => {
        const names = team.map(st => st.name).join(', ');
        textResult += `📌 ${idx + 1}모둠 (${team.length}명): ${names}\n`;
      });

      const tempTextArea = document.createElement('textarea');
      tempTextArea.value = textResult;
      document.body.appendChild(tempTextArea);
      tempTextArea.select();
      try {
        document.execCommand('copy');
        showToast('success', '클립보드에 결과 텍스트가 복사되었습니다!');
      } catch (err) {
        showToast('error', '텍스트 복사에 실패했습니다.');
      }
      document.body.removeChild(tempTextArea);
    }

    // 캡처 다운로드 기능
    function captureResult() {
      if (!window.lastGeneratedTeams) {
        showToast('error', '이미지로 저장할 결과가 없습니다.');
        return;
      }

      const captureTarget = document.getElementById('result-container');
      showToast('info', '이미지 파일 렌더링 중입니다. 잠시만 기다려 주세요...');
      
      html2canvas(captureTarget, {
        backgroundColor: '#ffffff',
        scale: 2
      }).then(canvas => {
        const link = document.createElement('a');
        link.download = `학급_랜덤팀_배치결과_${new Date().toLocaleDateString()}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
        showToast('success', '결과 이미지가 성공적으로 저장되었습니다!');
      }).catch(err => {
        showToast('error', '이미지 저장 도중 실패했습니다.');
      });
    }

    // 초기 실행
    window.onload = function() {
      syncStudentList();
    }
  </script>
</body>
</html>
