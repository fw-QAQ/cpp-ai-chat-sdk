<div align="center">
  <h1>ChatSDK</h1>
  <p><strong>面向 C++ 应用的大模型接入与会话管理库</strong></p>
  <p>统一模型调用 · 多轮对话 · 流式回复 · SQLite 持久化</p>
  <p>
    <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&amp;logoColor=white" alt="C++ 17">
    <img src="https://img.shields.io/badge/CMake-3.16%2B-064F8C?logo=cmake&amp;logoColor=white" alt="CMake 3.16+">
    <img src="https://img.shields.io/badge/Storage-SQLite-003B57?logo=sqlite&amp;logoColor=white" alt="SQLite persistence">
    <img src="https://img.shields.io/badge/Local-Ollama-222222?logo=ollama&amp;logoColor=white" alt="Ollama local models">
  </p>
  <p>
    <a href="#user-content-项目需求与目标">项目需求</a> ·
    <a href="#user-content-功能概览">功能概览</a> ·
    <a href="#user-content-模型支持">模型支持</a> ·
    <a href="#user-content-工程目录">工程目录</a> ·
    <a href="#user-content-构建与安装">构建安装</a> ·
    <a href="#user-content-使用说明">使用说明</a> ·
    <a href="#user-content-测试与排查">测试排查</a> ·
    <a href="#user-content-快速上手">快速上手</a>
  </p>
</div>

## 项目需求与目标

当 C++ 应用需要加入智能问答、数据分析助手或连续对话能力时，一次模型请求只是起点。应用还需要选择模型、维护上下文、逐段展示回复，并在退出后保存聊天记录。接入多个服务时，还要分别处理鉴权、请求字段、响应格式和流式协议。

ChatSDK 将这些重复的接入工作封装为可嵌入应用的 C++ 库：业务侧选择模型配置，创建会话，再通过统一接口发送消息；SDK 负责调用对应 Provider、携带历史上下文，并将会话与消息写入 SQLite。

### 为什么需要这个项目

| 应用中的需求 | 需要处理的问题 | ChatSDK 提供的能力 |
| --- | --- | --- |
| 接入不同模型 | 各服务的地址、鉴权和消息格式不同 | 用 Provider 封装各服务，通过 `ChatSDK` 统一调用 |
| 支持连续追问 | 下一次请求需要带上同一会话的历史 | 按会话组织消息，发送时自动携带上下文 |
| 让用户逐步看到回复 | 流式响应需要拆分、解析和传递 | 通过回调交付增量文本，并通知成功完成 |
| 重启后继续聊天 | 内存中的历史需要长期保存和恢复 | 用 SQLite 保存会话和消息，按会话 ID 继续对话 |
| 集成到已有 C++ 工程 | 需要处理头文件、库文件和链接依赖 | 提供静态库和可安装的 CMake 包 |

例如，在 Excel 数据问答应用中，业务侧负责读取表格并组织提示词，ChatSDK 负责模型对话、上下文衔接和聊天记录保存。相同的接入方式也适用于命令行助手、桌面工具和 C++ 后端服务。

## 功能概览

| 功能 | 支持的行为 | 对应用的作用 |
| --- | --- | --- |
| **统一模型接入** | 初始化多个模型，获取可用模型列表，创建绑定指定模型的会话 | 业务代码通过同一组接口选择和调用模型 |
| **云端与本地接入** | 支持远端 API Provider，以及 Ollama 本地模型 | 根据部署环境选择远端服务或本地推理 |
| **多轮对话** | 在同一会话中保存用户与助手消息，后续请求带上历史 | 支持围绕上一轮内容继续提问 |
| **完整回复** | `sendMessage` 同步返回完整回答 | 适合命令行输出、后台处理和整段结果解析 |
| **流式回复** | `sendMessageStream` 通过回调返回文本片段 | 适合逐字展示、终端实时输出或由上层转发给页面 |
| **会话管理** | 创建、列出、读取和删除会话 | 支持历史会话列表与多条独立对话 |
| **持久化恢复** | SQLite 保存会话与消息，重新打开数据库后恢复历史 | 应用重启后可继续使用原会话 |
| **日志与 JSON 封装** | 内置基于 spdlog、JsonCpp 的封装 | 统一记录调用过程，复用序列化与反序列化逻辑 |
| **CMake 集成** | 安装头文件、静态库和包配置，导出 `chat_sdk::chat_sdk` | 通过 `find_package` 接入已有工程 |

一次对话的基本流程：

~~~text
初始化模型 → 创建或恢复会话 → 发送消息并携带历史 → 接收回复 → 保存完整对话
~~~

## 模型支持

以下是**当前仓库代码识别的模型名称与请求路径**。远端模型名由本项目的 Provider 映射，使用时需要确认目标服务支持相应名称、路径与凭据。

| 接入方式 | Provider | `model_name` | 请求路径 |
| --- | --- | --- | --- |
| DeepSeek API | `DeepSeekProvider` | `deepseek-flash` | `/chat/completions` |
| ChatGPT API | `ChatGPTProvider` | `gpt-6-sol` | `/v1/responses` |
| Qwen API | `QwenProvider` | `qwen3.8-flash` | `/compatible-mode/v1/chat/completions` |
| Ollama | `OllamaProvider` | 已安装的模型标签，例如 `qwen2.5:7b` | `/api/chat` |

- **远端模型**使用 `ApiConfig`，由应用传入服务密钥及相应配置。
- **本地模型**使用 `OllamaConfig`，填写服务根地址、模型标签与模型描述。
- 同时使用多个模型时，将配置放入同一次 `initModels` 调用。每个会话绑定创建时选择的模型；使用另一模型时，创建对应的新会话。

## 工程目录

~~~text
cpp-ai-chat-sdk/
├── CMakeLists.txt                   # 静态库、示例程序与安装规则
├── README.md
├── cmake/
│   └── chat_sdkConfig.cmake.in      # find_package 使用的包配置模板
├── docs/
│   └── images/
│       └── chat-sdk-class-diagram.svg
├── sdk/
│   ├── include/
│   │   ├── ChatSDK.h                # 应用入口：模型、会话和聊天接口
│   │   ├── LLMManager.h             # Provider 注册、模型初始化与调用
│   │   ├── ILLMProvider.h           # 各模型 Provider 的统一接口
│   │   ├── DeepSeekProvider.h
│   │   ├── ChatGPTProvider.h
│   │   ├── QwenProvider.h
│   │   ├── OllamaProvider.h
│   │   ├── SessionManager.h         # 会话缓存、历史消息与恢复
│   │   ├── DataManager.h            # SQLite 数据访问
│   │   ├── common.h                 # 配置、模型、会话与消息类型
│   │   ├── SSEParser.h              # SSE 流式数据解析
│   │   ├── Log.h                    # SDK 日志封装
│   │   └── JsonUtil.h               # JSON 序列化与反序列化
│   └── src/                         # 上述模块的实现
└── examples/                        # Provider、会话、存储与联调示例
~~~

## 构建与安装

### 环境与依赖

当前构建方式面向 Linux，要求 **C++17** 编译器及 **CMake 3.16 或更高版本**。

| 依赖 | 用途 |
| --- | --- |
| cpp-httplib（header-only） | HTTP / HTTPS 请求与流式内容接收 |
| OpenSSL | HTTPS 支持 |
| SQLite3 | 会话和消息持久化 |
| spdlog | 日志输出 |
| JsonCpp | 请求与响应的 JSON 处理 |
| Threads | 线程支持 |

Ubuntu 开发环境可先安装以下依赖：

~~~bash
sudo apt update
sudo apt install build-essential cmake libspdlog-dev libjsoncpp-dev libsqlite3-dev libssl-dev
~~~

另外需要准备 header-only 版 cpp-httplib 的 `httplib.h`。如果头文件不在默认搜索路径，在配置命令中传入 `-DCHAT_SDK_HTTPLIB_INCLUDE_DIR=/path/to/cpp-httplib`，该目录应直接包含 `httplib.h`。

### 编译并安装 SDK

~~~bash
git clone https://github.com/fw-QAQ/cpp-ai-chat-sdk.git
cd cpp-ai-chat-sdk
export SDK_PREFIX="$PWD/install"

# 先构建 SDK 静态库；示例与测试程序可在需要时单独开启
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCHAT_SDK_BUILD_TESTS=OFF
cmake --build build --parallel 2
cmake --install build --prefix "$SDK_PREFIX"
~~~

安装内容包括：

- 静态库 `libai_chat_sdk.a`。
- `include/ai_chat_sdk/` 下的公开头文件。
- `chat_sdkConfig.cmake`、版本文件与导出的 CMake 目标。

应用通过 `find_package(chat_sdk CONFIG REQUIRED)` 查找安装结果，链接 `chat_sdk::chat_sdk`。该目标会携带 SDK 的头文件路径及链接依赖；`SDK_PREFIX` 需要在编译客户端的终端中保持有效。完整客户端示例见文末[快速上手](#user-content-快速上手)。

## 使用说明

### 类关系

![ChatSDK 类关系图](docs/images/chat-sdk-class-diagram.svg)

| 模块 | 职责 |
| --- | --- |
| `ChatSDK` | 对应用提供统一入口，协调模型配置、会话与消息发送 |
| `LLMManager` | 注册 Provider、维护模型信息，并将请求交给对应实现 |
| `ILLMProvider` 及各 Provider | 适配各服务的请求格式、响应格式与流式协议 |
| `SessionManager` | 管理会话与历史消息，按需加载完整历史 |
| `DataManager` | 将会话与消息读写到 SQLite |
| `Log` / `JsonUtil` | 提供独立于业务工程的日志与 JSON 封装 |

应用可以从 `ChatSDK` 开始使用；扩展新模型时，再深入 Provider 层。会话对象与配置类型定义在 [common.h](sdk/include/common.h)，公开聊天接口定义在 [ChatSDK.h](sdk/include/ChatSDK.h)。

### 公开 API

应用包含 `<ai_chat_sdk/ChatSDK.h>`，按“初始化 → 会话 → 发送消息”的顺序调用。

| API | 行为 |
| --- | --- |
| `ChatSDK(dbName)` | 打开或创建 SQLite 数据库，默认使用工作目录下的 `chatDB.db`。传入 `":memory:"` 可创建仅在当前实例存活期间有效的数据库 |
| `initModels(configs)` | 至少一个模型初始化成功时返回 `true`；初始化成功后再次调用返回 `false` |
| `getAvailableModels()` | 列出完成 Provider 初始化的模型，返回模型信息列表 |
| `createSession(modelName)` | 创建绑定选定模型的会话；成功返回会话 ID，失败返回空字符串 |
| `getSessionList()` | 获取当前数据库中的会话 ID 列表 |
| `getSession(sessionId)` | 返回 `Session` 指针，通过 `messages` 读取历史；找不到会话时返回空指针 |
| `deleteSession(sessionId)` | 删除会话及其关联消息，返回是否成功 |
| `sendMessage(sessionId, message)` | 同步返回完整回复；失败时返回空字符串 |
| `sendMessageStream(sessionId, message, callback)` | 返回类型为 `void`；通过 `callback(chunk, false)` 交付增量文本，完整助手回复保存成功后调用 `callback("", true)` |

### 模型配置

`Config` 提供公共配置；远端 API 使用 `ApiConfig`，Ollama 使用 `OllamaConfig`。

| 配置项 | 含义 | 默认值或填写方式 |
| --- | --- | --- |
| `model_name` | 选用的模型名称 | 按[模型支持](#user-content-模型支持)填写，且同一次初始化中不能重复 |
| `temperature` | 采样温度 | `0.7`，DeepSeek / Qwen / Ollama 将其映射为请求参数 |
| `max_tokens` | 期望的最大生成长度 | `2048`；各 Provider 的字段映射见下文 |
| `ApiConfig::api_key` | 远端服务密钥 | 由应用读取环境变量等外部配置后传入 |
| `ApiConfig::endpoint` | 远端服务根地址 | DeepSeek 与 ChatGPT 使用该字段；Qwen 的地址设置方式见下文 |
| `OllamaConfig::endpoint` | Ollama 服务根地址 | 例如 `http://127.0.0.1:11434` |
| `OllamaConfig::model_desc` | 本地模型描述 | 当前 Ollama 初始化要求填写非空描述 |

当前实现有两处参数映射需要在接入时留意：

- **Qwen 地址**：`QwenProvider` 读取 `base_url`，当前 `ChatSDK` 为 Qwen 传递的是 `endpoint`，因此通过 `ChatSDK` 使用 Qwen 时会采用 Provider 默认地址。自定义地址可参考 [QwenProvider 示例](examples/qwen_provider_test.cc)，在 Provider 层设置 `base_url`。
- **ChatGPT 生成长度**：`ChatSDK` 传递 `max_tokens`，`ChatGPTProvider` 读取 `max_output_tokens`。当前经 `ChatSDK` 调用时，该 Provider 的完整回复和流式回复分别采用默认上限 `2048`、`1024`；在 Provider 层可使用 `max_output_tokens` 设置。

下面以 DeepSeek 为例，读取环境变量并初始化模型。可用它替换文末客户端示例中的 Ollama 配置与初始化部分。

~~~cpp
auto config = std::make_shared<ai_chat_sdk::ApiConfig>();
config->model_name = "deepseek-flash";

const char* key = std::getenv("DEEPSEEK_API_KEY");
const char* endpoint = std::getenv("DEEPSEEK_ENDPOINT");
if (!key || !*key || !endpoint || !*endpoint) {
    std::cerr << "请设置 DEEPSEEK_API_KEY 和 DEEPSEEK_ENDPOINT\n";
    return 1;
}
config->api_key = key;
config->endpoint = endpoint;
if (!sdk.initModels({config})) {
    return 1;
}
~~~

`ApiConfig` 接收应用传入的值，环境变量由应用自行读取。仓库中的[多模型联调示例](examples/chat_sdk_multi_model_test.cc)使用 `DEEPSEEK_API_KEY`、`OPENAI_API_KEY` 和 `QWEN_API_KEY`；运行前按目标服务配置端点与密钥。

### 多轮上下文与历史恢复

`Session` 记录会话 ID、绑定模型、历史消息及创建和更新时间；`Message` 记录消息 ID、角色、正文和时间戳。

1. 创建会话后，保留返回的会话 ID。
2. 每次向该会话发送消息时，SDK 先保存用户消息，再读取历史并调用模型。
3. 完整助手回复成功取得后写入同一会话，供后续追问使用。
4. 应用重启时打开**同一个数据库文件**，重新初始化会话绑定的模型，再用原会话 ID 继续聊天。

读取历史与删除会话时，可直接复用已有的 `sdk` 和 `sessionId`：

~~~cpp
if (const auto session = sdk.getSession(sessionId)) {
    for (const auto& message : session->messages) {
        std::cout << message.role << ": " << message.content << '\n';
    }
}

// 需要删除时调用；会话及其消息会一并删除
const bool removed = sdk.deleteSession(sessionId);
~~~

数据库的相对路径以**进程工作目录**为准。需要长期复用历史时，建议向 `ChatSDK` 传入固定的数据库绝对路径。

### 流式回复的处理

`sendMessageStream` 在调用过程中通过回调交付增量内容。需要后台执行或界面线程调度时，由应用安排工作线程与结果转发。

- `done == false`：将 `chunk` 追加到当前展示内容。
- `done == true`：本轮完整回复已保存，可更新界面为完成状态。
- 调用结束后仍未收到 `done == true`：按本轮未完成处理，已经展示的片段不能视为完整回答。

请求失败时，先保存的用户消息可能仍在历史中。重试前可读取会话，决定如何组织下一次消息。

### 日志配置

日志默认输出到终端。需要调整级别、输出位置或使用异步日志时，包含 `<ai_chat_sdk/Log.h>`：

~~~cpp
ai_chat_sdk::log::Settings settings;
settings.level = spdlog::level::info;
settings.path = "stdout";  // 改为文件路径时输出到文件
settings.async = false;
ai_chat_sdk::log::initialize(settings);
~~~

### 扩展新的 Provider

模型适配接口见 [ILLMProvider.h](sdk/include/ILLMProvider.h)。扩展时沿现有 Provider 的结构完成以下步骤：

1. 实现初始化、可用状态、模型名称和描述，以及普通与流式消息接口。
2. 在 `ChatSDK::registerAllProvider` 中增加模型名与 Provider 的注册映射。
3. 按服务要求处理配置与请求字段，并在 `CMakeLists.txt` 的 `SDK_SOURCES` 中加入实现文件。
4. 参考 `examples/` 补充调用示例，检查消息历史、流式完成标记和失败返回行为。

## 测试与排查

### 按需构建示例与测试程序

构建选项 `CHAT_SDK_BUILD_TESTS` 默认开启；前面的安装步骤为只构建库而显式关闭。需要示例和测试程序时，重新配置并编译：

~~~bash
cmake -S . -B build -DCHAT_SDK_BUILD_TESTS=ON
cmake --build build --parallel 2
~~~

| 范围 | 入口与用途 |
| --- | --- |
| 会话、存储与历史恢复 | 手动执行 `(cd build && ctest --output-on-failure)`；注册了 `data_manager_test`、`session_manager_test`、`session_persistence_test`，无需调用真实模型 |
| Ollama SDK 联调 | 设置 `OLLAMA_ENDPOINT` 后执行 `./build/chat_sdk_test`；覆盖完整回复、流式回复、历史恢复与会话删除 |
| 云端多模型联调 | 按[多模型示例](examples/chat_sdk_multi_model_test.cc)配置端点和密钥，执行 `./build/chat_sdk_multi_model_test` |
| 单个 Provider | 参考 `examples/` 中的 `chatgpt_provider_test.cc`、`qwen_provider_test.cc`、`ollama_provider_test.cc` |

普通构建只编译程序；需要验证行为时，再手动运行相应命令。真实模型联调会访问配置的模型服务。

### 常见问题

| 现象 | 检查方式 |
| --- | --- |
| CMake 找不到 `chat_sdk` | 确认 SDK 已安装，且客户端的 `CMAKE_PREFIX_PATH` 指向安装前缀 |
| 找不到 `httplib.h` | 准备 header-only 版本，并将头文件目录传给 `CHAT_SDK_HTTPLIB_INCLUDE_DIR` |
| `getAvailableModels()` 有结果，但请求失败 | 该列表反映本地 Provider 初始化状态；继续检查服务可达性、密钥、模型权限及请求路径 |
| 会话创建失败 | 检查初始化是否成功，且会话使用的 `model_name` 与已初始化配置一致 |
| Ollama 在宿主机可用，容器里连接失败 | 从运行 SDK 的环境访问 `$OLLAMA_ENDPOINT/api/tags`，确认使用的是容器或虚拟机能够到达的地址 |
| 回复为空或流式调用没有完成标记 | 查看 SDK 日志，检查服务响应；重试前读取当前会话历史 |
| 重启后找不到对话 | 检查数据库实际路径与工作目录，并使用之前保存的会话 ID |

## 快速上手

### 1. 准备 Ollama 模型

在运行 Ollama 的机器上安装示例模型。SDK 与 Ollama 在同一网络环境时可用回环地址。从虚拟机或容器访问宿主机时，把 `OLLAMA_ENDPOINT` 改成开发环境能访问的服务地址。

~~~bash
# 在运行 Ollama 的机器上执行
ollama pull qwen2.5:7b

# 在运行 C++ 程序的环境中执行
export OLLAMA_ENDPOINT=http://127.0.0.1:11434
curl -fsS "$OLLAMA_ENDPOINT/api/tags"
~~~

确认模型列表中有 `qwen2.5:7b`。`endpoint` 填服务根地址，SDK 会请求 `/api/chat`。

### 2. 编写客户端

在单独的目录中创建 `main.cc`。示例先初始化日志和模型，再在同一会话里发起一次普通请求和一次流式请求。传入上次打印的会话 ID 可以接着聊。

~~~cpp
#include <ai_chat_sdk/ChatSDK.h>
#include <ai_chat_sdk/Log.h>

#include <cstdlib>
#include <exception>
#include <iostream>
#include <memory>
#include <string>

int main(int argc, char** argv) {
    try {
        ai_chat_sdk::log::initialize();

        ai_chat_sdk::ChatSDK sdk("chat-demo.db");
        auto config = std::make_shared<ai_chat_sdk::OllamaConfig>();
        const char* endpoint = std::getenv("OLLAMA_ENDPOINT");
        config->endpoint = (endpoint && *endpoint) ? endpoint : "http://127.0.0.1:11434";
        config->model_name = "qwen2.5:7b";
        config->model_desc = "本地 Qwen 2.5 7B";
        config->temperature = 0.3;
        config->max_tokens = 128;

        if (!sdk.initModels({config})) {
            std::cerr << "模型初始化失败\n";
            return 1;
        }

        const std::string sessionId = argc > 1
            ? argv[1]
            : sdk.createSession(config->model_name);
        if (sessionId.empty() || !sdk.getSession(sessionId)) {
            std::cerr << "会话创建失败或会话 ID 无效\n";
            return 1;
        }
        std::cout << "会话 ID: " << sessionId << '\n';

        const auto reply = sdk.sendMessage(sessionId, "用一句话解释 C++ 的 RAII。");
        if (reply.empty()) {
            std::cerr << "普通请求失败\n";
            return 1;
        }
        std::cout << "普通回复: " << reply << "\n流式回复: ";

        bool completed = false;
        sdk.sendMessageStream(sessionId, "给出一个简短的 C++ 例子。",
            [&](const std::string& chunk, bool done) {
                std::cout << chunk << std::flush;
                if (done) completed = true;
            });
        std::cout << '\n';
        if (!completed) {
            std::cerr << "流式回复未完成\n";
            return 1;
        }

        if (const auto session = sdk.getSession(sessionId)) {
            std::cout << "已保存消息: " << session->messages.size() << '\n';
        }
    } catch (const std::exception& error) {
        std::cerr << error.what() << '\n';
        return 1;
    }
    return 0;
}
~~~

### 3. 编译并运行客户端

在同一目录创建 `CMakeLists.txt`。CMake 从安装前缀查找 SDK，链接目标会带上头文件目录和依赖。

~~~cmake
cmake_minimum_required(VERSION 3.16)
project(chat_demo LANGUAGES CXX)

find_package(chat_sdk CONFIG REQUIRED)
add_executable(chat_demo main.cc)
target_link_libraries(chat_demo PRIVATE chat_sdk::chat_sdk)
~~~

~~~bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="$SDK_PREFIX"
cmake --build build
./build/chat_demo

# 将会话 ID 替换为上一次运行时打印的值
./build/chat_demo 'session_这里替换为实际ID'
~~~

第一次成功运行会写入两轮对话。保持工作目录和数据库路径一致，第二次运行可通过相同 ID 读取历史并继续追问。故障时可先按 [排查表](#user-content-测试与排查) 检查服务地址与数据库路径。
