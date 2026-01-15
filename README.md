# 药物化学信息提取服务 pubchem

该服务通过PubChem API提取药物基础化学信息，包括分子式、分子量、CAS号等关键数据。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| get_chemical_info |  获取化学物质的详细信息  Args:     name: 化学物质名称  |
| search_chemical_by_cas |  通过CAS号搜索化学物质信息  Args:     cas_number: 化学物质的CAS号  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419070952451](https://mcp.xiaobenyang.com/inspector/1777419070952451)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419070952451](https://mcp.xiaobenyang.com/inspector/1777419070952451)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "药物化学信息提取服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419070952451/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "药物化学信息提取服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419070952451/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "药物化学信息提取服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419070952451",
          },
          "transport": "stdio"
        }
      }
}

```
