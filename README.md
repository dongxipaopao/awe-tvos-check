# awe-tvos-check

Apple TV（tvOS）版 Awe 的构建仓库。这里只放**补丁和 CI**，不放应用源码，也不放可下载的安装包。

- 上游：`dongxipaopao/awe`（`huami1314/Awe` 的 fork，iOS 26+ / SwiftUI 第三方抖音客户端），补丁固定打在 `5e27160`。
- `tvos.patch`：tvOS 移植的全部改动——AweCore 去掉 WebKit 依赖（Apple TV 没有 WebKit），新增 `AweTV` 大屏界面目标（聚焦式导航、遥控器操作、全屏播放、评论面板、扫码登录）。
- `.github/workflows/tvos.yml`：在免费公开的 `macos-26` 运行器上编译未签名的 `AweTV.ipa`，并在 Apple TV 模拟器里启动、截图。
- `logs/`：每次构建由 CI 自己写回的日志和截图（提交带 `[skip ci]`，不会触发新构建）。

没有签名，装到 Apple TV 需要自己签名（如 SideStore / AirSign）。
