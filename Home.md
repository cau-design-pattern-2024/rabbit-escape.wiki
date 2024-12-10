# Welcome to the rabbit-escape wiki!

# Behaviours
## Token 계열
Token을 World에 추가하며, 토끼가 Token을 주울 경우 발동
- Digging: 하단에 일자로 구멍을 뚫음 (1회성)
- Bashing: 전방에 일자로 구멍을 뚫음 (1회성)
- Blocking: 정지되어, 벽으로 동작
- Bridging: 전방 및 상단에 공간이 있다면 경사로를 생성 (1회성)
- Climbing: 벽을 만나면, 충돌하기 전까지 등반
- Exploding: 현재 남아있는 모든 토끼를 폭발 (토큰이 맵에 나오진 않으나, 토큰 판정)
- Brollychuting: 낙하산을 타고 천천히 낙하

## 일반 계열
- Walking: 토끼의 Idle 상태, 좌우로 걸어다니는 상태
- Falling: 일정 칸수 (토끼 4칸, Rabbot 5칸) 이상에서 떨어지면 사망
- Burning: 불에 닿는다면 사망
- Drowning: 물에 머리가 들어가 있다면 사망

## Rabbot 계열
- RabbotWait: Rabbot의 Idle 상태, 좌우로 걸어다니는 상태
- RabbotCrash: Rabbot과 토끼가 만나면, Rabbot이 폭발하며 토끼가 사망

## 그 외
- OutOfBounds: 맵 범위를 벗어날 경우 사망
- Exiting: 토끼가 도착점에 도달

## 함수 (메소드)
- behave: 토끼를 이동시킴
- checkTriggered: 토끼의 상황에 따라 현재 Behavior가 동작할지 안할지 여부 설정


# BehaviourTools
- Token 줍기, 토끼 Falling/Climbing/Bashing 여부 확인, 근처 블록 존재 확인, 지상에 있는지 여부 확인, 벽/경사면 및 Bridge 확인, ...
- 말 그대로 "Behavior"와 관련되었으며, Subclass 처리에 좀 더 특화되어있다고 느낌


# Token
- step: 중력의 영향을 받아, 토큰이 공중에 있다면 지상으로 1칸씩 낙하


# Rabbit
- 토끼의 Behaviours는 개인적으로 State Pattern과 유사한 느낌
- Behaviours 설정: calcNewState() func, behavioursTriggerOrder에 들어간 기준 위에서 아래로 우선 순위로 추정


# World
- 현재 레벨 그 자체의 정보, 현재 레벨의 월드
- 크기, 블록 리스트, 토끼 리스트, 토큰/물/불 등 기타 Things 리스트
- 이름, 설명, 제작자, 힌트 및 해결법, 토끼 마릿수 및 구해야 하는 마릿수, 나오는 딜레이, 음악, 현재 토끼 전체 상황 (구한 횟수, 죽은 횟수, 아직 소환되지 않은 마릿수 등), 일시중지 여부
- step: 다음 프레임으로 진행. 현재 월드 내 모든 Things(블록, 토끼 등 모든 것들)가 다음 프레임의 행동을 실행.
- 그 외에 getBlock, getToken, getThing 등 획득 계열, completionState, setPaused, numRabbitsOut 등 레벨 관리 계열, recalculateWaterRegions, getWaterContents 등 물 관리 계열이 존재


# 기타
- 토끼의 상태는 "이동 (moving)", "경사로 위 (onSlope)", "경사로 아래 (slopeBelow)", "낙하 (falling)" 상태로 구분되는 듯