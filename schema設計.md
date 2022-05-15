User
|Column|Type|Options|
|-|-|-|
|id|string|unique|
|email|string|unique|
|...|||

UserProjectRelation

belongs_to user
belongs_to panel

unique user, panel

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

***

Label
|Column|Type|Option|
|-|-|-|
|name|string||
|color|string||

has_many: users

unique user_id, name
unique user_id, color

***

TaskLabelRelation
|Column|Type|Option|
|-|-|-|
|task_id|string||
|label_id|string||

belongs_to: task

belongs_to: label

unique task_id, label_id