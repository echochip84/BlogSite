---
title: "집 결로·곰팡이·누수 원인 자가진단기"
description: "물기와 곰팡이가 생긴 위치·계절·물방울 패턴 5가지를 선택하면 결로인지 배관 누수인지 즉시 판정하고, 임대인 수선 의무 여부와 대응 순서를 알려드립니다."
summary: "벽지 젖음과 곰팡이가 생활 결로인지, 외벽 단열 하자인지, 윗집·배관 누수인지 5가지 증상으로 즉시 감별하는 무료 자가진단 도구입니다."
date: 2026-12-16T20:39:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/mold-leak-diagnosis/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "집 결로·곰팡이·누수 원인 자가진단기",
  "url": "https://plainpedia.com/homesense/tools/mold-leak-diagnosis/",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "증상 위치, 계절성, 번짐 형태 5가지 항목으로 결로·외벽누수·배관누수를 구분하고 책임 주체와 대응법을 안내하는 무료 진단기"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.95rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #0284c7; background: rgba(2, 132, 199, 0.06); }
.pp-res h3 { margin: 0 0 8px; font-size: 1.15rem; }
</style>

결로와 누수는 겉모습이 비슷하지만 **해결법과 수리비 부담 주체(집주인 vs 세입자 vs 윗집)**가 완전히 다릅니다. 아래 5가지 증상을 선택해 원인을 바로 판별하세요.

<div class="pp-tool-box" id="ml-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="ml-loc">1. 물기·곰팡이 발생 위치</label>
      <select id="ml-loc">
        <option value="window" selected>창틀 주변·베란다 외벽·붙박이장 뒤</option>
        <option value="ceiling">천장 중앙·조명 주변·욕실 위 천장</option>
        <option value="floor">바닥 장판 아래·걸레받이·벽 하단</option>
        <option value="wall_out">비 온 직후 외벽 균열·창호 실리콘 부근</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="ml-season">2. 주로 심해지는 시기</label>
      <select id="ml-season">
        <option value="winter" selected>겨울철(외부 영하·난방 가동 시)</option>
        <option value="rain">비 오는 날·장마철 직후</option>
        <option value="always">계절·날씨 무관하게 계속 젖음</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="ml-shape">3. 젖는 형태</label>
      <select id="ml-shape">
        <option value="wide" selected>벽면 전체가 넓게 축축하고 검은 점 곰팡이</option>
        <option value="spot">특정 한 지점에서 누런 물자국·물방울 떨어짐</option>
        <option value="line">창틀·균열을 따라 물줄기가 흘러내림</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="ml-meter">4. 모든 수도 잠근 후 계량기 별침</label>
      <select id="ml-meter">
        <option value="stop" selected>멈춰 있음 (또는 미확인)</option>
        <option value="move">아주 천천히라도 돌아감</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="ml-out"></div>
</div>

<script>
(function() {
  const els = ['ml-loc','ml-season','ml-shape','ml-meter'].map(id => document.getElementById(id));
  const out = document.getElementById('ml-out');

  function calc() {
    const [loc, season, shape, meter] = els.map(e => e.value);
    let title, prob, resp, steps;

    if (meter === 'move' || (loc === 'ceiling' && season === 'always') || (loc === 'floor' && season === 'always' && shape === 'spot')) {
      title = '배관 누수 (수도·온수·난방 배관) 가능성 매우 높음';
      prob = '긴급 점검 필요 — 방치 시 아랫집 피해 배상 위험';
      resp = '임대차의 경우 <strong>집주인(임대인) 수선 의무</strong>, 천장 누수는 <strong>윗집 또는 공용배관(관리사무소) 책임</strong> 가능성이 높습니다.';
      steps = [
        '누수 부위 날짜·시간이 보이게 사진·영상 증거를 먼저 촬영하세요.',
        '세입자는 즉시 집주인과 관리사무소에 문자(기록 남김)로 통지하세요.',
        '전문 누수탐지 업체(공압·청음·열화상)를 불러 원인 배관을 특정하고, 일상생활배상책임보험 적용 여부를 확인하세요.'
      ];
    } else if (season === 'rain' || loc === 'wall_out' || shape === 'line') {
      title = '외벽 방수·창호 코킹(실리콘) 노후로 인한 우수 누수';
      prob = '강수 연동 누수 — 공용부/외벽 보수 대상';
      resp = '아파트 외벽·창틀 외부 실리콘 누수는 <strong>집주인 또는 아파트 장기수선충당금(공용부)</strong> 처리 대상입니다.';
      steps = [
        '비가 올 때 물이 스며드는 정확한 지점과 창틀 코킹 균열을 촬영해 두세요.',
        '관리사무소에 외벽 코킹·방수 보수 일정과 공용부 하자 여부를 문의하세요.',
        '실내에서 실리콘만 덧바르는 임시 처방은 벽 내부에 물이 고이게 하므로 반드시 외부 코킹을 재시공해야 합니다.'
      ];
    } else {
      title = '단열 부족 + 실내 습도에 의한 결로·곰팡이';
      prob = '겨울철 온도차 결로 — 환기·단열 점검 우선';
      resp = '외벽 단열재 시공 불량 등 건물 구조 하자는 집주인 책임이나, 단순 환기 부족·가습 과다는 세입자 관리 책임으로 분쟁이 잦습니다.';
      steps = [
        '실내 습도계로 습도를 확인하고 40~50% 이하로 유지하세요(하루 2회 10분 맞통풍 + 제습기).',
        '외벽 맞닿은 가구(옷장·침대)는 벽에서 최소 5~10cm 띄워 공기 순환 통로를 확보하세요.',
        '벽지 속까지 검은 곰팡이가 번졌다면 락스 희석액·곰팡이 제거제로 표면 처리 후 완전 건조하고, 재발 시 열화상 점검으로 단열재 누락을 확인하세요.'
      ];
    }

    out.innerHTML =
      '<h3>판정: ' + title + '</h3>' +
      '<p style="margin:0 0 8px;font-size:0.9rem;"><strong>유형</strong>: ' + prob + '<br><strong>책임 구분</strong>: ' + resp + '</p>' +
      '<ol style="margin:0;padding-left:20px;font-size:0.9rem;">' +
      steps.map(s => '<li style="margin-bottom:4px;">' + s + '</li>').join('') +
      '</ol>';
  }

  els.forEach(el => el.addEventListener('change', calc));
  calc();
})();
</script>

## 함께 보면 좋은 하자·수리 가이드

- [벽 곰팡이 원인과 단계별 대응법](https://plainpedia.com/homesense/posts/wall-mold-cause-response/)
- [장마철 오기 전, 누수 취약 부위 점검 체크 6가지](https://plainpedia.com/homesense/posts/pre-monsoon-leak-inspection-points/)
- [하자담보책임과 하자보수보증, 입주자가 헷갈리는 3가지](https://plainpedia.com/homesense/posts/defect-liability-repair-deposit/)
- [평형·공정별 인테리어 견적 계산기](https://plainpedia.com/homesense/tools/interior-cost-calculator/)
