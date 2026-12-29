# Git + GitHub 新手上手实操项目

按「新手上手流程（Git + GitHub）」在本机走通的完整示例仓库。

## 环境

- Git：`git --version` 验证
- GitHub 连通性预检：`https://github.com` 返回 200
- 全局配置：`core.quotepath=false`、`core.autocrlf=true`、以及 `user.name` / `user.email`

## 常用命令速查

```bash
git status                 # 查看改动状态
git log                    # 查看提交历史
git pull                   # 拉取远程最新版本
git branch                 # 查看分支
git switch -c 分支名        # 新建并切换分支
git add . && git commit -m "更新说明" && git push
```

## 避坑提醒

- `.env`、密钥、`*.pem` / `*.key` 等敏感文件已写入 `.gitignore`，不要提交
- 公开仓库 ≠ 可商用，请查看仓库 License
- 推送报错优先排查：网络 → 账号授权 → 分支名是否为 `main`
