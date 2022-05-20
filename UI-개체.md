
# UI 개체
## 개요
사용자와의 상호작용을 하는 개체(Entity의 파생 클래스)입니다. 이들은 공통적으로 카메라의 움직임과 무관하게 화면 상의 일정 위치를 차지합니다.
[**OA_UI.h**](https://github.com/onart/OAGLE/blob/main/src/OA_UI.h) 파일을 포함하여 사용할 수 있습니다. 현재는 버튼, 토글, 게이지, 텍스트의 4종류가 존재합니다.
## 구성
### 클래스
#### `onart::Text`
> 원하는 영역에 텍스트를 출력합니다. 이는 불러온 폰트 객체를 활용해야 하므로, 해당 부분을 참고하세요. 개별 텍스트 크기와 색상 조절이 가능하며 방법은 아래 안내에 따릅니다.
> * `Text(const EntityKey& key, Font* font, const oastring& content, const vec4& ldwh, float maxWidth=1e10f, bool fullFit=false, AlignH align=AlignH::CENTER, float rowGap=1, const vec4& color=1)`\
> 첫 번째 생성자입니다. 특정 직사각형 범위에 고정되어 표시됩니다.

매개변수 | 설명
---- | ----
`key` | 개체의 이름을 정합니다. Entity 문서에서와 같이, 개체의 이름은 정수 또는 `std::string`이 가능하며, 중복이 가능합니다.
`font` | 불러온 폰트 객체의 포인터입니다.
`content` | 표시할 텍스트 내용입니다. `oastring`은 기본적으로 `std::u16string`으로 정해져 있으며, 이는 자료형 하나당 한 글자를 표현할 수 있는 자료형을 쓰면 됩니다.
`ldwh` | 텍스트를 이 직사각형에 맞게 출력합니다. vec4의 각 성분은 직사각형 좌측, 하단, 가로 길이, 세로 길이를 나타내며 좌표는 뷰포트 가운데가 (0,0), 종횡 중 짧은 길이가 2, +x축 방향이 오른쪽, +y축 방향이 위쪽입니다.\
`maxWidth` | 텍스트 내용의 강제 줄바꿈 기준을 정합니다. 단위는 픽셀입니다. 값이 0이어도 최소 행당 한 글자는 들어갑니다. 자세한 것은 Font 문서를 참고하세요.\
`fullFit` | `true`인 경우 직사각형 영역 전체를 차지합니다. `false`인 경우 원본 비율을 유지하고 최대한 영역을 차지합니다. 다음을 참고하세요. ![image](https://user-images.githubusercontent.com/59155416/168457671-90e4aace-a3de-4773-b87b-11b9df2cf8b2.png)
`align` | 수평 정렬을 설정합니다. `AlignH::CENTER`, `AlignH::LEFT`, `AlignH::RIGHT`가 가능합니다.
`rowGap` | 행간입니다. 불러온 폰트에 따라 값이 해석되므로, 필요에 따라 직접 조절해 주세요.
`color` | 이 텍스트 전체의 색입니다. 기본값은 흰색이며, 개별 텍스트의 색을 정하는 경우, 이 값에 성분별로 곱해집니다.
> * `Text(const EntityKey& key, Font* font, const oastring& content, const vec2& center, float maxWidth=1e10f, AlignH ha=AlignH::CENTER, AlignV va=AlignV::CENTER, float size=1, float rowGap=1, const vec4& color=1)`
> 두 번째 생성자입니다. 직사각형 범위에 고정되지 않고 특정 위치를 기준으로 합니다. Camera::world2screen() 함수를 이용하여 물체에서 텍스트를 발생시키는 등에 이용할 수 있습니다.

매개변수 | 설명
---- | ----
`center` | 기준 좌표입니다. 게임 화면에서 가운데가 (0,0)이고 종횡 중 짧은 길이가 2입니다.
`ha` | 수평 정렬을 설정합니다. `AlignH::CENTER`, `AlignH::LEFT`, `AlignH::RIGHT`가 가능합니다.
`va` | 수직 정렬을 설정합니다. `AlignV::CENTER`, `AlignV::UP`, `AlignH::DOWN`이 가능합니다.
`size` | 텍스트의 상대 크기입니다. 불러온 폰트에 따라 값이 다르게 해석됩니다.
> * `void setContent(const oastring&)`\
> 내용을 설정합니다.
> * `void append(const oastring&)`\
> 내용을 덧붙입니다.
> * `void setAlign(AlignH)`\
> 수평 정렬 상태를 설정합니다.
> * `void setFont(Font* font)`\
> 불러온 다른 폰트로 변경합니다.
> * `void setColor(const vec4& color)`\
> 전체 색을 바꿉니다.
> * `void setRotation(const Quaternion&)`\
> 전체를 회전시킵니다. 기존의 다른 변환을 덮어씁니다. 이 개체의 transform을 받아서 변환할 경우 예상한 것과는 다른 변환이 있을 수 있으므로 이 함수를 이용합니다. 회전의 중심은 직사각형의 중심 또는 처음에 설정한 center입니다.
> * `void setAdditionalTransform(const mat4&)`\
> 추가 변환을 적용합니다. 기존의 다른 변환을 덮어씁니다. 이 개체의 transform을 받아서 변환할 경우 예상한 것과는 다른 변환이 있을 수 있으므로 이 함수를 이용합니다.
> * `oastring getPlain()`\
> 크기/색상 변경의 확장열을 제외한 텍스트를 얻습니다.
> * `size_t nLines()`\
> 자동 줄바꿈을 포함한 행 수를 리턴합니다. 최솟값은 1입니다.
> * `void render()`\
> 이것은 특수 오버라이드이며, 응용 계층에 사용할 함수가 아닙니다.
#### `onart::Button`
> 마우스로 클릭할 수 있는 버튼 개체입니다. 파생 클래스를 직접 제공하지는 않지만 다형 클래스입니다.
> * `Button(const EntityKey& key, const vec4& baseSCTR, const vec4& ldwh, UniversalFunctor* onClick, pAnimation normal=pAnimation(), pAnimation onOver=pAnimation(), pAnimation onDown=pAnimation())`

매개 변수 | 설명
---- | ----
`baseSCTR` | 이것은 애니메이션 생성 시 중간에 얻을 수 있는 값을 이용합니다. 애니메이션을 주지 않는 경우, (-1/1024, -1/1024, 0, 0)을 주면 됩니다. 2D 애니메이션의 경우  `Anim.cpp`의 해당 부분(`// print(sctrz[0]);`)을 참고하세요. 3D 애니메이션은 사용이 가능하지만 버튼과 모양을 맞추는 기능을 별도로 제공하지 않습니다.
`ldwh` | 버튼의 직사각형 영역(왼쪽, 아래, 폭, 높이)입니다. 애니메이션에 관계 없이 마우스 판정은 이것을 따라갑니다.
`onClick` | 버튼 클릭 시 반응 함수입니다. `UniversalFunctor` 추상 클래스를 상속하여 사용하며 Button 객체는 기본적으로 전달 인자가 없습니다. `UniversalFunctor` 쪽을 참고하세요.
`normal`, `onOver`, `onDown` | 평소 상태, 마우스가 올라간 상태, 마우스를 누른 상태에서의 애니메이션을 설정합니다. `pAnimation`은 `Animation`에 대한 `std::shared_ptr` 객체입니다. 해당 문서를 참고하세요. 설정하지 않는 경우(NULL), 다음의 규칙을 따릅니다. 1. 설정된 애니메이션: 해당 상태가 되면 그 애니메이션으로 렌더링됩니다. 2. 설정되지 않은 애니메이션: 오버 상태는 기본 상태에 어두운 색이, 다운 상태는 더 어두운 색이 들어갑니다. 3. 기본 상태가 설정되지 않은 경우 백색 직사각형이 됩니다. 
> `virtual void onMouseOver()` `virtual void onMouseDown()` `virtual void onMouseLeft()`\
> 기본적으로 마우스를 올렸을 때/마우스를 눌렀을 때/마우스가 떠났을 때의 애니메이션으로 설정됩니다. 내부 상태도 변경합니다. 마우스가 해당 액션을 수행한 프레임에만 호출됩니다. (예를 들어 마우스가 버튼에 처음 입장했을 때 `onMouseOver()`호출되며 이후 버튼 위에 마우스가 계속 있는다고 그것이 또 호출되지 않습니다.)
> * `void move(const vec4& newLDWH)`
> 버튼의 직사각형 영역을 변경합니다.
> * `void click()`\
> 버튼을 클릭했을 때 호출될 함수를 호출합니다.
> * `void setOnClick(UniversalFunctor* n)`\
> onClick 함수를 다시 세팅합니다.
> * `void Update()`
> 특수 오버라이드 함수입니다. 응용 계층에서 사용하지 않습니다.
#### `onart::ToggleButton`
> 마우스로 클릭할 수 있는 버튼 개체입니다. 1회 클릭하면 상태가 변하고 다시 클릭하면 이전 상태로 돌아옵니다. 프로그램 내적으로는 초기 상태가 off, 변한 상태가 on입니다.
> * `ToggleButton(const EntityKey& key, const vec4& baseSCTR, const vec4& ldwh, UniversalFunctor* onClick, pAnimation normal1 = pAnimation(), pAnimation normal2 = pAnimation(), pAnimation onOver1 = pAnimation(), pAnimation onOver2 = pAnimation(), pAnimation onDown1 = pAnimation(), pAnimation onDown2 = pAnimation())`\
> 매개변수는 `Button`과 같은 의미입니다. `normal1`은 off/기본 상태, `normal2`는 on/기본 상태의 애니메이션입니다. 나머지도 1이 off, 2가 on을 의미합니다.
> * `virtual void onMouseOver(bool isOn)` `virtual void onMouseLeft(bool isOn)` `virtual void onMouseDown(bool isOn)`\
> 기본적으로 마우스를 올렸을 때/마우스를 눌렀을 때/마우스가 떠났을 때의 애니메이션으로 설정됩니다. 내부 상태도 변경합니다. isOn은 토글이 지금 켜져있는지를 말합니다. 마우스가 해당 액션을 수행한 프레임에만 호출됩니다. 외부에서 이를 호출할 시 주의하세요.
> * `void move(const vec4& newLDWH)`\
> 직사각형 영역을 변경합니다.
> * `void setOnClick(UniversalFunctor* n)`\
> onClick 함수를 변경합니다.
> * `void Update()`\
> 특수 오버라이드 함수입니다. 응용 계층에서 사용하지 않습니다.
#### `onart::GaugeH` `onart::GaugeV`
> 수평/수직 게이지입니다. 이것은 막대, 손잡이의 2개 개체로 구성됩니다. 손잡이는 주어진 이름대로 생성되며, 막대는 그 이름에 "_bar"를 덧붙인 것이 이름으로 생성됩니다. 또한 정수 키를 이용할 때는 이 코드가 무효화됩니다. 이 점에 유의하세요.
> * `GaugeH(const EntityKey& key, const vec4& barSCTR, const vec4& handleSCTR, const vec4& barLdwh, const vec2& handleSize, short length, UniversalFunctor* onScroll, float margin = 0.05f, bool isContinuous = false, pAnimation handle = pAnimation(), pAnimation bar = pAnimation())`\
> 생성자입니다. GaugeV도 동일한 매개변수를 가집니다.

매개 변수 | 설명
---- | ----
`handleSize` | 게이지 손잡이의 크기입니다. 크기 1이 게이지 막대의 (H: 세로/V: 가로)와 동일합니다.
`length` | 게이지가 가질 수 있는 값의 수입니다. 1 이하가 입력되는 경우 게이지는 [0,1] 범위 실수, 2 이상인 경우 [0, length-1] 범위 정수를 가집니다.
`onScroll` | 게이지의 값이 변할 때 호출되는 함수입니다. 함수에는 게이지의 값을 가리키는 포인터가 주어집니다.
`margin` | 양 끝에 들어갈 여유 공간입니다. 게이지 손잡이의 중심은 이 여유 공간을 제외한 범위에서만 이동합니다. 0보다 작거나 0.495보다 크면 자동으로 잘립니다.
`isContinuous` | true인 경우 게이지가 움직임에 따라 연속으로 반응 함수가 호출되고 false인 경우 마우스를 떼었을 때에만 반응합니다.
`handle` | 손잡이 이미지(애니메이션)입니다. 설정하지 않는 경우 회색(RGB 0.5) 직사각형으로 설정됩니다.
`bar` | 막대 이미지(애니메이션)입니다. 설정하지 않는 경우 백색 직사각형으로 설정됩니다.

> * `void setValue(float v)`
> 게이지가 가지는 값을 변경합니다. 매개변수는 float지만, 이산(discrete) 게이지로 설정했더라도 사용법은 같습니다. 범위를 넘는 값이 들어가면 자동으로 잘립니다. (예를 들어, 게이지의 값 범위가 [0,9]인 경우 setValue(0.9)를 입력하면 정수값이 1로 설정됩니다. 그러나 범위가 [0,1]인 경우 setValue(0.9)를 입력하면 실수값이 0.9로 설정됩니다.)
> * `void Update()` `void render()`
> 특수 오버라이드 함수입니다. 응용 계층에서 사용하지 않습니다.
### 텍스트 글자별 속성
글자별 속성은 현재 크기와 색상을 결정할 수 있습니다. 속성은 '열기'만 가능하며, 속성 사용을 취소하려면 새 속성을 열어야 합니다. 예시를 가지고 확인하는 것이 쉬울 겁니다.
* 줄바꿈: 보통 문자열과 같이 '\n'이 줄바꿈입니다.
* 크기\
크기는 `\a`를 통해 열 수 있습니다. 직사각형 영역이 고정된 경우 상대 크기가 되며(단, 강제 개행은 동일하게 이루어짐), 기준 위치만 정해진 경우 절대 크기가 됩니다. 실제 형식의 구성은 다음과 같습니다.\
`\a` `x | y | a` `x.xx` x의 경우 가로 크기를 설정한다는 의미이며, y는 세로 크기를 설정하고, a는 가로, 세로를 모두 설정합니다. 크기는 0.01부터 9.99까지 가능합니다. 예를 들어 `\aa2.00`은 이후의 글자의 크기를 2배로 만듭니다. 참고로 기본값은 1입니다.
* 색상\
색상은 `\b`를 통해 열 수 있습니다. `\b`를 이용하며, 16진수로 RGBA를 입력합니다. 예를 들어 `\bff0000ff`는 이후의 글자를 빨간색으로 만듭니다. 참고로 기본값은 흰색입니다.
#### 예시
기본 예시 문자열은 `u"가가\nACCCCC"`입니다. 코드는 다음을 참고하세요.
```C++
oastring basee = u"가가\nACCCCC";
addEntity(new UI::Text("te2", Font::get("함초롬바탕"), basee, vec2(0.f), 2000, AlignH::LEFT, AlignV::TOP, 0.3f));
addEntity(new UI::Text("te3", Font::get("함초롬바탕"), basee, vec4(0, 0, 1, 1), 2000, false, AlignH::LEFT, 1.0f));
```
이렇게 생겼으며 위쪽의 글씨가 `te3`, 아래쪽 글씨가 `te2`입니다.

![image](https://user-images.githubusercontent.com/59155416/169483029-b6904a38-0ac5-4cf2-a69b-1d88233234b2.png)

여기서 크기를 2번 변화시켜 보겠습니다. 아래 사진은 위 사진과 동일한 축척을 가집니다.\
`oastring basee = u"가\ax2.00가\nA\ay2.00CCCCC";`

![image](https://user-images.githubusercontent.com/59155416/169483815-0f99d68b-7079-4a82-ba3c-9a1dbccb00b2.png)

프로그램이 같은 행 안에서는 아랫선을 맞춰 주고, 주어진 길이를 넘어가자 강제 개행을 했습니다.

색상도 변화시켜 보겠습니다.\
`oastring basee = u"\aa2.00가가\nAC\bff0000ffC\bffffffffCCC";`

![image](https://user-images.githubusercontent.com/59155416/169484891-10f15974-6727-4aaf-b18f-8078a3d5269e.png)

