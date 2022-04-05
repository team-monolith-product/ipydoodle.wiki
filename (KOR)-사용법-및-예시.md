
## 기초 사용법

### World 만들기

**World**를 생성할 때 width와 **height**를 주어 **world**의 가로와 세로 길이를 조절할 수 있습니다.

```python
from ipydoodle import World

world = World(width=200, height=200)
```

![image](https://user-images.githubusercontent.com/48512720/161702457-b5249c74-61bd-46d2-b170-39a6de85078a.png)

### World 크기 바꾸기

**World**의 **width**와 **height**를 수정하는 것으로 **World**의 크기를 바꿀 수 있습니다.

```python
world.width = 300
world.height = 600
```

![image](https://user-images.githubusercontent.com/48512720/161702510-30331ff8-7058-4edf-8a35-1df7941dd7cb.png)

### World 지우기

**World**는 **clear** 메서드를 통해 속해 있는 **object**들을 모두 없앨 수 있습니다.

```python
from ipydoodle import *

world = World()

# Make some objects...

world.clear()
```

<br><br>

# 간단한 Object 만들기

Object들을 만들기에 앞서 ipydoodle에서 사용하는 좌표계에 대해서 알아보겠습니다.

ipydoodle에서 사용하는 좌표계는 ipycanvas의 좌표계와는 다릅니다.

기존 ipycanvas가 좌상단을 (0,0)으로 설정하고 우측, 아래측 방향으로 갈 수록 좌표값이 커졌다면, ipydoodle은 우리에게 친숙한 직교 좌표계를 사용합니다.

World의 중심을 (0,0)으로 하여 우측, 위측 방향으로 갈 수록 좌표값이 커집니다.

![image](https://user-images.githubusercontent.com/48512720/161699529-ae3602d4-dc28-49c8-991f-8a313384a82f.png)

### 박스 만들기

박스는 다양한 색과 크기로 다양한 위치에 만들 수 있습니다.

박스 object의 `x`, `y`, `width`, `height`, `color`, `alpha` 속성을 조절할 수 있습니다.

`x`,`y`는 각각 박스 중심의 x,y좌표를 나타내고 `width`와 `height`는 박스의 가로와 세로 길이를 나타냅니다. `color`는 박스의 색, `alpha`는 박스의 투명도를 나타냅니다.

`x`,`y`를 설정하지 않으면 자동으로 (0,0)으로 설정됩니다.

```python
import time
from ipydoodle import *
from random import randint

World()

for i in range(100):
    Box(x = randint(-350,350), y = randint(-250,250), width = randint(1,100), height = randint(1,100), color = [randint(0,255),randint(0,255),randint(0,255)])
```

![image](https://user-images.githubusercontent.com/48512720/161701923-4860be81-1633-4ee4-a6e7-69b56c483f13.png)

### 선 만들기

선은 시작점(x1,y1)과 끝점(x2,y2) 그리고 색을 정할 수 있습니다.

시작점(x1,y1)과 끝점(x2,y2) 둘 중 하나를 설정하지 않으면 자동으로 (0,0)으로 설정됩니다.

```python
from ipydoodle import *

world = World()

Line()
Line(x1 = 100, y1 = -100, color = [255,0,0])
Line(x2 = -100, y2 = 100, color = [0,255,0])
Line(x1 = 100, y1 = -100, x2 = -100, y2 = -100)
Line(x1 = 100, y1 = 100, x2 = -100, y2 = 100, color = [0,0,255])
```

![image](https://user-images.githubusercontent.com/48512720/161704207-efe867e9-5ef6-4e1f-98c8-82b5a6918256.png)

### 원 만들기

다양한 크기와 색을 가진 원을 다양한 위치에 만들 수 있습니다.

Circle object는 `x`, `y`, `radius`, `color`, `alpha`의 속성을 가집니다.

`x`와 `y`는 각각 원의 중심의 좌표를 나타내고 `radius`는 반지름, `color`는 원의 색, `alpha`는 투명도를 나타냅니다.

```python
from ipydoodle import *

world = World()

Circle(radius = 200, color = [0,255,0])
Circle(radius = 150, color = [255,0,0])
Circle(radius = 100, color = [0,0,255])
Circle()
```

![image](https://user-images.githubusercontent.com/48512720/161705503-acbcb6d2-81ce-4b40-a374-453abf5389f0.png)

# 물체 움직이기
**ipydoodle**에서는 반복문(for, while)과 **time** 라이브러리의 **sleep** 함수를 사용해 간단하게 object들이 움직이는 애니메이션을 만들 수 있습니다.

ipydoodle의 모든 object들의 위치나 크기는 해당 속성에 접근하여 간단하게 바꿀 수 있습니다.

가장 기본적으로 아래의 예시와 같이 object를 움직일 수 있습니다.

```python
from ipydoodle import *
import time

dt = 0.01

world = World()
circle = Circle(x = -200, y = 0)

for i in range(250):
    circle.x = circle.x + 160*dt
    time.sleep(dt)
```

![ezgif-5-c91a9b64fa](https://user-images.githubusercontent.com/48512720/161708950-bcf975c2-0100-474e-92ac-0456ecc70976.gif)

