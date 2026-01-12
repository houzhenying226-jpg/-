# 公司组织架构图

以下是使用 Mermaid 代码生成的组织架构图。你可以将此 Markdown 文件复制到支持 Mermaid 渲染的平台（如 GitHub、GitLab、Obsidian 或 Mermaid Live Editor）中查看。Mermaid 代码已嵌入代码块中，平台会自动渲染成图表。

```mermaid
graph TD
    %% 定义样式
    classDef executive fill:#1f77b4,stroke:#fff,stroke-width:2px,color:#fff;
    classDef manager fill:#ff7f0e,stroke:#fff,stroke-width:2px,color:#fff;
    classDef supervisor fill:#2ca02c,stroke:#fff,stroke-width:2px,color:#fff;
    classDef staff fill:#e1f5fe,stroke:#333,stroke-width:1px,color:#000;
    %% --- 决策层 ---
    CEO[<b>总裁办</b><br>侯振英 (James)<br>职责:战略制定,资源配置]:::executive
    %% --- 1. 职业装销售中心 (B2B) ---
    subgraph SalesCenter [<b>职业装销售中心 (B2B主战场)</b><br>职责:大客户开发,投标,回款]
        direction TB
        SalesDir[<b>销售总监</b><br>李红亮<br>职责:业绩统筹,战略承接]:::manager
        subgraph Sales_Regions [区域大区与团队]
            direction TB
            RegionVP1[<b>销售副总监(湖/湘)</b><br>李霞, 彭钟<br>职责:区域管理,指标达成]:::supervisor
            RegionMgr[<b>大区经理</b><br>张家桐, 袁立杰<br>王雪芹, 李睿, 唐巧玲<br>职责:区域攻坚,团队管理]:::supervisor
            SalesSup[<b>销售主管</b><br>张翎, 王学林<br>王维艳, 宋强(代)<br>职责:带队打单,客户维护]:::staff
            SalesRep[<b>大客户销售</b><br>贾鹏, 张京生, 贾世美<br>赵志国, 张军霞, 邢文超<br>左雅莲<br>职责:商机挖掘,拜访,回款]:::staff
            SalesSupport[<b>销售/客服助理</b><br>闫昊昊, 罗饶<br>陈慧莉, 薛彦<br>职责:标书辅助,订单录入]:::staff
        end
        SalesDir --> RegionVP1 & RegionMgr
        RegionVP1 & RegionMgr --> SalesSup
        SalesSup --> SalesRep
        SalesSup --> SalesSupport
    end
    %% --- 2. 商务中心 (供应链) ---
    subgraph BizCenter [<b>商务中心 (交付保障)</b><br>职责:供应链,采购,生产,质检]
        direction TB
        BizDir[<b>商务总监</b><br>侯玉娇<br>职责:供应链统筹,成本控制]:::manager
        Biz_Strat[<b>战略业务高级经理</b><br>芦淑云<br>职责:特殊项目统筹,铁三角]:::supervisor
        subgraph Biz_Ops [运营执行]
            Biz_Prod[<b>生产主管</b><br>胡燕春<br>职责:排产,外协管理,进度]:::staff
            Biz_Pur[<b>采购专员</b><br>代雪<br>职责:面辅料采购,供应商]:::staff
            Biz_Tech[<b>技术主管/量体</b><br>郭明, 王思兵<br>职责:VIP量体,质检,技术]:::staff
            Biz_Whouse[<b>库管/商务主管</b><br>林胜勤<br>职责:出入库,盘点,发货]:::staff
            Biz_Asst[<b>项目助理</b><br>刘楠<br>职责:单据制作,数据统计]:::staff
            Biz_Driver[<b>司机</b><br>邢伟<br>职责:物流配送]:::staff
        end
        BizDir --> Biz_Strat & Biz_Prod & Biz_Pur & Biz_Tech & Biz_Whouse & Biz_Asst & Biz_Driver
    end
    %% --- 3. 产品研发中心 ---
    subgraph RD_Center [<b>产品研发中心 (技术支持)</b><br>职责:研发,方案设计,BOM成本]
        direction TB
        RD_Mgr[<b>研发经理</b><br>张秀<br>职责:研发规划,跨部门协同]:::manager
        RD_Sup[<b>产品支持主管</b><br>刘单单<br>职责:方案统筹,售前支持]:::supervisor
        subgraph RD_Team [设计团队]
            RD_Des1[<b>研发设计师</b><br>杨营<br>职责:新品开发,外协开发]:::staff
            RD_Des2[<b>产品支持设计师</b><br>郭凤<br>职责:定制方案,成本初核]:::staff
            RD_Asst[<b>设计助理</b><br>胡琳<br>职责:样衣管理,辅助设计]:::staff
            RD_Sample[<b>样衣工</b><br>杨红玉<br>职责:样衣制作,快反维修]:::staff
        end
        RD_Mgr --> RD_Sup & RD_Des1 & RD_Sample
        RD_Sup --> RD_Des2 & RD_Asst
    end
    %% --- 4. 门店运营中心 (B2C) ---
    subgraph Store_Center [<b>门店运营中心 (B2C私域)</b><br>职责:门店销售,蔚来式服务]
        direction TB
        Store_Dir[<b>运营经理</b><br>张蕊<br>职责:多店统筹,业绩负责]:::manager
        subgraph Stores [门店团队]
            Store_Mgr[<b>店长/储备店长</b><br>周颖(津), 王霞(蓉)<br>职责:单店经营,团装开发]:::supervisor
            Store_Sales[<b>着装顾问</b><br>刘荣, 王芮, 王彦军<br>王蕊, 徐彰言<br>职责:接待销售,售后跟进]:::staff
            Store_Tech[<b>门店量体师</b><br>马强, 周培林, 陈志宏<br>刘华建, 苏欣<br>职责:量体数据采集,录入]:::staff
        end
        Store_Dir --> Store_Mgr
        Store_Mgr --> Store_Sales & Store_Tech
    end
    %% --- 5. 品牌营销中心 ---
    subgraph Brand_Center [<b>品牌营销中心 (流量引擎)</b><br>职责:获客,内容运营,品牌]
        direction TB
        Brand_Mgr[<b>平台运营经理</b><br>刘奥洋<br>职责:流量投放,ROI管控]:::manager
        Brand_Ops[<b>小红书运营</b><br>荆泊栋<br>职责:内容策划,账号运营]:::staff
        Brand_BD[<b>新媒体运营(网邀)</b><br>时睿悦, 陈静<br>职责:线索清洗,邀约到店]:::staff
        Brand_Visual[<b>摄影师</b><br>刘伟<br>职责:视觉拍摄,素材库]:::staff
        Brand_Mgr --> Brand_Ops & Brand_BD & Brand_Visual
    end
    %% --- 6. 财务中心 ---
    subgraph Fin_Center [<b>财务中心 (资金风控)</b><br>职责:核算,资金,回款管理]
        direction TB
        Fin_Mgr[<b>财务经理</b><br>晁瑞岩<br>职责:财务统筹,预算,风控]:::manager
        Fin_Tax[<b>税务会计</b><br>孙方方<br>职责:税务,应收,订单审核]:::staff
        Fin_Cash[<b>出纳</b><br>唐蜀燕<br>职责:资金收付,日记账]:::staff
        Fin_Mgr --> Fin_Tax & Fin_Cash
    end
    %% --- 7. 人力行政中心 ---
    subgraph HR_Center [<b>人力行政中心 (组织保障)</b><br>职责:HR,行政,IT,文化]
        direction TB
        HR_Mgr[<b>经理</b><br>师毅<br>职责:HR统筹,薪酬,行政]:::manager
        HR_BP[<b>HRBP主管/专员</b><br>丁彩云(主管)<br>陆寅, 张秘<br>职责:招聘,绩效,员工关系]:::staff
        HR_Admin[<b>行政专员</b><br>梁家铭<br>职责:资产,印章,后勤]:::staff
        HR_IT[<b>网络管理员</b><br>张伟东<br>职责:系统维护,AI应用]:::staff
        HR_Mgr --> HR_BP & HR_Admin & HR_IT
    end
    %% --- 连线关系 ---
    CEO --> SalesDir & BizDir & RD_Mgr & Store_Dir & Brand_Mgr & Fin_Mgr & HR_Mgr# -
优秀
