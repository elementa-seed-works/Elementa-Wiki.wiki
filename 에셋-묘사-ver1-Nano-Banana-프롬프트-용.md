[🏠 Home](Home) › [📑 Wiki](Wiki) › [🌳 엘리멘타 PRD](엘리멘타-PRD) › [🌱 4. 스테이지](4.-스테이지) › [✨ 4-2. 빛의 방](4-2.-빛의-방) › **에셋 묘사 ver1 - Nano Banana 프롬프트 용**

# 에셋 묘사 ver1 - Nano Banana 프롬프트 용

<!-- notion-sync:body -->
# 빛의 방 — 컨셉아트 발주서 (Nano Banana 판)

> 🍌 원본 발주서는 SDXL 기준으로 쓰여 있다. 이 페이지는 같은 내용을 Nano Banana(Gemini 3 Pro Image)에 맞춰 다시 쓴 것이다. 항목 번호와 치수는 원본과 동일하므로 서로 대조해 볼 수 있다.
> 원본: [요소 묘사 모음](에셋-묘사-ver-1) · 기획: [ver 6. Full — 빛의 방](상세-명세-ver-2-Stage-1) · [ver4 — 공방 증폭기](상세-명세-ver-2-Stage-2)

> 원본의 부록(구현 계획)은 컨셉아트 발주 내용이 아니므로 옮기지 않았다.

## 0-1. 모델과 설정

- 모델은 Nano Banana Pro(Gemini 3 Pro Image)를 명시해 고른다. 앱 기본 빠른 모델은 출력 픽셀이 절반 이하라 이 발주서가 요구하는 재질 밀도가 나오지 않는다.
- 해상도는 2K 이상. 오브젝트 단독 컷은 4K로 올릴 값어치가 있다.
- 종횡비는 항목마다 지정해 두었다. 세로로 긴 대상은 2:3, 와이드 전경은 16:9다.
- 프롬프트는 한국어와 영어를 병기했다. 지시 이해에는 둘 다 문제가 없으나, 화면에 문자나 치수 라벨을 렌더해야 하는 항목은 영어 쪽을 쓴다. 한글 문자 렌더는 아직 깨진다.
- 각 항목은 자족적이다. 공통 스타일을 앞에 따로 붙일 필요가 없다.

## 0-2. 작업 순서와 참조 이미지

Nano Banana의 가장 큰 무기는 참조 이미지를 물려 톤을 유지하는 것이다. 텍스트만으로 30장을 뽑으면 항목마다 석재 색과 조도가 어긋나 한 맵으로 읽히지 않는다. 아래 순서를 지키고, 각 항목에 적힌 참조 이미지를 함께 첨부한다.

A-1이 전부의 기준이다. 마음에 드는 한 장이 나올 때까지 A-1만 반복해 뽑고, 그 뒤로는 그 이미지를 놓지 않는다.

| 차수 | 항목         | 첨부할 참조        | 이유                               |
| -- | ---------- | ------------- | -------------------------------- |
| 1차 | A-1        | 없음            | 기준 이미지. 이 한 장으로 석재 색·조도·붓결이 확정된다 |
| 1차 | A-2 · A-3  | A-1           | 같은 방의 다른 각도이므로 같은 톤이어야 한다        |
| 2차 | A-4        | A-1 + A-3     | 요람. 크리스탈 색과 주변 석재 반사를 함께 물린다     |
| 2차 | A-5 · A-6  | A-4           | 같은 구의 내부와 표면 부속                  |
| 2차 | A-7        | A-1 + A-4     | 덩굴 기둥. 구를 받쳐 든 관계가 유지돼야 한다       |
| 2차 | A-8        | A-7           | 같은 줄기의 클로즈업                      |
| 3차 | A-9        | A-3 + A-7     | 제단. 바닥 재질과 기단이 이어진다              |
| 3차 | A-10       | A-9           | 같은 광석의 낱개 컷                      |
| 3차 | A-11       | A-3           | 황동 톤 기준을 물린다                     |
| 3차 | A-12       | A-11          | 받침대와 같은 황동이어야 한다                 |
| 3차 | A-13       | A-3           | 기단 위에 놓이는 소품                     |
| 3차 | A-14       | A-3 + A-6     | 벽 재질과 자물통 형태를 둘 다 물린다            |
| 4차 | B-1        | A-1 (화풍 앵커로만) | 공간은 정반대여야 한다. 붓결과 마모 표현만 가져온다    |
| 4차 | B-2 – B-12 | B-1           | 공방 집기. 나무·무쇠 톤을 공유한다             |
| 5차 | A-15       | A-1 + A-12    | 키아트. 방과 거울이 이미 확정된 뒤라야 성립한다      |
| 5차 | C-1 · C-2  | B-4           | 게시판 안의 도해이므로 게시판 결과를 물린다         |
| 5차 | C-3        | A-15 + B-11   | 마지막 컷. 방과 장치가 다 나온 뒤             |

## 0-3. SDXL판 주의사항의 대응

원본 0-1에 적힌 30장의 실패 경험을 Nano Banana 기준으로 다시 판정했다.

| SDXL판 지침                   | Nano Banana 대응                                                                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 화풍 지시를 프롬프트 맨 앞에           | 위치 민감도는 크게 줄었다. 대신 첫 문장에 "무엇을 그린 그림인가"를 선언하는 방식은 그대로 유효하므로 유지했다                                                                              |
| 세로로 긴 대상은 세로 해상도로          | 동일하게 유효. 프레임 비율을 종횡비 값으로 지정했다                                                                                                                |
| 개수 지시가 안 지켜진다              | 여전하다. 20, 25, 48 같은 수는 정확히 나오지 않는다. 그래서 개수 대신 배치 서술("빈틈 없이 균일한 간격으로 둘러선 고리")로 바꿔 적었다. 정확한 개수가 필요하면 뽑은 뒤 편집 프롬프트로 보정한다 — 이쪽이 nano banana의 장기다 |
| 네거티브를 과하게 넣으면 대상이 사라진다     | nano banana에는 네거티브 필드가 없다. 원본의 금지 목록을 전부 긍정 서술로 바꿨다. "광나는 대리석 금지"는 "표면이 분필처럼 빛을 흡수한다"로 적어야 먹는다                                               |
| 두 상태를 한 장에 요구하면 둘 다 실패한다   | Pro는 분할 패널을 처리한다. 좌우 2분할과 각 패널의 위치를 명시하면 대개 잡힌다. 해당 항목은 분할 컷으로 다시 썼다. 실패하면 상태별로 나눠 뽑고 두 번째는 첫 결과를 참조로 넣어 편집으로 만든다                            |
| 요소를 여섯 개 넘게 나열하면 뒤쪽이 버려진다  | 완화됐으나 남아 있다. 조립이 복잡한 항목은 왼쪽에서 오른쪽으로 읽히는 배치 순서로 서술했다                                                                                          |
| 같은 것을 다른 이름으로 부르면 결과가 달라진다 | 유효. 원본이 찾아낸 단어("연금술 실험대")를 그대로 썼다                                                                                                            |
| 치수선을 화면에 그려도 된다            | Pro는 문자 렌더가 되므로 이제 적극적으로 요구할 수 있다. 단 라벨은 영문과 숫자로만 쓴다. 해당 항목의 영어 프롬프트에 치수 주석 지시를 넣어 두었다                                                       |

## 0-4. 공통 스타일 문장

각 항목 프롬프트 첫머리에 압축해 넣어 두었으므로 따로 붙일 필요는 없다. 아래는 전문이며, 새 항목을 추가할 때 첫머리로 쓴다.

```plain text
판타지 VR 게임의 실내 환경 컨셉아트. 손으로 칠한 듯한 스타일라이즈드 게임 아트이며 사진 렌더가 아니다. 실루엣이 단순하고 또렷하게 읽히고, 형태는 실제보다 조금 과장되어 덩어리감이 있으며, 표면에 옅은 붓결이 남는다. 최종적으로 3D로 만들 자료이므로 형태와 재질이 명확하게 읽혀야 한다.

배경은 오래 버려진 신전과 그에 딸린 공방이다. 빛을 다루던 종족이 쓰다 떠난 뒤 수백 년이 지났다. 재질은 세 가지로 통일한다. 무광 상아색 신전 석재(#EDE6D6, 분필처럼 빛을 흡수하는 표면에 옅은 결이 흐른다), 낡은 황동(#B08D4A), 어두운 청동(#7A6230)이다. 녹청(#4A7A6A)은 오목한 틈새에만 얕게 앉는 강조색이고, 넓은 면은 언제나 따뜻한 상아색과 황동이 지배한다.

조명은 전반적으로 어둑하다. 광원은 위에서 내려오는 흰 자연광, 색유리를 통과한 은은한 색광, 스스로 빛나는 광석뿐이다. 분위기는 성스럽고 고요하고 쓸쓸하다. 빛은 은은하고 물리적이며 마법 이펙트가 아니다. 모든 물건에 세월이 얹혀 있다. 먼지, 변색, 깨진 모서리, 벽을 타고 흘러내린 물 얼룩과 그을음, 손이 닿은 자리만 닳아 반들거리는 자국.

어둑하지만 검지 않다. 조도가 낮아도 석재는 상아색으로 읽히고, 그림자는 색이 있는 어둠이다. 모든 표면은 무광이며 젖은 듯한 광택도 거울 같은 바닥 반사도 없다. 다듬은 석재 건축이고 흙벽이나 동굴이 아니다. 장식은 추상 각인과 식물 문양뿐이다. 사람 형상 조각도, 문자나 룬도, 실제 종교 상징도 없다. 색은 전부 낮은 채도로 유지한다.
```

```plain text
Hand-painted stylized concept art for a fantasy VR game interior. Painterly game art, not a photographic render. Silhouettes read simply and clearly, forms are slightly exaggerated with a sense of mass, faint brushwork stays visible on surfaces. This is reference for 3D production, so shapes and materials must read unambiguously.

The setting is a long-abandoned temple and its adjoining workshop, left behind centuries ago by a race that worked with light. Materials are unified into three: matte ivory temple stone (#EDE6D6, a chalky light-absorbing surface with faint veining), aged brass (#B08D4A), and dark bronze (#7A6230). Verdigris (#4A7A6A) sits only in recessed crevices as an accent; broad surfaces are always dominated by warm ivory and brass.

Lighting is dim overall. The only light sources are white daylight falling from above, soft colored light filtered through stained glass, and self-luminous stones. The mood is sacred, still, and lonely. Light is soft and physical, never a magic effect. Everything carries age: dust, discoloration, chipped edges, water stains and soot running down walls, polish worn only where hands touched.

Dim but not black. Even at low light the stone still reads as ivory, and shadows are colored darkness. Every surface is matte, with no wet-looking sheen and no mirror-like floor reflection. This is dressed stone architecture, not adobe or a cave. Ornament consists only of abstract engraving and plant motifs. No human figures or faces, no letters or runes, no real-world religious symbols. Keep all colors at low saturation.
```

---

# A. 빛의 방

## A-1. 방 전경 (와이드)

종횡비 16:9 · 참조 없음 · 이 한 장이 이후 전부의 기준이다

```plain text
판타지 VR 게임 실내 환경의 스타일라이즈드 컨셉아트. 손으로 칠한 듯한 붓결이 남는 게임 아트이며 사진 렌더가 아니다. 원통형 신전 홀의 와이드 전경을 사람 눈높이에서 그린다.

방은 안지름 19.8m, 수직 벽 높이 22m로 대성당처럼 높다. 벽 위로 다면체 돔이 덮이는데 한가운데가 지름 16m 원으로 완전히 뚫려 흰 하늘이 그대로 보인다. 이 구멍은 방 안지름의 8할이라 장식적인 채광창이 아니라 천장이 거의 통째로 열린 상태다. 돔은 그 구멍을 둘러싼 폭 2m가량의 고리로만 남고, 남은 돔 면 전체가 사다리꼴 색유리 패널로 채워지고 패널 사이마다 황동 갈빗대가 방사형으로 뻗는다.

구멍에서 흰 빛기둥이 거의 수직으로 쏟아져 내려온다. 빛기둥 한가운데, 바닥에서 5.5m 높이에 지름 3.4m의 반투명 연푸른 크리스탈 구가 떠 있고, 바닥에서 솟아오른 금속 덩굴 기둥이 그것을 두 손으로 받쳐 든 것처럼 지탱한다. 구 발치에는 낮은 원형 3단 제단이 퍼지고 그 위에 스스로 빛나는 청록색 광석들이 흩어져 있다.

바닥에는 지름 14m 원을 따라 황동 받침대들이 빈틈 없이 균일한 간격으로 둘러서 있고 각각 은빛 거울판을 이고 있다. 몇 자리는 접시가 비었고, 거울 몇 장은 바닥에 넘어져 먼지를 쓴 채 빛을 흐릿하게 되쏜다. 천장 개구부가 거울 고리보다 크므로 빛기둥이 거울 고리를 전부 덮는다. 받침대는 하나도 빠짐없이 빛 안에 들어가 있고, 그늘에 잠긴 거울은 없다. 받침대가 만드는 긴 그림자는 고리 바깥으로 뻗는다.

색유리를 통과한 색광이 여러 갈래로 비스듬히 내려와 벽면과 바닥 가장자리를 물들인다. 가운데는 희고 강하게, 가장자리는 색색으로 은은하게. 공기 중에 먼지가 떠다닌다.

재질은 무광 상아색 신전 석재(#EDE6D6, 분필처럼 빛을 흡수하는 표면에 옅은 결), 낡은 황동(#B08D4A), 어두운 청동(#7A6230)으로 통일한다. 녹청(#4A7A6A)은 오목한 틈새에만 얕게 앉는다. 전체 조도는 낮지만 벽과 바닥이 상아색으로 읽힐 만큼은 밝고, 그림자는 색이 있는 어둠이다. 모든 표면은 무광이며 젖은 광택도 거울 같은 바닥 반사도 없다. 다듬은 석재 건축이다. 벽에는 세월의 먼지와 변색, 흘러내린 물 얼룩과 그을음이 얹혀 있다. 장식은 추상 각인과 식물 문양뿐이다. 분위기는 성스럽고 고요하고 쓸쓸하며 색은 전부 낮은 채도다.
```

```plain text
Hand-painted stylized concept art of a fantasy VR game interior, painterly with visible brushwork, not a photographic render. A wide establishing shot of a cylindrical temple hall from human eye level.

The hall is 19.8m in inner diameter with vertical walls 22m high, cathedral-tall. A faceted dome caps the walls, but its center is fully open as a 16m circle showing bare white sky. That opening is 80 percent of the room's diameter, so this is not a decorative skylight: the ceiling is almost entirely gone. The dome survives only as a ring roughly 2m wide around the hole, and that whole remaining surface is filled with trapezoidal stained-glass panels separated by radiating brass ribs.

A near-vertical column of white light pours down through the opening. At its center, floating 5.5m above the floor, sits a translucent pale-blue crystal sphere 3.4m across, held up by a metal vine pillar rising from the floor as if cupped in two hands. Around its foot spreads a low circular three-tier altar scattered with self-luminous teal glowstones.

On the floor, brass pedestals stand in an unbroken evenly spaced ring 14m in diameter, each carrying a silver mirror plate. A few cradles sit empty, and a few mirrors have toppled onto the floor, dust-covered, throwing back a dulled reflection. Because the ceiling opening is wider than the mirror ring, the light column covers the entire ring: every pedestal stands inside the light and none is left in shade. The long shadows the pedestals cast reach outward beyond the ring.

Colored light filtered through the stained glass slants down in several shafts, tinting the walls and the outer floor. The center is white and strong, the edges softly polychrome. Dust drifts in the air.

Materials unify into matte ivory temple stone (#EDE6D6, a chalky light-absorbing surface with faint veining), aged brass (#B08D4A), and dark bronze (#7A6230). Verdigris (#4A7A6A) sits only in recessed crevices. Overall light is low but still bright enough that walls and floor read as ivory, and shadows are colored darkness. Every surface is matte, with no wet sheen and no mirror-like floor reflection. This is dressed stone architecture. The walls carry age: dust, discoloration, water stains and soot running down. Ornament is only abstract engraving and plant motifs. The mood is sacred, still, and lonely, with all colors held at low saturation.
```

## A-2. 천장 다면체 돔과 스테인드글라스 (올려다본 뷰)

종횡비 1:1 · 참조 A-1

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트이며 사진 렌더가 아니다. 신전 홀 바닥에서 천장을 똑바로 올려다본 구도.

벽 상단 22m 지점의 돌림띠에서 시작해 안쪽과 위로 휘어 오르는 다면체 돔. 매끈한 구면이 아니라 사다리꼴 패널 48장으로 각지게 분할되어 있다. 패널 사이마다 폭 20cm의 황동 갈빗대가 도드라져 방사형으로 뻗어 오르고, 중앙에서 모여 폭 60cm 황동 테두리 링을 이룬다. 링 안쪽 면에 추상 각인이 둘러져 있다.

링 안쪽은 지름 16m 원으로 완전히 뚫려 흰 하늘이 그대로 보이며 눈부시게 밝아 거의 하얗게 날아간다.

갈빗대 사이 패널마다 납선으로 나뉜 색유리 조각 수십 장이 채워져 있다. 조각 크기는 15cm에서 40cm 사이. 색은 구멍에 가까운 안쪽이 옅고 맑으며(연한 청록 #A8D8D0, 연노랑 #F0E0A0) 바깥으로 갈수록 깊어진다(짙은 청 #2E5C8A, 자주 #6B2E6B, 진홍 #8E2318). 문양은 빛줄기가 중심에서 뻗어 나가는 추상 방사 문양이고 글자나 사람 형상은 없다.

패널 서너 장은 유리가 깨져 나가 그 자리에 하늘이 그대로 보이고 납선만 앙상하게 남았다. 유리 안쪽 면에는 먼지가 앉아 색이 살짝 탁하다. 황동은 낡아 어둡고 오목한 곳에 녹청(#4A7A6A)이 얕게 앉았다. 낮은 채도, 무광 표면.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art, not a photographic render. Looking straight up at the ceiling from the floor of the temple hall.

A faceted dome springs from a cornice at the top of the 22m wall and curves inward and upward. It is not a smooth shell but is divided into 48 angular trapezoidal panels. Between every panel a 20cm brass rib stands proud, radiating upward and converging at the center into a 60cm-wide brass rim ring. The inner face of that ring carries abstract engraving.

Inside the ring the ceiling is fully open as a 16m circle of bare white sky, so bright it blows almost pure white.

Each panel between the ribs is filled with dozens of stained-glass pieces divided by lead lines, each piece 15 to 40cm across. Color runs pale and clear near the opening (soft teal #A8D8D0, pale yellow #F0E0A0) and deepens outward (deep blue #2E5C8A, purple #6B2E6B, crimson #8E2318). The motif is an abstract radial pattern of light rays spreading from the center, with no lettering and no human figures.

Three or four panels have lost their glass entirely, showing bare sky through skeletal lead lines. Dust has settled on the inner face of the glass, muddying the colors slightly. The brass is dark with age with shallow verdigris (#4A7A6A) in its recesses. Low saturation, matte surfaces.
```

## A-3. 바닥과 벽 디테일

종횡비 4:3 · 참조 A-1

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 상아색 석재 신전 내부의 벽 한 구간과 그 앞 바닥을 함께 담는 컷. 이 컷은 맵 전체의 재질 기준이 되므로 표면 질감이 또렷하게 읽혀야 한다.

바닥은 폭 1.2m 부채꼴 판석이 방의 중심에서 방사형으로 깔린 구성이다. 판석 사이에 폭 2cm 짙은 회갈색 줄눈. 표면에 옅은 결이 흐르고 은은한 광택이 있으나 사물이 비치지는 않는다. 중심에서 반지름 3m, 5m, 7m 자리에 폭 12cm 황동 상감 띠가 동심원으로 박혀 있고 군데군데 검게 변색됐다. 바닥 전체에 얇은 먼지가 앉았고 사람이 다닌 자리만 닦여 석재가 드러난다.

벽은 48면 각기둥의 한 구간이다. 아래 2m는 세월 때가 짙게 껴 어둡고 위로 갈수록 밝아진다. 폭 넓은 붙임기둥이 바닥에서 상단 돌림띠까지 통으로 올라가며, 기둥 머리에 얕은 황동 장식 띠가 둘러져 있다. 기둥 사이마다 얕은 아치형 벽감이 파여 있고 안은 비어 그림자가 고인다. 몇 곳에는 부서진 봉헌물 조각이 남아 있다. 높이 4.5m에 황동 브래킷과 유리 등피의 벽등이 걸려 호박색으로 약하게 탄다.

석재는 무광 상아색(#EDE6D6)이며 분필처럼 빛을 흡수하는 표면에 옅은 결이 있다. 황동은 낡은 #B08D4A, 오목한 틈새에만 녹청 #4A7A6A. 벽을 타고 흘러내린 물 얼룩과 그을음, 깨진 모서리가 남아 있다. 조도는 낮되 석재는 상아색으로 읽히고 그림자는 색이 있는 어둠이다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. A section of wall inside an ivory stone temple together with the floor in front of it. This shot sets the material standard for the whole map, so surface texture must read clearly.

The floor is laid in 1.2m-wide wedge-shaped flagstones radiating from the room's center, with 2cm dark grey-brown grout between them. Faint veining runs through the surface with a soft sheen, but nothing reflects in it. Concentric 12cm brass inlay bands are set into the floor at radii of 3m, 5m, and 7m, tarnished dark in places. A thin layer of dust covers everything except the paths where people walked, which are rubbed clean down to the stone.

The wall is one segment of a 48-sided prism. Its lowest 2m is darkened with grime and it lightens as it rises. Broad pilasters run unbroken from floor to the upper cornice, each capped with a shallow brass decorative band. Between the pilasters shallow arched niches are cut into the wall, empty and pooled with shadow; a few still hold broken fragments of votive objects. At 4.5m height a wall lamp on a brass bracket with a glass shade burns faintly amber.

The stone is matte ivory (#EDE6D6), chalky and light-absorbing with faint veining. Brass is aged #B08D4A with verdigris #4A7A6A only in the recesses. Water stains and soot run down the wall and edges are chipped. Light is low, yet the stone still reads as ivory and shadows are colored darkness. Low saturation.
```

## A-4. 요람 — 크리스탈 구

종횡비 1:1 · 참조 A-1 + A-3

```plain text
첨부한 이미지들과 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 오브젝트 단독 컷으로, 중립적인 회색 배경에 3/4 각도로 놓는다.

지름 3.4m의 반투명 크리스탈 구. 매끈한 구가 아니라 여러 평면으로 깎인 다면체이며 면이 아주 촘촘해 멀리서는 구로 읽히되 가까이서는 낱낱의 평면이 보인다. 면마다 주변 빛을 따로 반사해 밝기가 제각각이다. 색은 서늘한 연푸른 수정(#B8CEDC)이고 반투명하여 안쪽이 어렴풋이 비친다.

면과 면 사이 이음선을 따라 붉은 실선(#C63A2E)이 실핏줄처럼 구 전체에 뻗어 있다. 아주 희미하게 빛나며 맥동하는 중이다.

구 위쪽에 지름 1.1m의 원형 뚜껑이 덮여 있다. 이음매가 안에서 닫힌 형태이며 바깥에는 손잡이도 걸쇠도 없다. 안에서 잠갔다는 사실이 형태만으로 드러나야 한다.

구 적도 부근의 한 평면에 지름 22cm의 황동 자물통이 6cm 돌출해 박혀 있다. 열쇠 구멍이 뚫려 있고 둘레에 추상 각인이 둘러져 있으며, 황동 열쇠가 꽂혀 있다.

황동은 낡은 #B08D4A이며 오목한 곳에 녹청 #4A7A6A이 얕게 앉았다. 표면에 오래된 먼지와 미세한 흠집. 발광은 은은하고 물리적이며 네온이나 마법 이펙트가 아니다. 낮은 채도, 무광 표면.
```

```plain text
Match the style, materials, and lighting of the attached images. Hand-painted stylized game concept art. A single object study on a neutral grey background at a three-quarter angle.

A translucent crystal sphere 3.4m in diameter. Not a smooth ball but a polyhedron cut into many flat facets, dense enough that it reads as a sphere from a distance while individual planes are visible up close. Each facet catches surrounding light separately, so their brightnesses differ. The color is cool pale-blue crystal (#B8CEDC), translucent enough that the interior shows dimly through it.

Along the seams between facets, thin red lines (#C63A2E) run across the whole sphere like capillaries. They glow very faintly and are mid-pulse.

A circular lid 1.1m across caps the top of the sphere. Its seam is formed as if closed from the inside, and there is no handle or latch anywhere on the outside. The shape alone must say it was locked from within.

On one facet near the sphere's equator, a circular brass lock 22cm across is set into the surface, protruding 6cm. It has a keyhole, abstract engraving around its rim, and a brass key sitting in it.

Brass is aged #B08D4A with shallow verdigris #4A7A6A in the recesses. Old dust and fine scratches on the surfaces. The glow is soft and physical, never neon or a magic effect. Low saturation, matte surfaces.
```

## A-5. 요람 내부 — 잠든 정령

종횡비 1:1 · 참조 A-4

```plain text
첨부한 이미지와 같은 구, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 크리스탈 구 안을 바싹 들여다본 구도이며, 반투명한 결정면 너머로 내부가 보인다.

구 한가운데에 지름 0.45m의 작은 보석 하나가 떠 있다. 여러 면으로 깎인 물방울 형태이며 색은 옅은 호박빛(#FFD9A0)이다. 사람 형상도 생물 형상도 아닌 순수한 결정 덩어리이고, 얼굴이나 팔다리로 읽히는 부분은 없다. 아주 느리게 자전하는 중이다.

스스로 아주 희미하게 빛나되 고정된 발광이 아니라 물속의 불빛처럼 안에서 천천히 일렁인다.

무엇보다 작아야 한다. 지름 3.4m 구 안에 0.45m 보석 하나뿐이라 내부가 텅 비어 보이고, 원래 크던 것이 오래 자며 여위었다는 인상이 남는다. 보석과 구 벽면 사이는 어스름한 빈 공간이다. 구 안쪽 벽면에 보석의 빛이 옅게 반사되어 면마다 다르게 어른거린다.

바깥을 감싼 결정면은 서늘한 연푸른색(#B8CEDC) 반투명이고 이음선의 붉은 실선(#C63A2E)이 안쪽에서도 어렴풋이 보인다. 발광은 은은하고 물리적이며 낮은 채도다.
```

```plain text
Match the sphere and the style of the attached image. Hand-painted stylized game concept art. A close look into the interior of the crystal sphere, seen through its translucent facets.

At the very center of the sphere floats a single small gem 0.45m across. It is a faceted teardrop form in pale amber (#FFD9A0). It is pure crystal, neither humanoid nor creature-like, with nothing readable as a face or limbs. It is rotating very slowly.

It glows faintly on its own, but not as a fixed emission: the light wavers slowly from within, like a flame seen underwater.

Above all it must read as small. One 0.45m gem inside a 3.4m sphere leaves the interior looking empty, giving the impression of something once larger that has wasted away over a long sleep. The space between the gem and the inner wall is dim and vacant. The gem's light reflects faintly onto the inner facets, shimmering differently on each one.

The enclosing shell is translucent cool pale-blue crystal (#B8CEDC), and the red seam lines (#C63A2E) are dimly visible from inside as well. The glow is soft and physical, at low saturation.
```

## A-6. 자물통과 열쇠

종횡비 3:2 · 참조 A-4 · 좌우 2분할 컷

```plain text
첨부한 이미지와 같은 화풍·재질을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 한 화면을 좌우로 정확히 반씩 나눈 2분할 구성이며, 두 패널 사이에 얇은 구분선을 둔다.

왼쪽 패널은 요람에 물려 있는 상태다. 반투명한 연푸른 크리스탈 구 표면에 지름 22cm 황동 원형 자물통이 박혀 있다. 열쇠 구멍이 뚫려 있고 둘레에 추상 각인이 둘러져 있다. 여기에 황동 열쇠가 꽂혀 있는데 그냥 꽂힌 것이 아니다. 아래에서 올라온 가느다란 청동 덩굴 한 가닥이 자물통을 한 바퀴 감고 열쇠 목을 물어 고정하고 있다. 덩굴은 아래 기둥에서 구 표면을 타고 올라온 것이며 끝이 열쇠를 붙든 채 멈춘다.

오른쪽 패널은 열쇠 단독이다. 길이 18cm 황동 열쇠를 회색 배경에 눕혀 놓는다. 손잡이가 넝쿨 문양으로 꼬여 있어 기둥 덩굴과 같은 계보로 보인다. 날 부분은 단순하고 각진 형태다. 표면이 오래돼 전체가 어둡고 손잡이의 볼록한 부분만 손을 타 닳아 밝게 반들거린다.

황동은 낡은 #B08D4A이고 오목한 틈새에만 녹청 #4A7A6A이 얕게 앉았다. 청동 덩굴은 어두운 #7A6230. 표면은 무광이며 오래된 먼지와 미세한 흠집이 있다. 조도는 낮고 낮은 채도다.
```

```plain text
Match the style and materials of the attached image. Hand-painted stylized game concept art. A two-panel composition splitting the frame into exact left and right halves, with a thin divider between them.

The left panel shows the lock seated in the cradle. A circular brass lock 22cm across is set into the surface of the translucent pale-blue crystal sphere. It has a keyhole and abstract engraving around its rim. A brass key sits in it, but not merely inserted: a slender bronze vine tendril has climbed up from below, wrapped once around the lock, and bitten down on the key's neck to hold it fast. The tendril has grown up from the pillar below across the sphere's surface, and its tip stops where it grips the key.

The right panel shows the key alone, an 18cm brass key laid on a grey background. Its bow is twisted into a vine motif so it clearly belongs to the same lineage as the pillar's vines. The blade is simple and angular. The whole surface is darkened with age, and only the raised parts of the bow are worn bright and glossy from handling.

Brass is aged #B08D4A with shallow verdigris #4A7A6A only in the recesses. The bronze tendril is dark #7A6230. Surfaces are matte with old dust and fine scratches. Low light, low saturation.
```

## A-7. 덩굴 기둥 — 전체

종횡비 2:3 (세로) · 참조 A-1 + A-4 · 이 맵에서 가장 공들일 오브젝트다

```plain text
첨부한 이미지들과 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 오브젝트 단독 컷으로, 중립적인 회색 배경에 3/4 각도로 세워 놓는다. 세로로 긴 프레임을 꽉 채운다.

요람을 떠받치는 유일한 구조물이다. 높이는 바닥에서 구 밑면까지 3.8m. 재질은 고풍스러운 금속이며 어두운 청동(#7A6230)에 녹청(#4A7A6A)이 군데군데 얹혔다.

속이 비어 있어야 한다. 통기둥이 아니라 가느다란 금속 덩굴 일곱 가닥이 나선으로 꼬여 올라가는 새장 같은 구조이며, 가닥 사이 빈틈으로 반대편 배경이 훤히 보인다. 각 가닥은 지름 6에서 9cm의 둥근 금속 줄기이고 바닥에서 꼭대기까지 올라가는 동안 한 바퀴 반쯤 감긴다.

위로 갈수록 좁아진다. 바닥 부근 반지름 0.75m에서 꼭대기 0.35m까지 부드럽게 줄어들어, 옆에서 보면 아래가 벌어지고 위가 오므라든 나팔을 뒤집은 실루엣이다.

꼭대기에서 가닥들은 구 밑면에 닿아도 멈추지 않고 구 표면을 따라 위로 더 뻗어 요람을 살짝 감싼다. 구 아래 3분의 1 지점까지만 올라가며, 끝은 잎사귀 모양으로 벌어져 구에서 살짝 떨어진 채 끝난다. 붙들어 죄었다기보다 두 손으로 조심스럽게 받쳐 든 인상이어야 한다. 가닥 하나만 더 길게 뻗어 구 적도의 자물통까지 올라간다.

기단은 바닥에 놓인 지름 2.4m, 높이 0.35m의 낮은 원형 상아색 석재 단이다. 가장자리에 황동 상감 띠가 둘러져 있고, 덩굴 가닥들이 이 단의 가장자리에서 솟아오른다.

표면은 무광이고 오래된 먼지가 앉았다. 낮은 채도, 낮은 조도.
```

```plain text
Match the style, materials, and lighting of the attached images. Hand-painted stylized game concept art. A single object study on a neutral grey background at a three-quarter angle, filling a tall vertical frame.

This is the only structure holding up the cradle. It stands 3.8m from the floor to the underside of the sphere. The material is antique metal: dark bronze (#7A6230) with verdigris (#4A7A6A) settled here and there.

It must read as hollow. Not a solid column but a birdcage-like structure of seven slender metal vines twisting upward in a helix, with the background clearly visible through the gaps between strands. Each strand is a round metal stem 6 to 9cm thick, wrapping roughly one and a half turns over its full height.

It narrows as it rises, tapering smoothly from a 0.75m radius near the floor to 0.35m at the top, so in profile it reads as an inverted trumpet: flared at the bottom, gathered at the top.

At the top the strands do not stop where they meet the underside of the sphere; they continue up along its surface and lightly cradle it. They reach only a third of the way up the sphere, and their tips open into leaf shapes that stop just shy of touching it. The impression must be of two hands carefully supporting rather than clamping. Only one strand extends further, climbing to the lock at the sphere's equator.

The base is a low circular ivory stone plinth on the floor, 2.4m across and 0.35m high, edged with a brass inlay band. The vine strands rise from the rim of that plinth.

Surfaces are matte with settled old dust. Low saturation, low light.
```

## A-8. 덩굴 기둥 디테일

종횡비 4:3 · 참조 A-7

```plain text
첨부한 이미지와 같은 줄기, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 덩굴 가닥 한 구간을 바싹 당겨 본 클로즈업이며 회색 배경에 놓는다.

지름 6에서 9cm의 둥근 청동 줄기(#7A6230). 표면에 얕은 세로 결과 주물 자국이 남아 있고, 오래된 녹청(#4A7A6A)이 오목한 곳마다 앉았다.

줄기를 따라 20에서 30cm 간격으로 작은 금속 잎이 달린다. 잎은 얇은 판금이며 가장자리가 살짝 말려 있고 잎맥이 얕게 눌려 있다. 잎 사이사이에 짧은 덩굴손이 나선으로 말려 줄기에 붙는다.

잎과 덩굴손은 실제 식물처럼 자연스럽게 자란 배치이되, 명백히 사람이 벼려 만든 금속 세공으로 읽혀야 한다. 판금의 두께와 망치 자국이 보이고, 좌우 대칭이 아니며 크기가 제각각이다.

표면은 무광이고 먼지가 앉았다. 조도는 낮으며 금속의 형태와 질감이 또렷하게 읽힌다. 낮은 채도.
```

```plain text
Match the stems and style of the attached image. Hand-painted stylized game concept art. A tight close-up of one section of a vine strand, on a grey background.

A round bronze stem 6 to 9cm thick (#7A6230). Its surface carries shallow vertical grain and casting marks, with old verdigris (#4A7A6A) settled into every recess.

Small metal leaves grow along the stem every 20 to 30cm. Each leaf is thin sheet metal with edges curling slightly and veins pressed shallowly into it. Between the leaves, short tendrils coil in spirals and cling to the stem.

The leaves and tendrils are arranged as naturally as real growth, yet must clearly read as hand-forged metalwork: the thickness of the sheet and hammer marks are visible, nothing is bilaterally symmetrical, and sizes vary.

Surfaces are matte and dusty. Light is low while the metal's form and texture still read clearly. Low saturation.
```

## A-9. 축광석 봉헌 정원 — 배치 (위에서 본 뷰)

종횡비 1:1 · 참조 A-3 + A-7

```plain text
첨부한 이미지들과 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 요람 기단을 둘러싼 봉헌 제단을 거의 수직으로 내려다본 부감 구도.

가운데 반지름 1.2m 기단 바깥으로 낮은 원형 3단이 퍼진다. 반지름 1.8m, 2.6m, 3.4m이고 각 단의 높이는 0.18m다. 상아색 석재(#EDE6D6)이며 각 단 가장자리에 황동 띠(#B08D4A)가 둘러져 있다.

세 단 위에 빛나는 광석들이 방사형으로 놓여, 위에서 보면 꽃잎이 벌어진 형태로 읽힌다. 안쪽 단은 촘촘하고 작게, 바깥 단은 성글고 크게 배치한다. 첫째 단은 12에서 18cm 크기의 작은 광석이 촘촘히, 둘째 단은 20에서 28cm가 조금 성글게, 셋째 단은 30에서 40cm의 큰 광석이 가장 성글게 놓인다. 이 구성이 시선을 자연히 안쪽 요람으로 끌어올린다.

색은 청록(#5FD98A)이 주조이고 사이사이 서리빛 푸른색(#6AB8FF)이 드문드문, 호박빛(#FFC46A)이 아주 드물게 섞여 단조로움을 깬다. 밝기는 낱개마다 다르다. 대부분은 아주 희미하고 서너 개만 또렷하게 빛난다. 오래 방치돼 대부분 식었다는 사실이 밝기 편차로 읽혀야 한다.

각 광석 아래 석재 바닥에 자기 색 빛 웅덩이가 반경 30에서 60cm로 번지고, 웅덩이끼리 겹치는 자리에서 색이 섞인다.

빈 받침도 몇 개 섞여 있다. 황동 발톱만 남고 광석이 없으며 받침 안쪽이 검게 그을렸다. 전체에 먼지가 얇게 앉았다. 발광은 은은하고 물리적이며 낮은 채도다.
```

```plain text
Match the style, materials, and lighting of the attached images. Hand-painted stylized game concept art. A near-vertical overhead view of the votive altar surrounding the cradle's plinth.

Outside a central plinth of 1.2m radius, a low circular three-tier altar spreads outward at radii of 1.8m, 2.6m, and 3.4m, each tier 0.18m high. It is ivory stone (#EDE6D6) with a brass band (#B08D4A) around the edge of each tier.

Glowing stones are arranged radially across the three tiers so that from above the whole thing reads as an opening flower. The inner tier is dense with small stones, the outer tiers sparser with larger ones: the first tier holds small stones 12 to 18cm packed closely, the second 20 to 28cm spaced a little wider, the third 30 to 40cm spaced widest. This arrangement pulls the eye inward and up toward the cradle.

Teal (#5FD98A) dominates, with occasional frost-blue (#6AB8FF) and rare amber (#FFC46A) breaking the monotony. Brightness varies stone by stone: most are very faint and only three or four glow clearly. The fact that most have gone cold after long neglect must read through that spread of brightness.

Under each stone a pool of its own color spreads across the stone floor at a radius of 30 to 60cm, and where pools overlap the colors mix.

A few empty cradles are mixed in: brass claws with no stone, their inner surfaces scorched black. A thin layer of dust lies over everything. The glow is soft and physical, at low saturation.
```

## A-10. 축광석 낱개와 황동 받침

종횡비 3:2 · 참조 A-9 · 크기 변주 3종과 빈 받침을 한 장에

```plain text
첨부한 이미지와 같은 광석, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 네 점을 왼쪽에서 오른쪽으로 나란히 놓고 3/4 각도로 본다. 왼쪽부터 작은 것 15cm, 중간 24cm, 큰 것 36cm, 그리고 맨 오른쪽에 광석이 없는 빈 받침이다.

광석은 원석 그대로가 아니라 깎아 다듬은 보석이다. 세로로 길쭉한 육각 기둥에 끝이 뾰족하게 마감된 형태가 기본이며, 면이 또렷하고 모서리가 살아 있다. 반투명하고 안쪽에서 청록빛(#5FD98A)이 은은하게 배어 나온다. 표면에 미세한 흠집과 먼지가 앉았다.

받침은 황동 세 갈래 발톱이 광석 밑동을 잡는 형태다. 굽에 얕은 추상 각인이 둘러져 있고 오래돼 전체가 어둡다. 발톱이 광석에 닿는 자리만 닳아 밝게 빛난다.

광석은 수직이 아니라 한쪽으로 8도에서 12도 기울어 꽂혀 있다. 봉헌하는 자세이며 세 점의 기울기 방향이 조금씩 다르다.

맨 오른쪽 빈 받침은 같은 형태이나 발톱만 벌어져 있고 안쪽 바닥이 검게 그을려 있다. 한때 여기 광석이 있었다는 것이 그을음과 닳은 자리로 읽혀야 한다.

황동은 낡은 #B08D4A이고 오목한 곳에 녹청 #4A7A6A. 표면은 무광이며 발광은 은은하고 물리적이다. 낮은 채도.
```

```plain text
Match the stones and style of the attached image. Hand-painted stylized game concept art. Four pieces arranged left to right on a grey background, seen at a three-quarter angle. From the left: a small one 15cm, a medium 24cm, a large 36cm, and at the far right an empty cradle with no stone.

The stones are cut and polished gems, not raw ore. The base form is an elongated hexagonal prism finished in a sharp point, with crisp facets and defined edges. They are translucent, with teal light (#5FD98A) seeping softly from within. Fine scratches and dust sit on the surfaces.

Each cradle is three brass claws gripping the foot of the stone. The base carries shallow abstract engraving and is darkened overall with age. Only where the claws meet the stone is the metal worn bright.

The stones are not vertical: each is set leaning 8 to 12 degrees to one side, a posture of offering, with the three leaning in slightly different directions.

The empty cradle at the far right is the same form but with its claws spread and nothing held, its inner floor scorched black. The soot and the worn contact points must say a stone once sat there.

Brass is aged #B08D4A with verdigris #4A7A6A in the recesses. Surfaces are matte and the glow is soft and physical. Low saturation.
```

## A-11. 거울 받침대

종횡비 3:2 · 참조 A-3 · 좌우 2분할 컷

```plain text
첨부한 이미지와 같은 황동 톤과 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 받침대 두 개를 왼쪽과 오른쪽에 나란히 세워 3/4 각도로 본다.

높이 1.05m, 최대 반지름 0.28m의 황동 받침대다. 형태는 아래에서 위로 읽힌다. 넓게 벌어진 굽에서 시작해 가는 몸통으로 좁아지고, 다시 위로 벌어지는 접시로 끝난다. 몸통 둘레에 세로 홈이 촘촘히 파여 원기둥이 아니라 각진 다각형으로 읽힌다. 굽과 접시 사이에 얕은 돌림띠가 두 줄 둘러져 있다.

접시 윗면은 지름 0.24m 평면이며 얕은 원형 홈이 파여 있다. 홈 둘레에 짧은 눈금 각인이 10도 간격으로 촘촘히 새겨져 있어 회전 단위를 눈으로 알 수 있다.

재질은 고풍스러운 황동(#B08D4A)이다. 오래돼 표면이 고르게 어둡고 오목한 곳에 녹청(#4A7A6A)이 얕게 앉았다. 손이 닿는 접시 가장자리만 닳아 밝게 반들거린다.

왼쪽 받침대는 홈에 은빛 거울판이 얹혀 똑바로 세워진 상태다. 오른쪽 받침대는 홈이 비어 있고 그 안에 먼지가 고여 있으며, 홈 둘레만 닳아 밝아 한때 거울이 있었음을 보여 준다.

표면은 무광이고 조도는 낮다. 낮은 채도.
```

```plain text
Match the brass tone and style of the attached image. Hand-painted stylized game concept art. Two pedestals standing side by side, left and right, on a grey background at a three-quarter angle.

A brass pedestal 1.05m tall with a maximum radius of 0.28m. The form reads bottom to top: a widely flared foot narrowing into a slim shaft, then opening again into a dish at the top. Vertical flutes are cut densely around the shaft so it reads as an angular polygon rather than a cylinder. Two shallow molding rings run between the foot and the dish.

The top of the dish is a 0.24m flat face with a shallow circular groove cut into it. Short tick marks are engraved densely around that groove at 10-degree intervals, making the rotation increment legible at a glance.

The material is antique brass (#B08D4A), evenly darkened with age, with shallow verdigris (#4A7A6A) in the recesses. Only the rim of the dish, where hands touch it, is worn bright and glossy.

The left pedestal carries a silver mirror plate seated upright in its groove. The right pedestal's groove is empty with dust pooled in it, and only the ring around the groove is worn bright, showing that a mirror once stood there.

Surfaces are matte, light is low. Low saturation.
```

## A-12. 거울

종횡비 3:2 · 참조 A-11 · 3분할 컷 (앞면 · 뒷면 · 넘어진 상태)

```plain text
첨부한 이미지의 황동 톤과 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 한 화면을 세 칸으로 나눠 왼쪽에서 오른쪽으로 배치한다. 왼쪽은 거울 앞면, 가운데는 같은 거울의 뒷면, 오른쪽은 바닥에 넘어져 있는 거울이다. 배경은 회색이다.

거울은 반사판 가로 0.8m, 세로 0.95m, 두께 0.05m의 직사각형이다.

반사면은 은빛 금속(#E4E8EC)이며 매끈하고 실제로 주변이 비친다. 다만 아주 미세한 얼룩과 오래된 흐림이 얹혀 있어 새것처럼 맑지는 않다.

테두리는 폭 5cm 황동 프레임이다. 받침대와 같은 낡은 황동(#B08D4A)이며 네 모서리에 금속 잎사귀 장식이 붙는다. 프레임 안쪽에 가로대 네 개가 반사판을 눌러 고정한다.

뒷면은 반사면 반대쪽이며 전체가 무광 청동(#7A6230)이다. 여기에 높이 8cm의 짙은 청동 띠가 가로로 둘러져 있다. 어느 쪽이 비추는 면인지 멀리서도 구분되게 하는 표식이므로 또렷하게 보여야 한다.

오른쪽 칸의 넘어진 거울은 반사면이 위를 보도록 석재 바닥에 누워 있다. 표면에 먼지가 얇게 앉아 반사가 흐리고, 프레임 한쪽 모서리가 부딪혀 눌렸다.

표면은 전부 무광이며 조도는 낮다. 낮은 채도.
```

```plain text
Match the brass tone and style of the attached image. Hand-painted stylized game concept art. Divide the frame into three panels arranged left to right: the mirror's front face, the same mirror's back, and the mirror toppled on the floor. Background is grey.

The mirror's reflective plate is a rectangle 0.8m wide, 0.95m tall, and 0.05m thick.

The reflective face is silver metal (#E4E8EC), smooth and genuinely reflecting its surroundings, but overlaid with very fine staining and an old haze so it is not showroom-clear.

The frame is a 5cm-wide brass border in the same aged brass as the pedestal (#B08D4A), with a metal leaf ornament at each of the four corners. Inside the frame, four crossbars press the plate into place.

The back is entirely matte bronze (#7A6230), with a dark bronze band 8cm tall running horizontally across it. This band is the marker that tells which side reflects even from a distance, so it must read clearly.

In the right panel the toppled mirror lies on the stone floor with its reflective face up. A thin layer of dust dulls the reflection, and one corner of the frame is dented from impact.

All surfaces are matte, light is low. Low saturation.
```

## A-13. 정령의 일기

종횡비 4:3 · 참조 A-3

```plain text
첨부한 이미지의 석재 톤과 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 요람 발치의 상아색 석재 기단 위에 펼쳐진 채 놓인 수첩을 위에서 비스듬히 내려다본 구도.

손바닥만 한 얇은 수첩이며 펼친 크기는 가로 20cm, 세로 14cm다. 표지는 바랜 상아색(#E6DCC8)이고 가장자리가 닳고 모서리가 뜯겨 나갔다.

심하게 훼손된 상태다. 종이가 삭아 군데군데 구멍이 나 있고, 물에 번진 자국으로 글자 대부분이 뭉개졌다. 남은 몇 줄만 겨우 읽히는 정도다.

읽히는 글자는 잉크가 아니라 옅은 금빛 빛(#D4B26A)으로 적혀 있고 아주 느리게 맥동한다. 뭉개진 부분은 빛이 죽어 흐릿한 얼룩만 남는다. 글씨는 어린아이의 삐뚤빼뚤한 필체이며 줄이 고르지 않고 글자 크기가 제각각이다. 읽을 수 있는 실제 단어가 아니라 필체의 인상만 남기는 추상적인 획으로 그린다.

주변 축광석의 청록빛(#5FD98A)이 종이에 옅게 얹혀 금빛과 섞인다. 종이 아래 석재에 수첩의 얇은 그림자가 진다.

표면은 무광이고 조도는 낮다. 발광은 은은하고 물리적이다. 낮은 채도.
```

```plain text
Match the stone tone and style of the attached image. Hand-painted stylized game concept art. A notebook lying open on the ivory stone plinth at the foot of the cradle, seen from above at an angle.

A thin palm-sized notebook, 20cm wide by 14cm tall when open. The cover is faded ivory (#E6DCC8), its edges worn and its corners torn away.

It is badly damaged. The paper has rotted through in places leaving holes, and water bleeding has smeared most of the writing. Only a few lines remain barely legible.

The legible characters are written not in ink but in pale golden light (#D4B26A), pulsing very slowly. Where the writing smeared, the light has died and only a faint stain remains. The handwriting is a child's, uneven and wobbly, with lines that wander and letters of inconsistent size. Draw it as abstract strokes that convey that handwriting, not as readable words in any language.

Teal light from the nearby glowstones (#5FD98A) lies faintly across the paper and mixes with the gold. The notebook casts a thin shadow onto the stone beneath it.

Surfaces are matte, light is low, and the glow is soft and physical. Low saturation.
```

## A-14. 봉인문과 자물통

종횡비 3:2 · 참조 A-3 + A-6 · 좌우 2분할 컷 (닫힘 · 열림)

```plain text
첨부한 이미지들의 석재·황동 톤과 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 한 화면을 좌우로 반씩 나눠 같은 문의 두 상태를 나란히 놓는다. 왼쪽이 닫힌 상태, 오른쪽이 열린 상태다.

문은 원통형 신전 홀의 벽면에 있다. 벽 두께 안에 들어앉은 대리석 판이며 벽과 같은 무광 상아색(#EDE6D6)이다. 표면에 황동 상감 각인(#B08D4A)이 둘러져 있어 닫혀 있을 때도 문임을 알 수 있다. 이음매는 머리카락처럼 가늘다.

문 오른쪽 벽에 황동 자물통이 박혀 있다. 지름 22cm 원형 판에 열쇠 구멍이 뚫려 있고 둘레에 추상 각인이 둘러져 있다. 요람에 달린 자물통과 같은 형태, 같은 문양이어야 하며, 열쇠를 얻기 전에도 둘이 한 쌍임을 눈으로 알 수 있어야 한다.

왼쪽 패널의 닫힌 상태에서는 상감 각인이 어둡게 죽어 있고 자물통 열쇠 구멍이 비어 있다. 문짝은 벽면과 거의 같은 평면이라 그림자로만 윤곽이 잡힌다.

오른쪽 패널의 열린 상태에서는 각인이 호박색(#FFC46A)으로 은은하게 켜져 있고, 문짝이 위로 올라가 그 자리에 어두운 통로가 드러난다. 통로 안은 깊고 빛이 닿지 않는다. 자물통에는 넝쿨 손잡이 황동 열쇠가 꽂혀 있다.

표면은 무광이고 벽에는 세월의 먼지와 물 얼룩이 얹혀 있다. 조도는 낮고 낮은 채도다.
```

```plain text
Match the stone and brass tones and the style of the attached images. Hand-painted stylized game concept art. Split the frame into left and right halves showing the same door in two states: closed on the left, open on the right.

The door sits in the wall of the cylindrical temple hall, a marble slab recessed into the wall's thickness, in the same matte ivory as the wall (#EDE6D6). Brass inlay engraving (#B08D4A) runs around its surface so it reads as a door even when shut. The seam is as fine as a hair.

A brass lock is set into the wall to the right of the door: a circular plate 22cm across with a keyhole and abstract engraving around its rim. It must be the same form and the same motif as the lock on the cradle, so a viewer can tell the two are a matched pair before ever finding the key.

In the closed state on the left, the inlay engraving is dark and dead and the keyhole is empty. The slab sits almost flush with the wall, its outline caught only by shadow.

In the open state on the right, the engraving is lit softly amber (#FFC46A) and the slab has risen upward, revealing a dark passage in its place. The passage is deep and unlit. A brass key with a vine-twisted bow sits in the lock.

Surfaces are matte and the wall carries age: dust and water stains. Light is low, saturation low.
```

## A-15. 키아트 — 빛무리가 터지는 순간

종횡비 16:9 · 참조 A-1 + A-12 · 평소와 정반대인 유일한 순간이다

```plain text
첨부한 이미지들과 같은 방, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 원통형 신전 홀 전체를 담는 와이드 구도이며 1단계 완료의 결정적 순간이다.

바닥 고리에 둘러선 거울들에서 요람으로 빛줄기가 일제히 뻗어 있다. 고리를 이룬 거울 전부가 하나도 빠짐없이 빛을 쏘고 있으며, 줄기는 굵기가 일정하고 가장자리가 날카롭게 떨어진다.

요람에서 흰빛 구체가 부풀어 올라 사방으로 퍼진다. 지름 9m까지 퍼졌고 가장자리가 부드럽게 흐려진다. 방 전체가 순간 환해져 평소 어둠에 잠겨 있던 벽의 석재 결과 색유리 안쪽 면이 드러난다. 바닥의 거울들이 그 빛을 되받아 일제히 번쩍인다.

요람 적도의 자물통을 감고 있던 청동 덩굴이 풀리며 황동 열쇠가 빠져 아래로 떨어지는 찰나를 함께 담는다. 열쇠는 덩굴 기둥의 나선 사이 빈틈을 지나 낙하하는 중이며, 낙하 방향으로 아주 짧은 흐림이 붙는다.

위에서는 지름 16m 개구부를 통과한 흰 빛기둥이 여전히 내려오고 있어 위아래 두 광원이 요람에서 만난다. 공기 중의 먼지가 빛을 받아 낱낱이 보인다.

평소의 어둑함과 정반대인 유일한 순간이므로 명암 대비를 최대로 살린다. 밝아진 상태에서도 재질은 무광 상아색 석재, 낡은 황동, 어두운 청동으로 읽히고 색은 낮은 채도를 유지한다. 빛은 은은하지 않고 강하되 물리적이며, 네온이나 마법 이펙트가 아니다.
```

```plain text
Match the room and the style of the attached images. Hand-painted stylized game concept art. A wide shot holding the entire cylindrical temple hall, at the decisive moment the first stage completes.

Beams shoot from the ring of mirrors on the floor toward the cradle all at once. Every mirror in the ring is firing without exception, and each beam holds a constant thickness with edges that fall off sharply.

From the cradle a sphere of white light swells outward in all directions, reaching 9m across with softly blurred edges. The whole hall is momentarily bright, revealing the veining of the wall stone and the inner faces of the stained glass that normally sit in darkness. The mirrors on the floor catch that light and flash back in unison.

Also captured is the instant the bronze tendril gripping the lock at the sphere's equator unwinds and the brass key slips free and falls. The key is mid-fall, passing through a gap in the pillar's helix, with a very short blur trailing its direction of travel.

From above, the white light column through the 16m ceiling opening is still pouring down, so the two light sources meet at the cradle. Dust in the air is individually visible where the light catches it.

This is the only moment that is the opposite of the room's usual dimness, so push the contrast to its maximum. Even lit up, the materials still read as matte ivory stone, aged brass, and dark bronze, and colors stay at low saturation. The light is strong rather than soft, but still physical, never neon or a magic effect.
```

---

# B. 공방

빛의 방과 짧은 통로로 이어진 별채다. 신전이 높고 밝고 성스럽다면 공방은 낮고 어둡고 실용적이다. 석재 대신 나무와 무쇠가 주재료이며 어질러진 작업장의 인상이다. 참조 이미지로 A-1을 넣되 화풍과 마모 표현만 가져오고 공간 인상은 정반대로 간다는 지시를 프롬프트에 넣어 두었다.

## B-1. 공방 전경

종횡비 16:9 · 참조 A-1 (화풍 앵커로만) · 이 한 장이 B 전체의 기준이다

```plain text
첨부한 이미지의 화풍과 마모 표현만 가져온다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트이며 사진 렌더가 아니다. 다만 공간의 인상은 정반대여야 한다. 첨부한 신전은 높고 밝고 성스럽지만, 이 공방은 낮고 어둡고 실용적이며 어질러진 작업장이다. 석재 대신 짙은 목재와 무쇠가 주재료다.

돔형 단칸 작업장을 눈높이에서 담는 와이드 전경. 안지름 10m, 벽 높이 4m로 낮고 아늑하다. 천장은 막혀 있고 창이 없다.

전체 조도가 매우 낮다. 곡면 벽을 따라 호박색 벽등 네 개가 약하게 타고, 그 외에는 물건이 스스로 내는 빛뿐이다.

정면에서 살짝 오른쪽에 묵직한 목재 연금술 실험대가 홀로 놓여 있다. 그 너머 벽에 사람 키 두 배만 한 유리 게시판이 걸려 있는데 꺼져 있어 짙은 남색 판으로만 보인다.

좌우 벽에 긴 목재 선반이 하나씩 마주 본다. 한쪽에는 결정 막대들이 눕혀져 있고, 다른 쪽에는 유리창 달린 황동 실린더들이 세워져 있다. 실린더 안에서 각기 다른 색 빛이 새어 나와 이 방에서 가장 밝은 광원이 된다.

왼쪽 벽을 따라 키 큰 목재 장이 셋, 오른쪽에 하나 서 있다. 먼지가 두껍고 유리문이 벽등을 희미하게 반사한다.

입구 가까운 구석 바닥에 무너진 목재 가대와 황동 부품 더미가 회색 먼지를 뒤집어쓴 채 쌓여 있고, 그 속에서 원판 몇 개가 주변 빛을 되쏘아 반짝인다.

재질은 짙은 참나무(#4A3826), 무쇠(#2A2A2C), 황동(#A8823C)이다. 상판은 더 어두운 흑갈색(#3B2A1E)이다. 표면은 전부 무광이고 먼지와 그을음과 오래된 화상 흔적이 얹혀 있다. 어둡지만 검지 않다. 조도가 낮아도 목재는 갈색으로, 황동은 황동으로 읽혀야 하며 그림자는 색이 있는 어둠이다. 낮은 채도.
```

```plain text
Take only the painterly style and the treatment of wear from the attached image. Hand-painted stylized game concept art, not a photographic render. The impression of the space, however, must be the opposite: the attached temple is tall, bright, and sacred, while this workshop is low, dark, practical, and cluttered. Dark timber and cast iron replace stone as the primary materials.

A wide establishing shot at eye level of a single-room domed workshop, 10m in inner diameter with 4m walls, low and snug. The ceiling is closed and there are no windows.

Overall light is very low. Four amber wall lamps burn faintly along the curved wall, and beyond those the only light comes from objects glowing on their own.

Slightly right of center stands a heavy timber alchemy bench, alone. On the wall beyond it hangs a glass notice board twice a person's height, currently dark and reading only as a deep navy slab.

A long timber shelf runs along each side wall, facing one another. One holds crystal rods laid on their sides; the other holds brass cylinders with glass windows, standing upright. Different colored light leaks from inside those cylinders, making them the brightest source in the room.

Three tall timber cabinets stand along the left wall and one on the right. Dust lies thick on them and their glass doors reflect the wall lamps faintly.

In the corner near the entrance, a collapsed timber trestle and a heap of brass parts lie under thick grey dust, and within the heap a few discs catch the ambient light and glint.

Materials are dark oak (#4A3826), cast iron (#2A2A2C), and brass (#A8823C), with the bench top a darker blackish brown (#3B2A1E). All surfaces are matte, carrying dust, soot, and old burn marks. Dark but not black: even at low light the timber reads as brown and the brass as brass, and shadows are colored darkness. Low saturation.
```

## B-2. 제작대 (전체)

종횡비 3:2 · 참조 B-1

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 오브젝트 단독으로 놓고 3/4 각도에서 위에서 살짝 내려다본다. 상판 배치가 다 보이는 각도여야 한다.

폭 2.4m, 깊이 1.8m, 높이 1.0m의 낡은 연금술 실험대다. 목공 벤치가 아니라 실험용 작업대의 인상이다.

재질은 흑갈색 참나무 상판(#3B2A1E, 두께 8cm), 무쇠 다리(#2A2A2C), 황동 부속(#A8823C)이다. 상판에 그을음 자국, 오래된 화상 흔적, 칼자국이 어지럽게 남았다.

상판 위 배치를 왼쪽에서 오른쪽으로 읽는다. 왼쪽 끝에 축광석 재료 함을 꽂는 원형 소켓 하나가 있고 그 바로 오른쪽에 세로로 선 장전 레버가 있다. 한가운데에 결정을 눕히는 황동 V자 받침이 있고 그 좌우에 거울 집게 둘이 마주 서 있다. 오른쪽 구석에 가죽 장정 노트가 펼쳐져 놓여 있다.

상판 앞면에는 지름 6cm 무쇠 테 누름 버튼 셋이 일렬로 박혀 있다.

상판 뒤쪽은 아무것도 놓이지 않은 빈 목재 면으로 남는다. 그을음과 칼자국만 있는 맨 상판이다.

표면은 전부 무광이고 먼지가 앉았다. 조도는 낮으나 부품의 형태가 또렷하게 읽힌다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. A single object study on a grey background, seen at a three-quarter angle from slightly above so the whole top surface layout is visible.

A worn alchemy bench 2.4m wide, 1.8m deep, and 1.0m high. It should read as a laboratory workbench, not a carpenter's bench.

Materials are a blackish-brown oak top (#3B2A1E, 8cm thick), cast iron legs (#2A2A2C), and brass fittings (#A8823C). The top is marked all over with soot, old burns, and knife cuts.

Read the layout of the top from left to right. At the far left is a single circular socket that accepts a glowstone material canister, and immediately to its right stands a vertical loading lever. At the center is a brass V-shaped rest for laying a crystal rod, flanked left and right by two mirror clamps facing each other. In the right corner a leather-bound notebook lies open.

Along the front edge of the top, three circular press buttons with cast iron rims, 6cm across, are set in a row.

The back of the top stays bare timber with nothing standing on it, just soot and knife cuts on the open surface.

All surfaces are matte and dusty. Light is low but component shapes read clearly. Low saturation.
```

## B-3. 제작대 조작부 디테일

종횡비 3:2 · 참조 B-2

```plain text
첨부한 이미지와 같은 제작대, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 상판을 위에서 비스듬히 내려다본 클로즈업이며 다섯 부품이 한 화면에 다 들어온다. 각 부품은 전부 비어 있는 대기 상태다.

가운데에 결정 받침이 있다. 가로 30cm 황동 V자 홈이며 양쪽에 안으로 조여지는 발톱이 붙는다. 비어 있어 홈 안쪽이 검게 그늘져 있다.

받침 좌우 끝에 거울 집게 둘이 30cm 간격으로 서로 마주 본다. 받침 홈 길이와 같은 간격이다. 경첩식 황동 집게이며 비어 있어 45도로 벌어져 있다.

왼쪽에 재료 함 소켓이 있다. 지름 12cm 원형 홈이고 둘레에 짧은 눈금 각인이 둘러져 있으며 바닥에 황동 접점 셋이 박혀 있다.

소켓 오른쪽에 장전 레버가 세로로 서 있다. 길이 30cm 황동 레버이며 옆에 세 칸 눈금이 새겨져 있고 각 칸 위에 서로 다른 도형 표시가 하나씩 있다. 레버 손잡이는 손을 타 닳아 반들거린다.

앞쪽에 누름 버튼 셋이 일렬로 있다. 지름 6cm 무쇠 테 원형이며 비활성 상태라 가운데가 무광 검정이다. 각 버튼 위에 서로 다른 추상 각인이 하나씩 새겨져 있다.

상판은 흑갈색 참나무(#3B2A1E)이고 그을음과 화상 흔적, 칼자국이 남았다. 황동은 #A8823C, 무쇠는 #2A2A2C다. 표면은 전부 무광이며 조도는 낮다. 문자는 쓰지 않고 도형과 각인만 쓴다. 낮은 채도.
```

```plain text
Match the bench and style of the attached image. Hand-painted stylized game concept art. A close-up looking down at the bench top at an angle, with all five components in one frame. Every component is empty and idle.

At the center is the crystal rest: a brass V-shaped channel 30cm across with claws on either side that close inward. It is empty, so the inside of the channel is shadowed dark.

At each end of the rest, two mirror clamps face each other 30cm apart, the same span as the length of the rest's channel. They are hinged brass clamps, empty and therefore spread open at 45 degrees.

To the left is the canister socket: a circular recess 12cm across with short tick marks engraved around its rim and three brass contacts set into its floor.

To the right of the socket a loading lever stands vertically: a 30cm brass lever with a three-notch scale engraved beside it and a different geometric mark above each notch. The lever's handle is worn glossy from use.

Toward the front, three press buttons sit in a row: circular, 6cm across, with cast iron rims, inactive so their centers are matte black. Each button carries a different abstract engraved mark.

The top is blackish-brown oak (#3B2A1E) marked with soot, burns, and knife cuts. Brass is #A8823C, cast iron #2A2A2C. All surfaces are matte and light is low. Use geometric marks and engraving only, no lettering. Low saturation.
```

## B-4. 시험 게시판

종횡비 3:2 · 참조 B-1 · 상하 2분할 컷 (꺼짐 · 켜짐)

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 한 화면을 위아래로 나눠 같은 게시판의 두 상태를 담는다. 위 칸이 꺼진 상태, 아래 칸이 켜진 상태다.

게시판은 공방 정면 벽에 걸린 폭 3.8m, 높이 2.3m 유리판이며 폭 8cm 황동 테(#A8823C)를 둘렀다. 테는 낡아 어둡고 오목한 곳에 먼지가 앉았다.

위 칸의 꺼진 상태는 짙은 남색(#141C2E) 무광 유리다. 뒷면에 새겨진 각인이 어렴풋이 비칠 뿐이고 발광은 전혀 없다.

아래 칸의 켜진 상태는 유리 뒷면 각인을 따라 흰빛(#E8F0FF) 선으로 도해가 그려진 모습이다. 종이 도면이 빛으로 살아 움직이는 느낌이어야 한다. 선에 두께 변화가 있고 손으로 그은 흔들림이 남아 있으며, 홀로그램이나 디지털 화면처럼 균일하고 매끈한 인상이 아니다. 유리 두께 안쪽에서 빛나므로 표면에 은은한 번짐이 생긴다.

켜진 상태의 도해 구성은 이렇다. 왼쪽 3분의 2에 장치 단면도가 있다. 가로로 누운 결정 막대, 그 양 끝에 마주 선 거울 두 장, 결정 위에 뜬 조약돌 몇 개, 그 사이를 오가는 빛줄기가 선으로 그려져 있다. 오른쪽 3분의 1에는 높이 1.4m의 세로 원통 눈금이 있다. 위에서 3분의 1 지점에 붉은 가로선과 각인이 있고, 눈금 안에서 작은 흰 점들이 아래에서 하나씩 떠올라 쌓여 있다. 액체가 차오르는 표현이 아니라 낱개의 점이 모인 표현이다. 하단에는 높이 30cm 가로 띠가 있고 결과를 알리는 짧은 표시가 들어간다.

표면은 무광이고 주변 조도는 낮다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. Split the frame top and bottom to show the same notice board in two states: dark in the upper panel, lit in the lower.

The board is a glass panel 3.8m wide and 2.3m tall hung on the workshop's front wall, framed by an 8cm brass border (#A8823C). The frame is dark with age and dust has settled into its recesses.

In the upper panel the dark state is matte deep-navy glass (#141C2E). The engraving on its back face shows only dimly, with no glow at all.

In the lower panel the lit state shows a diagram drawn in white light (#E8F0FF) following the engraving on the glass's back face. It should feel like a paper drawing brought to life by light: line weight varies and a hand-drawn wobble remains, nothing like the uniform smoothness of a hologram or a digital screen. Because the light sits inside the thickness of the glass, a soft bloom spreads across the surface.

The lit diagram is composed as follows. The left two-thirds holds a cutaway of the device: a crystal rod lying horizontally, two mirrors facing each other at its ends, a few pebbles floating above the rod, and beams of light travelling between them, all rendered as lines. The right third holds a vertical cylindrical gauge 1.4m tall. A red horizontal line and an engraved mark sit one-third down from its top, and inside the gauge small white dots have risen one by one from the bottom and stacked up. This is discrete dots accumulating, not a liquid filling. Along the bottom runs a 30cm horizontal band carrying a short result indicator.

Surfaces are matte and the ambient light is low. Low saturation. Render any characters in the band as Latin letters and numerals only.
```

## B-5. 재료 선반

종횡비 4:3 · 참조 B-1 · 상하 2분할 컷 (결정 막대 선반 · 실린더 선반)

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 한 화면을 위아래로 나눠 같은 규격 선반의 두 버전을 담는다. 위 칸은 결정 막대가 눕혀진 선반, 아래 칸은 황동 실린더가 세워진 선반이다.

선반은 곡면 벽에 걸린 길이 3.8m, 깊이 0.45m 목재 선반이다. 짙은 참나무(#4A3826)이며 널판 두께 4cm, 밑을 삼각 브래킷 둘이 받친다. 널판 윗면 높이는 1.1m이고 뒤로 등판이 바닥에서 0.8m부터 2.0m까지 서 있다.

등판 가운데 위쪽에 가로 40cm, 세로 12cm 황동 명패(#A8823C)가 달려 있고 각인 글씨가 아주 옅게 빛난다.

널판 위에 물건 여섯이 0.63m 간격으로 일정하게 놓인다. 각 물건 아래 널판 앞면에 가로 22cm, 세로 8cm 양피지 라벨(#E8DCC0)이 붙는다. 라벨은 3단 구성이다. 윗줄에 굵은 이름, 아랫줄에 설명, 그 아래 회색 작은 글씨가 한 줄 더 있다.

위 칸 선반에는 길이 22cm 결정 막대 여섯이 각기 다른 색으로 눕혀져 있다. 아래 칸 선반에는 높이 24cm 황동 실린더 여섯이 세워져 있고 유리창 너머로 각기 다른 색 빛이 새어 나온다. 이 실린더들이 방에서 가장 밝은 광원이다.

목재에 먼지가 두껍게 앉았고 널판 앞면에 물때와 그을음이 있다. 표면은 전부 무광이며 조도는 낮다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. Split the frame top and bottom to show two versions of the same shelf unit: crystal rods laid on their sides in the upper panel, brass cylinders standing upright in the lower.

The shelf is a timber shelf 3.8m long and 0.45m deep mounted on the curved wall. It is dark oak (#4A3826) with a 4cm-thick board supported from beneath by two triangular brackets. The board's top surface sits at 1.1m, and a backboard stands behind it from 0.8m to 2.0m above the floor.

Centered on the upper part of the backboard hangs a brass nameplate (#A8823C) 40cm wide and 12cm tall, its engraved lettering glowing very faintly.

Six objects sit on the board at even 0.63m intervals. Beneath each object, a parchment label (#E8DCC0) 22cm wide and 8cm tall is fixed to the front face of the board. Each label has three tiers: a bold name on the top line, a description on the second, and one more line of small grey text below.

The upper shelf holds six crystal rods 22cm long, each a different color, lying on their sides. The lower shelf holds six brass cylinders 24cm tall standing upright, each leaking a different color of light through its glass window. These cylinders are the brightest source in the room.

Dust lies thick on the timber, and the front face of the board carries water marks and soot. All surfaces are matte and light is low. Low saturation. Render label text as Latin letters only.
```

## B-6. 증폭 결정 6종

종횡비 3:2 · 참조 B-1

```plain text
첨부한 이미지와 같은 화풍·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 막대형 결정 여섯을 왼쪽에서 오른쪽으로 일정 간격으로 눕혀 나란히 놓는다.

기본 규격은 길이 22cm, 지름 6cm의 막대형 원석이다. 양 끝은 평평하게 연마되어 유리처럼 매끄럽고 옆면은 자연 결정면 그대로라 거칠고 각지다. 여섯의 차이가 색과 내부 상태로만 구별되게 그린다.

왼쪽부터 순서대로 이렇다.

첫째, 짙은 붉은 육각 기둥(#8E2318). 반투명하며 안쪽에 더 진한 붉은 심이 세로로 흐른다.

둘째, 짙은 남청색 원기둥(#1B3A6B). 매우 맑아 뒤가 비치고 내부에 옅은 무지갯빛 결이 사선으로 지나간다.

셋째, 유백색 반투명 막대(#DCE4EC). 표면에 기름막 같은 무지개 광택이 얇게 흐르고 안쪽이 우유처럼 뿌옇다.

넷째, 회백색 불투명(#B8B4AC). 표면이 거칠고 미세한 구멍이 많다. 광택이 없어 여섯 중 한눈에 다르다.

다섯째, 황금빛 갈색 반투명(#B8791E). 안에 기포와 검은 이물질이 박혀 있고 표면은 매끄럽다.

여섯째, 가장 크고 화려한 것으로 길이 28cm, 지름 8cm다. 짙은 보라에서 청색으로 넘어가는 그러데이션(#5B2E8C에서 #1E4A8C)이며 내부에서 빛 소용돌이가 아주 느리게 돌고 표면에 옛 각인이 얕게 새겨져 있다.

표면은 전부 무광 계열이고 발광은 은은하고 물리적이다. 조도는 낮다. 낮은 채도.
```

```plain text
Match the style and lighting of the attached image. Hand-painted stylized game concept art. Six rod-shaped crystals laid on their sides on a grey background, arranged left to right at even intervals.

The standard spec is a rod 22cm long and 6cm in diameter. Both ends are polished flat and glassy smooth while the sides remain raw crystal faces, rough and angular. Draw the six so they differ only by color and internal state.

From the left, in order:

First, a deep red hexagonal prism (#8E2318). Translucent, with a darker red core running vertically inside.

Second, a deep navy-blue cylinder (#1B3A6B). Very clear so the background shows through, with faint iridescent striations running diagonally within.

Third, a milky translucent rod (#DCE4EC). A thin oil-slick iridescence runs across the surface and the interior is cloudy like milk.

Fourth, an opaque grey-white one (#B8B4AC). Rough-surfaced and pitted with fine holes. It has no sheen at all, making it obviously the odd one out.

Fifth, a golden-brown translucent one (#B8791E). Bubbles and dark inclusions are trapped inside and the surface is smooth.

Sixth, the largest and most ornate, 28cm long and 8cm in diameter. A gradient from deep purple to blue (#5B2E8C to #1E4A8C), with a vortex of light turning very slowly inside and old engraving cut shallowly into its surface.

Surfaces are matte overall and any glow is soft and physical. Light is low. Low saturation.
```

## B-7. 축광석 재료 함 6종

종횡비 3:2 · 참조 B-1

```plain text
첨부한 이미지와 같은 화풍·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 황동 실린더 여섯을 왼쪽에서 오른쪽으로 일정 간격으로 세워 나란히 놓고 3/4 각도로 본다.

여섯의 형태는 완전히 같고 유리창 너머 빛 색만 다르다. 규격은 높이 24cm, 지름 10cm의 황동 실린더(#A8823C)다. 몸통 정면에 세로로 긴 유리창이 나 있어 속이 보인다. 창은 높이 16cm, 폭 4cm다. 안에 지름 3cm 조약돌이 대여섯 개 들어 있고 바닥 쪽에 장전실이 따로 칸막이로 나뉘어 있다. 위쪽에 손잡이 고리가 달리고 아래쪽에 황동 접점 셋이 박힌다. 각 함 아래 굽에 작은 명판이 붙는다. 황동은 오래돼 어둡고 오목한 곳에 먼지가 앉았다.

왼쪽부터 순서대로 이렇다.

첫째, 선명한 청록(#5FD98A). 여섯 중 가장 밝다. 조약돌 표면이 고르게 빛나고 빛이 창 가장자리로 부드럽게 번진다.

둘째, 차가운 하늘빛(#6AB8FF). 조약돌에 서리 같은 흰 결이 얹혀 있다.

셋째, 거의 검다. 아주 옅은 자주 기운(#3A2A4A)만 돌고, 창 바로 앞 공기에 미세한 열 왜곡이 인다. 무언가 나오고 있는데 보이지 않는다는 인상이어야 한다.

넷째, 따뜻한 주홍(#FF6A4A). 여섯 중 가장 곱고 눈길을 끈다. 조약돌 아래쪽이 더 진해 노을처럼 층이 진다.

다섯째, 흐린 청록. 첫째와 같은 색이나 훨씬 어둡다. 조약돌이 회색 가루를 뒤집어썼고 개수도 셋뿐이라 창 위쪽이 비어 보인다.

여섯째, 희게 빛남(#F2F0E8). 자세히 보면 조약돌마다 다른 색 점이 박혀 반짝이고 그 색들이 섞여 희게 보인다.

표면은 전부 무광이며 발광은 은은하고 물리적이다. 조도는 낮다. 낮은 채도.
```

```plain text
Match the style and lighting of the attached image. Hand-painted stylized game concept art. Six brass cylinders standing upright on a grey background, arranged left to right at even intervals, seen at a three-quarter angle.

All six are identical in form and differ only in the color of light behind the window. The spec is a brass cylinder (#A8823C) 24cm tall and 10cm in diameter. A tall narrow glass window on the front of the body shows the interior; the window is 16cm high and 4cm wide. Inside sit five or six pebbles 3cm across, with a separately partitioned loading chamber toward the bottom. A carrying ring is fitted at the top and three brass contacts at the base. A small nameplate is fixed to the foot of each canister. The brass is dark with age and dust has settled in its recesses.

From the left, in order:

First, vivid teal (#5FD98A). The brightest of the six. The pebbles glow evenly and the light blooms softly past the edges of the window.

Second, cold sky-blue (#6AB8FF). The pebbles carry frost-like white striations.

Third, almost black. Only the faintest purple cast remains (#3A2A4A), and the air just in front of the window ripples with slight heat distortion. It must read as something emitting that cannot be seen.

Fourth, warm vermilion (#FF6A4A). The prettiest and most eye-catching of the six. The lower part of the pebbles is deeper, layering like a sunset.

Fifth, dulled teal. The same color as the first but far darker. The pebbles are coated in grey powder and there are only three of them, so the upper part of the window looks empty.

Sixth, glowing white (#F2F0E8). Look closely and each pebble carries points of different colors that sparkle and blend into white.

All surfaces are matte and the glow is soft and physical. Light is low. Low saturation.
```

## B-8. 거울 4장

종횡비 3:2 · 참조 B-1

```plain text
첨부한 이미지와 같은 화풍·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 원판 거울 넷을 왼쪽에서 오른쪽으로 나란히 놓고 살짝 기울여 앞면이 보이게 세운다.

규격은 지름 12cm, 두께 1.5cm 원판이다. 가장자리에 폭 1cm 황동 테(#A8823C)를 두르고 뒷면에 집게에 물리는 홈이 파여 있다. 잔해에서 갓 꺼낸 상태라 넷 모두 회색 먼지를 뒤집어썼다.

넷은 은면 너머가 얼마나 비치는지로만 구별된다. 그 차이가 한 화면에서 나란히 비교되어야 한다.

첫째, 완전 불투명. 은면이 통짜로 매끈하고 뒤가 전혀 안 비친다. 앞을 거울처럼 또렷하게 되비친다. 테에 홈이 하나.

둘째, 뿌옇고 두껍다. 뒤가 안 비치지만 반사가 흐리고 표면에 도금 자국이 얼룩덜룩하다. 테에 홈이 둘.

셋째, 반쯤 비친다. 은면 너머로 뒤쪽 사물의 윤곽이 흐릿하게 보이면서 동시에 앞을 약하게 반사한다. 테에 홈이 셋.

넷째, 거의 맑은 유리다. 뒤가 또렷이 비치고 반사는 표면에 얇게 얹힌 정도다. 테에 홈이 넷.

테의 홈 개수가 얇기 순서를 나타내는 표식이므로 어두운 곳에서도 셀 수 있게 깊고 또렷하게 파여 있어야 한다.

표면은 무광 황동과 은면의 조합이고 조도는 낮다. 낮은 채도.
```

```plain text
Match the style and lighting of the attached image. Hand-painted stylized game concept art. Four disc mirrors arranged left to right on a grey background, propped at a slight tilt so their front faces are visible.

The spec is a disc 12cm in diameter and 1.5cm thick, edged with a 1cm brass rim (#A8823C), with a notch on the back that seats into a clamp. All four have just been pulled from the debris pile and are coated in grey dust.

The four differ only in how much shows through the silvered face, and that difference must be comparable side by side in one frame.

First, fully opaque. The silvered face is solid and smooth with nothing visible through it, throwing back a crisp mirror reflection. One notch in the rim.

Second, cloudy and thick. Nothing shows through, but the reflection is hazy and the surface is blotched with plating marks. Two notches in the rim.

Third, half transparent. Outlines of objects behind show dimly through the silvered face while it still reflects weakly. Three notches in the rim.

Fourth, nearly clear glass. What is behind reads sharply and the reflection is only a thin film on the surface. Four notches in the rim.

The notch count in the rim is the marker for thinness order, so the notches must be cut deep and clear enough to count in the dark.

Matte brass paired with silvered faces, at low light. Low saturation.
```

## B-9. 연구 일지

종횡비 3:2 · 참조 B-2

```plain text
첨부한 이미지의 제작대 상판과 같은 화풍·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 펼쳐진 노트를 거의 수직으로 내려다본 부감 구도이며 양면이 모두 보인다.

펼친 크기 가로 44cm, 세로 30cm의 가죽 장정 노트다. 표지는 물때 얼룩진 짙은 갈색(#4A3826)이고 모서리에 황동 쇠가 씌워져 있다. 종이는 누렇게 삭았다.

왼쪽 면에는 손으로 그린 장치 단면 도해가 있다. 가운데에 결정 막대, 그 양 끝에 마주 선 거울 두 장, 위쪽에 조약돌 몇 개가 그려져 있다. 각 부품에 화살표와 손글씨 주석이 달렸다. 여백에 잉크 얼룩과 고쳐 쓴 흔적이 남았다.

오른쪽 면에는 갈색 잉크(#5A3A20)로 적은 항목 세 줄이 있다. 그 아래 3분의 1이 뜯겨 나가 없고 찢긴 단면이 거칠게 남았다.

양쪽 여백 바깥에 더 작고 흐린 글씨(#7A6A55)로 주석 네 줄이 적혀 있다. 본문과 다른 필체이며 나중에 덧적은 인상이다. 본문은 각지고 성급한 필체, 덧적은 주석은 작고 촘촘한 필체로 서로 확실히 달라야 한다.

글씨는 읽을 수 있는 실제 단어가 아니라 필체의 인상만 남기는 추상적인 획으로 그린다.

표면은 무광이고 조도는 낮다. 낮은 채도.
```

```plain text
Match the bench top style and lighting of the attached image. Hand-painted stylized game concept art. A near-vertical overhead view of an open notebook with both pages visible.

A leather-bound notebook 44cm wide and 30cm tall when open. The cover is dark brown stained with water marks (#4A3826), with brass corner caps. The paper has yellowed with age.

The left page holds a hand-drawn cutaway of the device: a crystal rod at the center, two mirrors facing each other at its ends, and a few pebbles above. Arrows and handwritten annotations point at each part. Ink blots and corrections fill the margins.

The right page holds three lines of entries written in brown ink (#5A3A20). The bottom third of that page has been torn away, leaving a rough ragged edge.

Outside the margins on both pages, four lines of smaller, fainter writing (#7A6A55) have been added. It is a different hand from the main text and reads as a later addition. The main text should be angular and hurried while the added notes are small and tight, so the two hands are unmistakably different.

Draw all writing as abstract strokes that convey handwriting, not as readable words in any language.

Surfaces are matte and light is low. Low saturation.
```

## B-10. 거울 잔해 더미

종횡비 4:3 · 참조 B-1

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 공방 입구 쪽 구석 바닥을 비스듬히 내려다본 구도.

무너진 목재 가대가 한쪽으로 기울어져 무게를 잃은 채 놓여 있다. 짙은 참나무(#4A3826)이고 다리 하나가 부러져 있다. 그 아래로 찌그러진 황동 관, 끊어진 가죽끈, 깨진 유리 조각이 흩어져 있다. 전체가 회색 먼지를 두껍게 뒤집어써서 색이 죽었다.

더미 한가운데에 온전한 원판 거울 넷이 비스듬히 박혀 있다. 지름 12cm에 황동 테를 두른 원판이며 먼지를 쓴 채로도 은면이 주변 빛을 되쏘아 잔해 중 유일하게 반짝인다. 시선이 자연히 그 넷으로 간다.

주변 조도는 매우 낮고 광원은 화면 밖 호박색 벽등 하나뿐이다. 그 빛이 낮은 각도로 들어와 먼지 표면의 결을 드러내고 거울에서만 또렷하게 되꺾인다.

재질은 짙은 참나무, 무쇠(#2A2A2C), 황동(#A8823C)이다. 표면은 전부 무광이며 어둡지만 검지 않다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. Looking down at an angle at the corner floor near the workshop entrance.

A collapsed timber trestle lies tilted to one side, its weight given out. It is dark oak (#4A3826) with one leg snapped. Beneath it, crushed brass tubing, snapped leather straps, and broken glass are scattered about. Thick grey dust coats everything, killing the colors.

At the center of the heap, four intact disc mirrors sit wedged at an angle: 12cm discs with brass rims. Even under dust their silvered faces catch the ambient light and are the only thing in the debris that glints, so the eye goes straight to them.

Ambient light is very low, with a single amber wall lamp off-frame as the only source. Its light enters at a low angle, raking across the dust to reveal its texture, and folds back sharply only off the mirrors.

Materials are dark oak, cast iron (#2A2A2C), and brass (#A8823C). All surfaces are matte, and it is dark but not black. Low saturation.
```

## B-11. 완성된 증폭 장치

종횡비 3:2 · 참조 B-1 · 플레이어가 두 손으로 들고 보는 물건이라 가장 가깝게 보인다

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 오브젝트 단독으로 놓고 3/4 각도로 본다. 플레이어가 손에 들고 가까이 들여다보는 물건이므로 표면 디테일이 가장 촘촘해야 한다.

길이 60cm, 최대 지름 12cm의 원통형 기구다. 재질은 황동(#A8823C)과 무쇠(#2A2A2C)의 조합이며 부품 경계가 리벳과 밴드로 또렷하게 나뉜다.

몸통 중간에 길이 20cm, 폭 4cm의 세로 관찰창이 나 있어 안쪽 결정 막대와 조약돌이 비쳐 보인다. 대기 상태이므로 그 안에서 초록빛(#5FD98A)이 천천히 맥동한다.

뒤쪽 끝은 막혀 있고 무쇠 마감이다. 앞쪽 끝에는 지름 3cm 구멍이 뚫려 있고 그 안 깊이에 얇은 유리 거울이 보인다.

아래쪽에 가죽을 감은 손잡이와 방아쇠가 붙는다. 가죽은 손을 타 닳아 색이 빠졌다. 두 손으로 받쳐 드는 무게감이 형태에서 읽혀야 하므로 몸통이 굵고 무게 중심이 앞쪽에 있는 실루엣으로 그린다.

표면에 옛 각인과 눈금이 얕게 새겨져 있고 군데군데 그을음이 앉았다. 문자는 쓰지 않고 도형과 눈금만 쓴다. 표면은 무광이며 발광은 은은하고 물리적이다. 조도는 낮고 낮은 채도다.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. A single object study on a grey background at a three-quarter angle. This is an item the player holds and inspects up close, so its surface detail must be the densest of any prop.

A cylindrical device 60cm long with a maximum diameter of 12cm, built from brass (#A8823C) and cast iron (#2A2A2C), with part boundaries clearly divided by rivets and bands.

A vertical viewing window 20cm long and 4cm wide is cut into the middle of the body, showing the crystal rod and pebbles inside. It is idle, so green light (#5FD98A) pulses slowly within.

The rear end is closed with a cast iron cap. The front end has a 3cm bore, and set deep inside it a thin glass mirror is visible.

A leather-wrapped grip and a trigger are fitted underneath. The leather is worn pale from handling. The silhouette must convey the weight of something braced in two hands, so draw the body thick with its center of mass toward the front.

Old engraving and tick marks are cut shallowly into the surface and soot has settled in places. Use geometric marks and tick scales only, no lettering. Surfaces are matte and the glow is soft and physical. Light is low, saturation low.
```

## B-12. 책장

종횡비 2:3 (세로) · 참조 B-1 · 배경 소품이며 열 수 없다

```plain text
첨부한 이미지와 같은 화풍·재질·조도를 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 회색 배경에 오브젝트 단독으로 세워 3/4 각도로 본다.

높이 2.1m의 키 큰 목재 장이다. 짙은 참나무(#4A3826)이며 유리문이 달렸고 상단에 얕은 조각 장식이 둘러져 있다. 문틀과 다리는 각지고 투박하다.

안에는 낡은 장부, 먼지 쓴 유리병, 말린 도면 뭉치가 어지럽게 꽂혀 있다. 칸마다 높이가 다르고 물건이 기울어져 있어 정돈되지 않은 인상이다.

유리문에 먼지가 두껍게 앉아 안이 뿌옇게 보인다. 화면 밖 호박색 벽등이 유리에 희미하게 반사되어 안쪽 내용물이 반쯤 가려진다. 열어 볼 수 없는 배경 소품이므로 손잡이 부근이 특별히 닳은 흔적은 없다.

목재에 물때와 긁힘이 남았고 아래쪽 2단은 그늘에 잠겨 있다. 표면은 전부 무광이며 어둡지만 검지 않다. 낮은 채도.
```

```plain text
Match the style, materials, and lighting of the attached image. Hand-painted stylized game concept art. A single object study standing on a grey background at a three-quarter angle.

A tall timber cabinet 2.1m high in dark oak (#4A3826), fitted with glass doors and edged with shallow carved ornament along the top. The door frames and legs are angular and plain.

Inside, old ledgers, dusty glass bottles, and rolled bundles of drawings are crammed in without order. Shelf heights vary and the contents lean, giving an untidy impression.

Dust lies thick on the glass doors, making the interior read hazily. An amber wall lamp off-frame reflects faintly in the glass, half obscuring what is inside. This is a background prop that cannot be opened, so there is no particular wear polished around the handles.

The timber carries water marks and scratches, and the lower two shelves sit in shadow. All surfaces are matte, dark but not black. Low saturation.
```

---

# C. 연출 키아트

게임 안의 결정적 순간들이다. 오브젝트가 아니라 장면을 그리므로 참조 이미지를 물리되 구도는 새로 잡는다.

## C-1. 시험 결과 대비 — 형광 vs 발진

종횡비 16:9 · 참조 B-4 · 좌우 2분할 컷 · 이 둘이 정반대로 보여야 퍼즐이 성립한다

```plain text
첨부한 게시판과 같은 화풍·재질·발광 표현을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 공방 시험 게시판 안의 도해 두 결과를 한 화면 좌우에 나란히 놓아 대비시킨다. 왼쪽이 실패, 오른쪽이 성공이며 두 패널의 구도와 부품 배치는 완전히 동일하고 빛의 거동만 다르다. 그래야 차이가 한눈에 읽힌다.

두 패널 공통 구성은 이렇다. 짙은 남색(#141C2E) 유리판 위에 흰빛(#E8F0FF) 선으로 그려진 도해. 왼쪽 3분의 2에 장치 단면도가 있어 가로로 누운 결정 막대, 양 끝에 마주 선 거울 두 장, 결정 위에 뜬 조약돌 몇 개가 선으로 그려져 있다. 오른쪽 3분의 1에 세로 원통 눈금이 있고 위에서 3분의 1 지점에 붉은 가로선이 있다. 선은 두께 변화와 손으로 그은 흔들림이 남아 있어 종이 도면이 빛으로 살아난 인상이며 디지털 화면이 아니다.

왼쪽 패널은 실패인 형광 상태다. 결정 내부가 붉게 물들었는데 그 빛이 사방으로 고르게 퍼져 나간다. 부채꼴이 아니라 구형 확산이고 가장자리가 흐릿하게 번진다. 줄기가 없고 끝이 없어야 한다. 어디를 향한다는 느낌이 전혀 없고, 안개등처럼 후광이 크고 둥글게 퍼진다. 예쁘지만 무력한 인상이다. 오른쪽 눈금에서는 흰 점들이 붉은 선 바로 아래에서 멈춰 미세하게 떨고 있다.

오른쪽 패널은 성공인 발진 상태다. 결정에서 붉은 한 줄기가 곧게 뻗어 나간다. 굵기가 끝까지 일정해 퍼지지 않고 가장자리가 날카롭게 떨어진다. 중심은 흰빛에 가깝게 포화됐고 줄기가 화면 밖까지 뻗어 끝이 보이지 않는다. 주변 물체에 붉은 반사광이 실제로 얹힌다. 눈금의 흰 점들은 붉은 선을 넘어 안정적으로 유지되고 붉은 선 자체가 호박색(#FFC46A)으로 켜져 있다.

붉은색은 #8E2318 계열이다. 표면은 무광이고 주변 조도는 낮다. 낮은 채도.
```

```plain text
Match the board's style, materials, and glow treatment from the attached image. Hand-painted stylized game concept art. Place the two diagram results from the workshop's test board side by side in one frame for contrast: failure on the left, success on the right. The composition and part layout of both panels are identical and only the behavior of the light differs, so the difference reads instantly.

Both panels share this construction: a diagram drawn in white light (#E8F0FF) on a deep-navy (#141C2E) glass panel. The left two-thirds holds a device cutaway with a crystal rod lying horizontally, two mirrors facing each other at its ends, and a few pebbles floating above it, all as lines. The right third holds a vertical cylindrical gauge with a red horizontal line one-third down from the top. The lines vary in weight and keep a hand-drawn wobble, so it reads as a paper drawing brought to life by light rather than a digital screen.

The left panel is the failure state, fluorescence. The interior of the crystal has flushed red, but that light spreads evenly in every direction. It is spherical diffusion, not a cone, and its edge blurs out softly. There must be no beam and no endpoint: nothing about it suggests a direction, and a large round halo blooms like a fog lamp. The impression is pretty but powerless. In the gauge on the right, the white dots have stopped just below the red line and tremble faintly.

The right panel is the success state, lasing. A single red beam runs straight out of the crystal. Its thickness stays constant so it never spreads, and its edges fall off sharply. The core is saturated close to white, and the beam runs past the frame edge with no visible end. Red bounce light genuinely lands on nearby objects. The white dots in the gauge hold steadily above the red line, and the red line itself is lit amber (#FFC46A).

The reds are in the #8E2318 family. Surfaces are matte and ambient light is low. Low saturation.
```

## C-2. 결정이 갈라지는 순간 (열 파손)

종횡비 3:2 · 참조 B-4 · 실패 중 가장 강한 연출이다

```plain text
첨부한 게시판과 같은 화풍·재질·발광 표현을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 공방 시험 게시판 안의 도해이며 결정 파손 순간을 담는다. 짙은 남색(#141C2E) 유리판 위에 흰빛(#E8F0FF) 선으로 그려진 도해에, 이번에는 결정 부분만 강한 색으로 달아오른다.

결정이 원래 빛깔에서 흰빛을 거쳐 주황(#FF6A4A)으로 달아올랐다. 표면에 실금이 거미줄처럼 번지며 금 안쪽이 더 밝게 빛난다. 방금 세 조각으로 갈라진 참이며 갈라진 틈이 아직 벌어지는 중이다.

갈라진 틈에서 새어 나오는 빛은 줄기가 아니라 연기처럼 뭉실뭉실 위로 흩어진다. 방향이 없고 형태가 뭉개져 있어야 하며, 곧게 뻗는 선은 어디에도 없다. 이것이 C-1 오른쪽 패널의 날카로운 줄기와 정반대로 읽혀야 한다.

양 끝의 거울 두 장이 진동으로 살짝 기울어져 원래 각도에서 벗어났다. 기울어진 방향이 서로 달라 정렬이 깨졌음을 보여 준다.

오른쪽 눈금에서는 흰 점들이 꼭대기를 넘어 밖으로 넘쳐 흩어지고 눈금 원통 전체가 붉게 물들었다. 눈금 옆 붉은 가로선은 이미 한참 아래에 있다.

세게 할수록 좋은 게 아니라는 판단이 이 한 장으로 읽혀야 한다. 선은 두께 변화와 손으로 그은 흔들림이 남아 있고 디지털 화면 인상이 아니다. 표면은 무광이고 주변 조도는 낮다. 낮은 채도.
```

```plain text
Match the board's style, materials, and glow treatment from the attached image. Hand-painted stylized game concept art. A diagram inside the workshop's test board capturing the instant the crystal fails. On the deep-navy (#141C2E) glass panel drawn in white light (#E8F0FF) lines, this time only the crystal itself burns in strong color.

The crystal has heated from its original hue through white into orange (#FF6A4A). Hairline cracks spread across its surface like a web, and the light inside those cracks is brighter still. It has just split into three pieces and the fractures are still opening.

The light escaping the cracks is not a beam: it billows upward and disperses like smoke. It must be directionless and formless, with no straight line anywhere. This has to read as the exact opposite of the sharp beam in the right panel of C-1.

The two mirrors at the ends have tilted slightly from vibration, knocked off their original angles. They lean in different directions, showing the alignment has broken.

In the gauge on the right, the white dots have overflowed past the top and scattered outward, and the whole gauge cylinder has flushed red. The red horizontal line beside the gauge is now far below.

The judgment that harder is not better must read from this single image. Lines keep varying weight and a hand-drawn wobble, never the look of a digital screen. Surfaces are matte and ambient light is low. Low saturation.
```

## C-3. 각성 — 마지막 순간

종횡비 16:9 · 참조 A-15 + B-11 · 게임의 마지막 컷이며 가장 밝고 가득 찬 순간이다

```plain text
첨부한 이미지들과 같은 방, 같은 장치, 같은 화풍을 유지한다. 손으로 칠한 듯한 스타일라이즈드 게임 컨셉아트. 원통형 신전 홀 전체를 담는 와이드 구도.

세 갈래 빛이 요람 하나에서 만나는 것이 이 컷의 핵심이다. 첫째, 화면 아래쪽 앞에서 플레이어가 두 손으로 든 원통형 황동 증폭 장치의 앞구멍에서 붉은 한 줄기(#8E2318)가 뻗어 요람에 꽂혀 있다. 굵기가 일정하고 가장자리가 날카롭다. 둘째, 위에서는 지름 16m 개구부를 통과한 흰 빛기둥이 요람으로 내려꽂힌다. 셋째, 바닥에서는 고리에 둘러선 거울들의 빛줄기가 하나도 빠짐없이 요람으로 모여든다.

요람 표면의 붉은 실선(#C63A2E)이 전부 살아나 그물처럼 환하고, 그 안의 작은 호박빛 보석(#FFD9A0)이 또렷하게 빛나며 맥동한다. 구 위쪽 뚜껑의 이음매에서 흰빛이 새어 나오기 시작했다. 안에서 밀어 올리는 중이라는 것이 이음매의 빛과 아주 살짝 들린 뚜껑 각도로 읽혀야 한다.

방 전체가 밝아져 평소 어둠에 잠겨 있던 석재 벽의 결과 색유리 패널의 색이 드러난다. 요람 발치의 축광석들도 그 빛을 받아 되살아나 청록(#5FD98A)으로 빛난다. 덩굴 기둥의 청동 결을 따라 빛이 아래에서 위로 훑고 올라가는 중이다.

플레이어는 화면 아래 앞쪽에 실루엣과 두 손, 장치만 보이게 담는다. 얼굴은 프레임 밖이다.

평소의 어둑하고 쓸쓸한 신전과 정반대인, 가장 밝고 가득 찬 순간이다. 그래도 재질은 무광 상아색 석재, 낡은 황동, 어두운 청동으로 읽히고 색은 낮은 채도를 유지한다. 빛은 강하되 물리적이며 네온이나 마법 이펙트가 아니다.
```

```plain text
Match the room, the device, and the style of the attached images. Hand-painted stylized game concept art. A wide shot holding the entire cylindrical temple hall.

The core of this shot is three streams of light meeting at a single cradle. First, from the lower foreground, a single red beam (#8E2318) runs from the front bore of the cylindrical brass amplifier held in the player's two hands and strikes the cradle, its thickness constant and its edges sharp. Second, from above, the white light column through the 16m ceiling opening drives down into the cradle. Third, from the floor, beams from every mirror in the ring converge on the cradle without exception.

The red seam lines on the cradle's surface (#C63A2E) have all come alive, bright as a net, and the small amber gem inside (#FFD9A0) glows clearly and pulses. White light has begun to leak from the seam of the lid on top of the sphere. That it is being pushed up from within must read through that seam light and the very slightly raised angle of the lid.

The whole hall has brightened, revealing the veining of the stone walls and the colors of the stained-glass panels that normally sit in darkness. The glowstones at the cradle's foot have caught that light and revived, glowing teal (#5FD98A). Light is sweeping upward along the bronze grain of the vine pillar.

Show the player only as a silhouette with two hands and the device in the lower foreground. The face is outside the frame.

This is the brightest, fullest moment, the opposite of the temple's usual dim loneliness. Even so, the materials still read as matte ivory stone, aged brass, and dark bronze, and colors stay at low saturation. The light is strong but physical, never neon or a magic effect.
```

---

# 작업 순서 요약

| 차수 | 항목                    | 이유                                                                |
| -- | --------------------- | ----------------------------------------------------------------- |
| 1차 | A-1 · A-2 · A-3 · B-1 | 공간 톤을 먼저 확정해야 개별 오브젝트의 재질·조도 기준이 선다. A-1은 마음에 드는 한 장이 나올 때까지 반복한다 |
| 2차 | A-4 – A-8             | 요람과 덩굴 기둥. 이 맵의 얼굴이라 가장 공들일 것                                     |
| 3차 | A-9 – A-14            | 축광석·거울·소품. 1차와 2차에서 정한 황동 톤을 그대로 물린다                              |
| 4차 | B-2 – B-12            | 공방 집기. 신전과 다른 톤이라 묶어서 한 번에                                        |
| 5차 | A-15 · C-1 – C-3      | 연출 키아트. 앞의 에셋이 다 나온 뒤라야 장면이 성립한다                                  |

> ⚙️ 개수가 어긋난 결과(거울 스무 개, 광석 스물다섯 개, 돔 패널 마흔여덟 장)는 다시 뽑는 대신 그 이미지를 참조로 넣고 "거울 개수를 스무 개로 맞추고 나머지는 그대로 유지한다"처럼 편집 프롬프트를 던지는 편이 빠르다. 참조 편집은 nano banana가 가장 잘하는 일이다.
<!-- /notion-sync:body -->
