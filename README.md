# One Mcoo Gallery Server

独立的 Fabric 服务端模组，为 One Mcoo in Time 提供服务器中转功能：

- 照片和视频共享相册
- 全服挂画
- 原版地图印画
- 玩家私人照片中转
- 每人和全服数量限制
- 管理员命令控制功能开关

## 安装

适用于 Minecraft 26.2、Fabric Loader 0.19.3、Java 25 和 Fabric API 0.161.2+26.2。将 `one-mcoo-gallery-server-*.jar` 与 Fabric API 放入服务端 `mods/`。客户端仍需安装对应版本的 One Mcoo in Time。

## 命令

```text
/omt status
/omt share true|false
/omt wall true|false
/omt print true|false
/omt direct true|false
/omt limit share <每人数量> <全服数量>
/omt limit wall <每人数量> <全服数量>
```

命令需要管理员等级 2 或控制台。配置写入当前世界的 `one_mcoo_gallery/settings.properties`。

默认限制：分享每人 24 件、全服 128 件；挂画每人 24 件、全服 128 件；私人传输默认开启，单件文件最大 16 MiB。

## 私人传输

玩家在相册单图中按 `P`，输入在线玩家名称。接收者确认后，照片由服务器按块中转到接收者的 `Inbox/`，不会进入公开共享相册。双方不需要开放端口，也不依赖 Simple Voice Chat 本体。

## 构建

使用 JDK 25：

```text
./gradlew clean build
```

成品位于 `build/libs/one-mcoo-gallery-server-*.jar`。
