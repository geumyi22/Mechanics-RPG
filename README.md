# Mechanics RPG

> **🏁 프로젝트 종결 / PROJECT CLOSED — 2026-12-14 (KST)**
>
> 소유자의 결정으로 이 프로젝트의 개발·기능 추가·유지보수·신규 배포를 종료합니다. 기존 소스·릴리스·문서·검증 기록은 역사 자료로 보존하며, 아래 로드맵과 미완료 항목은 활성 개발 계획이 아닙니다. 새로운 작업을 예정하지 않습니다.
>
> 기존 공개 Stable·Pre-release 및 로컬 TEST 이력은 그대로 보존합니다. v1.4.131 Stable 미게시·원본 미확보·실제 게임 E2E 미완료는 마지막 기록대로 남깁니다.
>
> Development has ended. Existing source, releases, and documentation remain available as historical records. No further releases or maintenance are planned.


> **2026-11-18 저장소 점검:** GitHub `main/source/world`과 공개 Stable은 **v1.4.48**, 최신 공개 Pre-release는 **v1.4.118 TEST**입니다. 2026-10-24에 기록된 **v1.4.134 TEST**와 **v1.4.131 후보**는 별도 로컬 개발 이력이며, 현재 GitHub에 동일한 게임 소스·바이너리가 확인되지 않습니다. 따라서 **v1.4.131 Stable은 아직 배포되지 않았습니다.** 실제 Bedrock E2E와 외부 팩 호환성 역시 완료로 단정하지 않습니다.

> **정리/복구 현황:** [2026-11-18 저장소 전체 점검·정리 후보·버전별 출처](docs/REPOSITORY-MAINTENANCE-20261118.md) · [2026-10-24 마지막 로컬 TEST 상태](docs/CURRENT-STATUS-v1.4.134-20261024.md) · [v1.4.131 Stable 작업 차단 사유](https://github.com/geumyi22/Mechanics-RPG/issues/13). 과거 버전 검증 근거는 문서와 Git 이력에 보존합니다.

> **2026-10-17 최신 Pre-release:** [v1.4.118 TEST — 전체 월드 및 통합 애드온](https://github.com/geumyi22/Mechanics-RPG/releases/tag/v1.4.118) 게시·두 파일 SHA-256 대조 완료. 공식 `main` 소스는 여전히 v1.4.48이며, v1.4.64 Alpha도 보존합니다. v1.4.118 자동 생성 Source code ZIP은 첨부된 최신 월드와 다릅니다. 외부 팩 참조 4개가 포함되지 않아 독립 실행을 보증하지 않으며, Bedrock E2E는 NOT RUN입니다. [배포 기록](docs/V1.4.118-CHAT-RELEASE-PREP.md).

Minecraft Bedrock 기반 커스텀 RPG 프로젝트 **메크닉스 RPG(Mechanics RPG)** 전용 저장소입니다.

> `Geumyi-Minecraft-System`과 완전히 분리합니다. GSC/GSCM/GST/GDS/실서버 운영 파일은 이 저장소에 넣지 않습니다.

## 현재 상태

| 항목 | 상태 |
|---|---|
| 저장소 | `geumyi22/Mechanics-RPG` |
| 기본 브랜치 | `main` |
| 개발 브랜치 | `dev` |
| 최신 정식 기준 Release | **v1.4.48 SAFE GUARD** (`main` 소스) |
| 최신 실험 Pre-release | **[v1.4.118 TEST](https://github.com/geumyi22/Mechanics-RPG/releases/tag/v1.4.118)** — 월드·통합 애드온 업로드, 해시·압축 검사 PASS, 실제 E2E 미실행 |
| v1.4.48 분류 | **최신 릴리즈/기능 기준 베이스 — full Bedrock E2E 미검증** |
| 마지막 full release-gate E2E PASS | **v1.4.20** |
| source file count | **294** |
| Static validation | **PASS** |
| deterministic package / CRC / re-extracted hashes | **PASS** |
| v1.4.48 exact-package full Bedrock release-gate E2E | **NOT RUN** |
| 아공간 UI 계열 실기기 근거 | v1.4.42~43에서 9×3 상자형 UI/아이템 렌더링 확인 |

`source/world/`는 v1.4.48 SAFE GUARD 기준 월드 소스를 보존하며 `SOURCE-MANIFEST.json`으로 전체 파일 크기와 SHA-256을 추적합니다.

## v1.4.48 핵심

- 아공간: **9×3 = 27칸** 상자형 UI
- 역사적 `geumyi:subspace_v3_head / stage / journal` 저장 체계 유지
- 28~36번 역사 슬롯의 안전 overflow migration 유지
- 무기/스킬템/내구도/인챈트/이름/Lore/동적 속성 등 특수 데이터 아이템은 저장 차단
  - `아공간이 그 힘을 버티지 못합니다.`
- 셜커/Bundle 계열은 저장 차단
  - `아공간이 셜커를 거부합니다.`
- 보안관 탄환/6발 묶음 등 명시적 안전 커스텀 스택은 기존 허용 규칙 유지
- 사신 대낫 및 보안관 리볼버의 기존 1인칭 외형은 릴리즈에서 변경하지 않음
- 무기 3인칭 TEST1~28은 **종료된 로컬 실험**이며 v1.4.48 source/main/Release에 포함하지 않음

## 검증 경계

v1.4.48은 **source/static/package 검증을 통과한 최신 릴리즈 베이스**입니다.  
그러나 exact-package 전체 Bedrock release-gate E2E가 실행되지 않았으므로 **안정화 검증 완료 버전이라고 부르지 않습니다.**

v1.4.20은 실제 Bedrock release-gate E2E 8개 핵심 항목을 통과한 마지막 정식 검증 기준입니다.

## 운영 원칙

- 실제 Bedrock에서 실행하지 않은 것은 “정상 작동/완료”라고 단정하지 않습니다.
- **Static / Mock / Bedrock E2E**를 구분합니다.
- 기존 정상 직업/사신/상점/퀘스트/NPC/햇빛 로직을 요청 없이 재작성하지 않습니다.
- 큰 변경은 기능 단위 브랜치/커밋으로 나눕니다.
- 릴리스용 `.mcworld`, `.zip`은 source tree에 누적하지 않고 Actions artifact / GitHub Release로 관리합니다.
- manifest UUID/API dependency는 기준 패키지를 보존합니다.
- 신규 기능의 정식 `main` 편입은 사용자 승인과 변경 검증 후 진행합니다. **실기기 E2E는 지후 판단에 따른 선택사항**이고, 생략 시 상태를 `UNVERIFIED`로 기록합니다.
- 별도 Alpha `Pre-release`는 정적/패키지 검사 후 E2E 없이 게시할 수 있으나 **안정성 보증 없이 실험판으로 표시**합니다.

## 저장소 구조

```text
Mechanics-RPG/
├─ source/world/
├─ tools/
├─ docs/
├─ .github/workflows/
├─ SOURCE-MANIFEST.json
├─ HANDOFF.md
├─ PROJECT-STATUS.md
├─ ROADMAP.md
├─ CHANGELOG.md
├─ VERSION-MATRIX.md
├─ TESTING.md
└─ SECURITY-NOTES.md
```

## 현재 manifest 기준

- BP/RP version: `1.4.48`
- min engine: `1.26.50`
- `@minecraft/server 2.9.0`
- `@minecraft/server-ui 2.1.0`
- Script entry: `scripts/main.js`

자세한 검증 상태는 [TESTING.md](TESTING.md), 아공간 이력은 [docs/SUBSPACE-DEVELOPMENT.md](docs/SUBSPACE-DEVELOPMENT.md), 무기 3인칭 실험은 [docs/WEAPON-THIRD-PERSON-EXPERIMENTS.md](docs/WEAPON-THIRD-PERSON-EXPERIMENTS.md)를 확인합니다.

## 2026-10-10 월드 작업 최신 현황 (GitHub 릴리스와 별도)
- 후지가 중세 마을을 **직접 건축**하기로 하여 AI 마을 자동 건축은 중단했습니다.
- Side Nature v1~v4는 채팅 시험 월드이며 v4는 산 높이/절단면/방향별 지형 문제가 확인돼 **미승인**입니다.
- 중세 마을·자연 지형 월드 자체는 더 수정하지 않았고, 별도로 **v1.4.64 개발 브랜치 Alpha 릴리스**만 게시했습니다.
- 최신 진행/11개 건축 결함/재개 조건: [docs/CURRENT-WORLD-WORK.md](docs/CURRENT-WORLD-WORK.md).
- 옛 설계는 [이전 인수인계](docs/HANDOFF-2026-10-10-MEDIEVAL-VILLAGE-v3.md)에 역사 기록으로 보관합니다. 채팅 v1.4.100 시험본은 main v1.4.48 Release가 아닙니다.

## 2026-10-10 — 실험 릴리스 및 브랜치 관리
- 새 [v1.4.64 Hacker Redesign Alpha](https://github.com/geumyi22/Mechanics-RPG/releases/tag/v1.4.64) Pre-release: 5개 누락된 해커 임시 아이콘 보완 및 `SOURCE-MANIFEST` 재생성. 자동 정적 검사·패키징 PASS. 실제 게임 E2E **NOT RUN**.
- 게임 공식 `main` 소스는 **여전히 v1.4.48**. v1.4.64 Pre-release는 `release/v1.4.64-preview` 분리 브랜치/태그에서 제작.
- 기존 v1.4.20/v1.4.48 릴리스는 복구를 위해 보존. 커밋 이력의 강제 재작성과 미병합 브랜치 삭제는 하지 않음.

---

## 이전 개발 현황 공지 (2026년 10월, 역사 기록)

아래 내용은 해당 날짜에 확인한 시험본·검증 기록이며, 현재 GitHub Stable 배포 상태를 의미하지 않습니다. 이후 확인된 사용자 테스트 정정과 실제 바이너리 보유 여부는 위 최신 점검을 우선합니다.

> **2026-10-24 현행 상태:** 로컬 개발 시험본 **v1.4.134 TEST** (Spread/Spring·J♠ 기사 변경, 정확한 Bedrock E2E 미검증). GitHub `main/source/world` 및 공개 Stable은 **v1.4.48**, 최신 공개 Pre-release는 **v1.4.118 TEST**입니다. 로컬 시험 바이너리와 본체 소스는 아직 GitHub에 게시되지 않았습니다. **[최신 상태·해시·미완료 작업](docs/CURRENT-STATUS-v1.4.134-20261024.md)** 참조. 아래 과거 날짜별 내용은 당시 기록으로 유지합니다.

> **2026-10-22 독립 재감사:** 복구한 v1.4.131 VV 시험본의 ZIP 5개 CRC, JSON 208개, JS 17개, PNG 190개, 내부 7개 팩 일치, 사용자 LevelDB 바이트 보존 PASS. P3.5/P4 PBR 선언 누락은 후보에 보완했으나 **외부 RP 3개가 미포함되어 Vibrant Visuals 실제 호환성은 미해결**, Stable/Release 미게시입니다. [독립 감사 및 실게임 검증 게이트](docs/V1.4.131-VV-INDEPENDENT-AUDIT-20261022.md).

> **2026-10-22 최신 VV 호환성 시험본 (Stable 미게시):** [v1.4.131 후보·정확한 SHA·7개 팩 보존·GitHub 릴리즈 인계](docs/V1.4.131-VV-CANDIDATE-HANDOFF-20261022.md). 정적 검사 PASS지만 Vibrant Visuals 실제 활성화 및 전체 Bedrock E2E 미검증. **공개 Stable v1.4.48 유지**. 신규 .mcworld/.mcaddon은 아직 GitHub Release에 업로드하지 않았습니다.

> **2026-10-22 사용자 실게임 정정:** 갑옷 거치대 보호는 **사용자 확인 완료**, 카드 술사는 **일부 기능 실게임 확인**으로 보고되었습니다. 적용 빌드·세부 테스트 범위는 아직 미기록이므로 v1.4.131 전체 E2E PASS 또는 Stable 승격으로 확대하지 않습니다. [검증 정정 기록](docs/V1.4.131-USER-VERIFICATION-20261022.md). 이전 P3.5 보호 실패는 당시 테스트 이력입니다.


> **2026-10-22 독립 패키지 감사:** v1.4.131 로컬 후보 .mcworld/.mcaddon의 내부 7개 팩과 원본 LevelDB 보존을 재검사했습니다. 정적 검증 PASS이지만 **실게임 E2E 미실행·갑옷 거치대 보호 실패·외부 팩 4개 미포함** 상태이므로 Stable/최신 공개 릴리즈로 승격하지 않았습니다. [독립 감사 기록](docs/V1.4.131-INDEPENDENT-PREFLIGHT-20261022.md).
> **2026-10-22 개발 상태:** 최신 로컬 제작본 **v1.4.131 Card Magician + Vibrant Visuals compatibility (TEST / E2E 미검증)**, 기존 GitHub `main/source/world`는 v1.4.48. 최신 개발본 ZIP/MCWORLD는 아직 GitHub Release 자산이나 소스 트리에 게시하지 않았습니다. **Stable 릴리즈는 [v1.4.48](https://github.com/geumyi22/Mechanics-RPG/releases/tag/v1.4.48)로 유지**됩니다. 카드 술사·갑옷 거치대 보호 등 남은 실게임 검증과 외부 팩 호환성을 확인해야 합니다. [최신 검증 기록](docs/V1.4.131-LOCAL-STATUS-20261022.md) · [릴리즈 채널 원칙](docs/RELEASE-CHANNELS.md).
