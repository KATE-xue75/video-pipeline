# 🎬 零预算 AI 科普视频生产线

> 从选题到出片，全程免费工具链。古罗马历史、人类简史、知识科普——已验证可复用。

---

## 一句话

**想法进来 → MP4 出去。** 脚本 → TTS 语音 → AI/实景图片 → FFmpeg 合成 → 字幕烧录，一条龙。

---

## 工具链（全部免费）

| 环节 | 工具 | 说明 |
|------|------|------|
| 脚本 | DeepSeek / Claude | 根据选题生成逐句脚本 |
| 语音 | edge-tts | 微软免费 TTS，中文用云健（`zh-CN-YunjianNeural`） |
| 图片 | Pollinations.ai / LoremFlickr / PIL | AI 生图 / 免费图库 / 代码绘图 |
| 合成 | FFmpeg | concat + 字幕烧录 |
| 字幕 | ffprobe + SRT | 从音频时长精确对齐 |

---

## 五步流程

### 1. 选题 → 脚本

```
一句一行，不要空行。
40-50 句 ≈ 3-5 分钟视频。
结构：Hook → 正文 → CTA
```

### 2. TTS 语音

```bash
# 逐句生成独立 MP3（中文男声）
i=0
while IFS= read -r line; do
    edge-tts --voice zh-CN-YunjianNeural --rate=-10% \
      --text "$line" --write-media "audio/audio_$(printf '%02d' $i).mp3"
    sleep 1.5
    ((i++))
done < script.txt
```

### 3. 图片

三种免费方案，按需选用：

| 方案 | 适用 | 命令 |
|------|------|------|
| **Pollinations** | 氛围图、概念图 | `curl "https://image.pollinations.ai/prompt/{prompt}?width=1920&height=1080&nologo=true"` |
| **LoremFlickr** | 实景摄影 | `curl "https://loremflickr.com/1920/1080/{tags}"` |
| **PIL 卡片** | 文字卡、章节导航 | Python PIL 本地渲染 |

### 4. 合成

```python
# 逐段生成 clip（图片 + 音频 → MP4）
for i in range(total):
    subprocess.run(['ffmpeg', '-y',
        '-loop', '1', '-i', f'images/img_{i:02d}.jpg',
        '-i', f'audio/audio_{i:02d}.mp3',
        '-vf', 'scale=1920:1080',
        '-c:v', 'libx264', '-pix_fmt', 'yuv420p',
        '-c:a', 'aac', '-b:a', '128k',
        '-shortest', f'clips/clip_{i:02d}.mp4'])

# Concat 所有 clip
# 写 concat.txt → ffmpeg -f concat -i concat.txt -c copy output.mp4
```

### 5. 字幕

```python
# 从音频提取时长 → 生成 SRT → 烧录到视频
ffmpeg -y -i output.mp4 \
  -vf "subtitles=subs.srt:force_style='FontSize=18,FontName=Microsoft YaHei'" \
  -c:a copy final.mp4
```

---

## 常踩的坑

| # | 坑 | 解法 |
|---|-----|------|
| 1 | AI 生图的手必假 | 构图不拍人，只拍物。用 `extreme close-up` `no human no hand` |
| 2 | 暗调画面手机上看全黑 | PIL 后处理提亮 1.5-1.8x，目标亮度 > 70/255 |
| 3 | 中文字体渲染成方框 □ | SVG 用 `font-family="Microsoft YaHei, sans-serif"` |
| 4 | Pollinations 长 prompt 中心暗圆 | 精简到 ≤ 3 句核心描述 |
| 5 | concat 丢音频轨 | 所有 clip 统一 `-ar 44100 -pix_fmt yuv420p` |
| 6 | edge-tts `--rate` 参数失效 | 必须用 `=` 连接：`--rate=-10%`，空格会导致 0 字节输出 |
| 7 | 字幕最后一句被截断 | 合成后 `ffprobe` 验证时长 = 音频总时长 |
| 8 | 图片下载后文件名无后缀 | Pollinations 返回 JPEG，文件名必须加 `.jpg` |

---

## 项目目录

```
video-project/
├── script.txt           # 脚本（一句一行）
├── audio/               # 逐句 TTS
├── images/              # 图片素材
├── clips/               # 合成中间产物
├── subs.srt             # 字幕文件
├── concat.txt           # FFmpeg concat 列表
├── synth.py             # 一键合成脚本
└── output.mp4           # 最终交付
```

---

## B站封面制作

- 尺寸：1146 × 717（B站标准）
- 底图：视频截图（禁用纯色背景）
- 文字：SimHei 黑体，白字金边+投影
- 禁止：副标题、标签、正文堆叠（会被播放按钮遮挡）

---

## 已验证案例

- 古罗马帝国的辉煌（6 集历史科普系列）
- 人类简史（英文纪录片，Sapiens 风格）
- Naval 知识视频（中文读书笔记解说）

---

## 环境要求

- FFmpeg（`apt install ffmpeg`）
- Python 3.9+ + PIL + edge-tts（`pip install edge-tts Pillow numpy`）
- 中文字体：微软雅黑（WSL 路径 `~/.local/share/fonts/msyh.ttc`）
