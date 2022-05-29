# OAGLE
C++ x86 게임 엔진

## 개요
**OAGLE(Onl Art's GL Engine)** 은 일반적으로 PC에 있는 OpenGL 코어를 기반으로 하는 2D/3D 게임 엔진입니다. **x86 계열 프로세서**를 대상으로 **C++ 코드는 모두 크로스 플랫폼**이지만 Windows 이외의 빌드 및 정적/동적 라이브러리 파일(.a 또는 .so 파일)에 대해서는 제공하지 않습니다. GL ES(Embedded system)은 특별히 지원하지 않습니다. 32비트 대상 빌드도 작동은 할 수 있지만, 이것은 64비트를 기준으로 만들어졌기 때문에 64비트 대상 빌드를 강하게 권장합니다. 마지막으로, 문법/라이브러리 표준은 C++17이며 솔루션/프로젝트는 VS 2022가 기준이 됩니다.

## 문서 항목
* [프로그램 구조 및 기능](https://github.com/onart/OAGLE/wiki/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EA%B8%B0%EB%8A%A5)
* [기본 사용법(응용 계층)](https://github.com/onart/OAGLE/wiki/%EA%B8%B0%EB%B3%B8-%EC%82%AC%EC%9A%A9%EB%B2%95(%EC%9D%91%EC%9A%A9-%EA%B3%84%EC%B8%B5))
* [벡터/행렬/사원수 모듈](https://github.com/onart/OAGLE/wiki/%EB%B2%A1%ED%84%B0-%ED%96%89%EB%A0%AC-%EC%82%AC%EC%9B%90%EC%88%98-%EB%AA%A8%EB%93%88)
* [난수 모듈](https://github.com/onart/OAGLE/wiki/%EB%82%9C%EC%88%98-%EB%AA%A8%EB%93%88)
* [오디오 재생 모듈](https://github.com/onart/OAGLE/wiki/오디오-재생-모듈)
* [카메라](https://github.com/onart/OAGLE/wiki/카메라)
* [입력](https://github.com/onart/OAGLE/wiki/입력)
* [UI 개체](https://github.com/onart/OAGLE/wiki/UI-%EA%B0%9C%EC%B2%B4)
* (추가 중)
* 인덱스

## 연관 소스
* [ASSIMP (Open Asset Import Library)](https://assimp.org/): 3D 모델 및 애니메이션을 로드합니다.
* [nothings/stb](https://github.com/nothings/stb): 다양한 포맷의 이미지를 처리합니다.
* [GLFW](https://www.glfw.org/): OpenGL 컨텍스트의 그래픽 창을 만들며 창 이벤트(마우스/키보드 등)를 수령합니다.
* [GLAD](https://glad.dav1d.de/): GL 라이브러리에 대하여 공통 이름으로 접근하도록 C/C++ 바인딩합니다. 여러 플랫폼을 대상으로 하려는 경우, GLAD를 다른 버전으로 만들어 파일을 교체해야 합니다.
* [PortAudio](http://www.portaudio.com/): 음성 출력 장치를 찾아 PCM 데이터를 재생합니다.
* [FFmpeg](https://www.ffmpeg.org/): 오디오 데이터 해독/리샘플링을 합니다.
* [libvorbis](https://xiph.org/vorbis/): vorbis에 한하여 오디오 데이터 해독을 합니다.
* [Cyclone](https://github.com/idmillington/cyclone-physics): Ian Millington의 물리 엔진입니다. 코드는 직접적으로는 사용되지 않을 것이며 그의 저서를 참고하여 작성됩니다.

## 라이센스
* 이 프로젝트는 **MIT 라이센스**를 채택했으며, 이에 따라 무상으로 무제한적 상업적 이용/복제/수정/배포가 가능하며 이용 시에도 코드를 공개할 필요가 없습니다. 사용한 코드를 함께 배포할 경우에는 리포지토리 루트 디렉토리의 LICENSE 파일의 내용이 해당 소스에 주석으로 들어가면 되고(이미 들어가 있음) 이것의 전체/부분을 사용하여 바이너리 소프트웨어 형태로 배포 시 소프트웨어 안에 저작권자 및 LICENSE 파일의 내용을 포함하면 됩니다. FFmpeg과 libvorbis 중 하나를 사용하는 버전을 선택하여 컴파일할 수 있으며, 그 중 사용한 버전의 라이센스만 지키면 됩니다.
* 원시코드/바이너리 배포 시 이 프로젝트에서 이용한 외부 라이브러리의 라이센스들도 준수해야 합니다. **"무상으로~" 부분은 여전히 유효합니다.**
> * ASSIMP: BSD 3조항
> * stb: 퍼블릭 도메인 혹은 MIT 라이센스 중 선택
> * GLFW: zlib/libpng. acknowledgement 작성은 권장되지만 필수가 아님
> * GLAD: MIT 라이센스, Khronos 스펙 Apache, 기타 MIT
> * PortAudio: MIT 라이센스
> * Cyclone: MIT 라이센스
> * libvorbis: BSD 3조항
> * FFmpeg: LGPL 2.1 이상에서 선택, 아래 내용을 포함합니다.
>> ffmpeg에서 배포하는 소스를 가지고 있는 상태에서 x64(또는 x86) native tools command prompt for VS 2022에서 MSYS2 실행(use-full-path), cl을 이용해 다음과 같이 구성. \
configure(실제 configure 경로) --toolchain=msvc --arch=x86 --disable-programs --disalbe-static --enable-shared \
ffmpeg 원본 소스 공개의 의무도 있는데 링크로 대체 (실제 사용 버전: 2022.1.21 13:12) https://github.com/FFmpeg/FFmpeg/tree/7247a6fed8de9c2162ed408682e095f0b7f19350


> 무슨 말인지 모르겠는 경우, 여기에 해당하는 코드(모두 externals 폴더에 있음) 파일을 수정하지 않으면서, 바이너리(프로그램) 형태로 배포할 때 프로그램 안에 이 저작자 및 라이센스를 명시하면 됩니다.

