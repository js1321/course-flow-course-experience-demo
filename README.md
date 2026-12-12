# CourseFlow · 课语

**A multilingual course management prototype for training and international exchange programmes.** Explore the same course as an administrator and a learner, from publishing a survey to exporting the results.

**[Try CourseFlow online](https://js1321.github.io/course-flow-course-experience-demo/?lang=en)** · **[在线体验](https://js1321.github.io/course-flow-course-experience-demo/?lang=zh)** · [Download ZIP](https://github.com/js1321/course-flow-course-experience-demo/archive/refs/heads/main.zip) · [View source](./CourseFlow-Demo.html)

I built CourseFlow during my internship at Shanghai Customs College. Course feedback and attendance records often needed manual sorting before anyone could review the results. I wanted to see whether an administrator could collect both in one place and turn them into a usable report.

## Try a complete workflow

| Step | Role | What to try |
| --- | --- | --- |
| 1 | **Administrator** | Create a course or open a draft. Generate a questionnaire from the built-in templates, edit the questions and publish it. |
| 2 | **Administrator** | Open an attendance session and set its time window, location and allowed radius. |
| 3 | **Learner** | Rate the course on a five-point scale, add a comment and submit the survey. |
| 4 | **Learner** | Try a simulated check-in and send a message to the administrator. |
| 5 | **Administrator** | Review the feedback and attendance records, read the message and export a CSV report. |

**Try switching languages while writing a response.** The interface updates while your draft stays in the language you typed. Search also recognises translated sample course titles.

## Quick start

1. [Open the live demo](https://js1321.github.io/course-flow-course-experience-demo/?lang=en) in a browser. For offline use, extract the ZIP and open **CourseFlow-Demo.html**.
2. Use the language menu to choose **English, 简体中文, Español, Português or Français**. The initial language is Simplified Chinese. The browser remembers your selection.
3. Choose an administrator or learner profile. You can switch roles in the same browser without creating an account.

## Technical notes

- **Single-file application.** HTML, CSS and vanilla JavaScript run in the browser without a build step, backend or external dependencies. The layout adapts to desktop and mobile screens.
- **Local data.** The demo uses browser storage for courses, responses, attendance, messages and language preferences. The current profile is kept in session storage. Clearing browser data can remove your changes.
- **Location.** Use simulated check-in to explore attendance without sharing your location. Live check-in depends on browser permissions and a supported context, such as HTTPS or localhost.
- **Demo profiles.** Profiles share the same local data. Anyone with access to this browser profile can switch roles and read the sample conversations. Use fictional records only.

---

## 中文介绍

课语是我在上海海关学院实习期间制作的课程管理原型。培训和国际交流项目中，工作人员往往需要手动汇总问卷、签到记录和学员反馈。我把这些步骤放进同一个浏览器页面，方便从管理员和学员两个角度体验整个流程。

### 本地体验

[直接在线体验课语](https://js1321.github.io/course-flow-course-experience-demo/?lang=zh)，也可下载并解压仓库，双击 **CourseFlow-Demo.html** 离线运行。页面支持简体中文、英语、西班牙语、葡萄牙语和法语。切换界面语言时，已经输入的反馈会保留原文。

1. 以管理员身份进入，创建课程，在问卷工坊生成并编辑评价问卷，然后发布。
2. 新建签到活动，设置签到时间、地点和允许半径。
3. 切换为学员，提交评分和文字反馈，体验模拟签到并给管理员留言。
4. 切回管理员，查看评价统计和签到记录，读取消息并导出 CSV 报表。

> 演示数据保存在当前浏览器中，所有演示身份共享这些记录。请使用虚构数据。模拟签到无需提供位置，实际定位取决于浏览器权限和运行环境。
