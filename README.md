# course-flow-course-experience-demo
Chinese version
# CourseFlow · 课语
> 上海实习交互演示 Demo｜课程体验管理原型

[![GitHub Pages](https://img.shields.io/badge/GitHub‑Pages-在线演示-green)]()

 纯前端单页面原型，**无后端服务，所有演示数据存储在浏览器 LocalStorage**。

##  项目简介
课语 CourseFlow 是面向培训、国际交流项目的轻量课程体验管理交互原型。
实现课程评价问卷、定位签到打卡、学员与管理员私信沟通、评价统计与 CSV 报表导出功能。

> 本项目为实习期间制作的演示原型，**不可直接投入生产使用**。
> 内置两种演示身份：课程管理员、学员，在浏览器内切换身份体验完整业务流程，无需账号密码。

##  项目背景
本原型为本人在**上海海关学院实习期间**完成的Demo。实习工作中发现，课程培训产生的评价问卷、签到记录、学员反馈等大量业务数据，大多依靠人工整理、统计与汇总，重复操作多、处理流程繁琐，容易出错且效率较低。

为缓解人工处理的压力，我设计实现了 CourseFlow「课语」交互原型，将课程问卷生成、学员评价收集、签到管理、数据统计导出整套流程做原型化验证，用来探索一套轻量化的课程体验管理方案。
> 注：本项目仅为前端交互演示原型，未对接实习单位内部真实业务系统，不包含任何真实业务涉密数据。

###  功能特性
-  课程管理：新建课程，问卷工坊可视化生成课程评价问卷
-  课程评价：支持1‑5分评分题 + 开放式文字反馈，提交课程学习反馈
-  定位签到：调用浏览器地理定位完成签到，同时提供模拟签到用于演示
-  站内私信：管理员与学员双向消息对话
-  评价报告：多维度评分统计分析，支持客户端导出 CSV 评价报表
-  响应式布局：同时适配电脑桌面端与手机移动端
-  本地存储：全部演示数据保存在浏览器本地，不会向任何服务器上传数据

###  推荐体验流程
1. 打开页面，选择「管理员」身份进入演示
2. 创建新课程，在问卷工坊自动生成评价问卷并发布
3. 创建签到活动，配置签到地点经纬度、允许半径、签到时间窗口
4. 切换为学员身份：填写课程评价、执行定位/模拟签到、向管理员发送私信
5. 切回管理员身份：查看评价统计报告、查看学员私信、导出 CSV 反馈数据

>  提示：评价、签到、聊天消息全部仅保存在**当前浏览器本地**；清除缓存、无痕模式会重置所有演示数据。

##  在线部署（GitHub Pages）
1. 将代码上传至 GitHub 仓库
2. 仓库设置 → Pages
3. 部署来源选择 `Deploy from a branch`，分支选择 `main`，目录选择根目录 `/ (root)`
4. 等待部署完成，访问链接打开 `CourseFlow‑Demo.html`
> 示例地址：`https://你的用户名.github.io/courseflow-demo/CourseFlow-Demo.html`

##  本地运行
无需 Node / npm，零依赖。

```bash
# 克隆仓库
git clone https://github.com/你的用户名/courseflow-demo.git
cd courseflow-demo


English Version

##  README_EN.md（英文版）
```markdown
# CourseFlow
> Internship Demo from Shanghai｜Course Experience Management Prototype

[![GitHub Pages](https://img.shields.io/badge/GitHub‑Pages‑Live‑Demo-green)]()

 Pure frontend single‑page prototype. **No backend service. All mock data is stored in browser LocalStorage.**

## Introduction
CourseFlow is a lightweight interactive prototype for training and international exchange programs.
It supports course evaluation questionnaires, location‑based check‑in, private messaging between administrators and students, evaluation statistics and CSV report export.

> This is an internship demo prototype. **Not ready for production use.**
> Two built‑in roles: course administrator and student. Switch identities inside browser to test full workflow. No real account or password required.

##  Background
This prototype was developed during my internship at **Shanghai Customs College**. During the internship, I observed that large volumes of course‑evaluation forms, check‑in records and student feedback were mostly processed manually. Manual sorting and statistics brought heavy repetitive workload, low efficiency and potential human errors.

To ease the pain points of manual work, I built the CourseFlow interactive prototype. It prototypes the full workflow including questionnaire generation, student feedback collection, attendance management and statistics export, exploring a lightweight solution for course‑experience management.

> Note: This is only a frontend demo prototype. It is NOT connected to any internal business system of the internship organization, and contains no real confidential business data.


### Features
-  Course management: create new courses, generate evaluation questionnaires with questionnaire builder
-  Course evaluation: 1‑5 rating scale questions plus open‑text feedback
-  Location check‑in: browser geolocation API, also provides simulated check‑in for demo purpose
-  Internal private messages: two‑way conversation between admin and students
-  Evaluation report: multi‑dimension score analysis, client‑side CSV export
-  Responsive design: support desktop and mobile devices
-  Local storage: all demo data stays inside your browser, no data uploaded to remote servers

### Suggested Demo Workflow
1. Open the page and log in as **administrator**
2. Create a new course, generate and publish evaluation questionnaire
3. Create check‑in session: configure GPS coordinates, radius and time window
4. Switch identity to **student**: submit course feedback, do real or simulated check‑in, send private messages to admin
5. Switch back to administrator: view evaluation reports, read student messages, export CSV report

>  Notice: evaluations, check‑in records and chat messages are saved **locally in your browser**. Data will be reset if you clear cache or use incognito mode.

## Deploy with GitHub Pages
1. Push source code to your GitHub repository
2. Go to repository Settings → Pages
3. Set source to `Deploy from a branch`, select `main` branch and root folder `/ (root)`
4. After deployment, open `CourseFlow‑Demo.html` via generated Pages URL

Example URL:
`https://your‑username.github.io/courseflow-demo/CourseFlow‑Demo.html`

## Local Run
No Node.js / npm required, zero dependencies.

```bash
git clone https://github.com/your‑username/courseflow-demo.git
cd courseflow-demo
