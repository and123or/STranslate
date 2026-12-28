# STranslate 自包含版本网页端维护教程

适用范围：`and123or/STranslate` Fork 仓库（自包含 `win-x64`，基线 `v2.0.12`）。全程仅使用 GitHub 网页端操作，无需本地 Git、无需本地 .NET 环境、无需手工上传文件。

## 0. 当前仓库已完成的一次性配置

以下三项已固化在 Fork 的 `main` 分支，**后续跟进上游更新时无需重复配置**，除非上游改动破坏了它们：

| 文件 | 已完成的改动 |
|---|---|
| `src/STranslate/STranslate.csproj` | `<RuntimeIdentifier>win-x64</RuntimeIdentifier>` 下增加 `<SelfContained>true</SelfContained>` |
| `build.ps1` | `dotnet build` 后追加 `dotnet publish`，把 .NET 运行时复制进输出目录 |
| `.github/workflows/dotnet.yml` | `workflow_dispatch` 手动触发 + 自包含运行时校验 + 压缩 zip + 上传 Artifact + **自动发布到本 Fork 的 Releases**（`permissions: contents: write`） |

自动发布说明：每次 Run 成功后，工作流会用 `GITHUB_TOKEN` 自动创建/更新标签 `v<版本号>` 并把 zip 挂到 **Releases**，无需下载再上传，也不受 Artifact 90 天过期限制。

## 1. 什么时候需要重新构建

仅当上游 `STranslate/STranslate` 发布新版本、且你决定跟进时。若不想升级，Fork 与 Releases 中已有包保持不变，无需任何操作。

## 2. 网页端同步上游

1. 打开 Fork 仓库 `https://github.com/and123or/STranslate`。
2. 点击 **Sync fork**（若未显示，进入 `main` 分支页右侧 `…` → **Sync fork**）。
3. 核对上游待合并的提交摘要，点击 **Update branch**。
4. 出现 "This branch is up to date" 即同步完成，直接进入第 4 节运行构建。

若提示冲突，按第 3 节处理。若网页端 Sync fork 未提供冲突编辑器，可改用纯网页路径：仓库顶部 **Pull requests → New pull request** → 将 `STranslate/STranslate:main` 合并到 `and123or:main` → 在 PR 页面使用 **Resolve conflicts** 在线解决后合并。

## 3. 冲突确认与最小修复

### 3.1 判断原则

- 同步无冲突、且第 4 节构建成功 → 无需任何修复。
- 同步出现冲突，或构建日志报错 → 仅修复下面 3 个文件，其余文件一律以上游版本为准。
- **禁止**用"接受当前版本/接受传入版本"整文件覆盖这 3 个文件，否则会丢掉上游新代码或丢掉自包含配置。采用**最小修复**：在保留上游全部改动的前提下，只补回必要的一行或一小块。

网页端编辑方式：冲突页面点击 **Resolve conflicts**，删除 `<<<<<<<` / `=======` / `>>>>>>>` 冲突标记并保留正确内容 → **Mark as resolved** → **Commit merge**；非冲突文件可在文件页点击铅笔图标直接编辑 → **Commit changes**。

### 3.2 修复 A：`src/STranslate/STranslate.csproj`

在首个 `<PropertyGroup>` 内，确认 `<RuntimeIdentifier>win-x64</RuntimeIdentifier>` 的下一行存在且仅存在一行：

```xml
<RuntimeIdentifier>win-x64</RuntimeIdentifier>
<SelfContained>true</SelfContained>
<GenerateAssemblyInfo>false</GenerateAssemblyInfo>
```

最小修复要点：

- 只添加 `<SelfContained>true</SelfContained>` 这一行；不要改动 `<TargetFramework>`、`<UseWPF>`、`<GenerateAssemblyInfo>`、NuGet 包引用等上游新内容。
- 若上游把 `<RuntimeIdentifier>` 改为其他 RID（如 `win-arm64`），保留上游的 RID，仍在其下加 `<SelfContained>true</SelfContained>`，并同步修改工作流校验中的主程序架构预期。
- 若上游已自带 `<SelfContained>` 标签且值为 `true`，无需改动；若为 `false`，改为 `true` 即可。

### 3.3 修复 B：`build.ps1`

保留上游对 `dotnet build .\src\STranslate.slnx ...` 块的任何修改，仅确认在其后、`git restore` 之前存在以下 publish 块：

```powershell
dotnet publish .\src\STranslate\STranslate.csproj `
  --configuration Release `
  -o .\src\.artifacts\Release\ `
  /p:Version=$CleanVersion /p:InformationalVersion=$CleanVersion `
  /p:DeleteExistingFiles=false
```

最小修复要点：

- **不得包含 `--no-incremental`**：该参数只属于 `dotnet build`，出现在 `dotnet publish` 会导致 `MSBUILD : error MSB1001: Unknown switch`。
- `-o` 必须与 `dotnet build` 的输出目录一致（当前为 `.\src\.artifacts\Release\`）。若上游更改了输出目录，只把 `-o` 同步改为新路径，并同步修改工作流中 `$out` 的值。
- `/p:DeleteExistingFiles=false` 必须保留，避免 publish 清空 solution 构建出的 `Plugins` 目录。
- 不要改动上游新增的其他构建步骤、`FodyWeavers` 还原逻辑与 `git restore` 语句。

### 3.4 修复 C：`.github/workflows/dotnet.yml`

正常情况下**不要修改此文件**——它已包含自动发布到 Releases 的完整逻辑。仅以下两种情形需要最小修复：

1. **上游升级 .NET 主版本**（例如目标框架从 `net10.0-windows...` 变为 `net11.0-windows...`）：仅把 `actions/setup-dotnet@v6` 下的 `dotnet-version: '10.0.x'` 改为对应的新主版本，如 `'11.0.x'`。其余不动。
2. **工作流被上游覆盖**：恢复以下关键要素（其余保持上游最新）：
   - `permissions: contents: write`（自动发 Release 必需）
   - `on: workflow_dispatch` 且输入 `version`（默认填当前版本号）
   - `Build self-contained` 步骤带 `id: build`，开头解析 `$cleanVer` 并写入 `$env:GITHUB_OUTPUT` 的 `clean`、`tag=v$cleanVer`
   - `.\build.ps1 $env:VERSION` 之后校验 `hostfxr.dll`、`System.Private.CoreLib.dll`、`clr.dll`/`coreclr.dll`、`z_stranslate_host.exe`、`STranslate.dll`
   - `Compress-Archive` 输出 `.\publish\STranslate-$cleanVer-selfcontained-win-x64.zip`
   - 依次保留 `actions/upload-artifact@v4`、`actions/download-artifact@v4`、`softprops/action-gh-release@v3`（`tag_name: ${{ steps.build.outputs.tag }}`）

### 3.5 修复后自检清单

| 检查项 | 预期 |
|---|---|
| `SelfContained` | `true`，位于 `RuntimeIdentifier` 下方 |
| `dotnet publish` | 在 `build.ps1` 中，无 `--no-incremental`，`-o` 与 build 输出一致 |
| `DeleteExistingFiles=false` | 存在 |
| 工作流权限 | `contents: write` |
| 工作流触发 | `workflow_dispatch`（仅手动触发，避免自动建 tag 造成重复运行） |
| 自动发布步骤 | `Publish to Releases` 存在，`tag_name` 引用 `steps.build.outputs.tag` |

## 4. 网页端运行构建

1. 进入 Fork 仓库 **Actions**。
2. 左侧选择 **Public STranslate (self-contained)**。
3. 点击 **Run workflow** → 分支 `main` → 版本号填上游新版本号（纯数字，如 `2.0.13`；填 `v2.0.13` 亦可，脚本会自动去掉 `v` 前缀）→ 点击 **Run workflow**。
4. 等待约 2–3 分钟。绿色对勾为成功；红色叉号时点开该 Run，展开红色步骤查看日志末尾，按报错对照第 3 节最小修复。

## 5. 产物位置与说明

- **Releases（推荐长期入口）**：Run 成功后自动创建/更新标签 `v<版本号>`，进入仓库 **Releases** 即可下载 `STranslate-<版本号>-selfcontained-win-x64.zip`。该资产不受 Artifact 90 天过期限制。
- **Artifacts（临时入口）**：同一 Run 页面底部 **Artifacts** → `STranslate-selfcontained-win-x64`，约 90 天后自动过期。
- **双层压缩包**：下载的 Artifact 是 GitHub 外层 zip，解压一次得到 `STranslate-<版本号>-selfcontained-win-x64.zip`，再解压一层才是程序目录；Releases 中下载的是内层 zip，只需解压一次。
- **构建期已校验**：`hostfxr.dll`、`coreclr.dll`/`clr.dll`、`System.Private.CoreLib.dll`、`STranslate.dll`、`z_stranslate_host.exe` 全部齐全才会打包，保证运行时已内置。

## 6. 常见问题

| 问题 | 处理 |
|---|---|
| 版本号填 `2.0.13` 还是 `v2.0.13`？ | 均可，脚本统一规范为标签 `v2.0.13` |
| 报 `MSB1001: Unknown switch` | `build.ps1` 的 `dotnet publish` 误带 `--no-incremental`，删除 |
| 报"缺少自包含运行时/主程序文件" | 检查 `SelfContained=true` 与 `build.ps1` 的 `dotnet publish` 是否仍在 |
| Releases 没出现新版本 | 检查工作流 `permissions: contents: write` 与 `Publish to Releases` 步骤是否保留 |
| 同步后不想升级 | 不运行工作流即可；已有 Releases 包保持不变 |
