### FE 기획서 분석
[마일즈스톤 정리](https://github.com/ChoiGiSung/airbnb/milestones?direction=desc&sort=title&state=open)


***

### 재사용 컴포넌트
- 모달창 (하얀배경)  
- 달력컴포넌트  
![](https://i.imgur.com/fmvrW1p.png)  
- 인원조정 컴포넌트   
![](https://i.imgur.com/PErOQEq.png)  
- 숙소리스트 컴포넌트  
![](https://i.imgur.com/cySBpKo.png)  
- 검색바 컴포넌트  
![](https://i.imgur.com/gLEmoxl.png)  
- 예약하기/ 취소하기  
![](https://i.imgur.com/tmyLzwf.png)

***

### 재사용 커스텀 훅
- useXbtn
  - [x] 값이 입력된 후엔 X표시가 생성된다.
  - [x] X가 클릭되면 값 초기화
- useModalCtrl
  - [x] 검색창 클릭 시 모달 토글
  - [x] 열려있는 모달 외 영역을 누르면 모달이 닫힌다
- useAxios
  - [x] 로딩처리
  - [x] 에러처리

***


### 공부 및 적용할 것
- [하는 중] useCallback
- [하는 중] useMemo
- [하는 중] React.memo
- [X] recoil
- [X] [chakra](https://chakra-ui.com/docs/form/button) 일부 Atomic단위 컴포넌트에 적용해보기 -> [materialUI](https://material-ui.com/)사용
- [X] 타입스크립트  : 고통받는 중 🤮
- [ ] 타입스크립트 제네릭

***

### 공부 및 참고 사이트(정독하기)

[타입스크립트:벨로퍼트](https://velog.io/@velopert/create-typescript-react-component)  
[타입스크립트:children](https://fettblog.eu/typescript-react/children/)

***

## PR history
[1회차: 0527](https://github.com/codesquad-members-2021/airbnb/pull/44)