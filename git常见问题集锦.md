### Could Not Merge origin/sz-master-titans: refusing to merge unrelated histories
1. 原因：当两个不相关的项目合并到一个分支中时，会发生此错误<br/>
    1.1 每个项目都有自己的提交和标记历史记录。这两个历史将彼此不兼容<br/>
2. 出现此错误的两种主要情况<br/>
    2.1 当您创建新的存储库时，进行几次提交，然后尝试从另一个远程存储库中提取数据<br/>
    2.2 如果项目中的.git目录已被删除或损坏,Git命令行可能无法读取本地项目的历史记录<br/>
3.  如何解决：
    3.1 在--allow-unrelated-histories从存储库中提取数据时使用该标志
    ```
         git merge sz-master-titans --allow-unrelated-histories
    ```