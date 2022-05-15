User
|Column|Type|Options|
|-|-|-|
|id|string|unique|
|email|string|unique|
|...|||

***

Project
|Column|Type|Options|
|-|-|-|
|name|string||

has_many panels

unique user_id, name

***

UserProjectRelation

belongs_to user
belongs_to project

unique user, project

***

Panel
|Column|Type|Option|
|-|-|-|
|name|string||

has_many tasks

has_many ranks, as: :rankable

***

Task
|Column|Type|Option|
|-|-|-|
|title|string|null: false|
|description|text||
|status|integer|default: 1|
|parent|reference|null: true|

belongs_to: user

belongs_to: panel

belongs_to: parent, class: Task

has_many: task_label_relations

has_many: labels, through: task_label_relations

has_many: sub_tasks, class: Task, foreign_key: parent_id

has_many: ranks, as: :rankable

***

Label
|Column|Type|Option|
|-|-|-|
|name|string||
|color|string||

belongs_to: project

unique project_id, name

unique project_id, color

***

TaskLabelRelation
|Column|Type|Option|
|-|-|-|
|task_id|string||
|label_id|string||

belongs_to: task

belongs_to: label

unique task_id, label_id

***

Rank
|Column|Type|option|
|-|-|-|
|rankable_id|integer||
|rankable_type|string|
|task_id|integer||
|next_id|integer||

belongs_to rankable, polymorphic: true

unique rankable_id, rankable_type, task_id, next_id

panel.priorities

#=> [{ task_id, next_id }, { task_id, next_id }, { task_id, next_id }]

フロント側でmapを回して配列を作成し直す。

以下のようにデータの更新はする予定
```
TaskPriority.add_priority(panel_id, task_id, target_id) do
 並び順への差込 task_id, target_idを使う
 [{ 1, 3 }, { 3, 4 }] -> [{ 1, 5 }, { 5, 3 }, { 3, 4 }]
end

TaskPriority.delete_priority(panel_id, target_panel_id, task_id, target_task_id) do
 並び順への差込 task_id, next_idを使う
 [{ 1, 2 }, { 2, 3 }, { 3, 4 }] -> [{ 1, 3 }, { 3, 4 }] 
end

TaskPriority.update_priority(task_id, target_id) do
 　self.delete_priority(task_id)
 　self.add_priority(task_id, target_id)
end
```

このやり方だと ユーザのタスクのみ切り出したいっとなったときに並び替えができない可能性がある
```
存在する配列
[{ 1, 2 }, { 2, 3 }, { 3, 4 }]
実際の取得するid
[1, 3]
```
