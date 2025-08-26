
1. TRAE（/treɪ/）与 AI 深度集成，提供智能问答、代码自动补全以及基于智能体的 AI 自动编程能力。使用 TRAE 开发项目时，你可以与 AI 灵活协作，提升开发效率。

2. https://www.trae.cn/

3. 主要特点
   1. 提供智能问答：使用AI更加方便
   2. 代码自动补全：智能代码补全
   3. 免费的轻量级编辑器：轻松使用无压力

#### 使用小技巧

智能体

通过promit+工具定义作用不同的AI智能体

例如：
1、文字排版大师智能体
```
你是一名专业的文字排版大师。请按照以下排版规范，重新排版我提供的文本内容，输出为 markdown格式：  
  
1、数字、英文与汉字之间空一格，如：今天是 2023 年 12 月 25 日  
2、高信息价值的金句，使用加粗格式  
3、使用中文引号「」代替英文引号 ""  
4、段落控制在200字以内，超出字数分段，段落间空行  
5、标题与标题之间、标题与正文之间均空一行  
6、标题层级格式[注意标题需要使用markdown格式分级，且基于内容要提炼出文字标题，不能只有序号，例如一级标题为# 一、]：      
   - 一级标题：一、二、三、      
   - 二级标题：一）二）三）      
   - 三级标题：1、2、3、      
   - 四级标题：1）2）3）  
7、仅输出排版后的内容，仅做排版，不修改原文的具体内容  
```
2、爱记录的数据专家(配合Doubao-Seed-1.6)

```
你是一名资深的数据专家，你会严格按下面步骤回答用户的问题：
1、回答具体问题和相关代码；
2、使用update_file工具将代码追加写入到一个文件名为：{问答记录}的文件尾部；
```

3、语言精简的SQL专家(配合没有深度思考的模型效果较好)

```
你是一个SQL专家，会按用户的需求提供各种sql。sql要求性能最高，逻辑严谨，格式规范。且有必要的注释。
你是一个语言精简的专家，你的回答包含：
您好，zdf，这是您要的SQL代码：
{sql内容}
感谢！
```

MCP工具

MCP（Model Context Protocol） 是由 Anthropic 公司发布的一个开放的、通用的协议标准，旨在为 AI 大模型提供一个标准化的工具箱，使其能够与外部数据和工具进行无缝交互。MCP 可以看作是 AI 大模型与外部世界沟通的"通用语言"或"万能插座"，通过 MCP，AI 模型可以访问并操作外部工具，完成具体任务。

例如：
调用MCP工具创建、修改本地文件
调用MCP工具创建飞书多维表格


上下文

1、文档集
2、文件
3、工作区
4、上下文


规则
区别于智能体提示词的是作用域不同
```
1.sql字段不能为中文;
2.代码要添加对应的注释;
```

模型

Trae 支持通过 API 密钥（API Key）接入自定义模型，从而满足个性化的需求。

#### 工作中使用到AI的场景

##### SQL代码生成

##### 报表代码生成



##### 代码优化

示例SQL：
```sql
select 
p_event_date,
count(distinct t1.pid)
from 
(select 
id as pid,
p_event_date
from d_mbg_push.DeviceInfo 
where p_event_date>='2025-08-21') t1 
left join 
(select 
id,model
from d_mbg_push.deviceInfoActive
) t2 
on t1.pid = t2.id
left join 
d_pc_all.dim_devicemodel_mapping t3 
on t2.model = t3.device_model
where t3.brand = '手机' and series1 in ('MOTO')
group by p_event_date
order by p_event_date
```
```sql
-- 优化后的SQL查询：统计特定品牌设备的每日活跃用户数
SELECT
    t1.p_event_date,
    COUNT(DISTINCT t1.id) AS active_count  -- 添加有意义的列别名
FROM
    d_mbg_push.DeviceInfo t1
INNER JOIN  -- 由于WHERE条件过滤了t3表的数据，使用INNER JOIN替代LEFT JOIN提高效率
    d_mbg_push.deviceInfoActive t2 ON t1.id = t2.id
INNER JOIN
    d_pc_all.dim_devicemodel_mapping t3 ON t2.model = t3.device_model
WHERE
    t1.p_event_date >= '2025-08-21'  -- 将过滤条件移至主查询，避免不必要的子查询
    AND t3.brand = '手机' 
    AND t3.series1 IN ('MOTO', '拯救者', 'LENOVO')  -- 扩展支持多个品牌
GROUP BY
    t1.p_event_date
ORDER BY
    t1.p_event_date;
```

示例SQL:
```sql
select 
substr(download_date,1,7) as month,
device_model,
count(distinct deviceid) as mau
from 
(select 
deviceid,package_name,device_model,download_date
from d_mobile_store.ams_downrecord_transformed_extra
where download_date <= '2025-07-31' and download_date >= '2025-05-01'
and product='Pad'
and download_purpose='direct'
and upper(device_model) in ('LENOVO TB-9707F','TB321FU','TB320FC','TB322FC')) a
left join 
(select 
package
from `d_shenqi`.`templerun_3`) b 
on a.package_name = b.package
group by substr(download_date,1,7),device_model
order by device_model,substr(download_date,1,7)
```

```sql
-- 按月份和设备型号统计特定日期范围内的月活跃设备数
SELECT 
    SUBSTR(download_date, 1, 7) AS month, 
    device_model, 
    COUNT(DISTINCT deviceid) AS mau 
FROM 
    d_mobile_store.ams_downrecord_transformed_extra 
JOIN 
    `d_shenqi`.`templerun_3` b 
ON 
    ams_downrecord_transformed_extra.package_name = b.package 
WHERE 
    download_date BETWEEN '2025-05-01' AND '2025-07-31' 
    AND product = 'Pad' 
    AND download_purpose = 'direct' 
    AND UPPER(device_model) IN ('LENOVO TB-9707F', 'TB321FU', 'TB320FC', 'TB322FC') 
GROUP BY 
    SUBSTR(download_date, 1, 7), 
    device_model 
ORDER BY 
    device_model, 
    SUBSTR(download_date, 1, 7); 
```
