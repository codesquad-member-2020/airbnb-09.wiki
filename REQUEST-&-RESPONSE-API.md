
1. 최초 데이터 (GET)

    * 페이징
        * limit : 결과 갯수
        * offset : 조회 시작 값 
        * limit과 offset을 지정하지 않으면 기본적으로 limit=30, offset=0 값으로 처리

    request
    ```
    {url}/api/listing?limit=30&offset=20
    ```
    
    response
    > 가격정보 미포함
    ```
    [
      {
        "id": 21,
        "name": "Cozy room in a charming villa.",
        "country": "United States",
        "rating": 5.0,
        "thumbnails": [
          "https://a2.muscache.com/im/pictures/2ab5ae0c-870d-4d23-b50a-ce07d087ef5f.jpg?aki_policy=x_large",
          "https://a0.muscache.com/im/pictures/46108641/4d455757_original.jpg?aki_policy=x_large",
          "https://a2.muscache.com/im/pictures/3535194d-e069-457b-836a-14dbe9d72faa.jpg?aki_policy=x_large",
          "https://a2.muscache.com/im/pictures/57324c7b-fda9-4789-860e-a9953dab668c.jpg?aki_policy=x_large",
          "https://a0.muscache.com/im/pictures/70750214/4bca6029_original.jpg?aki_policy=x_large",
          "https://a0.muscache.com/im/pictures/76107274/473c3401_original.jpg?aki_policy=x_large"
        ],
          "nights": 0,
          "superHost": true
          },
         {...}, {...}
    ]
    ```

---

2. 필터링 (GET)

    * 날짜 필터링이 없는 경우, response에서 요금에 대한 정보는 없음
    * 최저가, 최고가 필터링은 1박 selling 가격 기준으로 한다.
    * limit, offset 으로 페이징 처리
    
    request
    ```
    {url}/api/listing/search?checkin=2020-05-21&checkout=2020-05-23&adults=1&children=1&infants=1&priceMin=22599&priceMax=104727&limit=30&offset=20  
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
3. 가격 그래프 (GET)
    
    * 필터링 요청 경로에서 `/price`만 추가
    * checkin, checkout 파라미터가 없으면 조회되지 않음

    request
    ```
    {url}/api/listing/search/price?checkin=2020-05-21&checkout=2020-05-23&adults=1&children=1&infants=1&priceMin=22599&priceMax=104727   
    ```

    response
    ```
    {
      "priceInterval": 10000,
      "average": 40308.375,
      "max": 48020,
      "min": 24868,
      "counts": [
        0,
        0,
        1,
        1,
        6,
        0,
        0,
        0,
        ...,
        0,
        0
      ]
    }
    ```

---
4. 숙소 예약 (POST)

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
