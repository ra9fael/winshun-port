# ra9fael.port — Win顺端口占用查询插件

`port 8080` 一步查出占用端口的进程，确认后可以结束；也可以用 `port java` 反查某个进程占用的全部端口。插件使用 Windows `iphlpapi` 和进程 API 获取结构化数据，不解析 `netstat` 文本、不联网、不落盘。

英文文档：[README.en.md](README.en.md)

## 演示

![端口占用查询与进程操作](https://github.com/user-attachments/assets/c862a1a5-371c-46f4-b989-33caaaf98629)

## 安装与要求

- Windows 10/11。
- Win顺 0.22.0 或更高版本。
- 插件是社区原生包（`port.exe`），插件库会显示 `unreviewed-native` 提示。
- 首次启用时需要确认 `processes`、`clipboard:write` 和 `elevated` 权限。
- 插件采用 lazy 启动，首次输入 `port` 或 `端口` 时才拉起进程。

## 使用

在 Win顺 搜索框输入 `port` 或 `端口`：

| 输入 | 作用 |
|---|---|
| `port` / `端口` | 列出全部监听端口：TCP `LISTEN` 和已绑定的 UDP，按端口升序排列 |
| `port 8080` | 查询本地端口为 8080 的 TCP/UDP、IPv4/IPv6 条目 |
| `port :8080` | 与 `port 8080` 相同，支持带冒号写法 |
| `port java` | 按进程名不区分大小写的子串匹配，列出该进程占用的端口 |

留空查询最多显示 `maxRows` 行。开启“显示已建立的连接”后，端口查询还会列出远端端口匹配的 `ESTABLISHED` 连接。

![端口查询结果](docs/assets/result-rows.svg)

### 行内快捷键

- `Enter`：结束当前进程。
- `Ctrl+Enter`：结束当前进程及其子进程。
- `Shift+Enter`：读取并复制命令行。

结束进程是危险操作。第一次按 `Enter` 或 `Ctrl+Enter` 只会把当前行变成红色确认行；再次按同一个快捷键才会执行。查询内容变化或进程已经退出时，确认状态自动解除。

### 动作菜单

右键打开动作菜单，可以执行：

- 复制 PID、exe 路径、`netstat` 风格整行或父进程链。
- 打开 exe 所在目录。
- 在资源管理器中定位 exe。
- 以管理员身份结束进程（UAC）。

系统级监听（例如 PID 4）默认不提供普通结束操作，只提供管理员路径。结束一个进程会影响该进程占用的所有端口；行内的“同一进程共 N 个端口”用于提示这一点。

![动作菜单](docs/assets/actions-menu.svg)

![二次确认](docs/assets/confirm-row.svg)

## 查询结果怎么读

- 标题显示协议、本地地址和端口，例如 `TCP 127.0.0.1:8080`；IPv6 使用 `[::]:8080`。
- 已建立的连接显示本地端点到远端端点。
- 副标题包含进程名、PID、状态、路径和该进程占用的端口数量；没有权限读取路径时会省略路径。
- 左侧颜色区分 TCP、UDP 和系统级条目。
- Windows 系统表中没有远端端点的 TCP 条目按监听处理；部分这类条目不会出现在 `netstat` 输出中。

## 设置

| 设置 | 默认值 | 说明 |
|---|---:|---|
| `showEstablished` | 开启 | 端口查询是否包含远端端口命中的 `ESTABLISHED` 连接 |
| `showSystem` | 开启 | 是否显示 PID 4 等没有可见进程信息的系统级监听 |
| `maxRows` | 30 | 留空查询的最大行数，范围 10–200 |

## 权限与数据

- `processes`：枚举进程和网络端点，并结束用户明确选择的进程。
- `clipboard:write`：复制命令行、PID、路径、整行和父进程链。
- `elevated`：执行“以管理员结束”操作时使用宿主提供的管理员权限。

插件不声明 `ui` 或 `network` 权限，不使用 shell 解析网络命令，也不写入数据目录。打开目录和定位文件由宿主的打开操作完成。

普通结束失败时会提示改用管理员操作；系统进程和其他用户的进程可能只能通过 UAC 路径结束。插件不会因为读不到进程路径而伪造路径，会省略该字段并保留其他结果。

## 构建

需要 CMake、Ninja 和 C++17 编译器：

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build -C Release
```

产物 `port.exe` 位于仓库根目录，与 `plugin.json` 并列。纯 Win32 + CRT 构建无 Qt 依赖。

## 文档与验证

- [用户指南](docs/guide.md)：安装、查询语法、动作和常见问题。
- [开发文档](docs/develop.md)：架构、协议、数据来源、已知问题和扩展指南。
- [功能规格](docs/spec.md)
- [测试规格](docs/tests.md)
- [发布与安装](docs/release.md)

当前版本：**v0.1.2**。协议往返、系统套接字列表交叉核对和单元测试已完成；发布前的手动验证以 [docs/tests.md](docs/tests.md) 为准。

## 许可证

MIT，见 [LICENSE](LICENSE)。
