本页面将会告诉你如何获取服务器状态。  
This page will tell you how to get server status.

有关获取服务器状态的方法均在`Status`类中。  
The methods for get server status are in the `Status` class.
***
### 服务器列表 Server List
服务器列表均在`StatusServer`枚举中。  
Server list are in the `StatusServer` enumeration.
一共有8个值可用，分别是 A total of 8 values are available, respectively:   
`MINECRAFT_NET, SESSION_MINECRAFT_NET, ACCOUNT_MOJANG_COM, AUTHSERVER_MOJANG_COM, SESSIONSERVER_MOJANG_COM, API_MOJANG_COM, TEXTURES_MINECRAFT_NET, MOJANG_COM`

### 服务器状态 Server Status
服务器状态均在`StatusType`枚举中。  
Server status are in the `StatusType` enumeration.  
一共有3个值可用，分别是 A total of 3 values are available, respectively:  
`GREEN, YELLOW, RED`
***
## 方法 Methods
```java
public StatusType getStatus(StatusServer server) throws NullPointerException
```