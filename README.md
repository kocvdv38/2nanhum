<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <meta name="theme-color" content="#f7f9fa">
    <title>법원 등기사무직렬 기출 뽀개기</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Gowun+Batang:wght@400;700&family=Gowun+Dodum:wght@400;700&family=Nanum+Gothic:wght@400;700;800&family=Nanum+Myeongjo:wght@400;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700&family=Noto+Serif+KR:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* 옛한글(첫가끝)·중세국어 자모: PUA 대신 유니코드 자모 + 다중 글꼴 대비 */
        html { -webkit-text-size-adjust: 100%; }
        *, *::before, *::after { box-sizing: border-box; }
        body {
            font-family:
                'Gowun Batang', 'Gowun Dodum',
                'Noto Serif KR', 'Noto Sans KR',
                'Nanum Myeongjo', 'Nanum Gothic',
                'HCR Batang', 'HC Batang', 'New Gulim',
                'Apple SD Gothic Neo', 'Malgun Gothic',
                Batang, 'AppleMyungjo',
                serif;
            background-color: #f7f9fa;
            color: #333;
            margin: 0;
            padding: 12px;
            padding-bottom: max(100px, env(safe-area-inset-bottom, 0px) + 72px);
            padding-left: max(12px, env(safe-area-inset-left, 0px));
            padding-right: max(12px, env(safe-area-inset-right, 0px));
            line-height: 1.65;
            overflow-x: hidden;
        }
        h1 {
            font-size: clamp(1.05rem, 4.2vw, 1.35rem);
            text-align: center;
            color: #2c3e50;
            margin: 0 0 14px;
        }
        .quiz-shell { max-width: 900px; margin: 0 auto; }
        .toolbar {
            display: flex;
            flex-wrap: wrap;
            gap: 14px;
            align-items: stretch;
            justify-content: center;
            background: #fff;
            padding: 14px 16px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.06);
            margin-bottom: 14px;
        }
        .toolbar > div { flex: 1 1 110px; min-width: 0; }
        .toolbar label {
            font-weight: 600;
            font-size: 0.85rem;
            color: #495057;
            display: block;
            margin-bottom: 6px;
        }
        .toolbar select {
            width: 100%;
            max-width: 100%;
            padding: 12px 14px;
            border-radius: 10px;
            border: 1px solid #dee2e6;
            font-size: 1rem;
            font-family: inherit;
            background: #fff;
            min-height: 48px;
        }
        .progress {
            text-align: center;
            font-weight: 700;
            font-size: 0.95rem;
            color: #495057;
            margin-bottom: 12px;
            padding: 8px;
        }
        .question-card {
            background: #ffffff;
            border-radius: 12px;
            padding: 18px 16px;
            margin-bottom: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.06);
            border: 1px solid #eef0f2;
        }
        .question-title {
            font-weight: 600;
            font-size: clamp(0.95rem, 3.8vw, 1.08rem);
            margin-bottom: 14px;
            word-break: keep-all;
            overflow-wrap: anywhere;
        }
        .question-images {
            margin: 0 0 14px;
        }
        .question-figure {
            margin: 0 0 12px;
            text-align: center;
            background: #fff;
            border: 1px solid #e9ecef;
            border-radius: 8px;
            padding: 10px;
            overflow: hidden;
        }
        .question-figure:last-child { margin-bottom: 0; }
        .question-figure img {
            max-width: 100%;
            height: auto;
            vertical-align: middle;
            display: block;
            margin: 0 auto;
            -webkit-touch-callout: default;
        }
        .question-box {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            padding: 14px;
            border-radius: 8px;
            margin-bottom: 14px;
            font-size: clamp(0.88rem, 3.5vw, 0.98rem);
            word-break: keep-all;
            overflow-wrap: anywhere;
        }
        .question-box u,
        .question-title u,
        .opt-text u {
            text-decoration: underline;
            text-decoration-thickness: 1.5px;
            text-underline-offset: 3px;
        }
        /* 시험지형 선지 표 (보기 내 quiz-matrix + 아래 라디오와 연동) */
        .question-box table.quiz-matrix {
            width: 100%;
            max-width: 420px;
            margin: 12px auto;
            border-collapse: collapse;
            text-align: center;
            font-size: inherit;
        }
        .question-box .quiz-matrix .qm-cell,
        .question-box .quiz-matrix th.qm-cell,
        .question-box .quiz-matrix td.qm-cell {
            border: 1px solid #adb5bd;
            padding: 10px 12px;
            vertical-align: middle;
            font-weight: normal;
        }
        .question-box .quiz-matrix thead th {
            font-weight: 600;
            background: #e9ecef;
        }
        .question-box .quiz-matrix tbody th[scope="row"] {
            font-weight: 600;
            background: #f1f3f5;
        }
        .question-box .quiz-matrix tbody tr[data-opt] {
            cursor: pointer;
            transition: background 0.15s;
        }
        .question-box .quiz-matrix tbody tr[data-opt]:hover {
            background: #e7f1ff;
        }
        .question-box .quiz-matrix tbody tr.quiz-matrix-row-selected {
            background: #dbeafe;
            box-shadow: inset 0 0 0 2px #93c5fd;
        }
        .question-box .quiz-matrix tbody tr.quiz-matrix-row-correct {
            background: #d1fae5 !important;
            box-shadow: inset 0 0 0 2px #34d399;
        }
        .question-box .quiz-matrix tbody tr.quiz-matrix-row-wrong {
            background: #fee2e2 !important;
            box-shadow: inset 0 0 0 2px #f87171;
        }
        /* (A)/(B) 슬래시 선지(영어 등): 헤더 가운데, 본문 칸은 왼쪽 정렬 */
        .question-box .quiz-matrix--slash thead th.qm-cell { text-align: center; }
        .question-box .quiz-matrix--slash tbody td.qm-cell,
        .question-box .quiz-matrix--slash tbody th.qm-cell[scope="row"] { text-align: left; }
        /* 한국사 등: 그림 4개가 ①~④ 선지인 경우 (2×2, 기존 세로 풀폭 대비 약 절반 너비) */
        .question-box .quiz-image-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 10px;
            width: 100%;
            max-width: 100%;
            margin-top: 12px;
        }
        .question-box .quiz-image-choice {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
            margin: 0;
            padding: 8px;
            border: 2px solid #dee2e6;
            border-radius: 10px;
            background: #fff;
            cursor: pointer;
            font-family: inherit;
            font-size: inherit;
            text-align: center;
            touch-action: manipulation;
            transition: border-color 0.15s, box-shadow 0.15s, background 0.15s;
            width: 100%;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        .question-box .quiz-image-choice:hover:not(:disabled) {
            border-color: #93c5fd;
            background: #f8fafc;
        }
        .question-box .quiz-image-choice:disabled {
            cursor: default;
        }
        .question-box .quiz-image-choice-num {
            font-weight: 700;
            color: #495057;
            font-size: 0.95rem;
        }
        .question-box .quiz-image-choice-frame {
            display: block;
            width: 100%;
            line-height: 0;
        }
        .question-box .quiz-image-choice-frame img {
            display: block;
            width: 100%;
            max-width: 100%;
            height: auto;
            margin: 0 auto;
            vertical-align: middle;
        }
        .question-box .quiz-image-choice.quiz-image-choice-selected {
            border-color: #2563eb;
            background: #dbeafe;
            box-shadow: 0 0 0 1px #93c5fd;
        }
        .question-box .quiz-image-choice.quiz-image-choice-correct {
            border-color: #059669 !important;
            background: #d1fae5 !important;
            box-shadow: 0 0 0 2px #34d399;
        }
        .question-box .quiz-image-choice.quiz-image-choice-wrong {
            border-color: #dc2626 !important;
            background: #fee2e2 !important;
            box-shadow: 0 0 0 2px #f87171;
        }
        .options { list-style: none; padding: 0; margin: 0; }
        .options li { margin-bottom: 10px; }
        .opt-label {
            display: flex;
            align-items: flex-start;
            gap: 12px;
            background: #f1f3f5;
            padding: 14px;
            border-radius: 10px;
            cursor: pointer;
            transition: background 0.15s, border-color 0.15s;
            font-size: clamp(0.88rem, 3.5vw, 0.98rem);
            border: 2px solid transparent;
            min-height: 48px;
            word-break: keep-all;
            overflow-wrap: anywhere;
        }
        .opt-label:active { filter: brightness(0.97); }
        .opt-text { flex: 1; min-width: 0; }
        .options input[type="radio"] {
            margin-top: 4px;
            flex-shrink: 0;
            width: 1.15rem;
            height: 1.15rem;
            accent-color: #2563eb;
        }
        .selected-label {
            background-color: #dbeafe !important;
            border-color: #93c5fd !important;
        }
        .opt-correct {
            background-color: #d1fae5 !important;
            border-color: #34d399 !important;
        }
        .opt-wrong {
            background-color: #fee2e2 !important;
            border-color: #f87171 !important;
        }
        .result-text {
            margin-top: 16px;
            font-weight: 700;
            font-size: 0.98rem;
            padding: 12px 14px;
            border-radius: 8px;
            display: none;
        }
        .result-text.show { display: block; }
        .correct-ans { color: #047857; background: #ecfdf5; }
        .wrong-ans { color: #b91c1c; background: #fef2f2; }
        .nav-actions {
            display: none;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: stretch;
            position: fixed;
            left: 0;
            right: 0;
            bottom: 0;
            padding: 12px;
            padding-bottom: max(12px, env(safe-area-inset-bottom, 12px));
            padding-left: max(12px, env(safe-area-inset-left, 12px));
            padding-right: max(12px, env(safe-area-inset-right, 12px));
            background: rgba(255,255,255,0.96);
            backdrop-filter: blur(8px);
            border-top: 1px solid #e5e7eb;
            box-shadow: 0 -4px 20px rgba(0,0,0,0.06);
            z-index: 50;
        }
        .nav-actions.visible { display: flex; }
        .btn {
            flex: 1 1 90px;
            min-height: 48px;
            padding: 12px 14px;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 600;
            border: none;
            cursor: pointer;
            font-family: inherit;
            touch-action: manipulation;
        }
        .btn:disabled { opacity: 0.45; cursor: not-allowed; }
        .btn-secondary { background: #e9ecef; color: #343a40; }
        .btn-secondary:not(:disabled):active { background: #dee2e6; }
        .btn-primary { background: #3b82f6; color: #fff; }
        .btn-primary:not(:disabled):active { background: #2563eb; }
        @media (min-width: 640px) {
            .nav-actions {
                position: static;
                margin-top: 8px;
                padding: 0;
                background: transparent;
                backdrop-filter: none;
                border-top: none;
                box-shadow: none;
            }
            body { padding-bottom: 24px; }
        }
        .empty-hint {
            text-align: center;
            color: #6c757d;
            padding: 36px 16px;
            max-width: 900px;
            margin: 0 auto;
            font-size: 0.98rem;
        }
    </style>
</head>
<body>

    <h1>짬짬이 기출 뽀개기</h1>

    <div class="quiz-shell">
        <div class="toolbar">
            <div>
                <label for="yearSelect">시험 연도</label>
                <select id="yearSelect" aria-label="시험 연도 선택"></select>
            </div>
            <div>
                <label for="subjectSelect">과목</label>
                <select id="subjectSelect" aria-label="과목 선택"></select>
            </div>
            <div>
                <label for="qNumSelect">문제 번호</label>
                <select id="qNumSelect" aria-label="문제 번호 선택" disabled></select>
            </div>
        </div>

        <div class="progress" id="progressEl" aria-live="polite"></div>
        <div id="quiz-container"></div>

        <div class="nav-actions" id="navActions" role="toolbar" aria-label="문제 이동">
            <button type="button" class="btn btn-secondary" id="navPrev" onclick="goPrevQuestion()">이전</button>
            <button type="button" class="btn btn-primary" id="navReveal" onclick="revealCurrentAnswer()">정답 확인</button>
            <button type="button" class="btn btn-secondary" id="navNext" onclick="goNextQuestion()">다음</button>
        </div>
    </div>

    <!-- 외부 JS 파일이 없어도 동작하도록 바탕화면 데이터는 아래 inline으로 포함합니다. -->

    <script>
        /** 2022.6.25. 법원 9급 공채 등기사무직렬 ①책형 확정정답(헌·국·한·영) */
        const ANSWERS_2022_DEUNGGI_1 = {
            헌법: [1,2,1,1,3,2,4,1,3,2,2,4,3,1,3,4,1,3,2,3,4,2,4,2,2],
            국어: [4,4,3,2,3,1,3,3,4,3,1,4,4,2,3,4,2,2,2,2,1,1,3,2,2],
            한국사: [2,4,4,1,2,1,1,3,3,1,1,1,2,2,2,4,2,4,1,2,3,3,3,2,1],
            영어: [1,1,1,3,4,4,1,3,3,4,1,3,1,2,4,2,1,1,1,2,3,3,3,2,3]
        };

        /** 2022.6.25. 등기사무 ①책형 2교시 확정정답(민·민소·상·부등) */
        const ANSWERS_2022_DEUNGGI_2 = {
            민법: [4,1,3,4,2,3,2,4,3,2,2,4,3,4,2,3,4,2,2,4,2,2,4,2,2],
            민사소송법: [1,1,4,2,2,2,4,1,2,3,4,2,1,1,3,3,2,4,1,4,1,1,4,4,4],
            상법: [4,4,4,4,3,2,2,3,2,2,3,2,4,4,3,4,1,3,2,4,4,4,2,4,2],
            부동산등기법: [1,4,4,4,1,3,3,4,2,3,3,2,3,2,4,3,3,4,3,3,4,3,4,3,3]
        };

        /** 2023년도 법원 9급 공채 등기사무직렬 ①책형 확정정답(헌·국·한·영) */
        const ANSWERS_2023_DEUNGGI_1 = {
            헌법: [3,1,2,4,1,1,2,4,2,3,4,3,1,1,3,4,4,2,1,4,1,4,3,2,4],
            국어: [3,1,3,2,4,2,3,1,3,2,4,4,4,4,3,4,2,1,4,2,4,3,3,3,2],
            한국사: [2,2,4,3,3,2,3,3,2,2,4,2,4,3,4,4,1,2,4,3,3,1,4,3,2],
            영어: [3,2,2,1,2,3,3,2,4,2,4,2,3,4,2,3,1,2,3,3,3,3,1,4,3]
        };

        /** 2023년도 등기사무 ①책형 2교시 확정정답(민·민소·상·부등) */
        const ANSWERS_2023_DEUNGGI_2 = {
            민법: [2,4,2,1,1,1,3,2,2,3,1,4,4,4,1,1,3,4,1,1,1,2,4,2,3],
            민사소송법: [4,1,4,4,4,4,3,3,2,4,2,2,1,4,4,3,4,2,3,2,1,1,3,2,4],
            상법: [2,3,4,2,4,1,4,3,4,2,4,2,2,4,4,2,2,3,3,2,1,3,3,4,2],
            부동산등기법: [4,4,4,4,3,3,2,1,3,3,4,1,1,1,4,4,1,3,3,2,1,4,4,3,3]
        };

        const SUBJECT_ORDER_BY_YEAR = {
            "2022": ["헌법", "국어", "한국사", "영어"],
            "2022_2": ["민법", "민사소송법", "상법", "부동산등기법"],
            "2023": ["헌법", "국어", "한국사", "영어"],
            "2023_2": ["민법", "민사소송법", "상법", "부동산등기법"]
        };

        const quizBank = {
            "2022": {
                meta: { label: "2022년도 1교시 (등기사무 ①책형)", booklet: "①책형" },
                헌법: [
                    { num: 1, title: "【문 1】 양심의 자유에 관한 다음 설명 중 옳지 않은 것은 모두 몇 개인가?(다툼이 있는 경우 헌법재판소 결정 및 대법원 판례에 의함. 이하[문1~문25]까지 같음)", box: "ㄱ. 양심적 병역거부자에 대한 대체복무제를 규정하지 아니한 병역종류조항은 과잉금지원칙에 위배하여 양심적 병역거부자의 양심의 자유를 침해한다.<br><br>ㄴ. 양심의 자유는 옳고 그른 것에 대한 판단을 추구하는 가치적·도덕적 마음가짐으로 인간의 윤리적 내심영역인바, 세무사가 행하는 성실신고확인은 확인대상사업자의 소득금액에 대하여 심판대상조항 및 관련 법령에 따라 확인하는 것으로 단순한 사실관계의 확인에 불과한 것이어서 헌법 제19조에 의하여 보장되는 양심의 영역에 포함되지 않는다.<br><br>ㄷ. 내심적 자유, 즉 양심형성의 자유와 양심적 결정의 자유는 내심에 머무르는 한 절대적 자유라고 할 수 있지만, 양심실현의 자유는 타인의 기본권이나 다른 헌법적 질서와 저촉되는 경우 헌법 제37조 제2항에 따라 국가안전보장 질서유지 또는 공공복리를 위하여 법률에 의하여 제한될 수 있는 상대적 자유라고 할 수 있다.<br><br>ㄹ. 누구라도 자신이 비행을 저질렀다고 믿지 않는 자에게 본심에 반하여 사죄 내지 사과를 강요한다면 이는 윤리적·도의적 판단을 강요하는 것으로서 양심의 자유를 침해하는 행위에 해당하므로, 사업자단체의 독점규제 및 공정거래에 관한 법률 위반행위가 있을 때 공정거래위원회가 당해 사업자단체에 대하여 '법위반사실의 공표'를 명할 수 있도록 하는 법률조항은 양심의 자유를 침해한다.", opts: ["① 1개", "② 2개", "③ 3개", "④ 4개"] },
                    { num: 2, title: "【문 2】 공무담임권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 경찰공무원이 자격정지 이상의 형의 선고유예를 받은 경우 당연퇴직하도록 규정한 조항은 자격정지 이상의 선고유예 판결을 받은 모든 범죄를 포괄하여 규정하고 있을 뿐만 아니라 과실범의 경우마저 당연퇴직의 사유에서 제외하지 않고 있으므로 공무담임권을 침해한다.", "② 청구인이 당선된 당해선거에 관한 것인지를 묻지 않고, 선거에 관한 여론조사의 결과에 영향을 미치게 하기 위하여 둘 이상의 전화번호를 착신 전환 등의 조치를 하여 같은 사람이 두 차례 이상 응답하여 100만 원 이상의 벌금형을 선고받은 자로 하여금 지방의회의원의 직에서 퇴직되도록 한 조항은 청구인의 공무담임권을 침해한다.", "③ '승진시험의 응시제한'은 공직신분의 유지나 업무 수행에는 영향을 주지 않는 단순한 내부 승진인사에 관한 문제에 불과하여 공무담임권의 보호영역에 포함된다고 보기는 어려우므로, 시험요구일 현재를 기준으로 승진임용이 제한된 자에 대하여 승진시험응시를 제한하도록 한 공무원임용시험령이 공무담임권을 침해하였다고 볼 수 없다.", "④ 지역구국회의원선거에 입후보하기 위한 요건으로서 기탁금 및 그 반환에 관한 규정은 입후보에 영향을 주므로 공무담임권을 제한하는 것이고, 이러한 공무담임권에 대한 제한은 과잉금지원칙을 기준으로 하여 판단한다."] },
                    { num: 3, title: "【문 3】 기본권의 충돌 또는 경합에 관한 다음 설명 중 옳지 않은 것은 모두 몇 개인가?", box: "ㄱ. 흡연권과 혐연권의 관계처럼 상하의 위계질서가 있는 기본권끼리 충돌하는 경우 상위기본권우선의 원칙에 따라 하위기본권이 제한될 수 있으므로, 흡연권은 혐연권을 침해하지 않는 한에서 인정되어야 한다.<br><br>ㄴ. 노동조합이 당해 사업장에 종사하는 근로자의 3분의 2 이상을 대표하고 있을 때에는 근로자가 그 노동조합의 조합원이 될 것을 고용조건으로 하는 단체협약[이른바 유니언 샵(Union Shop)]과 관련하여 근로자의 단결하지 아니할 자유와 노동조합의 적극적 단결권(조직강제권)이 충돌하나, 근로자에게 보장되는 적극적 단결권이 단결하지 아니할 자유보다 특별한 의미를 가지고 있으므로 노동조합의 적극적 단결권은 근로자 개인의 단결하지 않을 자유보다 중시된다.<br><br>ㄷ. 채권자취소권에 관한 민법 규정으로 인하여 채권자의 재산권과 채무자 및 수익자의 일반적 행동의 자유, 그리고 채권자의 재산권과 수익자의 재산권이 동일한 장에서 충돌한다. 따라서 이러한 경우에는 상충하는 기본권 모두가 최대한으로 그 기능과 효력을 발휘할 수 있도록 이른바 규범조화적 해석방법에 따라 심사하여야 한다.<br><br>ㄹ. 기업의 경영에 관한 의사결정의 자유 등 영업의 자유와 근로자들이 누리는 일반적 행동자유권 등이 '근로조건' 설정을 둘러싸고 충돌하는 경우에는, 근로조건과 인간의 존엄성 보장 사이의 헌법적 관련성을 염두에 두고 구체적인 사안에서의 사정을 종합적으로 고려한 이익형량과 함께 기본권들 사이의 실제적인 조화를 꾀하는 해석 등을 통하여 이를 해결하여야 한다.", opts: ["① 0개", "② 1개", "③ 2개", "④ 3개"] },
                    { num: 4, title: "【문 4】 범죄피해자구조청구권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 범죄피해자구조청구권의 주체는 자연인과 법인이며, 외국인은 상호보증이 있는 경우에 한하여 주체가 될 수 있다.", "② 범죄피해자구조청구권의 대상이 되는 범죄피해의 범위에 관하여 해외에서 발생한 범죄피해는 포함하고 있지 아니한 조항이 평등원칙에 위배된다고 볼 수 없다.", "③ 범죄피해자구조대상이 되는 범죄피해의 범위에는 형법 제20조 또는 제21조 제1항에 따라 처벌되지 아니하는 행위, 과실에 의한 행위는 제외한다.", "④ 타인의 범죄행위로 피해를 당한 사람과 그 배우자, 직계친족뿐만 아니라 범죄피해 방지 및 범죄피해자 구조 활동으로 피해를 당한 사람도 범죄피해자로 본다."] },
                    { num: 5, title: "【문 5】 법원의 사무에 관한 다음 설명 중 가장 옳은 것은?(법원조직법의 규정에 의함)", box: "", opts: ["① 법원행정처장은 사법행정사무를 총괄하며, 사법행정사무에 관하여 관계 공무원을 지휘ㆍ감독한다.", "② 법관 외의 법원공무원은 법원행정처장이 임명한다.", "③ 대법원과 각급 법원에 사법보좌관을 둘 수 있고, 지방법원 및 그 지원에 집행관을 둔다.", "④ 집행관은 소속 지방법원장의 추천으로 관할 고등법원장이 임면한다."] },
                    { num: 6, title: "【문 6】 재판청구권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 군인이 상관의 지시나 명령에 대하여 재판청구권을 행사하는 경우에 그것이 위법․위헌인 지시와 명령을 시정하려는 데 목적이 있을 뿐, 군 내부의 상명하복관계를 파괴하고 명령불복종 수단으로서 재판청구권의 외형만을 빌리거나 그 밖에 다른 불순한 의도가 있지 않다면, 정당한 기본권의 행사이므로 군인의 복종의무를 위반하였다고 볼 수 없다.", "② 특허법이 규정하고 있는 30일의 제소기간은 90일의 제소기간을 규정하고 있는 행정소송법에 비하여 지나치게 짧아 특허무효심결에 대하여 소송으로 다투고자 하는 당사자의 재판청구권 행사를 불가능하게 하거나 현저히 곤란하게 하여 헌법에 위반된다.", "③ 법정소동죄 등을 규정한 형법 제138조에서의 '법원의 재판'에 헌법의 규정에 따라 헌법재판소가 담당하게 된 '헌법재판'도 포함된다.", "④ 헌법 제27조 제1항의 재판청구권은 법적 분쟁의 해결을 가능하게 하는 적어도 한번의 권리구제절차가 개설될 것을 요청할 뿐 아니라 그를 넘어서 소송절차의 형성에 있어서 실효성 있는 권리보호를 제공하기 위하여 그에 필요한 절차적 요건을 갖출 것을 요청한다."] },
                    { num: 7, title: "【문 7】 조세법률주의에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 헌법 제59조의 조세법률주의는 조세평등주의와 함께 조세법의 기본원칙으로 과세요건 법정주의와 과세요건 명확주의를 핵심내용으로 한다.", "② 법 문언에 어느 정도의 모호함이 내포되어 있다 하더라도 법관의 보충적인 가치판단을 통해서 그 의미내용을 확인할 수 있고, 그러한 보충적 해석이 해석자의 개인적인 취향에 따라 좌우될 가능성이 없다면 과세요건 명확주의에 반한다고 볼 수 없다.", "③ 경제현실의 변화나 전문적 기술의 발달에 즉시 대응하여야 할 필요 등 부득이한 사정이 있는 경우에는 법률로 규정하여야 할 사항에 관하여 행정입법에 위임하였더라도 조세법률주의 위반으로 볼 수 없다.", "④ 조세법의 영역에서는 경과규정의 미비라는 명백한 입법의 공백을 방지하고 형평성의 왜곡을 시정하는 것은 원칙적으로 법률조항의 법문의 한계 안에서 법률을 해석․적용하여야 하는 법원이나 과세관청의 의무에 해당한다."] },
                    { num: 8, title: "【문 8】 종교의 자유에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 종교의 자유에는 자기가 신봉하는 종교를 선전하고 새로운 신자를 규합하기 위한 선교의 자유가 포함되나, 선교의 자유에는 다른 종교의 신자에 대하여 개종을 권고하는 자유를 넘어 타종교를 비판하는 자유까지 포함되었다고 볼 수 없다.", "② 종교 의식 내지 종교적 행위와 밀접한 관련이 있는 시설의 설치와 운영은 종교의 자유를 보장하기 위한 전제에 해당되므로 종교적 행위의 자유에 포함된다.", "③ '집회 및 시위에 관한 법률'은 종교에 관한 집회에는 옥외집회 및 시위의 신고제를 적용하지 아니한다.", "④ 종교교육 및 종교지도자의 양성은 헌법 제20조에 규정된 종교의 자유의 한 내용으로 보장되지만, 그것이 학교라는 교육기관의 형태를 취할 때에는 헌법 제31조 제1항, 제6항의 규정 및 이에 기한 교육법상의 각 규정들에 의한 규제를 받게 된다."] },
                    { num: 9, title: "【문 9】 계약의 자유에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 계약의 자유는 계약을 체결할 것인지의 여부, 체결한다면 어떠한 내용의 계약을, 어떠한 상대방과의 관계에서, 어떠한 방식으로 체결하느냐 하는 것도 당사자 자신이 자기의사로 결정하는 자유뿐만 아니라, 원치 않는 계약의 체결을 법이나 국가에 의하여 강제 받지 않을 자유도 포함한다.", "② 최저임금의 적용을 위해 주(週) 단위로 정해진 근로자의 임금을 시간에 대한 임금으로 환산할 때, 해당 임금을 1주 동안의 소정근로시간 수와 법정 주휴시간 수를 합산한 시간 수로 나누도록 한 규정은 임금의 수준에 관한 사용자의 계약의 자유를 침해하지 않는다.", "③ 증여계약의 합의해제에 따라 신고기한 이내에 증여받은 재산을 반환하는 경우 처음부터 증여가 없었던 것으로 보는 대상에서 '금전'을 제외한 규정은 수증자의 계약의 자유를 침해한다.", "④ 석조, 석회조, 연와조 또는 이와 유사한 견고한 건물 기타 공작물의 소유를 목적으로 하는 토지임대차나 식목, 채염을 목적으로 하는 토지임대차를 제외한 임대차의 존속기간을 예외 없이 20년으로 제한한 조항은 사적 자치에 의한 자율적 거래관계 형성을 왜곡하므로 계약의 자유를 침해한다."] },
                    { num: 10, title: "【문 10】 행정부작위에 대한 헌법소원에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 행정권력의 부작위에 대한 헌법소원은 공권력의 주체에게 헌법에서 유래하는 작위의무가 특별히 구체적으로 규정되어 이에 의거하여 기본권의 주체가 행정행위 내지 공권력의 행사를 청구할 수 있음에도 공권력의 주체가 그 의무를 해태하는 경우에 허용된다.", "② 하위 행정입법의 제정 없이 상위 법령의 규정만으로도 집행이 이루어질 수 있는 경우라 하더라도, 그러한 점을 이유로 하위 행정입법을 하여야 할 헌법적 작위의무가 부정되지 않는다.", "③ 공권력의 주체에게 헌법에서 유래하는 작위의무가 특별히 구체적으로 규정되어 있다는 것은, 헌법상 명문으로 공권력 주체의 작위의무가 규정되어 있는 경우, 헌법의 해석상 공권력 주체의 작위의무가 도출되는 경우, 공권력 주체의 작위의무가 법령에 구체적으로 규정되어 있는 경우 등을 포괄한다.", "④ 피청구인의 작위의무 이행은 이행행위 그 자체만을 가리키는 것이지 이를 통해 청구인들이 원하는 결과까지 보장해 주는 이행을 의미하지는 않으므로, 피청구인에게 헌법에서 유래하는 작위의무가 있더라도 피청구인이 이를 이행하고 있는 상태라면 부작위에 대한 헌법소원심판청구는 부적법하다."] },
                    { num: 11, title: "【문 11】 청원권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 정부에 제출 또는 회부된 정부의 정책에 관계되는 청원의 심사는 국무회의의 심의를 거쳐야 한다.", "② 청원사항의 처리결과에 대하여 재결서에 준하는 이유를 명시할 의무는 있으나, 청원인이 청원한 내용대로의 결과를 통지할 의무는 없다.", "③ 지방의회에 청원을 할 때 지방의회 의원의 소개를 얻도록 한 조항은 청원권을 침해하지 않는다.", "④ 공무원이 취급하는 사건 또는 사무에 관하여 사건 해결의 청탁 등을 명목으로 금품을 수수하는 행위를 규제하는 조항은 일반적 행동자유권뿐만 아니라 청원권을 제한한다."] },
                    { num: 12, title: "【문 12】 국적과 재외국민에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 국적법은 부모양계혈통주의를 원칙으로 하고 출생지주의를 예외적으로 인정하고 있다.", "② 주된 생활의 근거를 외국에 두고 있는 복수국적자가 병역준비역에 편입된 때부터 대한민국 국적으로부터 이탈한다는 뜻을 신고하지 않고 3개월이 지난 경우 병역의무 해소 전에는 예외 없이 대한민국 국적에서 이탈할 수 없도록 제한하는 국적법 조항은 국적이탈의 자유를 침해한다.", "③ 국가의 재외국민 보호의무는 재외국민이 조약 기타 일반적으로 승인된 국제법규와 거류국의 법령에 의하여 누릴 수 있는 모든 분야에서 정당한 대우를 받도록 거류국과의 관계에서 국가가 외교적 보호를 행하는 것과 국외 거주 국민에 대하여 정치적인 고려에서 특별히 법률로써 정하여 베푸는 법률ㆍ문화ㆍ교육 기타 제반영역에서의 지원을 의미한다.", "④ 여행금지국가로 고시된 사정을 알면서도 외교부장관으로부터 예외적 여권사용 등의 허가를 받지 않고 여행금지국가를 방문하는 등의 행위를 형사처벌하는 여권법 규정은 국가의 재외국민 보호의무를 이행하기 위하여 법률에 구체화된 것으로서 그 목적의 정당성은 인정되나, 과도한 처벌 규정으로 인하여 거주․이전의 자유를 침해한다."] },
                    { num: 13, title: "【문 13】 선거관리위원회에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 중앙선거관리위원회 위원장이 중앙선거관리위원회 전체회의의 심의를 거쳐 대통령의 위법사실을 확인한 후 그 재발 방지를 촉구하는 내용으로 대통령에게 선거중립의무 준수 요청 조치를 한 것은 단순한 권고적 행위가 아니라 헌법소원의 대상이 되는 공권력 행사에 해당한다.", "② 정당 등록신청을 받은 관할 선거관리위원회는 형식적 요건을 구비하는 한 이를 거부하지 못하나, 형식적 요건을 구비하지 못한 때에는 상당한 기간을 정하여 보완을 명하고, 2회 이상 보완을 명하여도 응하지 않는 경우에는 그 신청을 각하할 수 있다.", "③ 선거관리위원회가 선거인명부 작성 등 선거사무와 국민투표사무에 관하여 관계 행정기관에 지시하는 것은 비구속적인 행정행위에 해당하므로 행정기관이 이에 따라야 할 의무는 원칙적으로 인정되지 않는다.", "④ 헌법은 선거관리위원회 위원이 탄핵 또는 금고 이상의 형의 선고에 의하지 아니하고는 파면되지 않도록 위원의 신분보장에 관하여 직접 규정하고 있다."] },
                    { num: 14, title: "【문 14】 신체의 자유에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 병(兵)에 대한 징계처분으로 일정기간 부대나 함정(艦艇) 내의 영창, 그 밖의 구금장소에 감금하는 영창처분이 가능하도록 규정한 조항은 병(兵)의 신체의 자유를 침해하지 않는다.", "② 신체의 자유는 외부의 물리적인 힘뿐만 아니라 정신적인 위험으로부터도 신체의 안정성이 침해당하지 아니할 자유를 포함한다.", "③ 직장 변경을 제한하거나 특정한 직장에서 계속 근로를 강제하는 것이 곧바로 신체의 안전성을 침해한다거나 신체의 자유로운 이동과 활동을 제한하는 것이라고 볼 수는 없다.", "④ 전동킥보드의 최고속도는 25km/h를 넘지 않아야 한다고 규정한 조항은 소비자의 자기결정권 및 일반적 행동자유권을 제한할 뿐, 신체의 자유를 제한하는 것은 아니다."] },
                    { num: 15, title: "【문 15】 권한쟁의심판에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 헌법이나 법률에 의하여 부여받은 청구인의 권한이 현재 침해되지 않았더라도 앞으로 침해될 현저한 위험이 있는 경우에는 권한쟁의심판청구를 할 수 있다.", "② 정당해산 결정과 달리 권한쟁의심판은 재판관 6인이 찬성하지 않은 경우에도 인용할 수 있다.", "③ 국회의원과 국회의장 사이에 권한의 존부와 범위를 둘러싼 분쟁은 국가기관 상호간의 분쟁이 아닌 국회 구성원 내부의 분쟁이므로 권한쟁의심판청구를 할 수 없다.", "④ 지방자치단체 내의 지방의회 의원과 지방의회 의장 사이의 권한쟁의심판은 지방자치단체 상호간의 권한쟁의로 볼 수 없으므로 부적법하다."] },
                    { num: 16, title: "【문 16】 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 혼인한 등록의무자는 배우자가 아닌 본인의 직계․존비속의 재산을 등록하도록 법이 개정되었으나, 개정 전 이미 배우자의 직계․존비속의 재산을 등록한 혼인한 여성 등록의무자는 종전과 동일하게 계속해서 배우자의 직계․존비속의 재산을 등록하도록 한 부칙 조항은 그 목적의 정당성을 발견할 수 없다.", "② 중혼의 취소권자를 민법이 규정하면서 직계비속을 제외한 것은 합리적 이유 없이 직계존속에게는 중혼의 취소청구권을 부여하고 직계비속에게는 부여하지 않았다고 할 것이어서 평등원칙에 반한다.", "③ 국채에 대한 소멸시효를 5년 단기로 규정하여 민사 일반채권자나 회사채 채권자에 비하여 국채 채권자를 차별 취급한 것은 합리적인 이유 없는 차별에 해당하지 않는다.", "④ 우체국보험금 및 환급금 청구채권 전액에 대하여 압류를 금지하여 우체국보험 가입자의 채권자와 일반 인보험 가입자의 채권자를 차별 취급하는 것은 합리적인 사유가 존재하므로 헌법상 평등원칙에 위배되지 아니한다."] },
                    { num: 17, title: "【문 17】 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 일반사면은 헌법상 국무회의의 필수적 심의를 거친 후에 국회의 동의를 얻어 법률의 형식으로 행한다.", "② 선고된 형 전부를 사면할 것인지 또는 일부만을 사면할 것인지를 결정하는 것은 사면권자의 전권사항에 속하는 것이다.", "③ 유죄판결 확정 후 형선고의 효력을 상실케 하는 특별사면이 있으면 재심을 청구할 수 있다.", "④ 타인에 대한 특별사면권 행사에 관하여 일반국민은 기본권 침해의 자기관련성․직접성을 인정받기 어려우므로, 이에 대한 헌법소원심판청구는 부적법하다."] },
                    { num: 18, title: "【문 18】 다음 중 헌법재판소가 재산권으로 인정한 사례를 모두 고른 것은?", box: "ㄱ. 강제집행권<br>ㄴ. 주주권<br>ㄷ. 개인택시면허<br>ㄹ. 정당한 지목을 등록함으로써 얻는 이익<br>ㅁ. 구 민법상 법정혈족관계로 인정되던 계모자 사이의 상속권<br>ㅂ. 소멸시효의 기대이익", opts: ["① ㄱ ㄴ ㄷ", "② ㄴ ㄷ ㄹ", "③ ㄴ ㄷ ㄹ ㅁ", "④ ㄴ ㄷ ㄹ ㅁ ㅂ"] },
                    { num: 19, title: "【문 19】 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 헌법은 사후영장을 청구할 수 있는 경우를 현행범인인 경우와 장기 3년 이상의 형에 해당하는 죄를 범하고 도피 또는 증거인멸의 염려가 있을 때로 한정하고 있다.", "② '변호인이 되려는 자'의 접견교통권은 피체포자 등의 '변호인의 조력을 받을 권리'를 기본권으로 인정한 결과 발생하는 간접적이고 부수적인 효과로서 형사소송법 등 개별 법률을 통하여 구체적으로 형성된 법률상의 권리에 불과하다.", "③ 진술거부권은 형사절차에서만 보장되는 것은 아니고, 행정절차 또는 국회에서의 질문 등 어디에서나 그 진술이 자기에게 형사상 불리한 경우 이를 강요받지 아니할 국민의 기본권으로 보장된다.", "④ 경찰서장이 구속적부심사 중에 있는 피구속자의 변호인에게 고소장과 피의자신문조서에 대한 열람 및 등사를 거부한 것은 변호인의 피구속자를 조력할 권리 및 알 권리를 침해한 것이다."] },
                    { num: 20, title: "【문 20】 지방자치제도에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 중앙행정기관이 지방자치단체의 자치사무에 대하여 포괄적․사전적 일반감사나 법령위반사항을 적발하기 위한 감사를 하는 것은 허용될 수 없다.", "② 헌법 제8장의 지방자치제도는 제도보장을 의미하는 것으로 지방자치단체의 자치권의 범위나 내용은 지방자치제도의 본질을 침해하지 않는 범위 내에서 입법권자가 광범위한 입법형성권을 가진다.", "③ 지방자치단체의 장이 금고 이상의 형을 선고받고 그 형이 확정되지 아니한 경우 부단체장이 그 권한을 대행하도록 하였더라도 지방자치단체의 장의 공무담임권을 침해한 것으로 볼 수 없다.", "④ 조례에 대한 법률의 위임은 반드시 구체적으로 범위를 정하여 할 필요가 없고 포괄적인 것으로 족하다."] },
                    { num: 21, title: "【문 21】 헌법소원심판청구의 적법요건에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 지방자치법상 조례제정․개폐청구권은 법률상 인정되는 권리에 불과하므로 이러한 권리의 침해를 이유로 한 헌법소원심판청구는 부적법하다.", "② 주민투표권은 법률상 권리에 불과하나, 당해 지방자치단체의 관할구역에 주민등록 되어 있는 자에 한해 주민투표권을 인정함으로써 결과적으로 주민등록을 할 수 없는 재외국민인 주민을 다르게 취급한 경우에는 헌법상 평등권 심사의 대상이 된다.", "③ 기본권 침해의 발생이 확실히 예측된다면 그 침해가 아직 발생하지 않았더라도 기본권 침해의 현재성을 구비한 것으로 볼 수 있다.", "④ 법령이 헌법재판소법 제68조 제1항에 따른 헌법소원의 대상이 되려면 구체적인 집행행위 없이 기본권을 침해하여야 하나, 그 집행행위가 행정행위가 아닌 입법행위인 경우에는 당해 법령의 직접성이 인정되는 것이 원칙이다."] },
                    { num: 22, title: "【문 22】 영장주의에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["① 헌법 제12조 제3항이 정한 영장주의는 수사기관이 강제처분을 함에 있어 중립적 기관인 법원의 허가를 얻는 것뿐만 아니라 법원에 의한 사후 통제까지 마련되어야 함을 의미한다.", "② 경찰서장이 국민건강보험공단에게 청구인들의 요양급여내역 제공을 요청한 행위는 강제력이 개입되지 않은 임의수사에 해당하므로 이에 응하여 이루어진 정보제공행위에는 영장주의가 적용되지 않는다.", "③ 각급선거관리위원회 위원․직원의 선거범죄 조사에 있어서 피조사자에게 자료제출요구를 하는 것은 범죄와 관련한 수사의 성격을 가지므로 영장주의의 적용 대상에 해당한다.", "④ 형식적으로 영장주의를 준수하였다면 실질적인 측면에서 입법자가 합리적인 선택범위를 일탈하는 등 그 입법형성권을 남용하였더라도 그러한 법률이 자의금지원칙에 위배되어 위헌이라고 볼 수는 없다."] },
                    { num: 23, title: "【문 23】 명확성 원칙에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 술에 취한 상태에서의 운전을 금지하는 도로교통법 조항을 2회 이상 위반한 음주운전자를 가중처벌하는 조항은 죄형법정주의의 명확성 원칙에 위배되지 않는다.", "② 인터넷언론사는 선거운동기간 중 당해 홈페이지 게시판 등에 정당․후보자에 대한 지지․반대 등의 정보를 게시하는 경우 실명을 확인받는 기술적 조치를 하도록 하는 조항에서 '인터넷언론사' 부분 및 정당 후보자에 대한 '지지․반대' 부분은 명확성 원칙에 위배되지 않는다.", "③ 방송편성에 관하여 간섭을 금지하는 조항의 '간섭'에 관한 부분은 명확성의 원칙에 위배되지 않는다.", "④ 상법 제635조 제1항에 규정된 자, 그 외의 회사의 회계업무를 담당하는 자, 감사인 등으로 하여금 감사보고서에 기재하여야 할 사항을 기재하지 아니하거나 허위의 기재를 한 때를 처벌하는 조항은 명확성의 원칙에 위배되지 않는다."] },
                    { num: 24, title: "【문 24】 혼인과 가족생활의 보장에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 헌법은 제정 당시부터 평등원칙과 남녀평등을 일반적으로 천명하는 것에 덧붙여 특별히 혼인의 남녀동권(男女同權)을 헌법적 혼인질서의 기초로 선언하였다.", "② 중혼취소청구권의 소멸사유나 제척기간을 두지 않고 언제든지 중혼을 취소할 수 있게 하는 것은 헌법 제36조 제1항의 규정에 의하여 국가에 부과된 개인의 존엄과 양성의 평등을 기초로 한 혼인과 가족생활의 유지ㆍ보장의무 이행과 직접적으로 관련되므로, 더 나아가 과잉금지원칙 위배 여부를 판단하여야 한다.", "③ 헌법 제36조 제1항에서 규정하는 '혼인'이란 양성이 평등하고 존엄한 개인으로서 자유로운 의사의 합치에 의하여 생활 공동체를 이루는 것으로서 법적으로 승인받은 것을 말하므로, 법적으로 승인되지 아니한 사실혼은 헌법 제36조 제1항의 보호범위에 포함된다고 보기 어렵다.", "④ '부모가 자녀의 이름을 지을 자유'는 혼인과 가족생활을 보장하는 헌법 제36조 제1항과 행복추구권을 보장하는 헌법 제10조에 의하여 보호받는다."] },
                    { num: 25, title: "【문 25】 의사공개의 원칙에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 헌법 제50조 제1항의 의사공개의 원칙은 단순한 행정적 회의를 제외한 국회의 헌법적 기능과 관련한 모든 회의가 원칙적으로 국민에게 공개되어야 함을 천명한 것으로 국회 본회의뿐만 아니라 위원회의 회의에도 적용된다.", "② 국회 정보위원회 회의는 국가기밀에 관한 사항과 직․간접적으로 관련되어 있으므로 이를 공개하지 않도록 하고 있는 국회법 조항은 의사공개의 원칙에 반하지 않는다.", "③ 국회의 회의는 출석의원 과반수의 찬성이 있거나 의장이 국가의 안전보장을 위하여 필요하다고 인정할 때에는 공개하지 않을 수 있다.", "④ 국정조사와 마찬가지로 국정감사도 공개가 원칙이나, 위원회 의결이 있는 경우에는 달리 정할 수 있다."] }
                ],
                국어: [],
                한국사: [],
                영어: []
            },
            "2022_2": {
                meta: { label: "2022년도 2교시 (등기사무 ①책형)", booklet: "①책형" },
                민법: [],
                민사소송법: [],
                상법: [],
                부동산등기법: []
            },
            "2023": {
                meta: { label: "2023년도 1교시 (등기사무 ①책형)", booklet: "①책형" },
                헌법: [],
                국어: [],
                한국사: [],
                영어: []
            },
            "2023_2": {
                meta: { label: "2023년도 2교시 (등기사무 ①책형)", booklet: "①책형" },
                민법: [],
                민사소송법: [],
                상법: [],
                부동산등기법: []
            }
        };

        /** 외부 .js(window.__Q_*)가 로드된 경우, quizBank 안의 빈 배열만 채움(2022 헌법 등 인라인 본문은 유지). */
        (function mergeExternalQuestionPacks() {
            var LINK = {
                "2023": { 헌법: "__Q_헌법_2023", 국어: "__Q_국어_2023", 한국사: "__Q_한국사_2023", 영어: "__Q_영어_2023" },
                "2023_2": { 민법: "__Q_민법_2023_2", 민사소송법: "__Q_민사소송법_2023_2", 상법: "__Q_상법_2023_2", 부동산등기법: "__Q_부동산등기법_2023_2" },
                "2022": { 한국사: "__Q_한국사_2022", 영어: "__Q_영어_2022" },
                "2022_2": { 민법: "__Q_민법_2022_2", 민사소송법: "__Q_민사소송법_2022_2", 상법: "__Q_상법_2022_2", 부동산등기법: "__Q_부동산등기법_2022_2" }
            };
            Object.keys(LINK).forEach(function (yearKey) {
                var pack = quizBank[yearKey];
                if (!pack) return;
                Object.keys(LINK[yearKey]).forEach(function (subj) {
                    var gname = LINK[yearKey][subj];
                    var ext = window[gname];
                    var cur = pack[subj];
                    if (ext && Array.isArray(ext) && ext.length > 0 && Array.isArray(cur) && cur.length === 0) {
                        pack[subj] = ext;
                    }
                });
            });
        })();

        let currentYear = "";
        let currentSubject = "";
        let activeQuiz = [];
        let currentQIndex = 0;
        let userPicks = [];
        let revealedFlags = [];

        function getAnswerKey(year, subject) {
            if (year === "2022" && ANSWERS_2022_DEUNGGI_1[subject]) {
                return ANSWERS_2022_DEUNGGI_1[subject];
            }
            if (year === "2022_2" && ANSWERS_2022_DEUNGGI_2[subject]) {
                return ANSWERS_2022_DEUNGGI_2[subject];
            }
            if (year === "2023" && ANSWERS_2023_DEUNGGI_1[subject]) {
                return ANSWERS_2023_DEUNGGI_1[subject];
            }
            if (year === "2023_2" && ANSWERS_2023_DEUNGGI_2[subject]) {
                return ANSWERS_2023_DEUNGGI_2[subject];
            }
            return null;
        }

        function getSubjectKeysForYear(year) {
            if (!year || !quizBank[year]) return [];
            if (SUBJECT_ORDER_BY_YEAR[year]) {
                return SUBJECT_ORDER_BY_YEAR[year].filter((s) => Array.isArray(quizBank[year][s]) && quizBank[year][s].length > 0);
            }
            return Object.keys(quizBank[year])
                .filter((k) => k !== "meta" && Array.isArray(quizBank[year][k]) && quizBank[year][k].length > 0)
                .sort();
        }

        function fillSubjectSelect() {
            const yearSel = document.getElementById("yearSelect");
            const subSel = document.getElementById("subjectSelect");
            const y = yearSel.value;
            subSel.innerHTML = "";
            getSubjectKeysForYear(y).forEach((s) => {
                const opt = document.createElement("option");
                opt.value = s;
                opt.textContent = s;
                subSel.appendChild(opt);
            });
        }

        function fillQuestionNumSelect() {
            const el = document.getElementById("qNumSelect");
            if (!el) return;
            el.innerHTML = "";
            el.disabled = true;
            if (!activeQuiz.length) {
                const ph = document.createElement("option");
                ph.value = "";
                ph.textContent = "—";
                ph.selected = true;
                el.appendChild(ph);
                return;
            }
            activeQuiz.forEach((q, i) => {
                const opt = document.createElement("option");
                opt.value = String(i);
                const n = q.num != null ? q.num : i + 1;
                opt.textContent = "문 " + n + " / " + activeQuiz.length;
                el.appendChild(opt);
            });
            el.disabled = false;
            if (currentQIndex >= 0 && currentQIndex < activeQuiz.length) {
                el.value = String(currentQIndex);
            }
        }

        /** 그림: 데이터 객체에 img(문자열) 또는 images(문자열 배열), 선택 alt/imgAlt. 경로는 HTML과 같은 폴더 기준 상대경로 권장. */
        function escapeHtmlAttr(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#39;")
                .replace(/</g, "&lt;");
        }

        function escapeHtmlText(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        /** ① 단어 / 단어 … 형태(2~3열) 선지 → (A)(B)[(C)] 표 + 행 선택 */
        function buildOptionSlashMatrixHtml(options) {
            if (!options || options.length !== 4) return "";
            var rows = [];
            for (var i = 0; i < 4; i++) {
                var text = String(options[i] || "");
                var m = text.match(/^([①②③④])\s*(.+)$/);
                if (!m) return "";
                var rest = m[2].trim();
                var parts = rest.split(" / ");
                for (var p = 0; p < parts.length; p++) parts[p] = parts[p].trim();
                if (parts.length < 2 || parts.length > 3) return "";
                for (var z = 0; z < parts.length; z++) {
                    if (!parts[z]) return "";
                }
                rows.push({ label: m[1], parts: parts });
            }
            var colCount = rows[0].parts.length;
            for (var j = 1; j < 4; j++) {
                if (rows[j].parts.length !== colCount) return "";
            }
            var headers = colCount === 2 ? ["(A)", "(B)"] : ["(A)", "(B)", "(C)"];
            var html = "<table class=\"quiz-matrix quiz-matrix--slash\" role=\"group\" aria-label=\"선지 표\"><thead><tr><th class=\"qm-cell\"></th>";
            for (var h = 0; h < colCount; h++) {
                html += "<th class=\"qm-cell\">" + escapeHtmlText(headers[h]) + "</th>";
            }
            html += "</tr></thead><tbody>";
            for (var r = 0; r < 4; r++) {
                var dopt = r + 1;
                html += "<tr data-opt=\"" + dopt + "\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">" + escapeHtmlText(rows[r].label) + "</th>";
                for (var c = 0; c < colCount; c++) {
                    html += "<td class=\"qm-cell\">" + escapeHtmlText(rows[r].parts[c]) + "</td>";
                }
                html += "</tr>";
            }
            html += "</tbody></table>";
            return html;
        }

        function buildQuestionImagesHtml(q) {
            var urls = [];
            if (q.images && q.images.length) {
                for (var k = 0; k < q.images.length; k++) {
                    if (q.images[k]) urls.push(q.images[k]);
                }
            } else if (q.img) {
                urls = [q.img];
            }
            if (!urls.length) return "";

            var altBase = (q.imgAlt != null && q.imgAlt !== "") ? String(q.imgAlt) : ((q.alt != null && q.alt !== "") ? String(q.alt) : "문제 그림");
            var html = "<div class=\"question-images\">";
            for (var j = 0; j < urls.length; j++) {
                var src = escapeHtmlAttr(urls[j]);
                var alt = escapeHtmlAttr(urls.length > 1 ? altBase + " (" + (j + 1) + ")" : altBase);
                html += "<figure class=\"question-figure\"><img src=\"" + src + "\" alt=\"" + alt + "\" loading=\"lazy\" decoding=\"async\"></figure>";
            }
            html += "</div>";
            return html;
        }

        /** 그림 4장 + 선지가 ①②③④만 — 그림을 2×2 선지로 사용 */
        function isImageGridChoices(q) {
            if (!q || !q.images || q.images.length !== 4 || !q.options || q.options.length !== 4) return false;
            var exp = ["①", "②", "③", "④"];
            for (var i = 0; i < 4; i++) {
                if (String(q.options[i]).trim() !== exp[i]) return false;
            }
            return true;
        }

        function buildImageChoiceGridHtml(q, isRevealed) {
            if (!isImageGridChoices(q)) return "";
            var altBase = (q.imgAlt != null && q.imgAlt !== "") ? String(q.imgAlt) : "문제 그림";
            var exp = ["①", "②", "③", "④"];
            var html = "<div class=\"quiz-image-grid\" role=\"group\" aria-label=\"그림 선지\">";
            for (var i = 0; i < 4; i++) {
                var src = escapeHtmlAttr(q.images[i]);
                var alt = escapeHtmlAttr(altBase + " " + exp[i]);
                var dopt = i + 1;
                html += "<button type=\"button\" class=\"quiz-image-choice\" data-opt=\"" + dopt + "\"" + (isRevealed ? " disabled" : "") + ">";
                html += "<span class=\"quiz-image-choice-num\">" + exp[i] + "</span>";
                html += "<span class=\"quiz-image-choice-frame\"><img src=\"" + src + "\" alt=\"" + alt + "\" loading=\"lazy\" decoding=\"async\"></span>";
                html += "</button>";
            }
            html += "</div>";
            return html;
        }

        function buildActiveQuiz(year, subject) {
            const pack = quizBank[year];
            if (!pack || !pack[subject]) return [];
            const answers = getAnswerKey(year, subject);
            const raw = pack[subject];
            return raw.map((q, i) => {
                const boxRaw = q.box != null ? q.box : (q.boxContent || "");
                return {
                    num: q.num != null ? q.num : i + 1,
                    title: q.title,
                    boxContent: boxRaw,
                    options: q.opts != null ? q.opts : q.options,
                    answer: answers ? answers[i] : (q.answer || 1),
                    img: q.img,
                    images: q.images,
                    imgAlt: q.imgAlt != null ? q.imgAlt : q.alt
                };
            });
        }

        function setNavVisible(show) {
            const nav = document.getElementById("navActions");
            if (nav) nav.classList.toggle("visible", !!show);
        }

        function updateQuizMatrixRowStyles(q, isRevealed, pick) {
            var card = document.getElementById("card-current");
            if (!card || !q) return;
            card.querySelectorAll("table.quiz-matrix tbody tr[data-opt]").forEach(function (tr) {
                tr.classList.remove("quiz-matrix-row-selected", "quiz-matrix-row-correct", "quiz-matrix-row-wrong");
                var opt = parseInt(tr.getAttribute("data-opt"), 10);
                if (isNaN(opt)) return;
                if (isRevealed) {
                    if (opt === q.answer) tr.classList.add("quiz-matrix-row-correct");
                    else if (pick != null && pick === opt) tr.classList.add("quiz-matrix-row-wrong");
                } else if (pick != null && pick === opt) {
                    tr.classList.add("quiz-matrix-row-selected");
                }
            });
            card.querySelectorAll(".quiz-image-choice[data-opt]").forEach(function (btn) {
                btn.classList.remove("quiz-image-choice-selected", "quiz-image-choice-correct", "quiz-image-choice-wrong");
                var opt = parseInt(btn.getAttribute("data-opt"), 10);
                if (isNaN(opt)) return;
                if (isRevealed) {
                    if (opt === q.answer) btn.classList.add("quiz-image-choice-correct");
                    else if (pick != null && pick === opt) btn.classList.add("quiz-image-choice-wrong");
                } else if (pick != null && pick === opt) {
                    btn.classList.add("quiz-image-choice-selected");
                }
            });
        }

        function renderCurrentQuestion() {
            const container = document.getElementById("quiz-container");
            const progressEl = document.getElementById("progressEl");
            if (!activeQuiz.length) return;

            const idx = currentQIndex;
            const q = activeQuiz[idx];
            const nOpt = q.options.length;
            const isRevealed = revealedFlags[idx];
            const pick = userPicks[idx];

            if (progressEl) {
                progressEl.textContent = "문제 " + (idx + 1) + " / " + activeQuiz.length;
            }

            const usesImageChoiceGrid = isImageGridChoices(q);
            const hasBoxMatrix = !!(q.boxContent && q.boxContent.indexOf("quiz-matrix") !== -1);
            const optionSlashMatrixHtml = (hasBoxMatrix || usesImageChoiceGrid) ? "" : (buildOptionSlashMatrixHtml(q.options) || "");
            const usesQuizMatrix = hasBoxMatrix || optionSlashMatrixHtml !== "" || usesImageChoiceGrid;

            let optionsHtml = "";
            let optionsBlock = "";
            if (!usesQuizMatrix) {
                for (let i = 0; i < nOpt; i++) {
                    const val = i + 1;
                    const checked = pick === val ? " checked" : "";
                    const disabled = isRevealed ? " disabled" : "";
                    let labelClass = "opt-label";
                    if (pick === val) labelClass += " selected-label";
                    if (isRevealed) {
                        if (val === q.answer) labelClass += " opt-correct";
                        else if (pick === val) labelClass += " opt-wrong";
                    }
                    var optHtml = q.options[i];
                    optionsHtml +=
                        "<li><label class=\"" + labelClass + "\" id=\"label-opt" + val + "\">" +
                        "<input type=\"radio\" name=\"qCurrent\" value=\"" + val + "\"" + checked + disabled + " onchange=\"onCurrentPick(" + val + ")\">" +
                        "<span class=\"opt-text\">" + optHtml + "</span></label></li>";
                }
                optionsBlock = "<ul class=\"options\">" + optionsHtml + "</ul>";
            }

            const imagesHtml = usesImageChoiceGrid ? "" : buildQuestionImagesHtml(q);
            const imageChoiceGridHtml = usesImageChoiceGrid ? buildImageChoiceGridHtml(q, isRevealed) : "";
            var boxChunks = [];
            if (q.boxContent) boxChunks.push(q.boxContent);
            if (optionSlashMatrixHtml) boxChunks.push(optionSlashMatrixHtml);
            if (imageChoiceGridHtml) boxChunks.push(imageChoiceGridHtml);
            const boxHtml = boxChunks.length ? "<div class=\"question-box\">" + boxChunks.join("") + "</div>" : "";

            let resultBlock = "<div class=\"result-text\" id=\"result-current\"></div>";
            if (isRevealed) {
                let msg = "";
                let cls = "result-text show ";
                if (pick == null) {
                    msg = "답안을 선택하지 않았습니다. (정답: " + q.answer + "번)";
                    cls += "wrong-ans";
                } else if (pick === q.answer) {
                    msg = "정답입니다! (정답: " + q.answer + "번)";
                    cls += "correct-ans";
                } else {
                    msg = "틀렸습니다. (정답: " + q.answer + "번)";
                    cls += "wrong-ans";
                }
                resultBlock = "<div class=\"" + cls + "\" id=\"result-current\">" + msg + "</div>";
            }

            container.innerHTML =
                "<div class=\"question-card" + (usesQuizMatrix ? " question-card--matrix\"" : "\"") + " id=\"card-current\">" +
                "<div class=\"question-title\">" + q.title + "</div>" +
                imagesHtml +
                boxHtml +
                optionsBlock +
                resultBlock +
                "</div>";

            const prevBtn = document.getElementById("navPrev");
            const nextBtn = document.getElementById("navNext");
            const revealBtn = document.getElementById("navReveal");
            if (prevBtn) prevBtn.disabled = idx === 0;
            if (nextBtn) nextBtn.disabled = idx >= activeQuiz.length - 1;
            if (revealBtn) {
                revealBtn.disabled = isRevealed;
                revealBtn.textContent = isRevealed ? "확인 완료" : "정답 확인";
            }

            const qNumSel = document.getElementById("qNumSelect");
            if (qNumSel && !qNumSel.disabled && String(qNumSel.value) !== String(idx)) {
                qNumSel.value = String(idx);
            }

            updateQuizMatrixRowStyles(q, isRevealed, pick);
        }

        function onCurrentPick(val) {
            if (revealedFlags[currentQIndex]) return;
            userPicks[currentQIndex] = val;
            const n = activeQuiz[currentQIndex].options.length;
            for (let i = 1; i <= n; i++) {
                const el = document.getElementById("label-opt" + i);
                if (el) el.classList.toggle("selected-label", userPicks[currentQIndex] === i);
            }
            updateQuizMatrixRowStyles(activeQuiz[currentQIndex], revealedFlags[currentQIndex], userPicks[currentQIndex]);
        }

        function scrollQuestionIntoView() {
            var el = document.getElementById("card-current");
            if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
        }

        function goPrevQuestion() {
            if (currentQIndex > 0) {
                currentQIndex--;
                renderCurrentQuestion();
                scrollQuestionIntoView();
            }
        }

        function goNextQuestion() {
            if (currentQIndex < activeQuiz.length - 1) {
                currentQIndex++;
                renderCurrentQuestion();
                scrollQuestionIntoView();
            }
        }

        function revealCurrentAnswer() {
            if (!activeQuiz.length || revealedFlags[currentQIndex]) return;
            revealedFlags[currentQIndex] = true;
            renderCurrentQuestion();
        }

        function renderQuiz() {
            const year = document.getElementById("yearSelect").value;
            const subject = document.getElementById("subjectSelect").value;
            const container = document.getElementById("quiz-container");
            const progressEl = document.getElementById("progressEl");
            container.innerHTML = "";
            currentYear = year;
            currentSubject = subject;
            currentQIndex = 0;
            userPicks = [];
            revealedFlags = [];
            activeQuiz = [];

            if (!year || !subject) {
                setNavVisible(false);
                fillQuestionNumSelect();
                if (progressEl) progressEl.textContent = "";
                container.innerHTML = "<p class=\"empty-hint\">연도와 과목을 선택하세요.</p>";
                return;
            }

            activeQuiz = buildActiveQuiz(year, subject);
            if (!activeQuiz.length) {
                setNavVisible(false);
                fillQuestionNumSelect();
                if (progressEl) progressEl.textContent = "";
                container.innerHTML = "<p class=\"empty-hint\">선택한 연도·과목의 문제 데이터가 없습니다.</p>";
                return;
            }

            userPicks = activeQuiz.map(function () { return null; });
            revealedFlags = activeQuiz.map(function () { return false; });
            setNavVisible(true);
            document.title = (quizBank[year].meta && quizBank[year].meta.label ? quizBank[year].meta.label : year) + " — " + subject;

            fillQuestionNumSelect();
            renderCurrentQuestion();
        }

        (function initToolbar() {
            const yearSel = document.getElementById("yearSelect");
            const subSel = document.getElementById("subjectSelect");
            Object.keys(quizBank).sort().forEach((y) => {
                const m = quizBank[y].meta;
                const opt = document.createElement("option");
                opt.value = y;
                opt.textContent = m && m.label ? m.label : y + "년";
                yearSel.appendChild(opt);
            });
            yearSel.addEventListener("change", () => {
                fillSubjectSelect();
                renderQuiz();
            });
            subSel.addEventListener("change", renderQuiz);
            document.getElementById("qNumSelect").addEventListener("change", function () {
                const el = document.getElementById("qNumSelect");
                if (!el || el.disabled) return;
                const v = parseInt(el.value, 10);
                if (!isNaN(v) && v >= 0 && v < activeQuiz.length) {
                    currentQIndex = v;
                    renderCurrentQuestion();
                    scrollQuestionIntoView();
                }
            });
            if (yearSel.options.length) {
                yearSel.selectedIndex = 0;
                fillSubjectSelect();
                subSel.selectedIndex = 0;
                renderQuiz();
            }

            var quizHost = document.getElementById("quiz-container");
            if (quizHost && !quizHost.dataset.quizMatrixBound) {
                quizHost.dataset.quizMatrixBound = "1";
                quizHost.addEventListener("click", function (e) {
                    var card = document.getElementById("card-current");
                    if (!card || !e.target || !card.contains(e.target)) return;
                    if (!activeQuiz.length || revealedFlags[currentQIndex]) return;
                    var btn = e.target.closest ? e.target.closest(".quiz-image-choice[data-opt]") : null;
                    if (btn && card.contains(btn)) {
                        if (btn.disabled) return;
                        var vb = parseInt(btn.getAttribute("data-opt"), 10);
                        if (!isNaN(vb)) onCurrentPick(vb);
                        return;
                    }
                    var tr = e.target.closest ? e.target.closest("table.quiz-matrix tbody tr[data-opt]") : null;
                    if (!tr || !card.contains(tr)) return;
                    var v = parseInt(tr.getAttribute("data-opt"), 10);
                    if (isNaN(v)) return;
                    var radio = document.querySelector("#card-current input[name=\"qCurrent\"][value=\"" + v + "\"]");
                    if (radio && !radio.disabled) radio.checked = true;
                    onCurrentPick(v);
                });
                quizHost.addEventListener("keydown", function (e) {
                    if (e.key !== "Enter" && e.key !== " ") return;
                    var tr = e.target && e.target.closest ? e.target.closest("table.quiz-matrix tbody tr[data-opt]") : null;
                    if (!tr || document.activeElement !== tr) return;
                    e.preventDefault();
                    if (!activeQuiz.length || revealedFlags[currentQIndex]) return;
                    var v = parseInt(tr.getAttribute("data-opt"), 10);
                    if (isNaN(v)) return;
                    var radio = document.querySelector("#card-current input[name=\"qCurrent\"][value=\"" + v + "\"]");
                    if (radio && !radio.disabled) radio.checked = true;
                    onCurrentPick(v);
                });
            }
        })();
    </script>
    <!-- 2022 바탕화면 데이터: 외부 js 파일 없이 inline으로 포함 -->
    <script>
/* 2022 법원 9급 등기사무직렬 ①책형 — 국어 25문 */
(function () {
  var P1 = "20세기의 두드러진 특징 중 하나는 세계 모든 나라에서 학교라 불리는 교육 기관들이 엄청나게 빠른 속도로 성장했으며, 각국의 학생들이 교육을 받기 위해 학교로 몰려들었다는 것이다. 예를 들어 한국의 대학생 수는 1945년 약 8000명이었지만, 2010년 약 350만 명으로 증가했다. 무엇이 학교를 이토록 팽창하게 만들었을까? ㉠<u>학교 팽창의 원인은</u> 학습 욕구 차원, 경제적 차원, 정치적 차원, 사회적 차원에서 설명될 수 있다.<br><br>먼저 학습 욕구 차원에서, 인간은 지적․인격적 성장을 위한 학습 욕구를 지니고 있다. 그리고 부모들은 자식의 지적․인격적 성장을 바라는 마음이 있다. 특히 한국인은 배움에 높은 가치를 부여하기 때문에, 한국 사회에서는 부모가 자식에게 최선의 배움의 기회를 제공하는 것이 부모가 자식에게 해주어야 할 의무로 인식되는 경향이 있다. 이러한 학습에 대한 욕구가 학교를 팽창하게 만드는 요인 중 하나인 것이다.<br><br>다음으로 경제적 차원에서 학교는 산업사회가 성장하는 데 있어서 필수적인 인력 양성 기관의 역할을 담당하였다. 전통적인 농경사회에서는 특별한 기능이나 기술의 훈련이 필요하지 않았지만, 산업사회에서는 훈련받은 인재가 필요하였다. 이러한 산업사회의 과제를 해결하기 위한 기관이 학교였다. 산업 수준이 더욱 고도화됨에 따라 학교 교육의 기간도 장기화된다. 경제 규모의 확대와 산업 기술 수준의 향상은 학교를 팽창하게 만드는 요인 중 하나인 것이다.<br><br>다음으로 정치적 차원에서 학교는 국민통합을 이룰 수 있는 장치였다. 통일국가에서는 언어, 역사의식, 가치관, 국가 이념 등을 모든 국가 구성원들에게 가르쳐야 했다. 그리고 국민통합 교육은 사교육에 맡겨둘 수 없었다. 이러한 맥락에서 학교에서의 의무교육제도는 국민통합 교육을 위한 국가적 필요에 의해 시작된 것으로 볼 수 있다. 국민통합의 필요는 학교를 팽창하게 만드는 요인 중 하나인 것이다.<br><br>마지막으로 사회적 차원에서 학교의 팽창은 현대사회가 학력 사회로 변화된 데에 기인한다. 신분제도가 무너진 뒤 그 자리를 채운 <u>학력 제도에서, 학력은</u> 각자의 능력을 판단하는 잣대로 활용되었다. <u>막스 베버</u>는 그의 저서 《경제와 사회》에서 사회적으로 대접받고 높은 관직에 오르기 위해서는 과거에는 명문가의 족보가 필요했지만, 오늘날에는 학력증명이 있어야 한다고 주장했다. 나아가 그는 높은 학력을 가진 사람은 사회경제적으로 높은 지위를 독점할 수 있다고 기술한 바 있다. 현대사회의 학력 사회로의 변모는 학교가 팽창하게 되는 요인 중 하나인 것이다.";
  var P2 = "기업은 다른 기업들과의 경쟁에서 이기고, 자신이 설정한 경영 목표를 달성하기 위해서 기업의 사업 내용과 목표 시장 범위를 결정하는데, 이를 기업전략이라고 한다. 즉 기업전략은 다양한 사업의 *포트폴리오를 전사적(全社的) 차원에서 어떻게 ㉠<u>구성하고 조정할 것인가</u>를 결정하는, 즉 참여할 사업을 결정하는 것이라고 할 수 있다.<br><br>기업전략의 구체적 예로 기업 다각화 전략을 들 수 있다. 기업 다각화 전략은 한 기업이 복수의 산업 또는 시장에서 복수의 사업을 영위하기 위한 전략으로, 제품 다각화 전략, 지리적 시장 다각화 전략, 제품 시장 다각화 전략으로 크게 구분된다. 이는 다시 제품이나 판매 지역 측면에서 관련된 사업에 종사하는 관련 다각화와 관련이 없는 사업에 종사하는 비관련 다각화로 구분된다. 리처드 러멜트는 미국의 다각화 기업을 구분하며, 관련 사업에서 70% 이상의 매출을 올리는 기업을 관련 다각화 기업, 70% 미만의 매출을 올리는 기업을 비관련 다각화 기업으로 명명했다. 기업 다각화는 범위의 경제성을 창출함으로써 수익 증대에 ㉡<u>기여한다.</u> 범위의 경제성이란 하나의 기업이 동시에 복수의 사업 활동을 하는 것이, 복수의 기업이 단일의 사업 활동을 하는 것보다 총비용이 적고 효율적이라는 이론이다. 범위의 경제성은 한 기업이 여러 제품을 동시에 생산할 때, 투입되는 요소 중 공통적으로 투입되는 생산요소가 존재하기 때문에 투입 요소 비용이 적게 발생한다는 사실을 통해 설명된다.<br><br>또한 다각화된 기업은 기업 내부 시장을 활용함으로써 새로운 가치를 ㉢<u>창출</u>할 수 있다. 여러 사업부에서 나오는 자금을 통합하여 활용할 수 있는 내부 자본시장을 갖추었을 뿐 아니라 여러 사업부에서 훈련된 인력을 전출하여 활용할 수 있는 내부 노동시장도 갖추었기 때문이다. 새로운 인력을 채용하여 교육시키는 데 많은 시간과 비용이 들어감을 고려하면, 다각화된 기업은 신규 기업에 비해 훨씬 ㉣<u>우월</u>한 위치에서 경쟁할 수 있다.<br><br>한편 다각화를 함으로써 기업은 사업 부문들의 경기 순환에서 오는 위험을 줄일 수 있다. 예를 들어 기업의 주력 사업이 반도체, 철강, 조선과 같이 불경기와 호경기가 반복적으로 순환되는 사업 분야일수록, 기업은 ( a )분야의 다각화를 함으로써 경기가 불안정할 때에도 자금 순환의 안정성을 비교적 ( b )할 수 있다.<br><br>* 포트폴리오: 다양한 투자 대상에 분산하여 자금을 투입하여 운용하는 일";
  var BOGI1 = "<strong>&lt;보 기 1&gt;</strong><br>중세국어에서 의문문은 해당 의문문이 의문사에 대한 대답을 요구하는 설명의문문인지, 가부(可否)에 대한 대답을 요구하는 판정의문문인지, 의문문의 주어가 몇 인칭인지, 상대 높임 등급이 어떠한지 등에 따라 다양한 방법으로 실현되었다.<br>예를 들어, 체언에 의문보조사가 붙는 경우 설명의문문이면 의문보조사 '고'가, 판정의문문이면 의문보조사 '가'가 결합되었다. 청자가 주어가 되는 2인칭 주어 의문문에서는 어미 '-ㄴ다'가 사용되었으며, 라체 상대높임 등급에서 설명의문문은 '-뇨'가 사용되었다.<br><br><strong>&lt;보 기 2&gt;</strong><br>․ ㉠ : 이 리 너희 가 (이 딸이 너희의 종인가?)<br>․ ㉡ : 얻논 藥이 므스것고 (얻는 약이 무엇인가?)<br>․ ㉢ : 네 信다 아니 다 (네가 믿느냐 아니 믿느냐?)<br>․ ㉣ : 究羅帝가 이제 어듸 잇뇨 (구라제가 이제 어디 있느냐?)";
  var POEM = "(가)<br>셔경(西京)이 아즐가 셔경(西京)이 셔울히마르는<br>위 두어렁셩 두어렁셩 다링디리<br>닷곤  아즐가 닷곤  쇼셩경 고마른<br>위 두어렁셩 두어렁셩 다링디리<br>여므론 아즐가 여므론 질삼뵈 리시고<br>위 두어렁셩 두어렁셩 다링디리<br>괴시란 아즐가 괴시란 우러곰 좃니노다<br>위 두어렁셩 두어렁셩 다링디리<br>구스리 아즐가 구스리 바회예 디신<br>위 두어렁셩 두어렁셩 다링디리<br>긴힛 아즐가 긴힛 그츠리가 나<br>위 두어렁셩 두어렁셩 다링디리<br>즈믄 를 아즐가 즈믄 를 외오곰 녀신<br>위 두어렁셩 두어렁셩 다링디리<br>신(信)잇 아즐가 신(信)잇 그츠리가 나<br>위 두어렁셩 두어렁셩 다링디리<br><u>대동강(大同江)</u> 아즐가 <u>대동강(大同江)</u> 너븐디 몰라셔<br>위 두어렁셩 두어렁셩 다링디리<br> 내여 아즐가  내여 노다 샤공아<br>위 두어렁셩 두어렁셩 다링디리<br>네 가시 아즐가 네 가시 럼난디 몰라셔<br>위 두어렁셩 두어렁셩 다링디리<br>녈 예 아즐가 녈 예 연즌다 샤공아<br>위 두어렁셩 두어렁셩 다링디리<br><u>대동강(大同江)</u> 아즐가 <u>대동강(大同江)</u> 건넌편 고즐여<br>위 두어렁셩 두어렁셩 다링디리<br> 타들면 아즐가  타들면 것고리다 나<br>위 두어렁셩 두어렁셩 다링디리<br>- 작자 미상, 〈서경별곡(西京別曲)〉-<br><br>(나)<br>딩아 돌하 당금(當今)에 계샹이다<br>딩아 돌하 당금(當今)에 계샹이다<br>션왕셩(先王聖代)예 노니와지이다<br>삭삭기 셰몰애 별헤 나<br>삭삭기 셰몰애 별헤 나<br>구은 밤 닷 되를 심고이다<br>㉠그 바미 우미 도다 삭나거시아<br>그 바미 우미 도다 삭나거시아<br>유덕(有德)신 님 여와지다<br>옥(玉)으로 련(蓮)ㅅ고즐 사교이다<br>옥(玉)으로 련(蓮)ㅅ고즐 사교이다<br>바회 우희 졉듀(接柱)요이다<br>그 고지 삼동(三同)이 퓌거시아<br>그 고지 삼동(三同)이 퓌거시아<br>유덕(有德)신 님 여와지다<br>므쇠로 *텰릭을 아 나<br>므쇠로 텰릭을 아 나<br>텰(鐵絲)로 주롬 바고다<br>㉡그 오시 다 헐어시아<br>그 오시 다 헐어시아<br>유덕(有德)신 님 여와지다<br>므쇠로 한 쇼를 디여다가<br>므쇠로 한 쇼를 디여다가<br>텰슈산(鐵樹山)애 노호다<br>㉢그  텰초(鐵草)를 머거아<br>그  텰초(鐵草)를 머거아<br>유덕(有德)신 님 여와지다<br>㉣구스리 바회예 디신<br>구스리 바회예 디신<br>긴힛 그츠리가<br>즈믄  외오곰 녀신<br>즈믄  외오곰 녀신<br>신(信)잇 그츠리가<br>*텰릭: 철릭. 무관이 입던 공복(公服).<br>- 작자 미상, 〈정석가(鄭石歌)〉-";
  var GUBO = "구보는, 약간 자신이 있는 듯싶은 걸음걸이로 전차 선로를 두 번 횡단하여 화신상회 앞으로 간다. 그리고 저도 모를 사이에 그의 발은 백화점 안으로 들어서기조차 하였다. 젊은 내외가, 너댓 살 되어 보이는 아이를 데리고 그곳에 가 승강기를 기다리고 있었다. 이제 그들은 식당으로 가서 그들의 오찬을 즐길 것이다. 흘낏 구보를 본 그들 내외의 눈에는 자기네들의 행복을 자랑하고 싶어하는 마음이 엿보였는지도 모른다. 구보는, 그들을 업신여겨 볼까 하다가, 문득 생각을 고쳐, 그들을 축복하여 주려 하였다. 사실, 4, 5년 이상을 같이 살아왔으면서도, 오히려 새로운 기쁨을 가져 이렇게 거리로 나온 젊은 부부는 구보에게 좀 다른 의미로서의 부러움을 느끼게 하였는지도 모른다. 그들은 분명히 가정을 가졌고, 그리고 그들은 그곳에서 당연히 그들의 행복을 찾을게다.<br><br>승강기가 내려와 서고, 문이 열려지고, 닫혀지고, 그리고 젊은 내외는 수남이나 복동이와 더불어 구보의 시야를 벗어났다.<br><br>구보는 다시 밖으로 나오며, 자기는 어디 가 행복을 찾을까 생각한다. 발 가는 대로, 그는 어느 틈엔가 안전지대에 가서서, 자기의 두 손을 내려다보았다. 한 손의 단장과 또 한 손의 공책과－물론 구보는 거기에서 행복을 찾을 수는 없다. 안전지대 위에, 사람들은 서서 전차를 기다린다. 그들에게, 행복은 알 수 없다. 그러나 그들은 분명히 갈 곳만은 가지고 있었다.<br><br>전차가 왔다. 사람들은 내리고 또 탔다. 구보는 잠깐 머엉하니 그곳에 서 있었다. 그러나 자기와 더불어 그곳에 있던 온갖 사람들이 모두 저 차에 오르는 것을 보았을 때, 그는 저 혼자 그곳에 남아 있는 것에 외로움과 애달픔을 맛본다. 구보는, 움직인 전차에 뛰어올랐다.<br><br>(중략)<br><br>구보는 고독을 느끼고, 사람들 있는 곳으로, 약동하는 무리들이 있는 곳으로, 가고 싶다 생각한다. 그는 눈앞에 경성역을 본다. 그곳에는 마땅히 인생이 있을 게다. 이 낡은 서울의 호흡과 또 감정이 있을 게다. 도회의 소설가는 모름지기 이 도회의 항구와 친하여야 한다. 그러나 물론 그러한 직업 의식은 어떻든 좋았다. 다만 구보는 고독을 삼등 대합실 군중 속에 피할 수 있으면 그만이다. 그러나 오히려 고독은 그곳에 있었다. 구보가 한 옆에 끼여 앉을 수도 없게시리 사람들은 그곳에 빽빽하게 모여 있어도, 그들의 누구에게서도 인간 본연의 온정을 찾을 수는 없었다. 그네들은 거의 옆의 사람에게 한마디 말을 건네는 일도 없이, 오직 자기네들 사무에 바빴고, 그리고 간혹 말을 건네도, 그것은 자기네가 타고 갈 열차의 시각이나 그러한 것에 지나지 않았다. 그네들의 동료가 아닌 사람에게 그네들은 변소에 다녀올 동안의 그네들 짐을 부탁하는 일조차 없었다. 남을 결코 믿지 않는 그네들의 눈은 보기에 딱하고 또 가엾었다.<br><br>구보는 한구석에 가 서서 그의 앞에 앉아 있는 노파를 본다. 그는 뉘 집에 드난을 살다가 이제 늙고 또 쇠잔한 몸을 이끌어 결코 넉넉하지 못한 어느 시골, 딸네 집이라도 찾아가는지 모른다. 이미 굳어 버린 그의 안면 근육은 어떠한 다행한 일에도 펴질 턱 없고, 그리고 그의 몽롱한 두 눈은 비록 그의 딸의 그지없는 효양(孝養)을 가지고도 감동시킬 수 없을지 모른다. 노파 옆에 앉은 중년의 시골 신사는 그의 시골서 조그만 백화점을 경영하고 있을 게다. 그의 점포에는 마땅히 주단포목도 있고, 일용 잡화도 있고, 또 흔히 쓰이는 약품도 갖추어 있을 게다. 그는 이제 그의 옆에 놓인 물품을 들고 자랑스러이 차에 오를 게다. 구보는 그 시골 신사가 노파와의 사이에 되도록 간격을 가지려고 노력하는 것을 발견하고, 그리고 그를 업신여겼다. 만약 그에게 얕은 지혜와 또 약간의 용기를 주면 그는 삼등 승차권을 주머니 속에 간수하고 일, 이등 대합실에 오만하게 자리잡고 앉을 게다.<br><br>문득 구보는 그의 얼굴에서 부종(浮腫)을 발견하고 그의 앞을 떠났다. 신장염. 그뿐 아니라, 구보는 자기 자신의 만성 위확장을 새삼스러이 생각해 내지 않으면 안 되었다. 그러나 구보가 매점 옆에까지 갔었을 때, 그는 그곳에서도 역시 병자를 보지 않으면 안 되었다. 40여 세의 노동자. 전경부(前頸部)의 광범한 팽륭(澎隆). 돌출한 안구. 또 손의 경미한 진동. 분명한 ‘바세도우씨’병. 그것은 누구에게든 결코 깨끗한 느낌을 주지는 못한다. 그의 좌우에는 좌석이 비어 있어도 사람들은 그곳에 앉으려 들지 않는다. 뿐만 아니라, 그에게서 두 칸통 떨어진 곳에 있던 아이 업은 젊은 아낙네가 그의 바스켓 속에서 꺼내다 잘못하여 시멘트 바닥에 떨어뜨린 한 개의 복숭아가, 굴러 병자의 발 앞에까지 왔을 때, 여인은 그것을 쫓아와 집기를 단념하기조차 하였다.<br><br>구보는 이 조그만 사건에 문득, 흥미를 느끼고, 그리고 그의 ‘대학노트’를 펴 들었다. 그러나 그가, 문 옆에 기대어 섰는 캡 쓰고 린네르 즈메에리 양복 입은 사나이의, 그 온갖 사람에게 의혹을 갖는 두 눈을 발견하였을 때, 구보는 또 다시 우울 속에 그곳을 떠나지 않으면 안 된다.<br>- 박태원, &lt;소설가 구보 씨의 일일&gt;-";
  var SI23 = "<strong>&lt;보 기&gt;</strong><br>고향에 고향에 돌아와도<br>그리던 고향은 아니러뇨.<br>산꿩이 알을 품고<br>뻐꾸기 제철에 울건만,<br>마음은 제 고향 지니지 않고<br>머언 항구(港口)로 떠도는 구름.<br>오늘도 뫼 끝에 홀로 오르니<br>흰 점 꽃이 인정스레 웃고,<br>어린 시절에 불던 풀피리 소리 아니 나고<br>메마른 입술에 쓰디쓰다.<br>고향에 고향에 돌아와도<br>그리던 하늘만이 높푸르구나.<br>- 정지용, &lt;고향&gt; -<br><br>넓은 벌 동쪽 끝으로<br>옛이야기 지줄대는 실개천이 휘돌아 나가고,<br>얼룩백이 황소가<br>해설피 금빛 게으른 울음을 우는 곳,<br>－그곳이 차마 꿈엔들 잊힐 리야.<br>질화로에 재가 식어지면<br>비인 밭에 밤바람 소리 말을 달리고<br>엷은 졸음에 겨운 늙으신 아버지가<br>짚베개를 돋아 고이시는 곳,<br>－그곳이 차마 꿈엔들 잊힐 리야.<br>흙에서 자란 내 마음<br>파아란 하늘빛이 그리워<br>함부로 쏜 화살을 찾으려<br>풀섶 이슬에 함초롬 휘적시던 곳,<br>－그곳이 차마 꿈엔들 잊힐 리야.<br>전설(傳說) 바다에 춤추는 밤물결 같은<br>검은 귀밑머리 날리는 어린 누이와<br>아무렇지도 않고 예쁠 것도 없는<br>사철 발 벗은 아내가<br>따가운 햇살을 등에 지고 이삭 줍던 곳,<br>－그곳이 차마 꿈엔들 잊힐 리야.<br>하늘에는 성근 별<br>알 수도 없는 모래성으로 발을 옮기고,<br>서리 까마귀 우지짖고 지나가는 초라한 지붕,<br>흐릿한 불빛에 돌아앉아 도란도란거리는 곳,<br>－그곳이 차마 꿈엔들 잊힐 리야.<br>- 정지용, &lt;향수&gt; -";

  window.__Q_국어_2022 = [
    { num: 1, title: "※ 다음 글을 읽고 물음에 답하시오.[문1∼문3]<br>【문 1】 윗글의 전개 방식에 대한 설명으로 가장 적절하지 않은 것은?", box: P1, opts: ["① 의문문을 활용하여 독자의 궁금증을 유발하고 있다.", "② 특정 현상의 원인을 다양한 차원에서 병렬적으로 제시하고 있다.", "③ 특정 현상을 대략적인 수치 자료를 예로 제시하며 설명하고 있다.", "④ 특정 현상의 역사적 의의를 제시하며 현대사회가 나아가야 할 방향을 제시하고 있다."] },
    { num: 2, title: "※ 다음 글을 읽고 물음에 답하시오.[문1∼문3]<br>【문 2】 윗글을 읽고 난 후, ㉠에 대해 보인 반응으로 가장 적절하지 않은 것은?", box: P1, opts: ["① 갑 : 학습 욕구 차원에서, 인간은 자신의 내적 성장에 대한 욕구가 있기 때문일 거야.", "② 을 : 경제적 차원에서, 산업 기술 수준이 향상됨에 따라 필요한 훈련된 인력을 기르는 역할을 학교가 담당하기 때문일 거야.", "③ 병 : 정치적 차원에서, 국가의 가치관, 언어, 역사의식 등을 국가 구성원에게 가르치는 일이 학교를 통해 이루어지기 때문일 거야.", "④ 정 : 사회적 차원에서, 산업 수준이 더욱 고도화되면서 산업 사회의 과제를 해결하기 위한 기관이 학교이기 때문일 거야."] },
    { num: 3, title: "※ 다음 글을 읽고 물음에 답하시오.[문 3] 윗글의 막스 베버와 &lt;보기&gt;의 A, B의 견해를 비교한 내용으로 가장 적절한 것은?", box: P1 + "<br><br><strong>&lt;보 기&gt;</strong><br>학교 교육이 사회의 평등장치인가에 대해 사회학자 A와 B는 상반된 견해를 가진다. A는 학교가 학생들의 능력에 따라 성적을 주고, 그 성적에 따라 상급학년에 진급시키고 졸업시켜, 상급학교에 진학시키므로 학력은 개인의 능력에 따라 차별화된다고 본다. 또한 높은 학력을 통해 능력을 인정받은 개인은 희소가치가 높은 노동을 제공함으로써 높은 소득을 얻고 계층 상승을 이룰 수 있다고 본다. 반면, B는 상급 학교의 진학은 개인의 능력만을 반영하지 않고 부모의 사회적 지위와 소득의 영향을 받는다고 본다. 또한 학교 교육을 통해 계층 상승을 이룰 수 있는 사람들은 대개 기존부터 중류층 이상이었던 사람들이라고 주장한다. 나아가 상류층일수록 학력이 낮아도 높은 지위에 쉽게 오르는 경향이 있다고 이야기한다.", opts: ["① A와 달리, 막스 베버는 고학력을 취득한 사람이 저학력을 취득한 사람보다 능력이 뛰어나다고 생각한다.", "② B와 달리, 막스 베버는 사회경제적으로 높은 지위를 차지하기 위해서 개인의 학력보다 부모의 지위가 중요하다고 생각한다.", "③ A와 막스 베버는 모두 학력을 통해 높은 계층의 지위를 차지할 수 있다고 생각한다.", "④ B와 막스 베버는 모두 높은 관직에 오르기 위해서는 명문가에서 태어나는 것이 뛰어난 학력을 가지는 것보다 중요하다고 생각한다."] },
    { num: 4, title: "【문 4】 &lt;보기&gt;의 문장에 대한 설명으로 가장 적절하지 않은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>․ 나는 ㉠<u>동생이 산</u> 사탕을 먹었다.<br>․ ㉡<u>철수가 산책했던</u> 공원은 부산에 있다.<br>․ 민경이는 ㉢<u>숙소로 돌아가기를</u> 원한다.<br>․ 지금은 ㉣<u>학교에 가기에</u> 늦은 시간이다.", opts: ["① ㉠은 안은 문장의 목적어를 수식하는 관형절이다.", "② ㉡은 안은 문장의 주어를 수식하는 부사절이다.", "③ ㉢은 조사 '를'과 결합하여 안은 문장의 목적어로 쓰이고 있다.", "④ ㉣은 조사 '에'와 결합하여 안은 문장의 부사어로 쓰이고 있다."] },
    { num: 5, title: "※ 다음 글을 읽고 물음에 답하시오.[문5∼문8]<br>【문 5】 윗글에 대한 설명으로 가장 적절한 것은?", box: P2, opts: ["① 특정 개념이 성립하게 된 배경을 설명한 후, 개념의 역사적 의의를 서술하고 있다.", "② 특정 개념의 장단점을 소개한 후, 단점을 극복하는 방안들을 서술하고 있다.", "③ 특정 개념의 구체적 예를 제시한 후, 예에 해당하는 내용을 상세하게 설명하고 있다.", "④ 특정 개념을 바라보는 다양한 학자들의 견해를 비교하며 절충안을 도출하고 있다."] },
    { num: 6, title: "※ 다음 글을 읽고 물음에 답하시오.[문5∼문8]<br>【문 6】 윗글의 문맥을 고려하여, 윗글의 a, b 부분에 들어갈 단어를 가장 적절하게 추론한 것은?", box: P2 + "<br><br><table class=\"quiz-matrix\" role=\"group\" aria-label=\"선지 표\"><thead><tr><th class=\"qm-cell\"></th><th class=\"qm-cell\">a</th><th class=\"qm-cell\">b</th></tr></thead><tbody><tr data-opt=\"1\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">①</th><td class=\"qm-cell\">비관련</td><td class=\"qm-cell\">확보</td></tr><tr data-opt=\"2\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">②</th><td class=\"qm-cell\">비관련</td><td class=\"qm-cell\">제거</td></tr><tr data-opt=\"3\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">③</th><td class=\"qm-cell\">관련</td><td class=\"qm-cell\">확보</td></tr><tr data-opt=\"4\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">④</th><td class=\"qm-cell\">관련</td><td class=\"qm-cell\">제거</td></tr></tbody></table>", opts: ["① 비관련 / 확보", "② 비관련 / 제거", "③ 관련 / 확보", "④ 관련 / 제거"] },
    { num: 7, title: "※ 다음 글을 읽고 물음에 답하시오.[문5∼문8]<br>【문 7】 윗글에 대한 이해로 가장 적절한 것은?", box: P2, opts: ["① 범위의 경제성에 의하면 한 기업이 제품A, 제품B를 모두 생산하는 것은, 서로 다른 두 기업이 각각 제품A, 제품B를 생산하는 것보다 비효율적이다.", "② 다각화된 기업은 여러 사업부에서 나오는 자금을 통합하여 활용할 수 없다.", "③ 신규 기업은 새로운 인력을 채용하고 교육하는 것에 부담이 있다.", "④ 리처드 러멜트에 의하면, 관련 사업에서 50%의 매출을 올리는 기업은 관련 다각화 기업이다."] },
    { num: 8, title: "※ 다음 글을 읽고 물음에 답하시오.[문5∼문8]<br>【문 8】 밑줄 친 단어 ㉠~㉣의 사전적 의미로 가장 적절하지 않은 것은?", box: P2, opts: ["① ㉠ : 몇 가지 부분이나 요소들을 모아서 일정한 전체를 짜 이룸.", "② ㉡ : 도움이 되도록 이바지함.", "③ ㉢ : 사업 따위를 처음으로 이루어 시작함.", "④ ㉣ : 다른 것보다 나음."] },
    { num: 9, title: "【문 9】 &lt;보기1&gt;을 참고하여 &lt;보기2&gt;의 ㉠~㉣에 대해 설명한 내용으로 가장 적절하지 않은 것은?", box: BOGI1, opts: ["① ㉠은 판정의문문이므로 의문보조사 '가'가 사용되었다.", "② ㉡은 설명의문문이므로 의문보조사 '고'가 사용되었다.", "③ ㉢의 주어는 2인칭 청자이므로 어미 '-ㄴ다'가 사용되었다.", "④ ㉣은 판정의문문이므로 어미 '-뇨'가 사용되었다."] },
    { num: 10, title: "※ 다음 글을 읽고 물음에 답하시오.[문10∼문13]<br>【문 10】 (가)와 (나)의 공통점으로 가장 적절한 것은?", box: POEM, opts: ["① 시적 대상에 대한 원망의 정서가 드러난다.", "② 화자의 생활 터전에 대한 애정이 드러난 부분이 있다.", "③ 임과 이별하고 싶지 않아 하는 화자의 모습이 드러난다.", "④ 불가능한 상황이 일어나야 이별하겠다고 이야기하며 화자의 의지를 드러내고 있다."] },
    { num: 11, title: "※ 다음 글을 읽고 물음에 답하시오.[문10∼문13]<br>【문 11】 (가)의 형식적 측면에 대한 설명으로 가장 적절하지 않은 것은?", box: POEM, opts: ["① 4음보의 전통적인 율격을 지니고 있다.", "② 악률을 맞추기 위한 여음구가 사용되었다.", "③ 설의적 표현을 사용하여 정서를 드러내고 있다.", "④ 음성 상징어를 활용한 후렴구를 사용하여 운율을 형성하고 있다."] },
    { num: 12, title: "※ 다음 글을 읽고 물음에 답하시오.[문10∼문13]<br>【문 12】 ㉠~㉣ 중 그 성격이 가장 다른 하나는?", box: POEM, opts: ["① ㉠", "② ㉡", "③ ㉢", "④ ㉣"] },
    { num: 13, title: "※ 다음 글을 읽고 물음에 답하시오.[문10∼문13]<br>【문 13】 다음 밑줄 친 부분 중에서 (가)의 대동강과 가장 유사한 성격을 지닌 것은?", box: POEM, opts: ["① 살어리 살어리랏다 <u>쳥산(靑山)</u>애 살어리랏다 / 멀위랑 래랑 먹고, <u>쳥산(靑山)</u>애 살어리랏다 / 얄리얄리 얄랑셩 얄라리 얄라", "② <u>수양산(首陽山)</u> 라보며 이제(夷齊)를 한(恨)노라 / 주려 주글진들 채미(採薇)도  것가 / 비록애 푸새엣 거신들 긔 뉘 헤 낫니", "③ <u>추강(秋江)</u>에 밤이 드니 물결이 차노매라 / 낚시 드리우니 고기 아니 무노매라 / 무심(無心)한 달빛만 싣고 빈 배 저어 오노라", "④ 비 갠 둑에 풀빛이 고운데 / 남포에서 임 내며 슬픈 노래 부르네 / <u>대동강</u> 물이야 언제나 마르려나 / 이별 눈물 해마다 푸른 물결 보태나니"] },
    { num: 14, title: "【문 14】 &lt;보기&gt;는 단어의 사전적 정의이다. &lt;보기&gt;를 참고할 때 밑줄 친 부분이 문법적으로 가장 옳지 않은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>-던 「어미」<br>1) 앞말이 관형어 구실을 하게 하고, 과거의 어떤 상태를 나타내는 어미.<br>2) 앞말이 관형어 구실을 하게 하고 어떤 일이 과거에 완료되지 않고 중단되었다는 미완(未完)의 의미를 나타내는 어미.<br>-던지 「어미」<br>막연한 의문이 있는 채로 그것을 뒤 절의 사실과 관련시키는 데 쓰는 연결 어미.<br>-든 「어미」<br>'-든지'의 준말.<br>-든지 「어미」<br>1) 나열된 동작이나 상태, 대상들 중에서 어느 것이든 선택될 수 있음을 나타내는 연결 어미.<br>2) 실제로 일어날 수 있는 여러 가지 중에서 어느 것이 일어나도 뒤 절의 내용이 성립하는 데 아무런 상관이 없음을 나타내는 연결 어미.", opts: ["① 싫든 <u>좋든</u> 이 길로 가는 수밖에 없다.", "② 밥을 먹<u>던지</u> 말던지 네 맘대로 해라.", "③ 어제 같이 봤<u>던</u> 영화는 참 재밌었다.", "④ 집에 가<u>든지</u> 학교에 가<u>든지</u> 해라."] },
    { num: 15, title: "【문 15】 A, B, C에 들어갈 중세국어의 형태를 가장 올바르게 짝지은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>현대국어 관형격조사 '의'에 해당하는 중세국어 관형격조사는 '/의', 'ㅅ'가 있다. 선행체언이 무정물일 때는 'ㅅ'이 쓰이고, 유정물일 때는 모음조화에 따라 '/의'가 쓰인다. 다만 유정물이라도 종교적으로 높은 대상 등 존칭의 대상일 때는 'ㅅ'가 쓰인다.<br>· A 말미 中國에 달아 (나라의 말이 중국과 달라)<br>· B 들 거스디 아니노니 (사람의 뜻을 거스르지 않는데)<br>· 世尊 C 神力으로 외의 샨 사미라 (* 세존의 신통력으로 되게 하신 사람이다.)<br>* 세존: 석가모니의 다른 이름. 세상에서 가장 존귀한 존재라는 뜻이다.<br><br><table class=\"quiz-matrix\" role=\"group\" aria-label=\"선지 표\"><thead><tr><th class=\"qm-cell\"></th><th class=\"qm-cell\">A</th><th class=\"qm-cell\">B</th><th class=\"qm-cell\">C</th></tr></thead><tbody><tr data-opt=\"1\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">①</th><td class=\"qm-cell\">나라</td><td class=\"qm-cell\">사</td><td class=\"qm-cell\">의</td></tr><tr data-opt=\"2\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">②</th><td class=\"qm-cell\">나라의</td><td class=\"qm-cell\">사믜</td><td class=\"qm-cell\">ㅅ</td></tr><tr data-opt=\"3\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">③</th><td class=\"qm-cell\">나랏</td><td class=\"qm-cell\">사</td><td class=\"qm-cell\">ㅅ</td></tr><tr data-opt=\"4\" tabindex=\"0\"><th class=\"qm-cell\" scope=\"row\">④</th><td class=\"qm-cell\">나랏</td><td class=\"qm-cell\">사믜</td><td class=\"qm-cell\">ㅅ</td></tr></tbody></table>", opts: ["① 나라 / 사 / 의", "② 나라의 / 사믜 / ㅅ", "③ 나랏 / 사 / ㅅ", "④ 나랏 / 사믜 / ㅅ"] },
    { num: 16, title: "【문 16】 [A]와 [B]에서 일어난 음운 변동의 공통점으로 가장 적절한 것은?", box: "[A] 복면[봉면], 받는[반는], 잡목[잠목]<br>[B] 난로[날로], 권리[궐리], 신라[실라]", opts: ["① 앞에 오는 자음의 조음 위치에 동화되는 음운 변동이다.", "② 앞에 오는 자음의 조음 방법에 동화되는 음운 변동이다.", "③ 뒤에 오는 자음의 조음 위치에 동화되는 음운 변동이다.", "④ 뒤에 오는 자음의 조음 방법에 동화되는 음운 변동이다."] },
    { num: 17, title: "【문 17】 다음 ㄱ~ㄹ을 통해 인용절에 대해 탐구한 내용으로 가장 적절하지 않은 것은?", box: "ㄱ. 성민이 승아에게 “밥을 먹거라”라고 말했다. / 성민이 승아에게 밥을 먹으라고 말했다.<br>ㄴ. 성민은 “나는 승아를 만나고 싶다”라고 말했다. / 성민은 자기가 승아를 만나고 싶다고 말했다.<br>ㄷ. 성민은 승아에게 “먼저 들어갑니다”라고 말했다. / 성민은 승아에게 먼저 들어간다고 말했다.<br>ㄹ. 성민은 어제 “오늘 떠나고 싶어”라고 말했다. / 성민은 어제 떠나고 싶다고 말했다.", opts: ["① ㄱ을 통해 직접인용절에서 사용된 명령형 종결 어미가 간접인용절에서는 다른 형태로 나타남을 알 수 있다.", "② ㄴ을 통해 직접인용절에 사용된 인칭대명사는 간접인용절에서 지시대명사로 달라짐을 알 수 있다.", "③ ㄷ을 통해 직접인용절에서 사용된 상대 높임 표현이 간접인용절에서는 나타나지 않음을 알 수 있다.", "④ ㄹ을 통해 직접인용절에서 사용된 시간 표현이 간접인용절에서 해당 문장을 발화하는 시점을 기준으로 달라짐을 알 수 있다."] },
    { num: 18, title: "【문 18】 다음 문장에 대한 설명으로 가장 적절하지 않은 것은?", box: "눈이 녹으면 남은 발자국 자리마다 꽃이 피리니.", opts: ["① 자립형태소는 5개이다.", "② 의존형태소는 9개이다.", "③ 실질형태소는 8개이다.", "④ 7개의 어절, 19개의 음절로 이루어진 문장이다."] },
    { num: 19, title: "【문 19】 &lt;보기&gt;의 ㉠~㉣에 대한 설명으로 가장 적절하지 않은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>음운의 변동은 한 음운이 다른 음운으로 바뀌는 교체, 한 음운이 없어지는 탈락, 새로운 음운이 생기는 첨가, 두 음운이 하나의 음운으로 합쳐지는 축약으로 구분된다. 한 단어가 발음될 때 이 네 가지 변동 중 둘 이상이 나타나는 경우도 있고 하나의 음운이 두 번 이상의 음운 변동을 겪기도 한다.<br>㉠ 꽃잎[꼰닙] ㉡ 맏며느리[만며느리]<br>㉢ 닫혔다[다쳗따] ㉣ 넓죽하다[넙쭈카다]", opts: ["① ㉠∼㉣은 모두 음운이 교체되는 현상이 일어난다.", "② ㉠과 ㉡에서는 공통적으로 음운의 첨가가 일어난다.", "③ ㉢에서는 두 개의 음운이 하나로 축약되는 현상이 일어난다.", "④ ㉣에서는 음운의 탈락과 축약이 일어난다."] },
    { num: 20, title: "※ 다음 글을 읽고 물음에 답하시오.[문20∼문22]<br>【문 20】 윗글에 대한 설명으로 가장 적절한 것은?", box: GUBO, opts: ["① 주인공의 행동을 우스꽝스럽게 묘사하며 조롱하고 있다.", "② 특정 인물의 내면 심리를 중심으로 이야기가 전개되고 있다.", "③ 인물 간의 갈등을 부각하여 주제의식을 선명하게 드러내고 있다.", "④ 대화 장면을 자세하고 빈번하게 제시하여 인물들의 성격을 직접적으로 제시하고 있다."] },
    { num: 21, title: "※ 다음 글을 읽고 물음에 답하시오.[문20∼문22]<br>【문 21】 윗글에 대한 이해로 가장 적절한 것은?", box: GUBO, opts: ["① 구보는 ‘노파’의 가난하고 고된 삶을 상상해 보며, 그녀의 생기 없는 외양에 대해 생각한다.", "② 구보는 ‘중년의 시골 신사’가 삼등 승차권을 가지고 이등 대합실에 자리잡고 있는 모습을 목격하고 그를 업신여기고 있다.", "③ 구보는 만성 위확장을 앓고 있는 ‘40여 세의 노동자’가 불결한 느낌을 준다고 생각하지만 그의 곁에 가서 앉는다.", "④ 구보는 ‘양복 입은 사나이’가 온갖 사람을 불신하는 모습을 목격하고 분노를 느낀다."] },
    { num: 22, title: "【문 22】 &lt;보기&gt;를 참고하여 윗글을 감상한 내용으로 가장 적절하지 않은 것은?", box: GUBO + "<br><br><strong>&lt;보 기&gt;</strong><br>&lt;소설가 구보 씨의 일일&gt;은 1930년대 무력한 지식인인 소설가 구보의 내면의식과 그의 눈에 비친 경성의 일상을 그려내고 있다. 경성역, 화신상회(백화점), 안전지대, 전차 등 근대화가 진행되며 나타난 경성의 새로운 풍경들은 구보의 시선에 포착된다.", opts: ["① 화신상회에서 구보는 행복해 보이는 가족을 바라보며 부러움을 느끼다가 그들을 업신여기려 한다.", "② 발 가는 대로 걸어가 안전지대에 도착하는 구보의 모습으로 보아, 구보는 목표나 방향이 없는 무력한 지식인의 모습을 드러낸다고 이해할 수 있다.", "③ 구보가 움직인 전차에 뛰어오른 이유는 안전지대에 혼자 남는 것에 외로움을 느꼈기 때문이다.", "④ 구보가 경성역으로 향한 이유는 사람들 사이에서 고독을 피하기 위해서이다."] },
    { num: 23, title: "※ &lt;보기&gt;와 다음 시를 읽고 물음에 답하시오.[문23]<br>【문 23】 위의 시와 &lt;보기&gt;를 비교 감상한 내용으로 가장 적절한 것은?", box: SI23, opts: ["① 위의 시와 &lt;보기&gt; 모두 과거의 추억을 잃어버린 현실을 씁쓸히 드러내고 있다.", "② &lt;보기&gt;와 달리 위의 시는 고향과의 거리감, 단절감을 드러내고 있다.", "③ 위의 시와 &lt;보기&gt; 모두 자연물에 인격을 부여하여 대상을 형상화하고 있다.", "④ &lt;보기&gt;와 달리 위의 시는 다양한 감각적 심상을 통해 화자의 정서를 드러내고 있다."] },
    { num: 24, title: "【문 24】 &lt;보기&gt;를 바탕으로 아래 ㉠~㉢을 분석한 내용으로 가장 적절하지 않은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>문장 성분은 문장의 주된 골격을 이루는 주성분, 주로 주성분의 내용을 수식하는 부속 성분, 다른 문장 성분과 관계를 맺지 않는 독립 성분으로 나누어진다. 주성분에는 주어, 서술어, 목적어, 보어가 있고, 부속 성분에는 부사어, 관형어가 있으며, 독립 성분에는 독립어가 있다.<br>㉠ 아이가 작은 침대에서 예쁘게 잔다.<br>㉡ 그는 친구의 딸을 며느리로 삼았다.<br>㉢ 앗, 영희가 뜨거운 물을 엎질렀구나!", opts: ["① ㉠∼㉢은 모두 관형어가 존재한다.", "② ㉠∼㉢의 주성분의 개수가 일치한다.", "③ ㉠의 부속성분의 개수는 ㉡, ㉢보다 많다.", "④ ㉡은 ㉠과 달리 필수적 부사어가 존재한다."] },
    { num: 25, title: "【문 25】 &lt;보기&gt;는 이어진 문장과 안은 문장에 대해 정리한 것이다. 탐구의 결과로 가장 적절하지 않은 것은?", box: "<strong>&lt;보 기&gt;</strong><br>●이어진 문장 : 둘 이상의 홑문장이 대등하거나 종속적으로 이어진 문장<br>ㄱ. 동생은 과일은 좋아하지만, 야채는 싫어한다.<br>동생은 야채는 싫어하지만, 과일은 좋아한다.<br>ㄴ. 철수가 오면 그들은 출발할 것이다.<br>그들이 출발하면 철수가 올 것이다.<br>●안은 문장 : 홑문장을 전체 문장의 한 성분으로 안고 있는 문장<br>ㄷ. 언니는 <u>그 아이가 학생임을</u> 알았다.<br>ㄹ. <u>책을 읽던</u> 영수가 수지에게 다가왔다.<br>※ ㄷ과 ㄹ의 밑줄 친 부분은 안긴 문장임.", opts: ["① 이어진 문장은 두 문장이 ‘대조’나 ‘조건’의 의미 관계로 연결되기도 하는군.", "② 이어진 문장은 앞뒤 문장의 순서가 바뀌어도 동일한 의미를 나타내는군.", "③ 안긴 문장은 안은 문장에서 명사처럼 쓰이거나 명사를 꾸미는 등 다양한 역할을 하는군.", "④ 안긴 문장과 안은 문장의 주어는 같을 수도 있고 서로 다를 수도 있군."] }
  ];
})();
    </script>
    <script>
/* 2022 법원 9급 등기사무직렬 ①책형 — 한국사 25문 (문제지 본문과 동일. 문 16: images 4장 + opts ①~④만 이면 HTML에서 2×2 그림 선지로 처리) */
window.__Q_한국사_2022 = [
  { num: 1, img: "quiz_images/2022_hist/hist_2022_q01.png", imgAlt: "○○왕조 계보도", title: "【문 1】(가) 시기에 있었던 사실로 가장 옳은 것은?", box: "&lt;○○ 왕조 계보도&gt;", opts: ["① 서경 유수 조위총이 난을 일으켰다.", "② 정동행성 이문소가 내정을 간섭하였다.", "③ 홍건적의 침입으로 왕이 복주로 피신하였다.", "④ 삼별초가 진도와 제주도에서 항쟁을 전개하였다."] },
  { num: 2, title: "【문 2】밑줄 친 ‘이 기구’에 대한 설명으로 가장 옳지 않은 것은?", box: "• 앞서 <u>이 기구</u>의 사람들이 향중(鄕中)에서 권위를 남용하여 불의한 짓을 행하니, 그 폐단이 많았습니다. 그래서 선왕께서 폐지하였던 것입니다. 간사한 아전을 견제하고 풍속을 바로잡는 것은 수령이 해야 할 일인데, 만약 모두 <u>이 기구</u>에 위임한다면 수령은 할 일이 없지 않겠습니까?<br>• 전하께서 다시 <u>이 기구</u>를 세우고 좌수와 별감을 두도록 하였는데, 나이가 많고 덕망이 높은 자를 추대하여 좌수로 일컫고, 그 다음으로 별감이라 하여 한 고을을 규찰하고 관리하게 하였다.<br>- 『성종실록』 -", opts: ["① 경재소를 통해 중앙의 통제를 받았다.", "② 향촌 사회의 풍속을 교화하는 데 기여하였다.", "③ 수령을 보좌하고 향리를 감찰하는 역할을 하였다.", "④ 전통적 공동 조직에 유교 윤리를 가미하여 만들었다."] },
  { num: 3, title: "【문 3】밑줄 친 ‘왕’에 대한 설명으로 가장 옳은 것은?", box: "이때에 이르러 <u>왕</u> 또한 불교를 일으키려고 하였으나, 여러 신하들이 믿지 않고 이런저런 불평을 많이 하였으므로 <u>왕</u>이 근심하였다. …… 이차돈이 왕에게 아뢰기를, “바라건대 하찮은 신의 목을 베어 여러 사람들의 논의를 진정시키십시오.”라고 하였다.<br>-『삼국사기』-", opts: ["① 이사부를 파견하여 우산국을 복속시켰다.", "② 광개토 대왕의 지원으로 왜군을 격파하였다.", "③ 대가야를 정복하여 가야 연맹을 해체시켰다.", "④ 상대등을 설치하여 정치 조직을 강화하였다."] },
  { num: 4, title: "【문 4】다음 군대가 창설된 시기를 연표에서 옳게 고른 것은?", box: "개항 후 국방을 강화하고 근대화하기 위하여 윤웅렬이 중심이 되어 5군영으로부터 80명을 선발하여 별기군을 창설하였다. 또한 서울의 일본 공사관에 근무하는 공병소위 호리모토를 교관으로 초빙하였다.<br><br>통리기무아문 설치 (가) — 기기창 설치 (나) — 군국기무처 설치 (다) — 원수부 설치 (라) — 통감부 설치", opts: ["① (가)", "② (나)", "③ (다)", "④ (라)"] },
  { num: 5, title: "【문 5】(가), (나) 사이 시기에 있었던 사실로 가장 옳은 것은?", box: "(가) 남과 북은 상대방에 대하여 무력을 사용하지 않으며 상대방을 무력으로 침략하지 아니한다. …… 민족 전체의 복리향상을 도모하기 위하여 자원의 공동개발, 민족 내부 교류로서의 물자교류, 합작투자 등 경제교류와 협력을 실시한다.<br><br>(나) 남과 북은 나라의 통일을 위한 남측의 연합제 안과 북측의 낮은 단계의 연방제 안이 서로 공통성이 있다고 인정하고 앞으로 이 방향에서 통일을 지향시켜 나가기로 하였다.", opts: ["① 남북조절위원회가 설치되었다.", "② 금강산 관광 사업이 시작되었다.", "③ 제2차 남북 정상 회담이 개최되었다.", "④ 남북 이산가족 상봉이 최초로 이루어졌다."] },
  { num: 6, title: "【문 6】(가)∼(라) 제도를 시행된 순서대로 바르게 나열한 것은?", box: "(가) 그 사람의 성품과 행동의 선악, 공로의 크고 작음을 참작하여 역분전을 차등 있게 주었다.<br>(나) 문무의 백관으로부터 부병(府兵)과 한인(閑人)에 이르기까지 과(科)에 따라 받지 않은 자가 없었으며, 또한 과에 따라 땔나무를 베어낼 땅도 지급하였다.<br>(다) 경기는 사방의 근본이니 마땅히 과전을 설치하여 사대부를 우대한다. 무릇 경성에 거주하여 왕실을 시위(侍衛)하는 자는 직위의 고하에 따라 과전을 받는다.<br>(라) 경상도․전라도․충청도는 상등, 경기도․강원도․황해도 3도는 중등, 함길도․평안도는 하등으로 삼으며 …… 각 도의 등급과 토지 품질의 등급으로써 수세하는 수량을 정한다.", opts: ["① (가)-(나)-(다)-(라)", "② (가)-(나)-(라)-(다)", "③ (나)-(가)-(다)-(라)", "④ (나)-(다)-(라)-(가)"] },
  { num: 7, title: "【문 7】(가), (나) 격문이 발표된 사이의 시기에 있었던 사실로 옳은 것을 &lt;보기&gt;에서 모두 고른 것은?", box: "(가) 우리가 의로운 깃발을 들어 이곳에 이름은 그 뜻이 결코 다른 데 있지 아니하고 창생을 도탄 속에서 건지고 국가를 반석 위에 두고자 함이다. 안으로는 양반과 탐학한 관리의 목을 베고 밖으로는 횡포한 강적의 무리를 내몰고자 함이다.<br><br>(나) 일본 오랑캐가 분란을 야기하고 군대를 출동하여 우리 임금님을 핍박하고 우리 백성들을 뒤흔들어 놓았으니 어찌 차마 말할 수 있겠습니까. …… 지금 조정의 대신들은 망령되이 자신의 몸만 보전하고자 위로는 임금님을 협박하고 아래로는 백성들을 속이며 일본 오랑캐와 내통하여 삼남 백성들의 원망을 샀습니다.<br><br>&lt;보 기&gt;<br>ㄱ. 조선 정부가 개혁 기구인 교정청을 설치하였다.<br>ㄴ. 동학 농민군과 관군이 전주 화약을 체결하였다.<br>ㄷ. 조선 정부가 조병갑을 파면하고 박원명을 고부 군수로 임명하였다.<br>ㄹ. 동학교도들이 전라도 삼례에서 교조 신원을 요구하는 집회를 벌였다.", opts: ["① ㄱ, ㄴ", "② ㄱ, ㄹ", "③ ㄴ, ㄷ", "④ ㄷ, ㄹ"] },
  { num: 8, title: "【문 8】밑줄 친 ‘그’의 대한 설명으로 옳은 것을 &lt;보기&gt;에서 모두 고른 것은?", box: "참찬문하부사 하륜 등이 청하였다. “정몽주의 난에 만일 <u>그</u>가 없었다면, 큰일이 거의 이루어지지 못하였을 것이고, 정도전의 난에 만일 <u>그</u>가 없었다면, 또한 어찌 오늘이 있었겠습니까? …… 청하건대, <u>그</u>를 세워 세자를 삼으소서.” 임금이 말하기를, “경 등의 말이 옳다.”하고, 드디어 도승지에게 명하여 도당에 전지하였다. “…… 나의 동복(同腹) 아우인 <u>그</u>는 개국하는 초에 큰 공로가 있었고, 또 우리 형제 4, 5인이 성명(性命)을 보전한 것이 모두 <u>그</u>의 공이었다. 이제 명하여 세자를 삼고, 또 내외의 여러 군사를 도독하게 한다.”<br><br>&lt;보 기&gt;<br>ㄱ. 영정법을 도입하였다.<br>ㄴ. 호패법을 시행하였다.<br>ㄷ. 경국대전을 편찬하였다.<br>ㄹ. 6조 직계제를 실시하였다.", opts: ["① ㄱ, ㄴ", "② ㄱ, ㄷ", "③ ㄴ, ㄹ", "④ ㄷ, ㄹ"] },
  { num: 9, title: "【문 9】밑줄 친 ‘왕’의 재위 기간에 있었던 사실로 가장 옳은 것은?", box: "<u>왕</u>은 윤관이 이끄는 별무반을 파견하여 여진을 정벌한 후 동북쪽에 9개의 성을 쌓아 방어하도록 하였다.", opts: ["① 광덕, 준풍이라는 연호를 사용하였다.", "② 최승로가 시무 28조의 개혁안을 제시하였다.", "③ 양현고를 설치하여 관학을 진흥시키고자 하였다.", "④ 의천 등의 건의를 받아들여 주전도감을 설치하였다."] },
  { num: 10, img: "quiz_images/2022_hist/hist_2022_q10.png", imgAlt: "심곡서원 사진", title: "【문 10】밑줄 친 ‘개혁’의 사례로 가장 옳은 것은?", box: "사진 속 건물은 조광조의 학문과 덕행을 추모하기 위해 설립된 심곡서원이다. 그는 사림의 여론을 바탕으로 왕도 정치를 실현하기 위한 <u>개혁</u>을 추진하였으나 훈구 대신들의 반발로 사사되었다. 그러나 선조 때 사림이 정치 주도권을 장악하면서 신원되었고, 그를 추모하는 서원이 여러 곳에 설립되었다.", opts: ["① 현량과 실시", "② 비변사 폐지", "③ 9재 학당 설립", "④ 삼정이정청 설치"] },
  { num: 11, title: "【문 11】밑줄 친 ‘왕’의 재위 시기에 있었던 사실로 옳은 것을 &lt;보기&gt;에서 모두 고른 것은?", box: "주전도감에서 <u>왕</u>에게 아뢰기를 “나라의 백성이 돈을 사용하는 것의 유리함을 이해하고 그것을 편리하다고 생각하게 되었으니 이 사실을 종묘에 고하십시오.”라고 하였다. 이 해에 또 은병도 만들어 화폐로 사용하였는데, 그 제도는 은 한 근으로 만들되 우리나라의 지형을 따서 만들었고, 민간에서는 활구라고 불렀다.<br><br>&lt;보 기&gt;<br>ㄱ. 해동통보가 발행되었다.<br>ㄴ. 의천이 화폐 주조를 건의하였다.<br>ㄷ. 원의 화폐인 지원보초가 유통되었다.<br>ㄹ. 저화라고 불린 지폐가 제작되어 사용되었다.", opts: ["① ㄱ, ㄴ", "② ㄱ, ㄷ", "③ ㄴ, ㄹ", "④ ㄷ, ㄹ"] },
  { num: 12, title: "【문 12】자료에 나타난 운동에 대한 설명으로 가장 옳은 것은?", box: "진주성 내 동포들이 궐기하여 형평사라는 단체를 조직하여 계급 타파 운동을 개시할 것이라고 한다. …… 어떤 자는 고기를 먹으면서 존귀한 대우를 받고, 어떤 자는 고기를 제공하면서 비천한 대우를 받는다. 이는 공정한 천리(天理)에 따를 수 없는 일이다.", opts: ["① 백정에 대한 차별 철폐를 요구하였다.", "② 공사 노비 제도가 폐지되는 결과를 가져왔다.", "③ 향ㆍ부곡ㆍ소를 일반 군현으로 승격할 것을 주장하였다.", "④ 평안도 지역에 대한 차별과 지배층의 수탈에 항거하였다."] },
  { num: 13, title: "【문 13】자료를 통해 알 수 있는 전쟁의 영향으로 가장 옳은 것은?", box: "건주(建州)의 여진족이 왜적을 무찌르는 데 2만 명의 병력을 지원하겠다고 하자, 명군 장수 형군문이 허락하려 하였다. 그러나 명 사신 양포정은 만약 이를 허락한다면 명과 조선의 병력, 조선의 산천 형세를 여진족이 알게 될 수 있다고 하여 거절하였다.", opts: ["① 4군 6진이 개척되었다.", "② 일본의 도자기 문화가 발달하였다.", "③ 부산포, 제포, 염포에 왜관이 설치되었다.", "④ 황룡사 9층 목탑 등 문화재가 소실되었다."] },
  { num: 14, title: "【문 14】(가), (나) 시기 사이에 있었던 사실로 가장 옳은 것은?", box: "(가) 왕 41년 겨울 10월, 백제왕이 군사 3만 명을 거느리고 평양성을 공격하였다. 왕이 군사를 이끌고 방어하다가 화살에 맞았다. 23일에 왕이 죽었다. 고국 언덕에 장사 지냈다.<br>-『삼국사기』, 고구려본기 -<br><br>(나) 왕 32년 가을 7월, 왕이 신라를 습격하기 위하여 직접 보병과 기병 50명을 거느리고 밤에 구천에 이르렀는데, 신라의 복병이 나타나 그들과 싸우다가 왕이 난병들에게 살해되었다. 시호를 성이라 하였다.<br>-『삼국사기』, 백제본기 -", opts: ["① 수가 고구려를 침입하였다.", "② 고구려가 평양으로 천도하였다.", "③ 백제가 나당 연합군의 공격을 받았다.", "④ 당이 매소성 전투에서 신라에 패하였다."] },
  { num: 15, title: "【문 15】밑줄 친 ‘이들’에 대한 설명으로 가장 옳은 것은?", box: "<u>이들</u>의 첫 벼슬은 후단사이며, 두 번째 오르면 병사(兵史)ㆍ창사(倉史)가 되고, 세 번째 오르면 주ㆍ부ㆍ군ㆍ현의 사(史)가 되며, 네 번째 오르면 부병정(副兵正)ㆍ부창정(副倉正)이 되며, 다섯 번째 오르면 부호정(副戶正)이 되고, 여섯 번째 오르면 호정이 되며, 일곱 번째 오르면 병정ㆍ창정이 되고, 여덟 번째 오르면 부호장이 되고, 아홉 번째 오르면 호장(戶長)이 된다.<br>- 『고려사』 -", opts: ["① 자손이 음서의 혜택을 받았다.", "② 속현의 조세와 공물의 징수, 노역 징발 등을 담당하였다.", "③ 수군, 조례, 역졸, 조졸 등으로 칠반천역이라고도 불렸다.", "④ 수령의 행정 실무를 보좌하는 세습적인 아전으로 활동하였다."] },
  { num: 16, images: ["quiz_images/2022_hist/hist_2022_q16_1.png", "quiz_images/2022_hist/hist_2022_q16_2.png", "quiz_images/2022_hist/hist_2022_q16_3.png", "quiz_images/2022_hist/hist_2022_q16_4.png"], imgAlt: "종교·문화유산 자료", title: "【문 16】(가) 종교가 반영된 문화유산의 사례로 가장 적절한 것은?", box: "불로장생과 신선이 되기를 추구하는 (가) 은/는 삼국에 전래되어 귀족 사회를 중심으로 유행했으며 예술에도 많은 영향을 주었다. 7세기 고구려의 연개소문은 귀족과 연결된 불교 세력을 억누르기 위해 (가) 을/를 장려하는 정책을 펼쳤다.", opts: ["①", "②", "③", "④"] },
  { num: 17, title: "【문 17】(가) 붕당에 대한 설명으로 옳은 것만을 &lt;보기&gt;에서 모두 고른 것은?", box: "(가) 은/는 반정을 주도하여 정권을 잡은 이후 훈련도감을 비롯하여 새로 설치된 어영청, 총융청, 수어청의 병권을 장악하여 권력 유지의 기반으로 삼았다.<br><br>&lt;보 기&gt;<br>ㄱ. 북벌론을 주장하였다.<br>ㄴ. 인목대비의 폐위를 주장하였다.<br>ㄷ. 조식 학파를 중심으로 형성되었다.<br>ㄹ. 예송 논쟁으로 남인과 대립하였다.", opts: ["① ㄱ, ㄴ", "② ㄱ, ㄹ", "③ ㄴ, ㄷ", "④ ㄷ, ㄹ"] },
  { num: 18, title: "【문 18】(가)～(라) 사건이 일어난 순서대로 바르게 나열된 것은?", box: "(가) 운요호가 강화도의 초지진을 포격하고 군대를 영종도에 상륙시켜 살인과 약탈을 자행하였다.<br>(나) 독일 상인 오페르트가 덕산군에 상륙하여 남연군의 무덤을 도굴하다가 실패하고 돌아갔다.<br>(다) 미군이 강화도의 초지진을 함락하고 광성보를 공격하였다.<br>(라) 프랑스군이 강화도의 주요 시설을 불태우고 외규장각 도서를 약탈하였다.", opts: ["① (가)-(나)-(라)-(다)", "② (나)-(라)-(가)-(다)", "③ (다)-(나)-(가)-(라)", "④ (라)-(나)-(다)-(가)"] },
  { num: 19, title: "【문 19】(가) 국가에 대한 설명으로 가장 옳은 것은?", box: "(가) 에서는 본래 소노부에서 왕이 나왔으나 점점 미약해져서 지금은 계루부에서 왕위를 차지하고 있다. 절노부는 대대로 왕실과 혼인을 하였으므로 그 대인은 고추가(古鄒加)의 칭호를 더하였다. 모든 대가(大加)들은 스스로 사자․조의․선인을 두었는데, 그 명단을 모두 왕에게 보고하여야 한다. …… 감옥은 없고 범죄자가 있으면 제가들이 모여서 평의하여 사형에 처하고 처자는 몰수하여 노비로 삼는다.<br>- 『삼국지』, 위서 동이전 -", opts: ["① 혼인 풍속으로 서옥제가 있었다.", "② 신성 지역인 소도가 존재하였다.", "③ 영고라고 하는 제천 행사를 개최하였다.", "④ 읍락의 경계를 중시하여 책화라는 풍습이 있었다."] },
  { num: 20, title: "【문 20】자료에 나타난 민족 운동에 대한 설명으로 가장 옳은 것은?", box: "동대문 밖에서 다시 한 번 일대 시위 운동이 일어났다. 이날은 태황제의 인산날이었으므로 망곡하러 모인 군중이 수십 만이었다. 인산례(因山禮)가 끝나고 융희제(순종)와 두 분의 친왕 이하 여러 관료와 궁속들이 돌아오다가 청량리에 이르렀다. 이때 곡 소리와 만세 소리가 일시에 폭발하여 천지가 진동하였다.", opts: ["① 신간회의 후원으로 확산되었다.", "② 대한민국 임시 정부 수립에 영향을 주었다.", "③ 준비 과정에서 천도교와 조선 공산당 등이 연대하였다.", "④ 한국인 학생과 일본인 학생 사이의 충돌에서 비롯되었다."] },
  { num: 21, title: "【문 21】(가), (나) 국왕에 대한 설명으로 가장 옳은 것은?", box: "• (가) 은/는 붕당의 이익을 대변하던 이조 전랑의 후임자 천거권과 3사 관리 선발 관행을 혁파하고, 탕평 의지를 내세우기 위해 성균관 앞에 탕평비를 세웠다.<br>• (나) 은/는 초계문신제를 실시하여 개혁 세력을 육성하였으며, 통공 정책을 실시하여 육의전을 제외한 시전의 금난전권을 폐지하였다.", opts: ["① (가) - 장용영을 설치하여 군사권을 장악하였다.", "② (가) - 조선과 청의 국경을 정하는 백두산정계비를 세웠다.", "③ (나) - 대전통편을 편찬하여 법령을 정비하였다.", "④ (나) - 삼정의 문란을 개혁하기 위해 삼정이정청을 설치하였다."] },
  { num: 22, title: "【문 22】다음 사실을 시기 순으로 바르게 나열한 것은?", box: "(가) 강희맹이 경기 지역의 농사 경험을 토대로 『금양잡록』을 편찬하였다.<br>(나) 신속이 벼농사 중심의 수전 농법을 소개한 『농가집성』을 편찬하였다.<br>(다) 이암이 중국 화북 지역의 농사법을 반영한 『농상집요』를 도입하였다.<br>(라) 정초, 변효문 등이 왕명에 의해 우리나라 풍토에 맞는 농법을 정리한 『농사직설』을 편찬하였다.", opts: ["① (가)-(다)-(나)-(라)", "② (나)-(다)-(라)-(가)", "③ (다)-(라)-(가)-(나)", "④ (다)-(라)-(나)-(가)"] },
  { num: 23, title: "【문 23】밑줄 친 ‘이 책’에 대한 설명으로 가장 옳은 것은?", box: "<u>이 책</u>은 보각국사 일연의 저서로 왕력(王歷)․기이(紀異)․흥법(興法)․탑상(塔像)․의해(義解)․신주(神呪)․감통(感通)․피은(避隱)․효선(孝善) 등 9편목으로 구성되어 있다. 여러 고대 국가의 역사, 불교 수용 과정, 탑과 불상, 고승들의 전기, 효도와 선행 이야기 등 불교사와 관련된 일화를 중심으로 서술한 것이 특징이다.", opts: ["① 기전체 형식으로 서술되었다.", "② 현존하는 가장 오래된 역사서이다.", "③ 단군의 건국 이야기가 수록되었다.", "④ 대의명분을 중시하는 성리학적 사관을 반영하였다."] },
  { num: 24, title: "【문 24】(가) 인물에 대한 설명으로 가장 옳은 것은?", box: "• 황보인, 김종서 등이 역모를 품고 몰래 안평 대군과 연결하고, 환관들과 은밀히 내통하여 날짜를 정하여 반란을 꾀하고자 하였다. 이에 (가) 와 정인지, 한확, 박종우, 한명회 등이 그 기미를 밝혀 그들을 제거하였다.<br>• (가) 이/가 명하기를, “집현전을 없애고, 경연을 정지하며, 거기에 소장하였던 서책은 모두 예문관에서 관장하게 하라.”라고 하였다.", opts: ["① 전민변정도감을 설치하였다.", "② 석보상절을 한글로 번역하여 편찬하였다.", "③ 불교 종파를 선ㆍ교 양종으로 병합하였다.", "④ 정여립 모반 사건을 계기로 기축옥사를 일으켰다."] },
  { num: 25, images: ["quiz_images/2022_hist/hist_2022_q25_1.png", "quiz_images/2022_hist/hist_2022_q25_2.png"], imgAlt: "유물·문화 자료", title: "【문 25】(가) 나라에 대한 설명으로 가장 옳은 것은?", box: "(가) 의 문화 및 세력 범위를 추정할 수 있는 유물들", opts: ["① 상, 대부, 장군 등의 관직을 두었다.", "② 읍군, 삼로 등이 하호를 통치하였다.", "③ 계루부 출신의 왕이 5부의 대가들과 함께 통치하였다.", "④ 사람이 죽으면 가매장한 다음 뼈만 추려 목곽에 안치하였다."] }
];
    </script>
    <script>
/* 2022 법원 9급 등기사무직렬 ①책형 — 영어 25문 (문제지 본문과 동일) */
window.__Q_영어_2022 = [
  { num: 1, title: "【문 1】(A), (B), (C)의 각 네모 안에서 어법에 맞는 표현으로 가장 적절한 것은?", box: "The selection of the appropriate protective clothing for any job or task (A) is / are usually dictated by an analysis or assessment of the hazards presented. The expected activities of the wearer as well as the frequency and types of exposure, are typical variables that input into this determination. For example, a firefighter is exposed to a variety of burning materials. Specialized multilayer fabric systems are thus used (B) to meet / meeting the *thermal challenges presented. This results in protective gear that is usually fairly heavy and essentially provides the highest levels of protection against any fire situation. In contrast, an industrial worker who has to work in areas (C) where / which the possibility of a flash fire exists would have a very different set of hazards and requirements. In many cases, a flame-resistant coverall worn over cotton work clothes adequately addresses the hazard.<br><br>* thermal : 열의", opts: ["① is / to meet / where", "② is / meeting / which", "③ are / meeting / where", "④ are / to meet / which"] },
  { num: 2, title: "【문 2】다음 글의 내용을 한 문장으로 요약하고자 한다. 빈칸 (A), (B)에 들어갈 말로 가장 적절한 것은?", box: "In India, approximately 360 million people—one-third of the population—live in or very close to the forests. More than half of these people live below the official poverty line, and consequently they depend crucially on the resources they obtain from the forests. The Indian government now runs programs aimed at improving their lot by involving them in the commercial management of their forests, in this way allowing them to continue to obtain the food and materials they need, but at the same time to sell forest produce. If the programs succeed, forest dwellers will be more prosperous, but they will be able to preserve their traditional way of life and culture, and the forest will be managed sustainably, so the wildlife is not depleted.<br><br>⇒ The Indian government is trying to (A) the lives of the poor who live near forests without (B) the forests.", opts: ["① improve / ruining", "② control / preserving", "③ improve / limiting", "④ control / enlarging"] },
  { num: 3, title: "【문 3】다음 글의 내용을 한 문장으로 요약하고자 한다. 빈칸 (A), (B)에 들어갈 말로 가장 적절한 것은?", box: "In the absence of facial cues or touch during pandemic, there is a greater need to focus on other aspects of conversation, including more emphasis on tone and inflection, slowing the speed, and increasing loudness without sounding annoying. Many *nuances of the spoken word are easily missed without facial expression, so eye contact will assume an even greater importance. Some hospital workers have developed innovative ways to try to solve this problem. One of nurse specialists was deeply concerned that her chronically sick young patients could not see her face, so she printed off a variety of face stickers to get children to point towards. Some hospitals now also provide their patients with ‘face—sheets’ that permit easier identification of staff members, and it is always useful to reintroduce yourself and colleagues to patients when wearing masks.<br><br>*nuance : 미묘한 차이, 뉘앙스<br><br>Some hospitals and workers are looking for ____(A)_____ ways to ____(B)_____ conversation with patients during pandemic.", opts: ["① alternative / complement", "② bothering / analyze", "③ effective / hinder", "④ disturbing / improve"] },
  { num: 4, title: "【문 4】주어진 글 다음에 이어질 글의 순서로 가장 적절한 것은?", box: "Once they leave their mother, primates have to keep on making decisions about whether new foods they encounter are safe and worth collecting.<br><br>(A) By the same token, if the sampler feels fine, it will reenter the tree in a few days, eat a little more, then wait again, building up to a large dose slowly. Finally, if the monkey remains healthy, the other members figure this is OK, and they adopt the new food.<br><br>(B) If the plant harbors a particularly strong toxin, the sampler’s system will try to break it down, usually making the monkey sick in the process. “I’ve seen this happen,” says Glander. “The other members of the troop are watching with great interest—if the animal gets sick, no other animal will go into that tree. There’s a cue being given—a social cue.”<br><br>(C) Using themselves as experiment tools is one option, but social primates have found a better way. Kenneth Glander calls it “sampling.” When howler monkeys move into a new habitat, one member of the troop will go to a tree, eat a few leaves, then wait a day.", opts: ["① (A)-(B)-(C)", "② (B)-(A)-(C)", "③ (C)-(B)-(A)", "④ (C)-(A)-(B)"] },
  { num: 5, title: "【문 5】다음 글의 Zainichi에 관한 내용으로 가장 일치하지 않는 것은?", box: "Following Japan's defeat in World War II, the majority of ethnic Koreans (1-1.4 million) left Japan. By 1948, the population of ethnic Koreans settled around 600,000. These Koreans and their descendants are commonly referred to as Zainichi (literally “residing in Japan”), a term that appeared in the immediate postwar years. Ethnic Koreans who remained in Japan did so for diverse reasons. Koreans who had achieved successful careers in business, the imperial bureaucracy, and the military during the colonial period or who had taken advantage of economic opportunities that opened up immediately after the war—opted to maintain their relatively privileged status in Japanese society rather than risk returning to an impoverished and politically unstable post-liberation Korea. Some Koreans who *repatriated were so repulsed by the poor conditions they observed that they decided to return to Japan. Other Koreans living in Japan could not afford the train fare to one of the departure ports, and among them who had ethnic Japanese spouses and Japanese-born, Japanese-speaking children, it made more sense to stay in Japan rather than to navigate the cultural and linguistic challenges of a new environment.<br><br>* repatriate : 본국으로 송환하다", opts: ["① 주로 제2차 세계대전 이후에 일본에 남은 한국인들과 후손을 일컫는다.", "② 전쟁 후에 경제적인 이득을 취한 사람들도 있었다.", "③ 어떤 사람들은 한국에 갔다가 다시 일본으로 돌아왔다.", "④ 한국으로 돌아갈 교통비를 마련하지 못한 사람들은 일본인과 결혼했다."] },
  { num: 6, title: "【문 6】다음 빈칸에 들어갈 말로 가장 적절한 것은?", box: "There are a few jobs where people have had to ________________________________. We see referees and umpires using their arms and hands to signal directions to the players—as in cricket, where a single finger upwards means that the batsman is out and has to leave the *wicket. Orchestra conductors control the musicians through their movements. People working at a distance from each other have to invent special signals if they want to communicate. So do people working in a noisy environment, such as in a factory where the machines are very loud, or lifeguards around a swimming pool full of school children.<br><br>* wicket : (크리켓에서) 삼주문", opts: ["① support their parents and children", "② adapt to an entirely new work style", "③ fight in court for basic human rights", "④ develop their signing a bit more fully"] },
  { num: 7, title: "【문 7】다음 글의 내용과 가장 일치하지 않는 것은?", box: "Opponents of the use of animals in research also oppose use of animals to test the safety of drugs or other compounds. Within the pharmaceutical industry, it was noted that out of 19 chemicals known to cause cancer in humans when taken, only seven caused cancer in mice and rats using standards set by the National Cancer Instituted(Barnard and Koufman, 1997). For example, and antidepressant, nomifensin, had minimal toxicity in rats, rabbits, dogs, and monkeys yet caused liver toxicity and *anemia in humans. In these and other cases, it has been shown that some compounds have serious adverse reactions in humans that were not predicted by animal testing resulting in conditions in the treated humans that could lead to disability, or even death. And researchers who are calling for an end to animal research state that they have better methods available such as human clinical trials, observation aided by laboratory of autopsy tests.<br><br>* anemia : 빈혈", opts: ["① 한 기관의 실험 결과 동물과 달리 19개의 발암물질 중에 7개는 인간에게 영향을 미쳤다.", "② 어떤 약물은 동물 실험 때와 달리 인간에게 간독성과 빈혈을 일으켰다.", "③ 동물 실험에서 나타난 결과가 인간에게는 다르게 작용될 수 있다.", "④ 동물 실험을 반대하는 연구자들은 대안적인 방법들을 제시하고 있다."] },
  { num: 8, title: "【문 8】다음 중 문맥상 낱말의 쓰임이 가장 적절하지 않는 것은?", box: "Cold showers are any showers with a water temperature below 70°F. They may have health benefits. For people with depression, cold showers can work as a kind of gentle electroshock therapy. The cold water sends many electrical impulses to your brain. They *jolt your system to ① <u>increase</u> alertness, clarity, and energy levels. Endorphins, which are sometimes called happiness hormones, are also released. This effect leads to feelings of well-being and ② <u>optimism</u>. For people that are obese, taking a cold shower 2 or 3 times per week may contribute to increased metabolism. It may help fight obesity over time. The research about how exactly cold showers help people lose weight is ③ <u>clear</u>. However, it does show that cold water can even out certain hormone levels and heal the **gastrointestinal system. These effects may add to the cold shower’s ability to lead to weight loss. Furthermore, when taken regularly, cold showers can make our circulatory system more efficient. Some people also report that their skin looks better as a result of cold showers, probably because of better circulation. Athletes have known this benefit for years, even if we have only ④ <u>recently</u> seen data that supports cold water for healing after a sport injury.<br><br>* jolt : 갑자기 덜컥 움직이다 ** gastrointestinal : 위장의", opts: ["① increase", "② optimism", "③ clear", "④ recently"] }
  , { num: 9, title: "【문 9】다음 글의 내용을 한 문장으로 요약하고자 한다. 빈칸 (A), (B)에 들어갈 말로 가장 적절한 것은?", box: "Researchers have been interested in the habitual ways a single individual copes with conflict when it occurs. They’ve called this approach conflict styles. There are several apparent conflict styles, and each has its pros and cons. The collaborating style tends to solve problems in ways that maximize the chances that the best result is provided for all involved. The pluses of a collaborating style include creating trust, maintaining positive relationship, and building commitment. However, it’s time consuming and it takes a lot of energy to collaborate with another during conflict. The competing style may develop hostility in the person who doesn’t achieve their goals. However, the competing style tends to resolve a conflict quickly. The collaborating style might be used for someone who put a great value in ___(A)___ , while a person who prefers ___(B)___ may choose the competing style.", opts: ["① financial ability / interaction", "② saving time / peacefulness", "③ mutual understanding / time efficiency", "④ effectiveness / consistency"] },
  { num: 10, title: "【문 10】주어진 글 다음에 이어질 글의 순서로 가장 적절한 것은?", box: "The historical evolution of Conflict Resolution gained momentum in the 1950s and 1960s, at the height of the Cold War, when the development of nuclear weapons and conflict between the superpowers seemed to threaten human survival.<br><br>(A) The combination of analysis and practice implicit in the new ideas was not easy to reconcile with traditional scholarly institutions or the traditions of practitioners such as diplomats and politicians.<br><br>(B) However, they were not taken seriously by some. The international relations profession had its own understanding of international conflict and did not see value in the new approaches as proposed.<br><br>(C) A group of pioneers from different disciplines saw the value of studying conflict as a general phenomenon, with similar properties, whether it occurs in international relations, domestic politics, industrial relations, communities, or between individuals.", opts: ["① (B)-(A)-(C)", "② (B)-(C)-(A)", "③ (C)-(A)-(B)", "④ (C)-(B)-(A)"] },
  { num: 11, title: "【문 11】(A), (B), (C)의 각 네모 안에서 어법에 맞는 표현으로 가장 적절한 것은?", box: "The key to understanding economics is accepting (A) that / what there are always unintended consequences. Actions people take for their own good reasons have results they don’t envision or intend. The same is true with *geopolitics. It is doubtful that the village of Rome, when it started its expansion in the seventh century BC, (B) had / have a master plan for conquering the Mediterranean world five hundred years later. But the first action its inhabitants took against neighboring villages set in motion a process that was both constrained by reality and (C) filled / filling with unintended consequences. Rome wasn’t planned, and neither did it just happen.<br><br>* geopolitics : 지정학", opts: ["① that / had / filled", "② what / had / filling", "③ what / have / filled", "④ that / have / filling"] },
  { num: 12, title: "【문 12】다음 빈칸에 들어갈 말로 가장 적절한 것을 고르시오.", box: "Water and civilization go hand-in-hand. The idea of a “*hydraulic civilization” argues that water is the unifying context and justification for many large-scale civilizations throughout history. For example, the various multi-century Chinese empires survived as long as they did in part by controlling floods along the Yellow River. One interpretation of the hydraulic theory is that the justification for gathering populations into large cities is to manage water. Another interpretation suggests that large water projects enable the rise of big cities. The Romans understood the connections between water and power, as the Roman Empire built a vast network of **aqueducts throughout land they controlled, many of which remain intact. For example, Pont du Gard in southern France stands today as a testament to humanity’s investment in its water infrastructure. Roman governors built roads, bridges, and water systems as a way of ______________________________ .<br><br>* hydraulic : 수력학의 ** aqueduct : 송수로", opts: ["① focusing on educating young people", "② prohibiting free trade in local markets", "③ concentrating and strengthening their authority", "④ giving up their properties to other countries"] },
  { num: 13, title: "【문 13】주어진 글 다음에 이어질 글의 순서로 가장 적절한 것은?", box: "Ambiguity is so uncomfortable that it can even turn good news into bad. You go to your doctor with a persistent stomachache. Your doctor can’t figure out what the reason is, so she sends you to the lab for tests.<br><br>(A) And what happens? Your immediate relief may be replaced by a weird sense of discomfort. You still don’t know what the pain was! There’s got to be an explanation somewhere.<br><br>(B) A week later you’re called back to hear the results. When you finally get into her office, your doctor smiles and tells you the tests were all negative.<br><br>(C) Maybe it is cancer and they’ve just missed it. Maybe it’s worse. Surely they should be able to find a cause. You feel frustrated by the lack of a definitive answer.", opts: ["① (B)-(A)-(C)", "② (B)-(C)-(A)", "③ (C)-(A)-(B)", "④ (C)-(B)-(A)"] },
  { num: 14, title: "【문 14】글의 흐름으로 보아, 주어진 문장이 들어가기에 가장 적절한 곳은?", box: "The effect, however, was just the reverse.<br><br>How we dress for work has taken on a new element of choice, and with it, new anxieties. ( ① ) The practice of having a “dress-down day” or “casual day,” which began to emerge a decade or so ago, was intended to make life easier for employees, to enable them to save money and feel more relaxed at the office. ( ② ) In addition to the normal workplace wardrobe, employees had to create a “workplace casual” *wardrobe. ( ③ ) It couldn’t really be the sweats and T-shirts you wore around the house on the weekend. ( ④ ) It had to be a selection of clothing that sustained a certain image—relaxed, but also serious.<br><br>* wardrobe : 옷, 의류", opts: ["①", "②", "③", "④"] },
  { num: 15, title: "【문 15】다음 글의 밑줄 친 부분 중, 어법상 가장 틀린 것은?", box: "You should choose the research method ① <u>that</u> best suits the outcome you want. You may run a survey online ② <u>that enables you to question large numbers of people and provides full analysis in report format</u>, or you may think asking questions one to one is a better way to get the answers you need from a smaller test selection of people. ③ <u>Whichever</u> way you choose, you will need to compare like for like. Ask people the same questions and compare answers. Look for both similarities and differences. Look for patterns and trends. Deciding on a way of recording and analysing the data ④ <u>are</u> important. A simple self created spreadsheet may well be enough to record some basic research data.", opts: ["①", "②", "③", "④"] },
  { num: 16, title: "【문 16】다음 글의 요지로 가장 적절한 것은?", box: "Some criminal offenders may engage in illegal behavior because they love the excitement and thrills that crime can provide. In his highly influential work Seductions of Crime, sociologist Jack Katz argues that there are immediate benefits to criminality that “seduce” people into a life of crime. For some people, shoplifting and *vandalism are attractive because getting away with crime is a thrilling demonstration of personal competence. The need for excitement may counter fear of apprehension and punishment. In fact, some offenders will deliberately seek out especially risky situations because of the added “thrill”. The need for excitement is a significant predictor of criminal choice.<br><br>* vandalism : 기물 파손", opts: ["① 범죄를 줄이기 위해서 재소자를 상대로 한 교육이 필요하다.", "② 범죄 행위에서 생기는 흥분과 쾌감이 범죄를 유발할 수 있다.", "③ 엄격한 형벌 제도와 법 집행을 통해 강력 범죄를 줄일 수 있다.", "④ 세밀하고 꼼꼼한 제도를 만들어 범죄 피해자를 도울 필요가 있다."] },
  { num: 17, title: "【문 17】다음 빈칸에 들어갈 말로 가장 적절한 것은?", box: "In one classic study showing the importance of attachment, Wisconsin University psychologists Harry and Margaret Harlow investigated the responses of young monkeys. The infants were separated from their biological mothers, and two *surrogate mothers were introduced to their cages. One, the wire mother, consisted of a round wooden head, a mesh of cold metal wires, and a bottle of milk from which the baby monkey could drink. The second mother was a foam-rubber form wrapped in a heated terry-cloth blanket. The infant monkeys went to the wire mother for food, but they overwhelmingly preferred and spent significantly more time with the warm terry-cloth mother. The warm terry-cloth mother provided no food, but did provide ________________________ .<br><br>* surrogate : 대리의", opts: ["① jobs", "② drugs", "③ comfort", "④ education"] },
  { num: 18, title: "【문 18】다음 글의 밑줄 친 부분 중, 어법상 가장 틀린 것은?", box: "I was released for adoption by my biological parents and ① <u>spend</u> the first decade of my life in orphanages. I spent many years thinking that something was wrong with me. If my own parents didn’t want me, who could? I tried to figure out ② <u>what</u> I had done wrong and why so many people sent me away. I don’t get close to anyone now because if I do they might leave me. I had to isolate ③ <u>myself</u> emotionally to survive when I was a child, and I still operate on the assumptions I had as a child. I am so fearful of being deserted ④ <u>that</u> I won’t venture out and take even minimal risks. I am 40 years old now, but I still feel like a child.", opts: ["①", "②", "③", "④"] },
  { num: 19, title: "【문 19】다음 글의 밑줄 친 부분 중 어법상 가장 틀린 것은?", box: "Music can have *psychotherapeutic effects that may transfer to everyday life. A number of scholars suggested people ① <u>to</u> use music as psychotherapeutic agent. Music therapy can be broadly defined as being ‘the use of music as an adjunct to the treatment or rehabilitation of individuals to enhance their psychological, physical, cognitive or social ② <u>functioning</u>’. Positive emotional experiences from music may improve therapeutic process and thus ③ <u>strengthen</u> traditional cognitive/behavioral methods and their transfer to everyday goals. This may be partially because emotional experiences elicited by music and everyday behaviors ④ <u>share</u> overlapping neurological pathways responsible for positive emotions and motivations.<br><br>* psychotherapeutic : 심리 요법의", opts: ["①", "②", "③", "④"] },
  { num: 20, title: "【문 20】다음 빈칸에 들어갈 말로 가장 적절한 것은?", box: "Cultural interpretations are usually made on the basis of ________________________ rather than measurable evidence. The arguments tend to be circular. People are poor because they are lazy. How do we “know” they are lazy? Because they are poor. Promoters of these interpretations rarely understand that low productivity results not from laziness and lack of effort but from lack of capital inputs to production. African farmers are not lazy, but they do lack soil nutrients, tractors, feeder roads, irrigated plots, storage facilities, and the like. Stereotypes that Africans work little and therefore are poor are put to rest immediately by spending a day in a village, where backbreaking labor by men and women is the norm.", opts: ["① statistics", "② prejudice", "③ appearance", "④ circumstances"] },
  { num: 21, title: "【문 21】글의 흐름으로 보아, 주어진 문장이 들어가기에 가장 적절한 곳은?", box: "But the demand for food isn’t *elastic; people don’t eat more just because food is cheap.<br><br>The free market has never worked in agriculture and it never will. ( ① ) The economics of a family farm are very different than a firm’s: When prices fall, the firm can lay off people and idle factories. ( ② ) Eventually the market finds a new balance between supply and demand. ( ③ ) And laying off farmers doesn’t help to reduce supply. ( ④ ) You can fire me, but you can’t fire my land, because some other farmer who needs more cash flow or thinks he’s more efficient than I am will come in and farm it.<br><br>* elastic : 탄력성 있는", opts: ["①", "②", "③", "④"] },
  { num: 22, title: "【문 22】다음 글의 주제로 가장 적절한 것은?", box: "Daily training creates special nutritional needs for an athlete, particularly the elite athlete whose training commitment is almost a fulltime job. But even recreational sport will create nutritional challenges. And whatever your level of involvement in sport, you must meet these challenges if you’re to achieve the maximum return from training. Without sound eating, much of the purpose of your training might be lost. In the worst-case scenario, dietary problems and deficiencies may directly impair training performance. In other situations, you might improve, but at a rate that is below your potential or slower than your competitors. However, on the positive side, with the right everyday eating plan your commitment to training will be fully rewarded.", opts: ["① how to improve body flexibility", "② importance of eating well in exercise", "③ health problems caused by excessive diet", "④ improving skills through continuous training"] },
  { num: 23, title: "【문 23】다음 글의 주제로 가장 적절한 것은?", box: "A very well-respected art historian called Ernst Gombrich wrote about something called “the beholder’s share”. It was Gombrich’s belief that a viewer “completed” the artwork, that part of an artwork’s meaning came from the person viewing it. So you see—there really are no wrong answers as it is you, as the viewer who is completing the artwork. If you’re looking at art in a gallery, read the wall text at the side of the artwork. If staff are present, ask questions. Ask your fellow visitors what they think. Asking questions is the key to understanding more—and that goes for anything in life—not just art. But above all, have confidence in front of an artwork. If you are contemplating an artwork, then you are the intended viewer and what you think matters. You are the only critic that counts.", opts: ["① 미술작품의 가치는 일정 부분 정해져 있다.", "② 미술 작품을 제작할 때 대중의 요구를 반영해야 한다.", "③ 미술작품은 감상하는 사람으로 인하여 비로소 완성된다.", "④ 미술 감상의 출발은 작가의 숨겨진 의도를 파악하는 것이다."] },
  { num: 24, title: "【문 24】Argentina에 관한 다음 글의 내용과 가장 일치하지 않는 것은?", box: "Argentina is the world’s eighth largest country, comprising almost the entire southern half of South America. Colonization by Spain began in the early 1500s, but in 1816 Jose de San Martin led the movement for Argentine independence. The culture of Argentina has been greatly influenced by the massive European migration in the late nineteenth and early twentieth centuries, primarily from Spain and Italy. The majority of people are at least nominally Catholic, and the country has the largest Jewish population (about 300,000) in South America. From 1880 to 1930, thanks to its agricultural development, Argentina was one of the world’s top ten wealthiest nations.", opts: ["① Jose de San Martin이 스페인으로부터의 독립운동을 이끌었다.", "② 북미 출신 이주민들이 그 문화에 많은 영향을 끼쳤다.", "③ 남미지역 중에서 가장 많은 유대인들이 살고 있는 곳이다.", "④ 농업의 발전으로 한때 부유한 국가였다."] },
  { num: 25, title: "【문 25】Sonja Henie에 관한 다음 글의 내용과 가장 일치하지 않는 것은?", box: "Sonja Henie is famous for her skill into a career as one of the world's most famous figure skaters—in the rink and on the screen. Henie, winner of three Olympic gold medals and a Norwegian and European champion, invented a thrillingly theatrical and athletic style of figure skating. She introduced short skirts, white skates, and attractive moves. Her spectacular spins and jumps raised the bar for all competitors. In 1936, Twentieth-Century Fox signed her to star in One in a Million, and she soon became one of Hollywood's leading actresses. In 1941, the movie ‘Sun Valley Serenade’ received three Academy Award nominations which she played as an actress. Although the rest of Henie's films were less acclaimed, she triggered a popular surge in ice skating. In 1938, she launched extravagant touring shows called Hollywood Ice Revues. Her many ventures made her a fortune, but her greatest legacy was inspiring little girls to skate.", opts: ["① 피겨 스케이터와 영화배우로서의 업적으로 유명하다.", "② 올림픽과 다른 대회들에서 좋은 성적을 거두었다.", "③ 출연한 영화가 1941년에 영화제에서 3개 부문에 수상했다.", "④ 어린 여자아이들에게 스케이트에 대한 영감을 주었다."] }
];
    </script>
    <script>
/* 2022 법원 9급 등기사무 2교시 민법 ①책형 */
window.__Q_민법_2022_2 = [
  { num: 1, title: "【문 1】다음 설명 중 옳지 않은 것을 모두 고른 것은?(다툼이 있는 경우 판례에 의하고, 전원합의체 판결의 경우 다수의견에 의함. 이하[문1∼문25]까지 같음)", box: "ㄱ. 공유물분할의 소에서 공유부동산의 특정한 일부씩을 각각의 공유자에게 귀속시키는 것으로 현물분할하는 내용의 조정이 성립하였다면, 그 조정조서는 공유물분할판결과 동일한 효력을 가지는 것으로서 민법 제187조 소정의 ‘판결’에 해당하는 것이므로 조정이 성립한 때 물권변동의 효력이 발생한다고 보아야 한다.<br><br>ㄴ. 1동의 집합건물 중 일부 전유부분만을 떼어내거나 철거하는 것은 사실상 불가능하지만, 구분소유자 전체를 상대로 각 전유부분과 공용부분의 철거 판결을 받거나 동의를 얻는 등으로 집합건물 전체를 철거하는 것은 가능하다.<br><br>ㄷ. 등기신청의 접수순위는 등기공무원이 등기신청서를 받았을 때를 기준으로 하고, 동일한 부동산에 관하여 동시에 수개의 등기신청이 있는 때에는 동일 접수번호를 기재하여 동일 순위로 기재하여야 한다. 그러므로 등기공무원이 법원으로부터 동일한 부동산에 관한 가압류등기 촉탁서와 처분금지가처분등기 촉탁서를 동시에 받았다면 양 등기에 대하여 동일 접수번호와 순위번호를 기재하여 처리하여야 하고 그 등기의 순위는 동일하므로, 그 당해 채권자 상호간에 한해서는 처분금지적 효력을 서로 주장할 수 없다.<br><br>ㄹ. 구분점포의 매매당사자가 매매계약 당시 구분점포의 실제 이용현황이 집합건축물대장 등 공부와 상이한 것을 모르는 상태에서 점포로서 이용현황대로 위치 및 면적을 매매목적물의 그것으로 알고 매매하였다면 건축물대장 등 공부상 위치와 면적을 떠나 이용현황대로 매매목적물을 특정하여 매매한 것이라고 볼 수 있다.", opts: ["① ㄱ,ㄴ", "② ㄴ,ㄷ", "③ ㄷ,ㄹ", "④ ㄱ,ㄹ"] },
    { num: 2, title: "【문 2】부합에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 타인의 임야에 권한없이 심은 수목의 소유권은 민법 제256조에 의하여 임야소유자에게 귀속하지만, 정당한 권한없이 타인의 농지를 경작한 경우에는 그 농작물의 소유권은 경작자에게 있다.", "② 매도인에게 소유권이 유보된 자재가 제3자와 매수인 사이에 이루어진 도급계약의 이행으로 제3자 소유 건물의 건축에 사용되어 부합된 경우에, 제3자가 도급계약에 의하여 제공된 자재의 소유권이 유보된 사실에 관하여 알지 못한 경우라고 하더라도 제3자가 그 자재의 귀속으로 인한 이익을 보유할 수 있는 법률상 원인이 있다고 볼 수는 없으므로, 매도인으로서는 그에 관한 보상청구를 할 수 있다.", "③ 동산과 동산이 부합하여 훼손하지 아니하면 분리할 수 없거나 그 분리에 과다한 비용을 요할 경우에는 그 합성물의 소유권은 주된 동산의 소유자에게 속하고, 부합한 동산의 주종을 구별할 수 없는 때에는 동산의 소유자는 부합당시의 가액의 비율로 합성물을 공유한다.", "④ 타인의 동산에 가공한 때에는 그 물건의 소유권은 원재료의 소유자에게 속한다. 그러나 가공으로 인한 가액의 증가가 원재료의 가액보다 현저히 다액인 때에는 가공자의 소유로 한다. 가공자가 재료의 일부를 제공하였을 때에는 그 가액은 위 증가액에 가산한다."] },
    { num: 3, title: "【문 3】채권자대위에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 채권자대위소송에서 대위에 의하여 보전될 채권자의 채무자에 대한 권리(피보전채권)가 존재하는지 여부는 소송요건으로서 법원의 직권조사사항이므로, 법원으로서는 그 판단의 기초 자료인 사실과 증거를 직권으로 탐지할 의무까지는 없다 하더라도, 법원에 현출된 모든 소송자료를 통하여 살펴보아 피보전채권의 존부에 관하여 의심할 만한 사정이 발견되면 직권으로 추가적인 심리·조사를 통하여 그 존재 여부를 확인하여야 할 의무가 있다.", "② 채무자의 재산인 조합원 지분을 압류한 채권자는, 당해 채무자가 속한 조합에 존속기간이 정하여져 있다거나 기타 채무자 본인의 조합탈퇴가 허용되지 아니하는 것과 같은 특별한 사유가 있지 않은 한, 채권자대위권에 의하여 채무자의 조합 탈퇴의 의사표시를 대위행사할 수 있다.", "③ 원고가 미등기 건물을 매수하였으나 소유권이전등기를 하지 못한 경우에는 위 건물의 소유권을 원시취득한 매도인을 대위하여 불법점유자에 대하여 명도청구를 할 수 있지만, 이때 원고는 불법점유자에 대하여 직접 자기에게 명도할 것을 청구할 수는 없다.", "④ 임대인의 임대차계약 해지권은 오로지 임대인의 의사에 행사의 자유가 맡겨져 있는 행사상의 일신전속권에 해당하지 않으므로 채권자대위권의 목적이 될 수 있다. 또한, 채권자가 양수한 임차보증금의 이행을 청구하기 위하여 임차인의 가옥명도가 선이행되어야 할 필요가 있어서 그 명도를 구하는 경우에는 그 채권의 보전과 채무자인 임대인의 자력유무는 관계가 없는 일이므로 무자력을 요건으로 한다고 할 수 없다."] },
    { num: 4, title: "【문 4】매도인의 담보책임에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 매매목적물의 하자로 인하여 확대손해 내지 2차 손해가 발생하였다는 이유로 매도인에게 그 확대손해에 대한 배상책임을 지우기 위하여는 채무의 내용으로 된 하자 없는 목적물을 인도하지 못한 의무위반사실 외에 그러한 의무위반에 대하여 매도인에게 귀책사유가 인정될 수 있어야만 한다.", "② 선순위 근저당권의 존재로 후순위 임차권이 소멸하는 것으로 알고 부동산을 낙찰받았으나, 그 후 채무자가 후순위 임차권의 대항력을 존속시킬 목적으로 선순위 근저당권의 피담보채무를 모두 변제하고 그 근저당권을 소멸시키고도 이 점에 대하여 낙찰자에게 아무런 고지도 하지 않아 낙찰자가 대항력 있는 임차권이 존속하게 된다는 사정을 알지 못한 채 대금지급기일에 낙찰대금을 지급하였다면, 채무자는 민법 제578조 제3항의 규정에 의하여 낙찰자가 입게 된 손해를 배상할 책임이 있다.", "③ 부동산매매계약에 있어서 실제면적이 계약면적에 미달하는 경우에는 그 매매가 수량지정매매에 해당할 때에 한하여 민법 제574조, 제572조에 의한 대금감액청구권을 행사함은 별론으로 하고, 그 매매계약이 그 미달 부분만큼 일부 무효임을 들어 이와 별도로 일반 부당이득반환청구를 하거나 그 부분의 원시적 불능을 이유로 민법 제535조가 규정하는 계약체결상의 과실에 따른 책임의 이행을 구할 수 없다.", "④ 변제기에 도달하지 아니한 채권의 매도인이 채무자의 자력을 담보한 때에는 매매계약당시의 자력을 담보한 것으로 추정한다."] },
    { num: 5, title: "【문 5】공유, 준공유에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 甲, 乙의 공유인 부동산 중 甲의 지분 위에 설정된 근저당권 등보물권은 특단의 합의가 없는 한 공유물분할이 된 뒤에도 종전의 지분비율대로 공유물 전부의 위에 그대로 존속하고 근저당권설정자인 甲 앞으로 분할된 부분에 당연히 집중되는 것은 아니다.", "② 1인 채무자에 대한 복수채권자의 채권을 담보하기 위하여 그 복수채권자와 채무자가 채무자 소유의 부동산에 관하여 복수채권자를 공동권리자로 하는 매매예약을 체결하고 그에 따른 소유권이전등기청구권보전의 가등기를 한 경우 복수채권자는 매매예약 완결권을 준공유하는 관계에 있으므로, 매매예약 완결의 의사표시 자체는 채무자에 대하여 복수채권자 전원이 행사하여야 하며, 채권자가 채무자에 대하여 예약이 완결된 매매목적물의 소유권이전의 본등기를 구하는 소는 필요적 공동소송으로서 매매예약완결권을 준공유하고 있던 복수채권자 전원이 제기하여야 할 것이다.", "③ 근저당권의 준공유자들이 각자의 공유지분을 미리 특정하여 근저당권설정등기를 마쳤다면 그들은 처음부터 그 지분의 비율로 근저당권을 준공유하는 것이 되고, 이러한 경우 다른 특별한 사정이 없는 한 준공유자들 사이에는 각기 그 지분비율에 따라 변제받기로 하는 약정이 있었다고 봄이 상당하므로, 그 근저당권의 실행으로 인한 경매절차에서 배당을 하는 경매법원으로서는 배당시점에서의 준공유자 각자의 채권액의 비율에 따라 안분하여 배당을 하는 것이 아니라 각자의 지분비율에 따라 안분하여 배당해야 하며, 어느 준공유자의 실제 채권액이 위 지분비율에 따른 배당액보다 적어 잔여액이 발생하게 되면 이를 다른 준공유자들에게 그 지분비율에 따라 다시 안분하는 방법으로 배당해야 한다.", "④ 공유지분의 포기는 법률행위로서 상대방 있는 단독행위에 해당하므로, 부동산 공유자의 공유지분 포기의 의사표시가 다른 공유자에게 도달하더라도 이로써 곧바로 공유지분 포기에 따른 물권변동의 효력이 발생하는 것은 아니고, 다른 공유자는 자신에게 귀속될 공유지분에 관하여 소유권이전등기청구권을 취득하며, 이후 민법 제186조에 의하여 등기를 하여야 공유지분 포기에 따른 물권변동의 효력이 발생한다. 그리고 부동산 공유자의 공유지분 포기에 따른 등기는 해당 지분에 관하여 다른 공유자 앞으로 소유권이전등기를 하는 형태가 되어야 한다."] },
    { num: 6, title: "【문 6】부모와 자에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["① 친생자 출생신고가 인지의 효력을 갖는 경우라면, 그와 같은 신고로 인한 친자관계의 외관을 배제하고자 하는 때에는 친생자관계부존재확인의 소가 아닌 인지에 관련된 소를 제기하여야 한다.", "② 친양자 입양이 취소되면 입양시로 소급하여 친양자 관계는 소멸하고 입양 전의 친족관계는 부활한다.", "③ “혼인관계가 종료된 날부터 300일 이내에 출생한 자녀는 혼인 중에 임신한 것으로 추정한다.”고 규정한 민법 제844조 제3항의 경우, 어머니 또는 어머니의 전 남편은 가정법원에 친생부인의 허가를 청구할 수 있고, 생부(生父)는 가정법원에 인지의 허가를 청구할 수 있지만, 두 경우 모두 혼인 중의 자녀로 출생신고가 된 경우에는 그러하지 아니하다.", "④ 자는 부의 성과 본을 따른다. 다만, 부모가 자의 출생신고시 모의 성과 본을 따르기로 협의한 경우에는 모의 성과 본을 따른다."] },
    { num: 7, title: "【문 7】(근)저당권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 부동산에 관하여 근저당권설정등기가 경료되었다가 그 등기가 위조된 등기서류에 의하여 아무런 원인 없이 말소되었다는 사정만으로는 곧바로 근저당권이 소멸하는 것은 아니라고 할 것이지만, 그 부동산에 관한 경매절차가 진행되어 경매절차에서 매각허가결정이 확정되고 매수인이 매각대금을 완납하면 그 부동산에 존재하였던 근저당권은 당연히 소멸한다.", "② 민법 제368조 제1항은 동일한 채권의 담보로 수개의 부동산에 저당권을 설정한 경우에 그 부동산의 경매대가를 동시에 배당하는 때에는 각 부동산의 경매대가에 비례하여 그 채권의 분담을 정하도록 규정하고 있다. 한편 당사자는 최초 근저당권 설정 시는 물론 그 후에도 공동근저당권임을 등기하여 공동근저당권의 저당물을 추가할 수 있는데, 이와 같이 특정 공동근저당권에 있어 공동저당물이 추가되기 전에 기존의 저당물에 관하여 후순위 근저당권이 설정된 경우에도 민법 제368조 제1항이 마찬가지로 적용된다.", "③ 저당권자는 저당권의 목적이 된 물건의 멸실, 훼손 또는 공용징수로 인하여 저당목적물의 소유자가 받을 저당목적물에 갈음하는 금전 기타 물건에 대하여 물상대위권을 행사할 수 있으나, 다만 그 지급 또는 인도 전에 이를 압류하여야 하므로, 저당권자가 물상대위권의 행사로 금전 또는 물건의 인도청구권을 압류하기 전에 저당물의 소유자가 그 인도청구권에 기하여 금전 등을 수령한 경우 저당권자는 저당물의 소유자에게 부당이득반환청구를 할 수는 없다.", "④ 저당권은 법률에 특별한 규정이 있거나 설정행위에 다른 약정이 있는 경우를 제외하고 그 저당부동산에 부합된 물건과 종물 이외에까지 그 효력이 미치는 것은 아니므로 사회적 관점이나 경제적 관점에 비추어 보아 저당건물과는 별개의 독립된 건물을 저당건물의 부합물이나 종물로 보아 경매법원에서 저당건물과 같이 경매를 진행하고 경락허가를 하였다고 하여 위 건물의 소유권에 변동이 초래될 수는 없다."] },
    { num: 8, title: "【문 8】변제충당에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 변제충당에 관한 민법 제476조 내지 제479조는 임의규정이므로, 담보권의 실행 등을 위한 경매에 있어서 배당금이 동일 담보권자가 가지는 수개의 피담보채권의 전부를 소멸시키기에 부족한 경우, 채권자와 채무자 사이에 변제충당에 관한 합의가 있었다면 그 합의에 의한 변제충당이 허용될 수 있다.", "② 비용, 이자, 원본에 대한 변제충당에 있어서 당사자의 일방적인 지정에 대하여 상대방이 지체없이 이의를 제기하지 아니함으로써 묵시적인 합의가 되었다고 보여지는 경우에는 그 법정충당의 순서와는 달리 충당의 순서를 인정할 수 있다.", "③ 변제자가 주채무자인 경우에 보증인이 있는 채무와 보증인이 없는 채무, 물상보증인이 제공한 물적 담보가 있는 채무와 그러한 담보가 없는 채무간에 변제이익은 차이가 없다.", "④ 변제자와 변제수령자는 변제로 소멸한 채무에 관한 보증인 등 이해관계 있는 제3자의 이익을 해하지 않는 이상 이미 급부를 마친 뒤에도 기존의 충당방법을 배제하고 제공된 급부를 어느 채무에 어떤 방법으로 다시 충당할 것인가를 약정할 수 있다."] },
    { num: 9, title: "【문 9】신의칙 또는 권리남용에 관한 다음 설명 중 옳지 않은 것을 모두 고른 것은?", box: "ㄱ. 근저당권자가 담보로 제공된 건물에 대한 담보가치를 조사할 당시 대항력을 갖춘 임차인이 그 임대차 사실을 부인하고 임차보증금에 대한 권리주장을 않겠다는 내용의 확인서를 작성해 준 경우, 그 후 그 건물에 대한 경매절차에서 이를 번복하여 대항력 있는 임대차의 존재를 주장함과 아울러 근저당권자보다 우선적 지위를 가지는 확정일자부 임차인임을 주장하여 그 임차보증금반환채권에 대한 배당요구를 하는 것은 특별한 사정이 없는 한 금반언 및 신의칙에 위반되어 허용될 수 없다.<br><br>ㄴ. 확정판결에 따른 집행이 불법행위를 구성하기 위하여는 소송당사자가 상대방의 권리를 해할 의사로 상대방의 소송 관여를 방해하거나 허위의 주장으로 법원을 기망하는 등 부정한 방법으로 실체의 권리관계와 다른 내용의 확정판결을 취득하여 집행을 하는 것과 같은 특별한 사정이 있어야 한다.<br><br>ㄷ. 甲이 대리권 없이 乙 소유 부동산을 丙에게 매도하여 소유권이전등기를 마쳐주었는데 이후 甲이 乙로부터 부동산을 상속받은 경우, 소유자가 된 甲은 자신의 매매행위가 무권대리행위여서 무효임을 주장할 수 있다.<br><br>ㄹ. 인지청구권은 본인의 일신전속적인 신분관계상의 권리이므로 포기할 수는 없으나, 그 행사가 상속재산에 대한 이해관계에서 비롯되었다면 장기간 행사하지 않은 경우 실효의 법리가 적용되어야 한다.", opts: ["① ㄱ,ㄴ", "② ㄴ,ㄷ", "③ ㄷ,ㄹ", "④ ㄱ,ㄹ"] },
    { num: 10, title: "【문 10】다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 토지에 대한 취득시효완성으로 인한 소유권이전등기청구권은 그 토지에 대한 점유가 계속되는 한 시효로 소멸하지 아니하고, 여기서 말하는 점유에는 직접점유뿐만 아니라 간접점유도 포함한다고 해석하여야 한다.", "② 민법 제214조의 규정에 의하면 소유자는 소유권을 방해하는 자에 대하여 방해의 제거를 청구할 수 있고 소유권을 방해할 염려있는 행위를 하는 자에 대하여 그 예방이나 손해배상의 담보를 청구할 수 있으므로, 위 규정에 근거하여 침해자에 대하여 방해배제 비용 또는 방해예방 비용을 청구할 수 있다.", "③ 어떤 물건에 대하여 직접점유자와 간접점유자가 있는 경우, 그에 대한 점유·사용으로 인한 부당이득의 반환의무는 동일한 경제적 목적을 가진 채무로서 서로 중첩되는 부분에 관하여는 일방의 채무가 변제 등으로 소멸하면 타방의 채무도 소멸하는 이른바 부진정연대채무의 관계에 있다.", "④ 토지소유자는 자신의 소유권에 기한 방해배제로서 건물점유자에 대하여 건물로부터의 퇴출을 청구할 수 있다. 그리고 이는 건물점유자가 건물소유자로부터의 임차인으로서 그 건물 임차권이 이른바 대항력을 가진다고 해서 달라지지 아니한다."] },
    { num: 11, title: "【문 11】유치권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 채무자가 채무초과의 상태에 이미 빠졌거나 그러한 상태가 임박함으로써 채권자가 원래라면 자기 채권의 충분한 만족을 얻을 가능성이 현저히 낮아진 상태에서 이미 채무자 소유의 목적물에 저당권 기타보물권이 설정되어 있어서 유치권의 성립에 의하여 저당권자 등이 그 채권 만족상의 불이익을 입을 것을 잘 알면서 자기 채권의 우선적 만족을 위하여 위와 같이 취약한 재정적 지위에 있는 채무자와의 사이에 의도적으로 유치권의 성립요건을 충족하는 내용의 거래를 일으키고 그에 기하여 목적물을 점유하게 됨으로써 유치권이 성립하였다면, 유치권자가 그 유치권을 저당권자 등에 대하여 주장하는 것은 다른 특별한 사정이 없는 한 신의칙에 반하는 권리행사 또는 권리남용으로서 허용되지 아니한다.", "② 부동산 매도인이 매매대금을 다 지급받지 않은 상태에서 매수인에게 소유권이전등기를 마쳐주었으나 부동산을 계속 점유하고 있는 경우, 매매대금채권을 피담보채권으로 하여 매수인이나 그에게서 부동산 소유권을 취득한 제3자에게 유치권을 주장할 수 있다.", "③ 채무자는 상당한 담보를 제공하고 유치권의 소멸을 청구할 수 있는바, 유치물 가액이 피담보채권액보다 많을 경우에는 피담보채권액에 해당하는 담보를 제공하면 되고, 유치물 가액이 피담보채권액보다 적을 경우에는 유치물 가액에 해당하는 담보를 제공하면 된다.", "④ 甲이 건물 신축공사 수급인인 乙 주식회사와 체결한 약정에 따라 공사현장에 시멘트와 모래 등의 건축자재를 공급한 사안에서, 甲의 건축자재대금채권은 건물 자체에 관하여 생긴 채권이라고 할 수 없으므로 건물에 관한 유치권의 피담보채권이 될 수 없다."] },
    { num: 12, title: "【문 12】소비대차에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 대주가 목적물을 차주에게 인도하기 전에 당사자 일방이 파산선고를 받은 때에는 소비대차는 그 효력을 잃는다.", "② 금전소비대차계약이 성립된 이후에 차주의 신용불안이나 재산상태의 현저한 변경이 생겨 장차 대주의 대여금반환청구권 행사가 위태롭게 되는 등 사정변경이 생기고 이로 인하여 당초의 계약내용에 따른 대여의무를 이행케 하는 것이 공평과 신의칙에 반하게 되는 경우에 대주는 대여의무의 이행을 거절할 수 있다고 보아야 한다.", "③ 준소비대차는 기존 채무의 당사자가 그 채무의 목적물을 소비대차의 목적물로 한다는 합의를 할 것을 요건으로 하므로 준소비대차계약의 당사자는 기초가 되는 기존 채무의 당사자이어야 한다.", "④ 기존채권채무의 당사자가 그 목적물을 소비대차의 목적으로 할 것을 약정한 경우 그 약정을 경개로 볼 것인가 또는 준소비대차로 볼 것인가는 일차적으로 당사자의 의사에 의하여 결정되고 만약 당사자의 의사가 명백하지 않을 때에는 의사해석의 문제이나, 일반적으로는 경개로 보아야 한다."] },
    { num: 13, title: "【문 13】상속에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["① 공동상속인 중에 상당한 기간 동거·간호 그 밖의 방법으로 피상속인을 특별히 부양하거나 피상속인의 재산의 유지 또는 증가에 특별히 기여한 자가 있을 때에는 상속개시 당시의 피상속인의 재산가액에서 공동상속인의 협의로 정한 그 자의 기여분을 공제한 것을 상속재산으로 보고 민법 제1009조 및 제1010조에 의하여 산정한 상속분에 기여분을 가산한 액으로써 그 자의 상속분으로 한다.", "② 가정법원의 한정승인신고수리의 심판은 한정승인의 요건을 구비하였음을 인정하고 그 효력을 최종적으로 확정하는 절차이므로 민사소송으로 다툴 수 없다.", "③ 상속인이 미성년인 동안 그의 법정대리인이 상속채무 초과사실을 알고도 3월 동안 상속인을 대리하여 특별한정승인을 하지 않은 경우, 특별한정승인 제도의 입법 경위, 미성년자 보호를 위한 법정대리인 제도 등을 고려하여, 상속인이 성년에 이르러 상속채무 초과사실을 알게 된 날부터 3월 내에 스스로 특별한정승인을 할 수 있다고 보아야 한다.", "④ 사인증여에 관하여는 유증에 관한 규정이 준용되므로, 포괄적 사인증여를 받은 자는 포괄적 유증을 받은 자와 마찬가지로 상속인과 동일한 권리의무가 있다."] },
    { num: 14, title: "【문 14】불법행위책임에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 공작물의 설치 또는 보존상의 하자로 인한 사고는 공작물의 설치 또는 보존상의 하자만이 손해발생의 원인이 되는 경우만을 말하는 것이 아니고, 공작물의 설치 또는 보존상의 하자가 사고의 공동원인의 하나가 되는 경우에도 그 사고로 인한 손해는 공작물의 설치·보존상의 하자로 생긴 것이라고 보아야 한다.", "② 도급인이 수급인에 대하여 특정한 행위를 지휘하거나 특정한 사업을 도급시키는 경우와 같은 이른바 노무도급의 경우, 도급인은 사용자로서의 배상책임이 있다.", "③ 건물을 타인에게 임대한 소유자가 건물을 적합하게 유지·관리할 의무를 위반하여 임대목적물에 필요한 안전성을 갖추지 못한 설치·보존상의 하자가 생기고 그 하자로 인하여 임차인에게 손해를 입힌 경우, 건물의 소유자 겸 임대인은 임차인에게 공작물책임과 수선의무 위반에 따른 채무불이행 책임을 진다.", "④ 토지 소유자가 자신의 토지에 폐기물을 매립한 뒤 이러한 토지를 거래에 제공하여 유통되게 하였다고 하더라도, 자신과 직접적인 거래관계가 없는 토지의 전전 매수인에 대한 관계에서까지 폐기물 처리비용 상당의 손해에 관한 불법행위책임을 부담한다고 볼 수는 없다."] },
    { num: 15, title: "【문 15】소멸시효에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 소멸시효는 법률행위에 의하여 이를 단축 또는 경감할 수 없으나 이를 배제, 연장 또는 가중할 수 있다.", "② 채무자가 시효이익을 포기한 것으로 볼 수 있다고 하더라도 그 시효이익의 포기는 상대적 효력이 있음에 지나지 아니하므로 채무자 이외의 이해관계자는 여전히 독자적으로 소멸시효를 원용할 수 있다.", "③ 판결에 의하여 확정된 채권은 단기의 소멸시효에 해당한 것이라도 그 소멸시효는 10년으로 한다. 다만 판결확정당시 변제기가 도래하지 아니한 채권은 그러하지 아니하다.", "④ 채무자가 소멸시효 완성 후에 채권자에 대하여 채무를 승인함으로써 그 시효의 이익을 포기한 경우에는 그때부터 새로이 소멸시효가 진행한다."] },
    { num: 16, title: "【문 16】변제에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 물상보증인이보부동산을 제3취득자에게 매도하고 제3취득자가보부동산에 설정된 근저당권의 피담보채무의 이행을 인수한 경우, 그 이행인수는 매매당사자 사이의 내부적인 계약에 불과하여 이로써 물상보증인의 책임이 소멸하지 않는 것이고, 따라서보부동산에 대한 담보권이 실행된 경우에 제3취득자가 채무자에 대한 구상권을 취득한다.", "② 채무의 성질 또는 당사자의 의사표시로 변제장소를 정하지 아니한 때에는 특정물의 인도는 채권성립당시에 그 물건이 있던 장소에서 하여야 한다.", "③ 채무자가 채권자에게 채무변제와 관련하여 다른 채권을 양도하는 것은 특단의 사정이 없는 한 채무변제를 위한 담보 또는 변제의 방법으로 양도되는 것으로 추정할 것이지 채무변제에 갈음한 것으로 볼 것은 아니어서, 채권양도만 있으면 바로 원래의 채권이 소멸한다고 볼 수는 없다.", "④ 변제비용은 다른 의사표시가 없으면 채무자가 부담하지만, 채권자의 주소이전 기타의 행위로 인하여 변제비용이 증가된 때에는 그 증가액은 채권자의 부담으로 한다. 매매계약에 관한 비용은 당사자 쌍방이 균분하여 부담한다."] },
    { num: 17, title: "【문 17】자연인의 능력에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 연령은 출생일을 산입하여 역에 따라 계산하므로, 2001. 1. 1.에 출생한 자는 2019. 12. 31.의 만료로 성년이 된다.", "② 피성년후견인은 자신의 신상에 관하여 그의 상태가 허락하는 범위에서 단독으로 결정한다.", "③ 제한능력자의 상대방은 제한능력자가 능력자가 된 후에 그에게 1개월 이상의 기간을 정하여 그 취소할 수 있는 행위를 추인할 것인지 여부의 확답을 촉구할 수 있다. 능력자로 된 사람이 그 기간 내에 확답을 발송하지 아니하면 그 행위를 취소한 것으로 본다.", "④ 한정후견인의 동의가 필요한 법률행위를 피한정후견인이 한정후견인의 동의 없이 하였을 때에는 그 법률행위를 취소할 수 있다. 다만, 일용품의 구입 등 일상생활에 필요하고 그 대가가 과도하지 아니한 법률행위에 대하여는 그러하지 아니하다."] },
    { num: 18, title: "【문 18】대리권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 표현대리행위가 성립하는 경우 본인이 그 표현대리에 기한 책임을 부담하게 되고, 다만 상대방에게 과실이 있는 경우 과실상계의 법리를 유추적용하여 책임을 감경할 수 있다.", "② 부부 일방이 특별한 수권 없이 배우자를 대리하여 타인의 채무에 대한 보증행위를 하였을 경우, 민법 제126조 소정의 표현대리가 성립하려면 일상가사대리권이 있었다는 것만이 아니라 상대방이 그 배우자가 그 행위에 관한 대리의 권한을 주었다고 믿었음을 정당화할 만한 객관적인 사정이 있어야 한다.", "③ 무권대리인의 상대방이 대리권이 없음을 알았다는 사실 또는 알 수 있었는데도 알지 못하였다는 사실에 관한 주장·증명책임은 무권대리인에게 있다.", "④ 표현대리가 성립된다고 하여 무권대리의 성질이 유권대리로 전환되는 것은 아니므로, 유권대리에 관한 주장 속에 무권대리에 속하는 표현대리의 주장이 포함되어 있다고 볼 수 없다."] },
    { num: 19, title: "【문 19】입양에 관한 다음 설명 중 옳은 것을 모두 고른 것은?", box: "ㄱ. 양자가 될 사람이 성년인 경우에도 양자가 될 사람이 미성년자인 경우와 마찬가지로 부모의 동의를 받아야 한다.<br><br>ㄴ. 친생자 출생신고 당시 입양의 실질적 요건을 갖추지 못하였더라도, 그 후에 입양의 실질적 요건을 갖추게 되었다면 무효인 친생자 출생신고는 소급적으로 입양신고로서의 효력을 갖게 된다.<br><br>ㄷ. 조부모가 손자녀를 입양하는 것은 입양의 의미와 본질에 부합하지 않아 금지된다.<br><br>ㄹ. 양자는 그 출생시로 소급하여 양부모의 친생자와 같은 지위를 가진다.", opts: ["① ㄱ,ㄴ", "② ㄴ,ㄷ", "③ ㄷ,ㄹ", "④ ㄱ,ㄹ"] },
    { num: 20, title: "【문 20】채권양도에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 당사자가 이혼이 성립하기 전에 이혼소송과 병합하여 재산분할의 청구를 한 경우에, 아직 발생하지 않았고 그 구체적 내용이 형성되지 않은 재산분할청구권을 미리 양도하는 것은 성질상 허용되지 않는다.", "② 채권양도금지특약에 반하여 채권양도가 이루어진 경우, 그 양수인이 양도금지특약이 있음을 알았거나 중대한 과실로 알지 못하다면 채권양도는 효력이 없게 되는데, 이때 양수인의 악의 또는 중과실에 관한 입증책임은 채무자가 부담한다.", "③ 채권이 이중으로 양도된 경우의 양수인 상호간의 우열은 통지 또는 승낙에 붙여진 확정일자의 선후에 의하여 결정하며, 이러한 법리는 채권양수인과 동일 채권에 대하여 가압류명령을 집행한 자 사이의 우열을 결정하는 경우에 있어서도 마찬가지이다.", "④ 주채무자에 대한 채권이 이전되면 당사자 사이에 별도의 특약이 없는 한 보증인에 대한 채권도 함께 이전하는바, 채권양도의 대항요건도 주채권의 이전에 관하여 구비하면 족할 뿐, 별도로 보증채권에 관하여 대항요건을 갖출 필요는 없다."] },
    { num: 21, title: "【문 21】제척기간에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 매도인이나 수급인의 담보책임을 기초로 한 손해배상채권의 제척기간이 지난 경우에도 제척기간이 지나기 전 상대방의 채권과 상계할 수 있었던 경우에는 매수인이나 도급인은 위 손해배상채권을 자동채권으로 하여 상대방의 채권과 상계할 수 있다.", "② 당사자 사이에 매매예약 완결권을 행사할 수 있는 시기를 특별히 약정하였다면, 그 제척기간은 위 약정에 따라 권리를 행사할 수 있는 때로부터 10년간의 기간이 되는 날까지로 연장된다.", "③ 제척기간을 도과하였는지 여부는 법원의 직권조사사항이므로 당사자의 주장이 없더라도 법원이 이를 직권으로 조사하여 판단하여야 하고, 당사자는 제척기간의 도과 사실을 사실심 변론종결 시까지 주장하지 않았다 하더라도 상고심에서 이를 새로이 주장, 증명할 수 있다.", "④ 채무자가 유일한 재산인 그 소유의 부동산에 관한 매매예약에 따른 예약완결권이 제척기간 경과가 임박하여 소멸할 예정인 상태에서 제척기간을 연장하기 위하여 새로 매매예약을 하는 행위는 채권자취소권의 대상인 사해행위가 될 수 있다."] },
    { num: 22, title: "【문 22】계약해제에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 제3자를 위한 계약에서 낙약자와 요약자 사이의 법률관계(기본관계)에 기초하여 수익자가 요약자와 원인관계(대가관계)를 맺음으로써 해제 전에 새로운 이해관계를 갖고 그에 따라 등기, 인도 등을 마쳐 권리를 취득하였더라도, 수익자는 민법 제548조 제1항 단서에서 말하는 계약해제의 소급효가 제한되는 제3자에 해당하지 않는다고 봄이 타당하다.", "② 제3채무자가 소유권이전등기청구권에 대한 압류명령에 위반하여 채무자에게 소유권이전등기를 경료한 후 채무자의 대금지급의무의 불이행을 이유로 매매계약을 해제한 경우, 해제의 소급효로 인하여 채무자의 제3채무자에 대한 소유권이전등기청구권이 소급적으로 소멸함에 따라 이에 터잡은 압류명령의 효력도 실효되는 이상 압류채권자는 처음부터 아무런 권리를 갖지 아니한 것과 마찬가지 상태가 되므로 제3채무자가 압류명령에 위반되는 행위를 한 후에 매매계약이 해제되었다 하여도 불법행위는 성립하지 아니한다.", "③ 매매계약이 해제된 후에도 매도인이 별다른 이의 없이 일부 변제를 수령한 경우 특별한 사정이 없는 한 당사자 사이에 해제된 계약을 부활시키는 약정이 있었다고 해석함이 상당하고, 이러한 경우 매도인으로서는 새로운 이행의 최고 없이 바로 해제권을 행사할 수 없다.", "④ 이행지체를 이유로 계약을 해제함에 있어서 그 전제요건인 이행의 최고는 반드시 미리 일정기간을 명시하여 최고하여야 하는 것은 아니며 최고한 때로부터 상당한 기간이 경과하면 해제권이 발생한다."] },
    { num: 23, title: "【문 23】상계에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 임차인의 유익비상환채권은 임대차계약 종료 시에 비로소 발생하므로, 임대차 존속 중 임대인의 구상금채권의 소멸시효가 완성된 경우 구상금채권과 임차인의 유익비상환채권이 상계할 수 있는 상태에 있었다고 할 수 없고, 임대인은 이미 소멸시효가 완성된 구상금채권을 자동채권으로 삼아 임차인의 유익비상환채권과 상계할 수 없다.", "② 채권압류명령을 받은 제3채무자가 압류채무자에 대한 반대채권을 가지고 있는 경우에 상계로써 압류채권자에게 대항하기 위하여는, 압류의 효력 발생 당시에 대립하는 양 채권이 상계적상에 있거나, 제3채무자의 반대채권의 변제기가 피압류채권의 변제기와 동시에 또는 그보다 먼저 도래하여야 한다.", "③ 피고가 상계항변으로 두 개 이상의 반대채권을 주장하였는데 법원이 그중 어느 하나의 반대채권의 존재를 인정하여 수동채권의 일부와 대등액에서 상계하는 판단을 하고, 나머지 반대채권들은 모두 부존재한다고 판단하여 그 부분 상계항변은 배척한 경우, 반대채권들이 부존재한다는 판단에 대하여 기판력이 발생하는 전체 범위는 위와 같이 상계를 마친 후의 수동채권의 잔액을 초과할 수 없다.", "④ 유치권이 인정되는 아파트를 경락·취득한 자는 유치권자에 대한 임료 상당의 부당이득금 반환채권을 자동채권으로 하고 유치권자의 종전 소유자에 대한 유익비상환채권을 수동채권으로 하여 상계할 수 있다."] },
    { num: 24, title: "【문 24】연대채무 및 부진정연대채무에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 중첩적 채무인수에서 채무자와 인수인은 원칙적으로 주관적 공동관계가 있는 연대채무관계에 있으나, 인수인이 채무자의 부탁을 받지 않아 주관적 공동관계가 없는 경우에는 부진정연대관계에 있다.", "② 연대채무자 중 1인이 채무를 일부 면제받는 경우, 그 연대채무자의 잔존 채무액이 부담부분을 초과하는 경우에는 그 연대채무자의 부담부분이 감소한 것은 아니므로, 다른 연대채무자의 채무에도 영향을 주지 않아 다른 연대채무자는 채무 전액을 부담하여야 한다.", "③ 연대채무자가 변제 기타 자기의 출재로 공동면책이 된 때에는 다른 연대채무자의 부담부분에 대하여 구상권을 행사할 수 있고, 그 구상권에는 면책된 날 이후의 법정이자 및 피할 수 없는 비용 기타 손해배상이 포함된다.", "④ 연대채무의 경우 연대채무자 중 1인이 채권자에 대한 반대채권으로 상계를 한 경우 그 상계의 효력이 다른 연대채무자에게도 미치나, 부진정연대채무의 경우 부진정연대채무자 중 1인이 채권자에 대한 반대채권으로 상계를 하였더라도 그 상계의 효력이 다른 부진정연대채무자에게 미치지 않는다."] },
    { num: 25, title: "【문 25】도급에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["① 도급인이 선급금을 지급한 후 도급계약이 해제되거나 해지된 경우, 별도의 상계 의사표시 없이 그때까지 기성고에 해당하는 공사대금 중 미지급액은 당연히 선급금으로 충당된다.", "② 건축공사도급계약이 수급인의 채무불이행을 이유로 해제되었는데, 해제 당시 공사가 상당한 정도로 진척되어 이를 원상회복하는 것이 중대한 사회적·경제적 손실을 초래하고 완성된 부분이 도급인에게 이익이 되는 경우, 수급인은 해제한 상태 그대로 그 건물을 도급인에게 인도하고, 도급인은 인도받은 미완성 건물에 대한 보수를 지급하여야 한다.", "③ 민간공사 도급계약에 있어 수급인의 보증인은 특별한 사정이 없다면 선급금 반환의무에 대하여도 보증책임을 진다.", "④ 수급인이 완공기한 내에 공사를 완성하지 못한 채 공사를 중단하고 계약이 해제된 결과 완공이 지연된 경우, 지체상금발생의 종기는 계약이 실제로 해제·해지된 때를 기준으로 도급인이 다른 업자에게 의뢰하여 같은 건물을 완공할 수 있었던 시점까지이다."] }
];
    </script>
    <script>
/* 2022 법원 9급 등기사무 2교시 민사소송법 ①책형 */
window.__Q_민사소송법_2022_2 = [
    { num: 1, title: "【문 1】다음 설명 중 가장 옳지 않은 것은?(다툼이 있는 경우 판례에 의하고, 전원합의체 판결의 경우 다수의견에 의함. 이하[문1∼문25]까지 같음)", box: "", opts: ["①참칭 대표자를 대표자로 표시하여 소송을 제기한 결과 그 앞으로 소장 부본 및 변론 기일 통지서가 송달되어 변론 기일에 참칭 대표자의 불출석으로 자백 간주 판결이 선고된 경우에는 상대방에 대한 판결의 송달이 부적법하여 무효이므로 재심 사유에 해당하지 않는다.", "②제소자가 상대방의 주소를 허위로 기재함으로써 그 허위 주소로 소송 서류가 송달되어 그로 인하여 상대방 아닌 다른 사람이 그 서류를 받아 자백 간주의 형식으로 제소자 승소의 판결이 선고되고 그 판결 정본 역시 허위의 주소로 보내어져 송달된 것으로 처리된 경우에는 상대방에 대한 판결의 송달은 부적법하여 무효이므로 상대방은 아직도 판결 정 본의 송달을 받지 않은 상태에 있어 이에 대하여 상소를 제기할 수 있을 뿐만 아니라, 위 사위 판결에 기하여 부동산에 관한 소유권 이전 등기나 말소 등기가 경료된 경우에는 별 소로서 그 등기의 말소를 구할 수도 있다.", "③당사자가 상대방의 주소 또는 거소를 알고 있었음에도 소재 불명 또는 허위의 주소나 거소로 하여 소를 제기한 탓으로 공시 송달의 방법에 의하여 판결 정 본이 송달된 때에는 재심을 제기할 수 있다.", "④대여금 중 일부를 변제 받고도 이를 속이고 대여금 전액에 대하여 소송을 제기하여 승소 확정 판결을 받은 후 강제 집행에 의하여 위 금원을 수령한 채권자에 대하여, 채무자가 그 일부 변제 금 상당액은 법률상 원인 없는 이득으로서 반환되어야한다고 주장하면서 부당 이득 반환 청구를 하는 경우, 위 확정 판결이 재심의 소 등으로 취소되지 아니하는 한 위 확정 판결의 강제 집행으로 교부 받은 금원을 법률상 원인 없는 이득이라고 할 수 없다."] },
    { num: 2, title: "【문 2】자유심증주의에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["①당사자 일방이 증명을 방해하는 행위를 한 경우 증명 책임이 전환된다.", "②상대방의 부지중 비밀로 대화를 녹음한 녹음 테이프는 위법하게 수집된 증거이므로 증거 능력이 없다.", "③당사자가 부지로서 다툰 서 증에 관하여 거 증자가 특히 그 성립을 증명하지 아니한 경우라도 법원은 다른 증거에 의하지 않고 변론의 전 취지를 참작하여 자유 심증으로써 그 성립을 인정할 수 있다.", "④신체 감정에 관한 감정인의 감정 결과는 증거 방법의 하나에 불과하고, 법관은 당해 사건에서 모든 증거를 종합하여 자유로운 심증에 의하여 특정의 감정 결과와 다르게 노동 능력 상실률을 판단할 수 있으나, 당사자는 주장 ․증명을 통하여 그 감정 결과의 당부를 다툴 수 없다."] },
    { num: 3, title: "【문 3】반소에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①본 소가 취하된 경우 피고는 원고의 동의 없이 반소를 취하할 수 있다.", "②본 소가 각하된 경우 원고의 동의가 있어야 반소 취하의 효력이 발생한다.", "③항소심에서의 반소제기는 상대방의 심급의 이익을 해할 우려가 없더라도 상대방이 동의하지 않는 한 허용되지 않는다.", "④가 지급 물 반환 신청의 법적 성질은 예비적 반소에 해당한다."] },
    { num: 4, title: "【문 4】기판력에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①건물 소유권에 기한 물권적 청구권을 원인으로 하는 건물 명도 소송의 사실 심 변론 종결 뒤에 그 패소자인 건물 소유자로부터 건물을 매수하고 소유권 이전 등기를 마친 제3자는 민사 소송법 제218조 제1 항 소정의 변론 종결 뒤의 승계인에 해당한다고 할 수 없다.", "②전 소에서 피담보 채무의 변제로 양도 담보권이 소멸하였음을 원인으로 한 소유권 이전 등기의 회복 청구가 기각된 경우, 후소에서 장래 잔존 피담보 채무의 변제를 조건으로 소유권 이전 등기의 회복을 청구하는 것은 전소의 확정 판결의 기판력에 저촉된다.", "③소유권 확인 청구에 대한 판결이 확정된 후 다시 동일 피고를 상대로 소유권에 기한 물권적 청구권을 청구원인으로 하는 소송을 제기한 경우에는 전소의 확정 판결에서의 소유권의 존부에 관한 판단에 구속되어 당사자로서는 이와 다른 주장을 할 수 없을 뿐만 아니라 법원으로서도 이와 다른 판단은 할 수 없다.", "④가등기에 기한 소유권 이전 등기 절차의 이행을 명한 전 소확정 판결이 있은 후, 위 가등기만의 말소를 청구하는 것은 전 소확정 판결의 기판력에 저촉된다고 볼 수 없다."] },
    { num: 5, title: "【문 5】적시제출주의에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①재판장은 당사자의 의견을 들어 한 쪽 또는 양쪽 당사자에 대하여 특정한 사항에 관하여 주장을 제출하거나 증거를 신청할 기간을 정할 수 있다.", "②당사자가 민사 소송법 제146조의 규정을 어기어 고의 또는 중대한 과실로 공격 또는 방어 방법을 뒤늦게 제출함으로써 소송의 완결을 지연시키게하는 것으로 인정할 때에 법원은 상대방의 신청에 따라 결정으로 이를 각하할 수 있지만 직권으로 이를 각하할 수는 없다.", "③실기한 공격 ․방어 방법인지 여부를 판단할 때, 항소심에서 새로운 공격 ․방어 방법이 제출된 경우에는 특별한 사정이 없는 한 항소심뿐만 아니라 제1 심까지 통틀어 시기에 늦었는지 여부를 판단해야한다.", "④당사자가 제출한 공격 또는 방어 방법의 취지가 분명하지 아니한 경우에, 당사자가 필요한 설명을 하지 아니하거나 설명할 기일에 출석하지 아니하면 법원은 상대방의 신청에 따라 결정으로 이를 각하할 수 있다."] },
    { num: 6, title: "【문 6】당사자능력 및 당사자적격에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["①종중이 비법인 사단으로서의 실체를 갖추고 당사자로서의 능력이 있는지 여부는 소 제기 시를 기준으로 판단하여야한다.", "②총유 재산에 관한 소송은 비법인 사단이 그 명의로 사원 총회의 결의를 거쳐 하거나 또는 그 구성원 전원이 당사자가 되어 필수적 공동 소송의 형태로 할 수 있을 뿐이며, 비법인 사단이 사원 총회의 결의 없이 제기한 소송은 소 제기에 관한 특별 수권을 결하여 부적법하다.", "③말소 회복 등기와 양립할 수 없는 등기의 명의인은 등기상 이해관계 있는 제3자이므로 그 등기 명의인을 상대로 말소 회복 등기에 대한 승낙의 의사 표시를 구하는 청구가 가능하다.", "④금전 채권에 대하여 가압류가 있는 경우 가압류채무자는 제3채무자를 상대로 이행의 소를 제기할 수 없다."] },
    { num: 7, title: "【문 7】공동소송에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①통상 공동 소송인 가운데 한 사람에 대한 상대방의 소송 행위는 다른 공동 소송인에게 영향을 미치지 않는다.", "②부진정 연대 채무의 관계에 있는 채무자들을 공동 피고로 하여 이행의 소가 제기된 경우 그 소송은 예비적 ․선택적 공동 소송에 해당한다.", "③법원은 필수적 공동 소송인 가운데 일부가 누락된 경우 제1 심 변론 종결 시까지 원고의 신청에 따라 결정으로 피고를 추가하도록 허가할 수 있다.", "④필수적 공동 소송인 가운데 한 사람에 대한 상대방의 소송 행위는 공동 소송인 모두에게 효력이 미친다."] },
    { num: 8, title: "【문 8】전속관할에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①재심의 소는 재심을 제기할 판결을 한 법원의 전속 관할에 속한다.", "②전속 관할의 정함이 있는 소에서는 합의 관할이나 변론관할의 규정의 적용이 배제된다.", "③전속 관할의 규정을 위배하여 이송한 경우라도 당사자가 이송 결정에 대하여 즉시 항고를 하지 아니하여 확정된 이상 이송 결정의 기속력이 미치나, 심급 관할을 위반하여 상급 심 법원에 이송된 경우에는 이송 결정의 기속력이 미치지 않는다.", "④전속 관할을 어긴 경우는 절대적 상고 이유와 재심 사유에 해당한다."] },
    { num: 9, title: "【문 9】청구의 병합에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["①채권자가 본래적 급부 청구에다가 집행 불능을 대비한 전보 배상 청구를 병합하여 소구한 경우 양자는 주위적 ・예비적 병합에 해당한다.", "②병합의 형태가 선택적 병합인지 예비적 병합인지는 당사자의 의사가 아닌 병합 청구의 성질을 기준으로 판단한다.", "③선택적 병합에서 제1 심 법원이 선택적 청구 중 하나만을 판단하여 기각하고 나머지 청구에 대하여는 아무런 판단을 하지 않은 경우 재판의 누락에 해당하므로 항소가 제기되었더라도 그 부분은 제1 심 법원에 그대로 계속된다.", "④통상의 민사 사건과 가처분에 대한 이의 사건은 절차의 성격이 유사하므로 병합할 수 있다."] },
    { num: 10, title: "【문 10】필수적 공동소송에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["①민법상 조합인 공동 수급 체가 경쟁 입찰에 참가하였다가 다른 경쟁 업체가 낙찰자로 선정된 경우, 그 공동 수급 체의 구성원 중 1 인이 그 낙찰자 선정이 무효임을 주장하며 단독으로 무효 확인의 소를 제기하는 것은 부적법하다.", "②공유물 분할 판결에서 상소 기간은 각 공동 소송인 개별로 진행되는 것이므로, 일부 공유자에 대하여 상소 기간이 만료된 경우 그 공유자에 대한 판결 부분이 분리 ․확정된다.", "③공동 상속인이 다른 공동 상속인을 상대로 어떤 재산이 상속 재산임의 확인을 구하는 소는 고유 필수적 공동 소송이고, 고유 필수적 공동 소송에서는 원고들 일부의 소 취하 또는 피고들 일부에 대한 소취하는 특별한 사정이 없는 한 그 효력이 생기지 않는다.", "④타인 소유의 토지 위에 설치되어 있는 공작물을 철거할 의무가 있는 수인(數人)을 상대로 그 공작물의 철거를 청구하는 소송은 고유 필수적 공동 소송이다."] },
    { num: 11, title: "【문 11】확인의 소에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①과거의 법률 관계에 대한 확인을 구하는 것이 허용되는 예외가 있다.", "②권리의 소멸 시효 완성이 임박한 경우 시효 중단을 위한 소제기가 있음에 대한 확인을 구할 수 있다.", "③근저당권 설정자가 근저당권 설정 등기의 말소를 구함과 함께 근저당권 설정 계약에 기한 피담보 채무가 존재하지 아니함의 확인을 구하는 경우 피담보 채무가 존재하지 아니함의 확인을 구하는 것은 확인의 이익이 있다고 할 수 없다.", "④피고가 권리 관계를 다투어 원고가 확인의 소를 제기하였고 당해 소송에서 피고가 권리 관계를 다툰 바 있더라도 항소심에 이르러 피고가 권리 관계를 다투지 않는다면 더 이상 확인의 이익이 있다고 할 수 없다."] },
    { num: 12, title: "【문 12】화해권고결정에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①법원은 소송에 계속 중인 사건에 대하여 직권으로 당사자의 이익, 그 밖의 모든 사정을 참작하여 청구의 취지에 어긋나지 아니하는 범위 안에서 사건의 공평한 해결을 위한 화해 권고 결정을 할 수 있다.", "②당사자는 화해 권고 결정의 내용을 적은 조서 또는 결정 서의 정 본을 송달 받은 날부터 2주 이내에 이의를 신청할 수 있지만, 그 정본이 송달되기 전에 이의를 신청하는 것은 부적법하다.", "③어느 당사자가 화해 권고 결정에 대해 이의를 신청한 때에는 이의 신청의 상대방에게 이의 신청서의 부본을 송달하여야한다.", "④본안에 대한 종국 판결이 있은 뒤에‘원고는 소를 취하하고, 피고는 이에 동의한다’는 내용의 화해 권고 결정이 확정되어 소송이 종결된 경우 소 취하한 경우와 마찬가지로 재 소 금지의 효력이 있다."] },
    { num: 13, title: "【문 13】소송상 특별대리인에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①미성년자 ․피한정후견인 ․피성년 후견인을 위한 특별 대리인은 대리권 있는 후견인과 같은 권한이 있고, 그 대리권의 범위에서 법정 대리인의 권한이 정지된다.", "②의사 능력이 없는 사람의 특정 후견인 또는 임의 후견인은 의사 능력이 없는 사람의 소송 수행을 위한 특별 대리인 선임을 신청할 수 없다.", "③법인 또는 법인 아닌 사단의 소송법상 특별 대리인은 그 대표자와 동일한 권한을 가지므로, 특별한 사정이 없는 한 선임되어 수행하는 소송에서 상소를 제기할 권한뿐만 아니라 이를 취하할 권한도 가진다.", "④특별 대리인 선임 신청의 기각 결정에 대해서는 항고할 수 있지만, 선임 결정에 대해서는 항고할 수 없다."] },
    { num: 14, title: "【문 14】소송절차의 정지에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①당사자가 죽은 때에는 소송 대리인의 유무와 무관하게 소송 절차가 중단된다.", "②당사자인 법인이 합병에 의하여 소멸된 때에 소송 절차가 중단되지만, 소송 대리인이 있는 경우에는 그러하지 아니하다.", "③법원은 제척 또는 기피 신청이 있는 경우 그 재판이 확정될 때까지 소송 절차를 정지하여야하나, 제척 또는 기피 신청이 각하된 경우 또는 종국 판결을 선고하거나 긴급을 요하는 행위를 하는 경우에는 그러하지 아니하다.", "④천재지변으로 법원이 직무를 수행할 수 없는 때에 소송 절차는 그 사고가 소멸될 때까지 중지된다."] },
    { num: 15, title: "【문 15】공동소송참가 및 독립당사자참가에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①학교 법인의 이사회 결의 무효 확인의 소에 제3자는 공동 소송 참가를 할 수 없다.", "②채권자 대위 소송이 계속 중인 상황에서 다른 채권자가 동일한 채무자를 대위하여 채권자 대위권을 행사하면서 공동 소송 참가 신청을 할 경우, 양 청구의 소송 물이 동일하다면 참가 신청은 적법하다.", "③1심 판결에서 참가인의 독립 당사자 참가 신청을 각하하고 원고의 청구를 기각한 데 대하여 참가인은 항소 기간 내에 항소를 제기하지 아니하였고 원고만이 항소한 경우, 위 독립 당사자 참가 신청을 각하한 부분도 항소심으로 이 심된다.", "④독립당사자참가 소송에서, 본소가 피고 및 당사자 참가인의 동의를 얻어 적법하게 취하되면 그 경우 3면 소송 관계는 소멸하고, 당사자 참가인의 원 ․피고에 대한 소가 독립의 소로서 소송 요건을 갖춘 이상 그 소송 계속은 적법하며, 이 때 당사자 참가인의 신청이 비록 참가 신청 당시 당사자 참가의 요건을 갖추지 못하였다고 하더라도 이미 본 소가 소멸되어 3 면 소송 관계가 해소된 이상 종래의 3 면 소송 당시에 필요하였던 당사자 참가 요건의 구비 여부는 더 이상 가려볼 필요가 없다."] },
    { num: 16, title: "【문 16】소취하의 효과에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①본안에 대한 종국 판결이 있은 뒤에 소를 취하한 사람은 같은 소를 제기하지 못한다.", "②후소가 전소의 소송물을 선결적 법률 관계 내지 전제로 하는 것일 때에는 비록 소송 물은 다르지만 재소 금지의 취지와 목적에 비추어 후소는 전소와‘같은 소’로 보아 판결을 구할 수 없다고 보아야한다.", "③재소금지는 소 취하로 인하여 그동안 판결에 들인 법원의 노력이 무용화되고 종국 판결이 당사자에 의하여 농락당하는 것을 방지하기 위한 제재적 취지의 규정이므로, 본안에 대한 종국 판결이 있은 후 소를 취하한 자라 할지라도 이러한 취지에 반하지 아니하고 소 제기를 필요로 하는 정당한 사정이 있다면 다시 소를 제기할 수 있다고 봄이 상당하다.", "④본안에 관한 종국 판결이 있은 후 구청구를 신청구로 교환적 변경을 한 다음 다시 본래의 구청구로 교환적 변경을 한 경우에는 원고가 법원의 판결을 농락하려거나 재소를 남용할 의도가 없기 때문에 부적법하다고 볼 수 없다."] },
    { num: 17, title: "【문 17】재판상 자백에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①당사자 일방이 한 진술에 잘못된 계산이나 기재, 기타 이와 비슷한 표현상의 잘못이 있고, 잘못이 분명한 경우에는 비록 상대방이 이를 원용하였다고 하더라도 자백이 성립할 수 없다.", "②강제 경매 개시 결정에 대한 이의의 재판 절차에서는 민사 소송법상 재판상 자백의 규정이 준용되지 않으나, 임의 경매 개시 결정에 대한 이의의 재판 절차에서는 민사 소송법상 재판상 자백의 규정이 준용된다.", "③그 자백이 진실과 부합되지 않는 사실이 증명된 경우라면 변론 전체의 취지에 의하여 그 자백이 착오로 인한 것이라는 점을 인정할 수 있다.", "④법정 변제 충당의 순서 자체에 관한 진술이 비록 그 진술자에게 불리하더라도 이를 자백이라고 볼 수는 없다."] },
    { num: 18, title: "【문 18】소송위임에 의한 소송대리에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①소송상 화해나 청구의 포기에 관한 특별 수권이 되어 있다면 특별한 사정이 없는 한 그러한 소송 행위에 대한 수권만이 아니라 그러한 소송 행위의 전제가 되는 당해 소송 물인 권리의 처분이나 포기에 대한 권한도 수여되어 있다고 봄이 상당하다.", "②소송 대리인에 대하여 소 취하를 할 수 있는 대리권을 부여한 경우 상대방의 소 취하에 대한 동의권도 포함되어 있다고 봄이 상당하므로, 소송 대리인이 한 소 취하의 동의는 소송 대리권의 범위 내의 사항으로서 본인에게 그 효력이 미친다.", "③소송 위임(수권행위)은 소송 대리권의 발생이라는 소송법상의 효과를 목적으로 하는 단독 소송 행위로서 그 기초 관계인 의뢰인과 변호사 사이의 사법상의 위임 계약과는 성격을 달리하는 것이고, 의뢰인과 변호사 사이의 권리 의무는 수권 행위가 아닌 위임 계약에 의하여 발생한다.", "④가압류 사건을 수임 받은 변호사의 소송 대리권은 그 가압류 신청 사건에 관한 소송 행위뿐만 아니라 본안의 제소 명령을 신청할 권한에도 미치나, 상대방의 신청으로 발하여진 제소 명령 결정을 송달 받을 권한에까지는 미치지 않는다."] },
    { num: 19, title: "【문 19】소의 이익에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①채무자가 채권자에 대하여 채무 부담 행위를 하고 그에 관하여 강제 집행 승낙 문구가 기재된 공정 증서를 작성하여 준 후, 공정증서에 대한 청구 이의의 소를 제기하지 않고 공정 증서의 작성 원인이 된 채무에 관하여 채무 부존재 확인의 소를 제기한 경우, 그 목적이 오로지 공정 증서의 집행력 배제에 있는 것이 아닌 이상 청구 이의의 소를 제기할 수 있다는 사정만으로 채무 부존재 확인 소송이 확인의 이익이 없어 부적법하다고 할 것은 아니다.", "②단체의 구성원이 단체 내부 규정의 효력을 다투는 소는 당사자 사이의 구체적인 권리 또는 법률 관계의 존부 확인을 구하는 것이 아니므로 부적법하다.", "③법원의 가처분 결정에 기하여 그 가처분 집행의 방법으로 이루어진 처분 금지 가처분 등기는 집행 법원의 가처분 결정의 취소나 집행 취소의 방법에 의해서만 말소될 수 있는 것이어서 처분 금지 가처분 등기의 이행을 소구할 수 없다.", "④전 소확정 판결의 존부는 당사자 주장이 없더라도 법원이 직권으로 조사하여 판단해야하나, 당사자가 확정 판결의 존재를 사실 심 변론 종결 시까지 주장하지 않은 경우에는 상고심에서 새로이 주장 ․증명할 수는 없다."] },
    { num: 20, title: "【문 20】소송요건과 직권조사사항에 관한 다음 설명 중 가장 옳은 것은?", box: "", opts: ["①직권 조사 사항인 소송 요건에 관하여 항변이 없더라도 법원으로서는 그 판단의 기초 자료인 사실과 증거를 직권으로 탐지하여 그에 관하여 심리 ․조사할 의무가 있다.", "②종중이 당사자인 사건에 있어서 그 종중의 대표자에게 적법한 대표권이 있는지 여부는 직권 조사 사항이지만 자백의 대상이 될 수 있다.", "③소송 요건 중 부제소합의, 소취하계약, 상소 취하 계약은 피고의 주장을 기다려 비로소 조사하게 되는 항변 사항에 해당한다.", "④당사자가 주장하였거나 그 조사를 촉구하지 아니한 직권 조사 사항은 이를 판단하지 아니하였다고 하여도 민사 소송법 제451조 제9호에서 정한 재심 사유(판결에 영향을 미칠 중요한 사항에 관하여 판단을 누락한 때)에 해당하지 않는다."] },
    { num: 21, title: "【문 21】항소에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①항소권의 포기로 제1 심 판결이 확정된 후에 항소장이 제출되었음이 분명한 경우에도 원심 재판장은 항소장 각하 명령을 할 수 없고, 항소심 재판장이 항소 각하 판결을 하여야한다.", "②항소를 한 뒤의 항소권의 포기는 항소 취하의 효력도 가진다.", "③제1 심 법원이 피고의 답변서 제출을 간과한 채 무변론 판결을 선고함으로써 제1 심 판결 절차가 법률에 어긋난 경우 항소 법원은 제1 심 판결을 취소하여야한다.", "④항소 기간 경과 후에 항소 취하가 있는 경우에는 항소 기간 만료 시로 소급하여 제1 심 판결이 확정되나, 항소 기간 경과 전에 항소 취하가 있는 경우에는 판결은 확정되지 아니하고 항소 기간 내라면 항소인은 다시 항소의 제기가 가능하다."] },
    { num: 22, title: "【문 22】준비서면에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①단독 사건의 변론은 서면으로 준비하지 아니할 수 있으나, 상대방이 준비하지 아니하면 진술할 수 없는 사항은 서면으로 준비하여야한다.", "②준비서면에 취득 시효 완성에 관한 주장 사실이 기재되어 있다 하더라도 그 준비서면이 변론 기일에서 진술된 흔적이 없다면 취득 시효 완성의 주장에 대한 판단 누락의 위법이 있다 할 수 없다.", "③준비서면은 그 것에 적힌 사항에 대하여 상대방이 준비하는 데 필요한 기간을 두고 제출하여야하며, 법원은 상대방에게 그 부본을 송달하여야한다.", "④단독 사건에서는 미리 준비 서면에 기재하지 아니한 증인을 상대방이 변론 기일에 출석하지 아니한 채 재정 증인으로 증거 조사를 하고 증거로 채택하면 위법하다."] },
    { num: 23, title: "【문 23】처분권주의에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①토지 임대차 종료 시 임대인의 건물 철거와 그 부지 인도 청구에는 건물 매수 대금 지급과 동시에 건물 명도를 구하는 청구가 포함되어 있으므로, 청구 취지 변경 없이 법원은 상환 이행 판결을 할 수 있다.", "②매수인이 단순히 소유권 이전 등기 청구만을 하고 매도인이 동시 이행의 항변을 한 경우 법원이 대금 수령과 상환으로 소유권 이전 등기 절차를 이행할 것을 명하는 것은 그 청구 중에 대금 지급과 상환으로 소유권 이전 등기를 받겠다는 취지가 포함된 경우에 한하므로, 그 청구가 반대 급부 의무가 없다는 취지임이 분명한 경우에는 청구를 기각하여야한다.", "③근저당권이 담보하는 피담보 채권 액의 범위에 관하여 당사자 사이에 다툼이 있어 잔존 피담보 채권이라고 주장하는 금원의 수령과 상환으로 근저당권 설정 등기의 말소를 구하는 경우, 소송 과정에서 밝혀진 잔존 피담보 채권 액의 지급을 조건으로 말소를 구하는 취지도 포함되었다고 봄이 상당하고, 이는 장래 이행의 소로서 미리 청구할 이익이 있다.", "④불법 행위를 원인으로 한 손해 배상 청구에 대하여 채무 불이행을 인정하여 손해 배상을 명한 것은 위법하다."] },
    { num: 24, title: "【문 24】중복제소금지에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①먼저 제기된 소송에서 상계 항변을 제출한 다음 그 소송 계속 중에 자동 채권과 동일한 채권에 기한 소송을 별도의 소나 반 소로 제기하는 것도 가능하다.", "②중복 제소 금지의 원칙에 위배되어 제기된 소에 대한 판결이나 그 소송 절차에서 이루어진 화해라도 확정된 경우에는 당연무효라고 할 수는 없다.", "③채무자가 제3 채무자를 상대로 제기한 이행의 소가 법원에 계속되어 있는 경우, 압류 채권자가 제3 채무자를 상대로 제기한 추심의 소는 채무자가 제기한 이행의 소에 대한 관계에서 중 복제 소에 해당하지 않는다.", "④채권자가 채무 인수자를 상대로 한 채무 이행 청구 소송이 계속 중, 채무인수자가별소로그채무의 부존재 확인을 구하는 소를 제기하는 것은 중복 제소에 해당하여 부적법하다."] },
    { num: 25, title: "【문 25】중간확인의 소에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①중간 확인의 소를 제기할 때에는 서면으로 하여야하고, 해당 서면은 상대방에게 송달하여야한다.", "②재심의 소송 절차에서 중간 확인의 소를 제기하는 것은 재심 청구가 인용될 것을 전제로 하여 재심 대상 소송의 본안 청구에 대하여 선결 관계에 있는 법률 관계의 존부의 확인을 구하는 것이므로, 재심 사유가 인정되지 않아서 재심 청구를 기각하는 경우에는 중간 확인의 소의 심판 대상인 선 결적 법률 관계의 존부에 관하여 심리할 필요가 없다.", "③중간 확인의 소는 항소심에서도 제기할 수 있다.", "④중간 확인의 소에 대한 판단은 종국 판결의 주문이 아닌 판결의 이유에 기재하여도 무방하다."] },
];
    </script>
    <script>
/* 2022 법원 9급 등기사무 2교시 상법 ①책형 */
window.__Q_상법_2022_2 = [
    { num: 1, title: "【문 1】다음 설명 중 가장 옳지 않은 것은?(다툼이 있는 경우 판례에 의하고, 전원합의체 판결의 경우 다수의견에 의함. 이하[문1∼문25]까지 같음)", box: "", opts: ["①주주 총회에서 선임된 감사가 회사와의 명시적 또는 묵시적 약정에 따라 업무를 다른 감사 등에게 포괄적으로 위임하고 감사로서의 실질적인 업무를 수행하지 않는 경우라 하더라도, 특별한 사정이 없다면, 소극적인 직무 수행 사유만을 가지고 감사로서의 자격을 부정하거나 주주 총회 결의에서 정한 보수 청구권의 효력을 부정하기는 어렵다.", "②감사가 회사에 대하여 제공하는 반대급부와 지급 받는 보수 사이에는 합리적 비례 관계가 유지되어야하므로 보수가 합리적인 수준을 벗어나서 현저히 균형성을 잃을 정도로 과다하거나, 오로지 보수의 지급이라는 형식으로 회사의 자금을 개인에게 지급하기 위한 방편으로 감사로 선임하였다는 등의 특별한 사정이 있는 경우에는 보수 청구권의 일부 또는 전부에 대한 행사가 제한되고 회사는 합리적이라고 인정되는 범위를 초과하여 지급된 보수의 반환을 구할 수 있다.", "③감사 업무와 관련하여 회계 감사에 관한 상법상의 감사와「주식회사의 외부 감사에 관한 법률」상의 감사인에 의한 감사는 일부 중복되는 면이 있기는하나 상호 독립적인 것이므로 외부 감사인에 의한 감사가 있다고 해서 상법상 감사의 감사 의무가 면제되거나 경감되지 않는다.", "④법원에서 회사의 일시 대표 이사를 선임한 경우라 하더라도, 상법 제394조 제1 항에 따라 이사와 회사 사이의 소에서는 감사가 회사를 대표해야하므로, 회사가 주주 총회에서 이사로 선임된 자를 상대로 그 이사 선임 결의의 부존재를 주장하면서 이 사지 위의 부존재 확인을 구하는 소에서 위 일 시 대표 이사가 회사를 대표하였다면 그 소는 부적법하다."] },
    { num: 2, title: "【문 2】이사에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①이사가 그 지위에 기하여 주주 총회 결의 취소의 소를 제기하였다가 소송 계속 중에 사망하였거나 사실 심 변론 종결 후에 사망하였다면, 그 소송은 이사의 사망으로 중단되지 않고 그대로 종료된다.", "②임기 만료로 퇴임한 이사라 하더라도 새로 선임된 이사의 취임 시까지 이사로서의 권리 의무를 가지게 될 수 있으므로, 상법 제385조 제1 항에 따라 주주 총회의 특별 결의로 해임할 수 있다고 정하고 있는‘이사’에는‘임기 만료 후 이사로서의 권리 의무를 행사하고 있는 퇴임 이사’도 포함된다고 보아야한다.", "③회사 업무의 전반을 총괄하여 다른 이사의 업무 집행을 감시 ․감독하여야할 지위에 있는 대표 이사가 회사의 목적이나 규모, 영업의 성격 및 법령의 규제 등에 비추어 높은 법적 위험이 예상되는 경우임에도 이와 관련된 내부 통제 시스템을 구축하고 그것이 제대로 작동되도록하기 위한 노력을 전혀 하지 않거나 위와 같은 시스템을 통한 감시 ․감독 의무의 이행을 의도적으로 외면한 결과 다른 이사 등의 위법한 업무 집행을 방지하지 못하였다면, 이는 대표 이사로서 회사 업무 전반에 대한 감시 의무를 게을리 한 것이라고 할 수 있다.", "④유한 회사의 사원 총회에서 임용 계약의 내용으로 이미 편입된 이사의 보수를 감액하거나 박탈하는 결의를 하더라도, 이러한 사원 총회 결의는 결의 자체의 효력과 관계 없이 이사의 보수 청구권에 아무런 영향을 미치지 못한다."] },
    { num: 3, title: "【문 3】상호에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①상법 제22조(상호 등기의 효력)는, 동일한 특별시 ․광역시 ․시 또는 군 내에서는 동일한 영업을 위하여 타인이 등기한 상호 또는 확연히 구별할 수 없는 상호의 등기를 금지하는 효력을 가지고, 그와 같은 상호가 등기된 경우에는 위 규정을 근거로 하여 선등기자가 후등기자를 상대로 그와 같은 등기의 말소를 소로써 청구할 수 있다.", "②“누구든지 부정한 목적으로 타인의 영업으로 오인할 수 있는 상호를 사용하지 못한다.”라고 규정한 상법 제23조 제1 항의 취지는 일반 거래 시장에서 상호에 관한 공중의 오인 ․혼동을 방지하여 이에 대한 신뢰를 보호함과 아울러 상호권자가 타인의 상호와 구별되는 상호를 사용할 수 있는 이익을 보호하는 데 있다.", "③어떤 상호가 상법 제23조 제1 항에서 정한‘타인의 영업으로 오인할 수 있는 상호’에 해당하는지를 판단할 때에는 두 상호 전체를 비교 관찰하여 각 영업의 성질이나 내용, 영업 방법, 수요자층 등에서 서로 밀접한 관련을 가지고 있는 경우로서 일반인 이 두 업무의 주체가 서로 관련이 있는 것으로 생각하거나 또는 그 타인의 상호가 현저하게 널리 알려져 있어 일반인으로부터 기업의 명성으로 견고한 신뢰를 획득한 경우에 해당하는지 여부를 종합적으로 고려하여야한다.", "④상법 제23조 제1 항에 위반하여 상호를 사용하는 자가 있는 경우에 이로 인하여 손해를 받을 염려가 있는 자 또는 상호를 등기한 자는 그 폐지를 청구할 수 있으나, 폐지를 청구할 경우 손해 배상의 청구는 제한된다."] },
    { num: 4, title: "【문 4】회사의 법인격에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①회사가 외형상으로는 법인의 형식을 갖추고 있으나 법인의 형태를 빌리고 있는 것에 지나지 아니하고 실질적으로는 완전히 그 법인 격의 배후에 있는 타인의 개인 기업에 불과하거나 그것이 배후자에 대한 법률 적용을 회피하기 위한 수단으로 함부로 이용되는 경우에는, 회사는 물론 그 배후자인 타인에 대하여도 회사의 행위에 관한 책임을 물을 수 있다.", "②회사가 그 법인 격의 배후에 있는 타인의 개인 기업에 불과한지 여부의 판단은 원칙적으로 문제가 되고 있는 법률 행위나 사실 행위를 한 시점을 기준으로 한다.", "③회사와 개인이 별개의 인격체임을 내세워 회사 설립 전 개인의 채무 부담 행위에 대한 회사의 책임을 부인하는 것이 심히 정의와 형평에 반한다고 인정되는 때에는 회사에 대하여 회사 설립 전에 개인이 부담한 채무의 이행을 청구하는 것도 가능하다.", "④기존 회사가 채무를 면탈할 의도로 기업의 형태 ․내용이 실질적으로 동일한 신설 회사를 설립한 경우이는 회사 제도를 남용한 것에 해당하므로, 기존 회사의 채권자는 위 두 회사 어느 쪽에 대해서도 채무의 이행을 청구할 수 있지만, 기존 회사의 자산이 기업의 형태 ․내용이 실질적으로 동일한 다른 회사로 바로 이전되지 않고, 기존 회사에 정당한 대가를 지급한 제3자에게 이전되었다가 다시 다른 회사로 이전되었다면, 기존 회사의 채권자는 다른 회사에 채무 이행을 청구할 수 없다."] },
    { num: 5, title: "【문 5】영업양도에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①영업 양도 계약이 체결된 경우 양도인은 경 업 금지 의무를 부담하는데, 당사자 간의 약정이 있으면 그에 의하고 약정이 없으면 동일한 특별시 ․광역시 ․시 ․군과 인접 특별시 ․광역시 ․시 ․군에서 10년간 동종의 영업을 할 수 없다.", "②영업 양수인이 양도인의 상호를 계속 사용하는 경우에도, 양도인과 양수인이 지체 없이 제3자에 대하여 양수인이 양도인의 채무에 대한 책임이 없음을 통지한 경우에는 양도인의 영업으로 인한 제3자의 채권에 대하여 양 수인은 책임이 없다.", "③영업 양수인이 양도인의 채무에 대하여 상법 규정에 의하여 변제의 책임이 있는 경우에도, 양도인의 제3자에 대한 채무는 상사 시효가 적용되어 영업 양도 후 5년이 경과하면 소멸한다.", "④영업이 양도되면 반대의 특약이 없는 한 양도인과 근로자 간의 근로 관계도 원칙적으로 양수인에게 승계된다."] },
    { num: 6, title: "【문 6】상법상 대리상에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①어떤 자가 제조자 ․공급자와 사이에 대리점 계약이라고 하는 명칭의 계약을 체결하였다고 해서 곧바로 상법 제87조의 대리 상이 되는 것은 아니고, 그 자가 대리 상인지 여부를 판단하기 위해서는 그 계약 내용을 실질적으로 살펴야한다.", "②상법 제92조의 2 제1 항은, 대리상이 계약 존속 중에 획득하거나 현저히 증가시킨 고객 관계로 인하여 계약 종료 후에도 본인은 이익을 얻게 되나 대리상은 더 이상 아무런 이익을 얻지 못하게 되는 상황을 염두에 두고, 형평의 원칙상 대리상의 보호를 위하여 보상 청구권을 인정하고 있다.", "③상법 제92조의 2 제1 항에서 정한 대리상의 보상 청구권의 입법 취지와 목적 등을 고려한다면, 위 규정을 상법상 대리상 아닌 자에 대하여까지 유추 적용할 수는 없다.", "④대리상 계약의 존속 기간을 약정하지 아니한 때에는 각 당사자는 2월 전에 예고하고 대리상 계약을 해지할 수 있으나, 존속 기간 약정의 유무에 불구하고 부득이한 사정이 있는 때에는 각 당사자는 언제든지 계약을 해지할 수 있다."] },
    { num: 7, title: "【문 7】상법상 합병에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①합병 후 존속하는 회사가 합병으로 인하여 발행하는 신주 및 이전하는 자기 주식의 총수가 그 회사의 발행 주식 총수의 100분의 5를 초과하지 아니하는 경우에는 그 존속하는 회사의 주주 총회의 승인은 이를 이사회의 승인으로 갈음할 수 있다.", "②합병할 회사의 일방이 합병 후 존속하는 경우에 합병으로 인하여 소멸하는 회사의 총 주주의 동의가 있거나 그 회사의 발행 주식 총수의 100분의 90 이상을 합병 후 존속하는 회사가 소유하고 있는 때에는 합병으로 인하여 소멸하는 회사의 주주 총회의 승인은 이를 이사회의 승인으로 갈음할 수 있다.", "③회사는 합병에 대한 주주 총회의 승인 결의가 있은 날부터 2주 내에 채권자에 대하여 합병에 이의가 있으면 1월 이상의 기간 내에 이를 제출할 것을 공고하고 알고 있는 채권자에 대하여는 따로따로 이를 최고하여야한다.", "④합병 무효는 각 회사의 주주 ㆍ이사 ㆍ감사 ㆍ청산 인 ㆍ파산 관 재인 또는 합병을 승인하지 아니한 채권자에 한하여 소만으로 이를 주장할 수 있고, 이는 합병 등기가 있은 날로부터 6월 내에 제기하여야한다."] },
    { num: 8, title: "【문 8】상법 제59조의 유질약정에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①상행위로 인하여 생긴 채권을 담보하기 위한 질권 설정 계약에 대해서는 유질 약정이 허용된다.", "②유질 약정이 포함된 질권 설정 계약이 체결된 경우, 질권의 실행 방법이나 절차는 원칙적으로 질권 설정 계약에서 정한 바에 따라야한다.", "③질권 설정 계약에 포함된 유질 약정이 상법 제59조에 따라 유효하기 위해서는 질권 설정 계약의 피담보 채권이 상행위로 인하여 생긴 채권일 뿐만 아니라 질권 설정자는 상인이어야한다.", "④일방적 상행위로 생긴 채권을 담보하기 위한 질권에 대해서도 유질 약정을 허용한 상법 제59조가 적용된다."] },
    { num: 9, title: "【문 9】주식회사의 분할에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①회사 분할의 경우, 분할되는 회사는 주주 총회의 승인 결의가 있은 날로부터 2주 내에 알고 있는 채권자에게 분할에 이의가 있으면 일정한 기간 내에 이의를 제출할 것을 최고하는 등의 채권자 보호 절차를 취하여야한다.", "②회사 분할의 경우, 개별 최고가 필요한‘회사가 알고 있는 채권자’라 함은 채권자가 누구이고 그 채권이 어떠한 내용의 청구권인지가 대체로 회사에게 알려져 있는 채권자를 의미하는데, 회사의 장부 기타 근거에 의하여 그 성명과 주소가 회사에 알려져 있는 자는 이에 해당하지만, 회사 대표 이사 개인이 알고 있는 채권자는 이에 포함된다고 볼 수 없다.", "③분할 회사, 단순 분할 신설 회사, 분할 승계 회사 또는 분할 합병 신설 회사는 분할 또는 분할 합병 전의 분할 회사 채무에 관하여 연대하여 변제할 책임이 있다.", "④분할 또는 분할 합병으로 인하여 설립되는 회사 또는 존속하는 회사가 채권자에게 부담하는 연대 채무의 소멸 시효 기간과 기산 점은 분할 또는 분할 합병 전의 회사가 채권자에게 부담하는 채무와 동일하다."] },
    { num: 10, title: "【문 10】상사유치권에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①상사 유치권은 민사 유치권과 달리 그 피담보 채권이‘목적물에 관하여’생긴 것일 필요는 없지만 유치권의 대상이 되는 물건은‘채무자 소유’일 것으로 제한되어 있다.", "②유치권의 불가분성을 정한 민법 제321 조(유치권자는 채권 전부의 변제를 받을 때까지 유치 물 전부에 대하여 그 권리를 행사할 수 있다)의 규정은 상법 제58조의 상사 유치권에는 적용되지 않는다.", "③채무자 소유의 부동산에 관하여 이미 선행 저당권이 설정되어 있는 상태에서 채권자의 상사 유치권이 성립한 경우, 상사 유치권 자는 채무자 및 그 이후 그 채무자로부터 부동산을 양수하거나 제한 물권을 설정 받는 자에 대해서는 대항할 수 있지만, 선행 저당권자 또는 선행 저당권에 기한 임의 경매 절차에서 부동산을 취득한 매수인에 대한 관계에서는 그 상사 유치권으로 대항할 수 없다.", "④상사 유치권은 목적물과 피담보 채권 사이의 견 련 관계를 요구하는 민사 유치권보다 그 인정 범위가 현저하게 광범위하다."] },
    { num: 11, title: "【문 11】상법상 신주발행에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①신주 발행의 무효는 주주 ․이사 또는 감사에 한하여 신주를 발행한 날부터 6월 내에 소만으로 주장할 수 있다.", "②신주 발행 무효의 소에서 신주를 발행한 날부터 6월의 출소 기간이 경과한 후에는 새로운 무효 사유를 추가하여 주장할 수 없다.", "③신주 등의 발행에서 주주 배정 방식과 제3자 배정 방식을 구별하는 기준은 회사가 신주 등을 발행함에 있어서 주주들에게 그들의 지분 비율에 따라 신주 등을 우선적으로 인수할 기회를 부여하였는지 여부에 따라 객관적으로 결정되어야하고, 신주 등의 인수권을 부여 받은 주주들이 실제로 인수권을 행사함으로써 신주 등을 배정 받았는지 여부에 좌우되는 것은 아니다.", "④회사가 주주 배정 방식에 의하여 신주를 발행하려고하였다면, 주주가 인수를 포기하거나 청약을 하지 아니함으로써 그 인수권을 잃은 경우라 하더라도 회사가 그 실권된 신주를 제3자에게 발행하기 위해서는 회사 정관에 반드시 근거 규정이 있어야한다."] },
    { num: 12, title: "【문 12】상사매매에 관한 다음 설명 중 가장 옳지 않은 것은?", box: "", opts: ["①상인 간의 매매에 있어서 매수인이 목적물을 수령한 때에는 지체 없이 이를 검사하여야하며 하자 또는 수량의 부족을 발견한 경우에는 즉시 매도인에게 그 통지를 발송하지 아니하면 이로 인한 계약 해제, 대금 감액 또는 손해 배상을 청구하지 못한다.", "②매수인이 목적물의 수령을 거부하는 경우에는 매도인은 그 물건을 공탁하거나 상당한 기간을 정하여 최고한 후 법원의 허가를 얻어 목적물을 경매할 수 있다.", "③상인 간의 매매에 있어서 매매의 성질 또는 당사자의 의사 표시에 의하여 일정한 일시 또는 일정한 기간 내에 이행하지 아니하면 계약의 목적을 달성할 수 없는 경우에 당사자의 일방이 이행 시기를 경과한 때에는 상대방은 즉시 그 이행을 청구하지 아니하면 계약을 해제한 것으로 본다.", "④매매의 목적물에 즉시 발견할 수 없는 하자가 있는 경우, 목적물 수령 일부터 3년까지 매도인이 책임지도록한 당사자 간 약정은 유효하다."] },
    // __SANG_REST__
];
    </script>
    <script>
/* 2022 법원 9급 등기사무 2교시 부동산등기법 ①책형 */
window.__Q_부동산등기법_2022_2 = [
  // ... 중략: 원본 djagi_2022_2_budeung.js의 1~25번 문항 전체를 그대로 붙여넣어야 합니다 ...
];
    </script>
    <script>
        if (typeof quizBank !== "undefined") {
            quizBank["2022"].국어 = typeof window.__Q_국어_2022 !== "undefined" ? window.__Q_국어_2022 : [];
            quizBank["2022"].한국사 = typeof window.__Q_한국사_2022 !== "undefined" ? window.__Q_한국사_2022 : [];
            quizBank["2022"].영어 = typeof window.__Q_영어_2022 !== "undefined" ? window.__Q_영어_2022 : [];
            if (typeof window.__Q_민법_2022_2 !== "undefined") quizBank["2022_2"].민법 = window.__Q_민법_2022_2;
            if (typeof window.__Q_민사소송법_2022_2 !== "undefined") quizBank["2022_2"].민사소송법 = window.__Q_민사소송법_2022_2;
            if (typeof window.__Q_상법_2022_2 !== "undefined") quizBank["2022_2"].상법 = window.__Q_상법_2022_2;
            if (typeof window.__Q_부동산등기법_2022_2 !== "undefined") quizBank["2022_2"].부동산등기법 = window.__Q_부동산등기법_2022_2;
            quizBank["2023"].헌법 = typeof window.__Q_헌법_2023 !== "undefined" ? window.__Q_헌법_2023 : [];
            quizBank["2023"].국어 = typeof window.__Q_국어_2023 !== "undefined" ? window.__Q_국어_2023 : [];
            quizBank["2023"].한국사 = typeof window.__Q_한국사_2023 !== "undefined" ? window.__Q_한국사_2023 : [];
            quizBank["2023"].영어 = typeof window.__Q_영어_2023 !== "undefined" ? window.__Q_영어_2023 : [];
            if (typeof window.__Q_민법_2023_2 !== "undefined") quizBank["2023_2"].민법 = window.__Q_민법_2023_2;
            if (typeof window.__Q_민사소송법_2023_2 !== "undefined") quizBank["2023_2"].민사소송법 = window.__Q_민사소송법_2023_2;
            if (typeof window.__Q_상법_2023_2 !== "undefined") quizBank["2023_2"].상법 = window.__Q_상법_2023_2;
            if (typeof window.__Q_부동산등기법_2023_2 !== "undefined") quizBank["2023_2"].부동산등기법 = window.__Q_부동산등기법_2023_2;
            fillSubjectSelect();
            if (document.getElementById("yearSelect").value) {
                renderQuiz();
            }
        }
    </script>
</body>
</html>
