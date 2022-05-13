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

unique user_id, name

***

Task
|Column|Type|Option|
|-|-|-|
|title|string|null: false|
|description|text||
|status|integer|default: 1|
|parent|reference|null: true|

belongs_to: user

belongs_to: project

belongs_to: parent, class: Task

has_many: task_label_relations

has_many: labels, through: task_label_relations

has_many: sub_tasks, class: Task, foreign_key: parent_id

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

