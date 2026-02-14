# Resistor Calc

웹에서 저항 색띠를 선택해 저항값을 계산하는 반응형 페이지입니다.

## 주요 기능

- 4밴드 / 5밴드 저항 계산
- 색띠 버튼 클릭 시 실시간 저항값, 오차, 범위 계산
- 상단 저항 모형에 선택 색상 실시간 반영
- 현재 모드 반대(4B/5B)를 보여주는 우측 상단 미니 토글
- 즐겨찾기 저장/복원 (`localStorage`)
- 모바일/고해상도 환경 대응 반응형 UI

## 로컬 실행

정적 페이지라 서버 없이도 파일 열기로 동작하지만, 모바일 테스트는 로컬 서버를 권장합니다.

```bash
cd /mnt/c/programin/resistor_calc
python3 -m http.server 5173 --bind 0.0.0.0
```

브라우저 접속:

- PC: `http://localhost:5173`
- 같은 Wi-Fi의 모바일: `http://<PC_IP>:5173`

## 프로젝트 구조

- `index.html`: UI + 스타일 + 계산 로직 + 즐겨찾기 로직
- `screen.png`: 초기 디자인 참고 이미지

## GitHub 배포

### 1) 로컬 저장소 초기화

```bash
git init
git add .
git commit -m "Initial commit: resistor calculator"
```

### 2) GitHub 저장소 연결 후 푸시

```bash
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

예시 URL:

- `https://github.com/<username>/resistor_calc.git`

## Cloudflare Pages 연동

Cloudflare Dashboard 기준:

1. `Workers & Pages` -> `Create` -> `Pages` -> `Connect to Git`
2. GitHub 저장소 `resistor_calc` 선택
3. Build settings:
   - Framework preset: `None`
   - Build command: (비움)
   - Build output directory: `/`
4. `Save and Deploy`

정적 단일 HTML 프로젝트라 별도 빌드가 필요 없습니다.

## 선택: 직접 업로드 배포

Git 연동 대신 파일 업로드 방식도 가능:

1. `Pages` -> `Create project` -> `Direct Upload`
2. 프로젝트 폴더 업로드

## 라이선스

필요 시 `MIT` 등 원하는 라이선스를 추가하세요.
