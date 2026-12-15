# 基于Python的商品房优选系统分析研究

**项目编号** `A-046`  
**技术栈** Python

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-046，基于Python的商品房优选系统分析研究」。具体材料以回复为准。

## 项目简介

通过网络爬虫（链家、贝壳等）抓取商品房公开数据，对数据清洗、建模与可视化分析，为购房者提供 房源筛选、对比、智能推荐 等服务，缓解信息过载和决策困难问题。同时为管理员提供后台管理能力（数据采集、内容运营、权限控制等）。

**功能范围覆盖**　房源数据爬取、多条件筛选排序、房源详情轮播、多房源对比、权重自定义推荐、收藏与评论。

#### 适用角色

- **普通用户**　浏览/搜索/筛选/对比/收藏房源、查看资讯、提交反馈、评论、维护个人信息。
- **管理员**　拥有全部后台菜单（房源、用户、公告、反馈、评论、采集、角色、菜单分配等）。
- **内容运营**　仅拥有公告、资讯、评论审核等部分菜单（用于演示动态菜单）。
- 用户登录后菜单根据角色动态获取。
- 展示 admin / operator / user 三种角色，编辑时通过 QListWidget 复选菜单完成"角色-菜单"分配。

#### 核心功能

**注册 / 登录**

- 用户名 + 密码登录。注册需用户名、密码、邮箱、手机号。
- **登录页 / 注册页需重新设计**　商业化风格、配色非紫橙，配主题背景图。

热门房源、最新资讯、区域均价图表（轮播 / 卡片）。

**房源浏览**

- **多条件筛选**　区域、价格区间、户型、面积区间、地铁距离、学区、平台。
- **排序**　价格、面积、性价比、更新时间。
- 房源卡片显示封面图（来自上传组件，非 URL）、标题、户型、面积、总价、单价、区域、地铁距离、学区。

**房源详情**

基本信息、配套设施、地理位置（含经纬度）。性价比指数、通勤便捷度（衍生指标）。

**房源对比**

选择 24 套对比，按属性表格化呈现。关键指标高亮（最低价、最大面积、最优性价比）。

**智能推荐**

用户可设置权重（价格、面积、地铁、学区）。系统根据归一化加权打分输出 Top N。

列表（含分页）。可移除。可跳转详情。

**反馈**

用户提交反馈（标题 + 内容 + 截图上传）。管理员可在后台回复 / 标记已处理。

房源详情页评论。管理员可在后台审核 / 删除。

**个人中心**

- 修改个人资料（昵称、邮箱、手机、性别、生日）。
- **上传头像**　上传后右上角头像同步更新。
- 我的收藏、我的评论、我的反馈。

房源总数、用户数、收藏数、反馈数 4 个指标卡。

**房源管理**

- **封面、相册图片**　图片上传组件（保存到 D 盘）。
- **字段**　平台、省份、城市、标题、总价、面积、户型、区域、绿化率、地铁距离、学区、配套、经纬度、更新时间。

**用户管理**

- **列表（分页 + 搜索**　用户名、手机号）。
- 启用 / 禁用、重置密码、分配角色。
- 支持按用户名/手机/角色三条件筛选。操作列含"编辑 / 启停 / 重置密码 / 删除"。列表展示 ID、用户名、昵称、邮箱、手机、性别、角色、状态、创建时间。

**菜单管理（前端隐藏入口）**

- **CRUD 菜单**　名称、路径、图标、父菜单、排序、是否隐藏。
- 在 "分配菜单" 弹窗中也隐藏 "菜单管理" 选项。

CRUD（分页 + 富文本 + 封面图上传）。

- **6 种图**　价格分布直方图、面积-价格散点图、区域均价柱状图、户型饼图、地铁距离箱线图、绿化率分布。

新增与编辑通过独立对话框完成，窗口大小固定、不可缩放，底部固定「确定 / 取消」两个按钮，确定时先做非空与格式校验，通过后写库并关闭。

#### 业务流程与规则

主窗口 MainWindow 采用 200px 宽固定侧边栏（#1a2c47 深蓝）+ 56px 顶栏 + QStackedWidget 内容区的经典后台布局。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-046/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
