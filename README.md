# CodePilot · 仓库图导出

把 Aider 生成的仓库图存成文本，便于检查模型收到的代码上下文，或者比较不同任务的文件与符号筛选结果。

## 快速开始

需要 Git 和 Python 3.10 至 3.14。安装这个版本后，在要分析的仓库里执行：

```powershell
aider --save-repo-map repo-map.txt
```

结果以 UTF-8 保存。目标文件已存在时命令报错。使用 `--show-repo-map` 可同时在终端显示结果。

入口见 [aider/main.py](aider/main.py)，符号提取和排序见 [aider/repomap.py](aider/repomap.py)。项目来源见 [CODEPILOT.md](CODEPILOT.md)，许可见 [LICENSE.txt](LICENSE.txt)。
