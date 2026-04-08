# Video Editor Agent Skill

> AI-powered video editing and content creation

## 功能

- **智能剪辑** - 自动识别精彩片段
- **字幕生成** - 自动生成时间轴字幕
- **配音合成** - TTS文字转语音
- **视频摘要** - 长视频精华提取
- **风格迁移** - 视频滤镜、特效

## 使用场景

```
用户: 帮我把这个1小时的视频剪辑成3分钟的精华版
Agent: [调用video-editor skill分析视频，提取精彩片段]
```

## 工具函数

### `auto_edit(video_path, target_duration, style='highlight')`

智能剪辑。

### `generate_subtitles(video_path, language='zh')`

字幕生成。

### `add_voiceover(video_path, text, voice='female')`

配音合成。

### `summarize_video(video_path)`

视频摘要。

## 配置

```json
{
    "editing": {
        "ffmpeg_path": "ffmpeg",
        "temp_dir": "./temp"
    },
    "tts": {
        "provider": "azure",
        "voices": {
            "male": "zh-CN-XiaoxiaoNeural",
            "female": "zh-CN-XiaoyiNeural"
        }
    }
}
```

## 安装

```bash
clawhub install SKY-lv/video-editor
```

## License

MIT
