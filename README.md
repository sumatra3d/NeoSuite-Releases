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
  "generated": "2027-01-02T00:37:49+09:00",
  "repository": "https://github.com/sumatra3d/NeoSuite-Releases",
  "latest_tag": "latest",
  "apps": [
    {
      "id": "neosee",
      "name": "NeoSee",
      "version": "2.2.9",
      "exe": "NeoSee.exe",
      "dir": "NeoSee",
      "file": "NeoSee-Setup-v2.2.9.exe",
      "size": 2430491,
      "sha256": "5eb32910d25882bb122c687336c7ffdf46dca9c3c6186243195ce67b2be7d190",
      "url": "https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/NeoSee-Setup-v2.2.9.exe"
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
| NeoUninst | 1.1.9 | `NeoUninst-Setup-v1.1.9.exe` | 2325333 | `18ac716bb628bd9f488b99cfbb7e6f45ae7f752b913b27b1b02a267dc9e9facf` |
| NeoPlay | 1.0.6 | `NeoPlay-Setup-v1.0.6.exe` | 37255857 | `092ec6c9cc3a16a4061a5d40e0952d04d9662cc49e104d160c4d10a6d90e2bc1` |
| NeoBlock | 1.0.4 | `NeoBlock-Setup-v1.0.4.exe` | 2374015 | `6168f02650fa845b9bad2fe4dd0c42899b9f11158c55ce8dad42da45c1e1a0b7` |
| NeoZip | 1.0.7 | `NeoZip-Setup-v1.0.7.exe` | 3079644 | `7dda27426cf9c86ee612cab3bbd56ceb915f89271727ce0aa7f51671e4cbca87` |
| NeoPad | 1.2.8 | `NeoPad-Setup-v1.2.8.exe` | 2364826 | `e30ec4460d2a23bf05fc81609ec328bc77d67e5a1b69927f9a37701575706d12` |
| NeoSee | 2.2.9 | `NeoSee-Setup-v2.2.9.exe` | 2430491 | `5eb32910d25882bb122c687336c7ffdf46dca9c3c6186243195ce67b2be7d190` |
| NeoExplorer | 1.0.6 | `NeoExplorer-Setup-v1.0.6.exe` | 2345545 | `2b7a708630eeb6b61dab4e9ebb583348363b3bb0c91753c82e5355bb1b157189` |
| NeoDoc | 1.1.3 | `NeoDoc-Setup-v1.1.3.exe` | 2399867 | `e04bca6beea2037234beed94433a1394375973eece6302465dd1cc944a69784c` |
| NeoUpdater | 1.0.3 | `NeoUpdater-Setup-v1.0.3.exe` | 2317942 | `9de6bb4088a56ebb37a8f8f64e36bec009a11279e3a32370a4d4de3a8a7de016` |
| NeoGuard | 1.0.3 | `NeoGuard-Setup-v1.0.3.exe` | 2462367 | `168c972b729145c81daddfa0ec95810cd955a9a9c161c73a38f7418f7409f5be` |
| NeoShot | 1.0.1 | `NeoShot-Setup-v1.0.1.exe` | 2297108 | `a4b161be8c2d828d2280cd7e4425993711870716197afb4ccdcd9bca42b5db81` |

내려받기 주소 형식:
`https://github.com/sumatra3d/NeoSuite-Releases/releases/download/latest/<설치본 파일명>`

## 설치 방법

1. Release `latest` 에서 원하는 앱의 `*-Setup-v*.exe` 를 내려받습니다.
2. 설치본을 실행합니다. (관리자 권한 없음, 설치 위치 `%LOCALAPPDATA%\NeoSuite\<앱>`)
3. 이미 설치된 앱은 `NeoUpdater` 로 한 번에 확인·업데이트할 수 있습니다.

## 검증

- 내려받은 설치본의 SHA-256 이 위 표 / `manifest.json` 과 일치하는지 확인하세요.
  PowerShell: `Get-FileHash .\NeoSee-Setup-v2.2.9.exe -Algorithm SHA256`
- `NeoUpdater` 는 다운로드 후 SHA-256 을 자동 검증하며, 일치하지 않는 파일은 즉시 삭제하고 설치하지 않습니다.

## 새 버전 배포 절차 (관리자용)

1. 각 앱 저장소의 CI 아티팩트에서 `*-Setup-v<버전>.exe` 를 내려받습니다.
2. Release `latest` 의 에셋을 새 설치본으로 교체합니다 (`gh release upload latest <file> --clobber`).
3. `manifest.json` 의 해당 앱 `version` · `file` · `size` · `sha256` · `url` 을 갱신하고 `main` 에 커밋합니다.
4. `NeoUpdater` 실행 → [새로고침] 으로 새 버전이 `업데이트` 로 표시되는지 확인합니다.

---
Copyright (C) 2026 NeoSuite
