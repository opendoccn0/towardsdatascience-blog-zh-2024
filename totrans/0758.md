# 月球陨石坑检测：太空中的计算机视觉

> [原文：[`towardsdatascience.com/lunar-crater-detection-computer-vision-in-space-04e1ee416826`](https://towardsdatascience.com/lunar-crater-detection-computer-vision-in-space-04e1ee416826)]

![月球表面合成图像，距离阿波罗 11 号着陆点约 250 公里，使用 threejs_synthetic_moon 生成](img/e8532761871b19627acd54eb312a2b5c.png)

月球表面合成图像，距离阿波罗 11 号着陆点约 250 公里，使用 threejs_synthetic_moon 生成

> **不是 Medium 会员？免费访问此文章[这里](https://medium.com/towards-data-science/lunar-crater-detection-computer-vision-in-space-04e1ee416826?sk=f28556b494ea3134959b296610478aff)**

在这篇文章中，我们将为月球轨道航天器的基于陨石坑的光学导航系统开发一个陨石坑检测算法（CDA）。自主陨石坑光学导航系统的目的是从观测到的陨石坑表面的陨石坑边缘估计航天器的位置和姿态。

在航天器中，光学导航系统的使用已经得到确立[1]。星跟踪器，一种光学导航仪器，自 1959 年以来就已经部署在地球大气层外[2]。星跟踪器通过捕捉周围星场的图像，识别图像中的已知恒星，并将这些恒星的位置与天体目录进行比较，从而确定航天器的姿态。

目前在月球轨道航天器的导航、制导和控制（GNC）中使用的地面系统正在变得超负荷。随着在月球轨道上运行的航天器数量的增加，对这些地面系统的需求将继续增长。随着本十年对载人航天器和无人航天器重返月球的关注增加，对于在月球轨道和表面长期存在，自主确定航天器状态的方法变得越来越重要。

> [**使用 Python 和 Twitter 实时跟踪 Artemis I**](https://betterprogramming.pub/tracking-artemis-i-in-near-real-time-using-python-and-twitter-118f067da3d7)

基于不变量理论，Christian 等人[3]对一般陨石坑识别问题进行了数学上的严格处理。他们表明，通过计算陨石坑边缘的三元组的投影不变量，并将这些不变量与陨石坑目录进行匹配，可以直接估计航天器的位置和姿态。

在这篇文章中，我们专注于从月球表面图像中提取陨石坑边缘的上游计算机视觉任务。使用`THREE.js`，我们开发了一个生成月球表面合成图像的应用程序，并提出了一种基于分割的新 CDA。最后，我们讨论了改进算法的下一步计划。

用于生成合成月球表面图像和本文开发的 CDAs 的`THREE.js`应用程序的代码可以从各自的 GitHub 仓库[4, 5]获取。

* * *

## 陨石坑检测算法

已开发出许多用于自动识别和分析月球表面特征的 CDAs（Crater Detection Algorithms）。其中两个建立良好且公开可用的模型是 DeepMoon [6] 和 PyCDA（PyCrater Detection Algorithm）[7]。

DeepMoon 是一个基于 TensorFlow 的流水线，用于训练卷积神经网络（CNNs）以确定图像中陨石坑的位置和半径。PyCDA 也使用 CNN 进行陨石坑检测。两者都输出像素坐标 `x`、`y` 和陨石坑半径 `r`。

DeepMoon 和 PyCDA 都依赖于 CNN（卷积神经网络）进行陨石坑检测。训练 CNN 的过程计算成本高昂，并且需要我们首先生成标记的训练数据。此外，这些 CDAs 仅输出陨石坑位置和半径。在低入射角下观察到的陨石坑，投影为椭圆到观测者，这种方法不足以描述。

本文开发的 CDAs 与 DeepMoon 和 PyCDA 不同，因为它不依赖于 CNN 进行陨石坑检测。相反，本文中提出的 CDAs 基于图像分割。我们新的 CDAs 结构如下：

1.  输入月球表面的图像

1.  使用分割模型，分割图像

1.  将椭圆拟合到分割图像中的每个掩码

1.  根据椭圆面积与分割面积的比例确定每个掩码是否为陨石坑

1.  将候选陨石坑输出到具有列标题 `x`、`y`、`majorAxis`、`minorAxis` 和 `angle` 的表中

### 在月球轨道中生成合成图像

![threejs_synthetic_moon 的截图](img/6c0d86bdce9db7e492a24479bd16a4e1.png)

threejs_synthetic_moon 的截图

由于访问限制、光照条件的变化以及观测者位置和姿态的未知，仅从月球的真实图像中获取月球表面图像数据集将非常昂贵且不切实际。因此，开发一个可以生成月球表面合成图像的模拟环境是开发 CDAs 的重要第一步。

生成合成图像为在不同视角和不同光照条件下构建月球图像数据库提供了一种经济有效的解决方案。

通过在模拟环境中生成图像，我们能够精确地了解相机位置和姿态。自主陨石坑光学导航系统最终的目标是估计这些值，因此对这些值的准确知识对于评估开发算法的准确性至关重要。

通过使用月球表面的合成图像，还可以模拟整个航天器飞行场景，为基于自主陨石坑导航系统的整体测试环境提供支持。

许多 3D 软件工具都可以用来生成月球表面的合成图像。在这里，我们将使用`THREE.js`构建一个可以在浏览器中运行的 3D 应用程序。我们将称之为`threejs_synthetic_moon`。使用`THREE.js`可以编程构建 3D 场景并添加自定义控件来导航。

构建应用程序，我们首先需要获取渲染月球所需的纹理。我们需要一个用于着色月球表面的颜色图，一个用于将纹理投影到球体顶点的位移图，以及一个用于修改表面光照（即模拟阴影）的法线图。

![threejs_synthetic_moon 中使用的计算法线图的特写](img/8cfc17d8d39a53181e544cc9abd98c67.png)

threejs_synthetic_moon 中使用的计算法线图的特写

美国宇航局在其[CGI 月球套件](https://svs.gsfc.nasa.gov/cgi-bin/details.cgi?aid=4720) [8]中提供了颜色和位移图，分辨率分别为 27360×13680 和 23040×11520。我在网上找不到高分辨率的法线图，所以我决定自己通过位移图计算一个，感兴趣的读者可以在`threejs_synthetic_moon`仓库[4]中找到用于此的脚本。

对于控件，我们需要一种简单的方法来在月球周围导航并修改光照条件，以便我们可以生成逼真的月球表面图像。`dat.gui` [9]提供了一个轻量级的图形用户界面，可用于在 JavaScript 应用程序中更改变量。使用此工具，我们添加了`lightControls`（位置和强度）、`cameraControls`（位置和旋转）和`meshControls`（旋转、位移和法线比例）。实现这些控件后，可以快速在月球周围导航并拍摄所有想要的图片——一种撞击坑的月球探险。

应用程序逻辑全部包含在`main.js`文件中：

```py
import * as THREE from 'three';
import * as dat from 'dat.gui';

// Helper function to convert spherical coordinates to cartesian coordinates
function sphericalToCartesian(longitude, latitude, radius) {
    const phi = (90 - latitude) * (Math.PI / 180);
    const theta = (360 - longitude) * (Math.PI / 180);

    const x = radius * Math.sin(phi) * Math.cos(theta);
    const y = radius * Math.cos(phi);
    const z = radius * Math.sin(phi) * Math.sin(theta);

    return { x, y, z };
}

// Setup scene, renderer, camera and light
const scene = new THREE.Scene();

const renderer = new THREE.WebGLRenderer({
    antialias: true,
    encoding: THREE.sRGBEncoding,
    toneMapping: THREE.ACESFilmicToneMapping
});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 10000);
camera.position.z = 3000;
camera.setFocalLength(35);
let cameraControlsObject = {
    longitude: 0,
    latitude: 0,
    radius: 3000,
    lookAtCenter: true,
    rotationX: 0,
    rotationY: 90,
    rotationZ: 0,
};

const light = new THREE.DirectionalLight(0xffffff, 5)
light.position.set(2000, 0, 2000);
light.castShadow = true;
light.shadow.mapSize.width = 2048;
scene.add(light);
let lightControlsObject = { longitude: 0, latitude: 0, intensity: 5};

// Setup moon mesh
const geometry = new THREE.SphereGeometry(1728.28, 4000, 2000);
const textureLoader = new THREE.TextureLoader();
const texture = textureLoader.load('/moon_texture.png');
const displacement = textureLoader.load('/scaled_moon_displacement.png');
const normal = textureLoader.load('/moon_normal_map.png');

texture.minFilter = THREE.LinearFilter;
displacement.minFilter = THREE.LinearFilter;
normal.minFilter = THREE.LinearFilter;

const scale = 19.87;

const material = new THREE.MeshLambertMaterial({
    color: 0xffffff,
    map: texture,
    displacementMap: displacement,
    displacementScale: scale,
    normalMap: normal,
    normalScale: new THREE.Vector2(1.0, 1.0),
    reflectivity: 0,
    shininess: 0
});

const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
const meshControlsObject = { rotationX: 0, rotationY: 0, rotationZ: 0, displacementScale: scale, normalScale: 1.0 };

// Setup GUI controls
const gui = new dat.GUI();

// Light controls
const lightControls = gui.addFolder('Light Controls');
const lightLongitude = lightControls.add(lightControlsObject, 'longitude', -180, 180).name('Longitude');
const lightLatitude = lightControls.add(lightControlsObject, 'latitude', -90, 90).name('Latitude');
const lightIntensity = lightControls.add(lightControlsObject, 'intensity', 0, 10).name('Intensity');
lightControls.open();

// Camera controls
const cameraControls = gui.addFolder('Camera Controls');
const cameraLongitude = cameraControls.add(cameraControlsObject, 'longitude', -180, 180).name('Longitude');
const cameraLatitude = cameraControls.add(cameraControlsObject, 'latitude', -90, 90).name('Latitude');
const cameraRadius = cameraControls.add(cameraControlsObject, 'radius', 0, 10000).name('Radius');
const cameraLookAtCenter = cameraControls.add(cameraControlsObject, 'lookAtCenter').name('Look At Center');
const cameraRotationX = cameraControls.add(cameraControlsObject, 'rotationX', -180, 180).name('X Rotation');
const cameraRotationY = cameraControls.add(cameraControlsObject, 'rotationY', -180, 180).name('Y Rotation');
const cameraRotationZ = cameraControls.add(cameraControlsObject, 'rotationZ', -180, 180).name('Z Rotation');
cameraControls.open();

// Mesh controls
const meshControls = gui.addFolder('Mesh Controls');
const meshRotationX = meshControls.add(meshControlsObject, 'rotationX', -180, 180).name('X Rotation');
const meshRotationY = meshControls.add(meshControlsObject, 'rotationY', -180, 180).name('Y Rotation');
const meshRotationZ = meshControls.add(meshControlsObject, 'rotationZ', -180, 180).name('Z Rotation');
const displacementScale = meshControls.add(meshControlsObject, 'displacementScale', 0, 2000).name('Displacement Scale');
const normalScale = meshControls.add(meshControlsObject, 'normalScale', 0, 10).name('Normal Scale');
meshControls.open();

// Function to update light controls from GUI sliders
function updateLightControlsFromGUI() {
    const longitude = lightLongitude.getValue();
    const latitude = lightLatitude.getValue();
    const radius = 1;
    light.intensity = lightIntensity.getValue();
    const { x, y, z } = sphericalToCartesian(longitude, latitude, radius);
    light.position.x = x;
    light.position.y = y;
    light.position.z = z;
}

// Function to enable/disable camera rotation controls based on the value of lookAtCenter
function toggleCameraControls(enabled) {
    cameraRotationX.__li.style.pointerEvents = enabled ? 'auto' : 'none';
    cameraRotationY.__li.style.pointerEvents = enabled ? 'auto' : 'none';
    cameraRotationZ.__li.style.pointerEvents = enabled ? 'auto' : 'none';
}

// Function to update camera controls from GUI sliders
function updateCameraPositionControlsFromGUI() {
    const longitude = cameraLongitude.getValue();
    const latitude = cameraLatitude.getValue();
    const radius = cameraRadius.getValue();
    const { x, y, z } = sphericalToCartesian(longitude, latitude, radius);
    camera.position.x = x;
    camera.position.y = y;
    camera.position.z = z;
    const lookAtCenter = cameraLookAtCenter.getValue();
    if (lookAtCenter) {
        camera.lookAt(0, 0, 0);
    }
    toggleCameraControls(!lookAtCenter)
    camera.updateProjectionMatrix();
}

// Function to update camera rotation controls from GUI sliders
function updateCameraRotationControlsFromGUI() {
    const rotationX = cameraRotationX.getValue();
    const rotationY = cameraRotationY.getValue();
    const rotationZ = cameraRotationZ.getValue();
    camera.rotation.x = rotationX * Math.PI/180;
    camera.rotation.y = rotationY * Math.PI/180;
    camera.rotation.z = rotationZ * Math.PI/180;
    camera.updateProjectionMatrix();
}

// Function to update material controls from GUI sliders
function updateMeshControlsFromGUI() {
    const rotationX = meshRotationX.getValue();
    const rotationY = meshRotationY.getValue();
    const rotationZ = meshRotationZ.getValue();
    const normalScaleValue = normalScale.getValue();
    mesh.rotation.x = rotationX * Math.PI/180;
    mesh.rotation.y = rotationY * Math.PI/180;
    mesh.rotation.z = rotationZ * Math.PI/180;
    material.displacementScale = displacementScale.getValue();
    material.normalScale = new THREE.Vector2(normalScaleValue, normalScaleValue);
}

// Event listeners for GUI control changes
lightLongitude.onChange(updateLightControlsFromGUI);
lightLatitude.onChange(updateLightControlsFromGUI);
lightIntensity.onChange(updateLightControlsFromGUI);

cameraLongitude.onChange(updateCameraPositionControlsFromGUI);
cameraLatitude.onChange(updateCameraPositionControlsFromGUI);
cameraRadius.onChange(updateCameraPositionControlsFromGUI);
cameraLookAtCenter.onChange(updateCameraPositionControlsFromGUI);

cameraRotationX.onChange(updateCameraRotationControlsFromGUI);
cameraRotationY.onChange(updateCameraRotationControlsFromGUI);
cameraRotationZ.onChange(updateCameraRotationControlsFromGUI);

meshRotationX.onChange(updateMeshControlsFromGUI);
meshRotationY.onChange(updateMeshControlsFromGUI);
meshRotationZ.onChange(updateMeshControlsFromGUI);
displacementScale.onChange(updateMeshControlsFromGUI);
normalScale.onChange(updateMeshControlsFromGUI);

function animate() {
    requestAnimationFrame(animate);
    renderer.render(scene, camera);
}
animate();
```

要在本地运行应用程序，首先下载并生成纹理——请参阅 GitHub 仓库[4]中的说明，然后从`threejs_synthetic_moon`目录运行`npx vite`，并在浏览器中打开`localhost:5173`。

### 图像分割

图像分割是将数字图像分割成多个图像段或掩码的过程。图像分割的目的是通过识别图像中的对象来从图像中提取意义。图像分割是一种广泛使用的计算机视觉技术。

![使用 Segment Anything Model 分割的杂志封面图像](img/2e85690f762e9e82eabed6d7f308fe93.png)

使用 Segment Anything Model 分割的杂志封面图像

Segment Anything Model（SAM）由 Meta 于 2023 年 4 月发布[10]。该模型在包含 10 亿个掩码和 1100 万张图像的数据集[11]上进行了训练，是目前最先进的图像分割模型之一。SAM 最令人兴奋的功能之一是其零样本泛化。这允许模型在不进行额外训练的情况下识别不熟悉的对象和图像。

在没有专门训练一个模型来检测月球图像中的陨石坑（这是一个计算密集型任务）的情况下，我们利用 SAM 的零样本泛化来帮助识别陨石坑。

### 在月球图像中寻找陨石坑

在我们开始检测月球图像中的陨石坑之前，我们首先需要分割图像。为了说明 CDA 的各个阶段，可视化每个阶段的图像数据是有用的。为此，我们将使用这个 1500 x 1500 像素的图像，该图像使用 `threejs_synthetic_moon` 生成：

![使用 threejs_synthetic_moon 生成的月球表面图像](img/9b9266f9ed446855e62ff7e7d25c6914.png)

使用 threejs_synthetic_moon 生成的月球表面图像

我们将使用 SAM 模型来分割图像。将所有用于分割图像的必要内容封装到一个单独的类中是很方便的。我们将把这个类命名为 `SamSegmentor`：

```py
from segment_anything import sam_model_registry, SamAutomaticMaskGenerator

from src.constants import DEVICE

class SamSegmentor:
    def __init__(self, checkpoint_path='src/sam_vit_h_4b8939.pth', model_type='vit_h'):
        self.checkpoint_path = checkpoint_path
        self.model_type = model_type
        self.model = sam_model_registryself.model_type.to(device=DEVICE)
        self.mask_generator = SamAutomaticMaskGenerator(self.model)
```

使用 `SamSegmentor` 实现，CDA 的第一部分可以只用六行代码完成。我们将使用 `cv2` 包来读取和写入文件中的图像，并使用 `supervision` 包来标注分割后的图像：

```py
import argparse
import cv2
import supervision as sv

from src.segmentors import SamSegmentor

def main(input_path):
    # Initialize the segmentor
    segmentor = SamSegmentor()

    # Load the input image
    image = cv2.imread(input_path)

    # Generate masks using the segmentor
    results = segmentor.mask_generator.generate(image)
    detections = sv.Detections.from_sam(sam_result=results)
    annotated_image = sv.MaskAnnotator().annotate(scene=image.copy(), detections=detections)

    # Output the annotated image
    cv2.imwrite(f"{input_path.split('.')[0]}_segmented.png", annotated_image)
```

分割示例图像产生了 163 个遮罩。在这些遮罩中，有不同类型的混合。许多是定义良好的陨石坑，一些是重叠的陨石坑，一些是单个遮罩中的陨石坑集群，还有一些是其他类型的表面特征。

![带有 SAM 遮罩的月球表面图像](img/a7a8d30a23a49e84632a70c68f0d8a14.png)

带有 SAM 遮罩的月球表面图像

接下来，我们需要一种方法来确定一个遮罩是否是陨石坑。我们希望拒绝任何不是陨石坑的遮罩。我们还希望拒绝任何是陨石坑集群的遮罩，因为我们无法可靠地将椭圆拟合到这种遮罩的陨石坑边缘。

为了做到这一点，我们将对每个遮罩拟合一个椭圆，并拒绝任何面积大于或小于某个阈值的遮罩。这样，我们可以快速构建一个陨石坑候选者的列表。为此，我们实现了 `EllipseFilter` 类，它接受上面积阈值和下面积阈值，并通过 `filter_ellipses` 方法计算椭圆：

```py
import numpy as np
import cv2
import pandas as pd

class EllipseFilter:
    def __init__(self, lower_area_threshold_ratio=0.95, upper_area_threshold_ratio=1.05):
        self.lower_area_threshold_ratio = lower_area_threshold_ratio
        self.upper_area_threshold_ratio = upper_area_threshold_ratio
        self.ellipse_data = []

    def filter_ellipses(self, detections):
        for mask in detections.mask:
            mask_uint8 = mask.astype(np.uint8) * 255
            contours, _ = cv2.findContours(mask_uint8, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
            if contours:
                ellipse = cv2.fitEllipse(contours[0])
                mask_area = np.sum(mask)
                ellipse_area = np.pi * ellipse[1][0] * ellipse[1][1] / 4.0
                area_ratio = mask_area / ellipse_area
                if self.lower_area_threshold_ratio <= area_ratio <= self.upper_area_threshold_ratio:
                    x, y = ellipse[0]
                    major_axis = ellipse[1][0]
                    minor_axis = ellipse[1][1]
                    angle = ellipse[2]
                    self.ellipse_data.append({'x': x, 'y': y, 'majorAxis': major_axis, 'minorAxis': minor_axis, 'angle': angle})
        return pd.DataFrame(self.ellipse_data)
```

在主函数中，我们将保存一个陨石坑候选者的列表和一个带有叠加椭圆的图像到文件中。然后我们可以可视化 CDA 的最终输出：

![带有拟合椭圆的月球表面图像](img/618724dd833f2f1e9b285f6230550ef1.png)

带有拟合椭圆的月球表面图像

CDA 成功地将 65 个椭圆拟合到分割示例输入图像中的 163 个遮罩上。

这是 CDA 的完整代码：

```py
import argparse
import cv2
import supervision as sv

from src.segmentors import SamSegmentor
from src.filters import EllipseFilter
from src.utils import plot_ellipses_on_image

def main(input_path):
    # Initialize the segmentor and ellipse filter
    segmentor = SamSegmentor()
    ellipseFilter = EllipseFilter()

    # Load the input image
    image = cv2.imread(input_path)

    # Generate masks using the segmentor
    results = segmentor.mask_generator.generate(image)
    detections = sv.Detections.from_sam(sam_result=results)
    annotated_image = sv.MaskAnnotator().annotate(scene=image.copy(), detections=detections)

    # Filter the ellipses
    ellipse_df = ellipseFilter.filter_ellipses(detections)

    # Print the number of masks and ellipses
    print(f"{len(detections.mask)} masks")
    print(f"{len(ellipse_df)} ellipses")

    # Save ellipses_df to a CSV file
    ellipse_df.to_csv(f"{input_path.split('.')[0]}_ellipses.csv")

    # Output the annotated image and image with overlaid ellipses
    cv2.imwrite(f"{input_path.split('.')[0]}_segmented.png", annotated_image)
    plot_ellipses_on_image(image, ellipse_df, f"{input_path.split('.')[0]}_ellipses.png")

if __name__ == "__main__":
    parser = argparse.ArgumentParser()

    parser.add_argument('input_path', type=str, help='Path to input image')

    args = parser.parse_args()

    main(args.input_path)
```

* * *

## 示例

从单个示例中无法确定 CDA 的准确性。照明、相机姿态和相机位置都是影响 CDA 准确性的因素。在本节中，我们展示了几个不同的示例，并使用遮罩数量、拟合椭圆数量和良好陨石坑候选者数量来评估 CDA 的准确性。

我们将“良好坑候选者”定义为在检查时，其轮廓与坑缘非常接近的椭圆。这个定义是主观的，因此在决定一个椭圆是否是良好坑候选者时，我们采取了保守的方法。

下面的每个示例都显示了原始图像、叠加了 SAM 掩码的图像和叠加了拟合椭圆的图像。为了能够重新创建每个图像，每个示例的标题包含了在`threejs_synthetic_moon`中使用的设置。这些是光经度[度]和纬度[度]以及相机经度[度]、纬度[度]、半径（从月球中心起）[千米]、x 旋转[度]、y 旋转[度]和 z 旋转[度]。所有其他设置都采用默认值。

![示例 1— 光经度：0，纬度：0；相机经度：0，纬度：0，半径：5000，x 旋转：0，y 旋转：90，z 旋转：0](img/8fd03dfc284029f7ee82d1937263ad7d.png)

示例 1— 光经度：0，纬度：0；相机经度：0，纬度：0，半径：5000，x 旋转：0，y 旋转：90，z 旋转：0

![示例 2— 光经度：30，纬度：0；相机经度：90，纬度：-20，半径：3500，x 旋转：-30，y 旋转：170，z 旋转：0](img/6cf35dff10a2e379fe9a4fc8d6c58c8a.png)

示例 2— 光经度：30，纬度：0；相机经度：90，纬度：-20，半径：3500，x 旋转：-30，y 旋转：170，z 旋转：0

![示例 3— 光经度：0，纬度：0；相机经度：-30，纬度：0，半径：2500，x 旋转：0，y 旋转：90，z 旋转：0](img/bbc9af75eb030bbee56efe6cae2647a5.png)

示例 3— 光经度：0，纬度：0；相机经度：-30，纬度：0，半径：2500，x 旋转：0，y 旋转：90，z 旋转：0

![示例 4 - 光经度：165，纬度：0；相机经度：70，纬度：10，半径：2500，x 旋转：0，y 旋转：130，z 旋转：0](img/38addd9a388a43191a86aa0f2d328d54.png)

示例 4 – 光经度：165，纬度：0；相机经度：70，纬度：10，半径：2500，x 旋转：0，y 旋转：130，z 旋转：0

![示例 1 到 5 的掩码、椭圆和良好坑候选者的数量](img/18cae94faa99fbd8bbbb8ec5bc14c24f.png)

示例 1 到 5 的掩码、椭圆和良好坑候选者的数量

在不同的光照、相机姿态和相机位置下，示例图像中检测到的掩码数量在 25 到 182 之间。为了量化 CDA 的准确性，我们计算了椭圆中作为良好坑候选者的百分比。对于所展示的示例，这个比例在 77%（示例 3）到 85.5%（示例 1）之间。

***

## 摘要

在本文中，我们开发了一种 CDA（Crater Detection Algorithm，坑洞检测算法），用于在月球表面图像中准确识别坑缘。最终目标是利用这些检测到的坑缘作为输入，用于一个基于坑的自主导航系统，以估计在像月球这样的坑洞天体轨道上的航天器的位置和姿态。

我们还构建了`threejs_synthetic_moon`，一个基于网络的 3D 应用程序，用于生成月球表面的合成图像，这些图像可以用作 CDA 的输入。

CDA 利用分割模型对月球图像进行分割，将椭圆拟合到结果掩码中，并根据掩码与椭圆面积的比率评估每个掩码作为坑候选者的适宜性。

定性观察表明，基于零样本分割的通用方法在提取与示例图像中陨石坑对齐的掩码方面做得很好。掩码有时会拾取陨石坑簇或其他类型的表面特征。使用拟合椭圆方法，我们拒绝了大多数这些“坏”掩码。

算法的初步测试显示出有希望的结果，在本文中展示的 4 张示例图像中，77% 到 85.5% 的拟合椭圆被识别为好的陨石坑候选者。应进行进一步测试，以更好地量化 CDA 的准确性和适用性。

在 threejs_synthetic_moon 和 CDA 本身中仍有几个方面可以改进。

在 `threejs_synthetic_moon` 中，使用的纹理是从 23040×11520（位移和法线图）和 27360×13680（颜色图）缩小到 16384×8192 的，这是由浏览器对最大纹理大小的限制造成的。因此，我们可以使用应用程序生成的图像的保真度受到限制。解决这个问题的一个方法是实现一个细节层次模型，这样当我们放大时，我们加载局部高细节纹理，而不是用单个非常大的纹理包裹整个表面。

CDA 可以以多种方式实现：

1.  算法速度可以提升。算法的分割阶段到目前为止是最耗计算资源的。幸运的是，存在几种比 SAM 更快的替代分割模型。如果要在航天器上的真实自主陨石坑光学导航系统中使用 CDA，这一点尤为重要。

1.  虽然分割模型在示例图像中很好地提取了与陨石坑对齐的掩码，但它也经常错过其他部分。这可以通过在月球图像的陨石坑掩码上微调分割模型来解决。

1.  增加被识别为好的陨石坑候选者的椭圆百分比是可取的。解决这个问题的方法之一是引入额外的过滤器来筛选陨石坑候选者。例如，我们可以利用 CNN 来实现这一目的。

当我开始写这篇文章时，我有一个想法，即使用分割模型来驱动 CDA。我并没有计划在实现 CDA 的基础上构建一个完整的 THREE.js 应用程序。通过这样做，我学到了很多，希望你现在读到文章的结尾时也能说同样的话。

> **喜欢阅读这篇文章吗？**
> 
> 关注 和 订阅 以获取更多此类内容 - 与您的网络分享 - 在您自己的项目中探索像这里展示的计算机视觉任务。

*所有图像除非另有说明，均为作者所有。*

## 参考文献

[1] Owen, W.M. (2011). [光学导航方法](https://dataverse.jpl.nasa.gov/dataset.xhtml?persistentId=hdl:2014/41942). *JPL 开放存档*

[2] Kollsman Instrument Corp. (1970). [Spacecraft star trackers](https://ntrs.nasa.gov/citations/19700029405). *NASA SP-8026*

[3] Christian, J. A., Derksen, H., & Watkins, R. (2020). [Lunar Crater Identification in Digital Images](https://arxiv.org/abs/2009.01228). *arXiv, 2009.01228*

[4] GitHub (2024), [threejs_synthetic_moon](https://github.com/c-bruce/threejs_synthetic_moon)

[5] GitHub (2024), [imseg_cda](https://github.com/c-bruce/imgseg_cda)

[6] GitHub (2018), [DeepMoon](https://github.com/silburt/DeepMoon)

[7] GitHub (2019), [PyCDA](https://github.com/AlliedToasters/PyCDA)

[8] NASA (2024), [CGI Moon Kit](https://svs.gsfc.nasa.gov/cgi-bin/details.cgi?aid=4720)

[9] GitHub (2022), [dat.gui](https://github.com/dataarts/dat.gui)

[10] Meta, [Segment Anything Model](https://segment-anything.com/) (2023)

[11] Kirillov, A., Mintun, E., Ravi, N., Mao, H., Rolland, C., Gustafson, L., Xiao, T., Whitehead, S., Berg, A. C., Lo, W.-Y., Dollár, P., & Girshick, R. (2023). [Segment Anything](https://arxiv.org/abs/2304.02643). *arXiv, 2304.02643*
