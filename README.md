# SeeWords

SeeWords 是一个面向英语学习的图像识词应用：上传或拍摄图片后，由服务端识别图片中的对象，并生成可点击学习的英文单词。

## 功能

- 图片识词与单词学习
- PocketBase 账号注册、登录与个人偏好
- Edge-TTS 单词朗读
- 每个新用户默认 10 次免费识图额度，显示为“总额度 / 已使用”
- 管理员可在应用的“用户管理”中查看用户额度，并直接修改总额度
- Android APK 可在设置页检查 GitHub Release 的新版并下载

## 本地运行

前端：

```bash
npm install
npm run dev
```

构建网页及同步 Android 资源：

```bash
npm run build:android
```

后端和 PocketBase 使用项目中的 Docker Compose 配置部署。生产环境所需密钥应仅放在部署环境变量中，不能提交到仓库。

## Android 发布

正式 APK 使用 `com.seewords.app` 签名。签名文件、密码和构建产物均被 `.gitignore` 排除。

发布新版本时需要递增 `android/app/build.gradle` 中的 `versionCode`，并同步更新 `versionName`、`src/services/appRelease.ts` 的 `CURRENT_APP_VERSION`。将签名 APK 上传到 GitHub Release 后，客户端设置页会通过 GitHub Release API 检查新版本。

下载地址请见 [GitHub Releases](https://github.com/lulalulaluobo/seewords/releases)。
