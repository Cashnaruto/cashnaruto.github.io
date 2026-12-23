# Jay SYNC Lab 홈페이지

`index.html`을 더블클릭하면 브라우저에서 바로 볼 수 있습니다. 페이지가 바뀔 때의 모핑 효과는 인터넷에 올린 뒤(GitHub Pages 등)에 나옵니다.

| 파일 | 내용 |
|---|---|
| `data/lab.js` | 이메일, 소속(정해지면 입력), 논문 수·인용 수 등 숫자 |
| `data/people.js` | 경력, 학력 |
| `data/publications.js` | 논문 |
| `data/record.js` | 특허, 연구비, 수상 |
| `index.html` | 첫 페이지 |
| `research.html` | 연구 |
| `jaehoon-kim.html` | 소개, 경력, 학력 |
| `publications.html` | 논문 |
| `record.html` | 특허, 연구비, 수상 |
| `contact.html` | 연락처 |
| `style.css` | 색과 글꼴 |
| `images/` | 3D 이미지 (개념도) |
| `images/covers/` | 저널 표지. 파일을 넣으면 논문 페이지 맨 위에 나옵니다. 파일 이름은 `data/publications.js`의 `cover` 값과 같아야 합니다. |
| `logo/` | 로고: color(밝은 배경), white(어두운 배경), mono(흑백), sync(글자 로고만). 인쇄물에는 SVG를 쓰세요. |

## GitHub Pages에 올리기
1. GitHub에서 새 저장소를 만들고 이 폴더 안의 파일을 모두 올립니다.
2. Settings > Pages에서 Deploy from a branch, `main`, `/ (root)`를 고르고 저장합니다.
