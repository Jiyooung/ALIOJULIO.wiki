
# 알리오 플러스 API 사용법

## axios로 데이터 받아오는 법

기본적으로 axios는 JavaScript 객체를 'JSON'으로 직렬화(serialize)로 사용하기 때문에, application/x-www-form-urlencoded 포멧을 활용해서 데이터를 보내야 하는 경우 몇가지 우회 방법을 사용 해야 한다.

우리가 사용하는 방법은 아래와 같다.

### qs 라이브러리 사용
``` js
const qs = require('qs');
axios.post(aliourl, qs.stringify({ "X-API-AUTH-KEY" : aliokey, pageSize : 3 }))
    .then(function (response) {
        console.log(response.data);
    })
    .catch(function (error) {
        console.log(error);
    });
```
위와 같이 response.data를 활용하면 아래와 같이 값이 전송된다.

``` text
[
  {
    evtNa: '[제2회 미래전략컨퍼런스] 코로나19와 초불확실성 시대: 회복력에 관한 도전과 대응',
    apbaNa: '한국개발연구원',
    hostType: '직접',
    hostName: null,
    cateNaPath: '행사 > 세미나 > 컨퍼런스',
    evtType: '온라인',
    address: '세종특별자치시 남세종로 263 (반곡동) KDI 유튜브 채널 생중계',
    chrgDeptNe: '글로벌경제실',
    chrgNa: '나정현',
    chrgTel: '044-550-4055',
    chrgEml: 'lalajh@kdi.re.kr',
    aplYn: 'N',
    aplStDt: null,
    aplEndDt: null,
    aplMthUrl: null,
    aplMthTel: null,
    aplMthEml: null,
    aplMthEtc: null,
    evtStDt: '2020-12-04',
    evtEndDt: '2020-12-04',
    evtTime: '09:30~17:30',
    evtDsc: '금번 컨퍼런스를 통해 코로나19 사태에 대한 한국과 주요국의 현안⋅대책을 공유하여 회복력에 관한 대응과 도전을 살
펴보고자 합니다. 또한, 급변하는 국제 정세를 예측하기 어려운 만큼, 초불확실성 시대에 한국이 나아갈 길과 글로벌 차원에서의  
협력 방안을 모색하고자 합니다.\r\n' +
      '\r\n' +
      '마지막으로 본 컨퍼런스는 내년 2021년 3월에 맞이할 KDI 개원 50주년과도 연관이 있는 뜻깊은 국제 행사입니다. 한국 경제
발전을 위해 걸어 온 KDI의 발자취를 돌아보면서 앞으로의 50년을 어떻게 준비할지를 오늘의 소중한 발표와 토론을 통해 고견을 들
을 수 있길 기대합니다.\r\n' +
      '\r\n' +
      '여러분들과 함께 과거와 현재의 ‘위기를 읽고, 미래를 내다봄’으로써 “보다 나은 새로운 시대”를 열기 위해(For a Better Next Normal), 본 행사가 그 디딤돌이 될 수 있기를 바랍니다.',
    evtTar: null,
    actCnt: null,
    payYnNa: '무료',
    payDsc: null,
    cateNa: '컨퍼런스'
  },
  {
    evtNa: '원더티켓 온라인 관람 인증샷 및 후기 이벤트',
    apbaNa: '한국관광공사',
    hostType: '직접',
    hostName: null,
    cateNaPath: '행사 > 문화/예술 > 레저/여가',
    evtType: '온라인',
    address: '강원도 원주시 세계로 10 (반곡동) 한반도관광센터',
    chrgDeptNe: '한반도관광센터',
    chrgNa: '장혜연',
    chrgTel: '033-738-3388',
    chrgEml: 'hyeyeonc@knto.or.kr',
    aplYn: 'Y',
    aplStDt: '2020-11-28',
    aplEndDt: '2020-12-21',
    aplMthUrl: 'http://(인스타그램) https://www.instagram.com/2020dmzwonderticket/ (페이스북)https://www.facebook.com/2020dmzwonderticket ',
    aplMthTel: null,
    aplMthEml: null,
    aplMthEtc: null,
    evtStDt: '2020-11-28',
    evtEndDt: '2020-12-21',
    evtTime: '종일',
    evtDsc: '2020 DMZ 원더티켓 - 바람이 들어준다면\r\n' +
      '  - 비무장지대 일원을 평화 상징 공간으로 재디자인 하기 위한 공연관광 콘텐츠\r\n' +
      "  - 최접경지역을 '꿈이 이뤄지는 곳'이라는 새로운 의미를 부여하고, 평화관광의 가능성을 제시하는 스토리와 첨단기술을 
접목한 공연\r\n" +
      '\r\n' +
      '[참여방법]\r\n' +
      "1. 인스타그램 또는 페이스북 '원더티켓' 팔로우\r\n" +
      "2. 원더티켓 앱으로 네이버TV '원더티켓' 공연 시청 인증샷을 촬영!\r\n" +
      '3. 촬영한 인증샷을 본인 계정 인스타그램, 페이스북에 #원더티켓 #원더티켓인증샷 #원더티켓네이버TV 해시태그와 함께 업 
로드\r\n' +
      '4. 페이스북은 이벤트페이지에 코멘트로 해당 URL 입력',
    evtTar: '전 국민',
    actCnt: '100명',
    payYnNa: '무료',
    payDsc: null,
    cateNa: '레저/여가'
  },
  {
    evtNa: '2020년 대한민국 지식재산대전',
    apbaNa: '한국발명진흥회',
    hostType: '직접',
    hostName: null,
    cateNaPath: '행사 > 견학/탐방 > 전시회',
    evtType: '온 · 오프라인',
    address: '서울특별시 강남구 영동대로 513 (삼성동) 전시관',
    chrgDeptNe: '발명진흥실',
    chrgNa: '차민영',
    chrgTel: '02-3459-2794',
    chrgEml: 'cmy@kipa.org',
    aplYn: 'N',
    aplStDt: null,
    aplEndDt: null,
    aplMthUrl: null,
    aplMthTel: null,
    aplMthEml: null,
    aplMthEtc: null,
    evtStDt: '2020-12-01',
    evtEndDt: '2020-12-04',
    evtTime: '09:00~18:00',
    evtDsc: '□ 행 사 명 : 2020 대한민국지식재산대전\r\n' +
      '\r\n' +
      '□ 행사목적 : 우수한 지식재산(특허, 디자인, 상표) 관련 제품·기술의 유통을 촉진하고 4차 산업혁명 관련 기술 동향 공유 
등 대국민 인식 제고\r\n' +
      ' \r\n' +
      '□ 일    자 : 2020년 12월 1일(화) ~ 12월 4일(금), 4일간\r\n' +
      '\r\n' +
      '□ 장    소 : 코엑스 HALL C (3F)\r\n' +
      '\r\n' +
      'o (주최 및 주관) 특허청 / 한국발명진흥회\r\n' +
      '\r\n' +
      ' o (참석자(안)) 국무총리, 국가지식재산위원회장, 특허청장 등\r\n' +
      '      * 정세균 국무총리 행사 상반기 행사 참석 사진(2020년 6.24 제55회 발명의 날) \r\n' +
      '\r\n' +
      '□ 주요 전시관 구성 계획\r\n' +
      ' o (K-Invention관) 코로나19 극복을 위한 발명품 전시\r\n' +
      '      * 진단키트관, K-워크스루관, 일상용품관 등\r\n' +
      '\r\n' +
      ' o (IP BIZ관) 우수 특허제품의 판로개척·자금조달을 위한 비즈니스 매칭관 운영\r\n' +
      '\r\n' +
      ' o (IP JOB) 한국건설기술연구원, 서울산업진흥원(SBA), 지식재산 유관기관, IP보유기업과 IP전문인력 간 매칭을 위한 채용
상담관 운영\r\n' +
      '\r\n' +
      ' o (국민안전 발명챌린지관) 재난 현장을 책임지는 경찰, 소방, 해양경찰 공무원의 국민안전 관련 직무발명 우수 수상작 전
시\r\n' +
      '\r\n' +
      ' o (지식재산디딤돌 홍보관) 17개 지역지식재산센터 IP 디딤돌 수혜 우수 창업자 사례 및 IP 디딤돌 사업 홍보\r\n' +     
      '\r\n' +
      ' o (IP활용 전략 홍보관) 지식재산활용전략 지원사업 우수 성과물 및 지원사업 홍보\r\n' +
      '\r\n' +
      ' o (지식재산거래사업우수사례 홍보관) 국유특허·기술거래·아이디어 공모 사업 관련 우수작 전시\r\n' +
      '□ 대한민국 발명특허대전\r\n' +
      '\r\n' +
      ' o (시 상) 대통령상 1개, 국무총리상 2개 외 과학기술정보통신부·산업통상자원부장관상, 특허청장상 등 수여(58개)\r\n' +      '\r\n' +
      ' o (수상작전시) 우수 특허제품의 홍보 강화 및 판매 지원\r\n' +
      '\r\n' +
      '□ 상표·디자인권展\r\n' +
      '\r\n' +
      ' o (시 상) 국내 우수 상표·디자인을 선정하여 수상작 (8건 내외) 전시\r\n' +
      '\r\n' +
      ' o (특별 전시) 상표·디자인권 마인드 확산을 위한 최근 이슈가 되는 상표·디자인권 관련 기획 전시관 등 운영\r\n' +     
      '\r\n' +
      '□ 서울국제발명전시회 \r\n' +
      '\r\n' +
      ' o (시 상) 대상(10개), 금·은·동상 등 총 300여점 \r\n' +
      '\r\n' +
      ' o (전 시) 30여개국 이상이 참가하여, 국내외 우수발명품의 교류 및 해외 진출 판로 개척 도모\r\n' +
      '\r\n' +
      '□ 참가비 및 제공 내역 \r\n' +
      '\r\n' +
      ' o 참가비 : 없음\r\n' +
      ' o 전시 판넬 및 전시 물품 전시를 위한 부스 제공\r\n',
```