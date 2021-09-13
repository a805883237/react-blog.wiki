# `git commit` 规范

```
feat: 更新内容

描述: 
功能简述
影响范围:
影响区域
```

## 内容解析:
1. `feat` 提交类型
- `upd`：更新某功能（不是 `feat`, 不是 `fix`）
- `feat`：新功能`（feature）`
- `fix`：修补bug
- `docs`：文档（documentation, markdown）
- `style`：格式（不影响代码运行的变动）
- `refactor`：重构（即不是新增功能，也不是修改bug的代码变动）
- `test`：增加测试
- `chore`：构建过程或辅助工具的变动

2. `更新内容` 
- 修改功能简述（50字内）

3. `描述`
更改后影响的功能信息

4. `影响范围`
影响内容



> # 设置模板

## 创建模板
可创建于任何位置，建议根目录 `~/` 下，文件名自定 (例: `~/.commit_template`)
```
type: 简述

描述:
  修改内容
影响范围:
  影响内容
```

## 全局设置命令:
```
git config --global commit.template <commit_template文件路径>
```
例： `git config --global commit.template ~/.commit_template`
