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
  "generated": "2027-01-03T02:39:42+09:00",
  "repository": "https://github.com/sumatra3d/NeoSuite-Releases",
  "latest_tag": "latest",
  "apps": [
    {
      "id": "neosee",
      "name": "NeoSee",
      "version": "2.2.10",
      "exe": "NeoSee.exe",
      "dir": "NeoSee",
      "file": "NeoSee-Setup-v2.2.10.exe",
      "size": 2431312,
      "sha256": "7f4ae9692b47aee522c70d95fb3d09f39a87a529ee5db4216bc143564e601a6d",
      "url": "https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/NeoSee-Setup-v2.2.10.exe"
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
| NeoUninst | 1.1.10 | `NeoUninst-Setup-v1.1.10.exe` | 2325307 | `216d85df70b30dda418dd868d947bc70c726a646571d1da2608982f0ac2fde9a` |
| NeoPlay | 1.0.7 | `NeoPlay-Setup-v1.0.7.exe` | 37257542 | `b6449ef3ae8d18208c2ae1d4c54afaefd56b86fa4198517af7d481d3c3137140` |
| NeoBlock | 1.0.5 | `NeoBlock-Setup-v1.0.5.exe` | 2374034 | `7274f532f60571f3ce266e8ea390aaafcd11536731078a81415cebde42df019a` |
| NeoZip | 1.0.8 | `NeoZip-Setup-v1.0.8.exe` | 3079714 | `423e457371d77c4b1b76b1da0d450c44355f89c37bbed3f9477e2b7f6941b971` |
| NeoPad | 1.2.9 | `NeoPad-Setup-v1.2.9.exe` | 2364901 | `a7aaeef852873648bab50f9695c4d4cdd9b4873819a71594650bd0e23c92e781` |
| NeoSee | 2.2.10 | `NeoSee-Setup-v2.2.10.exe` | 2431312 | `7f4ae9692b47aee522c70d95fb3d09f39a87a529ee5db4216bc143564e601a6d` |
| NeoExplorer | 1.0.7 | `NeoExplorer-Setup-v1.0.7.exe` | 2345754 | `b3f1ebe5920e76786ae0258a95f8f683b2dc087a78bf2284483ee8ce774be4dd` |
| NeoDoc | 1.1.4 | `NeoDoc-Setup-v1.1.4.exe` | 2399874 | `26a7fa7f574d383575f2752edbf615a59dc63fdaa2282f7860f9ce64aff218fa` |
| NeoUpdater | 1.0.4 | `NeoUpdater-Setup-v1.0.4.exe` | 2318024 | `0af7542f1b8952d1e8f8ef2bb04e58b784cb634ecffebd91da0de0ace1d1c93b` |
| NeoGuard | 1.0.4 | `NeoGuard-Setup-v1.0.4.exe` | 2462323 | `9bfb4c6384234641a95a20cd07a5e60ac19b36c27d74ee9cd2ad28cc88dba5ee` |
| NeoShot | 1.0.2 | `NeoShot-Setup-v1.0.2.exe` | 2297467 | `ac7f071873f33ebab81588a307d374f1b5e7776cdfd162abd674f6138531a0e8` |

내려받기 주소 형식:
`https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/<설치본 파일명>`

## 설치 방법

1. Release `latest` 에서 원하는 앱의 `*-Setup-v*.exe` 를 내려받습니다.
2. 설치본을 실행합니다. (관리자 권한 없음, 설치 위치 `%LOCALAPPDATA%\NeoSuite\<앱>`)
3. 이미 설치된 앱은 `NeoUpdater` 로 한 번에 확인·업데이트할 수 있습니다.

## 검증

- 내려받은 설치본의 SHA-256 이 위 표 / `manifest.json` 과 일치하는지 확인하세요.
  PowerShell: `Get-FileHash .\NeoSee-Setup-v2.2.10.exe -Algorithm SHA256`
- `NeoUpdater` 는 다운로드 후 SHA-256 을 자동 검증하며, 일치하지 않는 파일은 즉시 삭제하고 설치하지 않습니다.

## 새 버전 배포 절차 (관리자용)

1. 각 앱 저장소의 CI 아티팩트에서 `*-Setup-v<버전>.exe` 를 내려받습니다.
2. Release `latest` 의 에셋을 새 설치본으로 교체합니다 (`gh release upload latest <file> --clobber`).
3. `manifest.json` 의 해당 앱 `version` · `file` · `size` · `sha256` · `url` 을 갱신하고 `main` 에 커밋합니다.
4. `NeoUpdater` 실행 → [새로고침] 으로 새 버전이 `업데이트` 로 표시되는지 확인합니다.

---
Copyright (C) 2026 NeoSuite
