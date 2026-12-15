# 制造企业质量异常与纠正措施管理系统

**项目编号** `007`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 007，制造企业质量异常与纠正措施管理系统」。具体材料以回复为准。

## 项目简介

系统面向制造企业的来料、过程和出货质量异常，实现问题登记、临时遏制、责任分派、原因分析、纠正措施、效果验证和知识归档。不接入生产线硬件，通过人工录入批次与检测数据完成业务。

#### 适用角色

- **检验员**　上报异常、录入批次、不良数量、检测结果和照片。
- **质量工程师**　判定级别、制定遏制措施、组织原因分析和验证效果。
- **责任部门处理人**　提交原因、纠正与预防措施、完成凭证。
- **质量经理**　审批重大异常、确认关闭、维护标准并查看报表。

#### 核心功能

**基础数据与异常登记**

管理产品、物料、工序、生产线、不良类型、检验标准和责任部门。异常单记录来源、批次、抽检数、不良数、不良率、现象、发现位置和证据。按影响范围、不良率和安全性判定一般、严重、重大级别。支持关联同批次、历史同类问题和客户投诉编号。

**遏制与原因分析**

质量工程师填写停线、隔离、全检、返工或通知客户等临时措施。为每项措施设置责任人和期限，措施完成后上传证据。原因分析支持人、机、料、法、环、测分类和“五个为什么”文本记录。原因提交后由质量工程师审核，驳回时记录具体意见。

**纠正措施与效果验证**

纠正措施包含动作、责任人、计划完成日期、验证方式和预防再发说明。所有措施完成后进入验证，记录复检批次、样本数、不良率和结论。验证不通过时重新打开并要求新措施。通过后由质量经理关闭。关闭案例可发布到质量知识库，按产品、工序和不良类型检索。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

异常登记时按产品、工序、缺陷类型、现象标签和原因分类检索历史案例，计算标签重合度并推荐已验证有效的措施。该功能使用结构化标签匹配，不做图片识别或大模型调用。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

- **验证复盘页**　单独呈现“结构化相似缺陷案例推荐”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **异常**　待判定→遏制中→分析中→措施中→待验证→已关闭。
- 重大异常必须质量经理审批，未完成遏制措施不得进入原因审核。
- 关闭后不允许修改原数据，重新发生时新建异常并关联旧单。
- 每个阶段的实际完成时间用于计算响应与闭环时长。

- **主流程**　异常登记→临时处置→原因分析→措施制定→执行验证→关闭。

#### 系统设计

**技术要求**

支持检验报告、现场图片、分析附件和验证凭证上传。使用定时任务计算处理时限和逾期预警，无需外部消息中间件。

#### 可演示的业务场景

**统计与验收**

图表展示不良类型 Pareto、月度异常趋势、工序分布、部门逾期率、平均关闭时长和复发率。验收覆盖多级判定、逾期计算、原因驳回、多措施协同、验证失败重开、知识归档和数据权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/007/10.jpg)

### 功能要点

- 基础数据与异常登记

- 遏制与原因分析

- 纠正措施与效果验证

### 演示视频

原项目包含演示视频。联系时发送「领取项目 007」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
