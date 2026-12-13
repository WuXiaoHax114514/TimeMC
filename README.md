# TimeMC

离线网页版 Minecraft 复刻项目。

## 运行

GitHub Pages 部署后访问仓库 Pages 地址即可。入口文件为 `index.html`，游戏资源在 `assets/payload.bin`。

## 说明

- 单机世界、本机存档、离线皮肤和装饰在浏览器本地保存。
- 邀请码房间通过公共 MQTT 中继转发 WebRTC 信令，世界由房主设备同步；公共中继不保证跨网连通，严格 NAT 下可能失败。
- 公开权威房间、账号同步、云存档需要持久后端服务；GitHub Pages 是静态托管，不能常开这类后端。
- 本仓库不保存任何 GitHub 令牌或服务端密钥。
