---
name: project-scaffold
description: 快速生成项目脚手架，支持 Python、Node.js、React、Vue 等多种项目类型
---

# Project Scaffold Skill

快速生成标准化的项目初始结构，包含最佳实践配置。

## 支持的项目类型

- **python** - Python 项目（含虚拟环境、pytest、black 配置）
- **nodejs** - Node.js 项目（含 ESLint、Prettier、Jest）
- **react** - React + Vite 项目
- **vue** - Vue 3 + Vite 项目
- **nextjs** - Next.js 全栈项目
- **fastapi** - FastAPI 后端项目
- **cli** - CLI 工具项目

## 使用方法

### 创建新项目

```bash
# Python 项目
scaffold create python my-project

# Node.js 项目
scaffold create nodejs my-project

# React 项目
scaffold create react my-project

# Vue 项目
scaffold create vue my-project
```

### 选项

- `--git` - 自动初始化 git 仓库
- `--install` - 自动安装依赖
- `--vscode` - 生成 VS Code 配置文件

## 示例

```bash
# 创建 Python 数据分析项目，自动初始化 git 并安装依赖
scaffold create python data-analysis --git --install

# 创建 React 前端项目，包含 VS Code 配置
scaffold create react my-app --git --vscode
```

## 项目模板说明

### Python 项目结构
```
my-project/
├── src/
│   └── __init__.py
├── tests/
│   └── test_main.py
├── .gitignore
├── pyproject.toml
├── README.md
└── Makefile
```

### Node.js 项目结构
```
my-project/
├── src/
│   └── index.js
├── tests/
│   └── index.test.js
├── .gitignore
├── package.json
├── .eslintrc.js
├── .prettierrc
└── README.md
```
