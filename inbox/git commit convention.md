
## **1. 기본 형식**

```
<type>(<scope>): <description>
```

예시:

```
feat(airflow): add annual model training pipeline
fix(mlflow): correct training year filter
refactor(dag): simplify remote batch task creation
```

- `type`: 변경 유형
    
- `scope`: 변경 대상 또는 모듈 (선택 사항)
    
- `description`: 변경 내용
    

## **2. 커밋 유형**

|Type|의미|
|---|---|
|`feat`|새로운 기능 추가|
|`fix`|버그 수정|
|`refactor`|기능 변경 없는 코드 구조 개선|
|`perf`|성능 개선|
|`docs`|문서 수정|
|`style`|코드 포맷, 공백 등 수정|
|`test`|테스트 코드 추가 및 수정|
|`build`|빌드 및 의존성 변경|
|`ci`|CI/CD 설정 변경|
|`chore`|기타 유지보수 작업|
|`revert`|기존 커밋 되돌리기|

공식 규격에서는 `feat`, `fix`를 명시하고 있으며, 나머지 유형은 프로젝트 규칙에 따라 추가할 수 있습니다.

conventionalcommits.org+1

## **3. 작성 원칙**

- 영문 소문자로 시작
    
- 명령형 동사 사용 (`add`, `update`, `remove`, `fix`)
    
- 제목은 가능하면 50자 내외로 작성
    
- 문장 끝에 마침표 생략
    
- 하나의 커밋에는 하나의 논리적 변경사항만 포함
    
- 복잡한 변경사항은 본문에 변경 이유 작성
    

|권장하지 않는 방식|권장 방식|
|---|---|
|`update code`|`fix(mlflow): correct year filter`|
|`Added GPU pool`|`feat(airflow): add GPU pool`|
|`modify dag.py`|`feat(airflow): add extraction check`|
|`bug fix`|`fix(training): handle missing experiment`|
|`final version`|`chore(release): prepare v1.0.0`|

## **4. 현재 DGPM 프로젝트의 커밋 메시지 예시**

|변경사항|커밋 메시지|
|---|---|
|학습 DAG 신규 개발|`feat(airflow): add annual training DAG`|
|데이터 추출 여부 확인|`feat(airflow): add extraction check`|
|MLflow 학습 이력 확인|`feat(mlflow): add training history check`|
|학습 기준연도 적용|`fix(mlflow): correct training year filter`|
|GPU Pool 적용|`feat(airflow): add GPU concurrency control`|
|Skip 처리 개선|`fix(airflow): handle skipped extraction tasks`|
|공통 함수 분리|`refactor(airflow): extract remote batch helper`|
|Docker 이미지 설정|`build(docker): update training image`|
|README 수정|`docs: update deployment guide`|
|배포 버전 변경|`chore(release): bump version to 1.0.0`|

## **5. Scope는 어떻게 정하는가?**

현재 프로젝트라면 다음 정도로 통일하는 것을 추천합니다.

```
airflow
mlflow
docker
extract
train
predict
aggregate
api
dashboard
release
```

Scope는 파일명보다는 **기능 또는 컴포넌트 단위**로 관리하는 것이 좋습니다. Scope는 필수가 아니므로 작은 프로젝트에서는 생략해도 됩니다.

## **6. 지금 변경한 코드의 커밋 메시지**

데이터 추출 여부 확인 기능과 Skip 처리를 추가한 것이라면 다음을 추천합니다.

추천 커밋 메시지

복사

`feat(airflow): add conditional data extraction`

여러 변경사항을 함께 커밋한다면 본문까지 작성하면 됩니다.

```
feat(airflow): enhance annual training pipeline

- Add conditional data extraction
- Filter MLflow runs by training year
- Handle skipped extraction and training tasks
- Limit concurrent training using GPU pool
```

실제 Git diff는 확인하지 않았으므로 위 메시지는 지금까지 논의한 변경사항을 기준으로 작성했습니다.

개인적으로는 DGPM뿐 아니라 앞으로 개발하는 DataOps, MLOps, LLMOps 프로젝트에서도 `type(scope): description` **형식으로 통일**하는 것을 권장합니다.

공식 규격: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/?utm_source=chatgpt.com)