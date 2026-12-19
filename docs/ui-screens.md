# 界面分工

| 页面 | 职责 |
| --- | --- |
| `StartActivity` | 启动入口，进入主流程 |
| `MainActivity` | 主容器页面 |
| `LoginActivity` | 雨课堂账号登录页 |
| `HomeActivity` | 首页；功能卡片入口、登录状态提示、退出登录/切换账号 |
| `WorksActivity` | 按课程列出作业、考试、讨论等任务 |
| `WorkDetailActivity` | 作业/任务详情与内容展示 |
| `DiscussionActivity` | 讨论详情与评论互动 |
| `VideoEditorActivity` | 视频裁剪/编辑，带时间轴与预览 |
| `ImageEditorActivity` | 图片裁剪、旋转、翻转、重置与保存 |
| `SettingsActivity` | AI 接口、模型等设置 |

## 组件

- `BackdropView`：背景渐变/光晕绘制。
- `ProgressBarView`：自定义进度条。
- `CourseCardView`：课程卡片，支持展开与进度摘要。
- `VideoRowView`：视频行，带进度与操作按钮。
- `Ui`：dp、圆角矩形、渐变、字体等绘制工具。
- `TimeUtil`：时间格式化与时间戳转换。
