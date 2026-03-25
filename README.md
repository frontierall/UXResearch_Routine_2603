# Research Routine Tracker

매일 반복하는 리서치 루틴을 체크리스트로 관리하는 경량 웹앱입니다.
별도 설치나 서버 없이 `index.html` 파일 하나만으로 동작합니다.

웹 URL : https://frontierall.github.io/UXResearch_Routine_2603/

## 주요 기능

- **프로젝트별 루틴 관리** — 여러 프로젝트를 만들고 각각 독립적인 루틴 목록을 관리
- **일별 체크** — 오늘 완료한 항목을 체크하고 달성률을 실시간으로 확인
- **연속 달성 스트릭** — 하루도 빠짐없이 루틴을 완료한 날이 이어질수록 스트릭 카운트 증가
- **데이터 영구 저장** — 브라우저의 `localStorage`에 저장되어 새로고침 후에도 유지
- **항목 편집/삭제** — 편집 모드에서 불필요한 루틴 항목 삭제 가능

## 사용 방법

1. `index.html`을 브라우저에서 열기
2. **+ 프로젝트** 버튼으로 프로젝트 생성
3. 입력창에 루틴 항목을 입력하고 **추가** 버튼 클릭
4. 매일 완료한 항목을 체크하여 달성률 관리

## 기술 스택

- HTML / CSS / Vanilla JavaScript
- 외부 의존성 없음
- 데이터 저장: `localStorage` (`rrt_v1` 키)

## 데이터 구조

```
{
  projects: [{ id, name, routines: [{ id, text }] }],
  checks:   { [projectId]: { [YYYY-MM-DD]: [routineId, ...] } },
  streaks:  { [projectId]: { count, last } },
  active:   projectId
}
```

## 주의사항

- 데이터는 브라우저 로컬에만 저장되므로 다른 기기나 브라우저와 동기화되지 않습니다.
- 브라우저의 사이트 데이터를 삭제하면 모든 데이터가 초기화됩니다.
