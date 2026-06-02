# 驾驶疲劳状态识别数据集（3000 张图片已划分、已标注）| 目标检测

> 面向智能驾驶疲劳监测的目标检测数据集，聚焦驾驶员眼睛与嘴部状态，共 3000 张图片，YOLO 格式标注，开箱即用于 YOLOv5/YOLOv8 等模型训练。

## 数据集下载

> 链接：<https://pan.baidu.com/s/1F27AXENPwYpHvu1JMbIdiw?pwd=dvmt>
>
> 提取码：`dvmt`（复制后打开百度网盘 App 操作更方便）

## 效果展示

![驾驶疲劳检测效果图](https://i-blog.csdnimg.cn/direct/b11e2320f93a4c818dda4dda5c3a4a4c.png)

## 数据集概述

| 项目 | 内容 |
| --- | --- |
| 图片总数 | 3000 张 |
| 标注格式 | YOLO 格式（.txt） |
| 数据划分 | train / val |
| 类别数量 | 4 类 |

## 类别说明

- `closed_eye`（闭眼）—— 疲劳或困倦
- `open_eye`（睁眼）—— 正常驾驶
- `closed_mouth`（闭嘴）—— 正常状态
- `open_mouth`（张嘴）—— 打哈欠

### data.yaml 示例

```yaml
path: /your_dataset_path
train: images/train
val: images/val

nc: 4
names: ["closed_eye","closed_mouth","open_eye","open_mouth"]
```

## 数据特点

- 四类目标分布均衡，训练稳定
- 来源于驾驶场景模拟与真实场景，分辨率较高
- 使用 LabelImg / Roboflow 标准化标注，矩形框精准定位眼睛与嘴部

## 适用场景

- 智能驾驶辅助系统（ADAS）
- 车载预警系统（闭眼 / 打哈欠提醒）
- 学术研究：疲劳检测、表情识别、多模态驾驶行为分析
- 深度学习模型训练（YOLO / Faster R-CNN / SSD）

## 结语

本数据集覆盖驾驶中常见眼部与嘴部状态，实用性与研究价值高，可快速搭建驾驶员疲劳检测模型，未来结合头部姿态、心率等多维数据可进一步提升准确性。
