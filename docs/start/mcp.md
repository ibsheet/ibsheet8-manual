# AI 코딩 도구 연동

<!-- synonyms: MCP, MCP 서버, AI 연동, AI 코딩, AI 도구, 코딩 어시스턴트, Claude, Claude Code, Cursor, 커서, Copilot, 코파일럿, Windsurf, Gemini, mcp 등록, mcp 설정, 매뉴얼 연동, ai assistant -->

> IBSheet8은 AI 코딩 도구가 공식 매뉴얼을 참고할 수 있도록 공식 **MCP 서버**와 **스킬**을 제공합니다.  
> Claude Code, Cursor, GitHub Copilot 같은 `MCP`를 지원하는 AI 코딩 도구에 한 번 등록해두면,  
> AI가 코드를 작성할 때 IBSheet8 **공식 매뉴얼을 직접 검색하고 조회**해서 실제 존재하는 API와 옵션만 사용합니다.  
> AI가 그럴듯한 가짜 API를 만들어내는 문제를 줄이고, 항상 최신 매뉴얼 기준으로 답합니다.

## 서버 정보

| 항목 | 값 |
|---|---|
| 서버 주소 | `https://mcp.ibsheet.com/mcp` |
| 전송 방식 | Streamable HTTP |
| 인증 | 없음 (별도 키나 로그인 불필요) |

등록 후에는 AI 도구를 **재시작(새 세션 시작)** 해야 연결됩니다.

## 등록 방법

### claude.ai / Claude Desktop

설정 → 플러그인에서 `IB Sheet8`을 검색해 추가하고 연결합니다.  
별도로 MCP를 등록하지 않아도 되며, 같은 계정으로 로그인한 Claude Code에서도 사용할 수 있습니다.

### Claude Code

터미널에서 한 줄:

```bash
claude mcp add --transport http ibsheet8 https://mcp.ibsheet.com/mcp
```

또는 프로젝트 루트에 `.mcp.json` 파일을 만들면 저장소를 공유하는 팀원 전체에 적용됩니다:

```json
{
  "mcpServers": {
    "ibsheet8": {
      "type": "http",
      "url": "https://mcp.ibsheet.com/mcp"
    }
  }
}
```

확인: 새 세션에서 `/mcp` 입력 → `ibsheet8 ✔ connected`

### 다른 도구

다른 AI 코딩 도구를 사용하는 경우, 위 **서버 정보**를 그 도구의 AI에게 알려주고 등록 방법을 물어보면 됩니다.  
Context7을 사용 중이면 별도 등록 없이 Context7에서 IBSheet8 문서를 조회할 수 있습니다.

## 사용 방법

등록만 하면 AI가 IBSheet8 관련 질문에서 알아서 매뉴얼을 검색합니다.

```
IBSheet8로 조회 그리드 만들어줘. 컬럼은 이름/부서/입사일이고 입사일엔 달력 버튼.
```

AI가 매뉴얼에서 실제 속성을 찾아 정확한 코드를 작성합니다.

## 문제 해결

| 증상 | 확인할 것 |
|---|---|
| 도구 목록에 안 보임 | 도구 재시작(새 세션) 했는지, 설정 파일 위치, JSON 문법 |
| 연결 실패 | 서버 주소 오타, 인터넷/회사 프록시, 방화벽 |

## 인터넷이 차단된 환경 (로컬 LLM)

사내에 로컬 LLM을 구축해 인터넷 없이 AI 코딩 도구를 사용하는 경우에는 MCP 서버에 접속할 수 없습니다.  
이때는 AI 코딩 도구용 스킬을 사용할 수 있습니다. IBSheet8 공식 매뉴얼과 개발 시 주의사항이 들어 있어, AI가 IBSheet8 코드를 작성할 때 참고합니다.  
아래 저장소에서 받아 사내로 반입한 뒤, 사용하는 AI 코딩 도구의 스킬 폴더에 넣어 사용합니다. 스킬에는 받은 시점의 매뉴얼이 들어 있으므로 새 버전이 나오면 다시 받아 반영합니다.

- [ibsheet8-skill (GitHub)](https://github.com/ibsheet/ibsheet8-skill)

<!-- 폐쇄망(인터넷 차단) 환경은 요청 시 사내 설치형 MCP 서버를 별도로 제공합니다. -->

## Read More
- [Quick Start](/docs/start/quick-start)
- [파일 구성](/docs/intro/files)
