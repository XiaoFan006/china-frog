# 中国奶蛙 · 3D 模型

一个卡通奶蛙角色的 3D 模型，用于实时渲染与二次创作。

## 模型信息

| 项目 | 数值 |
|---|---|
| 面数 | 1,999,904 |
| 顶点数 | 1,072,044 |
| 贴图 | 3 张 |
| 格式 | GLB（glTF 2.0，非 Draco） |
| 体积 | 61.8 MB |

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
└── models/
    └── frog.glb
```
