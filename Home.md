# 🚀 Development Guide

본 프로젝트는 **AI 기반 앱 현대화 적합도 평가 시스템**의 일관성 있는 개발과 효율적인 협업을 위해 아래의 컨벤션을 준수합니다.

---

## 1. Branch Strategy (Git Flow Lite)
우리는 안정적인 배포와 자유로운 기능 개발을 위해 `Main` - `Develop` - `Feature` 구조를 사용합니다.



* **`main`**: 최종 릴리즈 브랜치. 태그(v1.0.0 등)를 통해 버전을 관리하며 항상 배포 가능한 상태를 유지합니다.
* **`develop`**: 개발의 중심축. 모든 기능(Feature)이 병합되는 브랜치입니다.
* **`feature/{issue-number}-{task-name}`**: 단위 기능 개발 브랜치.
    * 예: `feature/12-rag-pipeline`, `feature/45-lstm-model-train`

### 🔄 Workflow
1. **Issue 생성**: 작업 전 반드시 GitHub Issues에 작업 내용을 등록하고 이슈 번호를 할당받습니다.
2. **Branch 생성**: `develop` 브랜치에서 분기하여 작업을 시작합니다.
3. **Local Work**: 작업 시 커밋 컨벤션을 철저히 준수합니다.
4. **Pull Request**: 작업 완료 후 `develop` 브랜치로 PR을 생성합니다. (최소 1명 이상의 리뷰 권장)
5. **Merge & Delete**: 병합이 완료된 feature 브랜치는 즉시 삭제합니다.

---

## 2. Commit Message Convention
메시지는 가독성을 위해 **`Type: Subject (#Issue)`** 형식을 사용합니다.

| Type | Description |
| :--- | :--- |
| **Feat** | 새로운 기능 추가 |
| **Fix** | 버그 수정 |
| **Ai** | AI 모델링, 데이터 전처리, 프롬프트 엔지니어링 관련 |
| **Docs** | 문서 수정 (Wiki, README, 주석) |
| **Refactor** | 코드 리팩토링 (기능 변화 없음) |
| **Test** | 테스트 코드 추가 및 수정 |
| **Chore** | 빌드 업무, 패키지 매니저 설정 등 기타 작업 |

* **Example**: `Ai: RAG 기반 문서 분석을 위한 벡터 데이터베이스 구축 (#12)`

---

## 3. Issue & PR Template
모든 작업은 기록과 근거를 남기는 것을 원칙으로 합니다.

### 📝 Issue 작성 규칙
* **Title**: `[Type] 작업 제목` (예: [Feat] 로그 파서 구현)
* **Label**: `feature`, `bug`, `AI/ML`, `documentation` 등 적절한 라벨 부착
* **Content**: 해당 작업이 필요한 이유(User Story)와 세부 체크리스트(To-do) 작성

### 🤝 Pull Request 작성 규칙
* **Description**: 무엇이 변했는지, 핵심 로직은 무엇인지 요약
* **Review Point**: 리뷰어가 집중적으로 확인해야 할 코드 영역 명시
* **Reference**: 관련 이슈 자동 닫기 설정 (`Closes #12`)

---