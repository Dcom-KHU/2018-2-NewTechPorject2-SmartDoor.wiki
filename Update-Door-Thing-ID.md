보안을 위해 Door Thing ID를 주기적으로 업데이트 합니다.  
AWS IoT Core, AWS IoT Rule Engine, AWS Lambda을 사용합니다.  

Door Thing ID는 AWS IoT Shadow를 통해 관리됩니다.

## 1. Initial state
초기 동작 상태는 다음과 같습니다.
```json
{
  "reported": {
    "state": "Active",
    "doorid": "P789G8GP"
  }
}
```

## 2. ID Request
일정 주기마다 Door Thing은 다음과 같이 Shadow를 업데이트 하여 새 ID를 요청합니다.
```json
{
  "desired": {
    "state": "RequireNewID",
  },
  "reported": {
    "state": "RequireNewID",
    "doorid": "P789G8GP"
  }
}
```

## 3. Capture Request
AWS IoT Role Enginge은 모든 IoT의 Shadow에서 RequestNewID 상태를 실시간으로 감지하여, Lambda GenereateNewThingId함수를 호출 합니다.
Rule Engine의 SQL은 다음과 같습니다.
```sql
SELECT *, topic(3) as thingName 
FROM '$aws/things/+/shadow/update' 
WHERE state.desired.state = 'RequestNewID'
```

## 4. Genereate New Thing ID
GenereateNewThingId에서 다음과 같이 Door Thing의 Shadow를 업데이트 하여 새 ID를 발급합니다.
```json
{
  "desired": {
    "state": "Active",
    "doorid": "CRWI5SCT"
  },
  "reported": {
    "state": "Active",
    "doorid": "P789G8GP"
  }
}
```

## 5. ID Updated
최종적으로 Door Thing 이 새로운 ID를 반영하여 Shadow를 업데이트 합니다.
```json
{
  "reported": {
    "state": "Active",
    "doorid": "CRWI5SCT"
  }
}
```