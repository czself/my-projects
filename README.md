# 课程设计项目合集

本仓库收录了数据结构课程设计及相关开发项目，涵盖 C++/Qt 桌面应用和 Python 图形化工具。

## 项目一览

| 项目 | 技术栈 | 简介 |
|------|------|------|
| [student_query_system](./student_query_system) | C++11、Qt Widgets、CSV | 学生信息查询系统，自行解析并执行常用 SQL 语句 |
| [DeepSeekConfigTool](./DeepSeekConfigTool) | C++17、Qt Widgets、Qt Network | 可配置模型和服务地址的桌面对话客户端 |
| [PortablePyIDE](./PortablePyIDE) | Python、PyQt6、QScintilla | 带运行、断点调试和错误解释的教学 IDE |

---

## student_query_system — 学生信息查询系统

基于 Qt 框架开发的学生信息查询系统，使用 CSV 文件存储数据，内置 SQL 解析引擎，支持 SELECT / INSERT / UPDATE / DELETE 操作。

**核心特性：**
- 完整的 SQL 解析器（WHERE 条件、字段映射、表名别名）
- 事务保护与失败回滚
- 主键唯一性检查、全表删除确认
- 逗号感知分割，智能 WHERE 关键字识别

**源码入口**。[sqlexecutor.cpp](student_query_system/sqlexecutor.cpp)处理 SQL 语句，[crud.cpp](student_query_system/crud.cpp)实现记录操作，[csv.cpp](student_query_system/csv.cpp)处理 CSV 读写。

**详细文档：** [student_query_system/README.md](./student_query_system/README.md)

---

## DeepSeekConfigTool — DeepSeek API 调用工具

基于 Qt 开发的 DeepSeek API 图形化调用工具，支持对话式交互，可配置 API 地址、模型和密钥。

**核心特性：**
- 对话式交互界面
- 可配置 API Base URL / Model / Key
- 实时日志输出
- 网络请求与界面分离的信号槽架构

**源码入口**。[mainwindow.cpp](DeepSeekConfigTool/mainwindow.cpp)负责桌面对话与配置界面，[deepseekapi.cpp](DeepSeekConfigTool/deepseekapi.cpp)负责请求与响应。

**详细文档：** [DeepSeekConfigTool/实现说明.md](./DeepSeekConfigTool/实现说明.md)

---

## PortablePyIDE — 小学 Python 图形化 IDE

面向小学 3-6 年级的 Python IDE，包含源码与便携包启动入口。当前仓库未包含便携 Python 运行时，克隆后请按子项目文档安装依赖运行。

**核心特性：**
- 语法高亮、代码提示、自动缩进
- 断点调试，变量实时查看
- AI 小老师（DeepSeek），用孩子能懂的话解释错误
- 多文件项目支持（设主文件后一键运行）
- 中文界面，按钮少而清晰

**源码入口**。[editor.py](PortablePyIDE/app/portable_py_ide/editor.py)实现编辑器，[runner.py](PortablePyIDE/app/portable_py_ide/runner.py)与[debug_runner.py](PortablePyIDE/app/portable_py_ide/debug_runner.py)提供运行和调试入口，[ai_client.py](PortablePyIDE/app/portable_py_ide/ai_client.py)处理 AI 请求。

**详细文档：** [PortablePyIDE/README.md](./PortablePyIDE/README.md)

---

## 按场景体验

| 项目 | 操作与预期结果 |
| --- | --- |
| 学生信息查询 | 在 SQL 输入区执行 `SELECT ID, NAME FROM student;`，结果表仅显示这两列。需要检查写入逻辑时，用测试 CSV 插入一条记录，再用相同主键重复插入，核对重复记录是否被拒绝。[SQL 示例](student_query_system/README.md#使用方法) |
| DeepSeek 实验配置工具 | 填写服务地址和自己的 API Key，选择含 `.docx` 的实验报告目录，提交提示词后在日志区域查看接口返回。[编译与配置](DeepSeekConfigTool/README.md#编译运行) |
| PortablePyIDE | 打开[多文件示例](PortablePyIDE/examples/learning/08_multi_file_project/)，将 `main.py` 设为主文件。从另一个标签发起运行，检查同目录模块的导入。也可打开[断点示例](PortablePyIDE/examples/debug_breakpoints.py)，停下后查看局部变量。 |

## 资料

课程设计相关的 CSV 数据文件、Qt 练习源码、笔记和课程设计计划 PDF。

## 开发入口

安装 Qt 开发环境、`qmake` 和 `make` 后，在各项目目录编译：

```bash
cd student_query_system
qmake student_query_system.pro
make
./student_query_system
```

DeepSeek 工具的编译步骤见 [DeepSeekConfigTool/README.md](DeepSeekConfigTool/README.md)。Python IDE 的安装与启动步骤见 [PortablePyIDE/README.md](PortablePyIDE/README.md)。

根目录 `deploy.sh` 用于在 Linux 上收集两个 Qt 程序及其依赖并打包到 `dist/QtApps.tar.gz`。运行前需先编译两个程序，并安装 `patchelf` 与脚本所需的 Qt 5 插件；脚本中的插件目录目前针对 Linux x86_64。

---

## 许可证

本项目采用 [LICENSE](./LICENSE) 中声明的许可证。
