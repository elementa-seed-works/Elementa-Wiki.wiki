# Unity MCP

> 생성일: 2026년 7월 15일 오전 10:16

> 상위 항목: [자료 조사](자료-조사)

![스크린샷 2026-07-13 235942.png](images/Unity-MCP-seukeurinsyat_2026-07-13_235942.png)

`unity hub` > `windows` > `package Management` > `package manager` 

![스크린샷 2026-07-14 000052.png](images/Unity-MCP-seukeurinsyat_2026-07-14_000052.png)

`+` > `Install package from git URL` 

![image.png](images/Unity-MCP-image.png)

[`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`](https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main) 

![스크린샷 2026-07-14 000232.png](images/Unity-MCP-seukeurinsyat_2026-07-14_000232.png)

![스크린샷 2026-07-14 000248.png](images/Unity-MCP-seukeurinsyat_2026-07-14_000248.png)

`Done`

![스크린샷 2026-07-14 000620.png](images/Unity-MCP-seukeurinsyat_2026-07-14_000620.png)

![스크린샷 2026-07-14 001038.png](images/Unity-MCP-seukeurinsyat_2026-07-14_001038.png)

IDE에서 UnityMCP를 다음과 같이 추가.

```jsx
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

![스크린샷 2026-07-14 001440.png](images/Unity-MCP-seukeurinsyat_2026-07-14_001440.png)

`window` > `MCP for Unity`  > `Toggle MCP Window` 

![스크린샷 2026-07-14 001321.png](images/Unity-MCP-seukeurinsyat_2026-07-14_001321.png)

`Start Server` 

![image.png](images/Unity-MCP-image-1.png)

`Session Active` 가 나오면 정상 동작

![스크린샷 2026-07-14 001532.png](images/Unity-MCP-seukeurinsyat_2026-07-14_001532.png)

IDE 에서 다시 확인해보면 MCP가 정상적으로 동작하는 것을 확인할 수 있다.
