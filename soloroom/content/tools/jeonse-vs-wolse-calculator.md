---
title: "전세 vs 월세 손익분기 계산기 (대출금리·세액공제 반영)"
description: "전세 보증금·대출금리·보증보험료와 월세·보증금·세액공제 환급액을 함께 비교해, 내 조건에서 전세와 월세 중 어느 쪽이 월 얼마 유리한지 즉시 계산합니다."
summary: "전세대출 이자, 내 자본 기회비용(예금 금리), 월세 세액공제 환급까지 반영해 전세와 월세의 실질 월 주거비를 정확히 비교하는 계산기입니다."
date: 2026-12-16T20:36:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/jeonse-vs-wolse-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "전세 vs 월세 손익분기 계산기",
  "url": "https://plainpedia.com/soloroom/tools/jeonse-vs-wolse-calculator/",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "전세대출 금리, 보증금 기회비용, 월세 세액공제를 모두 반영해 전세와 월세의 월 실질 주거비를 비교하는 무료 계산기"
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
.pp-kpi .v { font-size: 1.2rem; font-weight: 800; margin-top: 2px; color: #0f766e; }
</style>

전세는 이자·기회비용·보증보험료가 숨어 있고, 월세는 세액공제 환급이 숨어 있습니다. 숫자를 입력하면 **실질 월 주거비와 2년 총비용 차이**를 바로 비교해 드립니다.

<div class="pp-tool-box" id="jw-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="jw-jdep">전세 보증금 (만 원)</label>
      <input type="number" id="jw-jdep" value="18000" min="0" step="500">
    </div>
    <div class="pp-field">
      <label for="jw-mycash">내 보유 현금 (만 원)</label>
      <input type="number" id="jw-mycash" value="4000" min="0" step="500">
    </div>
    <div class="pp-field">
      <label for="jw-loanrate">전세대출 연 금리 (%)</label>
      <input type="number" id="jw-loanrate" value="3.8" min="0" max="15" step="0.1">
    </div>
    <div class="pp-field">
      <label for="jw-opprate">여유 현금 예·적금 연 수익률 (%)</label>
      <input type="number" id="jw-opprate" value="3.0" min="0" max="15" step="0.1">
    </div>
    <div class="pp-field">
      <label for="jw-wdep">월세 보증금 (만 원)</label>
      <input type="number" id="jw-wdep" value="2000" min="0" step="100">
    </div>
    <div class="pp-field">
      <label for="jw-wrent">월세 금액 (만 원)</label>
      <input type="number" id="jw-wrent" value="65" min="0" step="1">
    </div>
    <div class="pp-field">
      <label for="jw-tax">월세 세액공제 적용률</label>
      <select id="jw-tax">
        <option value="0.187" selected>총급여 5,500만 이하 (17% + 지방세 = 18.7%)</option>
        <option value="0.165">총급여 5,500~8,000만 (15% + 지방세 = 16.5%)</option>
        <option value="0">미적용 (소득 초과·무주택 미충족)</option>
      </select>
    </div>
  </div>
  <div class="pp-res" id="jw-out"></div>
</div>

<script>
(function() {
  const ids = ['jw-jdep','jw-mycash','jw-loanrate','jw-opprate','jw-wdep','jw-wrent','jw-tax'];
  const els = ids.map(id => document.getElementById(id));
  const out = document.getElementById('jw-out');
  const fmt = n => Math.round(n).toLocaleString('ko-KR') + '원';

  function calc() {
    const jDep = Math.max(0, Number(els[0].value) || 0) * 10000;
    const cash = Math.max(0, Number(els[1].value) || 0) * 10000;
    const loanRate = Math.max(0, Number(els[2].value) || 0) / 100;
    const oppRate = Math.max(0, Number(els[3].value) || 0) / 100 * 0.846; // 이자소득세 15.4% 차감 세후 수익률
    const wDep = Math.max(0, Number(els[4].value) || 0) * 10000;
    const wRent = Math.max(0, Number(els[5].value) || 0) * 10000;
    const taxRate = Number(els[6].value) || 0;

    // 전세: 대출액 + 자기자본 기회비용 + HUG 보증보험 추정(연 0.128%)
    const jLoan = Math.max(0, jDep - cash);
    const jOwn = Math.min(jDep, cash);
    const jMonthlyInterest = (jLoan * loanRate) / 12;
    const jMonthlyOpp = (jOwn * oppRate) / 12;
    const jMonthlyIns = (jDep * 0.00128) / 12;
    const jTotalMonthly = jMonthlyInterest + jMonthlyOpp + jMonthlyIns;

    // 월세: 월세 - 세액공제(연 1,000만 원 한도) + 월세 보증금 기회비용(또는 대출이자)
    const wLoan = Math.max(0, wDep - cash);
    const wOwn = Math.min(wDep, cash);
    const wMonthlyDepCost = (wLoan * loanRate + wOwn * oppRate) / 12;
    const annualRefund = Math.min(wRent * 12, 10000000) * taxRate;
    const wTotalMonthly = wRent - (annualRefund / 12) + wMonthlyDepCost;

    const diffMonthly = wTotalMonthly - jTotalMonthly;
    const diff2Yr = Math.abs(diffMonthly) * 24;
    const winner = diffMonthly > 0
      ? '<strong>전세</strong>가 월 약 <strong>' + fmt(diffMonthly) + '</strong> (2년 총 <strong>' + fmt(diff2Yr) + '</strong>) 유리합니다.'
      : (diffMonthly < 0
        ? '<strong>월세</strong>가 월 약 <strong>' + fmt(-diffMonthly) + '</strong> (2년 총 <strong>' + fmt(diff2Yr) + '</strong>) 유리합니다.'
        : '전세와 월세의 실질 비용이 거의 동일합니다.');

    const impliedRate = (jDep > wDep) ? ((wRent * 12) / (jDep - wDep) * 100) : 0;

    out.innerHTML =
      '<p style="margin:0 0 10px;font-size:1.05rem;">판정: ' + winner + '</p>' +
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">전세 실질 월 주거비</div><div class="v">' + fmt(jTotalMonthly) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">월세 실질 월 주거비</div><div class="v">' + fmt(wTotalMonthly) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">전월세 전환율</div><div class="v">' + impliedRate.toFixed(2) + '%</div></div>' +
        '<div class="pp-kpi"><div class="k">월세 세액공제 월 환급</div><div class="v">-' + fmt(annualRefund / 12) + '</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 0;font-size:0.86rem;opacity:0.88;">' +
        '전세 내역: 대출(' + fmt(jLoan) + ') 이자 ' + fmt(jMonthlyInterest) + ' + 자기자본 세후 기회비용 ' + fmt(jMonthlyOpp) + ' + 보증보험 추정 ' + fmt(jMonthlyIns) + '.<br>' +
        '※ 전월세 전환율이 내 대출금리보다 높으면 전세가, 낮으면 월세가 유리해지는 것이 기본 원리입니다. 전세 선택 시 반드시 보증보험 가입 가능 여부를 확인하세요.' +
      '</p>';
  }

  els.forEach(el => {
    el.addEventListener('input', calc);
    el.addEventListener('change', calc);
  });
  calc();
})();
</script>

## 함께 보면 좋은 자취·계약 도구와 가이드

- [부동산 중개수수료(복비) 계산기](https://plainpedia.com/soloroom/tools/brokerage-fee-calculator/)
- [월세 세액공제 환급액 계산기](https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/)
- [자취 초기비용 & 월 생활비 시뮬레이터](https://plainpedia.com/soloroom/tools/solo-budget-calculator/)
- [월세 세액공제, 자취 첫해 최대 17% 돌려받는 법](https://plainpedia.com/soloroom/posts/rent-tax-credit-first-year/)
