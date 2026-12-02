# 인수인계 (최신 1건, 매번 덮어쓴다)

- 갱신: 2026-11-27 회사 Windows. 마지막 배포 99f6670a(Avatar 이니셜 글자 크기 정수, 40 이하 Medium 48 이상 SemiBold). 그 앞 1a955c2b(입력 부품 테두리, Table 머리). 시작은 `git pull` 뒤 이 파일. 지난 일은 log.md "기록". 사이트 세부 규격은 필요할 때만 docs/site-detail.md.

## 한 것 (11-21, 집 Mac)

- **Figma 싱크 최종 검수**(사용자 "피그마 싱크 최종 검수", 읽기 전용): 변수 359(YDS 247, Typography 73, Shape 9, Elevation 30), 컴포넌트 세트 118(변형 수까지, 목록 밖 세트 0), 문서 프레임 Documentation/Code 링크 170, 템플릿 화면 81 모두 저장소와 일치. 11-18 뒤 바뀐 컴포넌트(Dialog, Command Palette, Top App Bar 등)는 11-18 저녁, 밤 싱크에 들어 있고 모달 스크롤바 수정은 Figma 와 상관없음. Figma 링크가 가리키는 사이트 위치(#usage, #code) 91곳을 서버와 로컬에서 확인해 모두 있음(11-19 "앵커 없음" 은 검사 스크립트 문제였다). Mac 기준점 저장(figma-quick save).
- **Mega Menu 지금 페이지 글자(Figma)**: 사용자 "남은 차이 Figma 에 맞추기". 인스턴스 글자는 부품의 fontStyle 변수로 되돌아가 바꿀 수 없어서, 부품 원본(3143:2639)의 첫 링크 "토익"(3143:2644) 글자 범위를 `fontStyle/semibold` 변수에 묶었다(사이트 대표 그림과 예시도 첫 링크가 지금 페이지). 대표 그림 인스턴스 3509:15888 도 SemiBold, 다른 링크는 Regular. 인스턴스는 이 하나뿐. 텍스트 변수는 `setBoundVariable` 이 아니라 `setRangeBoundVariable(0, 길이, 'fontStyle', 변수)` 로 묶어야 먹는다.
- **서버 확인**: dist/ybm-ds.css, ybm-ds.js 는 로컬과 같다. yds.txt 는 11-20 AI 규칙(마크업을 컴포넌트 .md 에서 읽기) 이 아직 없어 변경분2 가 서버에 안 올라간 것으로 보인다.

- **구조 그림 레퍼런스처럼(11-21, 3d00eeb2)**: 사용자 레퍼런스(옆에서 긴 화살표, 이름 줄 맞춤). 58쪽 모두 재고 캡처해 검토: 옆 우선, 이름과 부품 거리 그림 여백만큼, 화살표 끝은 실제로 보이는 것(글자 줄, 칠한 칸, 아이콘, 구분선, 가짜 요소 실제 자리)에, 이름 있는 부품을 품은 투명 묶음은 점선 테두리, 다른 것에 바짝 붙거나 스치는 자리 피함, 한 요소의 부품 클래스 둘은 한 번만. 라이트, 다크, 375 에서 밖으로 나감과 겹침 0(Bottom Navigation 만 작아 촘촘). Figma 문서 프레임에는 구조 그림이 없어 Figma 할 일 없음. 규칙은 docs/site-detail.md 구조 그림 줄.

## 남은 일

1. **서버 올리기(사용자, 11-27 묶음)**: `(서버업로드)/yds_20261127_변경분.zip`(371파일, 지금 서버 파일과 하나씩 md5 비교, 11-20 부터 11-27 아바타까지 모두 포함) 을 서버 `/yds/` 에 덮어 푼다. 서버를 비우고 올리면 `전체/yds_20261127_전체.zip` 하나. 서버에서 지울 것 `/yds/v1.0.0`, `/yds/v1.1.0`, `/yds/templates/thumbs/index.json`(남아 있으면).
1-1. **Figma 싱크 때(11-26 입력 선, 표 머리)**: Text Field(input, textarea), Select, Field Button, Code Input, Multi Select, Table Pagination 선택 상자의 기본 테두리를 stroke/neutral 로, 마우스 올림 변형이 있으면 stroke/neutral-solid. Table 머리 줄 바탕 bg/neutral-weak-alpha, 글자 SemiBold, 머리 아래선 stroke/neutral-weak. Avatar(11-27): 이니셜 글자 20→11, 24→12, 36→16, 40→18, 48→20, 56→24, 64→28, 80→32, 96→40, 108→48, 굵기 40 이하 Medium 48 이상 SemiBold, Avatar Group +N 도 같은 굵기(크기 20, 24→11, 36→13, 40→14, 48→16, 56→20, 64→22). 이 부품이 들어간 템플릿 화면도 따라온다(figma-quick changed 로 확인).
3. **Figma 3441:43347(아이콘 위치 이미지)**: 사용자가 "우선 보류".
4. **시험 접수 화면(시작 전에 멈춤)**: 어디에 둘지(YDS 템플릿 / works 아래 서비스 화면)를 먼저 묻는다. 가까운 템플릿은 시험 신청, 시험 일정, 고사장 신청, 시험 접수 완료.
5. **Figma 싱크 때**: Table 헤더 고정(요청 접수). 답을 기다리는 것(진행 도넛 색, 템플릿 "토익" 글, toeic 다크 버튼 대비)은 그대로.
6. 다음 버전은 `node sync.mjs release x.y.z`(사용자 확인 뒤).
7. **폴더 이름 바뀜 확인(묻고 나서)**: 저장소 밖 `works/project/_publish/publish.ps1`, `tools/server-zip.mjs`, README 의 로컬 예시 경로 `../../../../ybm-ds/dist/` 는 아직 예전 이름. Mac 도 11-19 에 works/yds 로 바꿨다(launch.json 의 ds-preview 경로, uipatterns/scripts/sync-ybm-ds.js 가 yds 를 먼저 찾게).

8. **보류(12-02 사용자 "보류")**: 옅은 회색 토큰 한 단계 올리기(yteam 제안). 라이트 bg/transparent-pressed, bg/neutral-weak-alpha 를 static-black-alpha-200 → 300, bg/neutral-weak-alpha-pressed 300 → 400, stroke/neutral-muted 300 → 400. 다크 모드도 올릴지, muted 가 weak 와 거의 같아지는 두 선 규칙 정리는 다시 하자고 할 때 정한다. 원본은 tokens/figma-variables.json(Figma 변수 스냅샷). 전후 캡처를 보여 줬고 되돌려 둠.
9. **커밋 전**: Get Started "토큰 아끼는 팁" 첫 줄을 "yds-full.txt 대신 yds.txt 를 저장해서 사용하세요." 로(site/build.mjs, 12-02 이전 사용자 "저장해서 사용해, 토큰을 아끼는 용도"). 캡처 중 사용자가 멈춤, 배포 여부 확인 전.

## 주의

- **공개 주소에 /site/ 를 쓰지 않는다**: 사이트 주소는 build.mjs `SITE_URL`(= /yds/), Figma 문서 링크는 tokens/links.mjs. 서버 묶음은 /yds/site/ 가 남으면 멈춘다.
- **서버 묶음**: `node tools/server-pack.mjs`(지시 때만, 올리기는 사용자). 결과는 `(서버업로드)/`(git 제외). 변경분은 `전체/` 의 지난 전체 zip 과 풀어서 md5 비교해 바뀐 파일만 묶는다.
- **Figma 로 큰 코드 넘기기**: `use_figma` 는 50KB 까지. 큰 것은 `tokens/.figma-tplpage/<이름>.json` → `node tokens/figma-payload.mjs <이름>` → `upload_assets` 로 `_payload` 사각형에 올려 풀고, 끝나면 지운다.
- **Figma 글자 찾기**: 인스턴스 안 글자는 먼저 `frame.findAll(() => false)` 로 한 번 훑는다. 일부만 바꿀 때는 deleteCharacters / insertCharacters 로 스타일과 링크를 지킨다.
- 숨은 브라우저 패널과 헤드리스 Chrome 은 requestAnimationFrame 이 멈춘다. 움직임은 setTimeout 으로 바꿔 잰다.
- Windows 에서 deploy 검사가 "site/build.mjs 실패" 로 멈추면 대개 파일 잠금이다. `node site/build.mjs` 를 한 번 돌리고 다시 한다.
- 템플릿은 생성기(`site/templates/gen/*.mjs`)를 고친다. 생성물 손 수정은 다음 빌드에서 되돌아간다.
