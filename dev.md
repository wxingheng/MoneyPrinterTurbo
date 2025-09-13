# MoneyPrinterTurbo 开发指南

## 项目简介

MoneyPrinterTurbo 是一个自动化视频生成工具，支持文本到视频的内容创作。

## 快速开始

### 前提条件

- Python 3.8+
- 已安装项目依赖：`pip install -r requirements.txt`
- 已配置 `config.toml` 文件

### 启动服务

#### 1. Web UI 服务

启动 Streamlit Web 界面：

```bash
sh webui.sh
```

服务启动后，在浏览器中访问：
- **Web UI**: http://127.0.0.1:8501/

#### 2. API 服务

启动 FastAPI 后端服务：

```bash
python main.py
```

API 服务启动后，可以通过以下方式访问：
- **API 文档**: http://127.0.0.1:8080/docs
- **交互式 API 文档**: http://127.0.0.1:8080/redoc
- **API 根路径**: http://127.0.0.1:8080/

## 开发说明

### 项目结构

```
├── app/                 # 应用核心代码
│   ├── controllers/     # 控制器层
│   ├── models/         # 数据模型
│   ├── services/       # 业务逻辑
│   └── utils/          # 工具函数
├── webui/              # Web 界面代码
├── config/             # 配置文件
├── storage/            # 存储目录
└── test/               # 测试代码
```

### 配置文件

- `config.example.toml`: 配置模板文件
- `config.toml`: 项目配置文件（需要根据实际环境修改）

## 故障排除

### 端口冲突

如果默认端口被占用，可以修改以下配置：

- Web UI 端口：在 `webui.sh` 中修改 `--server.port` 参数
- API 服务端口：在 `main.py` 或配置文件中修改端口设置

### 依赖问题

如果遇到依赖安装问题：

```bash
# 清理缓存重新安装
pip install --no-cache-dir -r requirements.txt
```

### 日志查看

查看应用日志以获取更多调试信息：

```bash
# API 服务日志
python main.py

# Web UI 日志会直接输出在终端
```

## 贡献指南

1. Fork 项目
2. 创建特性分支：`git checkout -b feature/new-feature`
3. 提交更改：`git commit -am 'Add new feature'`
4. 推送分支：`git push origin feature/new-feature`
5. 创建 Pull Request

## 许可证

本项目采用 MIT 许可证。