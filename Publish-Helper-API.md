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

# API

## POST 上传图片到图床

POST /api/uploadPicture

用于上传本地图片到图床，您需要传入一个本地文件路径，在上传图片完毕后会返回bbcode格式的图片Url。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|picturePath|query|string| 是 |本地图片路径|
|pictureBedApiUrl|query|string| 否 |图床Api接口地址（如果为空，则自动从后台读取）|
|pictureBedApiToken|query|string| 否 |图床Api接口密钥（如果为空，则自动从后台读取）|

> 返回示例

> 200 Response

```json
{
  "data": {
    "code": "OK",
    "message": "string",
    "pictureUrl": "string"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» pictureUrl|string|true|none|图片Url|用于返回bbcode格式的图片Url|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|GENERAL_ERROR|

## GET 获取总集数信息

GET /api/getTotalEpisode

获取一个文件夹里的总集数信息，用于服务接口"/api/getNameFromTemplate"（全n集/第m-n集，取决于是否开始于第1集）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|folderPath|query|string| 是 |剧集所在文件夹|
|episodeStartNumber|query|string| 否 |起始集数，如果是从头开始就是1，不要补0|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "获取集数信息成功。",
    "totalEpisode": "第2-4集"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» totalEpisode|string|true|none|总集数信息|总集数（全n集/第m-n集，取决于是否开始于第1集）|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## POST 剧集批量重命名

POST /api/renameEpisode

用于给剧集（短剧）批量重命名，

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|folderPath|query|string| 是 |剧集所在文件夹，注意里面的文件需要按照文件名排序|
|newFileName|query|string| 是 |从/api/getNameFromTemplate获取的标准剧集文件名称，注意集数需要用@@代替|
|episodeStartNumber|query|string| 否 |起始集数，如果是从头开始就是1，不要补0|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "批量重命名成功。",
    "newFolderPath": "D:/video/三体.Three-Body.S01.2023.2160p.WEB-DL.HEVC.10bit.HDR10.60FPS.DDP.5.1-AGSVWEB"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» newFolderPath|string|true|none|新文件夹路径|重命名后的新路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取MediaInfo

GET /api/getMediaInfo

用于获取视频文件的MediaInfo信息，您可以输入一个视频文件路径或一个文件夹。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |文件夹路径|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "mediaInfo": "General\nComplete name                       : 1.mp4\nFormat                              : MPEG-4\nFormat profile                      : Base Media\nCodec ID                            : isom (isom/iso2/avc1/mp41)\nFile size                           : 10.5 MiB\nDuration                            : 1 min 29 s\nOverall bit rate                    : 983 kb/s\nFrame rate                          : 25.000 FPS\nWriting application                 : Lavf58.12.100\n\nVideo\nID                                  : 1\nFormat                              : AVC\nFormat/Info                         : Advanced Video Codec\nFormat profile                      : High@L5\nFormat settings                     : CABAC / 6 Ref Frames\nFormat settings, CABAC              : Yes\nFormat settings, Reference frames   : 6 frames\nCodec ID                            : avc1\nCodec ID / Info                     : Advanced Video Coding\nDuration                            : 1 min 29 s\nBit rate                            : 916 kb/s\nWidth                               : 1 080 pixels\nHeight                              : 1 920 pixels\nDisplay aspect ratio                : 0.562\nFrame rate mode                     : Constant\nFrame rate                          : 25.000 FPS\nColor space                         : YUV\nChroma subsampling                  : 4:2:0\nBit depth                           : 8 bits\nScan type                           : Progressive\nBits/(Pixel*Frame)                  : 0.018\nStream size                         : 9.73 MiB (93%)\nCodec configuration box             : avcC\n\nAudio #1\nID                                  : 2\nFormat                              : AAC LC SBR\nFormat/Info                         : Advanced Audio Codec Low Complexity with Spectral Band Replication\nCommercial name                     : HE-AAC\nCodec ID                            : mp4a-40-2\nDuration                            : 1 min 29 s\nBit rate mode                       : Constant\nBit rate                            : 62.8 kb/s\nChannel(s)                          : 2 channels\nChannel layout                      : L R\nSampling rate                       : 44.1 kHz\nFrame rate                          : 21.533 FPS (2048 SPF)\nCompression mode                    : Lossy\nStream size                         : 684 KiB (6%)\nDefault                             : Yes\nAlternate group                     : 1\n\nCreated by Publish Helper",
    "message": "获取MediaInfo成功。",
    "videoPath": "D:/video/1.mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "OK",
    "mediaInfo": "General\nComplete name                       : 1.mp4\nFormat                              : MPEG-4\nFormat profile                      : Base Media\nCodec ID                            : isom (isom/iso2/avc1/mp41)\nFile size                           : 10.5 MiB\nDuration                            : 1 min 29 s\nOverall bit rate                    : 983 kb/s\nFrame rate                          : 25.000 FPS\nWriting application                 : Lavf58.12.100\n\nVideo\nID                                  : 1\nFormat                              : AVC\nFormat/Info                         : Advanced Video Codec\nFormat profile                      : High@L5\nFormat settings                     : CABAC / 6 Ref Frames\nFormat settings, CABAC              : Yes\nFormat settings, Reference frames   : 6 frames\nCodec ID                            : avc1\nCodec ID / Info                     : Advanced Video Coding\nDuration                            : 1 min 29 s\nBit rate                            : 916 kb/s\nWidth                               : 1 080 pixels\nHeight                              : 1 920 pixels\nDisplay aspect ratio                : 0.562\nFrame rate mode                     : Constant\nFrame rate                          : 25.000 FPS\nColor space                         : YUV\nChroma subsampling                  : 4:2:0\nBit depth                           : 8 bits\nScan type                           : Progressive\nBits/(Pixel*Frame)                  : 0.018\nStream size                         : 9.73 MiB (93%)\nCodec configuration box             : avcC\n\nAudio #1\nID                                  : 2\nFormat                              : AAC LC SBR\nFormat/Info                         : Advanced Audio Codec Low Complexity with Spectral Band Replication\nCommercial name                     : HE-AAC\nCodec ID                            : mp4a-40-2\nDuration                            : 1 min 29 s\nBit rate mode                       : Constant\nBit rate                            : 62.8 kb/s\nChannel(s)                          : 2 channels\nChannel layout                      : L R\nSampling rate                       : 44.1 kHz\nFrame rate                          : 21.533 FPS (2048 SPF)\nCompression mode                    : Lossy\nStream size                         : 684 KiB (6%)\nDefault                             : Yes\nAlternate group                     : 1\n\nCreated by Publish Helper",
    "message": "获取MediaInfo成功。",
    "videoPath": "D:/video/1.mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "FILE_PATH_ERROR",
    "mediaInfo": "",
    "message": "获取视频路径失败，您提供的路径既不是文件也不是文件夹。。",
    "videoPath": ""
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» mediaInfo|string|true|none|MediaInfo|MediaInfo具体值|
|»» videoPath|string|true|none|视频文件路径|获取MediaInfo的文件路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取截图

GET /api/getScreenshot

用于对视频进行截图，返回图片存储在本地的地址。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |视频路径（也可以是上级文件夹）|
|screenshotStoragePath|query|string| 否 |图片储存路径（文件夹）（如果为空，则自动从后台读取）|
|screenshotNumber|query|string| 否 |获取的图片数量（0-5）（如果为空，则自动从后台读取）|
|screenshotThreshold|query|string| 否 |关键帧复杂度（不建议大于50）（如果为空，则自动从后台读取）|
|screenshotStartPercentage|query|string| 否 |截图开始位置的百分比（小数表示）（如果为空，则自动从后台读取）|
|screenshotEndPercentage|query|string| 否 |截图结束位置的百分比（小数表示）（如果为空，则自动从后台读取）|
|screenshotMinInterval|query|string| 否 |最小帧间隔百分比，默认0.01（小数表示）（如果为空，则自动从后台读取）|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "获取截图成功。",
    "screenshotNumber": "3",
    "screenshotPath": "D:/pic/20240327-013256-984627.png\nD:/pic/20240327-013256-206734.png\nD:/pic/20240327-013256-286574.png",
    "videoPath": "D:/video/1.mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "OK",
    "message": "获取截图成功。",
    "screenshotNumber": "3",
    "screenshotPath": "D:/pic/20240327-013316-893710.png\nD:/pic/20240327-013316-786913.png\nD:/pic/20240327-013316-765841.png",
    "videoPath": "D:/video/1 - 副本 (2).mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "FILE_PATH_ERROR",
    "message": "获取视频路径失败，您提供的路径既不是文件也不是文件夹。",
    "screenshotNumber": "0",
    "screenshotPath": "",
    "videoPath": ""
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "VALUE_RANGE_ERROR",
    "message": "一次获取的截图数量不能小于1张。",
    "screenshotNumber": "0",
    "screenshotPath": "",
    "videoPath": ""
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "VALUE_RANGE_ERROR",
    "message": "一次获取的截图数量不能大于5张。",
    "screenshotNumber": "0",
    "screenshotPath": "",
    "videoPath": ""
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "VALUE_RANGE_ERROR",
    "message": "截图起始点和终止点不能小于0或大于1。",
    "screenshotNumber": "0",
    "screenshotPath": "",
    "videoPath": ""
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "VALUE_RELATIONSHIP_ERROR",
    "message": "截图起始点不能大于终止点。",
    "screenshotNumber": "0",
    "screenshotPath": "",
    "videoPath": ""
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» screenshotNumber|string|true|none|图片数量|实际获得的截图数量|
|»» screenshotPath|string|true|none|图片路径|实际获得的截图的路径，每个图片后加'\n'|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取缩略图

GET /api/getThumbnail

用于对视频进行生成缩略图，返回图片存储在本地的地址。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |视频路径（也可以是上级文件夹）|
|screenshotStoragePath|query|string| 否 |图片储存路径（文件夹）（如果为空，则自动从后台读取）|
|thumbnailRows|query|string| 否 |缩略图横向数量（建议1-5）（如果为空，则自动从后台读取）|
|thumbnailCols|query|string| 否 |缩略图纵向数量（建议1-5）（如果为空，则自动从后台读取）|
|screenshotStartPercentage|query|string| 否 |截图开始位置的百分比（小数表示）（如果为空，则自动从后台读取）|
|screenshotEndPercentage|query|string| 否 |截图结束位置的百分比（小数表示）（如果为空，则自动从后台读取）|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "获取截图成功。",
    "thumbnailPath": "D:/pic/20240324-234946-502314.png",
    "videoPath": "D:/video/1.mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "VALUE_RANGE_ERROR",
    "message": "缩略图横向、纵向数量均需要大于0。",
    "thumbnailPath": "",
    "videoPath": ""
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» thumbnailPath|string|true|none|缩略图路径|获得的缩略图路径|
|»» videoPath|string|true|none|视频文件路径|获取缩略图的视频文件路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取视频关键参数

GET /api/getVideoInfo

用于获取视频文件的关键参数信息，您可以输入一个视频文件路径或一个文件夹，关键参数名称会通过`static/abbreviation.json`进行转译。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |视频路径（也可以是上级文件夹）|

> 返回示例

> 200 Response

```json
{
  "data": {
    "code": "OK",
    "message": "string",
    "videoPath": "string",
    "videoFormat": "string",
    "videoCodec": "string",
    "bitDepth": "string",
    "hdrFormat": "string",
    "frameRate": "string",
    "audioCodec": "string",
    "channels": "string"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» videoPath|string|true|none|视频文件路径|获取视频关键参数的文件路径|
|»» videoFormat|string|true|none|视频分辨率|none|
|»» videoCodec|string|true|none|视频编码格式|none|
|»» bitDepth|string|true|none|视频色深|none|
|»» hdrFormat|string|true|none|视频HDR格式|none|
|»» frameRate|string|true|none|视频帧率|none|
|»» audioCodec|string|true|none|音频编码格式|none|
|»» channels|string|true|none|声道数|none|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取PT-Gen简介

GET /api/getPtGenDescription

用于获取PT-Gen简介信息。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|resourceUrl|query|string| 是 |资源的豆瓣链接|
|ptGenApiUrl|query|string| 否 |PT-Gen接口地址（如果为空，则自动从后台读取）|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "description": "[img]https://img2.doubanio.com/view/photo/l_ratio_poster/public/p2886492021.jpg[/img]\n\n◎译　　名　Three-Body/三体(剧版)\n◎片　　名　三体\n◎年　　代　2023\n◎产　　地　中国大陆\n◎类　　别　剧情 / 科幻\n◎语　　言　汉语普通话,英语\n◎上映日期　2023-01-15(中国大陆)\n◎IMDb评分  7.6/10 from 4007 users\n◎IMDb链接  https://www.imdb.com/title/tt20242042/\n◎豆瓣评分　8.7/10 from 452800 users\n◎豆瓣链接　https://movie.douban.com/subject/26647087/\n◎集　　数　30\n◎片　　长　45分钟\n◎导　　演　杨磊 Lei Yang\n◎编　　剧　田良良 Liangliang Tian / 刘慈欣 Cixin Liu / 陈晨 Chen Chen / 孟扬 Asana / 胡晓曦 Xiaoxi Hu / 钱钰 Yu Qian\n◎主　　演　张鲁一 Luyi Zhang\n　　　　  　于和伟 Hewei Yu\n　　　　  　陈瑾 Jin Chen\n　　　　  　王子文 Ava Wang\n　　　　  　林永健 Yongjian Lin\n　　　　  　李小冉 Xiaoran Li\n　　　　  　王传君 Chuanjun Wang\n　　　　  　张帆 Fan Zhang\n　　　　  　白客 White. K\n　　　　  　涂松岩 Songyan Tu\n　　　　  　刘敏 Min Liu\n　　　　  　寇振海 Zhenhai Kou\n　　　　  　杨蓉 Rong Yang\n　　　　  　孔琳 Lin Kong\n　　　　  　张峻宁 Junning Zhang\n　　　　  　柯南·何裴 Kenan Heppe\n　　　　  　李则慧 Zehui Li\n　　　　  　赵健 Jian Zhao\n　　　　  　何杜娟 Dujuan He\n　　　　  　孔连顺 Lianshun Kong\n　　　　  　韩青 Qing Han\n　　　　  　黎明明 Mingming Li\n　　　　  　张铭恩 Ming&#39;en Zhang\n　　　　  　朱戬 Jian Zhu\n　　　　  　郭靖宇 Jingyu Guo\n　　　　  　江南 Zhi Yang\n　　　　  　蔡佳 Jia Cai\n　　　　  　胡杰 Jie Hu\n　　　　  　于洋 Yang Yu\n　　　　  　侯鸿亮 Hongliang Hou\n　　　　  　梁振华 Zhenhua Liang\n　　　　  　费振翔 Zhenxiang Fei\n　　　　  　高亚麟 Yalin Gao\n　　　　  　季晨 Chen Ji\n　　　　  　马东 Dong Ma\n　　　　  　唐家三少 Wei Zhang\n　　　　  　白一骢 Yicong Bai\n　　　　  　杨磊 Lei Yang\n　　　　  　贾士凯 Shikai Jia\n　　　　  　王薇 Wei Wang\n　　　　  　王羽铮 Yuzheng Wang\n　　　　  　于歆玥 Xinyue Yu\n　　　　  　潘晓莉 Xiaoli Pan\n　　　　  　蔡盈盈 Yingying Cai\n　　　　  　杨欣恬 Xintian Yang  \n　　　　  　刘灯军 Dengjun Liu  \n　　　　  　伊斯玛伊扎德 Ismayilzada  \n　　　　  　本 Ben  \n　　　　  　刘玮婷 Weiting Liu  \n　　　　  　袁宁璐 Ninglu Yuan  \n　　　　  　郗峥嵘 Zhengrong Chi \n　　　　  　张芷菡 Zhihan Zhang  \n　　　　  　王宗元 Zongyuan Wang  \n　　　　  　蔡尚恒 Shangheng Cai  \n　　　　  　别利亚科夫·安德烈 Beliakov Andrei  \n　　　　  　王健 Jian Wang  \n　　　　  　张弓 Gong Zhang\n　　　　  　马书良 Shuliang Ma\n　　　　  　迈克尔·寇特斯 Michael Koltes\n　　　　  　吕克·本扎 Luc Bendza\n　　　　  　顾天逸 Tianyi Gu\n　　　　  　谢波 Bo Xie\n　　　　  　田煜玮 \n　　　　  　刘曼 Man Liu\n　　　　  　陆揆 Kui Lu\n　　　　  　赵铭洲 Mingzhou Zhao\n\n◎简　　介\n\n　　暂无相关剧情介绍\n",
    "message": "获取PT-Gen简介成功。"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "OK",
    "description": "[img]https://img2.doubanio.com/view/photo/l_ratio_poster/public/p2886492021.jpg[/img]\n\n◎译　　名　Three-Body/三体(剧版)\n◎片　　名　三体\n◎年　　代　2023\n◎产　　地　中国大陆\n◎类　　别　剧情 / 科幻\n◎语　　言　汉语普通话,英语\n◎上映日期　2023-01-15(中国大陆)\n◎IMDb评分  7.6/10 from 4007 users\n◎IMDb链接  https://www.imdb.com/title/tt20242042/\n◎豆瓣评分　8.7/10 from 453327 users\n◎豆瓣链接　https://movie.douban.com/subject/26647087/\n◎集　　数　30\n◎片　　长　45分钟\n◎导　　演　杨磊 Lei Yang\n◎编　　剧　田良良 Liangliang Tian / 刘慈欣 Cixin Liu / 陈晨 Chen Chen / 孟扬 Asana / 胡晓曦 Xiaoxi Hu / 钱钰 Yu Qian\n◎主　　演　张鲁一 Luyi Zhang\n　　　　  　于和伟 Hewei Yu\n　　　　  　陈瑾 Jin Chen\n　　　　  　王子文 Ava Wang\n　　　　  　林永健 Yongjian Lin\n　　　　  　李小冉 Xiaoran Li\n　　　　  　王传君 Chuanjun Wang\n　　　　  　张帆 Fan Zhang\n　　　　  　白客 White. K\n　　　　  　涂松岩 Songyan Tu\n　　　　  　刘敏 Min Liu\n　　　　  　寇振海 Zhenhai Kou\n　　　　  　杨蓉 Rong Yang\n　　　　  　孔琳 Lin Kong\n　　　　  　张峻宁 Junning Zhang\n　　　　  　柯南·何裴 Kenan Heppe\n　　　　  　李则慧 Zehui Li\n　　　　  　赵健 Jian Zhao\n　　　　  　何杜娟 Dujuan He\n　　　　  　孔连顺 Lianshun Kong\n　　　　  　韩青 Qing Han\n　　　　  　黎明明 Mingming Li\n　　　　  　张铭恩 Ming&#39;en Zhang\n　　　　  　朱戬 Jian Zhu\n　　　　  　郭靖宇 Jingyu Guo\n　　　　  　江南 Zhi Yang\n　　　　  　蔡佳 Jia Cai\n　　　　  　胡杰 Jie Hu\n　　　　  　于洋 Yang Yu\n　　　　  　侯鸿亮 Hongliang Hou\n　　　　  　梁振华 Zhenhua Liang\n　　　　  　费振翔 Zhenxiang Fei\n　　　　  　高亚麟 Yalin Gao\n　　　　  　季晨 Chen Ji\n　　　　  　马东 Dong Ma\n　　　　  　唐家三少 Wei Zhang\n　　　　  　白一骢 Yicong Bai\n　　　　  　杨磊 Lei Yang\n　　　　  　贾士凯 Shikai Jia\n　　　　  　王薇 Wei Wang\n　　　　  　王羽铮 Yuzheng Wang\n　　　　  　于歆玥 Xinyue Yu\n　　　　  　潘晓莉 Xiaoli Pan\n　　　　  　蔡盈盈 Yingying Cai\n　　　　  　杨欣恬 Xintian Yang  \n　　　　  　刘灯军 Dengjun Liu  \n　　　　  　伊斯玛伊扎德 Ismayilzada  \n　　　　  　本 Ben  \n　　　　  　刘玮婷 Weiting Liu  \n　　　　  　袁宁璐 Ninglu Yuan  \n　　　　  　郗峥嵘 Zhengrong Chi \n　　　　  　张芷菡 Zhihan Zhang  \n　　　　  　王宗元 Zongyuan Wang  \n　　　　  　蔡尚恒 Shangheng Cai  \n　　　　  　别利亚科夫·安德烈 Beliakov Andrei  \n　　　　  　王健 Jian Wang  \n　　　　  　张弓 Gong Zhang\n　　　　  　马书良 Shuliang Ma\n　　　　  　迈克尔·寇特斯 Michael Koltes\n　　　　  　吕克·本扎 Luc Bendza\n　　　　  　顾天逸 Tianyi Gu\n　　　　  　谢波 Bo Xie\n　　　　  　田煜玮 \n　　　　  　刘曼 Man Liu\n　　　　  　陆揆 Kui Lu\n　　　　  　赵铭洲 Mingzhou Zhao\n\n◎简　　介\n\n　　21世纪初，地球基础科学遭到前所未有的动摇，许多科学家绝望疯狂，自杀身亡。风暴即将到来的前夕，许多敏感的人隐隐嗅到毁灭的气息。这一天，纳米科学家汪淼（张鲁一 饰）被粗鲁的警官史强（于和伟 饰）请到联合作战中心，继而得知科学家们的死亡似乎和一个名为“科学边界（ETO）”的组织有关。作战中心希望汪淼潜入该组织，调查他们与死亡科学家乃至一款神秘游戏《三体》的关联。眼前不断倒计时的数字，ETO负责人申玉菲（李小冉 饰）所预测宇宙闪烁，以及《三体》中那不断毁灭又重生的文明，都令汪淼和大史深感困惑与好奇。而看似平凡的老年科学家叶文洁（陈瑾 饰），她的出现又将一切引向数光年外的未知……\n　　本片根据刘慈欣同名科幻小说改编。\n",
    "message": "获取PT-Gen简介成功。"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "OK",
    "description": "[img]https://img2.doubanio.com/view/photo/l_ratio_poster/public/p2886492021.jpg[/img]\n\n◎译　　名　Three-Body/三体(剧版)\n◎片　　名　三体\n◎年　　代　2023\n◎产　　地　中国大陆\n◎类　　别　剧情 / 科幻\n◎语　　言　汉语普通话,英语\n◎上映日期　2023-01-15(中国大陆)\n◎IMDb评分  7.6/10 from 4007 users\n◎IMDb链接  https://www.imdb.com/title/tt20242042/\n◎豆瓣评分　8.7/10 from 453327 users\n◎豆瓣链接　https://movie.douban.com/subject/26647087/\n◎集　　数　30\n◎片　　长　45分钟\n◎导　　演　杨磊 Lei Yang\n◎编　　剧　田良良 Liangliang Tian / 刘慈欣 Cixin Liu / 陈晨 Chen Chen / 孟扬 Asana / 胡晓曦 Xiaoxi Hu / 钱钰 Yu Qian\n◎主　　演　张鲁一 Luyi Zhang\n　　　　  　于和伟 Hewei Yu\n　　　　  　陈瑾 Jin Chen\n　　　　  　王子文 Ava Wang\n　　　　  　林永健 Yongjian Lin\n　　　　  　李小冉 Xiaoran Li\n　　　　  　王传君 Chuanjun Wang\n　　　　  　张帆 Fan Zhang\n　　　　  　白客 White. K\n　　　　  　涂松岩 Songyan Tu\n　　　　  　刘敏 Min Liu\n　　　　  　寇振海 Zhenhai Kou\n　　　　  　杨蓉 Rong Yang\n　　　　  　孔琳 Lin Kong\n　　　　  　张峻宁 Junning Zhang\n　　　　  　柯南·何裴 Kenan Heppe\n　　　　  　李则慧 Zehui Li\n　　　　  　赵健 Jian Zhao\n　　　　  　何杜娟 Dujuan He\n　　　　  　孔连顺 Lianshun Kong\n　　　　  　韩青 Qing Han\n　　　　  　黎明明 Mingming Li\n　　　　  　张铭恩 Ming&#39;en Zhang\n　　　　  　朱戬 Jian Zhu\n　　　　  　郭靖宇 Jingyu Guo\n　　　　  　江南 Zhi Yang\n　　　　  　蔡佳 Jia Cai\n　　　　  　胡杰 Jie Hu\n　　　　  　于洋 Yang Yu\n　　　　  　侯鸿亮 Hongliang Hou\n　　　　  　梁振华 Zhenhua Liang\n　　　　  　费振翔 Zhenxiang Fei\n　　　　  　高亚麟 Yalin Gao\n　　　　  　季晨 Chen Ji\n　　　　  　马东 Dong Ma\n　　　　  　唐家三少 Wei Zhang\n　　　　  　白一骢 Yicong Bai\n　　　　  　杨磊 Lei Yang\n　　　　  　贾士凯 Shikai Jia\n　　　　  　王薇 Wei Wang\n　　　　  　王羽铮 Yuzheng Wang\n　　　　  　于歆玥 Xinyue Yu\n　　　　  　潘晓莉 Xiaoli Pan\n　　　　  　蔡盈盈 Yingying Cai\n　　　　  　杨欣恬 Xintian Yang  \n　　　　  　刘灯军 Dengjun Liu  \n　　　　  　伊斯玛伊扎德 Ismayilzada  \n　　　　  　本 Ben  \n　　　　  　刘玮婷 Weiting Liu  \n　　　　  　袁宁璐 Ninglu Yuan  \n　　　　  　郗峥嵘 Zhengrong Chi \n　　　　  　张芷菡 Zhihan Zhang  \n　　　　  　王宗元 Zongyuan Wang  \n　　　　  　蔡尚恒 Shangheng Cai  \n　　　　  　别利亚科夫·安德烈 Beliakov Andrei  \n　　　　  　王健 Jian Wang  \n　　　　  　张弓 Gong Zhang\n　　　　  　马书良 Shuliang Ma\n　　　　  　迈克尔·寇特斯 Michael Koltes\n　　　　  　吕克·本扎 Luc Bendza\n　　　　  　顾天逸 Tianyi Gu\n　　　　  　谢波 Bo Xie\n　　　　  　田煜玮 \n　　　　  　刘曼 Man Liu\n　　　　  　陆揆 Kui Lu\n　　　　  　赵铭洲 Mingzhou Zhao\n\n◎简　　介\n\n　　21世纪初，地球基础科学遭到前所未有的动摇，许多科学家绝望疯狂，自杀身亡。风暴即将到来的前夕，许多敏感的人隐隐嗅到毁灭的气息。这一天，纳米科学家汪淼（张鲁一 饰）被粗鲁的警官史强（于和伟 饰）请到联合作战中心，继而得知科学家们的死亡似乎和一个名为“科学边界（ETO）”的组织有关。作战中心希望汪淼潜入该组织，调查他们与死亡科学家乃至一款神秘游戏《三体》的关联。眼前不断倒计时的数字，ETO负责人申玉菲（李小冉 饰）所预测宇宙闪烁，以及《三体》中那不断毁灭又重生的文明，都令汪淼和大史深感困惑与好奇。而看似平凡的老年科学家叶文洁（陈瑾 饰），她的出现又将一切引向数光年外的未知……\n　　本片根据刘慈欣同名科幻小说改编。\n",
    "message": "获取PT-Gen简介成功。"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "GENERAL_ERROR",
    "description": "",
    "message": "获取PT-Gen简介失败，PT-Gen请求发生错误: HTTPSConnectionPool(host='ptgen.666.com', port=443): Max retries exceeded with url: /?url=https://movie.douban.com/subject/26647087/ (Caused by SSLError(SSLEOFError(8, 'EOF occurred in violation of protocol (_ssl.c:997)')))。"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "GENERAL_ERROR",
    "description": "",
    "message": "获取PT-Gen简介失败，获取到的PT-Gen简介为空，请检查资源链接。"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» description|string|true|none|简介|PT-Gen获取的简介|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 获取PT-Gen关键信息

GET /api/getPtGenInfo

用于获取PT-Gen简介的关键参数信息，需要输入PT-Gen简介，将返回关键参数信息。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|description|query|string| 是 |PT-Gen简介|

> 返回示例

> 成功

```json
{
  "data": {
    "actors": "张鲁一 / 于和伟 / 陈瑾 / 王子文 / 林永健",
    "category": "剧情 / 科幻",
    "englishTitle": "Three-Body",
    "originalTitle": "三体",
    "otherTitles": "三体(剧版)",
    "year": "2023"
  },
  "message": "获取PT-Gen简介关键参数成功。",
  "success": false
}
```

```json
{
  "data": {
    "actors": "张鲁一 / 于和伟 / 陈瑾 / 王子文 / 林永健",
    "category": "剧情 / 科幻",
    "code": "OK",
    "englishTitle": "Three-Body",
    "message": "获取PT-Gen简介关键参数成功。",
    "originalTitle": "三体",
    "otherTitles": "三体(剧版)",
    "year": "2023"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» originalTitle|string|true|none|原语言名称|none|
|»» englishTitle|string|true|none|英文名称|none|
|»» year|string|true|none|年代|none|
|»» otherTitles|string|true|none|其他名称|用' / '分割|
|»» category|string|true|none|类型|用' / '分割|
|»» actors|string|true|none|演员|用' / '分割|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## POST 制作种子

POST /api/makeTorrent

此方法用于将一个文件夹制作种子，如果您传入的path是一个文件路径，则默认对其上级文件夹制作种子。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|path|query|string| 是 |文件/文件夹路径，如果是文件，则对其上级目录做种|
|torrentStoragePath|query|string| 否 |储存种子的文件夹路径（如果为空，则自动从后台读取）|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "制作种子成功。",
    "torrentPath": "D:/torrent/video.torrent"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» torrentPath|string|true|none|种子路径|制作的种子路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 通过模板获取命名

GET /api/getNameFromTemplate

通过命名模板获取命名。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|template|query|string| 是 |模板名|
|englishTitle|query|string| 否 |英文名|
|originalTitle|query|string| 否 |原始名|
|season|query|string| 否 |季（两位，不足补0，不带E）（仅剧集需要填写）|
|episode|query|string| 否 |集（两位以上，不足补0，不带S）（自动识别，无需填写）|
|year|query|string| 否 |年代（无单位）|
|videoFormat|query|string| 否 |视频分辨率|
|source|query|string| 否 |资源来源|
|videoCodec|query|string| 否 |视频编码格式|
|bitDepth|query|string| 否 |视频色深|
|hdrFormat|query|string| 否 |视频HDR格式|
|frameRate|query|string| 否 |视频帧数信息|
|audioCodec|query|string| 否 |音频编码|
|channels|query|string| 否 |声道数|
|team|query|string| 否 |制作组|
|otherTitles|query|string| 否 |其他标题（用' / '分隔）|
|seasonNumber|query|string| 否 |季数（纯数字，不补0，不带E）（仅剧集需要填写）|
|totalEpisode|query|string| 否 |总集数（全n集/第m-n集，取决于是否开始于第1集）（仅剧集需要填写）|
|playletSource|query|string| 否 |短剧来源类型（仅短剧需要填写）|
|category|query|string| 否 |影片类型（用' / '分隔）|
|actors|query|string| 否 |演员（用' / '分隔）|

#### 枚举值

|属性|值|
|---|---|
|template|main_title_movie|
|template|second_title_movie|
|template|file_name_movie|
|template|main_title_tv|
|template|second_title_tv|
|template|file_name_tv|
|template|main_title_playlet|
|template|second_title_playlet|
|template|file_name_playlet|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "获取名称成功。",
    "name": "Three-Body 2023 2160p WEB-DL HEVC 10bit HDR10 60FPS DDP 5.1-AGSVWEB"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» name|string|true|none|标准名称|通过模板获取的标准名称|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## POST 视频文件重命名

POST /api/renameFile

用于给单个视频文件重命名。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|filePath|query|string| 是 |旧的文件路径|
|newFileName|query|string| 是 |新的文件名称，不包含路径，无后缀名|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "重命名文件成功。",
    "newFilePath": "D:/video/1.mp4"
  },
  "success": true
}
```

```json
{
  "data": {
    "code": "MISSING_REQUIRED_PARAMETER",
    "message": "缺少必要信息。",
    "newFilePath": ""
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» newFilePath|string|true|none|新文件路径|新的文件路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## POST 文件塞入文件夹

POST /api/moveFileToFolder

用于将视频文件塞入文件夹，传入一个视频文件路径和一个文件夹名称，将自动把文件塞入文件夹。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|filePath|query|string| 否 |文件路径|
|folderName|query|string| 否 |文件夹名称|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "重命名文件成功。",
    "newFilePath": "D:/video/视频/1.mp4"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» newFilePath|string|true|none|新文件名|塞进文件夹后的文件路径|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## GET 从JSON文件读取配置

GET /api/readConfigurationDataFromJson

用于从playlet-source.json source.json team.json读取配置，返回的值用'\n'分割

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|configurationName|query|string| 是 |想要读取的json配置文件名称，不需要加路径和后缀|

#### 枚举值

|属性|值|
|---|---|
|configurationName|playlet-source|
|configurationName|source|
|configurationName|team|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "configurationData": "WEB-DL\nRemux\nBlu-ray\nUHD Blu-ray\nBlu-ray Remux\nUHD Blu-ray Remux\nHDTV\nDVD\n",
    "message": "获取数据成功。"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» configurationData|string|true|none|读取到的配置数据|用于返回读取的配置数据，用'\n'分割|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

## POST 更新JSON文件中的配置

POST /api/updateConfigurationDataInJson

用于将配置写入playlet-source.json source.json team.json文件，用'\n'分割

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|configurationName|query|string| 是 |想要读取的json配置文件名称，不需要加路径和后缀|
|configurationData|query|string| 是 |想要写入的数据|

#### 枚举值

|属性|值|
|---|---|
|configurationName|playlet-source|
|configurationName|source|
|configurationName|team|

> 返回示例

> 成功

```json
{
  "data": {
    "code": "OK",
    "message": "更新数据成功。"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

## GET 读取设置数据

GET /api/getSettings

从static/settings.json读取数据

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|settingsName|query|string| 是 |设置项目名称|

#### 枚举值

|属性|值|
|---|---|
|settingsName|screenshot_storage_path|
|settingsName|torrent_storage_path|
|settingsName|pt_gen_api_url|
|settingsName|picture_bed_api_url|
|settingsName|picture_bed_api_token|
|settingsName|screenshot_number|
|settingsName|screenshot_threshold|
|settingsName|screenshot_start_percentage|
|settingsName|screenshot_end_percentage|
|settingsName|do_get_thumbnail|
|settingsName|thumbnail_rows|
|settingsName|thumbnail_cols|
|settingsName|thumbnail_delay|
|settingsName|auto_upload_screenshot|
|settingsName|paste_screenshot_url|
|settingsName|delete_screenshot|
|settingsName|media_info_suffix|
|settingsName|make_dir|
|settingsName|rename_file|
|settingsName|second_confirm_file_name|
|settingsName|enable_api|
|settingsName|api_port|
|settingsName|main_title_movie|
|settingsName|second_title_movie|
|settingsName|file_name_movie|
|settingsName|main_title_tv|
|settingsName|second_title_tv|
|settingsName|file_name_tv|
|settingsName|main_title_playlet|
|settingsName|second_title_playlet|
|settingsName|file_name_playlet|
|settingsName|auto_feed_link|
|settingsName|open_auto_feed_link|

> 返回示例

> 200 Response

```json
{
  "data": {
    "code": "OK",
    "message": "string",
    "settingsData": "string"
  },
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
|»» code|string|true|none|状态码|提示程序运行状态|
|»» message|string|true|none|提示信息|用于返回提示信息|
|»» settingsData|string|true|none|设置数据|获取到的设置数据，注意对于bool类型数据，""代表Flase，"True"代表True|
|» success|boolean|true|none|是否成功|True代表成功，False代表失败|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

# 数据模型

<h2 id="tocS_response">response</h2>

<a id="schemaresponse"></a>
<a id="schema_response"></a>
<a id="tocSresponse"></a>
<a id="tocsresponse"></a>

```json
{
  "data": {
    "code": "string",
    "message": "string"
  },
  "success": true
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|data|object|true|none|数据|包含返回数据|
|» code|string|true|none|状态码|提示程序运行状态|
|» message|string|true|none|提示信息|用于返回提示信息|
|success|boolean|true|none|是否成功|true代表请求成功|

<h2 id="tocS_状态码和提示信息">状态码和提示信息</h2>

<a id="schema状态码和提示信息"></a>
<a id="schema_状态码和提示信息"></a>
<a id="tocS状态码和提示信息"></a>
<a id="tocs状态码和提示信息"></a>

```json
{
  "code": "OK",
  "message": "string"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|string|true|none|状态码|提示程序运行状态|
|message|string|true|none|提示信息|用于返回提示信息|

#### 枚举值

|属性|值|
|---|---|
|code|OK|
|code|FILE_PATH_ERROR|
|code|VALUE_RANGE_ERROR|
|code|VALUE_RELATIONSHIP_ERROR|
|code|MISSING_REQUIRED_PARAMETER|
|code|PARAMETER_RANGE_ERROR|
|code|GENERAL_ERROR|

