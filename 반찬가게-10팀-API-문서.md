# 반찬가게 10팀 API 문서
## URL
* 서버: http://13.125.179.178
## 밥찬들 전체 모아보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/all```
* METHOD: GET

### RESPONSE BODY

* ```main```, ```soup```, ```side``` 의 전체 자료를 볼 수 있습니다.
* 기존 API와 비교하여 다음의 차이가 있습니다.
	* ```n_price```와 ```s_price```는 모두 String으로 반환되며, 모두 ```X,XXX원``` 형태로 반환됩니다.
	* ```n_price```는 null값이 올 수 있습니다. 하지만, ```s_price```는 모든 경우에 String 값이 반환됩니다. (즉, null이 반환되지 않습니다)
	* ```menu_id```는 든든한반찬, 국물요리, 밑반찬을 구분하는 아이디입니다. 든든한반찬은 ```1```이고, 국물요리가 ```2```이며, 밑반찬은 ```3```입니다.
	* ```detail_hash``` 대신 ```id```를 사용하며 int 형태로 auto_increment 됨을 참고해주세요.
	* ```badges```는 존재하지 않는 경우 빈 Array로 출력됩니다 (```[]```)
```
{
    "statusCode": 200,
    "body": [
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
            "alt": "[미노리키친] 규동 250g",
            "title": "[미노리키친] 규동 250g",
            "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
            "n_price": "6,500원",
            "s_price": "7,000원",
            "id": 1,
            "menu_id": 1,
            "badges": [
                {
                    "color": "#D1B3F5",
                    "name": "이벤트특가"
                }
            ]
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "n_price": null,
            "s_price": "5,500원",
            "id": 2,
            "menu_id": 1,
            "badges": []
        }
			

			....

			
    ]
}
```

## 밥찬 중 든든한밥찬 보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/main```
* 위의 전체보기(```/develop/baminchan/all```) 과 비교하여 ```"menuId"``` 라는 카테고리 아이디를 추가로 보여줍니다.
* METHOD: GET
```
{
    "statusCode": 200,
    "menuId": 1,
    "body": [
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
            "alt": "[미노리키친] 규동 250g",
            "title": "[미노리키친] 규동 250g",
            "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
            "n_price": "6,500원",
            "s_price": "7,000원",
            "id": 1,
            "menu_id": 1,
            "badges": [
                {
                    "color": "#D1B3F5",
                    "name": "이벤트특가"
                }
            ]
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "n_price": null,
            "s_price": "5,500원",
            "id": 2,
            "menu_id": 1,
            "badges": []
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
            "alt": "[소중한식사] 골뱅이무침 195g",
            "title": "[소중한식사] 골뱅이무침 195g",
            "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
            "n_price": "7,000원",
            "s_price": "6,300원",
            "id": 3,
            "menu_id": 1,
            "badges": [
                {
                    "color": "#D1B3F5",
                    "name": "이벤트특가"
                }
            ]
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
            "alt": "[옹가솜씨] 꽁치간장조림 240g",
            "title": "[옹가솜씨] 꽁치간장조림 240g",
            "description": "생강 향이 산뜻한",
            "n_price": null,
            "s_price": "5,800원",
            "id": 4,
            "menu_id": 1,
            "badges": []
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
            "alt": "[마더앤찬] 코다리구이 320g",
            "title": "[마더앤찬] 코다리구이 320g",
            "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
            "n_price": "7,500원",
            "s_price": "6,750원",
            "id": 5,
            "menu_id": 1,
            "badges": [
                {
                    "color": "#F46928",
                    "name": "론칭특가"
                }
            ]
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/385f4106ac26f6e4fe7c640714f405a5.jpg",
            "alt": "[남도애꽃] 반건조 문어조림 120g",
            "title": "[남도애꽃] 반건조 문어조림 120g",
            "description": "씹을수록 감칠맛나는 문어살의 쫄깃함",
            "n_price": null,
            "s_price": "4,600원",
            "id": 6,
            "menu_id": 1,
            "badges": []
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
            "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
            "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
            "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
            "n_price": "6,900원",
            "s_price": "6,210원",
            "id": 7,
            "menu_id": 1,
            "badges": [
                {
                    "color": "#F46928",
                    "name": "론칭특가"
                }
            ]
        },
        {
            "image": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
            "alt": "[빅마마의밥친구] 비빔오징어 150g",
            "title": "[빅마마의밥친구] 비빔오징어 150g",
            "description": "달콤한 신야초발효액이 포인트!",
            "n_price": null,
            "s_price": "5,000원",
            "id": 8,
            "menu_id": 1,
            "badges": []
        }
    ]
}
```

## 밥찬 중 국물요리 보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/soup```
* METHOD: GET
* 세부 사항은 든든한밥찬과 동일합니다.

## 밥찬 중 밑반찬 보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/side```
* METHOD: GET
* 세부 사항은 든든한밥찬과 동일합니다.

## 각각의 밥찬의 세부 사항 보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/detail/{id}```
* METHOD: GET
* 밥찬 요리의 세부 사항을 볼 수 있습니다. 이 때 밥찬 메뉴의 아이디를 명시해야 합니다.
```
{
    "statusCode": 200,
    "body": {
        "id": 1,
        "top_image": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
        "product_description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
        "point": "52원",
        "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
        "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
        "s_price": "7,000원",
        "n_price": "6,500원",
        "detail_section": [
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/9c2c53b40a11b79c90549a058c2da4b7.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/70b0c77d3ef5cdd6269588685bbefe43.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/72f1049b047f65f42a267d5bbd1e6204.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/768afd17faa8bf3461b8160ba0aa26bf.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/95816f09d3294641f2e0feacaa739991.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/2450219a4686d9d6d579fc04020929b4.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4971475295545ec336c9479fabb25364.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/a8c434715709fe855f3ea1554ec362b6.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/b2b3d0d2107ab91b16e0eb804cd84bc9.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/c0dd6887c9d9368604fc70d7fc3c4598.jpg"
        ],
        "thumb_images": [
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/6ef14155afc5b47e8c9efd762f7a6096.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/8744504ff3bc315f901dca1f26fe63a1.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/e30bd6de9340fc05db3cd1d1329b2c56.jpg"
        ]
    }
}
```

## 밥찬 중 전체 카테고리 정보 보기
* URL: ```http://13.125.179.178:8080/develop/baminchan/menuinfo```
* METHOD: GET
* 현재 존재하는 모든 카테고리의 정보를 볼 수 있습니다.
```
{
    "statusCode": 200,
    "body": [
        {
            "menu_id": 1,
            "eng_name": "main",
            "title": "메인반찬",
            "info": "한그릇 뚝딱 메인 요리"
        },
        {
            "menu_id": 2,
            "eng_name": "soup",
            "title": "국물요리",
            "info": "김이 모락모락 국.찌개"
        },
        {
            "menu_id": 3,
            "eng_name": "side",
            "title": "밑반찬",
            "info": "언제 먹어도 든든한 밑반찬"
        }
    ]
}
```

### OAuth2 로그인 하기
* URL: ```http://13.125.179.178:8080/login/github```
* METHOD: GET
### Response Body
* 사용자가 깃헙 로그인을 할 수 있는 창으로 연결됩니다.
* JwtToken은 헤더에 존재하는 쿠키에 담겨서 (Set-Cookie) 반환됩니다.
```
Set-Cookie: jwtToken="Token"
```

### Request Body
* 모든 요청은 깃헙 로그인 페이지를 제외하고 jwtToken을 쿠키에 넣어서 보내야만 합니다.
* 만약 jwtToken을 쿠키에 넣어보내지 않거나 잘못된 jwtToken을 보내는 경우 403 Forbidden 오류를 반환합니다.
* 현재 jwtToken을 보내지 않아도 모든 링크에서 접속할 수 있도록 되어 있습니다.

## 현재 반찬 아이템의 재고 보기
URL: http://13.125.179.178/develop/baminchan/order/1
METHOD: GET

* 하드코딩 된 데이터입니다.
* 13~17번이 재고가 없습니다(```stock = 0```)

### Response Body
```
{
    "stock": 78
}
```