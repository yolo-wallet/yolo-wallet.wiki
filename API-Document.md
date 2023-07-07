[배진호 강사님의 API Document](https://github.com/kdt1-FE/KDT5-M6)과 마이그레이션이 가능하도록 최대한 API의 동작이 같도록 만들었습니다.

# Default

/src/clinetAPI의 `api` 함수를 사용해서 호출해야 합니다.

e.g
```js
import api from "@/clientAPI"

export default function SampleComponent(){

async function getCategories(){
  const categories = await api(`/api/categories?userId=${userInfo.userId}`)
}

// ...the Rest of logic
}
```

# API Usage

## 소비 기록 작성 API

**Request**

```ts
POST /api/expenses

Content-Type: application/json

type RequestBody = {
  "amount": 100,
  "userId": "user123",
  "category": "food",
  "date": "2023-07-04T10:30:00.000Z"
}
```

**Response**

```ts
Status: 201 Created

type Response = {
  message : string
  code : number
}
```

## 소비 품목 목록 API

**Request**

```ts
GET /api/categories?userId={userId}
```

**Response**

```ts
Status: 200 OK

type Response = string[]
```

## 검색어에 해당하는 소비 항목 및 금액 조회 API

**Request**

```ts
GET /api/expenses/search?q={keyword}&userId={userId}
```

**Response**

```ts
Status: 200 OK
type Response =  {
    amount : number
    userId : string
    category : string
    date : string
  }[]
```
```
const response : Response = [
  {
    "amount": 100,
    "userId": "user123",
    "category": "food",
    "date": "2023-07-04T10:30:00.000Z"
  },
  {
    "amount": 80,
    "userId": "user456",
    "category": "food",
    "date": "2023-07-03T14:20:00.000Z"
  }
]
```

