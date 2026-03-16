# TensorLab Vision Skills

使用 TensorsLab 的 AI 模型生成和编辑多媒体内容。

## 功能范围

### 图像生成
- 从文本描述生成图像（Text-to-Image）
- 基于参考图像生成新图像（Image-to-Image）

### 图像编辑
- 头像生成（Avatar Generation）
- 水印去除（Watermark Removal）
- 物体擦除（Object Erasure）
- 人脸替换（Face Replacement）
- 通用图像编辑（General Image Editing）

### 视频生成
- 从文本描述生成视频（Text-to-Video）
- 从静态图像生成视频（Image-to-Video）
- 支持多种宽高比和时长配置

## 使用场景

当用户需要以下功能时使用此技能：
- 生成产品宣传图像
- 创建营销素材
- 编辑和优化现有图像
- 生成短视频内容
- 人脸替换和美化
- 去除图像水印或不需要的物体

## 环境要求

需要配置环境变量：
```bash
export TENSORSLAB_API_KEY=your_api_key_here
```

## 工具调用

此技能提供以下工具：
- `tensorslab-image`: 图像生成和编辑
- `tensorslab-video`: 视频生成

## 注意事项

- 视频生成通常需要几分钟时间，请耐心等待
- 建议提供清晰具体的提示词以获得更好效果
- 支持自动提示词优化功能
