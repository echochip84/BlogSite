# Plainpedia (`plainpedia.com`) — BlogSite

생활·주거 의사결정 기준과 무료 계산 도구를 제공하는 멀티 Hugo 정적 사이트 저장소입니다.

## 통합 허브 및 전문 섹션

- **Plainpedia 통합 허브**: https://plainpedia.com/
- **홈센스 노트** (집수리·인테리어·하자 대응): https://plainpedia.com/homesense/
- **정리수납 연구소** (공간별 정리·수납·미니멀): https://plainpedia.com/tidylab/
- **살림의 정석** (청소·세탁·주방·가전 관리): https://plainpedia.com/homecraft/
- **자취 생활 백서** (1인 가구·전월세 계약·생활비): https://plainpedia.com/soloroom/

## 무료 인터랙티브 계산기 · 자가진단 도구 (10종)

1. [월세 세액공제 환급액 계산기 (2026년 기준)](https://plainpedia.com/soloroom/tools/rent-tax-credit-calculator/)
2. [부동산 중개수수료(복비) 계산기](https://plainpedia.com/soloroom/tools/brokerage-fee-calculator/)
3. [전세 vs 월세 손익분기 계산기](https://plainpedia.com/soloroom/tools/jeonse-vs-wolse-calculator/)
4. [자취 초기비용 & 월 고정생활비 시뮬레이터](https://plainpedia.com/soloroom/tools/solo-budget-calculator/)
5. [평형·공정별 인테리어 견적 계산기](https://plainpedia.com/homesense/tools/interior-cost-calculator/)
6. [도배·장판·강마루 소요량(롤 수) & 시공비 계산기](https://plainpedia.com/homesense/tools/wallpaper-flooring-calculator/)
7. [집 결로·곰팡이·누수 원인 자가진단기](https://plainpedia.com/homesense/tools/mold-leak-diagnosis/)
8. [가전 전기료·5년 총소유비용(TCO) 계산기](https://plainpedia.com/homecraft/tools/appliance-tco-calculator/)
9. [얼룩별 제거법 & 옷감별 세탁 처방기](https://plainpedia.com/homecraft/tools/laundry-stain-guide/)
10. [옷장·행거 수납 용량 & 비우기 목표 계산기](https://plainpedia.com/tidylab/tools/closet-storage-calculator/)

## 아키텍처

- 정적 사이트 생성: Hugo (`echochip-chirpy-hugo`)
- 배포 인프라: Cloudflare Workers Static Assets (블로그별 전용 프로젝트 격리)
