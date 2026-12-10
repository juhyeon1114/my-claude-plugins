---
name: push
description: "현재 브랜치를 remote에 푸시한다. \"푸시해\", \"push해\" 요청 시 사용한다."
model: sonnet
---

- 현재 브랜치를 remote에 푸시한다.
- upstream이 없으면 `-u origin <브랜치>` 로 설정하며 푸시한다.
- 이력이 달라 거절되면 강제 푸시하지 않고 사용자에게 묻는다.
- 강제 푸시는 사용자가 지시했을 때만 `--force-with-lease` 로 한다.
- 아직 커밋하지 않은 변경 사항은 커밋하지 않는다.
