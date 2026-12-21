# ZZZOD 插件数据仓

存放所有已收录插件的配置、审核决策与在线索引。插件包本身不在这里，由作者仓库的 GitHub Release 提供。

- 在线插件市场：<https://zzz-plugin-data.onedragon-anyone.top/>
- 模板仓：<https://github.com/OneDragon-Anyone/plugin-template>（插件参考）

如果你只是想维护本仓库，请看 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 目录结构

```text
├── market/
│   ├── plugins/{id}.json    # 各插件配置与审核信息（提交 Issue 后由机器人自动生成）
│   └── policy.json          # 收录规则、站点品牌与索引镜像配置
├── docs/                    # 站点设计方案预览页
└── .github/workflows/       # 自动化流水线（构建、审核、校验、模块清单）
```

## 自动化流水线

四份流水线只是壳，实现与参数见[市场仓·可复用工作流](https://github.com/OneDragon-Anyone/plugin-market/blob/master/README.md#可复用工作流)，下面只列本仓库设定的触发方式。

- 市场构建：每天定时兜底、master 更新、已登记插件发新 Release（release-watcher 每分钟比对一次），以及维护者在 Actions → [build-market](https://github.com/OneDragon-Anyone/zzz-plugin-data/actions/workflows/build-market.yml) → Run workflow。
- 提交审核：Issue 新开、编辑、重开或有人评论时，以及提交生成的 PR 关闭时。
- 市场验证：每次 PR 打开或更新时。
- 模块导出：每天定时运行一次，维护者也可在 Actions → [export-modules](https://github.com/OneDragon-Anyone/zzz-plugin-data/actions/workflows/export-modules.yml) → Run workflow。

## 插件收录与分发

### 插件收录与更新流程

<span style="color: yellow;">插件新贡献者请先[加入开发群](https://one-dragon.com/dev/zh/contribution.html#%E8%B4%A1%E7%8C%AE%E7%A4%BE%E7%BE%A4)，便于后续沟通联系，否则收录申请可能会被持续挂起。</span>

1. **作者提交**：插件开发者按模板仓说明发布带 `<id>.zip` 的 Release，推荐走[提交插件页](https://zzz-plugin-data.onedragon-anyone.top/submission/)发起 `[submission]` Issue 申请收录，页面会在提交前预检仓库并帮忙填好 Issue 内容。
2. **自动校验**：网页预检只是提交前的自检，用来提前发现问题，结果不会写进 Issue。真正的校验由审核机器人在 Issue 提交后执行，检查插件包规范，通过后自动创建收录 PR；不合规会在 Issue 里写明原因。
3. **审核上线**：维护人员核对后合并 PR，下一次定时构建会抓取最新版本并同步到插件市场。
4. **后续更新**：收录后作者发新 Release 会自动同步，无需重复提交。

### 插件包镜像

插件包默认取作者仓库 GitHub Release 的直链，安装前校验 sha256。有国内镜像的，在 `market/plugins/{id}.json` 里加一行 `mirror`（与 `repo` 同级），值填仓库首页；下载路径由构建拼，之后的版本自动套用：

```jsonc
// 最多两条，没镜像就不写这行
"mirror": ["https://cnb.cool/组名/仓库名", "https://gitee.com/用户名/仓库名"]
```

镜像里的 tag 和附件名要跟 GitHub Release 一致；不要贴某一版的链接，会被校验拒绝。

还没收录的把地址写在 Issue 的备注里，维护者合并前加进去；已收录的改文件提 PR。
