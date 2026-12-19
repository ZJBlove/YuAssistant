# 数据模型

## `Course`（课程）

| 字段 | 说明 |
| --- | --- |
| `card`、`classroomId`、`classroomName`、`courseId` | 课程标识信息 |
| `courseSign` | 课程签名标识 |
| `name`、`teacher` | 课程名、教师 |
| `videos` | 视频列表 `List<VideoItem>` |

## `VideoItem`（视频项）

| 字段 | 说明 |
| --- | --- |
| `nodeId`、`leafId` | 节点/叶子标识 |
| `name` | 视频名称 |
| `duration`、`progress` | 时长与进度 |
| `completed`、`watched`、`running` | 完成/已看/进行中状态 |
| `row` | 对应的行控件引用 |

## `WorkItem`（任务项）

| 字段 | 说明 |
| --- | --- |
| `chapterName`、`classroomId`、`courseId`、`courseName` | 课程/章节信息 |
| `leafId`、`leafType`、`name`、`teacher` | 任务标识、类型、名称、教师 |
| `startTime`、`endTime`、`scoreDeadline` | 起止时间与截止时间 |
| `locked` | 解锁状态 |

类型判断方法：`isHomework()`、`isExam()`、`isDiscussion()`、`typeLabel()`。

## `Question`（题目）

| 字段 | 说明 |
| --- | --- |
| `problemId`、`index` | 题目标识与序号 |
| `type`、`typeText` | 题型编码与文字 |
| `body`、`content` | 题干/内容 |
| `options` | 选项列表 |
| `raw`、`user`、`existingText` | 原始数据、用户信息、已有作答 |

辅助方法：`from(JSONObject, int)`、`parseOptions`、`typeKey`、`shortType`、`clean`、`isFillBlank`、`isJudgement`、`isMultipleChoice`、`isSubjective`、`hasExistingAnswer`。

## 服务商配置

- `AiProviders.Provider`：`name`、`note`、`url`。
- `ImageProviders.Provider`：`name`、`note`、`url`、`models`。

仅描述字段结构，不包含实际服务地址。
