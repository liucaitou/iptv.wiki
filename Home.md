# 一、如何创建m3u8播放源文件

## 格式一：（带扩展信息）

```
#EXTM3U x-tvg-url = ""
#EXTINF:-1, tvg-id = "1", tvg-name = "CCTV1", group-title = "CCTV", tvg-logo = "https://web.gxnas.com/iptv_logo/cctv1.png", CCTV1
http://cctv.com/live/cctv1.m3u8
#EXTINF:-1, tvg-id = "1", tvg-name = "CCTV1", group-title = "CCTV", tvg-logo = "https://web.gxnas.com/iptv_logo/cctv1.png", CCTV1
http://cctv.com/live/cctv1_1.m3u8
#EXTINF:-1, tvg-id = "2", tvg-name = "CCTV2", group-title = "CCTV", tvg-logo = "https://web.gxnas.com/iptv_logo/cctv2.png", CCTV2
http://cctv.com/live/cctv2.m3u8
```


## 格式二：（基础）

```
#EXTM3U
#EXTINF:-1, CCTV1
http://cctv.com/live/cctv1.m3u8
#EXTINF:-1, CCTV1
http://cctv.com/live/cctv1_1.m3u8
#EXTINF:-1, CCTV2
http://cctv.com/live/cctv2.m3u8
```

* #EXTM3U：文件的头部，必须是文件的第一行 #EXTINF 指示多媒体文件的信息，包括播放时间和标题。
* #EXTINF："#EXTINF:-1, CCTV1"这一行是一个源就写一行，-1是播放长度，单位是秒(s)，当流媒体文件的长度没有固定、预定的长度值，用-1表示播放长度。后面"CCTV1"就是源的名字（带排序），下一行的http地址就是直播地址。
* url-tvg、x-tvg-url：JTV (zip) 或 XMLTV (xml, gz) 格式的 EPG 的 URL。可以指定多个 URL，用逗号分隔
* EPG：电子节目菜单，这个通俗的说就是你看IPTV，显示每个时间段的节目单。
* group-title：频道组的标题
* tvg-logo：频道徽标名称（来自内部数据库）或将用作频道徽标的图像的 URL
* tvg-name：来自 EPG 的频道名称，应等于 XMLTV 中“display-name”标签的值。
* tvg-id：XMLTV 频道 ID。当同一频道同时指定 tvg-id 和 tvg-name 时，将使用 tvg-id。如果没有配置 tvg-id 和 tvg-name，EPG会找最后的电视台名称来匹配，就是最后这个“CCTV1”
* tvg-shift：EPG 的小时数变化

# 引用
[IPTV 常见问题](https://blog.nilbt.com/posts/2/)

