## 工作树
|         函数名          |               一句话解释               | 详细介绍 |
| ---------------------- | ------------------------------------ | -------- |
| validate_worktree_name | 判断工作树的name是否有效，无效则抛出异常 |          |
| _worktree_path | 传入name, 组建path，判断是否合法，不合法抛出异常 |          |
| _worktree_branch | 传入name, 根据name，组建branch名，"wt/{name}" |          |
| _run_git/run_git | 执行git命令 |          |
| _parse_registry | 执行命令git worktree list --porcelain，返回工作树的元组 | 命令返回的数据如下：<br />WorkTree xxxx<br />Head xxxx<br />branch Refs/Heads/xxxx |
| registered_worktrees | 获取工作树字典，格式为 name->path |          |
| _registered_entry | 根据name，返回对应的路径 |          |
| task_worktree_cwd | 传入task, 根据task中的worktree字段，从registered_worktrees中查找是否含有worktree，并返回路径 |          |
| is_valid_worktree | 根据name, 判断name是否在registered_worktrees中 |          |
| assignment_cwd | 根据owner, 更新taskManager中assignments的值， task.id和path |          |
| release_completed_assignment |                                      |          |
| release_teammate_assignment |                                      |          |
| create_worktree | 创建工作树，参数：name & task_id |          |
| remove_worktree | 移除工作树 |          |

