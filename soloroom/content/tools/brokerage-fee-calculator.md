---
title: "부동산 중개수수료(복비) 계산기 (2026년 매매·전세·월세)"
description: "주택·오피스텔 매매, 전세, 월세 금액을 입력하면 2026년 공인중개사법 상한요율과 환산보증금 공식, 부가세(10%) 포함 최대 복비를 즉시 계산합니다."
summary: "매매·전세·월세·오피스텔 거래 유형별 법정 중개보수 상한요율과 부가세 포함 복비 상한액을 5초 만에 산출하는 무료 계산기입니다."
date: 2026-12-16T20:35:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/brokerage-fee-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "부동산 중개수수료(복비) 계산기",
  "url": "https://plainpedia.com/soloroom/tools/brokerage-fee-calculator/",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "주택 및 주거용 오피스텔의 매매·전세·월세 거래금액을 입력해 법정 중개보수 상한액과 부가세를 자동 계산하는 무료 계산기"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field input[type="number"], .pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.96rem; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #2563eb; background: rgba(37, 99, 235, 0.06); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 10px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.22rem; font-weight: 800; margin-top: 2px; color: #2563eb; }
</style>

주택(아파트·빌라·원룸) 및 주거용 오피스텔의 거래 유형과 보증금·월세를 입력하면 **2026년 법정 상한요율 기준 최대 중개보수(복비)**와 부가세 포함 금액을 즉시 계산합니다.

<div class="pp-tool-box" id="bf-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="bf-prop">매물 유형</label>
      <select id="bf-prop">
        <option value="house" selected>주택 (아파트·빌라·원룸·다가구)</option>
        <option value="officetel">주거용 오피스텔 (전용 85㎡ 이하)</option>
        <option value="etc">그 외 (상가·토지·85㎡ 초과 오피스텔)</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="bf-deal">거래 유형</label>
      <select id="bf-deal">
        <option value="wolse" selected>월세 (보증금 + 월세)</option>
        <option value="jeonse">전세</option>
        <option value="sale">매매·교환</option>
      </select>
    </div>
    <div class="pp-field">
      <label for="bf-dep" id="bf-dep-label">보증금 (만 원)</label>
      <input type="number" id="bf-dep" value="1000" min="0" step="100">
    </div>
    <div class="pp-field" id="bf-rent-wrap">
      <label for="bf-rent">월세 (만 원)</label>
      <input type="number" id="bf-rent" value="60" min="0" step="5">
    </div>
    <div class="pp-field">
      <label for="bf-vat">중개업소 과세 유형</label>
      <select id="bf-vat">
        <option value="0.1" selected>일반과세자 (부가세 10% 별도)</option>
        <option value="0.04">간이과세자 (부가세 약 4% 수준 협의)</option>
        <option value="0">부가세 미청구 / 면제</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="bf-out"></div>
</div>

<script>
(function() {
  const propEl = document.getElementById('bf-prop');
  const dealEl = document.getElementById('bf-deal');
  const depEl = document.getElementById('bf-dep');
  const depLabel = document.getElementById('bf-dep-label');
  const rentWrap = document.getElementById('bf-rent-wrap');
  const rentEl = document.getElementById('bf-rent');
  const vatEl = document.getElementById('bf-vat');
  const out = document.getElementById('bf-out');
  const fmt = n => Math.round(n).toLocaleString('ko-KR') + '원';

  function getRateAndCap(prop, deal, amount) {
    if (prop === 'etc') return { rate: 0.009, cap: Infinity, note: '주택 외 부동산 상한 0.9% 이내 협의' };
    if (prop === 'officetel') {
      return deal === 'sale'
        ? { rate: 0.005, cap: Infinity, note: '주거용 오피스텔(85㎡ 이하) 매매 상한 0.5%' }
        : { rate: 0.004, cap: Infinity, note: '주거용 오피스텔(85㎡ 이하) 임대차 상한 0.4%' };
    }
    if (deal === 'sale') {
      if (amount < 50000000) return { rate: 0.006, cap: 250000, note: '5천만 원 미만 (상한 0.6%, 한도 25만 원)' };
      if (amount < 200000000) return { rate: 0.005, cap: 800000, note: '5천만~2억 미만 (상한 0.5%, 한도 80만 원)' };
      if (amount < 900000000) return { rate: 0.004, cap: Infinity, note: '2억~9억 미만 (상한 0.4%)' };
      if (amount < 1200000000) return { rate: 0.005, cap: Infinity, note: '9억~12억 미만 (상한 0.5%)' };
      if (amount < 1500000000) return { rate: 0.006, cap: Infinity, note: '12억~15억 미만 (상한 0.6%)' };
      return { rate: 0.007, cap: Infinity, note: '15억 이상 (상한 0.7%)' };
    } else {
      if (amount < 50000000) return { rate: 0.005, cap: 200000, note: '5천만 원 미만 (상한 0.5%, 한도 20만 원)' };
      if (amount < 100000000) return { rate: 0.004, cap: 300000, note: '5천만~1억 미만 (상한 0.4%, 한도 30만 원)' };
      if (amount < 600000000) return { rate: 0.003, cap: Infinity, note: '1억~6억 미만 (상한 0.3%)' };
      if (amount < 1200000000) return { rate: 0.004, cap: Infinity, note: '6억~12억 미만 (상한 0.4%)' };
      if (amount < 1500000000) return { rate: 0.005, cap: Infinity, note: '12억~15억 미만 (상한 0.5%)' };
      return { rate: 0.006, cap: Infinity, note: '15억 이상 (상한 0.6%)' };
    }
  }

  function calc() {
    const prop = propEl.value;
    const deal = dealEl.value;
    rentWrap.style.display = deal === 'wolse' ? '' : 'none';
    depLabel.textContent = deal === 'sale' ? '매매가 (만 원)' : (deal === 'jeonse' ? '전세 보증금 (만 원)' : '월세 보증금 (만 원)');

    const dep = Math.max(0, Number(depEl.value) || 0) * 10000;
    const rent = deal === 'wolse' ? Math.max(0, Number(rentEl.value) || 0) * 10000 : 0;
    const vatRate = Number(vatEl.value) || 0;

    let amount = dep;
    let formulaNote = '거래금액 ' + fmt(dep);
    if (deal === 'wolse') {
      const calc100 = dep + rent * 100;
      if (calc100 < 50000000) {
        amount = dep + rent * 70;
        formulaNote = '환산보증금 5천만 미만 특례 적용: 보증금 + (월세 × 70) = ' + fmt(amount);
      } else {
        amount = calc100;
        formulaNote = '환산보증금 공식 적용: 보증금 + (월세 × 100) = ' + fmt(amount);
      }
    }

    const { rate, cap, note } = getRateAndCap(prop, deal, amount);
    const rawFee = amount * rate;
    const fee = Math.min(rawFee, cap);
    const vat = fee * vatRate;
    const total = fee + vat;

    out.innerHTML =
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">최대 중개보수 (부가세 제외)</div><div class="v">' + fmt(fee) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">부가세 (' + Math.round(vatRate * 100) + '%)</div><div class="v">' + fmt(vat) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">최종 지불 상한액</div><div class="v">' + fmt(total) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">적용 상한요율</div><div class="v">' + (rate * 100).toFixed(1) + '%</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 0;font-size:0.88rem;">' +
        '<strong>적용 구간</strong>: ' + note + '<br>' +
        '<strong>계산 기준</strong>: ' + formulaNote + (rawFee > cap ? ' (법정 한도액 ' + fmt(cap) + ' 적용)' : '') +
      '</p>' +
      '<p style="margin:6px 0 0;font-size:0.85rem;opacity:0.85;">※ 법정 요율은 <strong>상한선</strong>이며 계약 체결 전 공인중개사와 상한 이내에서 협의할 수 있습니다. 현금영수증 발행은 의무 대상입니다.</p>';
  }

  [propEl, dealEl, depEl, rentEl, vatEl].forEach(el => {
    el.addEventListener('input', calc);
    el.addEventListener('change', calc);
  });
  calc();
})();
</script>

## 복비 결제 전 꼭 확인해야 할 3가지

1. **월세 5천만 원 미만 특례**: `보증금 + (월세 × 100)`이 5,000만 원 미만이면 자동으로 `보증금 + (월세 × 70)`이 적용되어 복비가 크게 줄어듭니다.
2. **현금영수증 의무 발행**: 10만 원 이상 거래는 소비자가 요청하지 않아도 발행 의무 대상이며, 현금 결제를 조건으로 부가세를 할인하더라도 세액공제·경비 증빙을 확인하세요.
3. **주택 vs 오피스텔 구분**: 건축물대장상 오피스텔(전용 85㎡ 이하, 상하수도·욕실·전용입식부엌 구비)은 주택 요율(0.3~0.5%)이 아닌 **0.4%(임대차) / 0.5%(매매)**가 적용됩니다.

## 함께 보면 좋은 자취·계약 도구와 가이드

- [전세 vs 월세 손익분기 계산기](https://plainpedia.com/soloroom/tools/jeonse-vs-wolse-calculator/)
- [월세 세액공제 환급액 계산기](https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/)
- [자취 초기비용, 보증금 말고 더 드는 5가지 항목](https://plainpedia.com/soloroom/posts/solo-startup-hidden-costs/)
- [전월세 신고제, 2026년 과태료 대상 바뀐 3가지](https://plainpedia.com/soloroom/posts/rental-report-penalty/)
