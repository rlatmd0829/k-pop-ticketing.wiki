## git branch 전략

```mermaid
flowchart LR
feature --> develop --> staging --> main
```

### main
- 실제 프로덕트(prod) 메인 브랜치


### staging
- 메인 브랜치에 들어가기전 QA를 위한 브랜치

### develop
- 각 feature 기능들을 모아 메인 브랜치에 가기전에 확인하는 브랜치

### feature
- 새로운 기능을 개발하는 브랜치

