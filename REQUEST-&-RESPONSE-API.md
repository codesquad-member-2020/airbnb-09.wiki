
1. 최초 데이터 (GET)

    request
    ```
    /api/listing
    ```
    
    response
    > 가격정보 미포함
    ```
    [
        {
            "id": 11,
            "name": "Charming house",
            "country": "미국",
            "rating": 4.9,
            "isSuperHost": true,
            "thumbnails": [
                "http://",
                "http://",
                "http://",
                "http://",
            ],
            "oneNightRate": { // 1박 가격
                "original": "50,000",
                "selling": "34,000"
            }
        }
    ]
    ```

---

2. 필터링 (GET)

    * 날짜 필터링이 없는 경우, response에서 요금에 대한 정보는 없음
    * 최저가, 최고가 필터링은 1박 selling 가격 기준으로 한다.
    
    request
    ```
    /api/listing/search?checkin=2020-05-21&checkout=2020-05-23&adults=1&children=1&infants=1&priceMin=22599&priceMax=104727    
    ```

    response
    > 가격정보 포함 (1박 가격 & 각종 추가요금 & 수수료 다 더한 총가격)
    
    ```
    [
        {
            "id": 11,
            "name": "Charming house",
            "country": "미국",
            "rating": 4.9,
            "isSuperHost": true,
            "thumbnails": [
                "http://",
                "http://",
                "http://",
                "http://",
            ],
            "oneNightRate": { // 1박 가격
                "original": "50,000",
                "selling": "34,000"
            },
            "nights": 4, // 총 숙박일수
            "prices": { // 숙박 기간을 계산한 비용
                "accomdationRate": "124,000", // (1박 * 총 숙박일수)
                "cleaningFee": "6,600",
                "serviceFee": "13,500",
                "totalPrice": "144,100", // 총합
            }
        }
    ]
    ```

---

3. 숙소 예약 (POST)

    request
    ```
    /api/booking
   
   {
      "id": 123,
      "checkIn": "2020-05-21",
      "checkOut": "2020-05-23",
      "adults": 1,
      "children": 1,
      "infants": 1,
   }
   ```

    response
   ```
   {
       "result" : true,
   }
   ```
