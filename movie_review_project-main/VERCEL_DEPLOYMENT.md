# Vercel 배포 가이드

이 프로젝트를 Vercel에 배포하기 위한 단계별 가이드입니다.

## 📋 사전 준비사항

### 1. MySQL 데이터베이스 준비
Vercel은 데이터베이스를 호스팅하지 않으므로, 외부 MySQL 데이터베이스가 필요합니다.

**추천 옵션:**
- ✅ **Railway** (무료 플랜 제공) - https://railway.app
- **PlanetScale** (무료 플랜 제공) - https://planetscale.com
- **AWS RDS** (유료)
- **Google Cloud SQL** (유료)

#### Railway 데이터베이스 설정 (추천)
1. Railway 가입: https://railway.app
2. New Project → Provision MySQL
3. MySQL 클릭 → Variables 탭에서 연결 정보 확인:
   - `MYSQLHOST`
   - `MYSQLUSER`
   - `MYSQLPASSWORD`
   - `MYSQLDATABASE`
   - `MYSQLPORT`

4. 데이터베이스 초기화:
   - Railway MySQL Connect 또는 MySQL Workbench로 접속
   - `config/initDatabase.sql` 파일 내용 실행

---

## 🚀 Vercel 배포 단계

### 1단계: Vercel 계정 및 프로젝트 연결

1. **Vercel 가입**
   - https://vercel.com 접속
   - GitHub 계정으로 로그인

2. **프로젝트 Import**
   ```bash
   # GitHub에 프로젝트 푸시 (아직 안했다면)
   git init
   git add .
   git commit -m "Initial commit for Vercel deployment"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

3. **Vercel에서 Import**
   - Vercel 대시보드 → "Add New..." → "Project"
   - GitHub 저장소 선택
   - Import 클릭

### 2단계: 환경 변수 설정

Vercel 프로젝트 설정에서 다음 환경 변수를 추가하세요:

**Settings → Environment Variables:**

| 변수명 | 값 | 설명 |
|--------|-----|------|
| `MYSQLHOST` | your-mysql-host | Railway MySQL 호스트 |
| `MYSQLUSER` | root | MySQL 사용자명 |
| `MYSQLPASSWORD` | ••••••• | MySQL 비밀번호 |
| `MYSQLDATABASE` | cinema21 | 데이터베이스 이름 |
| `MYSQLPORT` | 3306 | MySQL 포트 |
| `JWT_SECRET` | random-secret-key | JWT 암호화 키 (강력한 랜덤 문자열) |
| `NODE_ENV` | production | 실행 환경 |

**💡 팁:** JWT_SECRET은 강력한 랜덤 문자열을 사용하세요.
```bash
# Node.js에서 생성
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3단계: 배포 설정 확인

**Build & Development Settings:**
- Framework Preset: `Create React App`
- Build Command: `npm run vercel-build` (자동 감지됨)
- Output Directory: `build` (자동 감지됨)
- Install Command: `npm install`

### 4단계: 배포

1. **"Deploy" 버튼 클릭**
2. 빌드 로그 확인
3. 배포 완료 후 생성된 URL 확인

---

## 🔧 배포 후 확인사항

### API 엔드포인트 테스트

배포된 URL이 `https://your-app.vercel.app` 이라면:

```bash
# 1. API 상태 확인
curl https://your-app.vercel.app/api

# 2. 회원가입 테스트
curl -X POST https://your-app.vercel.app/api/users/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"password123"}'

# 3. 로그인 테스트
curl -X POST https://your-app.vercel.app/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

### 프론트엔드 확인

1. 브라우저로 배포된 URL 접속
2. 회원가입/로그인 기능 테스트
3. 영화 목록 조회 테스트
4. 리뷰 작성/조회 테스트

---

## 📁 프로젝트 구조 (변경사항)

```
movie_review_project/
├── api/                    # ✨ 새로 추가됨 - Vercel Serverless Functions
│   └── index.js           # API 진입점
├── config/
│   └── database.js        # MySQL 연결 설정
├── middleware/
│   └── auth.js            # JWT 인증
├── models/
│   ├── User.js
│   └── Review.js
├── routes/
│   ├── users.js
│   ├── reviews.js
│   └── movies.js
├── src/                   # React 프론트엔드
│   ├── components/
│   ├── pages/
│   └── ...
├── public/
├── vercel.json           # ✨ 업데이트됨 - Vercel 라우팅 설정
├── package.json          # ✨ 업데이트됨 - vercel-build 스크립트 추가
├── .env.example          # ✨ 새로 추가됨 - 환경 변수 예제
└── server.js             # 로컬 개발용 (Vercel에서는 사용 안함)
```

---

## 🛠️ 로컬 개발 환경

Vercel 배포 후에도 로컬에서 개발할 수 있습니다:

```bash
# 1. 환경 변수 설정
cp .env.example .env
# .env 파일을 열어 실제 값으로 수정

# 2. 의존성 설치
npm install

# 3. 로컬 개발 서버 실행
npm start
```

**프론트엔드:** http://localhost:3000
**백엔드 API (별도 실행 필요):**
```bash
node server.js
```

---

## 🐛 문제 해결

### 1. API 호출이 실패하는 경우
- Vercel 대시보드 → Deployments → 최신 배포 → Functions 탭에서 로그 확인
- 환경 변수가 올바르게 설정되었는지 확인

### 2. 데이터베이스 연결 실패
```
❌ Railway MySQL 연결 실패
```
- Railway 데이터베이스가 실행 중인지 확인
- 환경 변수 (MYSQLHOST, MYSQLUSER 등)가 정확한지 확인
- Railway 대시보드에서 MySQL이 슬립 모드가 아닌지 확인

### 3. CORS 에러
- `api/index.js`의 CORS 설정 확인
- 배포된 도메인이 `.vercel.app`으로 끝나는지 확인

### 4. 빌드 실패
```bash
# 로컬에서 빌드 테스트
npm run build
```
- 빌드 에러 메시지 확인
- `package.json`의 의존성 확인

---

## 📝 추가 작업 (선택사항)

### 커스텀 도메인 연결
1. Vercel 대시보드 → Settings → Domains
2. 도메인 추가 및 DNS 설정

### 환경별 설정 분리
- Production, Preview, Development 환경별로 다른 환경 변수 설정 가능
- Settings → Environment Variables에서 환경 선택

### 자동 배포 설정
- GitHub main 브랜치에 푸시하면 자동 배포
- PR 생성 시 Preview 배포 자동 생성

---

## ✅ 체크리스트

배포 전 확인사항:

- [ ] MySQL 데이터베이스 준비 완료 (Railway 등)
- [ ] `config/initDatabase.sql` 실행하여 테이블 생성
- [ ] GitHub에 코드 푸시 완료
- [ ] Vercel 프로젝트 생성 및 GitHub 연결
- [ ] 모든 환경 변수 설정 완료
- [ ] 배포 후 API 엔드포인트 테스트
- [ ] 배포 후 프론트엔드 기능 테스트

---

## 🎉 배포 완료!

모든 단계를 완료했다면 프로젝트가 성공적으로 Vercel에 배포되었습니다!

**배포 URL:** `https://your-app.vercel.app`

문제가 발생하면 Vercel Functions 로그를 확인하거나, GitHub Issues에 질문을 남겨주세요.
