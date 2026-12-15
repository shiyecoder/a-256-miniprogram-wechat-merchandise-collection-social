# 基于微信小程序的周边收藏社交平台

**项目编号** `A-256`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-256，基于微信小程序的周边收藏社交平台」。具体材料以回复为准。

## 项目简介

这个案例围绕收藏者日常记录藏品、交流藏品信息和转让闲置周边的需要，结合微信小程序和后台管理端。小程序面向收藏者与创作者，承接藏品建档、收藏册、圈子话题及挂售等操作。后台用于维护账号与基础数据、查看内容及跟进交易记录。可以把它理解成收藏档案、兴趣社区和闲置交易三个相关场景的组合。

#### 建档与数字收藏册

用户可以给自己的周边藏品建立记录，按类别整理在数字收藏册里。展示页承接收藏信息的浏览和分享，别人看到共享内容时可以了解藏品所属的类别和相关说明。收藏册强调长期记录，适合展示同系列收藏的积累，也可以用来查找先前登记过的物件。管理端通过分类等设置为藏品整理提供统一入口。

#### 圈子、话题与交流

兴趣交流从圈子和话题进入。用户可以围绕相同系列或收藏主题参与讨论，也可以通过评论、关注和私信继续交流。创作者或商家有自己的展示需求，普通收藏者则可以整理收藏、分享内容并找到同好。后台提供账号和内容管理入口，便于在同一处查看相关业务记录，并处理需要跟进的事项。

#### 闲置周边交易

当用户希望转让闲置周边时，可以通过 C2C 挂售入口发布商品信息。交易围绕买卖双方、藏品和订单展开，订单用于追踪交易状态及相关信息。后台可以查看订单管理页面，按业务需要核对记录。演示时可以从一个藏品的展示页开始，再观察挂售条目和订单详情如何分别呈现收藏资料与交易信息。

#### 小程序与后台设计

小程序按移动端使用方式组织首页、收藏展示和其他业务入口，页面以纵向浏览为主。后台设有工作台和侧边菜单，管理员可在用户、内容、分类与订单等页面之间切换。前后台承担的工作不同，同一个项目里既能看到面向收藏者的界面，也能看到运营人员需要处理的状态和数据。

案例前端包含微信小程序和 Vue 管理端，业务数据的设计使用 MySQL。藏品、用户、分类和订单可以按不同用途查询，前端把列表、详情和操作入口呈现给相应角色。阅读案例时，可重点看一件藏品是如何从个人收藏记录进入分享场景的，以及挂售后如何在订单管理模块里得到跟踪。

#### 看图顺序

可以先从系统首页辨认入口，继续浏览收藏与社区相关的页面，再切换到管理端，查看工作台、用户管理和订单管理。最后把管理端记录与前台操作对应起来，理解收藏资料与交易状态各自记录在哪里。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/01.jpg)
[![系统界面4](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/02.jpg)

[![系统界面5](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/03.jpg)
[![系统界面6](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/04.jpg)

[![系统界面6](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/05.jpg)
[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/06.jpg)

[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/07.jpg)
[![演示视频 00:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-256/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-256」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
