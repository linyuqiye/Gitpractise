# GitPractise

Git 基本操作练习仓库（按《Git 基本操作入门教程》流程搭建）。

## 环境

- Git 2.56.1.windows.2
- Python 3

## 运行

```bash
python main.py
```

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `main.py` | 入口脚本，打印 hello world |
| `feature.py` | 练习用的 add 函数 |
| `.gitignore` | 忽略 `__pycache__`、`.venv`、`.idea` 等 |

## 已练习的命令

- 初始化与提交：`git init`、`git add .`、`git commit -m`
- 远程协作：`git remote add`、`git push -u`、`git pull`、`git clone`
- 查看：`git status`、`git log --oneline`、`git branch`
- 分支：`git checkout -b`、`git merge`、`git branch -d`
- 撤销：`git restore`、`git restore --staged`、`git reset --soft`、`git reset --hard`、`git revert`、`git reflog`
- 暂存：`git stash`、`git stash pop`

> 分支练习：这一行在 feat-doc 分支上添加。
