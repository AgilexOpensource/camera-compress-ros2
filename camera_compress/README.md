# camera_compress

ROS 2 的 `ament_cmake` 包骨架，支持后续添加 C++ 节点和独立 Python 脚本。当前不包含节点实现。

## 目录

```text
camera_compress/
  CMakeLists.txt
  package.xml
  include/camera_compress/   # C++ 头文件
  src/                      # C++ 源文件
  scripts/                  # 独立 Python 可执行脚本
  launch/                   # ROS 2 launch 文件
  config/                   # 参数及配置文件
```

## Python 脚本

后续将两个脚本放入 `scripts/`，文件首行使用 `#!/usr/bin/env python3`。
CMake 会自动安装该目录下的 `.py` 文件并赋予执行权限，不需要 `setup.py` 或 `ament_cmake_python`。
新增或修改脚本后重新构建，再加载安装环境：

```bash
colcon build --packages-select camera_compress
source install/setup.bash
ros2 run camera_compress <脚本文件名.py>
```

当前仅声明基础 ROS 2 依赖。脚本迁入时，需根据实际导入补充 `package.xml` 的运行依赖。
如果以后需要可导入的 Python 模块包，再引入 `ament_cmake_python`，并创建对应模块目录。

## C++ 节点

后续将源文件放入 `src/`，头文件放入 `include/camera_compress/`。
添加实现时，在 `CMakeLists.txt` 中配置对应的 `add_executable` 或 `add_library`、
头文件路径、`ament_target_dependencies` 和安装规则；节点可执行文件应安装到 `lib/${PROJECT_NAME}`。
当前没有源文件，因此不定义任何 C++ 构建目标。
