# 云端蹦蹦蛋 · CLOUD HOP

一款原创 Three.js 蓄力跳跃小游戏：按住让蛋仔压扁蓄力，松手落到下一座云岛。落点虚线提前可见，踩中圆心触发「完美」连击，每四跳换一片天：晨光云海 → 蜜桃晚霞 → 极光星夜。

**在线试玩（GitHub Pages）**：https://mingzi94387355.github.io/cloud-hop/  
**自动演示**：https://mingzi94387355.github.io/cloud-hop/?demo=1

## 怎么玩

- 在游戏画面上按住、松开（鼠标或触摸）；键盘按住 `Space` 或 `Enter` 再松开也可以。
- 按住约 1.05 秒充满蓄力；白色虚线显示预计飞行轨迹，落点圆环为金色（完美区）/ 薄荷绿（能站稳）/ 珊瑚红（会掉下去）。
- 落点距平台圆心不超过 22% 平台半径判定「完美！」并续上完美连击；不超过 62% 是「不错！」，再远是「好险！」。
- 平台会逐渐变小、跳跃距离和高度变化会逐渐变大；第 4 跳进入晚霞，第 8 跳进入极光星夜，之后可以一直跳。
- 蓄力不足或偏离平台会掉落并结算；结算页可查看最高分、最远跳数、最高连击和完美次数，并一键重开。
- 自动演示会连续完美落地，点击画面即可接管。

## 仓库内容

- `site/`：可直接托管的完整静态站点，全部游戏逻辑、Three.js、样式与字体都在这里，不需要服务器或数据库。
- `.github/workflows/pages.yml`：推送到 `main` 后自动把 `site/` 发布到 GitHub Pages。
- `site/licenses/SmileySans-OFL.txt`：界面字体（得意黑 Smiley Sans）的 SIL OFL 许可证。

> 维护者一次性设置：在仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。默认的 `GITHUB_TOKEN` 无法自行开启 Pages，因此首次上线前需要管理员在网页上选择一次。如果页面里没有 GitHub Actions 选项，也可以选择 **Deploy from a branch → gh-pages → /(root) → Save**（仓库已准备 `gh-pages` 发布分支）。

## 本地预览

在仓库根目录运行任意静态文件服务器，例如：

```bash
cd site
python -m http.server 8080
# 打开 http://localhost:8080/
```

参数：`?demo=1` 自动演示；`?capture=1` 隐藏顶部品牌条 / 提示条，便于录屏；`?debug=1` 供自动测试使用。

## 说明

最高分只保存在当前浏览器的 localStorage 中。角色、场景、音效、文案均为原创程序化内容，没有使用官方美术素材或商标标识，也不是官方产品。页面没有后端、账号或统计埋点。
