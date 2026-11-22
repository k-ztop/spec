# 데이터 모델 / Data model

JSON Schema 2020-12. `$id` = `https://github.com/k-ztop/spec/blob/main/data-model/<file>` (SP-1). TTA ③ 초안의 기계용 정본입니다.

| 종류 / Kind | 파일 / Files |
|---|---|
| 리소스 봉투 / Envelope | `resource_envelope`, `object_meta`, `resource_status`, `resource_phase`, `resource_kind` |
| 리소스 kind (테넌트 `resource_kind`, 플랫폼 `platform_resource_kind`) | `policy`, `policy_set`, `profile`, `catalog_entry`, `provisioning_target`, `pep`, `provider`, `identity_provider`, `claim_mapping`, `source`, `risk_rule`, `policy_model`, `site`, `detection_rule`, `response_rule`, `playbook`, `playbook_run`, `webhook`, `role`, `admin`, `key`, `setting`, `resource`, `change_request`, `approval_line`, `approval_request`, `approval_delegation`, `trust_exception`, `response_action`, `tenant_admission`, `principal`, `loa_mapping`, `cas_client`, `radius_client`, `ldap_directory`, `api_client`, `secret`, `notification_preference`, `notification`, `risk_score`, `audit_export`, `retention_policy`, `admin_access_ip` / 플랫폼: `tenant`, `tenant_assignment`, `user`, `organization_idp`, `security_policy`, `mail_setting`, `siem_target`, `appearance`, `backup_schedule`, `recording_policy`, `sample`, `backup`, `container`, `certificate`, `release`, `alert`, `platform_operation` (+ `admin`, `admin_access_ip`, `secret`, `api_client`, `notification_preference`, `notification`, `audit_export` 공용) |
| 접근 요청 (AuthZEN) | `access_subject`, `access_resource`, `access_action`, `access_context`, `access_evaluation_request` |
| 결정 / Decision | `decision`(+`DecisionContext`), `obligation`, `decision_token_claims` |
| 값 타입 / Values | `entity_ref`, `n2sf_grade`, `loa`, `localized_text`, `risk`, `attribute_value`, `device_posture`, `enforcement_command_type`, `bundle`, `bundle_content` |
| 코드 목록 / Catalogs | `catalog/*.yaml` (근거 코드, 의무 유형, 행위, 엔터티 유형, 표준 속성, CAEP 이벤트, 알림 사건) — 형식 `catalog/catalog.v1.schema.json` |

작성 규칙 / Authoring rules (speccheck가 검사):

- 파일 이름 `<snake_name>.v<N>.schema.json`. 루트 `title`은 PascalCase이고 생성 타입 이름이 됩니다.
- 속성이 있는 객체와 열거형은 **파일 루트나 `$defs` 항목**에만 두고, `$defs` 키 = `title`. Go·Java 생성 이름이 같아집니다.
- 필드는 snake_case. 서버만 쓰는 필드는 `readOnly: true`(TTA 수준 S), 비밀값은 `writeOnly: true`(`Secret.value`만).
- 실행형 kind(`ResponseAction`·`AuditExport`·`PlatformOperation`)는 처음 Apply할 때 한 번만 실행되고, Delete는 취소입니다.
- 값을 그대로 담는 맵은 `additionalProperties`만 두고 `existingJavaType`으로 Java `Map`을 지정합니다. `additionalProperties: true`는 쓰지 않습니다(기본값과 같고 Go 생성에 해가 됨).
- kind 스키마의 `spec`은 모르는 필드를 막고(`additionalProperties: false`), AuthZEN 엔터티·이벤트 `data`는 모르는 필드를 허용합니다(전방 호환).
