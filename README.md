# 中国奶蛙 · 3D 模型

![中国奶蛙](assets/frog-preview.png)

一个卡通奶蛙角色的 3D 模型。

## 模型信息

| 项目 | 数值 |
|---|---|
| 文件 | `models/frog.glb`（需合并，见下） |
| 面数 | 1,999,904 |
| 顶点数 | 1,072,044 |
| 贴图 | 3 张（4K JPEG） |
| 格式 | GLB（glTF 2.0，非 Draco） |
| 体积 | 61.8 MB |

## ⚠️ 下载后需要合并

由于单次上传体积限制，模型被切成 3 卷存放：

```
models/
├── frog.glb.part1   （约 19.6 MB）
├── frog.glb.part2   （约 19.6 MB）
└── frog.glb.part3   （约 19.6 MB）
```

**合并方法**（任选其一）：

**方式一：用脚本（推荐）**

```bash
node scripts/merge-frog.mjs
```

脚本会按顺序拼接并自动校验 SHA-256。

**方式二：命令行手动拼接**

```bash
# macOS / Linux
cat models/frog.glb.part1 models/frog.glb.part2 models/frog.glb.part3 > models/frog.glb

# Windows (PowerShell)
cmd /c copy /b models\frog.glb.part1+models\frog.glb.part2+models\frog.glb.part3 models\frog.glb
```

合并后的完整文件 SHA-256：

```
d90370ae72877f717c88a01b0a04f5dbcc1d0fee4703eff9aabcda28a3081375
```

## 使用方式

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
loader.load('models/frog.glb', (gltf) => {
  scene.add(gltf.scene);
});
```

## 说明

- 标准 GLB，Y 轴朝上，底部对齐 y=0
- 模型为薄壳结构，渲染时建议设置 `material.side = THREE.DoubleSide`
- 面数接近 200 万，建议在移动端或低配设备上做减面（LOD）处理

## 文件结构

```
china-frog/
├── README.md
├── assets/
│   └── frog-preview.png
├── scripts/
│   └── merge-frog.mjs
└── models/
    ├── frog.glb.part1
    ├── frog.glb.part2
    └── frog.glb.part3
```
