---
title: "평형·공정별 인테리어 견적 계산기 (2026년 시세 기준)"
description: "공급 평형과 도배·바닥·욕실·주방·샷시·필름·조명 공정을 선택하면 등급별 예상 시공비 범위와 부가세·폐기물·보양비 등 숨은 추가비까지 한눈에 계산합니다."
summary: "아파트·빌라 평형과 원하는 인테리어 공정, 자재 등급을 선택해 예상 견적 범위와 평당 단가를 즉시 산출하는 무료 계산기입니다."
date: 2026-12-16T19:46:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/interior-cost-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "평형·공정별 인테리어 견적 계산기",
  "url": "https://plainpedia.com/homesense/tools/interior-cost-calculator/",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "공급 평형과 선택 공정, 자재 등급에 따라 예상 인테리어 시공비 범위와 숨은 부대비용을 계산하는 무료 웹 도구"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field input[type="number"], .pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.96rem; }
.pp-item-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 10px; margin-top: 14px; }
.pp-item-grid label { display: flex; align-items: center; gap: 8px; padding: 10px 12px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); font-size: 0.9rem; cursor: pointer; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #0f766e; background: rgba(15, 118, 110, 0.06); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 12px; margin-top: 10px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.18rem; font-weight: 800; margin-top: 2px; color: #0f766e; }
.pp-table { width: 100%; border-collapse: collapse; margin-top: 14px; font-size: 0.9rem; }
.pp-table th, .pp-table td { padding: 8px 10px; border-bottom: 1px solid var(--main-border-color, #cbd5e1); text-align: left; }
.pp-table td.num { text-align: right; font-variant-numeric: tabular-nums; }
</style>

공급 평형과 자재 등급, 진행할 공정을 선택하면 **예상 시공비 범위(최소~최대)**와 **평당 단가**, 그리고 견적서에서 자주 누락되는 **숨은 부대비용(폐기물·보양·부가세)**을 즉시 산출합니다.

<div class="pp-tool-box" id="int-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="ic-pyeong">공급 면적 (평형)</label>
      <input type="number" id="ic-pyeong" value="32" min="8" max="80" step="1">
    </div>
    <div class="pp-field">
      <label for="ic-grade">자재·시공 등급</label>
      <select id="ic-grade">
        <option value="0.82">실속형 (임대·가성비 자재)</option>
        <option value="1.0" selected>표준형 (브랜드 중급 자재)</option>
        <option value="1.38">고급형 (프리미엄 자재·디테일)</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="ic-bath">욕실 개수 (교체 대상)</label>
      <select id="ic-bath">
        <option value="0">교체 안 함 (0칸)</option>
        <option value="1">1칸</option>
        <option value="2" selected>2칸</option>
      </select>
    </div>
  </div>

  <div class="pp-item-grid" id="ic-items">
    <label><input type="checkbox" data-key="demo" checked> 철거·폐기물 처리</label>
    <label><input type="checkbox" data-key="wallpaper" checked> 도배 (실크 기준)</label>
    <label><input type="checkbox" data-key="floor" checked> 바닥재 (강마루 기준)</label>
    <label><input type="checkbox" data-key="kitchen" checked> 주방 싱크대·타일</label>
    <label><input type="checkbox" data-key="sash"> 샷시·창호 전체 교체</label>
    <label><input type="checkbox" data-key="film" checked> 인테리어 필름·몰딩</label>
    <label><input type="checkbox" data-key="light" checked> 조명·전기·스위치</label>
    <label><input type="checkbox" data-key="door"> 중문·방문·붙박이장</label>
  </div>

  <div class="pp-res" id="ic-out"></div>
</div>

<script>
(function() {
  const pyeongEl = document.getElementById('ic-pyeong');
  const gradeEl = document.getElementById('ic-grade');
  const bathEl = document.getElementById('ic-bath');
  const checks = Array.from(document.querySelectorAll('#ic-items input[type="checkbox"]'));
  const out = document.getElementById('ic-out');

  // 2026년 수도권 아파트 표준 시공 단가 추정 범위 (만 원 단위)
  const COST_RULES = {
    demo:      { name: '철거·폐기물',       fn: p => [p * 7 + 80,  p * 11 + 140] },
    wallpaper: { name: '도배 (실크)',       fn: p => [p * 6.5,     p * 9.5] },
    floor:     { name: '바닥재 (강마루)',   fn: p => [p * 11,      p * 16] },
    kitchen:   { name: '주방 싱크대·타일',  fn: p => [320 + p * 4, 520 + p * 7] },
    sash:      { name: '샷시·창호 전체',    fn: p => [p * 26,      p * 38] },
    film:      { name: '필름·몰딩·도장',    fn: p => [p * 5 + 60,  p * 8.5 + 100] },
    light:     { name: '조명·전기·스위치',  fn: p => [p * 4.5 + 50, p * 7.5 + 90] },
    door:      { name: '중문·방문·수납장',  fn: p => [240 + p * 4, 420 + p * 6] }
  };

  const fmtMan = n => Math.round(n).toLocaleString('ko-KR') + '만 원';

  function calc() {
    const p = Math.min(80, Math.max(8, Number(pyeongEl.value) || 32));
    const g = Number(gradeEl.value) || 1.0;
    const baths = Number(bathEl.value) || 0;

    const rows = [];
    let minSum = 0, maxSum = 0;

    checks.forEach(ch => {
      if (!ch.checked) return;
      const rule = COST_RULES[ch.dataset.key];
      const [lo, hi] = rule.fn(p);
      const loG = lo * g, hiG = hi * g;
      minSum += loG; maxSum += hiG;
      rows.push({ name: rule.name, lo: loG, hi: hiG });
    });

    if (baths > 0) {
      const loB = baths * 280 * g;
      const hiB = baths * 430 * g;
      minSum += loB; maxSum += hiB;
      rows.push({ name: '욕실 전체 시공 (' + baths + '칸)', lo: loB, hi: hiB });
    }

    if (rows.length === 0) {
      out.innerHTML = '<p style="margin:0;font-weight:700;">계산할 공정을 1개 이상 선택해 주세요.</p>';
      return;
    }

    const vatMin = minSum * 0.1, vatMax = maxSum * 0.1;
    const extraMin = Math.round(minSum * 0.05), extraMax = Math.round(maxSum * 0.08);
    const totalMin = minSum + vatMin, totalMax = maxSum + vatMax;

    out.innerHTML =
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">예상 순공사비 (부가세 별도)</div><div class="v">' + fmtMan(minSum) + ' ~ ' + fmtMan(maxSum) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">부가세(10%) 포함 총예산</div><div class="v">' + fmtMan(totalMin) + ' ~ ' + fmtMan(totalMax) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">평당 환산 단가 (부가세 별도)</div><div class="v">' + fmtMan(minSum / p) + ' ~ ' + fmtMan(maxSum / p) + '</div></div>' +
      '</div>' +
      '<table class="pp-table"><thead><tr><th>선택 공정</th><th style="text-align:right">예상 범위</th></tr></thead><tbody>' +
      rows.map(r => '<tr><td>' + r.name + '</td><td class="num">' + fmtMan(r.lo) + ' ~ ' + fmtMan(r.hi) + '</td></tr>').join('') +
      '<tr><td><strong>예비비 권장 (보양·양중·현장 변수 5~8%)</strong></td><td class="num"><strong>' + fmtMan(extraMin) + ' ~ ' + fmtMan(extraMax) + '</strong></td></tr>' +
      '</tbody></table>' +
      '<p style="margin:10px 0 0;font-size:0.86rem;opacity:0.85;">※ 구축 연식(배관·단열·수평 몰탈), 엘리베이터 유무, 확장 여부에 따라 15~25% 편차가 발생할 수 있습니다. 견적서 비교 시 <strong>자재 브랜드·규격·철거 범위·부가세 포함 여부</strong>를 반드시 동일 조건으로 맞추세요.</p>';
  }

  [pyeongEl, gradeEl, bathEl, ...checks].forEach(el => {
    el.addEventListener('input', calc);
    el.addEventListener('change', calc);
  });
  calc();
})();
</script>

## 견적서 받기 전 꼭 확인해야 할 가이드

- [같은 집 견적이 2배 차이 나는 진짜 이유 4가지](https://plainpedia.com/homesense/posts/interior-quote-gap-reasons/)
- [세금계산서 안 해주는 업체, 현금거래 위험 4가지](https://plainpedia.com/homesense/posts/cash-deal-no-tax-invoice/)
- [인테리어 공사 중 거주할까 이주할까, 비용 기준 3가지](https://plainpedia.com/homesense/posts/renovation-stay-or-move-cost/)
- [턴키 vs 직영 분리발주 선택 기준](https://plainpedia.com/homesense/posts/split-order-vs-turnkey/)
- **다른 무료 계산기**: [월세 세액공제 계산기](https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/) · [가전 전기료·TCO 계산기](https://plainpedia.com/homecraft/tools/appliance-tco-calculator/)
