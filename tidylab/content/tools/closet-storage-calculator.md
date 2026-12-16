---
title: "옷장·행거 수납 용량 & 비우기 목표 계산기"
description: "옷장 가로 폭(cm)과 보유한 코트·패딩·셔츠·바지·니트 벌 수를 입력하면 실제 필요한 행거 길이, 적정 수납률(80%) 기준 초과량, 비우기 목표 벌 수를 즉시 계산합니다."
summary: "옷장이 항상 터지는 이유를 숫자로 확인하세요. 옷장 가로 폭 대비 의류 두께를 계산해 최적 수납 벌 수와 정리 목표를 알려주는 무료 계산기입니다."
date: 2026-12-16T20:41:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/closet-storage-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "옷장·행거 수납 용량 계산기",
  "url": "https://plainpedia.com/tidylab/tools/closet-storage-calculator/",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "옷장·행거 가로 폭과 의류 종류별 벌 수를 입력해 수납 점유율, 통풍 여유(80% 법칙), 비우기 목표량을 산출하는 무료 계산기"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(185px, 1fr)); gap: 12px; }
.pp-field label { display: block; font-size: 0.88rem; font-weight: 600; margin-bottom: 5px; }
.pp-field input[type="number"] { width: 100%; padding: 8px 10px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.95rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #0f766e; background: rgba(15, 118, 110, 0.06); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; margin-top: 10px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.2rem; font-weight: 800; margin-top: 2px; color: #0f766e; }
</style>

옷장 정리의 황금 법칙은 **전체 행거 폭의 80% 이하(20% 통풍·손 넣을 여유)**입니다. 옷장 가로 폭과 걸려 있는 옷 벌 수를 입력해 지금 내 옷장의 과밀도를 진단해 보세요.

<div class="pp-tool-box" id="cs-calc">
  <div class="pp-grid">
    <div class="pp-field"><label for="cs-width">옷장·행거 총 가로 폭 (cm)</label><input type="number" id="cs-width" value="150" min="40" max="600" step="10"></div>
    <div class="pp-field"><label for="cs-padding">두꺼운 패딩·롱코트 (벌 × 8cm)</label><input type="number" id="cs-padding" value="6" min="0" max="100"></div>
    <div class="pp-field"><label for="cs-jacket">자켓·가디건·아우터 (벌 × 5cm)</label><input type="number" id="cs-jacket" value="10" min="0" max="100"></div>
    <div class="pp-field"><label for="cs-shirt">셔츠·블라우스·상의 (벌 × 2.5cm)</label><input type="number" id="cs-shirt" value="25" min="0" max="200"></div>
    <div class="pp-field"><label for="cs-pants">바지·치마 걸이 (벌 × 3cm)</label><input type="number" id="cs-pants" value="12" min="0" max="100"></div>
  </div>
  <div class="pp-res" id="cs-out"></div>
</div>

<script>
(function() {
  const ids = ['cs-width','cs-padding','cs-jacket','cs-shirt','cs-pants'];
  const els = ids.map(id => document.getElementById(id));
  const out = document.getElementById('cs-out');

  function calc() {
    const [w, pad, jac, sh, pan] = els.map(e => Math.max(0, Number(e.value) || 0));
    const needed = pad * 8 + jac * 5 + sh * 2.5 + pan * 3;
    const optimal = w * 0.8;
    const ratio = w > 0 ? (needed / w * 100) : 0;
    const excessCm = Math.max(0, needed - optimal);
    const removeAvg = Math.ceil(excessCm / 4);

    let verdict = '';
    if (ratio <= 80) {
      verdict = '<strong>적정 수납 구간(80% 이하)</strong>입니다. 통풍과 꺼내기 동선이 쾌적하게 유지됩니다.';
    } else if (ratio <= 100) {
      verdict = '<strong>포화 직전(80~100%)</strong>입니다. 옷이 구겨지고 안 입는 옷이 묻히기 시작합니다. 비시즌 옷 ' + removeAvg + '벌 내외를 리빙박스로 분리하세요.';
    } else {
      verdict = '<strong>수납 초과(' + Math.round(ratio) + '%)</strong>입니다. 적정치보다 ' + Math.round(excessCm) + 'cm 넘칩니다. 당장 약 <strong>' + removeAvg + '벌</strong>을 비우거나 계절 분리 수납해야 옷장이 유지됩니다.';
    }

    out.innerHTML =
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">필요 행거 길이</div><div class="v">' + Math.round(needed) + ' cm</div></div>' +
        '<div class="pp-kpi"><div class="k">권장 적정 길이 (80%)</div><div class="v">' + Math.round(optimal) + ' cm</div></div>' +
        '<div class="pp-kpi"><div class="k">현재 옷장 점유율</div><div class="v" style="color:' + (ratio > 100 ? '#dc2626' : '#0f766e') + '">' + Math.round(ratio) + '%</div></div>' +
        '<div class="pp-kpi"><div class="k">분리·비우기 목표</div><div class="v">' + (removeAvg > 0 ? removeAvg + '벌' : '0벌') + '</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 0;font-size:0.9rem;">진단: ' + verdict + '<br><span style="font-size:0.84rem;opacity:0.85;">※ 팁: 논슬립 얇은 옷걸이로 통일하면 옷 1벌당 평균 0.5~1cm 절약되어 같은 옷장에 15~20% 여유가 생깁니다.</span></p>';
  }

  els.forEach(el => el.addEventListener('input', calc));
  calc();
})();
</script>

## 함께 보면 좋은 정리수납 가이드 · 계산기

- [부피 큰 코트·패딩, 압축팩 없이 수납하는 4가지](https://plainpedia.com/tidylab/posts/store-coats-without-vacuum-bag/)
- [정리 습관, 21일이면 잡힐까? 66일의 진실](https://plainpedia.com/tidylab/posts/organizing-habit-66-days/)
- [더는 못 비우는 정체기, 다음 단계로 넘는 법](https://plainpedia.com/tidylab/posts/minimalism-plateau-next-step/)
- **다른 무료 도구**: [얼룩별 제거법 & 세탁 처방기](https://plainpedia.com/homecraft/tools/laundry-stain-guide/) · [자취 초기비용 시뮬레이터](https://plainpedia.com/soloroom/tools/solo-budget-calculator/)
