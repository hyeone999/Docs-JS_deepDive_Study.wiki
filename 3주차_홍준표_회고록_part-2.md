# 이번 주차에서는 **[프로토타입]** 과 **[Number]** 에 대해서 알아보았다.

## 프로토타입이란?

자바스크립트의 모든 객체는 자신의 "원형(Prototype)" 이 되는 객체를 가지며 이를 프로토타입이라고 한다.뭔소린지 모르겠다. 원형이 되는 객체? 의미가 다소 추상적이지 않는가 예시 코드를 보며 이해해보자.<script>
  function 사람() {
      this.name = 'june';
      this.age = 19;
  }
</script>
먼저 사람 이라는 생성자 함수를 추가해주었다. 사람은 고유의 이름과 성별 나이 등을 가지고 있을 수 있는데, 현재는 이름과 나이 뿐이다.따라서 사람 이라는 객체에 프로토타입을 활용하여 gender 라는 값을 추가해볼 예정이다.


먼저 출력해보기생성자를 호출하여 사람 객체 하나를 만들고 값을 출력해보았다.이전에 정의한 대로 name과 age가 잘 들어있는 것을 볼 수 있다.<script>
  function 사람() {
      this.name = 'june';
      this.age = 19;
  }
var person = new 사람();
console.log(person); // {name: 'june', age: 19}
</script>
우리는 여기서 프로토타입을 활용하여 gender라는 필드를 추가해줄 것이다.앞서 초반에 프로토타입에 대한 정의로 자바스크립트의 모든 객체는 자신의 원형 이 되는 객체를 갖는다고 하였다 그렇다면 우리가 생성한 person객체 또한 원형이 되는 객체가 있다는 의미가 아닐까? 다른 객체지향형 언어 들을 다루어보았다면 이 개념이 부모-자식 관계와 유사함을 느낄 것이다.마치 우리가 생성한 person 이라는 객체는 자식에 해당하고 person 의 원형은 부모에 해당하는 것으로 비유할 수 있다.


gender 필드 추가하기person 객체의 부모(프로토타입) 에 gender라는 필드를 추가하려면 해당 프로토타입에 접근할 필요가 있다. 사람.prototype.gender = 'male'
프로토타입에 접근하는 방법은 '사람' 이라는 생성자 함수를 통해 부모 객체에 접근할 수 있다.부모 객체에 접근한 이후 gender 라는 필드를 추가하고 해당 필드 값으로 'male' 을 추가해 주었다.


추가한 gender 필드 출력해보기코드를 한번 보자 '사람' 이라는 생성자를 호출하여 person객체를 만들었다 그리고 ( 사람.prototype.gender = 'male' ) 을 통해 프로토타입에 gender라는 필드를 추가하고 male 값을 넣어주었다. 그런데 person객체를 출력해보면 어디에도 gender라는 필드는 존재하지 않는다.사실 우리가 추가한 gender라는 필드는 person 객체에 추가된 것이 아니다.person객체의 부모 객체인 prototype에 추가된 것이다 따라서 ( console.log(person.gender); ) person 객체를 참조하여 gender 필드의 값을 가져올 수 있는 이유는 프로토타입 체인 덕분이다.function 사람() {
      this.name = 'june';
      this.age = 19;
  }
  사람.prototype.gender = 'male'
  var person = new 사람();
  console.log(person); // {name: 'june', age: 19}
  console.log(person.gender); // 'male'


## 프로토타입 체인
자바스크립트는 특정 객체의 필드에 접근할 때 만약 존재하지 않는 필드라면 내부 슬롯의 참조를 따라 상위 프로토타입의 필드를 순차적으로 검색한다.즉 자바스크립트는 객체에서 뭔가를 찾을 때 없으면 "부모한테 가서 물어보는" 방식으로 동작한다는 의미 이다.[프로토타입 체인 흐름]

gender : "gender라는 필드가 person 객체에 없는데?
사람.prototype : "여기에 gender 필드가 있고 값은 male이야"
male 값 반환function 사람() {
     this.name = 'june';
     this.age = 19;
 }
 사람.prototype.gender = 'male'
 var person = new 사람();
 console.log(person); // {name: 'june', age: 19}
 console.log(person.gender); // 'male'
예시 코드를 다시 보면 우리가 만든 person객체에는 gender라는 필드가 존재하지 않는다.따라서 ( person.gender ) 는 프로토타입 체인에 따라 상위 프로토타입을 검색하게 되고 여기서 ( 사람.prototype.gender = 'male' ) 이런 코드를 통해 앞서 프로토타입에 gender라는 필드를 추가해주었기 때문에 'male' 이라는 값을 가져올 수 있게 되는 것이다!
---
Number 의 특징

자바스크립트에서는 숫자 자료형이 매우 넒은 부분을 포함한다.일반적으로 java 와 같이 타입이 고정되어있는 언어의 경우 숫자형 타입으로 


int
long
byte
short등이 존재하는 반면 자바스크립트의 경우 이러한 숫자의 형태와 상관 없이 모든 형태를 허용하게 된다.

숫자형의 특수한 상태를 표현하는 Infinity / NaN

숫자의 형태에는 무한대이거나 또는 허용되지 않는 값도 존재할 수 있다. 이것들을 각각 Infinity, NaN 이라고 표현하게 되는데[Infinity] : 단어 뜻 그대로 무한대의 수를 의미하게 된다.아래 예제를 참고해보자let result = 3 / 0
console.log(result); //Infinity
예제에서는 result에 3을 0으로 나눈 값을 대입하고 있으며 3을 0으로 나눈 값은 무한대이므로 해당 변수의 값을 출력해보면 Infinity 가 출력됨을 알 수 있다.[NaN(Not a Number)] : 숫자가 아닌 값을 의미한다.아래 예제를 참고해보자let result = 3 / "십";
console.log(result); //NaN
3을 숫자 10이 아닌 문자 "십"으로 나누었다. 숫자를 문자로 나누었을 때 이는 수학적으로 정의되지 않은 연산이므로 NaN이 반환된다.


음의 무한대 -Infinity만약 3이 아닌 -3 음수를 나누게 되면 결과값은 음의 무한대가 나온다.let result = -3 / 0;
console.log(result); // -Infinity



NaN 은 자기 자신과도 같지 않다.result에 NaN 을 대입하였다 이후 result 값과 NaN을 비교 연산하였고 결과는 false 즉 NaN 은 그 자체로 유일한 값이다.따라서 result의 값이 NaN인지를 확인해야할 경우 Number.isNaN(result) 을 사용하는것이 적절하다.let result = NaN;
console.log(result === NaN); // false
console.log(result == NaN);  // false
// NaN 확인하는 방법
console.log(Number.isNaN(result));  // true
---
# 이번주차 회고
* 이번주차 내용은 프로토타입이 다소 어려웠지만, 자바 언어와 크게 다르지 않아 이해하는데 무리는 없었다. (실행컨텍스트에 몇대 맞고 나니까 이정도는 쉽게 느껴진다)