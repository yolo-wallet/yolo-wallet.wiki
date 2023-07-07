[배진호 강사님의 API Document](https://github.com/kdt1-FE/KDT5-M6)과 마이그레이션이 가능하도록 최대한 API의 동작이 같도록 만듬

# Default

## URL

`/src/clinetAPI/index.ts`의 `api` 함수를 사용해서 호출해야 한다.

```js
const baseUrl = process.env.NODE_ENV === 'development' ? 'http://localhost:3000' : 'https://<serverDomainAddress>'
```

## Header

Content-Type: application/json


## 예시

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

## 1. 소비 기록 작성 API

**Request**

```ts
POST /api/expense

type RequestBody = {
  userId : string
  amount : number
  category : string
  date : string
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

## 2. 소비 품목 목록 API

**Request**

```ts
GET /api/categories?userId={userId}
```

**Response**

```ts
Status: 200 OK

type Response = string[]
```

## 3. 검색어에 해당하는 소비 항목 및 금액 조회 API

**Request**

```ts
GET /api/expenses/search?q={keyword}&userId={userId}
```

**Response**

```ts
Status: 200 OK
type Response =  {
    id : string
    amount : number
    userId : string
    category : string
    date : Date
  }[]
```
```
const response : Response = [
  {
    "id" : "blahblah1"
    "amount": 100,
    "userId": "user123",
    "category": "food",
    "date": "2023-07-04T10:30:00.000Z"
  },
  {
    "id" : "blahblah2"
    "amount": 80,
    "userId": "user456",
    "category": "food",
    "date": "2023-07-03T14:20:00.000Z"
  }
]
```

## 4. 일별, 주별, 월별 소비 조회 API

**Request**

```ts
GET /expenses/summary?period={period}&userId={userId}
```
```ts
type Period = "daily" || "weekly" || "monthly"
```

**Response**

```ts
Status: 200 OK

type Response = {
  _id : Date
  totalAmount : number
}[]
```
```ts
[
  {
    "_id": "2023-07-04",
    "totalAmount": 180
  },
  {
    "_id": "2023-07-03",
    "totalAmount": 80
  }
]
```
## 5. 소비 기록 수정 API

**Request**

```ts
PUT /expense/:expenseId

type RequestBody = {
   userId : string
   amount? : number
   category? :string
   date? : string
}
```

**Response**

```ts
Status: 200 OK
type Response = {
  message : string
  code : number
}
```
## 6. 소비 기록 삭제 API Request:

**Request**

```ts
DELETE /expense/:expenseId
```

**Response**

```ts
Status: 200 OK

type Response = {
  message : string
  code : number
}
```

## 7. 소비 기록 달력 호출 API

**Request**
```ts
GET /expenses/calendar?year={year}&month={month}&userId={userId}
```

**Response**
```ts
Status: 201 OK

type Expense = {
  id : string
  userId : string
  amount : number
  category : string
  date : Date
}
type Response = {
  [key : string] : Expense[]
}
```
```ts
{
  "1": [
    {
      "id" : "blahblah1"
      "amount": 100,
      "userId": "user123",
      "category": "food",
      "date": "2023-07-01T10:30:00.000Z"
    }
  ],
  "4": [
    {
      "id" : "blahblabh2"
      "amount": 80,
      "userId": "user456",
      "category": "food",
      "date": "2023-07-04T14:20:00.000Z"
    }
  ]
}
```