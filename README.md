# NeoSuite-Releases — 설치본 전용 공개 배포 저장소

NeoSuite 제품군 11종(NeoUninst · NeoPlay · NeoBlock · NeoZip · NeoPad · NeoSee · NeoExplorer · NeoDoc · NeoUpdater · NeoGuard · NeoShot)의
**Windows 설치본(.exe) 공개 배포 저장소**입니다.

- 이 저장소에는 **설치본 파일과 업데이트 매니페스트(`manifest.json`)만** 올라갑니다.
- 각 앱의 **소스 코드는 비공개 저장소**(`sumatra3d/NeoUpdater` 등)에서 관리되며, 여기에는 포함되지 않습니다.
- 모든 설치본은 Inno Setup 6 으로 빌드되며, 게시자는 `NeoSuite` 입니다.
- 설치 시 관리자 권한(UAC)이 필요 없습니다. 설치 위치: `%LOCALAPPDATA%\NeoSuite\<앱>`

## 업데이트 매니페스트

`NeoUpdater`(NeoSuite 공식 패치·업데이트 매니저)가 아래 주소의 `manifest.json` 을 읽어 업데이트 여부를 판단합니다.

```
https://raw.githubusercontent.com/sumatra3d/NeoSuite-Releases/main/manifest.json
```

```json
{
  "schema": 1,
  "generated": "2026-12-31T11:40:00+09:00",
  "repository": "https://github.com/sumatra3d/NeoSuite-Releases",
  "latest_tag": "latest",
  "apps": [
    {
      "id": "neosee",
      "name": "NeoSee",
      "version": "2.2.7",
      "exe": "NeoSee.exe",
      "dir": "NeoSee",
      "file": "NeoSee-Setup-v2.2.7.exe",
      "size": 2336241,
      "sha256": "93e169245b118afde9750c67e8d487ed31b53cdf7728147436d682c5c6da6c50",
      "url": "https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/NeoSee-Setup-v2.2.7.exe"
    }
  ]
}
```

| 필드 | 의미 |
| --- | --- |
| `id` | 앱 식별자(소문자) — `neouninst` `neoplay` `neoblock` `neozip` `neopad` `neosee` `neoexplorer` `neodoc` `neoupdater` `neoguard` `neoshot` |
| `name` | 표시 이름 |
| `version` | 최신 버전 (`X.Y.Z`) — 설치본 exe 의 `FileVersion` 과 비교합니다 |
| `exe` · `dir` | 설치된 실행 파일 경로 `%LOCALAPPDATA%\NeoSuite\<dir>\<exe>` (NeoDoc 은 `NeoDoc\NeoHWP.exe`) |
| `file` | 릴리스 에셋 설치본 파일 이름 |
| `size` | 설치본 바이트 크기 — 다운로드 크기 검증에 사용 |
| `sha256` | 설치본 SHA-256 (소문자 64자) — **100% 일치할 때만 설치** |
| `url` | 설치본 다운로드 주소 (`https://github.com/...`) — `github.com` · `githubusercontent.com` 외 도메인은 거부 |

## 최신 설치본 (Release `latest`)

| 앱 | 버전 | 설치본 | 크기 (bytes) | SHA-256 |
| --- | --- | --- | ---: | --- |
| NeoUninst | 1.1.8 | `NeoUninst-Setup-v1.1.8.exe` | 2325123 | `ce03d0ed40bd0285d5921360dd75a8a4e598b4e6f3c1e371d564d416ffb58470` |
| NeoPlay | 1.0.5 | `NeoPlay-Setup-v1.0.5.exe` | 37254654 | `aa072e3a67fd84cb8ed94f308af8ec4daf94f8b0bba46b5570cbf2c8baf257b9` |
| NeoBlock | 1.0.4 | `NeoBlock-Setup-v1.0.4.exe` | 2374015 | `6168f02650fa845b9bad2fe4dd0c42899b9f11158c55ce8dad42da45c1e1a0b7` |
| NeoZip | 1.0.6 | `NeoZip-Setup-v1.0.6.exe` | 3078970 | `a3a355d6c31f4f392ca7b925b5feca526ce799213dbcdb310c6d4677814b88c8` |
| NeoPad | 1.2.7 | `NeoPad-Setup-v1.2.7.exe` | 2364653 | `31e87db3d05750e5ec18b3e967e9ce5aa70554413a9c1a4d8d656d3df58ec8ba` |
| NeoSee | 2.2.7 | `NeoSee-Setup-v2.2.7.exe` | 2336241 | `93e169245b118afde9750c67e8d487ed31b53cdf7728147436d682c5c6da6c50` |
| NeoExplorer | 1.0.4 | `NeoExplorer-Setup-v1.0.4.exe` | 2345127 | `687e014a73a26c6b0edf9962255af55778e5b371d6ad8885b00b99a8415e6372` |
| NeoDoc | 1.1.1 | `NeoDoc-Setup-v1.1.1.exe` | 2389257 | `064ed5fa015229de4151d3328ca8c79621e7dc5b3e61de81a815b11de645f43a` |
| NeoUpdater | 1.0.2 | `NeoUpdater-Setup-v1.0.2.exe` | 2317739 | `6d26b1bd3c63807d6a9951a061293e3aa389f5a20db15e098273bc0aceb766b6` |
| NeoGuard | 1.0.1 | `NeoGuard-Setup-v1.0.1.exe` | 2457238 | `042f0f73beb930ba907a9a1abe9decdaadc48d9d35bf582f66bbdbebec29d377` |
| NeoShot | 1.0.0 | `NeoShot-Setup-v1.0.0.exe` | 2297036 | `e2447b76c47eba0289d7b594c4595bd7f9775a87283df5ddc759ecb9a1a4b751` |

내려받기 주소 형식:
`https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/<설치본 파일명>`

## 설치 방법

1. Release `latest` 에서 원하는 앱의 `*-Setup-v*.exe` 를 내려받습니다.
2. 설치본을 실행합니다. (관리자 권한 없음, 설치 위치 `%LOCALAPPDATA%\NeoSuite\<앱>`)
3. 이미 설치된 앱은 `NeoUpdater` 로 한 번에 확인·업데이트할 수 있습니다.

## 검증

- 내려받은 설치본의 SHA-256 이 위 표 / `manifest.json` 과 일치하는지 확인하세요.
  PowerShell: `Get-FileHash .\NeoSee-Setup-v2.2.7.exe -Algorithm SHA256`
- `NeoUpdater` 는 다운로드 후 SHA-256 을 자동 검증하며, 일치하지 않는 파일은 즉시 삭제하고 설치하지 않습니다.

## 새 버전 배포 절차 (관리자용)

1. 각 앱 저장소의 CI 아티팩트에서 `*-Setup-v<버전>.exe` 를 내려받습니다.
2. Release `latest` 의 에셋을 새 설치본으로 교체합니다 (`gh release upload latest <file> --clobber`).
3. `manifest.json` 의 해당 앱 `version` · `file` · `size` · `sha256` · `url` 을 갱신하고 `main` 에 커밋합니다.
4. `NeoUpdater` 실행 → [새로고침] 으로 새 버전이 `업데이트` 로 표시되는지 확인합니다.

---
Copyright (C) 2026 NeoSuite
