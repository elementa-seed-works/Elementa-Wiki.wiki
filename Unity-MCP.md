[🏠 Home](Home) › [📑 Wiki](Wiki) › [📃 자료 조사](자료-조사) › **📃 Unity MCP**

# 📃 Unity MCP

<!-- notion-sync:body -->
![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-13_235942.png](assets/a7f18db39786dae5.png)

`unity hub` > `windows` > `package Management` > `package manager`

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_000052.png](assets/f2aeea7d5c78f076.png)

`+` > `Install package from git URL`

![image.png](assets/e9bcab7b0b43a3d8.png)

[`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`](https://github.com/CoplayDev/unity-mcp.git?path=%2FMCPForUnity#main)

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_000232.png](assets/872e5b9a848bf135.png)

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_000248.png](assets/a872a3527a9cfdaf.png)

`Done`

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_000620.png](assets/d7bd2bb9d62d86a9.png)

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_001038.png](assets/b7306e805d888594.png)

IDE에서 UnityMCP를 다음과 같이 추가.

```javascript
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_001440.png](assets/04e711312d2246ea.png)

`window` > `MCP for Unity`  > `Toggle MCP Window`

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_001321.png](assets/c2cc84b4c2136c74.png)

`Start Server`

![image.png](assets/fc74c59f013e989f.png)

`Session Active` 가 나오면 정상 동작

![%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-07-14_001532.png](assets/5ab99a7ad265f47a.png)

IDE 에서 다시 확인해보면 MCP가 정상적으로 동작하는 것을 확인할 수 있다.
<!-- /notion-sync:body -->
