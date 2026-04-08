## 画谱可视化网站

这是一个可直接部署到 GitHub Pages 的静态网站，支持 4 套数据集切换：

- 五言畫譜（`path/五言.txt`）
- 六言畫譜（`path/六言.txt`）
- 七言畫譜（`path/七言.txt`）
- 詩餘畫譜（`path/词.txt`）

### 本地预览

```bash
python3 -m http.server 8765
```

打开：`http://127.0.0.1:8765/index.html`

### 部署到 GitHub Pages

1. 把项目推送到 GitHub 仓库。
2. 在仓库 `Settings -> Pages` 中：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main` / root
3. 保存后等待发布完成。



### 在线网站

https://zhengningch.github.io/poetry-painting/
