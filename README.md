# 一刀下去全清了 - Demo v0.1

可玩原型（本地静态版），用于验证方向1「解压爽感类」核心循环：
- 滑动切割
- 连击加分
- 75秒单局
- 失败后可“复活”一次（模拟激励广告）

## 运行

直接双击 `index.html`，或：

```bash
cd /Users/chadgao/.openclaw/workspace/douyin-mini-demo
python3 -m http.server 8088
# 打开 http://localhost:8088
```

## 控制

- 鼠标/触摸滑动切割
- 漏掉目标会扣生命
- 生命归零可复活一次

## 下一步

- 接入真实广告SDK点位
- 接入埋点（首局完成率、复玩率、激励触发率）
- 关卡模板扩展（障碍物/节奏变化）
