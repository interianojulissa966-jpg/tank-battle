# 坦克大战 (Tank Battle)

一个使用纯 HTML/CSS/JavaScript 制作的经典坦克大战游戏。

## 游戏截图

![Tank Battle Screenshot](screenshot.png)

## 玩法说明

- **移动**: 方向键 ↑↓←→ 或 WASD
- **射击**: 空格键 或 J
- **目标**: 消灭所有敌方坦克，保护基地(HQ)

## 游戏特性

- 经典俯视角坦克射击
- 可破坏砖墙与不可破坏钢铁障碍物
- 随关卡递增的敌人数量和 AI
- 得分系统
- 3条生命
- 无敌帧（受伤后短暂无敌）
- 粒子爆炸特效
- 移动端触屏操控支持

## 如何运行

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者用任意HTTP服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 技术栈

- HTML5 Canvas
- CSS3
- 原生 JavaScript (ES6+)
- Web Audio API (简易音效)
