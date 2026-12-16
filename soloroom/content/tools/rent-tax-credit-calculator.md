---
title: "월세 세액공제 환급액 계산기 (2026년 기준)"
description: "총급여·월세·거주 개월 수만 입력하면 2026년 조세특례제한법 기준 월세 세액공제율(15%·17%), 연간 1,000만 원 한도, 지방소득세 포함 예상 총환급액을 즉시 계산합니다."
summary: "2026년 기준 월세 세액공제 자격 조건(총급여 8,000만 원 이하, 무주택, 전입신고)과 예상 환급액을 10초 만에 계산하는 무료 도구입니다."
date: 2026-12-16T19:45:00+09:00
lastmod: 2026-12-16
draft: false
url: "/tools/rent-tax-credit-calculator/"
toc: false
author: "echochip"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "월세 세액공제 환급액 계산기",
  "url": "https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "All",
  "inLanguage": "ko-KR",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "KRW" },
  "description": "총급여, 월세, 납부 개월 수를 입력해 2026년 기준 월세 세액공제 환급액과 자격 요건을 즉시 확인하는 무료 웹 계산기"
}
</script>

<style>
.pp-tool-box { border: 1px solid var(--main-border-color, #d0d7de); border-radius: 12px; padding: 20px; margin: 16px 0 24px; background: var(--card-bg, rgba(127,127,127,0.04)); }
.pp-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; }
.pp-field label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
.pp-field input[type="number"], .pp-field select { width: 100%; padding: 9px 11px; border: 1px solid var(--main-border-color, #cbd5e1); border-radius: 8px; background: var(--main-bg, #fff); color: inherit; font-size: 0.96rem; }
.pp-checks { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 14px; padding-top: 12px; border-top: 1px dashed var(--main-border-color, #cbd5e1); }
.pp-checks label { display: flex; align-items: center; gap: 6px; font-size: 0.9rem; cursor: pointer; }
.pp-res { margin-top: 18px; padding: 18px; border-radius: 10px; border: 2px solid #2563eb; background: rgba(37, 99, 235, 0.06); }
.pp-res.warn { border-color: #d97706; background: rgba(217, 119, 6, 0.08); }
.pp-kpi-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 12px; }
.pp-kpi { padding: 12px; border-radius: 8px; background: var(--main-bg, #fff); border: 1px solid var(--main-border-color, #e2e8f0); }
.pp-kpi .k { font-size: 0.8rem; opacity: 0.78; }
.pp-kpi .v { font-size: 1.25rem; font-weight: 800; margin-top: 2px; color: #2563eb; }
.pp-badge { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 0.82rem; font-weight: 700; }
.pp-badge.ok { background: #dcfce7; color: #166534; }
.pp-badge.no { background: #fef3c7; color: #92400e; }
</style>

총급여액과 매달 내는 월세를 입력하면 **2026년 기준 월세 세액공제율(15%·17%)**과 연간 한도(1,000만 원), 지방소득세(10%)를 포함한 예상 총환급액을 즉시 계산합니다.

<div class="pp-tool-box" id="rent-calc">
  <div class="pp-grid">
    <div class="pp-field">
      <label for="rc-salary">연간 총급여액 (만 원)</label>
      <input type="number" id="rc-salary" value="4200" min="0" max="30000" step="100">
    </div>
    <div class="pp-field">
      <label for="rc-rent">월세 금액 (만 원, 관리비 제외)</label>
      <input type="number" id="rc-rent" value="65" min="0" max="500" step="1">
    </div>
    <div class="pp-field">
      <label for="rc-months">올해 월세 납부 개월 수</label>
      <input type="number" id="rc-months" value="12" min="1" max="12" step="1">
    </div>
  </div>
  <div class="pp-checks">
    <label><input type="checkbox" id="rc-homeless" checked> 12월 31일 기준 무주택 세대(세대주 또는 조건 충족 세대원)</label>
    <label><input type="checkbox" id="rc-house" checked> 전용 85㎡ 이하 또는 기준시가 4억 원 이하 주택(주거용 오피스텔·고시원 포함)</label>
    <label><input type="checkbox" id="rc-movein" checked> 임대차계약서 주소지와 주민등록등본 주소 일치(전입신고 완료)</label>
  </div>
  <div class="pp-res" id="rc-out"></div>
</div>

<script>
(function() {
  const els = ['rc-salary','rc-rent','rc-months','rc-homeless','rc-house','rc-movein'].map(id => document.getElementById(id));
  const out = document.getElementById('rc-out');
  const fmt = n => Math.round(n).toLocaleString('ko-KR') + '원';

  function calc() {
    const salary = Math.max(0, Number(els[0].value) || 0);
    const rentMan = Math.max(0, Number(els[1].value) || 0);
    const months = Math.min(12, Math.max(1, Number(els[2].value) || 1));
    const okHomeless = els[3].checked;
    const okHouse = els[4].checked;
    const okMovein = els[5].checked;

    const annualRent = rentMan * 10000 * months;
    const cappedRent = Math.min(annualRent, 10000000);
    const rate = salary <= 5500 ? 0.17 : (salary <= 8000 ? 0.15 : 0);

    const reasons = [];
    if (salary > 8000) reasons.push('총급여 8,000만 원 초과(월세 세액공제 대신 현금영수증 소득공제 검토)');
    if (!okHomeless) reasons.push('무주택 세대 요건 미충족');
    if (!okHouse) reasons.push('주택 규모(85㎡ 이하) 또는 기준시가(4억 원 이하) 요건 미충족');
    if (!okMovein) reasons.push('전입신고 미완료(전입신고일 이후 납부한 월세부터 공제 가능)');

    if (reasons.length > 0) {
      out.className = 'pp-res warn';
      out.innerHTML =
        '<span class="pp-badge no">공제 요건 확인 필요</span>' +
        '<p style="margin:10px 0 6px;font-weight:700;">현재 조건에서는 월세 세액공제 적용이 어렵습니다.</p>' +
        '<ul style="margin:0;padding-left:18px;font-size:0.92rem;">' +
        reasons.map(r => '<li>' + r + '</li>').join('') +
        '</ul>' +
        '<p style="margin:10px 0 0;font-size:0.88rem;opacity:0.85;">※ 총급여 8,000만 원 초과 또는 요건 미충족 시에도 국세청 홈택스에서 <strong>주택임차료 현금영수증</strong>을 신청하면 신용카드 등 소득공제(30%) 혜택을 받을 수 있습니다.</p>';
      return;
    }

    const natTax = cappedRent * rate;
    const localTax = natTax * 0.1;
    const totalRefund = natTax + localTax;
    const monthlySave = totalRefund / months;

    out.className = 'pp-res';
    out.innerHTML =
      '<span class="pp-badge ok">세액공제 대상 (' + Math.round(rate * 100) + '% 적용)</span>' +
      '<div class="pp-kpi-row">' +
        '<div class="pp-kpi"><div class="k">예상 총 환급액 (지방소득세 포함)</div><div class="v">' + fmt(totalRefund) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">국세 세액공제액</div><div class="v">' + fmt(natTax) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">지방소득세 절감 (10%)</div><div class="v">' + fmt(localTax) + '</div></div>' +
        '<div class="pp-kpi"><div class="k">월평균 실질 월세 절감</div><div class="v">' + fmt(monthlySave) + '</div></div>' +
      '</div>' +
      '<p style="margin:12px 0 0;font-size:0.88rem;">' +
        '연간 납부 월세 <strong>' + fmt(annualRent) + '</strong> 중 한도 적용 공제대상액은 <strong>' + fmt(cappedRent) + '</strong>입니다. ' +
        (annualRent > 10000000 ? '연간 한도(1,000만 원)를 초과한 ' + fmt(annualRent - 10000000) + '은 공제에서 제외됩니다. ' : '') +
        '실제 환급액은 본인의 산출세액(결정세액) 한도 내에서 지급됩니다.' +
      '</p>';
  }

  els.forEach(el => el.addEventListener('input', calc));
  els.forEach(el => el.addEventListener('change', calc));
  calc();
})();
</script>

## 연말정산 제출 서류 3가지

집주인의 동의는 필요 없으며, 아래 3가지 서류만 회사 연말정산 담당자(또는 놓친 경우 5년 이내 홈택스 경정청구)에 제출하면 됩니다.

1. **주민등록표등본** (주소 변동 이력 포함 — 전입신고일 확인용)
2. **임대차계약서 사본** (계약자가 본인 또는 기본공제대상자 명의)
3. **월세 납입 증빙 서류** (계좌이체 영수증, 무통장입금증, 은행 이체확인증)

## 함께 보면 좋은 자취 생활 가이드

- [월세 세액공제, 자취 첫해 최대 17% 돌려받는 법](https://plainpedia.com/soloroom/posts/rent-tax-credit-first-year/)
- [자취 초기비용, 보증금 말고 더 드는 5가지 항목](https://plainpedia.com/soloroom/posts/solo-startup-hidden-costs/)
- [전월세 신고제, 2026년 과태료 대상 바뀐 3가지](https://plainpedia.com/soloroom/posts/rental-report-penalty/)
- **다른 무료 계산기**: [평형·공정별 인테리어 견적 계산기](https://plainpedia.com/homesense/tools/interior-cost-calculator/) · [가전 전기료·TCO 계산기](https://plainpedia.com/homecraft/tools/appliance-tco-calculator/)

## 출처 및 유의사항

- [조세특례제한법 제95조의2 (월세액에 대한 세액공제)](https://www.law.go.kr/) — 국가법령정보센터 (2026년 기준)
- [국세청 연말정산 안내](https://www.nts.go.kr/) — 국세청
- 본 계산기는 일반적인 연말정산 추정을 위한 참고 도구이며, 개인의 결정세액·종합소득금액·타 세액공제 중복 여부에 따라 실제 환급액이 달라질 수 있습니다.
