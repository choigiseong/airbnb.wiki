## 기능 구현
- [x] 주 단위 할인은 이용 기간이 일주일을 넘어가면 총 금액의 4%씩 할인을 한다.
- [x] 날짜 범위 안에 예약 가능한 곳만 보여준다.

## 새로운 기능
- [ ] 스웨거 사용
- [x] 도커를 같이 실행 시키기 (스크립트 작성)
- [x] git 터미널만 사용

## db 설계
![image](https://user-images.githubusercontent.com/60220562/120921846-baa16980-c700-11eb-8269-e43689ed7942.png)


## 수정 사항
- 1. price -> prices
- 4. city ->cities url로 변경, json도 변경
- 3.  image -> images
- 2,3. price_for_data ->price_per_date
-  방 리스트에서 총액을 준다. ![image](https://user-images.githubusercontent.com/60220562/119266353-6fc62300-bc25-11eb-85d1-74ead85d7dc7.png) 
```json
"rooms" : [
    {
        ~~~~,
        "total_price" : 1905600
    }
]
```
- 예약이 이미 되어 있는 날짜를 준다. ![image](https://user-images.githubusercontent.com/60220562/119266451-e105d600-bc25-11eb-9186-0a6c5c906d8e.png)  ![image](https://user-images.githubusercontent.com/60220562/119266515-13afce80-bc26-11eb-8d77-36dea53478ae.png)  
```json
{
    ~~~~,
    "reservation" : [
        {
            "check_in" : "2021-04-02",
            "check_out" : "2021-04-05",
        },
        {
            "check_in" : "2021-04-02",
            "check_out" : "2021-04-05",
        }
    ]
}
```
