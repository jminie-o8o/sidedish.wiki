# API 설계

## Swagger 주소
[Swagger API 명세서](http://3.38.224.138:8080/swagger-ui/index.html#/)

## 카테고리 목록 조회

### GET /categories

#### 💡 요청

없음

#### 📄 응답
```json
[
    {
        "categoryId": 1,
        "categoryName": "메인요리"
    },
    {
        "categoryId": 2,
        "categoryName": "국물요리"
    },
    {
        "categoryId": 3,
        "categoryName": "밑반찬"
    }
]
```

## 상품 목록 조회

### GET /products?categoryId={categoryId}

#### 💡 요청

없음

#### 📄 응답
```json
{
    "count": 3,
    "products": [
        {
            "productId": 1,
            "productName": "오리주물럭",
            "imageURL": "~~~",
            "description": "맛 좋은 오리주물럭입니다.",
            "price": 30000,
            "discountPrice": 24000,
            "discountName": "런칭 특가"
        },
        {
            "productId": 2,
            "productName": "소갈비찜",
            "imageURL": "~~~",
            "description": "촉촉하게 밴 양념이 일품인 소갈비찜입니다.",
            "price": 35000,
            "discountPrice": 28000,
            "discountName": "null"
        },
        {
            "productId": 3,
            "productName": "꼬막비빔밥",
            "imageURL": "~~~",
            "description": "매콤하게 입맛을 돋우는 꼬막비빔밥입니다.",
            "price": 15000,
            "discountPrice": 13500,
            "discountName": "이벤트 특가"
        }
    ]
}
```

## 상품 상세 조회

### GET /products/{productId}

#### 💡 요청

productId = 1  
  
#### 📄 응답
```json
{  
    "productId": 1,  
    "productName": "오리주물럭",  
    "description": "맛 좋은 오리주물럭입니다.",  
    "representImages": [  
        {  
            "imageId": 1,  
            "imageURL": "~~~",  
            "representYn": true,  
            "sequence": 1
        }
    ],
    "detailImages": [  
        {  
            "imageId": 4,  
            "imageURL": "~~~",  
            "representYn": false,  
            "sequence": 1  
        },  
        {  
            "imageId": 5,  
            "imageURL": "~~~",  
            "representYn": false,  
            "sequence": 2  
        },  
        {  
            "imageId": 6,  
            "imageURL": "~~~",  
            "representYn": false,  
            "sequence": 3  
        }
    ],
    "price": 30000,  
    "discountPrice": 24000,  
    "stockQuantity": 3,  
    "eventInfo": "런칭 특가"  
}  
```

## 주문하기

### POST /orders

#### 💡 요청

```json
{  
    "productId": 1,  
    "userId": "honux",  
    "quantity": 3,  
    "price": 60000  
}  
```  

#### 📄  응답

##### 성공 - 204 created

- 없음

##### 실패 - 400 bad request

- errorResponse에 담아서 보낸다

```json
{
    "errorMessage": "재고 수량이 부족합니다."
}  
```