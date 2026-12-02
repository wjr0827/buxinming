# 《不信命》· 剧情短片 作品集页

《不信命》在线观看页，托管于 GitHub Pages：

**https://wjr0827.github.io/buxinming/**

- 作者：王嘉睿 何波
- 监制：李鼐
- 片长 14′14″ · 2.35:1 · 中英双语字幕

## 结构

```
index.html              单文件页面（CSS / JS 内联）
assets/poster.jpg       海报帧
assets/stills/*.jpg     剧照（6 帧）
```

视频文件不放在仓库里（超出 GitHub 单文件 100MB 限制），存放在本仓库
[Releases](https://github.com/wjr0827/buxinming/releases/tag/v1.0) 的附件中，
页面播放器直接指向 Release 下载地址。换片时重新上传附件并修改
`index.html` 里 `<video src>` 即可。
