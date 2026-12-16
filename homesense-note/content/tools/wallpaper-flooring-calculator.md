---
title: "도배·장판·강마루 소요량(롤 수) & 시공비 계산기"
description: "공급·전용 평형과 확장 여부, 벽지(실크·합지)·바닥재(장판·강마루) 종류를 선택하면 필요한 도배 롤 수, 바닥 시공 평수, 자재+인건비 예상 견적을 즉시 계산합니다."
summary: "도배 벽지 롤 수와 장판·강마루 시공 면적, 예상 견적 범위를 평형과 천장고 기준으로 자동 산출하는 무료 셀프·업체 비교 계산기입니다."
date: 2026-12-16T20:38:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/wallpaper-flooring-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "도배·장판·강마루 소요량 및 시공비 계산기",
  "url": "https://plainpedia.com/homesense/tools/wallpaper-flooring-calculator/",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "평형과 벽지·바닥재 종류를 선택해 필요한 도배 롤 수와 장판·마루 시공 면적, 예상 견적을 즉시 계산하는 무료 도구"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field input[type="number"], .pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.96rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #0f766e; background: rgba(15, 118, 110, 0.06); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 10px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.18rem; font-weight: 800; margin-top: 2px; color: #0f766e; }
</style>

도배·장판은 업체마다 "평수 × 2.5" 같은 어림짐작으로 견적을 내어 30~50% 편차가 생깁니다. 평형과 자재를 선택해 **필요 롤 수·바닥 면적·예상 시공비 범위**를 먼저 확인하세요.

<div class="pp-tool-box" id="wf-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="wf-pyeong">공급 평형 (아파트 기준, 평)</label>
      <input type="number" id="wf-pyeong" value="25" min="6" max="70" step="1">
    </div>
    <div class="pp-field">
      <label for="wf-expand">베란다 확장 여부</label>
      <select id="wf-expand">
        <option value="1.0">미확장</option>
        <option value="1.15" selected>거실·방 일부/전체 확장 (+15%)</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="wf-wp">도배 벽지 종류</label>
      <select id="wf-wp">
        <option value="silk" selected>실크벽지 (폭 106cm × 15.6m / 1롤 ≈ 5평)</option>
        <option value="hapji">광폭 합지벽지 (폭 93cm × 17.75m / 1롤 ≈ 5평)</option>
        <option value="none">도배 안 함</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="wf-fl">바닥재 종류</label>
      <select id="wf-fl">
        <option value="jangpan22">장판 2.2T (실속·임대용)</option>
        <option value="jangpan45">장판 4.5T (두꺼운 쿠션형)</option>
        <option value="gangmaru" selected>강마루 (표준형)</option>
        <option value="none">바닥 시공 안 함</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="wf-out"></div>
</div>

<script>
(function() {
  const els = ['wf-pyeong','wf-expand','wf-wp','wf-fl'].map(id => document.getElementById(id));
  const out = document.getElementById('wf-out');
  const fmtMan = n => Math.round(n).toLocaleString('ko-KR') + '만 원';

  function calc() {
    const p = Math.min(70, Math.max(6, Number(els[0].value) || 25));
    const exp = Number(els[1].value) || 1.0;
    const wp = els[2].value;
    const fl = els[3].value;

    // 도배 면적 통상 공급평형 × 2.5 × 확장계수 (벽+천장, 창호 제외 보정)
    const wallPyeong = p * 2.5 * exp;
    const rolls = wp === 'none' ? 0 : Math.ceil(wallPyeong / 4.5); // 로스율 약 10% 포함 1롤 4.5평 산정
    let wpLo = 0, wpHi = 0;
    if (wp === 'silk') { wpLo = p * 6.5 * exp; wpHi = p * 9.5 * exp; }
    if (wp === 'hapji') { wpLo = p * 3.5 * exp; wpHi = p * 5.2 * exp; }

    // 바닥 시공 면적 통상 공급평형 × 0.78 × 확장계수 (욕실·현관 제외 + 로스 8%)
    const floorPyeong = fl === 'none' ? 0 : Math.ceil(p * 0.78 * exp);
    let flLo = 0, flHi = 0;
    if (fl === 'jangpan22') { flLo = floorPyeong * 5.5; flHi = floorPyeong * 7.5; }
    if (fl === 'jangpan45') { flLo = floorPyeong * 9.5; flHi = floorPyeong * 13.0; }
    if (fl === 'gangmaru') { flLo = floorPyeong * 13.5; flHi = floorPyeong * 18.5; }

    out.innerHTML =
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">예상 총 시공비 (자재+인건비)</div><div class="v">' + fmtMan(wpLo + flLo) + ' ~ ' + fmtMan(wpHi + flHi) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">도배 필요 롤 수 (로스 포함)</div><div class="v">' + (rolls ? rolls + '롤' : '-') + '</div></div>' +
        '<div class="pp-kpi"><div class="k">바닥 시공 면적</div><div class="v">' + (floorPyeong ? floorPyeong + '평' : '-') + '</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 0;font-size:0.88rem;">' +
        (rolls ? '• 도배 예상비: <strong>' + fmtMan(wpLo) + ' ~ ' + fmtMan(wpHi) + '</strong> (시공 벽·천장 약 ' + Math.round(wallPyeong) + '평)<br>' : '') +
        (floorPyeong ? '• 바닥 예상비: <strong>' + fmtMan(flLo) + ' ~ ' + fmtMan(flHi) + '</strong> (기존 마루 철거·샌딩비 별도, 강마루 철거 시 평당 2.5~4만 원 추가)' : '') +
      '</p>';
  }

  els.forEach(el => { el.addEventListener('input', calc); el.addEventListener('change', calc); });
  calc();
})();
</script>

## 함께 보면 좋은 인테리어 가이드 · 계산기

- [평형·공정별 인테리어 견적 계산기](https://plainpedia.com/homesense/tools/interior-cost-calculator/)
- [집 결로·곰팡이·누수 원인 자가진단기](https://plainpedia.com/homesense/tools/mold-leak-diagnosis/)
- [같은 집 견적이 2배 차이 나는 진짜 이유 4가지](https://plainpedia.com/homesense/posts/interior-quote-gap-reasons/)
- [도배·장판·타일 시공 순서 기초](https://plainpedia.com/homesense/posts/wallpaper-flooring-tile-order-basics/)
