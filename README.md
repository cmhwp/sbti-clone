# SBTI Clone

独立复刻版目录，不依赖 `akasha` 或 `akasha-frontend`。

## 目录

- `index.html`: 页面、样式、题库和判定逻辑
- `image/`: 结果海报资源

## 使用

直接打开 `index.html` 即可。

如果你想本地起一个静态服务，也可以在当前目录执行：

```powershell
python -m http.server 8080
```

然后访问 `http://localhost:8080/`。
