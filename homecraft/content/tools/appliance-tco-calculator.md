---
title: "가전 전기료·5년 총소유비용(TCO) 계산기"
description: "한전 주택용 누진 3단계 단가와 소모품·배터리 교체비, 으뜸효율 10% 환급까지 반영해 건조기·식기세척기·무선청소기·음식물처리기의 5년 실제 유지비를 계산합니다."
summary: "본체 가격만 보고 사면 놓치는 5년 누적 전기료·필터·배터리 교체비와 1회 사용 단가를 한전 누진 단가로 즉시 비교하는 무료 계산기입니다."
date: 2026-12-16T19:47:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/appliance-tco-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "가전 전기료·5년 총소유비용(TCO) 계산기",
  "url": "https://plainpedia.com/homecraft/tools/appliance-tco-calculator/",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "한전 누진제 전기요금 단가와 소모품 교체비를 합산해 생활가전의 5년 총소유비용(TCO)과 1회 사용 단가를 산출하는 무료 도구"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field input[type="number"], .pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.96rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #7c3aed; background: rgba(124, 58, 237, 0.06); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 10px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.2rem; font-weight: 800; margin-top: 2px; color: #7c3aed; }
</style>

살림 가전의 진짜 비용은 본체값이 아니라 **본체값 + 5년 전기료 + 소모품/배터리 교체비 − 환급금**입니다. 품목을 고르거나 숫자를 직접 입력해 5년 총소유비용(TCO)과 1회 사용 단가를 확인하세요.

<div class="pp-tool-box" id="tco-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="tc-preset">가전 품목 프리셋</label>
      <select id="tc-preset">
        <option value="dryer">히트펌프 건조기 (9~10kg)</option>
        <option value="dishwasher">식기세척기 (6인용)</option>
        <option value="cordless">무선 스틱청소기</option>
        <option value="robot">로봇청소기 (올인원)</option>
        <option value="food">음식물처리기 (분쇄건조형)</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="tc-price">본체 구매가 (원)</label>
      <input type="number" id="tc-price" value="850000" min="0" step="10000">
    </div>
    <div class="pp-field">
      <label for="tc-tier">우리 집 월 전기사용 구간 (한전 저압)</label>
      <select id="tc-tier">
        <option value="120.0">1구간 (~200kWh, 120.0원/kWh)</option>
        <option value="214.6" selected>2구간 (201~400kWh, 214.6원/kWh)</option>
        <option value="307.3">3구간 (400kWh 초과, 307.3원/kWh)</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="tc-freq">주당 사용 횟수 (회/주)</label>
      <input type="number" id="tc-freq" value="3" min="0.5" max="28" step="0.5">
    </div>
    <div class="pp-field">
      <label for="tc-kwh">1회 소비전력량 (kWh)</label>
      <input type="number" id="tc-kwh" value="1.15" min="0.02" max="10" step="0.05">
    </div>
    <div class="pp-field">
      <label for="tc-maint">연간 소모품·필터·배터리 환산비 (원/년)</label>
      <input type="number" id="tc-maint" value="25000" min="0" step="5000">
    </div>
    <div class="pp-field">
      <label for="tc-save">1회당 절약 시간 (분)</label>
      <input type="number" id="tc-save" value="20" min="1" max="120" step="1">
    </div>
    <div class="pp-field">
      <label for="tc-rebate">으뜸효율 1등급 10% 환급</label>
      <select id="tc-rebate">
        <option value="1" selected>적용 대상 (10%, 최대 30만 원)</option>
        <option value="0">미적용 / 비대상 품목</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="tc-out"></div>
</div>

<script>
(function() {
  const PRESETS = {
    dryer:      { price: 850000, freq: 3, kwh: 1.15, maint: 25000, save: 20, rebate: '1' },
    dishwasher: { price: 550000, freq: 5, kwh: 0.95, maint: 45000, save: 25, rebate: '1' },
    cordless:   { price: 350000, freq: 4, kwh: 0.08, maint: 55000, save: 10, rebate: '0' },
    robot:      { price: 750000, freq: 5, kwh: 0.12, maint: 70000, save: 20, rebate: '0' },
    food:       { price: 580000, freq: 3, kwh: 0.75, maint: 95000, save: 10, rebate: '0' }
  };

  const presetEl = document.getElementById('tc-preset');
  const priceEl = document.getElementById('tc-price');
  const tierEl = document.getElementById('tc-tier');
  const freqEl = document.getElementById('tc-freq');
  const kwhEl = document.getElementById('tc-kwh');
  const maintEl = document.getElementById('tc-maint');
  const saveEl = document.getElementById('tc-save');
  const rebateEl = document.getElementById('tc-rebate');
  const out = document.getElementById('tc-out');
  const fmt = n => Math.round(n).toLocaleString('ko-KR') + '원';

  presetEl.addEventListener('change', () => {
    const p = PRESETS[presetEl.value];
    if (!p) return;
    priceEl.value = p.price;
    freqEl.value = p.freq;
    kwhEl.value = p.kwh;
    maintEl.value = p.maint;
    saveEl.value = p.save;
    rebateEl.value = p.rebate;
    calc();
  });

  function calc() {
    const price = Math.max(0, Number(priceEl.value) || 0);
    const unitKwh = Number(tierEl.value) || 214.6;
    const freq = Math.max(0.5, Number(freqEl.value) || 1);
    const kwh = Math.max(0.01, Number(kwhEl.value) || 0.1);
    const maint = Math.max(0, Number(maintEl.value) || 0);
    const saveMin = Math.max(1, Number(saveEl.value) || 10);
    const rebate = rebateEl.value === '1' ? Math.min(300000, price * 0.1) : 0;

    const usesPerYear = freq * 52;
    const elecPerUse = kwh * unitKwh * 1.137; // 부가세 10% + 전력산업기반기금 3.7% 반영
    const elecPerYear = elecPerUse * usesPerYear;
    const netPrice = Math.max(0, price - rebate);
    const tco5 = netPrice + (elecPerYear + maint) * 5;
    const monthlyTco = tco5 / 60;
    const costPerUse = tco5 / (usesPerYear * 5);
    const savedHoursYear = (usesPerYear * saveMin) / 60;
    const costPerSavedHour = tco5 / (savedHoursYear * 5);

    const verdict = costPerSavedHour <= 10000
      ? '사용 빈도가 충분해 <strong>가전 도입이 시간·체력 대비 유리</strong>한 구간입니다.'
      : '사용 빈도 대비 5년 고정비 비중이 높아 <strong>수동 대안 또는 보급형 모델</strong>을 먼저 검토하는 편이 경제적입니다.';

    out.innerHTML =
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">5년 총소유비용 (TCO)</div><div class="v">' + fmt(tco5) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">월 환산 실질 비용</div><div class="v">' + fmt(monthlyTco) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">1회 사용당 단가</div><div class="v">' + fmt(costPerUse) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">연간 전기료 (세금 포함)</div><div class="v">' + fmt(elecPerYear) + '</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 4px;font-size:0.9rem;">' +
        '실구매가 <strong>' + fmt(netPrice) + '</strong>(환급 ' + fmt(rebate) + ' 차감) + 5년 전기료 <strong>' + fmt(elecPerYear * 5) + '</strong> + 5년 소모품 <strong>' + fmt(maint * 5) + '</strong>. ' +
        '연간 약 <strong>' + Math.round(savedHoursYear) + '시간</strong>의 가사 노동을 줄이며, 절약 시간 1시간당 비용은 약 <strong>' + fmt(costPerSavedHour) + '</strong>입니다.' +
      '</p>' +
      '<p style="margin:6px 0 0;font-size:0.9rem;">판정: ' + verdict + '</p>';
  }

  [priceEl, tierEl, freqEl, kwhEl, maintEl, saveEl, rebateEl].forEach(el => {
    el.addEventListener('input', calc);
    el.addEventListener('change', calc);
  });
  calc();
})();
</script>

## 함께 보면 좋은 살림·가전 가이드

- [가전 vs 수동 도구, 1~2인 가구에서 갈리는 4가지 기준](https://plainpedia.com/homecraft/posts/appliance-vs-manual-tool-choice/)
- [조리도구 교체 시기 판단표, 소재별 수명과 교체 신호 6항목](https://plainpedia.com/homecraft/posts/cookware-replacement-signs/)
- [욕실 소모품 교체 주기표, 실리콘부터 환풍기까지 7개 항목](https://plainpedia.com/homecraft/posts/bathroom-parts-replacement-cycle/)
- **다른 무료 계산기**: [월세 세액공제 계산기](https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/) · [평형·공정별 인테리어 견적 계산기](https://plainpedia.com/homesense/tools/interior-cost-calculator/)

## 출처

- [주택용 전력 전기요금표](https://home.kepco.co.kr/kepco/CY/D/A/CYDABP00101.do) — 한국전력공사 (부가세 10% + 전력기금 3.7% 별도 가산 반영)
- [으뜸효율 가전제품 환급사업 안내](https://en-ter.co.kr) — 한국전력공사 에너지마켓플레이스 (무선·로봇청소기 제외)
