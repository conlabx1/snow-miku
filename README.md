# snow-miku

Claude 데스크톱 앱의 대화 배경을 눈 내리는 겨울밤으로 바꾸는 모드입니다. 창 오른쪽에 2019 스노우 프린세스 유키미쿠와, 맥북으로 일하는 Clawd 가 함께 있습니다.

- 어두운 얼음빛 색 테마가 함께 들어 있습니다.
- `/snow-off` 로 끄고 `/snow-on` 으로 다시 켭니다.
- 데스크톱·모바일 앱에서만 보입니다. 터미널에는 배경이 없습니다.

## 설치

터미널의 Claude Code 프롬프트에서:

```
/plugin install snow-miku --marketplace conlabx1/snow-miku
```

셸에서:

```bash
claude plugin install snow-miku --marketplace conlabx1/snow-miku
```

데스크톱 앱에서는 `/plugin` 이 안 되므로, 프롬프트 상자 옆 + → Plugins → Add marketplace 에 `conlabx1/snow-miku` 를 넣고 Add plugin 을 누릅니다.

## 아트워크 안내

`hooks/miku-layers.js`에 담긴 2019 스노우 프린세스 유키미쿠 벡터 일러스트는 AI로 생성한 팬 아트입니다.

`hooks/miku-layers.js` uses an AI-generated vector illustration of 2019 Snow Princess Snow Miku.

## 라이선스

소스 코드에는 [MIT-AIR v1.1 라이선스](./LICENSE)가 적용됩니다. 캐릭터 아트워크, 미쿠 캐릭터 명칭(Hatsune Miku, Snow Miku, 유키미쿠, 初音ミク, 雪ミク), `hooks/register.ts`의 Clawd 픽셀 마스코트 모티프는 MIT-AIR v1.1 적용 대상에서 제외됩니다. 미쿠 일러스트는 피아프로 캐릭터 라이선스(PCL)에 따라 무상 배포하는 비공식·비영리 2차 창작물입니다. 자세한 내용은 [PCL 요약](https://piapro.jp/license/pcl/summary), [공식 캐릭터 이용 지침](https://piapro.jp/license/character_guideline), [아트워크 라이선스 안내](./LICENSE-ASSETS.md)를 참고하세요.

이 프로젝트는 Crypton Future Media, INC. 및 해당 플랫폼·하드웨어 상표권자와 제휴 관계가 없으며, 이들의 보증이나 후원을 받지 않습니다. Hatsune Miku, 初音ミク, Piapro는 Crypton Future Media, INC.의 등록상표입니다.

The [MIT-AIR License v1.1](./LICENSE) covers source code only. It excludes character artwork, the Miku character names (Hatsune Miku, Snow Miku, 유키미쿠, 初音ミク, 雪ミク), and the Clawd pixel mascot motif in `hooks/register.ts`. The Miku illustration is an unofficial, non-commercial fan work distributed without charge under the Piapro Character License (PCL). See the [PCL summary](https://piapro.jp/license/pcl/summary), the official [Character Usage Guidelines](https://piapro.jp/license/character_guideline), and the [asset license details](./LICENSE-ASSETS.md).

This project is not affiliated with, endorsed by, or sponsored by Crypton Future Media, INC. or the respective platform and hardware trademark holders.

© Crypton Future Media, INC. www.piapro.net

Hatsune Miku, 初音ミク, and Piapro are registered trademarks of Crypton Future Media, INC.
