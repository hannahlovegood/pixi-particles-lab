# 粒子实验室 · PixiJS Particle Lab

**在线试玩：<https://hannahlovegood.github.io/pixi-particles-lab/>**

一个零构建、零网络依赖的 PixiJS 粒子编辑器：
**3 个预设（🔥 火焰 / ❄️ 雪落 / ✨ 星尘爆发）+ 实时调参 + emitter config JSON 导入导出**。

灵感与致谢：[pixijs-userland/particle-emitter](https://github.com/pixijs-userland/particle-emitter)
及其[官方在线编辑器](https://userland.pixijs.io/particle-emitter-editor/)。
本项目是它的轻量离线复刻，在此之上补了两块官方编辑器没有的东西：

- **v4/v5 配置互通**——官方编辑器导出的是旧版 v4 格式，直接贴进 v5 库会报错；
  本页「应用粘贴的 JSON」自动识别两种格式（无 `behaviors` 字段即视为 v4，
  走 `upgradeConfig()` 自动升级）。
- **可序列化的贴图占位符**——导出 JSON 里的 `"soft"` 会在运行时替换为程序生成的
  柔光圆点贴图（64×64 径向渐变 canvas），配置文件无外部图片依赖，可直接存档分享。

## 运行

```bash
# 方式一：直接双击 index.html（file:// 可跑）
# 方式二：本地静态服务
npx http-server . -p 8646
```

## 技术要点（也是原项目的两个大坑）

1. **版本锁死**：`@pixi/particle-emitter@5.0.10` 的 peerDependencies 是
   `pixi.js >=6.0.4 <8.0.0`——**不支持 PixiJS v8**。本项目 vendor 了 `pixi.js@7.4.3`。
2. **编辑器格式代差**：官方 README 明说在线编辑器是给旧版库做的，导出的 v4 config
   要经 `PIXI.particles.upgradeConfig()` 转换才能在 v5 库里跑。

## 在自己的 PixiJS 项目中使用导出的配置

```js
const emitter = new PIXI.particles.Emitter(container, config); // 贴图字段换成真 Texture
emitter.emit = true;
app.ticker.add(() => emitter.update(app.ticker.deltaMS / 1000));
```

## 文件

- `index.html` — 全部逻辑（UI + 3 预设 + 调参 + JSON 导入导出）
- `vendor/pixi.min.js` — [pixi.js](https://github.com/pixijs/pixijs) 7.4.3 UMD（MIT）
- `vendor/particle-emitter.min.js` — [@pixi/particle-emitter](https://github.com/pixijs-userland/particle-emitter) 5.0.10 UMD（MIT）

## License

MIT（见 LICENSE）。vendor 目录内的 pixi.js 与 @pixi/particle-emitter 均为 MIT 许可，版权归各自作者。
