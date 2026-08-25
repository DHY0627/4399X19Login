# API 文档

包：`wplauncher`（import `"wplauncher"`）

- [Login — 一键登录](#login--一键登录)
- [Options / Option — 登录选项](#options--option--登录选项)
- [Session — 会话与自动心跳](#session--会话与自动心跳)
- [X19Client — x19 接口](#x19client--x19-接口)
- [I4399Client — 4399 OAuth 客户端](#i4399client--4399-oauth-客户端)
- [Cookie4399 — 4399 登录态](#cookie4399--4399-登录态)
- [其他类型](#其他类型)
- [FetchLatestVersion — 获取启动器最新版本](#fetchlatestversion--获取启动器最新版本)

---

## Login — 一键登录

执行完整链路：4399 OAuth 登录 → uni_sauth 上报 → login-otp → authentication-otp → 返回 `*Session`。

```go
func Login(ctx context.Context, username, password string, opts ...Option) (*Session, error)
```

| 参数 | 说明 |
| --- | --- |
| `ctx` | 上下文，超时会中止登录 |
| `username` | 4399 用户名 |
| `password` | 4399 密码（明文） |
| `opts` | 可选参数，见下方 Options |

错误场景：账号密码错误、触发风控（"请稍后再试"/"操作过于频繁"）、需要验证码但未设置处理器、需要实名但未设置处理器、4399 或 x19 接口异常。

示例：

```go
session, err := wplauncher.Login(ctx, "user", "pass",
    wplauncher.WithCaptchaHandler(handleCaptcha),
)
```

## Options / Option — 登录选项

```go
type Options struct {
    OnCaptcha   func(image []byte) (string, error) // 验证码回调
    OnRealName  func() (name, idCard string, err error) // 实名认证回调
    Config      I4399Config  // 4399 第三方游戏配置
    HTTPClient  *http.Client // 自定义 HTTP 客户端
    SkipUniSauth bool        // 跳过 uni_sauth 上报
}

type Option func(*Options)
```

| 函数 | 说明 |
| --- | --- |
| `WithCaptchaHandler(f)` | 4399 图形验证码回调。`f` 接收验证码图片字节，返回识别结果。不设置时遇到验证码直接报错 |
| `WithRealNameHandler(f)` | 账号需实名认证时回调，返回 `(姓名, 身份证号)`。不设置时遇到实名直接报错 |
| `WithConfig(cfg)` | 覆盖 4399 第三方游戏配置。默认 `ConfigNetEaseMC`（`115716` / `3.6.29.285648` / `com.netease.mc.m4399`），一般无需修改 |
| `WithHTTPClient(c)` | 自定义 `*http.Client`。4399 客户端会自动附加 cookie jar；传 `nil` 使用默认客户端 |
| `WithSkipUniSauth()` | 跳过 `uni_sauth` 上报步骤（默认不跳过） |

## Session — 会话与自动心跳

`Login` 的返回值，持有 x19 的 `entity_id` 与 `token`。

```go
type Session struct {
    ID   uint64 // entity_id
    Name string // 昵称 (GetSelfDetail 后填充)

    OnRefresh        func(token string) // 每次心跳刷新成功后回调
    OnHeartbeatError func(err error)    // 心跳失败回调, 之后心跳自动停止
}
```

| 函数 | 说明 |
| --- | --- |
| `NewSession(id uint64, token string, client *http.Client) *Session` | 从已保存的 `entity_id`/`token` 恢复会话，免重新登录。注意 token 约 40 分钟过期，恢复后应立即启动心跳 |
| `(s *Session) Token() string` | 返回当前 token（线程安全） |
| `(s *Session) Refresh(ctx context.Context) error` | 手动执行一次心跳（POST `authentication/update`），成功后更新内部 token |
| `(s *Session) GetSelfDetail(ctx context.Context) (*SelfDetail, error)` | 获取自身信息（昵称/等级等），同时验证 token 是否有效、填充 `s.Name` |
| `(s *Session) StartHeartbeat(interval time.Duration) context.CancelFunc` | 启动后台协程，每 `interval` 自动刷新 token。返回的 cancel 函数可停止（或调用 `StopHeartbeat`） |
| `(s *Session) StopHeartbeat()` | 停止后台心跳 |

> 心跳间隔建议 ≤ token 有效期的一半。实测 token 有效期约 40 分钟，默认建议 10 分钟。

示例：

```go
session, _ := wplauncher.Login(ctx, "user", "pass")

session.OnRefresh = func(t string) { log.Println("token refreshed") }
stop := session.StartHeartbeat(10 * time.Minute)
defer stop()
```

## X19Client — x19 接口

```go
func NewX19Client(client *http.Client) *X19Client // client 传 nil 使用默认
```

| 方法 | 对应 Kotlin 端 | 说明 |
| --- | --- | --- |
| `UniCookie(ctx, cookie *Cookie4399) error` | `WPLauncherAPI.uniCookie` | 向网易侧上报 SDK 登录态 |
| `LoginCookie(ctx, cookie *Cookie4399) (*X19LoginOtp, error)` | `WPLauncherAPI.loginCookie` | POST `/login-otp`，获取一次性 OTP |
| `Authentication(ctx, cookie *Cookie4399, otp *X19LoginOtp, latestVersion string) (*AuthEntity, error)` | `WPLauncherAPI.authentication` | POST `/authentication-otp`，OTP 换取正式 session（AES 加密载荷） |
| `Refresh(ctx, id uint64, token string) (string, error)` | `WPLauncherAccountAPI.refresh` | 心跳，返回新 token |
| `GetSelfDetail(ctx, id uint64, token string) (*SelfDetail, error)` | `WPLauncherAccountAPI.getSelfDetail` | 获取自身信息（验证 token） |
| `DoLoginStart(ctx, id uint64, token string) error` | `WPLauncherAccountAPI.doLoginStart` | 内部登录状态标记，创建购买订单前必须调用一次 |
| `Logout(ctx, id uint64, token string) error` | `WPLauncherAccountAPI.logout` | 登出（POST `/authentication/delete`） |

## I4399Client — 4399 OAuth 客户端

一般无需直接使用，`Login` 内部已封装完整流程。需要自行控制登录步骤时可用：

```go
func NewI4399Client(cfg I4399Config) (*I4399Client, error) // cfg 传 ConfigNetEaseMC 即可
```

| 字段/方法 | 对应 Kotlin 端 | 说明 |
| --- | --- | --- |
| `Session map[string]string` | `I4399GameSDKOauthSession` | OAuth 会话的隐藏表单字段 |
| `OnCaptcha func(image []byte) (string, error)` | — | 验证码回调 |
| `OnRealName func() (name, idCard string, err error)` | — | 实名认证回调 |
| `(c *I4399Client) Login(ctx, username, password string) (*Cookie4399, error)` | `I4399GameSDKAPI.login` | 登录，需先 `registerDevice` |
| `(c *I4399Client) registerDevice(ctx, device string) error` | `I4399GameSDKAPI.registerDevice` | 生成 OAuth 会话（内部方法，`Login` 已自动调用） |

## Cookie4399 — 4399 登录态

```go
type Cookie4399 struct {
    AimInfo       string `json:"aim_info"`        // 默认 {"aim":"127.0.0.1",...}
    RealName      string `json:"realname"`        // 默认 {"realname_type":2}
    GameID        string `json:"gameid"`          // 默认 "x19"
    AppChannel    string `json:"app_channel"`     // 默认 "4399com"
    LoginChannel  string `json:"login_channel"`   // 默认 "4399com"
    Platform      string `json:"platform"`        // 默认 "ad"
    SDKVersion    string `json:"sdk_version"`     // 默认 "3.12.2"
    SDKUid        string `json:"sdkuid"`          // 4399 uid
    Session       string `json:"sessionid"`       // 4399 session (state)
    UDID          string `json:"udid"`            // 随机生成
    ClientLoginSN string `json:"client_login_sn"` // 随机生成
    DeviceID      string `json:"deviceid"`        // 随机生成
}
```

## 其他类型

| 类型 | 对应 Kotlin 端 | 字段 |
| --- | --- | --- |
| `AuthEntity` | `X19AuthenticationEntity` | `EntityID`(entity_id), `Aid`, `Token`, `Sead`, `VerifyStatus`, `HasGmail`, `IsNew` |
| `X19LoginOtp` | `X19LoginOtp` | `Otp`, `OtpToken`, `Aid` |
| `ResponseX19Base` | `ResponseX19Base` | `Code`, `Message`, `Details`, `Entity`(原始 JSON) |
| `SelfDetail` | `X19SelfDetail` | `Name`, `AvatarURL`, `Level`, `IsVIP`, `Score` |
| `LatestInfo` | `LatestInfo` | `Version`, `URL`, `MD5` |
| `I4399Config` | `Config` | `GameKey`, `GameVersion`, `BID` |
| `ConfigNetEaseMC` | `CONFIG_NET_EASE_MC` | 我的世界 4399 渠道默认配置 |

## FetchLatestVersion — 获取启动器最新版本

```go
func FetchLatestVersion(ctx context.Context, client *http.Client) (*LatestInfo, error)
```

请求 `x19.update.netease.com/pl/x19_java_patchlist`，返回文档中最后一个（最新）版本号、补丁 URL 与 MD5。
`client` 传 `nil` 时使用 `NewX19Client(nil)` 的默认客户端。
