# wplauncher-go

用 Go 实现的 **4399 → x19（我的世界中国版启动器）登录链路库**，复刻 [WPLauncherHelper](https://github.com/kawaiinekochanproject/WPLauncherHelper)的4399登录及心跳逻辑。

```
4399 账号密码 → OAuth 登录 → 4399 登录态 Cookie → uni_sauth → login-otp
  → authentication-otp → x19 Session (entity_id + token) → 自动心跳刷新 token → 持续在线
```

## 使用

```bash
# 引用本目录 (或直接复制到你的项目)
go mod edit -require=wplauncher@v0.0.0
go mod edit -replace=wplauncher@v0.0.0=D:/git/WPLauncherHelper/wplauncher-go
```

```go
import "wplauncher"

// 一键登录
session, err := wplauncher.Login(ctx, "用户名", "密码",
    wplauncher.WithCaptchaHandler(func(img []byte) (string, error) {
        // 遇到图形验证码时保存图片并让用户输入
        return readCaptchaCode(img)
    }),
)

// 自动心跳, 保持在线 (token 约 40 分钟有效, 建议 10 分钟刷新一次)
session.StartHeartbeat(10 * time.Minute)
```

## 文档

- [函数/类型详细文档 → API.md](API.md)
- 登录选项：`WithCaptchaHandler` / `WithRealNameHandler` / `WithConfig` / `WithHTTPClient` / `WithSkipUniSauth`
- 会话与心跳：`session.Refresh(ctx)` / `session.StartHeartbeat(interval)` / `session.GetSelfDetail(ctx)` / `NewSession(id, token, nil)` 恢复会话
- 底层接口：`NewX19Client(nil).LoginCookie / Authentication / DoLoginStart / Logout ...`

## 实现说明

- 验证码通过 `OnCaptcha` 回调交给调用方识别，程序不内置 OCR；实名认证同理（`OnRealName`）
- `user-token` 请求头由动态 token 算法生成；`authentication-otp` 与心跳载荷使用 16 个固定密钥的 AES-128-CBC 随机加密
- 4399 返回的 JSON 数字字段可能是字符串（如 `"code":"100"`），解析时已做兼容
- 与官方启动器行为一致：每次登录/心跳会使旧的 token 失效


## 最后，感谢一下一位开发者，所有的代码都是他写的

![Deepseek][def]

[def]: https://fe-static.deepseek.com/chat/icon-192.png