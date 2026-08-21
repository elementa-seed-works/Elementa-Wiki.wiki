[🏠 Home](Home) › [📑 Wiki](Wiki) › [🌳 엘리멘타 PRD](엘리멘타-PRD) › [🌱 4. 스테이지](4.-스테이지) › [✨ 4-2. 빛의 방](4-2.-빛의-방) › **✨ ✅ 에셋 묘사 ver3 (Nano banana 2) — 프롬프트**

# ✨ ✅ 에셋 묘사 ver3 (Nano banana 2) — 프롬프트

<!-- notion-sync:body -->
# 빛의 방 — Nano Banana 2 프롬프트

[요소 묘사 ver3](에셋-묘사-ver3-Final)의 묘사를 Nano Banana 2(Gemini 이미지 모델)에 맞춰 옮긴 것이다. SDXL용 프롬프트와 작성 방식이 다르다.

## SDXL용과 무엇이 다른가

| 항목       | SDXL            | Nano Banana 2                        |
| -------- | --------------- | ------------------------------------ |
| 문장 형태    | 쉼표로 끊은 키워드 나열   | 완전한 산문. 문장으로 쓸수록 잘 먹는다               |
| 길이       | 77토큰 넘으면 뒤가 버려짐 | 긴 다중 조건을 유지한다. 짧게 줄일 이유가 없다          |
| 화풍 지시 위치 | 반드시 맨 앞         | 위치 영향이 적다. 다만 앞에 두는 편이 안전하다          |
| 부정 지시    | 별도 네거티브 필드      | 프롬프트 안에 문장으로 쓴다("Do not include...") |
| 개수·위치    | 잘 안 지켜짐         | 숫자와 위치 관계를 지킨다                       |
| 글자 렌더링   | 불가              | 가능. 라벨·수치를 실제로 그릴 수 있다               |
| 상태 변형    | 매번 새로 뽑아야 함     | 앞 이미지를 편집해 변형을 만든다                   |

프롬프트 본문을 영어로 쓴 이유는 두 가지다. 재질·조명 용어의 해석이 영어에서 더 정확하고, 이미지 안에 한글을 그려야 하는 항목(B-5 라벨, A-13 일기)에서 지시문 언어와 렌더링할 글자를 분리해 두면 모델이 덜 헷갈린다.

## 작업 순서 — 한 대화에 이어서 붙여넣는다

Nano Banana 2는 대화 맥락을 유지한다. 같은 채팅 안에서 앞서 만든 이미지를 기억하므로 **매번 참조 이미지를 다시 첨부할 필요가 없다.** 프롬프트를 순서대로 붙여넣기만 하면 된다.

**대화 세 개로 나눈다.**

| 대화 | 담는 것       | 턴 수 |
| -- | ---------- | --- |
| 1  | A장 — 빛의 방  | 20  |
| 2  | B장 — 공방    | 16  |
| 3  | C장 — 각성 연출 | 4   |

장을 나누는 이유는 두 가지다. 대화가 20턴을 넘기면 초반 톤에서 조금씩 벗어나기 시작한다. 그리고 신전과 공방은 조명 조건이 아예 다르다 — 신전은 위에서 자연광이 쏟아지고 공방은 창이 하나도 없다. 한 대화에 섞으면 공방에 없는 빛이 새어 든다.

**각 대화의 첫 턴**: 공통 스타일 프리앰블 전문 + 그 장의 첫 항목(A-1 / B-1 / C-3 하나).

**두 번째 턴부터**: 프리앰블을 다시 붙이지 않는다. 아래 한 줄만 앞에 두고 항목 본문을 그대로 붙여넣는다.

```javascript
Same world, same art style, same palette and lighting rules as everything above. Next subject:
```

**변형 항목**(빈 받침, 넘어진 거울, 열린 문 등): 직전 턴에서 만든 물건의 다른 상태이므로 그 자리에서 바로 이어 요청한다. 각 항목 아래 편집 지시를 그대로 붙여넣으면 된다. 새로 뽑는 것보다 형태가 어긋날 일이 없다.

**3번 대화만 첨부가 필요하다.** C장은 A장 결과(방 전경·요람)와 B장 결과(증폭 장치)를 동시에 써야 하는데 둘이 서로 다른 대화에 있다. 시작할 때 A-1과 B-11 이미지 두 장만 첨부하고 이렇게 연다.

```javascript
Use the attached temple hall and the attached brass device as the established look. Same hand-painted stylized style, same palette, same lighting rules.
```

**톤이 흘러가면** 아래를 한 턴에 끼워 넣어 다시 맞춘다. 이미지 요청 없이 이 문단만 보내도 된다.

```javascript
Re-anchor to the established style before continuing: hand-painted stylized concept art, matte surfaces, visible brushwork, no photorealism. Matte ivory stone #EDE6D6 and aged brass #B08D4A dominate the frame; verdigris #4A7A6A only inside recesses, never across a broad surface. Dim overall but never black - the stone still reads ivory in shadow. No neon, no lens flare, no magic FX.
```

화면 비율은 각 항목에 적어 뒀다. 세로로 긴 대상을 정사각으로 뽑으면 구도가 뭉툭해진다.

## 공통 스타일 프리앰블

**각 대화의 첫 턴에만 붙인다.** 두 번째 턴부터는 다시 붙이지 않는다. 톤이 흘러가면 위의 재고정 문구로 되돌린다.

```javascript
Hand-painted stylized video game concept art. Not photorealistic, not a 3D render, no CGI sheen. Clean readable silhouettes, forms slightly exaggerated and chunky, visible soft brushwork, every surface matte.

Setting: the interior of a long-abandoned temple and the workshop attached to it, built by a race who worked with light. Centuries of neglect.

Material palette, obey strictly:
- Matte ivory temple stone #EDE6D6 - chalky, faint grain. NOT polished marble.
- Aged brass #B08D4A
- Dark bronze #7A6230
- Verdigris #4A7A6A appears ONLY as a thin accent settled inside recesses and crevices. It must never cover a broad surface.
Warm ivory and brass dominate the frame. If teal or green spreads widely, the palette is wrong.

Lighting: overall dim. Only three sources of light exist in this world - white daylight falling from above, soft coloured light filtered through stained glass, and stones that glow on their own. No electric light, no artificial light, nothing that reads as powered.

Mood: sacred, silent, lonely. Light is soft and physical. No flashy magic effects, no neon glow, no lens flare.

Age: everything carries time - dust, discoloration, chipped edges, water stains and soot running down the walls, and polish worn bright only where hands have touched.

Dim is not black. Keep the exposure low but keep every material legible. Even in shadow the stone must still read as ivory and never sink to grey or black. Shadows are coloured darkness, not holes.

Do not include: cyberpunk or sci-fi elements, saturated primary colours, any carved human figure (no faces, masks or head reliefs), written letters or runes (abstract engraving is allowed), real-world religious symbols such as crosses. Avoid polished marble, mirror-like reflective floors, wet-looking gloss, brand-new clean surfaces, or anything that reads as a hotel lobby or a spa. Avoid the opposite extreme just as much - no mud walls, no adobe, no caves. This is dressed, cut stonework.

The dimensions given below are load-bearing, not decoration. Keep the stated diameter ratios exactly; the puzzle they belong to breaks if they drift. Drawing measurement lines or numbers into the image is fine.
```

**글자 금지의 예외 두 곳.** 프리앰블은 문자를 금지하지만 B-5 양피지 라벨과 A-13 정령의 일기는 글자가 읽혀야 한다. 해당 항목 프롬프트에 예외 문장을 넣어 뒀으니 프리앰블을 고칠 필요는 없다.

---

# A. 빛의 방

## A-1. 방 전경 — 화면비 4:3

1번 대화의 첫 턴이며 전체 톤 기준이 되는 한 장이다. 프리앰블 전문을 앞에 붙인다. 만족스러운 결과가 나올 때까지 여기서 재생성하고, 확정된 뒤에 A-2로 넘어간다.

```javascript
A wide, eye-level interior view of a cylindrical temple hall. Interior diameter 19.8 m, vertical wall height 22 m - cathedral-tall.

CEILING: a faceted ceiling curves inward and upward from the top of the wall. Its centre is completely open as a circle 17.0 m across, showing plain white sky. That opening is 86% of the room's 19.8 m interior diameter, so this is not a decorative skylight - the ceiling is almost entirely gone. What remains is a ring only 1.4 m wide measured radially, spanning from the 17.0 m circle out to the 19.8 m wall line, and that entire ring is stained glass.

LIGHT: a column of white light pours almost vertically down through the opening. Because the opening is wide, the light column is itself 17 m across - a broad slab of light passing through the whole central volume of the room, never a thin pencil beam. Dust drifts inside it so its volume is visible. At the same time, coloured light filtered through the glass ring slants down and stains the walls and the outer edge of the floor. White and strong at the centre, softly coloured at the rim.

CRADLE: at the centre of the light column, floating 5.5 m above the floor, a translucent crystal sphere 3.4 m in diameter, cool pale blue #B8CEDC. It is held up by one single metal vine column rising from the floor - nothing else. That column is a hollow birdcage structure and the far floor is visible between its strands.

GLOWING STONES: outside the column's base, nine small dark bronze stands are spaced evenly around a circle of 2.6 m radius, each carrying one self-luminous stone. Their colours are teal #5FD98A, frost blue #6AB8FF and amber #FFC46A, mixed so that no two neighbours share a colour. Most are faint; only two or three glow clearly.

MIRROR RING: on the floor, twenty brass stands stand around a circle of 7 m radius, each carrying one upright silvered mirror panel. Three or four stands are empty, and a few mirrors lie fallen on the floor, dusty, throwing light back weakly. Important: because the 17.0 m ceiling opening is wider than the 14 m mirror ring, every one of the twenty mirrors sits inside the light column. None of them may be standing in shade.

FLOOR: wedge-shaped flagstones 1.2 m wide radiate from the centre. Brass inlay bands 12 cm wide are set into the floor as concentric circles at radii of 3 m, 5 m and 7 m, blackened in places. A thin layer of dust covers everything, wiped clean only along the paths where people walked.

Overall exposure is low and dust hangs in the air, but dim must not become black.
```

## A-2. 천장 스테인드글라스 — 화면비 1:1

```javascript
Looking straight up at the ceiling of the cylindrical temple hall from the floor below.

The centre of the ceiling is completely open as a circle 17.0 m across - plain white sky, no glass, no grille, nothing spanning it. The glass occupies only the ring from that 17.0 m circle out to the wall line at 19.8 m, a band 1.4 m wide measured radially. Get this proportion exactly right: the open sky is by far the larger area and the glass is a comparatively narrow border around it. Inside that ring there is glass everywhere - no bare stone shows.

STRUCTURE: the ring is divided into 48 trapezoidal panels. Between every pair of panels a brass rib 20 cm wide stands proud and runs radially inward, and all the ribs gather at the rim of the opening into a brass ring 60 cm wide. The inner face of that brass ring carries a band of abstract engraving - patterns only, no letters. One panel measures roughly 1.20 m along the arc by 1.4 m radially, leaving about 1.00 m by 1.4 m of actual glass once the ribs are subtracted.

GLASS: each panel is filled with ten to twelve pieces of coloured glass divided by lead lines, each piece 15 to 40 cm across. Colour is graded by radius: pale and clear near the opening (light teal #A8D8D0, pale yellow #F0E0A0) and deepening outward (deep blue #2E5C8A, purple #6B2E6B, crimson #8E2318). The pattern within each panel is an abstract radiating burst, as if beams of light spread outward from the centre of the room. Dust has settled on the inner face of the glass so the colours are slightly clouded.
```

## A-3. 바닥과 벽 디테일 — 화면비 3:2

```javascript
A close study of one segment of wall and the floor in front of it, inside a matte ivory stone temple.

FLOOR: wedge-shaped flagstones 1.2 m wide radiating from the room's centre, separated by dark grey-brown grout joints 2 cm wide. The stone has a faint drifting grain and almost no gloss - it is matte stone, and it must not sparkle or reflect like a mirror. A brass inlay band 12 cm wide crosses the frame as part of a concentric circle, blackened and tarnished in patches. A thin film of dust lies over everything, rubbed away only along the walked path where bare stone shows through.

WALL: a 48-sided prism, so the wall reads as a series of flat facets rather than a smooth curve. The lowest 2 m is darkened with heavy accumulated grime and it lightens gradually toward the top.

THE PILASTERS ARE NOT STRAIGHT. Broad flat pilasters rise from the floor to the cornice band, but they do not stand plumb like a plumb line - each one curves gently side to side as though it had grown like a tree, and the whole shaft leans slightly. Every pilaster curves in a different direction and leans by a different amount. The lean is only 2 to 5 degrees off vertical, small enough that nothing looks about to fall - it simply reads as grown rather than set out with a ruler. The thickness of each shaft also varies along its height, swelling and narrowing again. A shallow brass decorative band wraps the head of each pilaster.

Between the pilasters, shallow arched niches are cut into the wall. They are empty and shadow pools inside them. A few hold broken fragments of old votive objects. At a height of 4.5 m a wall lamp hangs on a brass bracket with a glass shade, burning weakly amber.
```

## A-4. 요람 — 크리스탈 구 — 화면비 1:1

```javascript
A single translucent crystal sphere, 3.4 m in diameter, isolated on a neutral grey background at a three-quarter angle.

It is not a smooth ball. It is a polyhedron cut into roughly 300 flat facets, and each facet catches and returns the surrounding light separately, so the surface reads as a mosaic of slightly different tones. The colour is a cool pale blue crystal #B8CEDC. It is translucent - something can be dimly sensed inside it without being resolved.

THE SURFACE CARRIES NO PATTERN AT ALL. Do not add glowing seams, red lines, veins, circuitry, cracks or engraved marks of any kind. The cut facets and the lines where they meet are the only surface detail, and that alone must be enough to read as crystal.

A circular lid 1.1 m across covers the top of the sphere. The seam between lid and sphere is visible only as a hairline.

HASP AND KEY: near the equator of the sphere hangs a single antique brass hasp. It is not a padlock - there is no round plate with a keyhole. It is the kind of hinged hasp fitted to an old chest or coffer, a hinge plate with a loop. A brass key hangs from that loop. The key is not inserted into anything - it hangs on the loop, loose enough that it could swing. Both hasp and key are darkened with age, worn bright only on their raised edges.
```

## A-5. 요람 내부 — 잠든 정령 — 화면비 1:1

```javascript
Looking into the interior of a translucent faceted crystal sphere 3.4 m across, seen through its crystal facets from outside.

At the exact centre of the sphere floats a gemstone 1 m in diameter, cut into many facets in a teardrop form, pale amber #FFD9A0. It is a pure crystal - not a human figure, not a creature, no face, no limbs, no eyes.

It glows very faintly on its own, but not as a fixed even glow: the light moves slowly inside it like a flame seen through water, brightening and drifting. It rotates extremely slowly.

Proportion matters. A 1 m gem inside a 3.4 m sphere fills roughly three tenths of the sphere's volume, so the impression should be that something is definitely seated inside, not that the sphere is nearly empty. The gem's light falls on the inner faces of the sphere and each facet catches it differently, so the inner wall shimmers unevenly.
```

## A-6a. 걸쇠와 열쇠 — 걸린 상태 — 화면비 4:3

```javascript
A close-up of an antique brass hasp mounted on the surface of a faceted pale blue crystal sphere.

The hasp is the kind fitted to an old chest - a hinge plate screwed to the surface and a swinging loop. A brass key hangs from the loop, suspended, not inserted into anything.

A single slender metal vine tendril has climbed up from below, wrapped once fully around the hinge plate, and now rests across the neck of the key. It is clear from the pose that the key is not merely hanging there - the vine is holding it in place. The tendril is dark bronze #7A6230 with verdigris settled in its hollows, and it continues down out of frame, having climbed the sphere's surface from the column beneath.

Both hasp and key are darkened by age, worn bright only where their surfaces bulge outward.
```

## A-6b. 열쇠 단독 — 화면비 4:3

```javascript
A single brass key, 18 cm long, alone on a neutral grey background.

The bow of the key is formed of twisted vine-work, curling metal tendrils and small leaves, clearly made by the same hand as the vine column of the temple. The blade end by contrast is plain and simple - a straightforward key blade with a few square teeth.

The surface is darkened with age. Only the raised parts of the twisted bow are worn bright, from being handled.
```

## A-7a. 덩굴 기둥 — 전체 — 화면비 9:16

이 방에서 가장 공들일 오브젝트다. 세로로 길므로 반드시 세로 화면비로 뽑는다.

```javascript
A full vertical view of a single metal vine column that supports a crystal sphere. Total height from floor to the underside of the sphere is 3.8 m. The material is antique metal - dark bronze #7A6230 with verdigris #4A7A6A settled in patches.

IT IS HOLLOW. This is not a solid pillar. Seven slender metal vine strands twist upward in a helix, forming a structure like a birdcage, and the far side of the room is clearly visible between the strands. Each strand is a round metal stem 6 to 9 cm thick, and over the full climb the bundle makes about one and a half turns.

IT NARROWS TOWARD THE TOP. The circle the strands wind around shrinks smoothly from a radius of 0.75 m near the floor to 0.35 m at the top. Seen from the side the silhouette is an inverted trumpet - flared open at the bottom, gathered closed at the top.

STEMS AND LEAVES: each stem carries shallow lengthwise grain and old casting marks, with verdigris settled into every hollow. Small metal leaves are attached along the stems at intervals of 20 to 30 cm. Each leaf is thin beaten sheet metal, 5 to 12 cm long, its edge slightly curled, with a leaf vein pressed shallowly into it. Between the leaves, short tendrils coil in two or three turns and grip the stem. Nothing is bilaterally symmetrical and every leaf is a different size. The leaves get smaller toward the top so the gaps between strands never close up.

TOP TERMINATION - GLOBE-MOUNT STYLE: the strands do NOT splay outward like a flower calyx to cradle the sphere. Instead, beneath the sphere the strands converge and become one single flat band, and that band sweeps up and around the sphere along a great circle, like the meridian ring of a desk globe.
- The band is flat in section, 10 to 14 cm wide and 3 cm thick, same dark bronze, verdigris in its hollows. Because it is a flat strap and not a round tube it reads wide from the front and thin from the side.
- The plane of that great circle is not vertical - it is tilted 20 to 25 degrees off vertical, so from the front the band crosses the sphere on a diagonal. This tilt is what creates the globe impression.
- It does not wrap a full turn. It covers about 240 degrees: starting beneath the sphere, over one shoulder, across the top, ending at the opposite shoulder. The remaining 120 degrees stays open, so the sphere reads as set into the mount rather than caged by it.
- The band passes about 5 cm clear of the sphere's surface and never touches it.

BAND ENDS: the band does not simply stop. Over its last 8 cm it widens slightly and closes into a rounded terminal 6 to 7 cm across, the equivalent of the bead finial on a globe's meridian. Each terminal is not a full ball - the face toward the sphere is a shallow concave dish, and that dish faces the sphere as if lightly steadying it. The two dishes face each other, so the sphere sits as though gently pinched from both sides - but supported, never gripped, with the 5 cm gap plainly visible.

THREE SUPPORT POINTS ONLY: the two shoulders the band crosses, and the underside where the strands merge into the band. At every one of the three the metal supports without clutching, and a gap between metal and crystal is visible. From any angle the sphere must read as resting on the mount, never as hanging from it.

One extra strand runs longer than the rest, climbing past the others to the hasp at the sphere's equator, where it comes to rest across the neck of a hanging key.

BASE: a low circular stone plinth on the floor, 2.4 m across and 0.35 m high, with a brass inlay band 12 cm wide around its edge. The vine strands rise out of the rim of this plinth.
```

## A-7b. 꼭대기 마감 디테일 — 화면비 1:1

A-7a에서 띠와 둥근 마감이 뭉개져 나오면 이것만 따로 뽑아 모델링 참고로 쓴다.

```javascript
A close detail study of how a flat bronze band supports a faceted crystal sphere, three-quarter view, neutral grey background.

A flat dark bronze strap 10 to 14 cm wide and 3 cm thick curves around the upper part of a pale blue faceted crystal sphere along a great circle, like the meridian ring of a desk globe. The plane of that circle is tilted 20 to 25 degrees off vertical, so the band crosses the sphere on a clear diagonal. The band covers about 240 degrees of the circle and the remaining 120 degrees is open. It runs about 5 cm clear of the crystal surface and never touches it - show that gap unmistakably.

Each end of the band widens over its last 8 cm and closes into a rounded terminal 6 to 7 cm across. The face of each terminal turned toward the sphere is a shallow concave dish, and the two dishes face one another so the sphere appears lightly pinched between them - yet the 5 cm air gap remains visible at both, making it clear the sphere is supported and not gripped. The terminals are evenly dark since no hand ever touches them, with verdigris settled thickly only inside the concave faces.

Below, several round bronze vine stems converge from beneath and merge into the single band. Show that transition from many stems into one strap clearly.
```

## A-9. 축광석 배치 (위에서 본 뷰) — 화면비 1:1

```javascript
A top-down view looking straight down at the base of the vine column and the floor around it.

Outside the column's plinth (radius 1.2 m), nine small metal stands are placed evenly around a circle of 2.6 m radius, one every 40 degrees. They form a single ring around the cradle - no tiers, no steps, no altar. The floor is plain radiating flagstone.

The nine are three colours crossed with three shapes. Three stones are teal #5FD98A, three are frost blue #6AB8FF, three are amber #FFC46A. The three shapes are a tall hexagonal prism, a knobbly cluster, and a flat slab. Each colour appears once in each shape, so all nine colour-and-shape combinations are different.

ORDER AROUND THE RING: shuffle so that like does not sit beside like. Going clockwise the colours run something like teal, frost, amber, frost, amber, teal - never two of the same colour adjacent and never two of the same shape adjacent. It should look random enough that no rule is visible.

BRIGHTNESS VARIES STONE BY STONE. Most are faint and only two or three glow clearly. That spread of brightness is the point - it must read as a set left alone so long that most of them have gone cold.

Under each stone a pool of its own colour spreads across the floor with a radius of 30 to 60 cm, and where two pools overlap the colours mix.

One or two of the nine stands are empty - the stand remains but no stone sits on it, and the inside of the empty cradle is scorched black.
```

## A-10. 축광석 낱개와 덩굴 받침대 — 화면비 3:2

```javascript
A study sheet showing three glowing stones on their stands, side by side against a neutral grey background, each one large enough to read clearly.

THE STAND MATCHES THE VINE COLUMN. It is the same design shrunk down: three dark bronze stems twisting upward in a helix as a small birdcage. Height 0.45 m. The circle the stems wind around narrows from a radius of 0.16 m at the bottom to 0.09 m at the top, making about half a turn over that climb. Stem diameter 2 to 3 cm, with two or three small metal leaves along each stem. At the top the three stems flare outward and support the base of the stone from underneath - they cradle it from below, they are not talons gripping it. Beneath the stand sits a low stone disc 0.36 m across and 0.06 m high with a thin brass band around its edge.

ALL THREE STONES are translucent with light bleeding out from inside, their surfaces marked with fine scratches and settled dust.

LEFT - tall hexagonal prism: 30 cm high, 10 cm across, slender and vertical, finished in a sharp point. Facets crisp, edges intact. The straightest and most orderly of the three. Colour teal #5FD98A.

CENTRE - knobbly cluster: 20 cm high, 22 cm wide. Many crystals large and small grown together into one mass, with three or four peaks rising to different heights. The most natural and disorderly of the three. Colour frost blue #6AB8FF.

RIGHT - flat slab: 26 cm high, 18 cm wide, only 5 cm thick, standing at an angle. Light passes through it so the whole slab glows softly and evenly, and from the side it is so thin it nearly disappears. Colour amber #FFC46A.

TILT: none of the three stands vertical. Each leans 8 to 12 degrees to one side, and each leans in a different direction.
```

**변형 — 빈 받침**: 바로 다음 턴에 이어서 요청한다.

```javascript
Keep everything identical but remove the stones. Show the same three stands empty: the three flared stems open at the top with nothing resting on them, and the inside of each cradle scorched black. No glow anywhere, no coloured light pooling on the ground.
```

## A-11. 거울 받침대 — 화면비 3:4

```javascript
A single antique brass stand, 1.05 m tall, three-quarter view on a neutral grey background. It carries a mirror on top, and the mirror sits ON the stand and turns left and right - it is not slotted into a groove. The turning must be legible from the form alone, because the player grips this and rotates it to aim.

From the bottom up:
- FOOT: a flared circular foot 0.44 m across, sitting solidly on the ground.
- SHAFT: a slender column 0.14 m in diameter rising to a height of 0.8 m. Sixteen vertical flutes are cut around it so it reads as faceted rather than smooth. Two shallow moulding rings, one just above the foot and one near the top.
- TURNTABLE: a disc 0.5 m across lies horizontally on top of the shaft. This disc rotates left and right about an axis inside the shaft. Where disc and shaft meet there is one shallow stepped collar, so it is obvious from the shape that this is a moving part.
- GRADUATIONS: 36 tick marks are engraved around the rim of the disc, one every 10 degrees. On the fixed collar below sits a single index mark for reading them, so you can see how far the disc has been turned. Tick marks and one index mark only - no numerals, no letters.
- MIRROR CLAMPING: across the middle of the disc's upper face run two low ledges 0.82 m apart, front and back. The mirror stands upright between these ledges, and two brass clamps press down on either end of the frame's bottom rail. The mirror turns bodily with the disc.

Material is antique brass #B08D4A, evenly darkened with age, verdigris settled shallowly in the recesses. One exception: the rim of the disc is worn bright where hands have gripped and turned it. That worn ring is the clearest evidence of use on the whole object.
```

**변형 — 빈 원반**: 바로 다음 턴에 이어서 요청한다.

```javascript
Keep the stand identical but remove the mirror. The disc on top is empty with dust settled on it. The rim of the disc and the two clamp positions are still worn bright, showing that a mirror once stood here.
```

## A-12. 거울 — 화면비 4:5

```javascript
A rectangular mirror standing upright, three-quarter view on a neutral grey background. The reflective panel measures 0.8 m wide, 0.95 m tall and 0.05 m thick.

REFLECTIVE FACE: silvered metal #E4E8EC. Smooth, and it genuinely reflects its surroundings. Very fine blemishes and an old overall haze.

FRAME: a brass frame 5 cm wide, the same aged brass as the stand it belongs to, with a leaf ornament fixed at each of the four corners. The leaves are the same beaten metal leaves as those on the vine column, clearly from the same maker. Inside the frame four thin crossbars press across the reflective panel and hold it in place.

BOTTOM RAIL: the bottom of the frame is flat so it seats onto the ledges of a turntable, with a shallow recess cut at each end where a clamp presses down.

BACK: on the reverse of the reflective face a dark bronze band 8 cm tall runs horizontally across. It exists so that from a distance you can tell which side reflects. The whole back is matte bronze.
```

**변형 — 넘어진 거울**: 바로 다음 턴에 이어서 요청한다.

```javascript
Keep the same mirror but show it fallen flat on a stone floor, reflective face upward. A thin layer of dust has settled across the reflective surface so the reflection is muddied and vague.
```

## A-13. 정령의 일기 — 화면비 4:3

프리앰블의 문자 금지에 대한 예외다. 프롬프트 안에 예외 문장이 들어 있다.

```javascript
A small thin notebook lying open, 20 by 14 cm when opened, resting on a stone plinth. Close overhead three-quarter view.

The cover is faded ivory #E6DCC8, its edges frayed and its corners torn away.

IT IS BADLY DAMAGED. The paper has rotted through into holes in several places, and water has bled across it so that most of the writing is smeared into nothing. Only a few short lines remain readable, and the readable lines should occupy only a small fraction of the visible page - most of the page is ruin.

The surviving writing is not ink. It is written in faint gold light #D4B26A that pulses very slowly. Where the text is smeared, that light has died out and left only a dim stain.

The handwriting is a child's - crooked and uneven, lines wandering off level, letter sizes all different.

Note on lettering: the general rule against written text does not apply to this object. This notebook must carry actual handwriting. Write the visible lines in Korean Hangul, in a child's clumsy hand. If Hangul cannot be rendered cleanly, leave the strokes as illegible handwriting-like marks rather than substituting another alphabet.

The teal glow of nearby stones lies faintly across the paper.
```

## A-14. 공방으로 이어지는 문 — 화면비 9:16

```javascript
A single-leaf door set into a matte ivory stone wall, seen straight on. Door height 2.4 m, width 1.2 m. This is an ordinary door in a short corridor - there is no locking mechanism, no seal, no elaborate apparatus of any kind. One door in keeping with the temple's tone is all it needs to be.

- FRAME: a shallow stone surround 18 cm wide runs around the door, with a plain flat lintel 20 cm thick resting above it. A single brass inlay line 4 cm wide runs around the face of the surround to mark it as a door. That one line is the only ornament.
- LEAF: a dark bronze slab, matte, with a faint vertical grain. Shallow moulding divides it into four panels and there is no other pattern.
- HANDLE: one brass handle at mid height on the right side of the leaf, a vertical bar, worn bright only in the middle where the hand closes on it.
- WEAR: the lowest 30 cm of the leaf is heavily dusted and scuffed, dust has collected in the joint at the bottom of the frame, and verdigris has settled around the hinges.

The door is closed.
```

**변형 — 열린 상태**: 바로 다음 턴에 이어서 요청한다.

```javascript
Keep the same door and frame but show the leaf swung open inward. Beyond it, the darkness of a narrow corridor - no light source visible inside, just depth falling away into dark. Keep the wall, frame and lintel exactly as before.
```

## A-15. 키아트 — 열쇠가 떨어지는 순간 — 화면비 16:9

```javascript
Key art for the moment stage one is completed. A wide view holding the whole cylindrical temple hall. Restraint is the point - do not inflate this moment.

All twenty mirrors on the floor ring have found their angle, and twenty separate beams of light reach inward and upward to the crystal sphere floating at the centre.

The sphere wears a FAINT halo of light in response. The halo reads as a thin shell hovering 20 to 30 cm off the crystal surface, uneven in brightness so that it ripples slowly. It is not an expanding ball of energy blasting outward, and it does not fill the room with light.

The mirrors do not flare or flash in unison. Each is simply sending its own beam, nothing more.

Within that rippling, the metal vine tendril that had been holding the hasp has come loose, and the brass key has slipped free of the loop and is FALLING. The key is caught mid-fall, passing down between the helical strands of the vine column. This falling key is the subject of the picture - compose so the eye goes to it.

The halo is already beginning to subside. Catch the instant where its outer edge has started to thin and fade.

The overall brightness of the room is not much different from normal. Do not push the contrast for drama. This is a quiet, brief event, and if it looks like something enormous just happened, it is wrong.
```

---

# B. 공방

## B-1. 공방 전경 — 화면비 16:9

```javascript
A wide interior view of a single-room domed workshop. Interior diameter 10 m, wall height only 4 m - low and snug, quite unlike the temple. The ceiling is closed and there are no windows at all. Overall exposure is very low. Because there are no windows, not one thread of daylight enters: the only light comes from wall lamps and from objects that glow by themselves.

LEFT WALL - FLOOR-TO-CEILING BOOKCASE. Half the room's circumference is taken up by a bookcase that fills the wall completely, library style. It runs from the floor to the top of the wall at 4 m. Every shelf is packed tight with research volumes and old books, crammed in. There are no glass doors - the spines are fully exposed, and because their heights and thicknesses all differ the top line of each row is ragged. In a few bays books have toppled sideways; a few bays are empty. Dust has piled in a thick line along the top edges of the spines.

On each upright between bays hangs a small luminous lamp, mounted like a sconce. It is the size of a palm, and inside its glass shade a pale teal light #7FD8B0 rises and falls very slowly, like breathing. It is not a flame - it reads as a glowing stone. Seen from a distance these lamps form a row of evenly spaced weak light points along the wall, which lets the eye measure the length of the bookcase.

On the floor in front of the bookcase sits a small round wooden stool with no back, left where it was. 0.36 m across, 0.45 m high, three legs, the seat worn into a shallow dish in the middle. It is turned slightly away from the bookcase rather than facing it square, as if someone had been reading and got up.

RIGHT WALL - MATERIAL SHELVES. Two long wooden shelves hang at differing angles. One holds crystal rods lying flat; the other holds standing brass cylinders with small glass windows. Different coloured light leaks out of the cylinders, making them the brightest point in the whole workshop. A parchment label is fixed to the front edge of the shelf under each item.

CENTRE - WORKBENCH. Slightly right of centre, one heavy wooden workbench stands alone. On the wall beyond it hangs a large monitor panel, and while it is off it reads as nothing but a dark navy sheet of glass.

In a corner near the entrance, a collapsed wooden trestle and a heap of brass parts lie under grey dust, and among them a few discs catch and throw back the surrounding light.
```

## B-2a. 제작대 — 전체 — 화면비 3:2

```javascript
A heavy old workbench standing alone, three-quarter view. 2.4 m wide, 1.8 m deep, 1.0 m high.

Dark brown oak top #3B2A1E, 8 cm thick. Cast iron legs #2A2A2C. Brass fittings #A8823C. The top carries soot marks and old burn scars. Do not add knife cuts or chopping marks - this is not a butcher's block.

On the front apron of the bench, three round buttons 6 cm across with cast iron rims are set in a row. Inactive they are matte black; when active an amber ring lights around the rim. Show them inactive here.

The far half of the top is deliberately empty - no screen, no panel, nothing standing at the back edge.

Across the near half, from left to right, sit a round socket, an upright lever, a V-shaped cradle with clamps, an open cylindrical device lying on its side, and an open leather-bound journal. Keep them clearly separated with visible bench surface between them; they will be described in detail separately.
```

## B-2b. 제작대 상판 배치 — 위에서 본 뷰 — 화면비 4:3

부품이 일곱이라 3/4 각도로는 서로 가린다. 조립 순서를 읽을 수 있게 위에서 본 컷을 따로 뽑는다.

```javascript
A top-down view of the working surface of an old oak workbench, 2.4 m wide by 1.8 m deep, dark brown oak #3B2A1E with soot marks and old burn scars. Brass fittings #A8823C, iron parts #2A2A2C. Laid out left to right along the near half of the top:

1. MATERIAL CANISTER SOCKET: a circular recess 12 cm across. Tick marks engraved around its rim and three brass contact studs in the bottom. This is where a brass cylinder is dropped in. Empty here.

2. LOADING LEVER: immediately right of the socket, a brass lever 30 cm long standing upright. Beside its travel are three engraved notches, and above each notch a small geometric mark - a shape, not a numeral or letter. The grip is worn glossy.

3. CRYSTAL CRADLE AND MIRROR CLAMPS: at the centre, a brass V-groove 30 cm long lies horizontally with a claw on each side that closes inward. At each end of the cradle stands a hinged brass clamp, the two facing one another. The gap between the clamps is 30 cm, the same as the length of the groove. Empty: the inside of the groove is dark and the clamps stand open at 45 degrees.

4. AMPLIFIER REST: to the right, an amplifier device lies on its side with nothing fitted into it. Its body is hinged open toward the loading chamber so the inside is fully visible, and the rectangular chamber is dark brown and empty. What goes in there must be readable from the shape alone - the chamber floor carries a seating groove exactly as long as one crystal rod plus a mirror at each end.

5. RESEARCH JOURNAL: in the right corner, a leather-bound notebook lying open.

Keep bench surface visible between all five so nothing overlaps. The far half of the top is empty.
```

## B-4a. 모니터 — 꺼진 상태 — 화면비 16:9

이 한 장을 먼저 확정한다. 이어지는 여섯 턴이 전부 이 확정본을 기준으로 화면만 바꾸므로, 여섯 장의 틀과 황동 테가 어긋나지 않는다.

```javascript
A large glass panel hanging on the curved wall of a dim workshop, seen straight on. 3.8 m wide, 2.3 m high, bordered by a brass frame 8 cm wide, aged and darkened with verdigris in its recesses.

The panel is OFF: deep navy #141C2E matte glass. Nothing is displayed. Engraving on the rear face of the glass shows through only very faintly as a ghost of lines - not readable, just a suggestion that something is etched back there.

The workshop around it is dim. A little of the teal wall-lamp light catches the brass frame.
```

## B-4b~g. 화면 상태 여섯

여섯 상태가 서로 한눈에 구별되어야 퍼즐이 성립한다. B-4a 이미지를 첨부하고 아래를 그대로 요청한다. 공통 지시를 먼저 한 번 붙인다.

```javascript
Keep the panel, the brass frame and the surrounding workshop exactly as in the attached image. Only turn the display on. The display is drawn as glowing white line-work #E8F0FF following the engraving on the rear face of the glass, as if a paper technical drawing had come alive as light. It must NOT look like a hologram or a digital screen.

Layout of the display: the left two thirds is a cross-section of a device - a crystal rod lying horizontally, one mirror standing at each end facing inward, and a few small pebbles floating above the rod. The right one third is a vertical cylindrical gauge 1.4 m tall with a red horizontal threshold line drawn one third of the way down from the top; inside the gauge, small white dots rise from the bottom one at a time and stack up (discrete dots collecting, never a liquid filling). Across the bottom runs a band 30 cm tall carrying the result readout.
```

**하나. 대기**

```javascript
State: idle. The rod and mirrors are in place but nothing has been engaged. The cross-section is drawn in white outline only, with no light inside it. The gauge is empty and only the red line shows, dimly. The bottom band is dark.
```

**둘. 색 불일치**

```javascript
State: colour mismatch. The colour of the pebbles and the colour of the crystal rod disagree. Light leaves the pebbles, strikes the surface of the rod, and is NOT swallowed - it bounces off and scatters away. The interior of the rod takes no colour at all and remains only a transparent outline. Not one dot has risen in the gauge. The single idea the picture must carry is: the crystal will not drink this light. The bottom band is dark.
```

**셋. 갇힘**

```javascript
State: trapped. The colour matches and both end mirrors are fully opaque. The interior of the rod glows brightly in its own colour, and layered arrows show light travelling back and forth between the two mirrors many times over. But not a single beam leaves the device - there is no output anywhere. The rod alone is bright and everything around it stays dark. The gauge is filled all the way to the top. The idea: it only gets brighter inside and cannot get out.
```

**넷. 형광 — 문턱 미달**

```javascript
State: fluorescence, below threshold. The colour matches and there is an opening, but the intensity fell short of the red line. The interior of the rod glows in its own colour and that light spreads out EVENLY IN ALL DIRECTIONS - a spherical diffusion, not a cone, with a soft blurred edge. There is no beam and no end point; nothing in the image may suggest a direction. It looks like a fog lamp with a large soft halo. In the gauge the dots have stopped JUST BELOW the red line and tremble finely there. Pretty but powerless.
```

**다섯. 발진 — 성공**

```javascript
State: lasing, success. ONE single beam leaves the crystal in a straight line. Its width is constant along its whole length and its edges fall away sharply. The core is saturated almost to white, and the beam runs off the edge of the display so its end is not visible. Nearby objects in the diagram carry real bounced light of that colour. In the gauge the dots have crossed the red line and hold there steadily, and the line itself is lit amber. The bottom band is bright amber.
```

**여섯. 열 파손 — 과함**

```javascript
State: thermal failure, overdriven. The intensity was pushed too far. The crystal has gone from its own colour through white and is now glowing ORANGE with heat. Hairline cracks spread across its surface like a spiderweb and the insides of the cracks glow bright. It has just split into three pieces, and out of the splits the light escapes NOT as a beam but billowing upward like smoke, dispersing. The mirrors at both ends have been knocked slightly out of alignment by the shock. In the gauge the dots have overrun the top and spill out beyond it, scattering, and the whole gauge has gone red. The bottom band is red. One glance must say: harder is not better.
```

## B-5a. 재료 선반 — 결정 막대 — 화면비 16:9

라벨 문안은 ver4의 재료 이름·설명을 그대로 넣는다. 아래 프롬프트의 여섯 줄을 실제 이름으로 바꿔 쓴다.

```javascript
A long wooden shelf mounted on a curved wall, seen straight on. 3.8 m long, 0.45 m deep. Dark oak #4A3826, plank 4 cm thick, carried from below by two triangular brackets. The top of the plank is at 1.1 m; behind it a backboard rises from 0.8 m to 2.0 m.

Centred high on the backboard hangs a brass nameplate 40 cm wide and 12 cm tall, its engraved lettering glowing very faintly.

Six crystal rods lie flat on the plank, evenly spaced 0.63 m apart. Each rod is about 22 cm long (the largest 28 cm), translucent, each a different colour, with light bleeding faintly from inside.

LABELS - and note that the general rule against written text does not apply to these. Under each item, on the front face of the plank, is fixed a parchment label that MUST be legibly readable. Each label is 22 cm wide by 9 cm tall, faded parchment #E8DCC0, edges frayed and slightly buckled, pinned on with two tacks. Each label carries exactly two lines: a bold name on the upper line with a cap height of 2.2 cm, and one line of description below it at 1.4 cm. Never three lines.

Write the labels in Korean Hangul. Left to right they read:
1. name / one-line description
2. name / one-line description
3. name / one-line description
4. name / one-line description
5. name / one-line description
6. name / one-line description

If Hangul cannot be rendered cleanly, keep the two-line block and the exact label proportions but leave the strokes as neat illegible marks rather than substituting another alphabet.
```

## B-5b. 재료 선반 — 황동 실린더 — 화면비 16:9

```javascript
The same shelf as before, in the same style, but holding the other set of materials.

Six brass cylinders stand upright on the plank, evenly spaced 0.63 m apart. Each cylinder is about 20 cm tall with a small glass window in its side, and a different coloured light leaks out through each window - these are the brightest objects in the workshop. Aged brass #A8823C, darkened, verdigris in the recesses.

Everything else is unchanged: dark oak plank 3.8 m long on two triangular brackets, backboard behind, brass nameplate centred high on the backboard, and a two-line parchment label 22 by 9 cm pinned under each cylinder, legibly readable, bold name above at 2.2 cm cap height and one line of description below at 1.4 cm. Write the labels in Korean Hangul.
```

## **B-6. 재료 선반 벽 (전경)**

```python
A wide view of one curved wall inside a small domed workshop, seen from the middle of the room at standing eye height (1.6 m). The room is 10 m across with 4 m walls of pale sandstone block (#C9B896), rough surfaced with shallow joints. There are no windows. Overall illumination is very low - deep shadow, the ceiling lost in darkness.

THE WALL IS ONLY HALF FILLED. Two long wooden shelves hang low on the curved wall. Their planks sit at 1.1 m and their backboards end at 2.0 m. Above that line the sandstone rises bare and empty all the way to the 4 m wall top, swallowed by shadow. This emptiness above is important - it is the opposite of the facing wall, which is packed floor to ceiling with bookshelves.

THE TWO SHELVES SIT AT DIFFERENT ANGLES. Each straight plank is a chord across the curved wall, 3.8 m long and 0.45 m deep, spanning roughly 45 degrees of the curve. They are not aligned with each other, so from this viewpoint one is seen nearly face on and the other turns away into perspective. Dark oak (#4A3826), plank 4 cm thick, each carried from below by two triangular brackets. A backboard stands behind each plank from 0.8 m to 2.0 m. Between the two shelves a stretch of bare wall is left, with a single small wall lamp on it giving weak amber light (#FFB35C) over about a 2.5 m radius.

BRIGHTNESS ASYMMETRY IS THE POINT OF THIS SHOT. On the nearer shelf lie six crystal rods, about 22 cm each, laid flat and evenly spaced 0.63 m apart. They do not glow. They only catch the amber wall lamp from the side, so this shelf reads dark - dark wood, dark objects. On the farther shelf stand six upright brass cylinders (#A8823C, darkened, verdigris in the recesses), about 20 cm tall, each with a small glass window in its side. Six different coloured lights bleed out of those windows - green, blue, violet, orange, white, dim grey-green. These six points are THE BRIGHTEST THING IN THE ROOM and the eye goes to them first. They cast small coloured pools on the plank and faint coloured light onto the sandstone behind.

Centred high on each backboard hangs a brass nameplate, 40 cm wide and 12 cm tall, its engraved lettering glowing very faintly.

Under every object, on the front face of each plank, is pinned a small parchment label (#E8DCC0), 22 cm wide by 9 cm tall, edges frayed. At this viewing distance the lettering is NOT readable and must not be attempted - render each label as a pale rectangle with faint indistinct strokes. Twelve of them, six per shelf at even spacing, so they read as two rhythmic rows of pale marks running along the wall. Do not write legible text anywhere in this image.

AGE AND DUST. A thin film of dust on the plank tops, wiped clean only in the spots where objects have been picked up and set down, exposing the oak grain there. Dust left undisturbed in the shadow behind the backboards and beneath the brackets. At least 1.2 m of clear floor in front of the shelves.

Style: stylized hand-painted game concept art for VR, not photoreal. Simple readable silhouettes, forms slightly exaggerated and solid, all surfaces matte with faint brush texture. Warm ivory and brass dominate; the coloured cylinder lights are the only saturated colour. Dim but never black - the sandstone must still read as pale warm stone in shadow, never grey or muddy. No cyberpunk or sci-fi elements, no neon glow, no human figures, no religious symbols.
```

## B-11. 증폭 장치 — 빈 상태 — 화면비 16:9

```javascript
A cylindrical hand-held device lying on the top of a wooden workbench, seen at a three-quarter angle. 60 cm long, 12 cm at its widest. Brass #A8823C and cast iron #2A2A2C.

A vertical viewing window 20 cm long and 4 cm wide is cut into the middle of the body. Below hangs a leather-wrapped grip with a trigger. The object must read as heavy enough to need two hands to hold up. Old engraving and tick marks are cut into the surface and soot has settled in patches.

THE FRONT APERTURE MUST BE LARGE. The rear end is closed. The front end carries a circular opening 9 cm across with a thin sheet of glass (a mirror) visible inside it. Since the body is only 12 cm at its widest, almost the entire front face is that opening and only a brass ring 1.5 cm wide remains as its rim. Do not draw a narrow muzzle - a narrow one makes this read as a weapon, which is the opposite of what it is.

THIS IS THE EMPTY STATE: the body is hinged open, exposing the loading chamber, and the chamber is empty and dark. No light anywhere in the device. The viewing window shows only the bare inside of the chamber.
```

**변형 — 장전 상태**: 바로 다음 턴에 이어서 요청한다.

```javascript
Keep the same device but show it loaded and closed. The body is shut, and through the viewing window a crystal rod and several small pebbles are visible inside, glowing green #5FD98A and pulsing slowly. Light has gathered just inside the 9 cm front aperture, filling it evenly and softly without yet leaving the device. Keep the aperture the same large size.
```

## B-12. 벽책장 — 화면비 3:2

```javascript
A library-style bookcase filling an entire wall of a domed workshop, seen straight on. There are no glass doors.

Height 4 m, reaching the top of the wall, and it runs along half the room's circumference so the frame should read as a long wall of books. Dark oak #4A3826. Vertical uprights divide it into bays at regular intervals and five shelf levels run within each bay. A shallow carved ornamental band runs along the very top.

Every bay is packed tight with research volumes and old books. Spine colours vary - deep brown, ink black, faded russet - and their heights and thicknesses all differ so the top line of each row is ragged. In a few bays the books have toppled sideways; a few bays are empty and dark. Dust has piled in a line along the top edges of the spines. No readable titles on the spines - suggest lettering as marks only.

On each upright between bays hangs a luminous lamp mounted like a sconce: a brass shade 12 cm wide and 18 cm tall with glass fitted into it, and inside, a pale teal light rising and falling very slowly like breathing. It is the light of a stone, not a flame, so it does not flicker and it casts no sharp shadows.
```

## B-13. 원형 목재 의자 — 화면비 1:1

```javascript
A small round wooden stool alone on a neutral grey background, three-quarter view. 0.36 m across, 0.45 m high. It has no back.

The seat is a disc cut from a log, 5 cm thick, its edge rounded off by wear. The centre is worn into a shallow dish, showing it has been sat on for a long time. Three legs, splayed slightly outward where they are socketed in. Each leg is about 4 cm thick and tapers toward the floor.

Dark oak. Only the seat is polished by the grease of use; everything else is dry matte wood with dust in the grain.
```

---

# C. 연출

## C-3. 각성 — 네 단계

게임의 마지막이다. 3번 대화에서 네 턴을 연속으로 진행한다. 대화를 열 때 A-1과 B-11 이미지 두 장을 첨부하고(서로 다른 대화에서 나왔기 때문이다), 그다음부터는 그냥 이어서 붙여넣는다. 네 프롬프트가 모두 "Same room, same viewpoint"로 시작하므로 방의 형태가 흔들리지 않는다. 모두 화면비 16:9.

**하나. 증폭 빛**

```javascript
Inside the cylindrical temple hall, seen from behind and slightly beside the player, first-person adjacent. The player's two hands hold up a brass cylindrical device 60 cm long, and light is leaving its front aperture and reaching the crystal sphere floating at the centre of the room.

Because that aperture is 9 cm across on a body only 12 cm wide, the beam is THICK and SOFT - a broad, gentle column of light roughly as wide as the aperture, holding its width almost all the way to the sphere with a soft edge. This is light being poured in, not light being fired. Nothing about it may read as a weapon: no thin lance, no sharp bolt, no impact flash where it lands.

The room is otherwise as before - dim, dusty, twenty mirrors on the floor ring, the vine column holding the sphere.
```

**둘. 보석이 커진다**

```javascript
Same room, same viewpoint. The gemstone inside the cradle has begun to shine brightly, and that light is GROWING until it is as large as the cradle itself. It fills the interior of the sphere completely and bleeds out through the crystal facets, so the whole sphere becomes one bright mass and its faceted edges are almost lost inside the glow.

The room brightens with that light and the walls and mirrors are clearly lit by it - but do not blow the walls out to white. The ivory stone must still read as ivory. The player's hands and the amplifier are silhouetted against the glow.
```

**셋. 사그라든다**

```javascript
Same room, same viewpoint. The enlarged light is slowly diminishing and settling. It does not snap off - it thins the way a held breath goes out, the glow retreating back toward the centre of the sphere with its edges going soft and translucent again. The crystal facets are becoming visible once more through the fading light. The room is returning to its dim state and the shadows are creeping back in from the walls.
```

**넷. 뚜껑이 열려 있다**

```javascript
Same room, closer on the cradle now. The light has cleared, and the lid of the cradle is ALREADY OPEN - the circular lid 1.1 m across on the top of the 3.4 m sphere has been thrown back and stands hinged upward.

Inside sits a small, cute spirit in HUMAN FORM, newly awake. It is a soft, rounded, gentle figure made of light, small enough to sit comfortably within the sphere, glowing warm amber. It is friendly and childlike - not solemn, not grand, not menacing.

Note on the rule: the general ban on carved human figures applies to architecture and ornament only. The spirit itself is the ending of the story and is the one exception. It was a pure crystal while it slept; it has taken this form on waking.

The room around it is back to its ordinary dim state, with the vine column, the mirrors and the drifting dust unchanged.
```

---

# 실패했을 때

| 증상                    | 대처                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| 사진처럼 나온다              | 프리앰블 첫 문단만 다시 강조해 앞에 한 번 더 붙인다. "Hand-painted, visible brushwork, matte, not a render."                  |
| 녹청이 넓게 퍼져 화면이 청록으로 뜬다 | "Verdigris only inside recesses. Warm ivory and brass must dominate." 한 문장을 맨 뒤에 다시 붙인다                  |
| 어두워서 재질이 안 보인다        | "Raise the exposure. The stone must still read as ivory #EDE6D6 even in shadow."                         |
| 지름 비율이 어긋난다(A-1·A-2)  | 비율대로 그린 러프를 참조 이미지로 첨부하고 "Match the proportions in the attached diagram exactly."를 붙인다. 말로 설득하는 것보다 확실하다 |
| 라벨 한글이 깨진다            | 프롬프트의 예외 문단대로 글자 대신 흔적만 남기고, 실제 글자는 유니티에서 텍스처로 얹는다                                                       |
| 정령이 무섭거나 어른스럽게 나온다    | "small, round, soft, childlike, friendly"를 반복하고 "no face detail, no adult proportions"를 덧붙인다             |
| 물건이 새것처럼 깨끗하다         | "Add dust, tarnish, chipped edges. Polish only where hands touch."                                       |

# 항목 목록

메인 프롬프트 31개, 편집으로 만드는 변형 6개다.

| 장 | 메인                                                                                             | 변형(편집)                                            |
| - | ---------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| A | A-1, A-2, A-3, A-4, A-5, A-6a, A-6b, A-7a, A-7b, A-9, A-10, A-11, A-12, A-13, A-14, A-15 (16개) | A-10 빈 받침, A-11 빈 원반, A-12 넘어진 거울, A-14 열린 문 (4개) |
| B | B-1, B-2a, B-2b, B-4a, B-4b~g(6개), B-5a, B-5b, B-11, B-12, B-13 (15개... B-4 여섯 상태 포함)          | B-11 장전 상태 (1개)                                   |
| C | C-3 네 단계 (4개)                                                                                  | —                                                 |

**우선순위.** 시간이 없으면 이 순서로 뽑는다.

1. A-1 (톤 기준, 반드시 먼저)
2. A-7a, A-4 (요람과 기둥 — 모델링 난도가 가장 높다)
3. B-4b~g (여섯 상태 — 퍼즐 판정이 여기 달려 있다)
4. A-11, A-12 (거울 계열 — 20세트가 이 하나에서 복제된다)
5. 나머지
<!-- /notion-sync:body -->
