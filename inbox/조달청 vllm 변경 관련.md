
## 2026-12-28

#### vector db 백업
- SpecSim에 있는 최신 db 파일 복사

#### ChatOpenAI 테스트
```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="변경된모델명"
    base_url="http://변경된IP:8000/v1",
    api_key="EMPTY",
)

response = llm.invoke("안녕하세요. 간단하게 자기소개해 주세요.")

print(response.content)
```

#### .env 파일 변경
- .env.dev 일듯
- VLLM_API_BASE_BATCH_1 변경

#### platform/api/resources/llms.yaml 파일 수정
- midm_batch_1 안에 model: 실제 이름으로 (ChatOpenAI에 들어감)

#### scheduler.py 수정 
- 깃헙 기준, platform/infra/workers/batch/scheduler.py 에 자체 vllm watchdog 삭제
- from infra.workers.batch.watchdogs.vllm_watchdog import run_all_watchdogs 제외
- _safe_run_watchdog(), _register_watchdog() 제외
- start_scheduler() 안에 vllm watchdog 관련 제외 (start_at부터 logger.info("vLLM...))

#### 서비스 재시작
- supervisorctl -c supervisor/supervisord.conf restart api
- supervisorctl -c supervisor/supervisord.conf restart batch_worker
- supervisorctl -c supervisor/supervisord.conf stop vllm_batch

#### 참고
- platform/jobs/pipelines/spec/nodes/infer_products_from_content.py
- platform/infra/llm/runtime.py
- platform/infra/llm/registry.py
- platform/infra/llm/providers/vllm.py
- platform/infra/vllm/config.py
- platform/infra/workers/batch/scheduler.py
- platform/.env.dev
- platform/api/core/settings.py
- platform/api/resources/llms.yaml