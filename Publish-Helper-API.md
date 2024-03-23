---
title: Publish Helper API
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
code_clipboard: true
highlight_theme: darkula
headingLevel: 2
generator: "@tarslib/widdershins v4.0.22"

---

# Publish Helper API

Base URLs:

* <a href="127.0.0.1:5372">开发环境: 127.0.0.1:5372</a>

# Authentication

# api

## GET 获取MediaInfo

GET /api/getMediaInfo

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 否 |文件夹路径|

> 返回示例

> 成功

```json
{
  "data": {
    "mediaInfo": "General\nComplete name                       : 1.mp4\nFormat                              : MPEG-4\nFormat profile                      : Base Media\nCodec ID                            : isom (isom/iso2/avc1/mp41)\nFile size                           : 10.5 MiB\nDuration                            : 1 min 29 s\nOverall bit rate                    : 983 kb/s\nFrame rate                          : 25.000 FPS\nWriting application                 : Lavf58.12.100\n\nVideo\nID                                  : 1\nFormat                              : AVC\nFormat/Info                         : Advanced Video Codec\nFormat profile                      : High@L5\nFormat settings                     : CABAC / 6 Ref Frames\nFormat settings, CABAC              : Yes\nFormat settings, Reference frames   : 6 frames\nCodec ID                            : avc1\nCodec ID / Info                     : Advanced Video Coding\nDuration                            : 1 min 29 s\nBit rate                            : 916 kb/s\nWidth                               : 1 080 pixels\nHeight                              : 1 920 pixels\nDisplay aspect ratio                : 0.562\nFrame rate mode                     : Constant\nFrame rate                          : 25.000 FPS\nColor space                         : YUV\nChroma subsampling                  : 4:2:0\nBit depth                           : 8 bits\nScan type                           : Progressive\nBits/(Pixel*Frame)                  : 0.018\nStream size                         : 9.73 MiB (93%)\nCodec configuration box             : avcC\n\nAudio #1\nID                                  : 2\nFormat                              : AAC LC SBR\nFormat/Info                         : Advanced Audio Codec Low Complexity with Spectral Band Replication\nCommercial name                     : HE-AAC\nCodec ID                            : mp4a-40-2\nDuration                            : 1 min 29 s\nBit rate mode                       : Constant\nBit rate                            : 62.8 kb/s\nChannel(s)                          : 2 channels\nChannel layout                      : L R\nSampling rate                       : 44.1 kHz\nFrame rate                          : 21.533 FPS (2048 SPF)\nCompression mode                    : Lossy\nStream size                         : 684 KiB (6%)\nDefault                             : Yes\nAlternate group                     : 1\n\nCreated by Publish Helper",
    "videoPath": "D:/video/1.mp4"
  },
  "message": "操作成功。",
  "success": true
}
```

```json
{
  "data": {
    "mediaInfo": "General\nComplete name                       : 1.mp4\nFormat                              : MPEG-4\nFormat profile                      : Base Media\nCodec ID                            : isom (isom/iso2/avc1/mp41)\nFile size                           : 10.5 MiB\nDuration                            : 1 min 29 s\nOverall bit rate                    : 983 kb/s\nFrame rate                          : 25.000 FPS\nWriting application                 : Lavf58.12.100\n\nVideo\nID                                  : 1\nFormat                              : AVC\nFormat/Info                         : Advanced Video Codec\nFormat profile                      : High@L5\nFormat settings                     : CABAC / 6 Ref Frames\nFormat settings, CABAC              : Yes\nFormat settings, Reference frames   : 6 frames\nCodec ID                            : avc1\nCodec ID / Info                     : Advanced Video Coding\nDuration                            : 1 min 29 s\nBit rate                            : 916 kb/s\nWidth                               : 1 080 pixels\nHeight                              : 1 920 pixels\nDisplay aspect ratio                : 0.562\nFrame rate mode                     : Constant\nFrame rate                          : 25.000 FPS\nColor space                         : YUV\nChroma subsampling                  : 4:2:0\nBit depth                           : 8 bits\nScan type                           : Progressive\nBits/(Pixel*Frame)                  : 0.018\nStream size                         : 9.73 MiB (93%)\nCodec configuration box             : avcC\n\nAudio #1\nID                                  : 2\nFormat                              : AAC LC SBR\nFormat/Info                         : Advanced Audio Codec Low Complexity with Spectral Band Replication\nCommercial name                     : HE-AAC\nCodec ID                            : mp4a-40-2\nDuration                            : 1 min 29 s\nBit rate mode                       : Constant\nBit rate                            : 62.8 kb/s\nChannel(s)                          : 2 channels\nChannel layout                      : L R\nSampling rate                       : 44.1 kHz\nFrame rate                          : 21.533 FPS (2048 SPF)\nCompression mode                    : Lossy\nStream size                         : 684 KiB (6%)\nDefault                             : Yes\nAlternate group                     : 1\n\nCreated by Publish Helper",
    "videoPath": "D:/video/1.mp4"
  },
  "message": "操作成功。",
  "success": true
}
```

```json
{
  "data": {
    "mediaInfo": "",
    "videoPath": ""
  },
  "message": "获取视频路径失败，您输入的路径错误。",
  "success": true
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» data|object|true|none|数据|包含返回数据|
|»» videoPath|string|true|none|视频文件路径|获取MediaInfo的文件路径|
|»» mediaInfo|string|true|none|MediaInfo|MediaInfo具体值|
|» message|string|true|none|提示信息|用于返回提示信息|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

## GET 获取截图

GET /api/getScreenshot

用于对视频进行截图，返回存储在本地的地址。（如果不带存储路径、数量、起止时间、复杂度等信息，则自动从后台读取）

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |视频路径（也可以是上级文件夹）|
|screenshotPath|query|string| 否 |图片储存路径（文件夹）|
|screenshotNumber|query|string| 否 |获取的图片数量（0-5）|
|screenshotThreshold|query|string| 否 |关键帧复杂度（不建议大于50）|
|screenshotStartPercentage|query|string| 否 |截图开始位置的百分比（小数表示）|
|screenshotEndPercentage|query|string| 否 |截图结束位置的百分比（小数表示）|
|screenshotMinInterval|query|string| 否 |最小帧间隔百分比（小数表示）|

> 返回示例

> 成功

```json
{
  "data": {
    "screenshotNumber": "3",
    "screenshotPath": "D:/pic/20240323-001344-195276.png\nD:/pic/20240323-001344-983102.png\nD:/pic/20240323-001344-710364.png\n"
  },
  "message": "获取截图成功。",
  "success": true
}
```

```json
{
  "data": {
    "screenshotNumber": "3",
    "screenshotPath": "D:/pic/20240323-001406-487306.png\nD:/pic/20240323-001406-519467.png\nD:/pic/20240323-001407-681079.png\n"
  },
  "message": "获取截图成功。",
  "success": true
}
```

```json
{
  "data": {
    "screenshotNumber": "0",
    "screenshotPath": ""
  },
  "message": "获取视频路径失败，您输入的路径错误。",
  "success": false
}
```

```json
{
  "data": {
    "screenshotNumber": "0",
    "screenshotPath": ""
  },
  "message": "一次获取的截图数量不能小于1张。",
  "success": false
}
```

```json
{
  "data": {
    "screenshotNumber": "0",
    "screenshotPath": ""
  },
  "message": "截图起始点和终止点不能小于0或大于1。",
  "success": false
}
```

```json
{
  "data": {
    "screenshotNumber": "0",
    "screenshotPath": ""
  },
  "message": "一次获取的截图数量不能大于5张。",
  "success": false
}
```

```json
{
  "data": {
    "screenshotNumber": "0",
    "screenshotPath": ""
  },
  "message": "截图起始点不能大于终止点。",
  "success": false
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» data|object|true|none|数据|包含返回数据|
|»» screenshotNumber|string|true|none|图片数量|实际获得的截图数量|
|»» screenshotPath|string|true|none|图片地址|实际获得的截图的地址，每个图片后加'\n'|
|» message|string|true|none|提示信息|用于返回提示信息|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

## GET 获取缩略图

GET /getThumbnails

> 返回示例

> 200 Response

```json
{}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

# 数据模型

