[🏠 Home](Home) › [📑 Wiki](Wiki) › [📃 QA](QA) › **📃 \[1차 QA\] 정채원**

# 📃 [1차 QA] 정채원

# 중앙 홀 - 튜토리얼

- `버그`
    - 중앙홀에서 게이트(빛으로 추정)로 입장하려고 할 때, ‘통과 거부’가 된 후 캐릭터가 끼여서 이동이 안됨.

        ![image.png](assets/87ce5ed13f31255d.png)

---

# 물의 방

---

# 빛의 방

- 텍스처 수정
    - 맵에 있는 기둥(Pilaster_N)을 1/3개로 줄임. 그리고 해당 Pilaster 프리팹을 “Assets/Toby Fredson/Classic Columns/Prefabs/ClassicColumnC2.prefab” 으로 교체
    - 맵의 벽 텍스처를 대리석 질감(Assets/Stylized Rock Pack - 8 styles, 3 shapes, LODs, PBR/Textures/plate_textures/tex_blank/plate_blank_BaseColor.png) 으로 입힘 → 근데 그냥 입히니까 너무 반복적인 패턴이 두드러져서 자연스럽게 입힐 수 있는 방법을 찾아야 함.
    - 거울 받침대는 아래의 두 에셋을 사용
        - 거울 받침대 기둥: Assets/Toby Fredson/Classic Columns/Prefabs/ClassicColumnBrokenE4.prefab
        - 거울 받침대의 기둥 받침대: Assets/Toby Fredson/Classic Columns/Prefabs/ClassicColumnPartsD2.prefab
    - 거울
        - 메탈 표면:
- 효과음을 추가해야 함.
    - 물건을 집었을 때
    - 거울을 선반에 장착했을 때
    - 거울을 회전할 때
    - 거울의 각도를 제대로 맞췄을 때
    - 거울을 그냥 떨어트렸을 때 → 다른 물체와 충돌하는 소리
    - 연구소 문이 열리는 소리
    - 재료를 그냥 떨어트렸을 때 → 다른 물체와 충돌하는 소리
    - 재료를 장치에 끼웠을 때
    -
- 시네마 영상을 추가
    - 첫번째 퍼즐을 다 풀고난 후:
        1. 플레이어가 빛의 정령(맵 중앙 위치, 요람의 중앙에 있는 보석)을 바라도록 시야가 이동함.
        2. 힌트 NPC 대사: (빛이 빛나고 있어 (생략))
        3. 빛의 정령(보석 상태)이 서서히 발광하다가(효과음: 웅-하는 소리가 점점 고조됨), 다시 도로 어두워짐.(효과음: 웅-하는 소리가 다시 잦아듦)
        4. 힌트 NPC 대사: (빛이 모자란가봐 (생략))
        5. 플레이어가 연구소의 문을 바라보도록 시야가 이동함. 플레이어의 시야가 목적지까지 이동되면, 연구소의 문이 열림. (효과음: 문이 열리는 소리)
        6. 힌트 NPC 대사: (빛을 증폭해야 해(생략))
    - 두번째 퍼즐을 다 풀고난 후:

---

# 불의 방

---

# 중앙 홀 - 마지막 퀴즈

## 📂 하위 문서 1건

- [1차 수정](1차-수정)
