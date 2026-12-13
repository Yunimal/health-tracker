# 왓츠미 프로토타입

2026년 8~9월에 혼자 개발, 가족 3명이 3개월 실제 사용.

이번 UMC 시즌에는 이 경험을 바탕으로 전부 새로 만듭니다.

## 해 본 것

- 말로 한 기록을 AI가 음식, 잠, 기분 등으로 나눠 저장
- "커피 때문인가?" 같은 내 추측을 모아서 기록과 비교
- 평가셋 60개로 프롬프트 버전별 정확도 비교 (tests/golden)

## 스택

Next.js, TypeScript, Supabase, Claude API, vitest

AI Coding Assist: claude code 
프롬프트와 파싱 정확도는 평가셋 60개 검증
