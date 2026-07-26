## 文档用途
将录屏短片批量导出有序PNG图片，用于引擎主菜单动态背景素材，适配引擎配置默认参数：15FPS、分辨率1280×720、四位数帧命名`bg_0001.png`。
适用系统：Fedora Linux（已安装RPM Fusion完整版FFmpeg）

## 前置条件 / Prerequisite
### 中文
1. 已配置RPM Fusion软件源
2. 已替换完整版FFmpeg：`sudo dnf swap ffmpeg-free ffmpeg --allowerasing`
3. 待处理视频文件（推荐自制游戏录屏，MP4/MKV格式均可）
### English
1. RPM Fusion repository configured
2. Full FFmpeg installed via `sudo dnf swap ffmpeg-free ffmpeg --allowerasing`
3. Source video file (self-recorded gameplay video recommended, MP4/MKV supported)

## 一、基础操作：完整导出整段视频（无时长限制，推荐）
### 中文说明
视频全部画面导出，不裁剪、不限时长，视频原始多长就生成对应数量帧图片
1. 在视频同级目录创建帧存放文件夹
```bash
mkdir -p bg_frames
```
2. 完整转码命令：固定15帧、1280×720分辨率、PNG最高无损压缩
```bash
ffmpeg -i 输入视频.mp4 -vf fps=15,scale=1280:720 -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```
3. 参数释义
- `-i 输入视频.mp4`：源视频文件路径
- `fps=15`：每秒输出15张画面，与引擎默认`target_fps=15`匹配
- `scale=1280:720`：统一素材分辨率，不超出引擎`max_resolution`限制
- `-compression_level 9`：PNG无损最高压缩，减小文件体积
- `bg_%d.png`：帧文件命名规则，引擎可自动读取

### English Instructions
1. Create directory for frame images
```bash
mkdir -p bg_frames
```
2. Full conversion command (export entire video, no time limit)
```bash
ffmpeg -i input_video.mp4 -vf fps=15,scale=1280:720 -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```
3. Parameter explanation
- `-i input_video.mp4`: Path of source video
- `fps=15`: Export 15 frames per second, match engine default `target_fps=15`
- `scale=1280:720`: Standard resolution limit consistent with engine config `max_resolution`
- `-compression_level 9`: Max lossless compression for PNG to reduce file size
- `bg_%d.png`: Naming rule for frame files, 4-digit serial number recognized by game engine

## 二、进阶1：仅截取前10秒视频（按需使用）
### 中文
引擎配置存在`max_cycle_duration = 10`，加载时会自动忽略超过10秒时长的帧；
如果你的视频很长，只想保留前10秒素材、减少图片数量，才使用这条截取命令。
```bash
ffmpeg -i 输入视频.mp4 -ss 00:00:00 -t 10 -vf fps=15,scale=1280:720 -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```
- `-t 10`：限制仅截取前10秒画面

### English
The engine config has `max_cycle_duration = 10`, frames exceeding 10 seconds will be skipped during loading.
Use this command only if you want to cut long videos to 10 seconds to reduce file count.
```bash
ffmpeg -i input_video.mp4 -ss 00:00:00 -t 10 -vf fps=15,scale=1280:720 -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```
- `-t 10`: Limit output to first 10 seconds of video

## 三、进阶2：防止画面拉伸变形（自动补黑边）
### 中文
原视频比例和16:9不匹配时，自动等比例缩放，空白区域填充深色背景，无拉伸；完整导出全片，无时长截断。
```bash
ffmpeg -i 输入视频.mp4 -vf fps=15,scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:-1:-1:color=#10101a -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```
### English
Prevent image stretching for videos with non-16:9 aspect ratio, add dark padding bars automatically, export full video without time cut.
```bash
ffmpeg -i input_video.mp4 -vf fps=15,scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:-1:-1:color=#10101a -compression_level 9 -start_number 0 bg_frames/bg_%d.png
```

## 四、辅助命令：查看视频原始参数
### 中文
查看视频原生分辨率、帧率、编码格式，自定义参数时参考：
```bash
ffmpeg -i 输入视频.mp4
```
### English
Check original video resolution, frame rate and codec for custom adjustment:
```bash
ffmpeg -i input_video.mp4
```

## 五、素材导入游戏规则 / Import Rules
### 中文
1. 将`bg_frames`内全部PNG文件复制至游戏资源目录：`textures/@core/main_menu_bg_frames/`
2. 模组作者：放入模组`resource_override/textures/@core/main_menu_bg_frames/`即可覆盖原版背景
3. 播放帧率、分辨率上限等参数修改：打开游戏本地TOML配置文件调整`[main_menu_background]`下属性，模组无法修改播放参数
4. 引擎内置限制说明：配置项`max_cycle_duration = 10`仅作用于**运行加载阶段**，不会限制FFmpeg导出行为；哪怕你导出超过10秒的帧，游戏启动时只会读取前10秒对应画面。

### English
1. Copy all PNG files inside `bg_frames` to game resource path: `textures/@core/main_menu_bg_frames/`
2. Mod creator: Place frames under `resource_override/textures/@core/main_menu_bg_frames/` to replace default background
3. Playback parameters (fps, max resolution etc.) can only be modified in local player config TOML under `[main_menu_background]`, mods cannot override playback settings
4. Engine limit note: `max_cycle_duration = 10` only takes effect during game runtime loading. FFmpeg can export full-length frames freely, but the game will ignore frames beyond 10 seconds when rendering background animation.

## 六、常见问题 / FAQ
### 中文
1. 文件名含空格：给视频路径加双引号，例：`"我的游戏录屏.mp4"`
2. 导出图片体积过大：确认参数`-compression_level 9`已添加
3. FFmpeg提示编码缺失：确认已执行`dnf swap ffmpeg-free ffmpeg --allowerasing`安装完整版
4. 视频导出很长，但游戏只播放一小段：属于引擎`max_cycle_duration`加载限制，不是FFmpeg裁剪导致。
### English
1. Video filename with spaces: Wrap path with double quotes, e.g. `"My Game Record.mp4"`
2. Huge PNG file size: Ensure parameter `-compression_level 9` exists in command
3. Missing codec error: Reinstall full FFmpeg via `sudo dnf swap ffmpeg-free ffmpeg --allowerasing`
4. Full video exported but game only plays short clip: Caused by engine `max_cycle_duration` loading limit, not FFmpeg cutting video.