# 카카오톡 요약 대시보드

카카오톡 단체방 AI 요약을 보여주는 GitHub Pages 웹 대시보드입니다.

🔗 **대시보드:** https://biyy2.github.io/kakao-summary-dashboard

## 구조

```
index.html          # 대시보드 웹페이지
data/
  summaries.json    # 봇이 주기적으로 업데이트하는 요약 데이터
```

## 데이터 형식 (`data/summaries.json`)

```json
{
  "last_updated": "2024-01-01T12:00:00+00:00",
  "rooms": {
    "group1": {
      "display_name": "프로젝트 단체방",
      "summaries": [
        {
          "created_at": "2024-01-01T12:00:00+00:00",
          "text": "AI 요약 텍스트",
          "message_count": 50,
          "tags": ["결정사항", "액션아이템"]
        }
      ]
    }
  }
}
```

## 봇 연동

`kakao-summary-bot`이 `!요약` 명령을 감지하면:
1. 최근 메시지를 AI로 요약
2. 이 저장소의 `data/summaries.json` 업데이트 후 `git push`
3. GitHub Pages가 자동으로 대시보드에 반영
4. 카카오톡 채팅방에 대시보드 링크 알림
