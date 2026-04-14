# AI 사주 재물운 분석 사이트

## 프로젝트 구조
```
saju-money/
├── app/
│   ├── page.tsx              ← 메인 (랜딩+입력+로딩+프리뷰+결제)
│   ├── layout.tsx
│   ├── result/[token]/       ← 결제 후 전체 결과 페이지
│   │   ├── page.tsx
│   │   └── ResultClient.tsx
│   └── api/
│       ├── generate/route.ts ← 만세력 계산 + Claude API 호출
│       ├── payment/route.ts  ← 주문 생성 + Supabase 저장
│       └── confirm/route.ts  ← 결제 승인 + 이메일 발송
├── lib/
│   ├── manseryeok.ts         ← 만세력 계산 라이브러리
│   └── supabase.ts           ← DB 클라이언트 + 스키마
└── .env.local                ← 환경변수 (아래 참고)
```

## 환경변수 설정 (.env.local)
```
NEXT_PUBLIC_SUPABASE_URL=         # Supabase 프로젝트 URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=    # Supabase anon key
SUPABASE_SERVICE_ROLE_KEY=        # Supabase service role key
ANTHROPIC_API_KEY=                # Anthropic API key
NEXT_PUBLIC_TOSS_CLIENT_KEY=      # 토스페이먼츠 클라이언트 키
TOSS_SECRET_KEY=                  # 토스페이먼츠 시크릿 키
RESEND_API_KEY=                   # Resend API key
NEXT_PUBLIC_SITE_URL=https://sajumoney.kr
```

## Supabase 설정
Supabase 대시보드 SQL Editor에서 아래 실행:
```sql
-- lib/supabase.ts의 SCHEMA_SQL 내용 복붙해서 실행
```

## 배포 (Vercel)
```bash
npm install -g vercel
vercel --prod
```
Vercel 대시보드에서 환경변수 설정 후 재배포

## 이미지 교체
- app/page.tsx 랜딩 페이지의 "메인 표지 이미지 영역" div를 <img> 태그로 교체
- public/images/ 폴더에 이미지 넣고 경로 연결

## 가격
- 5년 플랜: ₩29,900 (2026~2030)
- 15년 플랜: ₩59,900 (2026~2040)
