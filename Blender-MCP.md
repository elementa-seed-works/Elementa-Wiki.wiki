[🏠 Home](Home) › [📑 Wiki](Wiki) › [📃 자료 조사](자료-조사) › **📃 Blender MCP**

# 📃 Blender MCP

<!-- notion-sync:body -->
Claude 구독만으로 Blender를 조종해 3D 에셋을 만드는 연결이다. 별도 API 키가 필요 없다.

저장소: [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) (MIT)

## 무엇이 되고 무엇이 안 되나

| 구분   | 내용                                              | API 키           |
| ---- | ----------------------------------------------- | --------------- |
| 된다   | Blender 안에서 형태 모델링, 머티리얼 생성·적용, Python 실행, 씬 조작 | 불필요 (Claude 구독) |
| 된다   | Poly Haven CC0 에셋·텍스처·HDRI를 Blender로 바로 가져오기    | 불필요             |
| 안 된다 | Hyper3D Rodin·Sketchfab·Tencent 등 생성형 3D 연동     | 각 서비스 키 별도 필요   |

즉 "AI가 텍스트로 3D를 뽑아 주는 것"이 아니라 **Claude가 Blender를 손으로 조작해 만들어 주는 것**이다. 절차적으로 만들 수 있는 형태에는 충분하고, 유기적인 캐릭터 같은 것에는 맞지 않는다.

## 사전 조건

| 항목       | 요구              | 확인 방법                     |
| -------- | --------------- | ------------------------- |
| Blender  | 3.0 이상          | Blender 실행 후 Help → About |
| Python   | 3.10 이상         | python --version          |
| uv / uvx | 필수              | uv --version              |
| Claude   | Code 또는 Desktop | 구독 계정으로 로그인               |

## 1. uv 설치

이미 있으면 건너뛴다. 설치 명령은 공식 문서를 그대로 따른다.

- [uv 설치 안내](https://docs.astral.sh/uv/getting-started/installation/) — Windows는 PowerShell 한 줄, macOS·Linux는 curl 한 줄이다

Windows에서 설치한 뒤 `uv --version`이 안 먹으면 PATH에 `%USERPROFILE%\.local\bin`을 추가한다. PATH를 고쳤으면 터미널과 Claude를 재시작해야 반영된다.

## 2. MCP 서버 등록

### Claude Code

```bash
claude mcp add --scope user blender -- uvx blender-mcp
```

`--scope user`를 반드시 붙인다. 빼면 명령을 실행한 그 폴더에서만 잡혀서, 다른 프로젝트를 열면 서버가 사라진다.

확인은 `claude mcp list`. `blender: uvx blender-mcp - Connected` 가 나오면 등록된 것이다.

되돌리기는 `claude mcp remove --scope user blender`.

### Claude Desktop

`claude_desktop_config.json`에 아래를 넣는다. Windows는 `%APPDATA%\Claude\`, macOS는 `~/Library/Application Support/Claude/` 아래에 있다.

```json
{
    "mcpServers": {
        "blender": {
            "command": "uvx",
            "args": ["blender-mcp"]
        }
    }
}
```

저장 후 Claude Desktop을 완전히 종료했다 다시 켠다.

## 3. Blender 애드온 설치

MCP 서버만 등록해서는 안 되고 Blender 쪽에도 받아 주는 애드온을 깔아야 한다. GUI 작업이라 사람이 직접 해야 한다.

애드온 파일: [addon.py](https://raw.githubusercontent.com/ahujasid/blender-mcp/main/addon.py) — 페이지에서 우클릭 후 다른 이름으로 저장.

1. Blender 실행
2. Edit → Preferences → Add-ons
3. Install... 을 누르고 내려받은 [addon.py](http://addon.py/) 선택
4. 목록의 **Interface: Blender MCP** 왼쪽 체크박스를 켠다
5. Preferences 창을 닫는다

## 4. 연결

1. 3D 뷰포트에서 **N 키**를 눌러 오른쪽 사이드바를 연다
2. **BlenderMCP** 탭을 클릭
3. **Use assets from Poly Haven** 체크박스를 켠다 — CC0 텍스처·에셋을 무료로 가져올 수 있다
4. **Connect to MCP server** 버튼을 누른다

**버튼 이름 주의.** 공식 README에는 "Connect to Claude"라고 적혀 있지만 최신 애드온에서는 **Connect to MCP server**로 바뀌었다. 같은 버튼이다.

그 아래 Hyper3D·Sketchfab·Tencent 체크박스는 켜지 않는다. 전부 별도 API 키가 필요한 유료 서비스다.

## 5. 사용

- Blender를 **켜 둔 채로** 작업한다. 버튼을 누른 그 인스턴스가 살아 있어야 하며, Blender를 닫으면 연결이 끊긴다
- Blender를 껐다 켰다면 사이드바에서 **버튼을 다시 눌러야 한다**
- 결과물은 Blender에서 FBX 또는 glTF로 내보내 게임 엔진에 넣는다

## 6. 자주 막히는 곳

### Connected인데 Claude가 도구를 못 씀

가장 흔한 문제다. MCP 도구 목록은 **대화가 처음 열릴 때 한 번 확정된다.** 서버를 등록하기 전부터 열려 있던 대화에는, 앱을 재시작하고 그 대화를 이어서 열어도(resume) 반영되지 않는다.

**완전히 새 대화를 시작한다.** 이어받기가 아니라 새로 여는 것이다.

### Connected인데 Blender 명령이 실패함

`claude mcp list`의 Connected는 **MCP 서버 프로세스가 뜨는지**만 확인한 것이지, Blender가 붙어 있다는 뜻이 아니다. Blender가 꺼져 있어도 Connected로 표시된다.

Blender를 켜고 사이드바에서 Connect to MCP server를 눌렀는지 확인한다.

### 그 밖에

| 증상                     | 원인 · 조치                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| uvx를 찾을 수 없다는 오류       | uvx가 PATH에 없다. uvx 실행 파일의 전체 경로를 쓰거나, command를 cmd로 두고 args를 ["/c", "uvx", "blender-mcp"]로 바꾼다 |
| 목록에 아예 안 보임            | --scope user 없이 등록했다. 지우고 user 범위로 다시 등록한다                                                     |
| 사이드바에 BlenderMCP 탭이 없음 | 애드온 체크박스가 꺼져 있다. Preferences → Add-ons에서 확인한다                                                  |
| 포트 충돌                  | 사이드바의 Port(기본 9876)를 다른 값으로 바꾸고 다시 연결한다                                                        |

## 7. 무엇에 쓰면 좋은가

절차적·기하학적 형태에 강하다. 반대로 얼굴·생물 같은 자유 곡면은 기대하지 않는 편이 좋다.

| 잘 맞음                                         | 안 맞음                               |
| -------------------------------------------- | ---------------------------------- |
| 금속 세공(잎·덩굴·장식), 기구·장치류, 건축 부재, 반복 패턴, 구조적 소품 | 캐릭터·생물, 손으로 조각해야 하는 유기적 형태, 사실적 인체 |

한 벌 만들어 여러 곳에 재사용하는 전략이 효율적이다. 잎사귀 한 종류를 만들어 크기·회전만 바꿔 기둥 전체와 다른 소품 장식까지 돌려 쓰면 작업량이 크게 준다.
<!-- /notion-sync:body -->
