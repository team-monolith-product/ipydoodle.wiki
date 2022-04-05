
## 기초 사용법

### World 만들기

**World**를 생성할 때 width와 **height**를 주어 **world**의 가로와 세로 길이를 조절할 수 있습니다.

```python
from ipydoodle import World

world = World(width=200, height=200)
world
```

### World 크기 바꾸기

**World**의 **width**와 **height**를 수정하는 것으로 **World**의 크기를 바꿀 수 있습니다.

```python
world.width = 300
world.height = 600
```

### World 지우기

**World**는 **clear** 메서드를 통해 속해 있는 **object**들을 모두 없앨 수 있습니다.

```python
from ipydoodle import *

world = World()

# Make some objects...

world.clear()
```

## 박스 만들기

## 선 만들기

## 원 만들기

## 물체 움직이기