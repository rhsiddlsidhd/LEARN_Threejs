# Chapter 2: Three.js 씬(Scene) 구성 요소 심화

Chapter 1에서 배운 기본적인 씬 구성(Scene, Camera, Renderer), 조명, 애니메이션의 기초 위에 Chapter 2에서는 씬을 더욱 풍부하고 동적으로 만드는 방법을 다룹니다. Chapter 1과 겹치는 내용은 제외하고 Chapter 2에서 새롭게 등장한 개념들을 위주로 정리합니다.

---

## 1. 씬(Scene) 다루기 (`01-basic-scene.html`, `02-foggy-scene.html`, `03-forced-materials.html`)

### 동적 객체 추가 및 제거
- `scene.add(object)`: 씬에 객체를 추가합니다.
- `scene.remove(object)`: 씬에서 객체를 제거합니다.
- `scene.children`: 씬에 포함된 모든 자식 객체의 배열입니다. 이를 통해 씬 내부의 객체에 접근할 수 있습니다.

```javascript
// GUI 컨트롤을 통해 큐브를 동적으로 추가하고 제거하는 예시
var controls = new function () {
    this.numberOfObjects = scene.children.length;

    this.removeCube = function () {
        var allChildren = scene.children;
        var lastObject = allChildren[allChildren.length - 1];
        if (lastObject instanceof THREE.Mesh) {
            scene.remove(lastObject);
            this.numberOfObjects = scene.children.length;
        }
    };

    this.addCube = function () {
        var cubeSize = Math.ceil((Math.random() * 3));
        var cubeGeometry = new THREE.BoxGeometry(cubeSize, cubeSize, cubeSize);
        var cubeMaterial = new THREE.MeshLambertMaterial({color: Math.random() * 0xffffff});
        var cube = new THREE.Mesh(cubeGeometry, cubeMaterial);
        // ... (큐브 위치 설정)
        scene.add(cube);
        this.numberOfObjects = scene.children.length;
    };
};
```

### 씬 순회 (Traversing)
`scene.traverse(callback)` 함수를 사용하면 씬 그래프의 모든 객체(자식 객체 포함)를 순회하며 콜백 함수를 실행할 수 있습니다. 특정 조건을 만족하는 객체 그룹에 대해 일괄적으로 작업을 적용할 때 유용합니다.

```javascript
// 씬을 순회하며 Plane을 제외한 모든 Mesh를 회전시키는 예시
scene.traverse(function (e) {
    if (e instanceof THREE.Mesh && e != plane) {
        e.rotation.x += controls.rotationSpeed;
        e.rotation.y += controls.rotationSpeed;
        e.rotation.z += controls.rotationSpeed;
    }
});
```

### 안개 효과 (Fog)
`scene.fog` 속성을 설정하여 씬에 안개 효과를 추가할 수 있습니다. 안개는 멀리 있는 객체를 희미하게 만들어 원근감을 강조합니다.

- `THREE.Fog(color, near, far)`: 카메라로부터 `near` 거리에서 안개가 시작되어 `far` 거리에서 완전히 불투명해지는 선형 안개입니다.
- `THREE.FogExp2(color, density)`: 카메라로부터의 거리에 따라 지수적으로 농도가 짙어지는 안개입니다.

```javascript
// 선형 안개 추가
scene.fog = new THREE.Fog(0xffffff, 0.015, 100);

// 지수 안개 추가
// scene.fog = new THREE.FogExp2( 0xffffff, 0.015 );
```

### 재질 오버라이드 (Override Material)
`scene.overrideMaterial` 속성을 사용하면 씬의 모든 객체가 개별적으로 가진 재질을 무시하고, 지정된 하나의 재질로 렌더링하도록 강제할 수 있습니다. 씬 전체의 재질을 한 번에 테스트하거나 특정 시각 효과(예: 모든 객체를 흰색으로 렌더링)를 줄 때 유용합니다.

```javascript
// 씬의 모든 객체를 흰색의 Lambert 재질로 렌더링
scene.overrideMaterial = new THREE.MeshLambertMaterial({color: 0xffffff});
```

---

## 2. 지오메트리(Geometry)와 메쉬(Mesh) (`04-geometries.html` ~ `06-mesh-properties.html`)

### 다양한 지오메트리
Three.js는 기본적인 `Box`, `Sphere`, `Plane` 외에도 매우 다양한 종류의 지오메트리를 제공합니다.
- `THREE.CylinderGeometry`: 원기둥
- `THREE.IcosahedronGeometry`: 정이십면체
- `THREE.ConvexGeometry`: 여러 점들을 감싸는 볼록한 형태
- `THREE.LatheGeometry`: 2D 점들의 집합을 축을 중심으로 회전시켜 만든 3D 형태
- `THREE.OctahedronGeometry`: 정팔면체
- `THREE.ParametricGeometry`: 수학적 함수를 기반으로 생성
- `THREE.TetrahedronGeometry`: 정사면체
- `THREE.TorusGeometry`: 도넛 모양
- `THREE.TorusKnotGeometry`: 매듭 모양

### 커스텀 지오메트리
`THREE.Geometry` 객체를 생성하고, 정점(`vertices`)과 면(`faces`)을 직접 정의하여 자신만의 독특한 모양을 만들 수 있습니다.

```javascript
var vertices = [
    new THREE.Vector3(1, 3, 1),
    new THREE.Vector3(1, 3, -1),
    // ... (나머지 정점 6개)
];

var faces = [
    new THREE.Face3(0, 2, 1), // 정점 인덱스 0, 2, 1을 사용하여 삼각형 면을 생성
    new THREE.Face3(2, 3, 1),
    // ... (나머지 면들)
];

var geom = new THREE.Geometry();
geom.vertices = vertices;
geom.faces = faces;
geom.computeFaceNormals(); // 조명을 올바르게 계산하기 위해 면의 법선 벡터를 계산
```

### 메쉬(Mesh) 속성 제어
`THREE.Mesh` 객체의 다양한 속성을 제어하여 객체의 상태를 변경할 수 있습니다.

- `position`, `rotation`, `scale`: 객체의 위치, 회전, 크기를 나타내는 `Vector3` 객체. `mesh.position.x = 10;` 와 같이 각 축에 대해 개별적으로 제어할 수 있습니다.
- `translateX(distance)`, `translateY(distance)`, `translateZ(distance)`: 객체의 **로컬 좌표계**를 기준으로 특정 축 방향으로 이동시킵니다.
- `visible`: `true` 또는 `false` 값을 설정하여 객체를 씬에 보이거나 숨길 수 있습니다.

---

## 3. 카메라(Camera) 심화 (`07-both-cameras.html`, `08-cameras-lookat.html`)

### 직교 카메라 (Orthographic Camera)
`THREE.PerspectiveCamera`(원근 카메라)와 달리 `THREE.OrthographicCamera`(직교 카메라)는 원근감이 없습니다. 객체는 카메라와의 거리에 상관없이 항상 같은 크기로 보이며, 주로 2D 게임이나 CAD 프로그램과 같은 화면을 만드는 데 사용됩니다.

```javascript
// 원근 카메라에서 직교 카메라로 전환하는 예시
if (camera instanceof THREE.PerspectiveCamera) {
    // OrthographicCamera(left, right, top, bottom, near, far)
    camera = new THREE.OrthographicCamera(window.innerWidth / -16, window.innerWidth / 16, window.innerHeight / 16, window.innerHeight / -16, -200, 500);
    // ... (카메라 위치 및 방향 설정)
} else {
    // 다시 원근 카메라로 전환
    camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
    // ... (카메라 위치 및 방향 설정)
}
```

### `camera.lookAt()` 동적 제어
`camera.lookAt(vector)` 메소드를 사용하면 카메라가 항상 특정 `Vector3` 위치를 바라보도록 할 수 있습니다. 이를 애니메이션 루프 안에서 사용하면, 움직이는 특정 지점이나 객체를 카메라가 계속 따라다니게 만들 수 있습니다.

```javascript
// 애니메이션 루프 내에서 카메라가 계속 특정 지점을 바라보게 함
var step = 0;
function render() {
    step += 0.02;
    var x = 10 + ( 100 * (Math.sin(step)));
    // 카메라가 (x, 10, 0) 위치를 계속 바라봄
    camera.lookAt(new THREE.Vector3(x, 10, 0));

    requestAnimationFrame(render);
    renderer.render(scene, camera);
}
```
