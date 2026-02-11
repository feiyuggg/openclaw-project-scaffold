# Project Scaffold Skill

快速生成标准化的项目初始结构。

## 安装

确保脚本在 PATH 中：
```bash
export PATH="$HOME/.openclaw/workspace/skills/project-scaffold:$PATH"
```

## 使用

### 创建 Python 项目
```bash
scaffold python my-project --git --install
```

### 创建 Node.js 项目
```bash
scaffold nodejs my-project --git --install --vscode
```

### 创建 React 项目
```bash
scaffold react my-app --git
```

### 创建 FastAPI 项目
```bash
scaffold fastapi my-api --git --install
```

## 支持的类型

- `python` - Python 项目（含 pytest、black）
- `nodejs` - Node.js 项目（含 ESLint、Prettier、Jest）
- `react` - React + Vite 项目
- `vue` - Vue 3 + Vite 项目
- `fastapi` - FastAPI 后端项目
- `cli` - CLI 工具项目

## 选项

- `--git` - 初始化 git 仓库
- `--install` - 自动安装依赖
- `--vscode` - 生成 VS Code 配置
