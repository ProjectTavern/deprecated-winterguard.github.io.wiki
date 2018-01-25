JSHint 혹은 JSLint를 사용하고 있을 때,

~~~javascript
/** 이것이 js 파일의 전부라고 가정 */
"use strict";

function something(){
    let someone = "some String";
};

function otherthing(){
   let someone = "other String";
}
~~~

이런 상황에서 "use strict"; 앞부분에 use function form of "use strict"라는 경고 문구가 출력되게 된다.
이 문구에 대한 딱히 다른 설명이 없어서 검색해 봤는데, 의견들을 종합해보면 다음과 같다.

결론부터 말하면 파일 최상단에 사용하는 "use strict"는 그 하위 모든 내용에 영향을 미치게 된다.
이게 어떤 문제가 있는지 아직은 알 수 없지만, 어쨌든 모든 내용에 영향을 미치고 있기 때문에 이렇게 쓸 것을 권장하지 않는 모양이다.

되도록이면 함수의 형태 안에서 "use strict"를 쓸 것을 권장하고 있기 때문에..

~~~javascript
function something(){
    "use strict";
    let someone = "some String";
}

function otherthing(){
    "use strict";
    let someone = "some String";
}
~~~

상단 예시의 방법으로 "use strict"를 사용할 것을 권장하고 있다.