# RoboMotion Studio

**[Live Demo](https://matherror2005.github.io/RoboMotion-Studio-Demo/)**　·　**[Source Code](https://github.com/matherror2005/RoboMotion-Studio)**　·　**[Quick Start](#quick-start)**　·　**[Documentation](#documentation)**

在浏览器中编辑和预览机器人动作、检查约束、生成 C++ 代码并运行状态机。演示站点无需登录，开发仓库仅对获授权的 GitHub 账号开放。

## Quick Start

1. 用支持 WebGL 2 的浏览器打开[在线工作台](https://matherror2005.github.io/RoboMotion-Studio-Demo/)。选择「挥手」并播放，拖动播放头查看姿态。
2. 选择「Forward」，进入「模型验证」。查看双肩超速诊断，应用修复，将首帧从 200 ms 调整至 204 ms。
3. 点击「查看当前动作转换」，切换 M2M 与 M2T，下载 C++ 源码。
4. 用顶栏的「导出」保存项目。下次打开演示站点后，可导入已保存的 Studio 17 JSON。

## Documentation

- **模型设计**　查看元模型类图、实例树、IR 字段与模型依赖。
- **行为状态机**　启动预览，等待站立动作完成，触发 wave 或 squat，观察自动返回。
- **实验分析**　查看构建阶段采集的 C++17 读回值、缺陷定位和修复结果。编辑后的代码需另行编译验证。
- **演示范围**　Studio 17 采用独立的虚拟机器人和六项教学动作，包含 17 个主动关节和 8 个从动关节。本地开发版使用另一套模型和动作库。演示通道用于运动学教学，实机参数待核实。
- [第三方组件许可](site/THIRD-PARTY-NOTICES.txt)
