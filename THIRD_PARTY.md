# 第三方依赖与模型

本项目原创代码采用 [MITNC-1.0](LICENSE)。第三方软件、预训练模型和用户照片不由本项目重新授权；安装、分发模型时应保留其许可证与来源说明。

| 组件                  | 用途                         | 上游说明                                                                                                                    |
| --------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Human 3.3.6           | 浏览器本地人脸特征、离线索引 | [代码与 MIT 许可证](https://github.com/vladmandic/human)、[模型来源与署名](https://github.com/vladmandic/human/wiki/Models) |
| OpenCV Zoo YuNet      | 缩略图人脸取景               | [固定模型与校验值](models/README.md)、[模型 MIT 许可证](models/LICENSE.yunet)                                               |
| TensorFlow.js         | Human 的推理运行时           | [上游仓库](https://github.com/tensorflow/tfjs)                                                                              |
| rawpy / LibRaw        | NEF 离线转 JPG               | [rawpy](https://github.com/letmaik/rawpy)、[LibRaw](https://www.libraw.org/)                                                |
| Pillow、OpenCV、NumPy | 图片处理                     | 版本范围见 `requirements.txt`                                                                                               |
| sharp                 | 离线索引解码、缩放           | 版本与传递依赖见 `package-lock.json`                                                                                        |
| qrcode                | 本地生成分享二维码           | 版本范围见 `requirements.txt`                                                                                               |

仓库不包含模型权重。YuNet 由脚本从固定上游版本下载并校验 SHA-256；Human 的所需模型随 npm 依赖安装，在构建时复制到网站输出。Human 模型的原始出处和限制以对应上游模型说明为准，不应把本项目的 MITNC-1.0 许可理解成对全部模型、训练数据或照片的授权。

## 随站点分发的文件

两种构建器都将项目原始许可证复制为站点根目录的 `LICENSE.txt`。新版照片库还在 `vendor/` 下提供 `HUMAN-LICENSE.txt` 和 `THIRD-PARTY.md`。分发网站时请保留这些文件。

新版构建器从 `@vladmandic/human@3.3.6` 的 `models/` 复制三组 JSON 和二进制权重。下面是 [Human 模型说明](https://github.com/vladmandic/human/wiki/Models)中对应的来源。

- `blazeface` 用于人脸检测，源自 MediaPipe BlazeFace。
- `facemesh` 用于人脸关键点定位，源自 MediaPipe FaceMesh。
- `faceres` 用于特征提取，源自 [HSE FaceRes](https://github.com/av-savchenko/HSE_FaceRec_tf)。

Human 的代码许可和模型权重的授权范围应分别核对。重新打包或商用前，请按实际分发的模型版本确认上游许可和署名要求。

公开仓库不包含用户照片、人脸特征、赞赏码、线上目录或运行状态。
