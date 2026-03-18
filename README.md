# git-organization-skills

一個專門用來整理「GitHub 組織與工作流最佳實踐」的小倉庫。

目標人群：

- 剛開始搭團隊倉庫的工程師
- 需要給團隊講解 GitHub Actions / Workflow 的講師
- 想在組織層面統一規範的人

本倉庫偏向「概念 + 範式」，不綁定具體語言（Node / Rust / Go 都適用）。

---

## 1. 基本概念：誰觸發哪個 workflow？

GitHub 不讓你在 UI 裡「勾選某一個 workflow 來跑」，
而是用 **事件 (event) + 條件 (conditions)** 來決定：

> 這次 push / PR / issue 事件，哪些 workflow 的 `on:` 條件被滿足，就自動被觸發。

最常見的幾類：

- `push`：推代碼時觸發
- `pull_request`：打開 / 更新 PR 時觸發
- `workflow_dispatch`：手動點「Run workflow」時觸發
- `issues` / `pull_request` with `types`：issue / PR 打開、關閉等

把這條心法記住就夠用：

> **不是你選 workflow，而是 workflow 選你。**

只要事件滿足 `on:` 條件，它就會跑；否則就安靜待著。

---

## 2. 目錄與命名約定

- 所有 workflow 文件必須放在：`.github/workflows/`
- 檔名可自由命名，例如：
  - `ci.yml`（持續集成）
  - `lint.yml`（代碼規範檢查）
  - `release.yml`（發版）
  - `deploy.yml`（部署）
- 在 Actions 頁面展示的名稱，來自檔案裡的 `name:`：

```yaml
name: Continuous Integration
```

這個 `name` 才是成員在 GitHub UI 裡看到的 workflow 名字，
與檔名無關。

### 推薦組織級命名規則

- 檔名用職責命名：`ci.yml`、`lint.yml`、`deploy-production.yml`
- `name:` 用完整句子：`Backend CI`、`Frontend Lint`、`Deploy to Production`

---

## 3. 典型組織級 workflow 分層

一個 GitHub 組織裡常見的幾個角色：

1. **CI (持續集成)**
   - 對應 `ci.yml`
   - 任務：lint / test / build
   - 語言無關：Node、Rust、Go 都只是換命令

2. **質量工具 (lint / static check)**
   - 可以拆成 `lint.yml`，專門跑 ESLint / Clippy / golangci-lint 等

3. **發版 (release)**
   - `release.yml`：打 tag、生成 changelog、發包（npm / Docker / crate）

4. **部署 (deploy)**
   - `deploy.yml`：只允許在特定分支 / tag 上觸發

5. **輔助工作流**
   - issue 自動指派：`auto-assign.yml`
   - HTML / API 規格校驗：`proof-html.yml` / `contract-check.yml`

關鍵不是「全部塞到一個 workflow」，而是：

> 每個 workflow 只做一件事，觸發條件清晰、職責單一。

---

## 4. 用 `on:` 精準控制觸發對象

以下是幾種常用模式，方便在組織裡複用。

### 4.1 CI：只在主分支代碼變動時觸發

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:
```

- main 分支 push → 觸發
- 任何指向 main 的 PR → 觸發
- 手動 Run → 觸發
- feature 分支自己推代碼 → 不會自動跑 CI（除非開 PR）

### 4.2 靜態檢查：只在特定路徑變動時觸發

```yaml
on:
  push:
    paths:
      - "src/**"
      - "package.json"
  pull_request:
    paths:
      - "src/**"
      - "package.json"
```

- 只要 `src/` 或 `package.json` 有改動才會跑
- 文檔 / README 改動不浪費 CI 資源

### 4.3 issue / PR 輔助：只在特定事件類型觸發

```yaml
on:
  issues:
    types: [opened]
  pull_request:
    types: [opened]
```

- 新 issue / PR 打開時觸發（適合 auto-assign）
- 修改、關閉不會觸發

---

## 5. 語言無關的 CI 模板示例

### 5.1 Node.js / TypeScript 專案

```yaml
jobs:
  ci-node:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

### 5.2 Rust 專案

```yaml
jobs:
  ci-rust:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v6

      - name: Install Rust
        uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
          components: rustfmt, clippy

      - run: cargo fmt --all --check
      - run: cargo clippy --all-targets --all-features -- -D warnings
      - run: cargo test --all-features
      - run: cargo build --release
```

### 5.3 Go 專案

```yaml
jobs:
  ci-go:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-go@v5
        with:
          go-version: "1.23"

      - run: gofmt -w $(go list -f '{{.Dir}}' ./...)
      - run: go vet ./...
      - run: go test ./...
      - run: go build ./...
```

這三個例子展示的是：**CI 流程本身是統一的，差別只是命令。**

---

## 6. 如何在組織下開源並設為公開

以下命令假設：

- 你已經在本地有目錄：`/Users/houzi/code/23-opensource/git-Organization-skills`
- 已安裝 GitHub CLI：`gh`
- 你在終端裡已經 `gh auth login` 過

### 6.1 初始化本地倉庫

```bash
cd /Users/houzi/code/23-opensource/git-Organization-skills
git init
git add README.md
git commit -m "chore: add organization workflow guide"
```

### 6.2 在 `kcd-dev` 組織下創建公開倉庫

```bash
gh repo create kcd-dev/git-organization-skills \
  --public \
  --source=. \
  --remote=origin \
  --push
```

這條命令會：

- 在 `kcd-dev` 組織下創建一個名為 `git-organization-skills` 的公開倉庫
- 把當前目錄推上去
- 設置 `origin` 遠端

完成後，你就可以在瀏覽器打開：

```text
https://github.com/kcd-dev/git-organization-skills
```

看到這份文檔已經公開。

---

## 7. 下一步可以做什麼？

- 在 `docs/` 目錄下拆分更細的主題，比如：
  - `workflow-naming.md`：命名與分層
  - `branch-strategy.md`：main / develop / feature 分支策略
  - `env-and-secrets.md`：環境與密鑰管理
- 把你在組織裡踩過的坑（如 Node 版本棄用、lockfile 缺失）整理成「反例」章節。
