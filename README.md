# GIJO Drink

모임 자리에서 폰 한 대로 여럿이 하는 브라우저 게임 모음입니다. 설치나 로그인 없이 열고, 한 번 열어 두면 인터넷 없이도 실행됩니다.

- **바로 열기**: https://gijotour.github.io/gijodrink/
- **소개**: https://gijo.co.kr/drink

## 모임 게임 11종

| 게임 | 내용 |
|---|---|
| [미션 룰렛](https://gijotour.github.io/gijodrink/#play=roulette) | 미션을 적고 돌려서 정하기 |
| [여행자 라이어 게임](https://gijotour.github.io/gijodrink/#play=liar) | 여행 단어를 보고 대화로 라이어 찾기 |
| [이마 단어 퀴즈](https://gijotour.github.io/gijodrink/#play=forehead) | 이마에 댄 단어를 설명 듣고 맞히기 |
| [10초 맞추기](https://gijotour.github.io/gijodrink/#play=tensec) | 가려진 시계를 감으로 멈춰 겨루기 |
| [번개 반응 대결](https://gijotour.github.io/gijodrink/#play=react) | 신호가 오면 가장 먼저 누르기 |
| [시간 폭탄](https://gijotour.github.io/gijodrink/#play=bomb) | 터지기 전에 옆 사람에게 넘기기 |
| [카드 뒤집기](https://gijotour.github.io/gijodrink/#play=cards) | 인원수만큼 깔린 카드를 한 장씩 |
| [크로커다일 룰렛](https://gijotour.github.io/gijodrink/#play=crocodile) | 함정 이빨을 피해 번갈아 누르기 |
| [터치 룰렛](https://gijotour.github.io/gijodrink/#play=finger) | 손가락을 올리고 기다리면 당첨자 결정 |
| [찰랑찰랑 타이타닉](https://gijotour.github.io/gijodrink/#play=titanic) | 잔이 가라앉지 않게 조금씩 채우기 |
| [러브 드링크](https://gijotour.github.io/gijodrink/#play=bridge) | 손가락을 올린 사람 중 둘을 연결 |

터치 룰렛과 러브 드링크는 여러 손가락을 함께 대는 게임이라 스마트폰이나 태블릿에서 합니다.
인원수와 룰렛에 적은 미션은 쓰는 기기의 브라우저에만 남고, 서버로 보내지 않습니다.

## 고칠 때

- 게임 전체가 `index.html` 한 파일입니다. 이 파일을 브라우저로 열면 바로 확인할 수 있습니다.
- `main`에 푸시하면 GitHub Pages가 바로 배포합니다.
- 그림 파일을 같은 이름으로 바꿔 올렸다면 `sw.js`의 `VERSION`을 올립니다. `index.html`만 고쳤다면 올리지 않아도 됩니다.
- 주소 끝의 `#play=` 이름은 홈페이지의 [게임 목록](https://gijo.co.kr/games)이 씁니다. 이름을 바꾸면 홈페이지([Labs](https://github.com/gijotour/Labs))의 링크도 함께 고칩니다.
- [gijotalk](https://github.com/gijotour/gijotalk) 앱 안에 이 게임의 사본(`public/game/gijo-drink.html`)이 있습니다. 게임을 고치면 사본도 함께 고칩니다. 설치 단추, 서비스 워커 등록, GIJO Tour 배너는 사본에 넣지 않습니다.
