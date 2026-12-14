# 기능별 3D 뇌 지도

사람 뇌를 기능별로 색칠한 3D 모델을 웹 브라우저에서 돌려 보고, 확대하고, 부위를 눌러 설명을 읽는 뷰어입니다.

## 기능

- **3D 조작**: 끌어서 회전, 휠로 확대, 오른쪽 버튼으로 이동
- **88개 부위**: 대뇌피질 68개 영역(반구당 34개)과 해마, 편도체, 기저핵, 시상, 복측 간뇌, 소뇌, 뇌간, 뇌량
- **색 기준 3가지**: 기능별 / 엽별 / Yeo 7 네트워크별
- **묶어 보기**: 목록에서 묶음을 누르면 그 묶음만 남고 나머지는 흐려짐
- **속 구조 보기**: 피질 투명도 조절, 좌우 반구 벌리기
- **자동 소개**: 뇌가 한 바퀴 돌면서 부위가 하나씩 빛나고 말풍선으로 설명 (← → 키로 이전·다음, Esc로 멈춤)
- **교재 근거 표시**: 설명마다 대조한 교재와 PDF 쪽수 표시, 교재에 없는 내용은 "교재 밖 보충"으로 구분

## 실행 방법

`index.html`이 `brain.json`을 불러오므로 파일을 더블클릭해서는 열리지 않고, 웹 서버를 거쳐야 합니다.

```bash
# 이 폴더에서
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

GitHub Pages로 배포해도 그대로 작동합니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 뷰어 전체(화면, 스타일, 코드, 부위 설명, 네트워크 겹침 비율) |
| `brain.json` | 3D 메쉬 88개. 한 줄에 부위 하나, 꼭짓점(int16)과 면(uint16)을 base64로 담음 |

## 자료 출처

- **뇌 모양**: 실제 사람 MRI를 FreeSurfer로 처리한 표면 메쉬. [BrainPainter](https://github.com/mrazvan22/brain-coloring)(Marinescu 외, 2019, CC BY 3.0)의 템플릿 메쉬를 면 수를 약 4분의 1로 줄여 사용
- **영역 경계**: Desikan-Killiany 지도 (Desikan 외, 2006, NeuroImage). 피질하 구조는 FreeSurfer aseg 구획
- **네트워크**: Yeo 외 (2011, J Neurophysiol) 7개 네트워크. fsaverage5 표준 뇌에서 각 영역과 네트워크가 겹치는 면적 비율을 계산해 가장 많이 겹치는 네트워크로 색칠
- **기능 설명**: 공개 신경과학 교재 5권과 대조
  - BN: Introduction to Behavioral Neuroscience (OpenStax)
  - FN: Foundations of Neuroscience (Henley)
  - IN: Introduction to Neuroscience
  - ON: Open Neuroscience Initiative
  - BF: Brain Facts
- **3D 엔진**: three.js r128

## 알아 둘 점

- 영역 하나에 기능 하나가 대응하지는 않습니다. 기능 색은 각 영역의 대표 역할 하나를 고른 것입니다.
- 네트워크 색은 영역 단위 근사입니다. 여러 네트워크에 걸친 영역은 눌렀을 때 나오는 겹침 비율을 보세요.
- 이 모델은 한 사람의 뇌입니다. 사람마다 주름 모양과 영역 경계가 조금씩 다릅니다.
- 학습용 자료이며 의학적 판단에 쓸 수 없습니다.
