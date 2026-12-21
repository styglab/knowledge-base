



Keycloak 관리자 페이지에 접속하세요. 

1. Realm을 ai-platform으로 선택
2. Clients 클릭
3. Create client 클릭

### General settings

| 항목 | 입력값 |
|---|---|
| Client type | OpenID Connect |
| Client ID | portal-members |
| Name | Portal Member Management |

### Capability config

| 항목 | 설정 |
|---|---|
| Client authentication | ON |
| Authorization | OFF |
| Standard flow | OFF |
| Direct access grants | OFF |
| Implicit flow | OFF |
| Service accounts roles | ON |

Login settings는 비워두고 저장하면 됩니다.


## 1. 관리자 권한 세분화 기능 활성화

Keycloak 관리 화면에서 다음 순서로 진행하세요.

1. Realm이 ai-platform인지 확인
2. 왼쪽 메뉴 Realm settings 클릭
3. General 탭 선택
4. Admin Permissions → ON
5. Save 클릭

활성화하면 왼쪽 메뉴에 Permissions가 나타납니다.

## 2. 앞으로 설정할 권한

| 기능                   | 허용 여부 |
| -------------------- | ----- |
| 사용자 조회               | ✅     |
| 프로젝트 그룹 조회           | ✅     |
| 프로젝트 하위 그룹 생성        | ✅     |
| 프로젝트 멤버 추가·제거        | ✅     |
| 사용자 삭제               | ❌     |
| 사용자 비밀번호 변경          | ❌     |
| platform-admin 그룹 변경 | ❌     |
| Keycloak 전체 관리       | ❌     |