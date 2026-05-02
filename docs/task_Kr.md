# task_Kr.md — 퀀트 체험 프로젝트

## TASK 1. 메인 페이지 구현
- 검수: 브라우저에 메인 페이지가 정상 표시되고 입력 동작
- 상태: 🔄 진행 중
  - TASK 1-1. HTML 기본 구조           ✅ 완료
  - TASK 1-2. 입력창 + 버튼 배치       ✅ 완료
  - TASK 1-3. 입력값 검증 (6자리 숫자) 🔄 진행 중
  - TASK 1-4. 결과 표시 영역           ⏳ 대기

## TASK 2. 백엔드 API
- 검수: /api/stocks/{code} 호출 시 JSON 반환
- 상태: ⏳ 대기
  - TASK 2-1. yfinance 연동 함수
  - TASK 2-2. /api/stocks/{code} 엔드포인트 정의
  - TASK 2-3. 에러 처리 (404, 500)

## TASK 3. 차트 표시
- 검수: 30일치 일봉이 차트로 그려짐
- 상태: ⏳ 대기
  - TASK 3-1. Chart.js 설치 + 기본 차트
  - TASK 3-2. API 응답 → 차트 데이터 매핑
  - TASK 3-3. 분봉/일봉 토글
