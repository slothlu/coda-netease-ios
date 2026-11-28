# coda-netease-ios

Coda 1.5.0（GPL-3.0，https://github.com/graphicsprocessingunit/Coda）+ 网易云音乐扫码登录补丁的
**未签名 iOS 云构建**仓库。

工作流 `ios-unsigned` 会在 macOS runner 上：clone 上游 → 打补丁 → npm install → expo prebuild +
pod install → xcodebuild archive（CODE_SIGNING_ALLOWED=NO）→ 打包 IPA → 发布到本仓库的 Release。

产物是不可安装的未签名 IPA，需要用自己的 Apple ID（AltStore / Sideloadly）或企业证书重签。
上游代码遵循 GPL-3.0，本仓库的补丁同样以 GPL-3.0 提供。
