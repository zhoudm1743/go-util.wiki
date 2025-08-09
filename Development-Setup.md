本指南将帮助您搭建 Go-Util 项目的完整开发环境，包括工具安装、IDE 配置、调试设置等。

## 🔧 系统要求

### 最低要求
- **操作系统**: Windows 10+, macOS 10.15+, Linux (Ubuntu 18.04+)
- **Go 版本**: 1.19 或更高版本
- **内存**: 4GB RAM
- **磁盘空间**: 2GB 可用空间

### 推荐配置
- **操作系统**: Windows 11, macOS 13+, Linux (Ubuntu 22.04+)
- **Go 版本**: 1.21+ (最新稳定版)
- **内存**: 8GB+ RAM
- **磁盘空间**: 10GB+ 可用空间
- **处理器**: 多核处理器（并行测试和构建）

## 🚀 基础环境安装

### 1. Go 安装和配置

#### Windows 安装
```powershell
# 使用 Chocolatey 安装（推荐）
choco install golang

# 或者使用 Scoop
scoop install go

# 或者手动安装
# 1. 访问 https://golang.org/dl/
# 2. 下载 Windows installer
# 3. 运行安装程序
```

#### macOS 安装
```bash
# 使用 Homebrew 安装（推荐）
brew install go

# 或者使用 MacPorts
sudo port install go

# 或者手动安装
# 1. 访问 https://golang.org/dl/
# 2. 下载 macOS pkg installer
# 3. 运行安装程序
```

#### Linux 安装
```bash
# Ubuntu/Debian
wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz

# CentOS/RHEL/Fedora
sudo yum install golang

# 或者使用包管理器
# Ubuntu/Debian
sudo apt update
sudo apt install golang-go

# Arch Linux
sudo pacman -S go
```

#### 环境变量配置
```bash
# Linux/macOS - 添加到 ~/.bashrc 或 ~/.zshrc
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export GOBIN=$GOPATH/bin
export PATH=$PATH:$GOROOT/bin:$GOBIN

# Windows - 环境变量设置
# GOROOT=C:\Go
# GOPATH=%USERPROFILE%\go
# PATH=%PATH%;%GOROOT%\bin;%GOPATH%\bin
```

#### 验证安装
```bash
# 检查 Go 版本
go version
# 输出: go version go1.21.6 linux/amd64

# 检查环境配置
go env GOROOT
go env GOPATH
go env GOPROXY
```

### 2. Git 安装和配置

```bash
# Windows (Chocolatey)
choco install git

# macOS (Homebrew)
brew install git

# Ubuntu/Debian
sudo apt install git

# CentOS/RHEL
sudo yum install git

# 配置 Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main

# 生成 SSH 密钥
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

## 🛠️ 项目搭建

### 1. 克隆项目
```bash
# Fork 项目到您的账户后
git clone https://github.com/your-username/go-util.git
cd go-util

# 添加上游仓库
git remote add upstream https://github.com/zhoudm1743/go-util.git
git remote -v
```

### 2. 依赖管理
```bash
# 下载依赖
go mod download

# 整理依赖
go mod tidy

# 验证依赖
go mod verify

# 查看依赖
go list -m all
```

### 3. 项目结构验证
```bash
# 项目目录结构
tree -L 2
# 或者
find . -type d -name ".*" -prune -o -type d -print | head -20

# 验证关键文件
ls -la go.mod go.sum README.md LICENSE
```

## 🔨 开发工具配置

### 1. IDE 配置

#### Visual Studio Code
```bash
# 安装 VS Code
# Windows: winget install Microsoft.VisualStudioCode
# macOS: brew install --cask visual-studio-code
# Linux: snap install code --classic

# 必装扩展
code --install-extension golang.go
code --install-extension ms-vscode.vscode-json
code --install-extension redhat.vscode-yaml
code --install-extension ms-vscode.test-adapter-converter

# 推荐扩展
code --install-extension ms-vscode.vscode-todo-highlight
code --install-extension streetsidesoftware.code-spell-checker
code --install-extension ms-vscode.hexeditor
code --install-extension ms-vscode.vscode-typescript-next
```

**VS Code 工作区配置**：
```json
// .vscode/settings.json
{
    "go.toolsManagement.autoUpdate": true,
    "go.useLanguageServer": true,
    "go.formatTool": "goimports",
    "go.lintTool": "golangci-lint",
    "go.vetOnSave": "package",
    "go.buildOnSave": "package",
    "go.testOnSave": true,
    "go.coverOnSave": true,
    "go.testFlags": ["-v", "-count=1"],
    "go.buildFlags": ["-v"],
    "go.generateTestsFlags": ["-all"],
    "files.eol": "\n",
    "editor.insertSpaces": true,
    "editor.tabSize": 4,
    "editor.detectIndentation": false,
    "editor.rulers": [80, 120],
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    }
}
```

**任务配置**：
```json
// .vscode/tasks.json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "go: build",
            "type": "shell",
            "command": "go",
            "args": ["build", "-v", "./..."],
            "group": "build",
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            }
        },
        {
            "label": "go: test",
            "type": "shell",
            "command": "go",
            "args": ["test", "-v", "./..."],
            "group": "test",
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            }
        },
        {
            "label": "go: test with coverage",
            "type": "shell",
            "command": "go",
            "args": ["test", "-v", "-cover", "-coverprofile=coverage.out", "./..."],
            "group": "test"
        },
        {
            "label": "go: benchmark",
            "type": "shell",
            "command": "go",
            "args": ["test", "-bench=.", "-benchmem", "./..."],
            "group": "test"
        }
    ]
}
```

#### GoLand/IntelliJ IDEA
```bash
# 下载安装 GoLand
# https://www.jetbrains.com/go/

# 或者 IntelliJ IDEA + Go Plugin
# https://www.jetbrains.com/idea/
```

**GoLand 配置**：
- **Code Style**: 设置 Tab size 为 4，使用 Tab 字符
- **Go Modules**: 启用 Go Modules 支持
- **Imports**: 启用自动导入优化
- **Live Templates**: 配置常用代码模板
- **File Watchers**: 配置保存时自动格式化

#### Vim/Neovim
```bash
# 安装 vim-go 插件
git clone https://github.com/fatih/vim-go.git ~/.vim/pack/plugins/start/vim-go

# 或者使用 Vundle
Plugin 'fatih/vim-go'

# Neovim 用户推荐使用 nvim-lspconfig
```

**Vim 配置**：
```vim
" .vimrc
let g:go_fmt_command = "goimports"
let g:go_autodetect_gopath = 1
let g:go_list_type = "quickfix"
let g:go_highlight_types = 1
let g:go_highlight_fields = 1
let g:go_highlight_functions = 1
let g:go_highlight_function_calls = 1
let g:go_highlight_extra_types = 1
let g:go_highlight_generate_tags = 1
```

### 2. 开发工具安装

```bash
# Go 官方工具
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/tools/cmd/godoc@latest
go install golang.org/x/tools/cmd/guru@latest
go install golang.org/x/tools/cmd/gorename@latest

# 代码质量工具
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
go install github.com/securecodewarrior/gosec/v2/cmd/gosec@latest

# 测试工具
go install github.com/onsi/ginkgo/v2/ginkgo@latest
go install github.com/vektra/mockery/v2@latest
go install github.com/golang/mock/mockgen@latest

# 调试工具
go install github.com/go-delve/delve/cmd/dlv@latest

# 性能分析工具
go install github.com/google/pprof@latest

# 文档生成工具
go install github.com/swaggo/swag/cmd/swag@latest

# 验证工具安装
which goimports golangci-lint dlv
```

### 3. 代码质量配置

#### golangci-lint 配置
```yaml
# .golangci.yml
run:
  timeout: 5m
  modules-download-mode: readonly

linters-settings:
  gocyclo:
    min-complexity: 15
  govet:
    check-shadowing: true
  goimports:
    local-prefixes: github.com/zhoudm1743/go-util
  misspell:
    locale: US
  unused:
    go: "1.19"

linters:
  enable:
    - bodyclose
    - deadcode
    - depguard
    - dogsled
    - dupl
    - errcheck
    - exhaustive
    - exportloopref
    - funlen
    - gochecknoinits
    - goconst
    - gocritic
    - gocyclo
    - gofmt
    - goimports
    - gomnd
    - goprintffuncname
    - gosec
    - gosimple
    - govet
    - ineffassign
    - interfacer
    - lll
    - misspell
    - nakedret
    - noctx
    - nolintlint
    - rowserrcheck
    - scopelint
    - staticcheck
    - structcheck
    - stylecheck
    - typecheck
    - unconvert
    - unparam
    - unused
    - varcheck
    - whitespace

issues:
  exclude-rules:
    - path: _test\.go
      linters:
        - gomnd
        - funlen
        - goconst
```

#### Pre-commit hooks
```bash
# 安装 pre-commit
pip install pre-commit

# 或者使用 brew (macOS)
brew install pre-commit
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-merge-conflict

  - repo: local
    hooks:
      - id: go-fmt
        name: go-fmt
        entry: gofmt
        language: system
        args: [-w]
        files: \.go$

      - id: go-imports
        name: go-imports
        entry: goimports
        language: system
        args: [-w]
        files: \.go$

      - id: go-vet
        name: go-vet
        entry: go
        language: system
        args: [vet, ./...]
        files: \.go$
        pass_filenames: false

      - id: golangci-lint
        name: golangci-lint
        entry: golangci-lint
        language: system
        args: [run, --fix]
        files: \.go$
        pass_filenames: false
```

```bash
# 安装 hooks
pre-commit install
```

## 🧪 测试环境配置

### 1. 单元测试设置

```bash
# 创建测试配置
cat > test.env << EOF
GO_TEST_TIMEOUT=30m
GO_TEST_VERBOSE=true
GO_TEST_COVER=true
GO_TEST_RACE=true
EOF

# 测试脚本
cat > scripts/test.sh << 'EOF'
#!/bin/bash
set -e

echo "Running unit tests..."
go test -v -race -cover -coverprofile=coverage.out ./...

echo "Generating coverage report..."
go tool cover -html=coverage.out -o coverage.html

echo "Running benchmarks..."
go test -bench=. -benchmem ./...

echo "Testing completed!"
EOF

chmod +x scripts/test.sh
```

### 2. 集成测试环境

```bash
# Docker 测试环境
cat > docker-compose.test.yml << 'EOF'
version: '3.8'
services:
  test-env:
    image: golang:1.21-alpine
    working_dir: /app
    volumes:
      - .:/app
    environment:
      - CGO_ENABLED=0
      - GOOS=linux
      - GOARCH=amd64
    command: go test -v ./...

  redis-test:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  postgres-test:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: testuser
      POSTGRES_PASSWORD: testpass
    ports:
      - "5432:5432"
EOF
```

### 3. 性能测试配置

```bash
# 创建性能测试脚本
cat > scripts/benchmark.sh << 'EOF'
#!/bin/bash
set -e

echo "Running performance benchmarks..."

# CPU 性能测试
go test -bench=. -benchmem -cpuprofile=cpu.prof ./...

# 内存性能测试
go test -bench=. -benchmem -memprofile=mem.prof ./...

# 竞态检测
go test -race -bench=. ./...

echo "Generating pprof reports..."
go tool pprof -html=cpu.prof -output=cpu_profile.html
go tool pprof -html=mem.prof -output=mem_profile.html

echo "Benchmark completed!"
EOF

chmod +x scripts/benchmark.sh
```

## 🔍 调试环境配置

### 1. Delve 调试器设置

```bash
# 安装 Delve
go install github.com/go-delve/delve/cmd/dlv@latest

# 验证安装
dlv version
```

#### VS Code 调试配置
```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch Package",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${workspaceFolder}",
            "args": []
        },
        {
            "name": "Debug Test",
            "type": "go",
            "request": "launch",
            "mode": "test",
            "program": "${workspaceFolder}",
            "args": ["-test.v"]
        },
        {
            "name": "Debug Single Test",
            "type": "go",
            "request": "launch",
            "mode": "test",
            "program": "${workspaceFolder}",
            "args": ["-test.run", "^TestXStr_Upper$", "-test.v"]
        },
        {
            "name": "Attach to Process",
            "type": "go",
            "request": "attach",
            "mode": "local",
            "processId": 0
        }
    ]
}
```

### 2. 日志和监控

```go
// internal/logger/logger.go
package logger

import (
    "log"
    "os"
)

var (
    DebugLogger *log.Logger
    InfoLogger  *log.Logger
    ErrorLogger *log.Logger
)

func init() {
    DebugLogger = log.New(os.Stdout, "DEBUG: ", log.Ldate|log.Ltime|log.Lshortfile)
    InfoLogger = log.New(os.Stdout, "INFO: ", log.Ldate|log.Ltime|log.Lshortfile)
    ErrorLogger = log.New(os.Stderr, "ERROR: ", log.Ldate|log.Ltime|log.Lshortfile)
}
```

## 📊 CI/CD 本地模拟

### 1. GitHub Actions 本地运行

```bash
# 安装 act
# macOS
brew install act

# Linux
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash

# Windows (使用 Chocolatey)
choco install act-cli

# 运行 GitHub Actions
act pull_request
act push
```

### 2. 本地构建脚本

```bash
# scripts/build.sh
#!/bin/bash
set -e

echo "Building Go-Util..."

# 清理
go clean -cache -modcache -testcache

# 下载依赖
go mod download
go mod verify

# 代码检查
echo "Running code quality checks..."
gofmt -d .
go vet ./...
golangci-lint run

# 测试
echo "Running tests..."
go test -v -race -cover ./...

# 构建
echo "Building binaries..."
GOOS=linux GOARCH=amd64 go build -o bin/go-util-linux-amd64
GOOS=darwin GOARCH=amd64 go build -o bin/go-util-darwin-amd64
GOOS=windows GOARCH=amd64 go build -o bin/go-util-windows-amd64.exe

echo "Build completed successfully!"
```

## 🐳 Docker 开发环境

### 1. 开发容器配置

```dockerfile
# Dockerfile.dev
FROM golang:1.21-alpine AS development

# 安装开发工具
RUN apk add --no-cache \
    git \
    curl \
    bash \
    make \
    gcc \
    musl-dev

# 安装 Go 工具
RUN go install golang.org/x/tools/cmd/goimports@latest && \
    go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest && \
    go install github.com/go-delve/delve/cmd/dlv@latest

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .

EXPOSE 8080 2345

CMD ["bash"]
```

### 2. Docker Compose 开发环境

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  go-util-dev:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/app
      - go-mod-cache:/go/pkg/mod
    ports:
      - "8080:8080"
      - "2345:2345"  # Delve 调试端口
    environment:
      - CGO_ENABLED=1
      - GO111MODULE=on
    stdin_open: true
    tty: true

volumes:
  go-mod-cache:
```

```bash
# 启动开发环境
docker-compose -f docker-compose.dev.yml up -d

# 进入开发容器
docker-compose -f docker-compose.dev.yml exec go-util-dev bash
```

## 🔧 常用开发脚本

### 1. Makefile

```makefile
# Makefile
.PHONY: help build test lint clean install dev

# 默认目标
help:
	@echo "Available targets:"
	@echo "  build     - Build the project"
	@echo "  test      - Run tests"
	@echo "  lint      - Run linter"
	@echo "  clean     - Clean build artifacts"
	@echo "  install   - Install dependencies"
	@echo "  dev       - Start development environment"

# 构建
build:
	@echo "Building..."
	go build -v ./...

# 测试
test:
	@echo "Running tests..."
	go test -v -race -cover ./...

# 代码检查
lint:
	@echo "Running linter..."
	golangci-lint run

# 清理
clean:
	@echo "Cleaning..."
	go clean -cache -modcache -testcache
	rm -rf bin/ coverage.out coverage.html

# 安装依赖
install:
	@echo "Installing dependencies..."
	go mod download
	go mod tidy

# 开发环境
dev:
	@echo "Starting development environment..."
	docker-compose -f docker-compose.dev.yml up -d

# 格式化代码
fmt:
	@echo "Formatting code..."
	gofmt -w .
	goimports -w .

# 生成文档
docs:
	@echo "Generating documentation..."
	godoc -http=:6060

# 性能测试
bench:
	@echo "Running benchmarks..."
	go test -bench=. -benchmem ./...

# 安全检查
security:
	@echo "Running security check..."
	gosec ./...
```

### 2. 快速开发脚本

```bash
# scripts/dev.sh
#!/bin/bash

# 快速开发脚本
case "$1" in
    "setup")
        echo "Setting up development environment..."
        go mod download
        go install golang.org/x/tools/cmd/goimports@latest
        go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
        echo "Setup completed!"
        ;;
    "test")
        echo "Running tests..."
        go test -v -race -cover ./...
        ;;
    "lint")
        echo "Running linter..."
        golangci-lint run
        ;;
    "format")
        echo "Formatting code..."
        gofmt -w .
        goimports -w .
        ;;
    "build")
        echo "Building..."
        go build -v ./...
        ;;
    *)
        echo "Usage: $0 {setup|test|lint|format|build}"
        exit 1
        ;;
esac
```

## 💬 获取帮助

如果您在环境配置中遇到问题：

- 🔍 **[查看FAQ](FAQ)** - 常见环境问题解答
- 🐛 **[报告问题](https://github.com/zhoudm1743/go-util/issues)** - Bug反馈
- 💡 **[功能建议](https://github.com/zhoudm1743/go-util/discussions)** - 新功能讨论
- 📧 **邮件支持** - zhoudm1743@163.com

---

**🎉 恭喜！您已经成功配置了完整的 Go-Util 开发环境！** 