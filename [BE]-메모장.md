## 기능 구현
- 주 단위 할인은 이용 기간이 일주일을 넘어가면 총 금액의 4%씩 할인을 한다.
- 날짜 범위 안에 예약 가능한 곳만 보여준다.

## 새로운 기능
- 스웨거 사용
- 도커를 같이 실행 시키기 (스크립트 작성)
- git 터미널만 사용

## 수정 사항
- price_for_date -> price_per_date
- 언더 바에서 하이픈으로 변경 _ -> -
- search 시 price얻는 url  (search?check_in) -> (search/price?check-in) 
- 예약 취소 url {{url}}/rooms/{{room_id}} -> {{url}}/rooms/{{room_id}}/reservations
- review와 start 추가
- additional_cost 추가
- host를 host로 한번 더 감싸기