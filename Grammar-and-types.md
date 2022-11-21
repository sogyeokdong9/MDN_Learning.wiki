# [Grammar and types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types)
☑️ This chapter discusses JavaScript's basic grammar, variable declarations, data types, and literals.

문법과 자료형

이 장은 자바스크립트의 기본 문법, 변수 선언, 데이터 타입(자료형) 및 리터럴을 다룹니다.

## [Basics](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#basics)
☑️ JavaScript borrows most of its syntax from Java, C, and C++, but it has also been influenced by Awk, Perl, and Python.

기본
자바스크립트는 문법의 대부분을 Java, C 및 C++로 부터 차용하였고, 그러나 그것은 또한 Awk, Perl, and Python의 영향도 받았습니다.

☑️ JavaScript is case-sensitive and uses the Unicode character set. For example, the word  Früh  (which means "early" in German) could be used as a variable name.

자바스크립트는 대소문자를 구별하고 유니코드 문자 셋을 이용합니다. 예를 들면, Früh(독일어로 '이른')을 변수명으로 사용할 수 있습니다.

```javascript
const Früh = "foobar";
```

☑️ But, the variable `früh` is not the same as `Früh` because JavaScript is case-sensitive.

하지만, 변수 `früh`는 `Früh`와 다릅니다. 왜냐하면 자바스크립트는 대소문자를 구별하기 때문이다.

☑️ In JavaScript, instructions are called [statements](https://developer.mozilla.org/en-US/docs/Glossary/Statement) and are separated by semicolons(;).

자바스크립트에서, 명령은 문이라고 부르며, 세미콜론으로 구분된다.

✔️ A semicolon is not necessary after a statement if it is written on its line. But if more than one statement on a line is desired, then they must be separated by semicolons.

세미콜론이 만약 행에 쓰여져 있다면 문 뒤에 불필요하다. 그러나 만약 한 줄에 두 개 이상의 문이 필요한 경우, 그리고나서 그들(문)은 세미콜론에 의해 구별해야만 한다.


> ✍️ Note: ☑️ ECMAScript also has rules for the automatic insertion of semicolons(ASI) to end statements. (For more information, see the detailed reference about JavaScript's [lexical grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar).
>
> ✍️ 노트: ECMAScript는 또한 세미콜론을 자동으로 삽입해 문을 끝내는 규칙(ASI)도 가지고 있습니다.(더 많은 정보는 자바스크립트의 어휘 문법에 대한 자세한 참조를 참고하세요.)


✔️ It is considered the best practice always to write a semicolon after a statement, even when it is not strictly needed. This practice reduces the chances of bugs getting into the code.

하지만, 심지어 세미콜론이 엄격하게 필요하지 않은 때도 문 뒤에 항상 세미콜론을 작성하는 것은  최고의 실천(습관)이라고 여겨진다. 이 실천(습관)은 버그가 코드에 들어갈 가능성(찬스)을 줄여준다.

✔️ The source text of the JavaScript script gets scanned from left to right. It is converted into a sequence of input elements which are tokens, control characters, line terminators, comments, or [whitespace](https://developer.mozilla.org/en-US/docs/Glossary/Whitespace). (Spaces, tabs, and newline characters are considered whitespace.)

자바스크립트 스크립트 소스 텍스트(코드)는 왼쪽에서 오른쪽으로 스캔하고 토큰, 제어문자, 줄바꿈 문자, 주석 또는 공백으로 이루어진 입력 요소의 시퀀스로 변환됩니다.
토큰인 입력 요소의 시퀀스로 변환됩니다.(스페이스, 탭, 그리고 줄바꿈 문자들은 공백으로 간주합니다.)

---

### 🔗 Note URL
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types
- https://developer.mozilla.org/en-US/docs/Glossary/Statement
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar
- https://developer.mozilla.org/en-US/docs/Glossary/Whitespace