# 목차

1. 웹 페이지 스크립트에서 색상 데이터 추출하기
    - 실제 사용 색상 정보 가져오기 (window.getComputedStyle())
    - DOM 요소에서 canvas 데이터 가져오기(이미지 제외, document 복사) (html2Canvas)
    - canvas에서 색상 데이터 가져오기
    - canvas 데이터와 실제 사용된 데이터 매칭하기

2. 팝업 창에서 색상 데이터 정보를 시각화 하기
    - 색상 정보 데이터를 차트에 사용할 수 있는 데이터로 변형
    - 차트에서 보여줄 데이터 중, 의미 없는 색상 정보를 파악하여 비활성화 (GrayScale, 배경색 등)
    - 

3. 차트 내 선택한 색상이 사용 중인 요소를 보여주기
    - 전체 DOM Tree에서 현재 선택한 색상 사용 중인 요소 찾기

---

# 웹 페이지 스크립트에서 색상 데이터 추출하기

실행 시키려는 크롬 익스텐션을 로컬 브라우저에 설치 시, 익스텐션 개발자가 작성한 content 스크립트 파일이 지정된 웹 페이지 또는 모든 웹 페이지에 접속하면 해당 웹 페이지 내 content.js 파일이 삽입되어 실행됩니다.

### 실제 사용 색상 정보 가져오기 (window.getComputedStyle())

![image](https://user-images.githubusercontent.com/13481627/89920508-70ae3b00-dc37-11ea-9eef-818cd69be6d4.png)

해당 웹 페이지 내 style로 적용된 색상 정보를 가져와야 합니다.

가져오는 style 속성은 아래와 같습니다.

- color
- background-color
- border-top-color
- border-bottom-color
- border-left-color
- border-right-color


일반적으로 해당 DOM에 적용된 색상은 다음 코드처럼 가져올 수 있습니다.

```
const element = document.getElementById('name');
console.log(element.style.color);
```

그러나 아쉽게도 style 선언이 inline 방식인 DOM 요소가 아니라면, 해당 코드로 가져온 style 데이터는 ""(빈 문자열)일 것입니다.

대신 inline 뿐 아니라, 해당 DOM 요소에 최종적으로 적용된 style 데이터를 가져오고 싶다면 getComputedStyle() 함수를 이용하면 됩니다.

```
const element = document.getElementById('name');
window.getComputedStyle(element).color
```
그러면 해당 DOM 에 최종적으로 적용된 CSSOM(css Object Model) 데이터 중, color 정보를 rgb(0,0,0) 형태로 가져오게 될 것입니다.


이를 이용하여, DOM Tree 중 Body 요소를 시작으로 모든 DOM Tree를 탐색하며 각 DOM에 적용된 색상 데이터를 저장합니다.

### DOM 요소에서 canvas 데이터 가져오기(이미지 제외, document 복사) (html2Canvas)

우리는 DOM Tree 객체를 canvas 객체로 변형할 필요가 있습니다. 이에 대한 자세한 사항은 '**canvas에서 색상 데이터 가져오기**' 주제에서 설명하도록 할 것입니다.

일반적인 방법으로는 DOM 요소를 canvas 객체로 변형시킬 수 없습니다. 그러나 우리는 html2Canvas라는 라이브러리를 사용하여 이를 해결할 수 있습니다.

DOM Tree를 cnavas 객체로 변형하기 위해 우리는 html2Cnavas라는 오픈소스 라이브러리를 사용합니다.

(작성 중)
