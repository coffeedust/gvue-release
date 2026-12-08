# gVue — Gerber & EDA Viewer

gVue is a desktop viewer for Gerber and drill files and for electronic CAD files (PCB and schematic), in 2D and 3D, for macOS and Windows. It can also reverse Gerber files to an editable PCB ([Gerber to PCB](https://techabyss.co.kr/en/gerber-to-cad)).
This repository only holds the installers. Product page: https://techabyss.co.kr/en/gvue
(한국어: https://techabyss.co.kr/gvue)

## Download

The links below always point to the latest version.

| Platform | Installer |
|---|---|
| macOS 11 or later (Apple Silicon and Intel) | [gVue-macOS-universal.dmg](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-macOS-universal.dmg) |
| Windows 10 or later, 64-bit | [gVue-windows-x86_64-setup.exe](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-windows-x86_64-setup.exe) |

Zip versions: [macOS](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-macOS-universal.zip) · [Windows](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-windows-x86_64.zip)

An installed copy tells you when a new version is out (Help → Check for Updates...).

## What it opens

| Kind | Formats | Guide |
|---|---|---|
| Manufacturing data | Gerber RS-274X, Excellon NC drill, zip or folder | [Gerber viewer](https://techabyss.co.kr/en/gerber-viewer) |
| | ODB++ (job folder) | [ODB++ viewer](https://techabyss.co.kr/en/odb-viewer) |
| | IPC-2581 (.xml) | [IPC-2581 viewer](https://techabyss.co.kr/en/ipc-2581-viewer) |
| PCB | Cadence Allegro .brd | [Allegro viewer](https://techabyss.co.kr/en/allegro-brd-viewer) |
| | Altium .PcbDoc | [Altium viewer](https://techabyss.co.kr/en/altium-pcbdoc-viewer) |
| | KiCad .kicad_pcb | [KiCad viewer](https://techabyss.co.kr/en/kicad-pcb-viewer) |
| | PADS .pcb / .asc | [PADS viewer](https://techabyss.co.kr/en/pads-pcb-viewer) |
| | Eagle / Fusion .brd .fbrd | |
| Schematic | Altium .SchDoc / .PrjPcb, OrCAD Capture .DSN | [OrCAD viewer](https://techabyss.co.kr/en/orcad-dsn-viewer) |
| 3D | STEP .stp .step | [STEP viewer](https://techabyss.co.kr/en/step-pcb-viewer) |

Boards can be saved as KiCad, Altium, Eagle/Fusion, Allegro or PADS ASCII.
When only Gerbers are left, gVue can rebuild components and nets and save a CAD file: [Gerber to CAD](https://techabyss.co.kr/en/gerber-to-cad).
The result is an estimate; check it in your CAD tool before use.

## Trial and license

The trial is free with no time limit and opens every format within size limits
(boards up to 2 copper layers, 50 traces and 5 components). It includes 3 free CAD saves,
3 free opens of larger files and 3 free Gerber reverses. The full version is a perpetual license:
see [Pricing](https://techabyss.co.kr/en/gvue#pricing).

gVue is closed-source commercial software made by TechAbyss (Republic of Korea).
Bug reports and questions: open an issue in this repository or use the contact on the product page.

## 한국어

gVue는 거버·드릴, PCB·회로도 CAD 파일, STEP 파일을 2D/3D로 보는 뷰어입니다.
이 저장소에는 배포 파일만 있습니다. 최신 판은 [Releases](https://github.com/coffeedust/gvue-release/releases/latest)에서 받으세요.

| 플랫폼 | 설치 파일 |
|---|---|
| macOS (Apple Silicon·Intel) | [gVue macOS (.dmg)](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-macOS-universal.dmg) |
| Windows 10 이상 (x86_64) | [gVue Windows 설치 (.exe)](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-windows-x86_64-setup.exe) |

설치한 프로그램은 새 판이 나오면 자동으로 알려 줍니다(도움말 → 업데이트 확인).

위 링크는 버전과 관계없이 늘 최신 판을 내려받습니다. 압축(zip) 판: [macOS](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-macOS-universal.zip) · [Windows](https://github.com/coffeedust/gvue-release/releases/latest/download/gVue-windows-x86_64.zip)
