# 목차

1. 웹 페이지 스크립트에서 색상 데이터 추출하기
    - 실제 사용 색상 정보 가져오기 (window.getComputedStyle())
    - DOM 요소에서 canvas 데이터 가져오기(이미지 제외, document 복사) (html2Canvas)
    - Canvas에서 색상 데이터 가져오기
    - Canvas 데이터와 실제 사용된 데이터 매칭하기

2. 팝업 창에서 색상 데이터 정보를 시각화 하기
    - 차트에서 보여줄 데이터 중, 주요 색상 정보를 파악하여 우선적으로 표시 (GrayScale, 배경색 등)

3. 차트 내 선택한 색상이 사용 중인 요소를 보여주기
    - 전체 DOM Tree에서 현재 선택한 색상을 사용 중인 요소 찾기

---

# 웹 페이지 스크립트에서 색상 데이터 추출하기

실행 시키려는 크롬 익스텐션을 로컬 브라우저에 설치 시, 익스텐션 개발자가 작성한 content 스크립트 파일이 지정된 웹 페이지 또는 모든 웹 페이지에 접속하면 해당 웹 페이지 내 content.js 파일이 삽입되어 실행됩니다.


## 실제 사용 색상 정보 가져오기 (window.getComputedStyle())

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

그러나 아쉽게도 style 선언이 inline 방식인 DOM 요소가 아니라면, 해당 코드로 가져온 style 데이터는 ""(빈 문자열)을 반환하게 됩니다.

대신 inline 뿐 아니라, 해당 DOM 요소에 최종적으로 적용된 style 데이터를 가져오고 싶다면 getComputedStyle() 함수를 이용하면 됩니다.

```
const element = document.getElementById('name');
window.getComputedStyle(element).color
```
그러면 해당 DOM 에 최종적으로 적용된 CSSOM(css Object Model) 데이터 중, color 정보를 rgb(0,0,0) 형태로 가져오게 될 것입니다.


이를 이용하여, DOM Tree 중 Body 요소를 시작으로 모든 DOM Tree를 탐색하며 각 DOM에 적용된 색상 데이터를 저장합니다.


## DOM 요소에서 canvas 데이터 가져오기(이미지 제외, document 복사) (html2Canvas)

우리는 DOM Tree 객체를 canvas 객체로 변형할 필요가 있습니다. 현재 그려진 웹 페이지 화면에서 각 픽셀 별 색상 데이터를 추출하기 위해서 입니다. 이에 대한 자세한 사항은 '**canvas에서 색상 데이터 가져오기**' 주제에서 설명하도록 할 것입니다.

일반적인 방법으로는 DOM 요소를 canvas 객체로 변형시킬 수 없습니다. 그러나 우리는 html2Canvas라는 라이브러리를 사용하여 이를 해결할 수 있습니다.

DOM Tree를 cnavas 객체로 변형하기 위해 우리는 html2Cnavas라는 오픈소스 라이브러리를 사용합니다.


```
💡 단, 현재 웹 페이지에서 사용 중인 모든 이미지를 제거해야 합니다. 이미지는 각기 다른 수 많은 색상 데이터를 불특정하게 사용하기 때문입니다.

따라서 이미지에서 추출되는 색상 데이터를 분석 데이터로 사용하기에는 의미없는 데이터로 판단하여 제외합니다.

이미지 데이터를 사용하는 DOM 요소는 '<img>태그'와 'style 속성으로 background-image를 가지고 있는 DOM 요소' 단 두가지 입니다.
```


이들을 제외하면 canvas가 다음과 같이 나타나게 됩니다.

![image](https://user-images.githubusercontent.com/13481627/89964257-a62d4580-dc84-11ea-833d-60b9cbf9e11d.png)

이 canvas 객체 데이터를 이용해서 웹 페이지에서 사용된 색상 데이터를 추출할 것입니다.


## canvas에서 색상 데이터 가져오기

canvas 데이터에서 각 픽셀 별 rgb 데이터를 추출하는 방법은 다음과 같습니다.

```
const colorInfo = canvas.getContext("2d").getImageData(canvas.width, canvas.height);

for(let i = 0; i < colorInfo.length; i+=4){
  const r = colorInfo[i];
  const g = colorInfo[i+1];
  const b = colorInfo[i+2];
  const a = colorInfo[i+3];
}
```
위 코드와 같은 방식으로 각 픽셀의 RGB 데이터를 그룹화 시킬 수 있습니다. **new Map()** 객체를 이용하여 각 RGB 데이터를 탐색, 그룹화 및 각 그룹에서 특정 RGB 데이터를 탐색하여 카운트를 매깁니다.

new Map()객체에 대한 자세한 내용은 아래 링크를 참고 바랍니다.

https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map


## Canvas 데이터와 실제 사용된 데이터 매칭하기

canvas에서 추출하여 그룹화시킨 색상 데이터와 앞 단에서 실제 DOM Tree의 style로 적용한 CSS 색상 정보를 서로 매칭하여, 맞지 않는 색상 그룹 데이터에서 제거할 필요가 있습니다.

이러한 과정이 있는 이유는, canvas로 그려진 색상 사이의 영역이 완벽하게 분리되지 않기 때문입니다.


아래 예시를 통해 더 자세하게 설명 드리겠습니다.

![image](https://user-images.githubusercontent.com/13481627/89992822-cd096d00-dcc0-11ea-833a-6fed702eb47c.png)

위 이미지에 표시한 영역처럼 색상이 변경되는 부분이 canvas 객체 내에서는 완벽하게 색상이 변경되지 않고, 변경되는 (그라데이션과 같은)과정에 대한 수 많은 색상 데이터를 포함하고 있습니다. 

따라서 이러한 색상들은 의미 없는 불필요한 색상 데이터이므로 제거해줄 필요가 있습니다.

이러한 과정을 통해 유효한 색상 정보만 담긴 데이터를 content.js에서 popup.js(익스텐션 popup창)으로 전송합니다.


# 팝업 창에서 색상 데이터 정보를 시각화 하기

웹 페이지에서 추출한 모든 색상 데이터를 차트로 표시합니다. 

### 차트에서 보여줄 데이터 중, 주요 색상 정보를 파악하여 우선적으로 표시 (GrayScale, 배경색 등)

그룹화된 색상 데이터를 차트로 보여주기 전에 주요로 쓰인 색상이 무엇인지 판단하여 우선적으로 보여줄 필요가 있습니다.

아래 예시를 이용하여 해당 작업을 해야하는 이유를 설명 드리겠습니다.

![image](https://user-images.githubusercontent.com/13481627/89999948-786aef80-dcca-11ea-9f72-9b4a90c4c05e.png)

위 화면은 특정 웹 사이트의 웹 페이지의 색상을 분석하여 차트로 나타낸 것입니다.

표시한 부분을 보면, 가장 많이 사용된 두 색상이 비활성화 되어 있는 것을 알 수 있습니다.

이 두 색상을 활성화 시켜보면 아래와 같습니다.

![image](https://user-images.githubusercontent.com/13481627/90000359-07780780-dccb-11ea-8172-ffc17266824e.png)

위 차트에서 가장 많은 면적을 차지하는 색상은 대부분 배경색으로, 페이지 내 가장 많이 사용되고 있지만 사용자에게 주요하게 보여줄 색상이 아닙니다. 

그럼에도 불구하고 차트에는 공간을 대부분 차지하는 바람에 주요로 보여주어야 할 다른 색상을 오히려 제대로 보여주지 못하는 현상이 생겨버립니다.

이를 위해, 주요 색상을 판단하는 로직을 통해 사용자에게 조금 더 의미있는 데이터를 보여주고자 합니다.

주요 색상을 판단하는 원리는 아래의 Issue를 확인해 주시기 바랍니다.

https://github.com/inyong-e/ColorViewer/issues/15#issuecomment-667629110

# 차트 내 선택한 색상이 사용 중인 요소를 보여주기

그려진 차트 내 색상 중 하나를 선택하여, 해당 색상이 사용되고 있는 요소가 어디인지 시각적 표시를 합니다.

### 전체 DOM Tree에서 현재 선택한 색상을 사용 중인 요소 찾기

선택한 색상에 대한 RGB 데이터는 content.js로 전송하게 됩니다.

전체 웹 페이지의 DOM Tree를 모두 서치하며, 해당 RGB 색상을 style Color로 사용 중인 DOM 요소가 있는지 확인합니다.

사용 중인 DOM 요소를 발견하면 그림자 애니메이션을 적용하여 시각적으로 표시를 하도록 합니다.

![image](https://user-images.githubusercontent.com/13481627/90003639-5162ec80-dccf-11ea-8bb3-b81ec9486fc9.png)

해당 기능에 대한 자세한 원리는 아래의 Issue를 확인해 주시기 바랍니다.

https://github.com/inyong-e/ColorViewer/issues/17#issue-675070358

---

해당 프로젝트에 대해 궁금하신 사항은 jiy8319@gmail.com로 연락 주실 수 있습니다.

감사합니다.