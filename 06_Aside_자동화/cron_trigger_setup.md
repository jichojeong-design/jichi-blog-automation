# ⏰ 매일 아침 09:00 KST 정각 무인 자동발행 외부 트리거 설정 가이드 (방법 A)

> GitHub Actions 무료 플랜의 `schedule: cron` 지연(6~15시간 밀림 및 누락)을 우회하여,  
> **PC가 꺼져 있어도 매일 아침 09:00 KST 정각에 3초 이내로 즉시 실행**되도록 `workflow_dispatch` API를 호출하는 방법입니다.

---

## 🔑 사전 준비: GitHub Fine-grained PAT 발급 (1회만)
1. GitHub 로그인 ➔ 우측 상단 프로필 ➔ **Settings** ➔ **Developer settings** ➔ **Personal access tokens** ➔ **Fine-grained tokens** ➔ **Generate new token**
2. **Repository access**: `Only select repositories` ➔ `jichojeong-design/jichi-blog-automation` 선택
3. **Permissions → Repository permissions → Actions**: **`Read and write`** 로 설정 (나머지는 No access)
4. **Generate token** 클릭 후 발급된 토큰 복사 (`<YOUR_GITHUB_PAT>`)

---

## 옵션 1. `cron-job.org` (무료 · 초 단위 정시 실행 권장)
1. [https://cron-job.org](https://cron-job.org) 무료 회원가입 및 로그인 ➔ **CREATE CRONJOB** 클릭
2. 아래 값을 그대로 입력 후 저장:
   - **Title**: `지치 블로그 매일 아침 09시 자동발행`
   - **URL**: `https://api.github.com/repos/jichojeong-design/jichi-blog-automation/actions/workflows/daily_blog.yml/dispatches`
   - **Execution schedule**: Every day at `09:00` (Timezone: `Asia/Seoul`)
   - **Advanced 탭 → Request method**: `POST`
   - **Headers**:
     - `Authorization`: `Bearer <YOUR_GITHUB_PAT>`
     - `Accept`: `application/vnd.github+json`
     - `Content-Type`: `application/json`
   - **Request body**:
     ```json
     {"ref":"main"}
     ```
3. 저장 후 **TEST RUN** 버튼을 눌러 GitHub Actions에 즉시 실행(`completed` / `queued`)이 뜨는지 확인합니다.

---

## 옵션 2. Google Apps Script (외부 사이트 가입 없이 구글 계정으로 실행)
1. [https://script.google.com](https://script.google.com) 접속 ➔ **새 프로젝트** 생성
2. 아래 코드 붙여넣기 (`<YOUR_GITHUB_PAT>` 부분만 본인 토큰으로 교체):

```javascript
function triggerDailyBlog() {
  const token = '<YOUR_GITHUB_PAT>'; // 발급받은 GitHub Fine-grained PAT
  const url = 'https://api.github.com/repos/jichojeong-design/jichi-blog-automation/actions/workflows/daily_blog.yml/dispatches';

  const res = UrlFetchApp.fetch(url, {
    method: 'post',
    contentType: 'application/json',
    headers: {
      Authorization: 'Bearer ' + token,
      Accept: 'application/vnd.github+json'
    },
    payload: JSON.stringify({ ref: 'main' }),
    muteHttpExceptions: true
  });

  Logger.log('HTTP ' + res.getResponseCode() + ': ' + res.getContentText());
}
```

3. 상단 **저장** 후 **실행** 테스트(HTTP 204 응답이면 성공)
4. 왼쪽 시계 아이콘(**트리거**) ➔ **트리거 추가**:
   - 실행할 함수: `triggerDailyBlog`
   - 이벤트 소스: **시간 기반**
   - 시간 기반 트리거 유형: **일 타이머**
   - 시간 선택: **오전 9시 ~ 10시** (또는 8시 ~ 9시)
