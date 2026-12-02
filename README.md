# 陈从心的生日大冒险 🎂

一个单文件 HTML5 Canvas 小游戏。零依赖、零后端，双击 `index.html` 就能玩，也能直接托管在 GitHub Pages。

<p align="center">
  <img src="preview-start.jpg" width="300" alt="开始页">
  <img src="preview.jpg" width="300" alt="游戏画面">
</p>

一路向右跑，跳砖收集 **42 枚金币**，穿过长江大桥、黄鹤楼、武汉理工校门、东湖，
最后在开满粉色洋紫荆的树下许愿、吹蜡烛。

## 怎么玩

| 操作 | 手机 | 电脑 |
| --- | --- | --- |
| 左右移动 | 左下虚拟摇杆 | `←` `→` / `A` `D` |
| 跳跃 | 右下跳跃键（长按跳更高） | `空格` / `↑` / `W` |
| 顶砖块 | 跳到砖块下方 | 同左 |

> 手机建议竖屏、竖着拿；音量打开，结尾有生日快乐歌和麦克风吹蜡烛环节
> （浏览器会请求麦克风权限，允许后对着手机吹气即可熄灭火苗；不允许也能点按钮跳过）。

## 技术说明

- 纯原生：`Canvas 2D` + `WebAudio`（程序化三轨 BGM，无音频文件）+ `WebGL` 片元着色器天空
- 物理：固定步长 120Hz 积分 + AABB 分轴碰撞，帧率无关
- 立绘：程序化卡通绘制（不是图片），所以整份代码只有一个文件，约 230 KB
- 适配：`100dvh` + `visualViewport` + `env(safe-area-inset-*)`，覆盖小米 / 红米 / iPhone 各种屏比
- 结尾可生成 1080×1440 战报图，微信内长按保存

## 部署到 GitHub Pages

1. 新建仓库，把本目录下的 `index.html`、`.nojekyll`（和这个 README）推上去
2. 仓库 **Settings → Pages**
3. **Source** 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/<仓库名>/`

`.nojekyll` 别删，它让 Pages 跳过 Jekyll 处理，避免静态资源 404。

---

生日快乐，小宝。出走半生，归来仍是霸王，hiahiahia～
