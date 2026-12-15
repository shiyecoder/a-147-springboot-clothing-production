# 基于SpringBoot+Vue的服装生产管理系统的设计与实现

**项目编号** `A-147`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-147，基于SpringBoot+Vue的服装生产管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于B/S架构的服装生产管理系统，面向服装生产企业，实现生产全流程的数字化管理。系统采用前后端分离架构，后端使用SpringBoot + MyBatis，前端使用Vue3 + Element Plus，数据库使用MySQL。

为管理员提供考勤、库存、角色、Garment Inout、Material Inout、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统全局管理，包括用户管理、生产管理、仓储管理、人事管理等。
- **普通用户/员工(user)**　日常工作操作，包括考勤打卡、工资查询、公告浏览、个人信息管理等。
- **角色字段**　角色名称、角色标识、描述、状态。
- 为角色分配菜单权限（树形选择）。
- 隐藏"菜单管理"选项不对角色展示。
- 菜单根据角色权限动态获取。
- **角色数据表格**　角色名称、角色标识、描述、状态、操作。

#### 核心功能

**首页数据看板（管理员）**

订单统计图表（柱状图 - 近7天订单数量趋势）。成衣库存统计（折线图 - 近30天出入库趋势）。质检合格率统计（折线图 - 近12个月质检合格率趋势）。

**用户管理（管理员）**

- **用户字段**　用户名、密码、姓名、手机号、邮箱、性别、头像、角色、状态。
- **搜索条件**　用户名、姓名、角色（下拉框）、状态（下拉框）。

- **字段**　员工姓名、部门、岗位、工种、班组、车间、入职日期、状态。

- **字段**　员工姓名、日期、签到时间、签退时间、状态（正常/迟到/早退/缺勤/加班）、工时。

- **字段**　员工姓名、月份、基本工资、岗位津贴、加班工资、扣款、实发工资、发放状态。

**样板档案管理**

- **字段**　样板编号、样板名称、款式类型、面料要求、尺码范围、设计图片（图片上传）、工艺说明、创建时间、状态。
- **搜索条件**　样板名称、款式类型（下拉框）、状态（下拉框）。

**客户订单管理**

- **管理员**　CRUD操作 + 状态流转（待确认→生产中→已完成→已发货）。
- **字段**　订单编号、客户名称、款式（关联样板）、数量、单价、总价、交货日期、订单状态、备注、创建时间。
- **搜索条件**　订单编号、客户名称、订单状态（下拉框）。

- **字段**　检验编号、关联订单、样板名称、检验数量、合格数量、不合格数量、合格率、检验员、检验日期、检验结果（合格/不合格/待复检）、备注。

**原料出入库管理**

- **字段**　单据编号、原料名称、类型（入库/出库）、数量、操作人、审批状态（待审批/已通过/已驳回）、操作时间、备注。
- **搜索条件**　原料名称、类型（下拉框）、审批状态（下拉框）。

- **字段**　单据编号、款式名称、尺码、颜色、类型（入库/出库）、数量、操作人、审批状态、操作时间、备注。

- **字段**　公告标题、公告内容、发布人、发布时间、状态（已发布/草稿）。

#### 业务流程与规则

**订单状态流转**

- **待确认**　订单刚创建，等待管理员确认。
- **生产中**　管理员确认后进入生产阶段，也可由普通用户通过"我的订单"确认生产。
- 普通用户在"我的订单"页面可按顺序推进分配给自己的订单状态。

#### 系统设计

本系统采用B/S（浏览器/服务器）架构，基于前后端分离的开发模式。前端使用Vue3框架构建SPA单页面应用，后端使用Spring Boot框架提供RESTful API接口，数据持久层使用MyBatis操作MySQL数据库。

## 界面截图

[![演示视频 00:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/01.jpg)
[![演示视频 01:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/02.jpg)

[![演示视频 01:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/03.jpg)
[![演示视频 02:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-147/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-147」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
