### **一、Git 初始配置常用指令**

用于设置用户身份、默认编辑器等基础配置，确保提交记录可追溯。

| 指令                                              | 说明                                   |
| ----------------------------------------------- | ------------------------------------ |
| `git config --global user.name "你的用户名"`         | 设置**全局**Git 用户名（提交代码时的身份标识）          |
| `git config --global user.email "你的邮箱"`         | 设置**全局**Git 邮箱（与 GitHub/GitLab 账号关联） |
| `git config --global core.editor "code --wait"` | 设置默认编辑器（如 VS Code，也可指定`vim`/`nano`）  |
| `git config --list`                             | 查看当前 Git 配置（包括全局和本地仓库配置）             |

### **二、SSH 配置常用指令**

用于生成 SSH 密钥对，并验证与远程服务（如 GitHub）的连接。

|指令|说明|
|---|---|
|`ssh-keygen -t rsa -b 4096 -C "你的邮箱"`|生成 SSH 密钥对（默认保存到`~/.ssh/id_rsa`和`id_rsa.pub`）|
|`cat ~/.ssh/id_rsa.pub`|查看公钥内容（需复制到 GitHub/GitLab 的 SSH 密钥设置中）|
|`ssh -T git@github.com`|验证与 GitHub 的 SSH 连接（出现 “successfully authenticated” 即成功）|
|`ssh -T git@gitlab.com`|验证与 GitLab 的 SSH 连接（同理）|

### **三、补充说明**

1. **Git 局部配置**：若需为单个仓库设置不同用户名 / 邮箱，可去掉`--global`参数，进入仓库后执行`git config user.name "局部用户名"`即可。
2. **SSH 密钥管理**：若需生成多个密钥（如区分工作和个人账号），可在`ssh-keygen`时指定文件名（如`ssh-keygen -f ~/.ssh/work_rsa`），并通过`~/.ssh/config`文件配置多密钥映射。

这些指令覆盖了 Git 和 SSH 的核心配置流程，执行后即可安全、高效地使用 Git 进行版本控制。