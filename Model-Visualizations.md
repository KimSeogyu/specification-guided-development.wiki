# Pele 모델 그림

[한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English)

SGD 플러그인은 모델의 IR을 Pele로 렌더링하여 구조와 전이를 보여준다. 아래 그림은 이 저장소에 커밋된 Architecture와 Order 예제를 함께 표시한 것이다. 실제 Parangsae 모델은 이 문서 아래의 별도 링크에서 볼 수 있다.

![Pele Architecture and Order example](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

[SVG](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

## 출력 파일

`sgd_visualize` 도구와 CLI는 같은 IR에서 `index.html`, `structure.svg`, `structure.mmd`, `models.json`을 생성한다. SVG는 문서에 넣을 정적 그림이고, HTML은 모델을 탐색하는 오프라인 뷰어다.

이 Wiki에는 SVG를 표시했다. 모델 선택·확대·전이 필터를 사용하려면 HTML 파일을 내려받아 브라우저에서 연다. GitHub의 HTML 파일 링크는 소스 보기로 연결되므로, 뷰어는 내려받은 파일에서 실행한다.

[Compiler documentation](https://github.com/KimSeogyu/specification-guided-development/blob/528443351deeb944a308cfca39a1d6e55b3753c8/docs/compiler.md) · [Example files](https://github.com/KimSeogyu/specification-guided-development/tree/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization)

## Parangsae 모델

[Parangsae 모델 그림](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations)은 해당 프로젝트가 선택한 SDK 버전과 커밋된 IR을 사용한다. 그림과 함께 source revision을 확인하고, 모델 검증 결과는 그 revision의 TLC 기록에서 확인한다.
