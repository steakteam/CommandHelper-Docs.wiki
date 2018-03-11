> 이 문서는 **작성 중** 입니다.
# 논리 구문
논리 구문은 조건문, 반복문 등과 같이 수학적인 원리를 적용하는 프로그램을 만들때 꼭 필요한 기본중의 기본이라고 할 수 있습니다.

이 파트에서는 주요 조건문과 반복문, 즉 논리 구문을 살펴보고, 이를 커맨드헬퍼에서 어떻게 사용하는지 알아보는 것이 주 목표입니다.

## 조건문(Condition)

조건문은 만약 어떠한 코드가 특정 조건을 만족하면 특정 코드를 실행하도록 하는 것입니다.

예를 들어, 변수 `@a` 와 `@b` 의 값이 같으면 `msg('hello')` 를 실행하고, 같지 않으면 `msg('world')` 을 실행할 수 있도록 하는 것이 조건문입니다.

### `if()`

`if()` 구문은 조건문의 대표적인 펑션입니다. 인수로는 `조건,코드[, 불일치 코드]` 가 있습니다.

예제를 통해 `if()` 구문의 사용 방법을 알아보겠습니다.

#### 예제 1.
````coffeescript
/iftest $v = >>>
if($v == 'hello', msg('world'))
<<<
````
> **결과:** `/iftest hello` 를 입력하면 `world` 라는 메시지가 출력되고, 그 외의 인수(`/iftest 1`, `/iftest asdf`) 를 입력하면 아무일도 일어나지 않음.

if 문의 첫번째 인수(`조건` 부분) 이 참일 경우에 두번째 인수(`코드` 부분) 의 코드를 실행합니다.

````coffeescript
/iftest $v = >>>
if($v == 'hello', msg('world'), msg('bye'))
<<<
````
> **결과:** `/iftest hello` 를 입력하면 `world` 라는 메시지가 출력되고, 그 외의 인수를 입력하면 `bye` 라는 메시지가 출력됨.

if 문의 첫번째 인수 부분이 거짓이면 두번째 인수(`코드` 부분) 을 실행하지 않고 세번째 인수(`불일치 코드` 부분) 이 실행됩니다.

#### 예제 2.
````coffeescript
/iftest $v = >>>
    if($v == 'hello') {
        msg('world')
    }
<<<
````
> **결과:** `/iftest hello` 를 입력하면 `world` 라는 메시지가 출력되고, 그 외의 인수(`/iftest 1`, `/iftest asdf`) 를 입력하면 아무일도 일어나지 않음.

모든 펑션의 끝 부분 인수는 따로 떼어서 `{}` 로 묶어서 사용할 수도 있습니다.
(예: `tmsg(player()) { '메시지' }`)

````coffeescript
/iftest $v = >>>
    if($v == 'hello') {
        msg('world')
    } else {
        msg('bye')
    }
<<<
````
> **결과:** `/iftest hello` 를 입력하면 `world` 라는 메시지가 출력되고, 그 외의 인수를 입력하면 `bye` 라는 메시지가 출력됨.

불일치 코드를 쓰고 싶다면 if 문의 두번째 인수(`코드` 부분) 이 끝난 이후에 `else` 를 붙이고 또 `{}` 안에 코드를 쓰면 됩니다.
(이러한 구문 형태는 `if`문만 지원합니다.)

#### 예제 3.
````coffeescript
/iftest $v $v2 = >>>
    if($v == 'hello') {
        if($v2 == 'world') {
            msg('hello world')
        } else {
            msg('hello bye')
        }
    }
<<<
````
> **결과:** `/iftest hello world` 입력시 `hello world` 출력, `/iftest hello asdf` 입력시 `hello bye` 출력, `/iftest asdf asdf` 입력시 아무것도 출력하지 않음

if 구문 안에 if 문을 넣어도 당연히 동작합니다.(이론상으론 무한개)

````coffeescript
/iftest $v = >>>
    if($v == 'hello') {
        msg('hello')
    } else if($v =='world') {
        msg('world')
    } else {
        msg('bye')
    }
<<<
````
> **결과:** `/iftest hello` 입력시 `hello` 출력, `/iftest world` 입력시 `world` 출력, `/iftest asdf` 입력시 `bye` 출력

`else` 옆에 `if()` 를 또 붙여서 첫번째 조건이 일치하지 않지만 두번째 조건이 일치할 때와 같이 만들 수 있습니다.

````coffeescript
/iftest $v = >>>
    if($v == 'hello') {
        msg('hello')
    } else {
        msg('world')
    } else {
        msg('bye')
    }
<<<
````
> **컴파일 에러:** `else` 가 두 개 있습니다.

`else` 는 단 한개만 존재할 수 있습니다.

````coffeescript
/iftest $v = >>>
    if($v == 'hello') {
        msg('hello')
    } else {
        msg('world')
    } else if($v =='world') {
        msg('bye')
    }
<<<
````
> **컴파일 에러:** `else` 가 `else if` 앞에 있습니다.

`else if` 와 `else` 가 동시에 존재할 경우 `else` 는 항상 맨 뒤에 있어야 합니다.


