
### 라이브러리(ex. three.js,  phaser.min, p5.js)없이 Webgl에서 어떻게 Collsiion Detection을 구현할 것인가?

스택 오버플로우에서 얻은 답변은 다음과 같다. 

`WebGL, like OpenGL is only for drawing stuff. It doesn't manage a scene, it has no notion of "objects" or such high level things like collisions. It's all about points, lines, triangles and shaders. Anything related to scene management or collisions lies outside the scope of WebGL (and OpenGL).`
[원문링크](https://stackoverflow.com/questions/8467374/how-to-detect-collision-in-webgl)

Scene을 관리하는 기능이 없고, 오브젝트란 개념이 없는 Webgl에서는 높은 수준의 충돌을 구현할 수 없다는 것이었다.

그래서 단순한 구조로 충돌을 구현해보려한다.

먼저 object라는 개념을 추가하고, 각 오브젝트의 영역(좌표 평면상)을 실시간으로 추적하여, 좌표가 중복되면 충돌로 판정하려한다.

