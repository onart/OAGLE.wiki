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
`key` | 개체의 이름을 정합니다. Entity 문서에서와 같이, 개체의 이름은 정수 또는 `std::string`이 가능하며, 중복이 가능합니다.\
> ** `font`: 불러온 폰트 객체의 포인터입니다.
> ** `content`: 표시할 텍스트 내용입니다. `oastring`은 기본적으로 `std::u16string`으로 정해져 있으며, 이는 자료형 하나당 한 글자를 표현할 수 있는 자료형을 쓰면 됩니다.\
> ** `ldwh`: 텍스트를 이 직사각형에 맞게 출력합니다. vec4의 각 성분은 직사각형 좌측, 하단, 가로 길이, 세로 길이를 나타내며 좌표는 뷰포트 가운데가 (0,0), 종횡 중 짧은 길이가 2, +x축 방향이 오른쪽, +y축 방향이 위쪽입니다.\
> ** `maxWidth`: 텍스트 내용의 강제 줄바꿈 기준을 정합니다. 단위는 픽셀입니다. 자세한 것은 Font 문서를 참고하세요.\
> ** `fullFit`: `true`인 경우 
> * `Text(const EntityKey& key, Font* font, const oastring& content, const vec2& center, float maxWidth=1e10f, AlignH ha=AlignH::CENTER, AlignV va=AlignV::CENTER, float size=1, float rowGap=1, const vec4& color=1)`
>