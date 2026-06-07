git配置
1. 配置用户名与邮箱（可覆盖之前用户名与邮箱）：
git config --global user.name "xiaomu"
git config --global user.email hxsustc@mail.ustc.edu.cn
global是对全局的git仓库都有效，否则默认local，仅对当前git仓库有效。
2. 查看配置：
git config --global --list
user.name=xiaomu
user.email=hxsustc@mail.ustc.edu.cn

暂存区变化，新加