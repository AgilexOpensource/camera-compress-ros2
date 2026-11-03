# camera_compress_transport

Humble `image_transport` 插件。transport 名是 `camera_compress`。

安装并 source 之后，任何使用 `image_transport::Publisher` 的节点都会发现它。有订阅者时才编码。8 位彩色、mono8、Bayer 编成 JPEG，`16UC1` 和 `mono16` 编成 PNG。其它编码丢弃该帧并限速打日志。`32FC1` 不会被当成深度编码。

输出话题是 `<基话题>/camera_compress`，类型 `sensor_msgs/CompressedImage`。`format` 形如 `bgr8; jpeg compressed bgr8` 或 `16UC1; png compressed 16UC1`。

## 构建

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select camera_compress_transport
source install/setup.bash
ros2 run image_transport list_transports
```

列表中应出现 `image_transport/camera_compress`。

## 发布端如何选用

本机 `image_transport` 3.1 的白名单值是插件类名去掉 `_pub`，不是短名。要保留原始图并只走这个压缩插件：

```text
<基话题点分形式>.enable_pub_plugins:=['image_transport/raw', 'image_transport/camera_compress']
```

命名空间 `/camera`、基话题 `/camera/color/image_raw` 时，参数名一般是 `color.image_raw.enable_pub_plugins`。深度话题同样设一份。节点启动后用 `ros2 param list` 核对。

不设白名单时，已安装的全部发布插件都会加载，包括上游的 `compressed`。每个插件只在自己的话题有订阅者时才编码。

RealSense 只有 `use_intra_process_comms:=false` 时才创建 `image_transport` 发布端，插件才会挂上。鱼眼当前的 `rclpy` 发布端不会加载插件；需要 `image_transport republish`，`in_transport:=raw`，`out_transport:=camera_compress`。

质量参数挂在同一基话题下：

```text
color.image_raw.camera_compress.jpeg_quality:=90
color.image_raw.camera_compress.png_level:=1
```

`jpeg_quality` 范围 1–100，默认 90。`png_level` 范围 0–9，默认 1。

## 订阅端如何选用

直接订阅 `.../image_raw/camera_compress`，消息类型 `sensor_msgs/CompressedImage`。

或让 `image_transport` 订阅基话题，transport 设为短名 `camera_compress`。回调拿到解码后的 `sensor_msgs/Image`。
