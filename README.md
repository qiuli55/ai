# NOVA — 次世代数字生命体

> 一个会记住你、会开口说话、有自己性格的 AI 数字人。Flask + Ollama/ARK 双引擎，家用电脑就能跑。

## 这是什么

NOVA 是一个 AI 数字人对话平台：接本地 Ollama 或云端方舟大模型做大脑，接 GPT-SoVITS 做声音，加上持久记忆、自动人设学习、头像系统和完整的用户体系。整套东西跑在一台 Windows 电脑上，通过 frp 内网穿透对外服务。

## 核心功能

| 模块 | 说明 |
|---|---|
| 💬 智能对话 | ARK 云端 / Ollama 本地双引擎，SSE 流式响应，深度思考模式（qwen3:4b / 8b 切换） |
| 🧠 持久记忆 | 对话记忆落盘（chat_memory.json），跨会话维持长期上下文 |
| 👤 自动人设学习 | 每个对话独立人格；新增对话轮次达阈值后后台自动更新角色画像（character_profile.json） |
| 🗣️ 语音识别 | Web Speech API + ARK 双通道 |
| 🔊 语音合成 | 对接本地 GPT-SoVITS（9880 节点），参考音频克隆音色 |
| 🖼️ 头像系统 | 用户自定义上传 + AI 生成头像（模型回传 `<<<FILE>>>` 格式由后端解析落盘） |
| 📚 个人知识库 | kb.py 自动同步项目文件到 Ollama，支持 --watch 监听文件变更增量更新 |
| 👨‍👩‍👧 用户系统 | 注册 / 登录 / 密码管理，bcrypt 加盐哈希 |
| 🔔 其他 | 公告面板、对话置顶、字体大小切换、聊天附件上传 |

## 技术栈

- **后端**：Python Flask + SSE 流式响应
- **前端**：原生 HTML / CSS / JavaScript（homepage / auth / speek 三端）
- **LLM**：Ollama（本地）/ ARK 火山方舟（云端），环境变量 `LLM_PROVIDER` 切换
- **TTS**：GPT-SoVITS v2 Pro（本地部署）
- **部署**：Dockerfile + docker-compose + frp 内网穿透（frpc/frps 配置齐全）

## 快速开始

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 启动主服务（对话 / 用户 / 认证）
python speek/backend.py
# 访问 http://localhost:7860

# 3.（可选）知识库监听模式
python kb.py --watch
```

默认使用 Ollama 本地模型；设置环境变量 `LLM_PROVIDER=ark` 切换到 ARK 云端。语音合成需本地另起 GPT-SoVITS 服务。

## 工程化

- pytest 后端测试（tests/test_backend.py）+ 认证 / 环境 / 音频生成专项测试脚本
- 进程监控脚本（monitor_ollama.ps1 / monitor_realtime.ps1）保障本地模型常驻
- 启动时显式清除失效代理环境变量，避免本机服务被代理劫持

## 许可证

私有项目，未授权转载。
