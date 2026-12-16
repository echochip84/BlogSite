---
title: "얼룩별 제거법 & 옷감별 세탁 처방기"
description: "옷감 소재(면·울·실크·패딩)와 얼룩 종류(커피·김치·기름·혈액·땀·볼펜)를 선택하면 절대 하면 안 되는 실수와 세제 조합, 단계별 제거 순서를 즉시 처방합니다."
summary: "얼룩 종류와 옷감 소재를 고르면 물 온도, 적합한 세제(중성·과탄산·주방세제), 절대 금지 실수를 한 번에 알려주는 무료 세탁 처방기입니다."
date: 2026-12-16T20:40:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/laundry-stain-guide/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "얼룩별 제거법 및 옷감별 세탁 처방기",
  "url": "https://plainpedia.com/homecraft/tools/laundry-stain-guide/",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "소재와 얼룩 종류에 따라 올바른 세제, 적정 물 온도, 금지 행동을 안내하는 무료 세탁 처방 도구"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.95rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #7c3aed; background: rgba(124, 58, 237, 0.06); }
.pp-warn { margin: 10px 0; padding: 10px 12px; border-radius: 8px; background: rgba(220, 38, 38, 0.09); border-left: 4px solid #dc2626; font-size: 0.9rem; }
</style>

얼룩 제거 실패의 대부분은 **단백질 얼룩에 뜨거운 물을 쓰거나, 울·실크에 과탄산소다(알칼리)를 쓰는 실수**에서 생깁니다. 옷감과 얼룩을 선택해 안전한 처방을 바로 확인하세요.

<div class="pp-tool-box" id="ls-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="ls-fabric">1. 옷감 소재</label>
      <select id="ls-fabric">
        <option value="cotton" selected>면·린넨·일반 혼방 (흰옷/유색)</option>
        <option value="wool">울·캐시미어·실크 (동물성 섬유)</option>
        <option value="poly">기능성·폴리에스터·패딩</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="ls-stain">2. 얼룩 종류</label>
      <select id="ls-stain">
        <option value="coffee" selected>커피·차·와인 (탄닌계)</option>
        <option value="kimchi">김치국물·고추장·카레 (지용성+색소)</option>
        <option value="oil">식용유·화장품·기름때 (지용성)</option>
        <option value="blood">혈액·우유·계란 (단백질계)</option>
        <option value="sweat">목·겨드랑이 누런 땀얼룩</option>
        <option value="ink">볼펜·잉크</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="ls-out"></div>
</div>

<script>
(function() {
  const fEl = document.getElementById('ls-fabric');
  const sEl = document.getElementById('ls-stain');
  const out = document.getElementById('ls-out');

  const STAINS = {
    coffee: { temp: '미지근한 물 (30~40℃)', agent: '주방세제 + 식초(1:1) 또는 산소계 표백제', avoid: '비누로 먼저 문지르면 탄닌 색소가 섬유에 고착될 수 있습니다.', steps: ['마른 휴지로 눌러 수분을 먼저 흡수합니다(문지르기 금지).', '주방세제 소량을 톡톡 두드려 5분 둔 뒤 미지근한 물로 헹굽니다.', '남은 색소는 소재에 맞는 표백 또는 중성세제로 2차 처리합니다.'] },
    kimchi: { temp: '미지근한 물 (30~40℃)', agent: '주방세제(기름 분해) → 햇볕 자외선 건조', avoid: '찬물 헹굼만 반복하면 기름막이 남아 빨간 색소가 안 빠집니다.', steps: ['건더기를 걷어내고 얼룩 아래에 키친타월을 깝니다.', '주방세제를 발라 손가락으로 두드려 기름기를 먼저 녹인 뒤 헹굽니다.', '남은 노란 색소(캡산틴·커큐민)는 햇볕에 2~3시간 말리면 자외선으로 자연 분해됩니다.'] },
    oil:    { temp: '미지근한 물 (40℃ 전후)', agent: '주방세제 원액 (계면활성제)', avoid: '물 먼저 묻히면 기름과 물이 겉돌아 세제 침투가 떨어집니다.', steps: ['마른 상태의 얼룩에 주방세제 원액을 넉넉히 도포합니다.', '10분 방치 후 부드럽게 조물조물 문질러 기름을 유화합니다.', '미지근한 물로 충분히 헹군 뒤 일반 세탁합니다.'] },
    blood:  { temp: '반드시 찬물 (20℃ 이하)', agent: '찬물 + 과산화수소수(3%) 또는 효소 세제', avoid: '뜨거운 물을 쓰면 혈액 단백질이 즉시 응고되어 영구 착색됩니다.', steps: ['최대한 빨리 찬물에 담가 혈액을 뺍니다.', '남은 자국에 약국용 과산화수소수(3%)를 소량 떨어뜨려 거품이 올라오면 찬물로 헹굽니다.', '유색 옷은 안쪽 시접에 변색 테스트 후 적용하세요.'] },
    sweat:  { temp: '미지근한 물 (40℃)', agent: '주방세제 + 베이킹소다(피지 분해) → 과탄산소다(면 전용)', avoid: '염소계 락스를 쓰면 단백질과 반응해 오히려 더 누렇게 변색됩니다.', steps: ['피지 기름기를 주방세제로 먼저 애벌세탁합니다.', '면·흰옷은 40~50℃ 물에 과탄산소다를 녹여 20~30분 담급니다.', '충분히 헹군 뒤 구연산수로 중화하면 뻣뻣함을 막을 수 있습니다.'] },
    ink:    { temp: '찬물~미온수', agent: '소독용 에탄올(알코올) 또는 물파스', avoid: '아세톤은 아세테이트·인조가죽·기능성 코팅을 녹이므로 사용 금지입니다.', steps: ['얼룩 아래에 마른 수건을 받쳐 번짐을 막습니다.', '화장솜에 소독용 에탄올을 적셔 잉크를 톡톡 두드려 아래 수건으로 옮겨 뺍니다.', '잉크가 빠지면 주방세제로 잔여 성분을 헹궈 마무리합니다.'] }
  };

  function calc() {
    const f = fEl.value;
    const s = STAINS[sEl.value];
    let fabricWarn = '';
    let temp = s.temp;
    let agent = s.agent;

    if (f === 'wool') {
      fabricWarn = '<strong>[울·실크 주의]</strong> 과탄산소다·베이킹소다·락스 등 알칼리성 세제와 30℃ 초과 온수는 섬유를 수축·손상시킵니다. 반드시 <strong>찬물 + 울 전용 중성세제</strong>만 사용하고, 얼룩이 깊으면 드라이클리닝을 권장합니다.';
      temp = '찬물 (20~30℃ 이하 고정)';
      agent = '울 전용 중성세제 (알칼리·표백제 금지)';
    } else if (f === 'poly') {
      fabricWarn = '<strong>[기능성·패딩 주의]</strong> 섬유유연제와 고온 건조는 발수·투습 코팅과 충전재 유분을 손상시킵니다. 중성세제로 30℃ 이하에서 부드럽게 처리하세요.';
      if (temp.includes('40')) temp = '미온수 30℃ 이하';
    }

    out.innerHTML =
      '<p style="margin:0 0 6px;"><strong>권장 물 온도</strong>: ' + temp + '<br><strong>권장 세제</strong>: ' + agent + '</p>' +
      '<div class="pp-warn"><strong>절대 금지:</strong> ' + s.avoid + (fabricWarn ? '<br>' + fabricWarn : '') + '</div>' +
      '<ol style="margin:8px 0 0;padding-left:20px;font-size:0.92rem;">' +
      s.steps.map(x => '<li style="margin-bottom:4px;">' + x + '</li>').join('') +
      '</ol>';
  }

  fEl.addEventListener('change', calc);
  sEl.addEventListener('change', calc);
  calc();
})();
</script>

## 함께 보면 좋은 살림 가이드 · 계산기

- [가전 전기료·5년 총소유비용(TCO) 계산기](https://plainpedia.com/homecraft/tools/appliance-tco-calculator/)
- [카펫·러그 냄새, 소재별로 세탁 가능 여부가 갈리는 판단 기준](https://plainpedia.com/homecraft/posts/carpet-rug-odor-by-material/)
- [옷장·수납장 공간 치수 계산기 (정리수납 연구소)](https://plainpedia.com/tidylab/tools/closet-storage-calculator/)
