# SSU_notice_alert

[SSU:catch](https://scatch.ssu.ac.kr/%ea%b3%b5%ec%a7%80%ec%82%ac%ed%95%ad/), 숭실대학교 전자정보공학부 ([학사](http://infocom.ssu.ac.kr/kor/notice/undergraduate.php), [대학원](http://infocom.ssu.ac.kr/kor/notice/graduateSchool.php)), [차세대반도체학과](https://www.disu.ac.kr/community/notice)의 새로운 공지사항을 Slack 메시지로 보내주는 서비스

| Package         | Version |
|-----------------|---------|
| python          | 3.14    |
| beautifulsoup4  | 4.15.0  |
| python-dotenv   | 1.2.4   |
| requests        | 2.34.2  |

```bash
pip install -r requirements.txt
```

Slack webhook URL은 프로젝트 루트의 `.env`에만 저장 (Git에 포함되지 않음)

```dotenv
LAB_SLACK_URL=<Slack webhook URL>
```
