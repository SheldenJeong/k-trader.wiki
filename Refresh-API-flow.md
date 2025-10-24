Refresh 버튼을 누르면 수행되는 function call flow를 분석해보겠습니다.


[1 tool called]

이제 Refresh 버튼이 어디에 정의되어 있는지 찾아보겠습니다:


[1 tool called]

이제 `fetchCurrentPriceFromApi()` 메서드의 전체 구현을 확인해보겠습니다:


[1 tool called]

이제 `updateActiveOrdersCount()` 메서드도 확인해보겠습니다:


[1 tool called]

이제 `DatabaseOrderManager.periodicSyncData()` 메서드도 확인해보겠습니다:


[1 tool called]

이제 전체적인 Refresh 버튼의 function call flow를 정리해보겠습니다:


[1 tool called]

## 🔄 Refresh 버튼 Function Call Flow

### 📱 **1. 사용자 액션**
```
사용자가 App Bar의 Refresh 버튼 클릭
```

### 🎯 **2. MainActivity에서 처리**
```java
// MainActivity.java - onOptionsItemSelected()
if (id == R.id.action_refresh) {
    refreshCoinInfo();  // ← 여기서 시작
    return true;
}
```

### 🔄 **3. MainActivity.refreshCoinInfo()**
```java
private void refreshCoinInfo() {
    // MainPage Fragment 찾기
    FragmentManager fragmentManager = getSupportFragmentManager();
    Fragment fragment = fragmentManager.findFragmentById(android.R.id.content);
    
    if (fragment instanceof MainPage) {
        MainPage mainPage = (MainPage) fragment;
        mainPage.refreshCoinData();  // ← MainPage로 위임
    } else {
        // ViewPager에서 MainPage 찾기
        ViewPager viewPager = findViewById(R.id.viewpager);
        // ... 복잡한 Fragment 찾기 로직
        mainPage.refreshCoinData();
    }
}
```

### 📊 **4. MainPage.refreshCoinData()**
```java
public void refreshCoinData() {
    if (getActivity() != null) {
        getActivity().runOnUiThread(() -> {
            // 코인 타입만 업데이트 (깜박임 방지)
            updateCoinTypeOnly();
            
            // API에서 최신 데이터 가져오기
            fetchLatestCoinData();  // ← 핵심 로직
        });
    }
}
```

### 🚀 **5. MainPage.fetchLatestCoinData()**
```java
private void fetchLatestCoinData() {
    // 직접 API 호출하여 가격 정보 가져오기
    fetchCurrentPriceFromApi();  // ← 가격 정보 업데이트
    
    // DB 동기화
    databaseOrderManager.periodicSyncData("refresh")
        .subscribe(
            () -> {
                // 활성 거래 수 다시 업데이트
                updateActiveOrdersCount();  // ← 활성 주문 수 업데이트
            },
            throwable -> {
                // 에러 처리
            }
        );
}
```

### 💰 **6. MainPage.fetchCurrentPriceFromApi()**
```java
private void fetchCurrentPriceFromApi() {
    new Thread(() -> {
        OrderManager orderManager = new OrderManager();
        
        // 1. 현재 가격 가져오기
        JSONObject priceData = orderManager.getCurrentPrice("refresh");
        // → /public/orderbook/BTC_KRW API 호출
        
        // 2. Ticker 정보에서 등락률 가져오기
        JSONObject tickerData = orderManager.getTicker("refresh");
        // → /public/ticker/BTC_KRW API 호출
        
        // UI 스레드에서 업데이트
        getActivity().runOnUiThread(() -> {
            // 현재 가격 업데이트
            textCurrentPrice.setText(formattedPrice);
            
            // 1시간 등락폭 업데이트
            textPriceChange.setText(finalHourlyChange);
            
            // 색상 변경 (상승/하락)
            if (finalHourlyChange.startsWith("+")) {
                textPriceChange.setTextColor(Color.RED);
            } else {
                textPriceChange.setTextColor(Color.BLUE);
            }
        });
    }).start();
}
```

### 📋 **7. DatabaseOrderManager.periodicSyncData()**
```java
public Completable periodicSyncData(String tag) {
    return Completable.fromAction(() -> {
        // 미체결 주문 동기화
        syncPlacedOrders(tag).blockingAwait();
        // → /info/orders API 호출
        
        // 최근 체결 주문 동기화
        syncProcessedOrders(tag, 0, "20").blockingAwait();
        // → /info/user_transactions API 호출
    });
}
```

### 🔢 **8. MainPage.updateActiveOrdersCount()**
```java
private void updateActiveOrdersCount() {
    new Thread(() -> {
        OrderManager orderManager = new OrderManager();
        JSONArray dataArray = orderManager.getPlacedOrderList("MainPage 활성 주문 조회");
        // → /info/orders API 호출
        
        int sellCount = 0;
        int buyCount = 0;
        
        // 주문 타입별 카운트
        for (int i = 0; i < dataArray.size(); i++) {
            JSONObject item = (JSONObject) dataArray.get(i);
            String type = (String) item.get("type");
            
            if ("ask".equals(type)) {
                sellCount++;
            } else if ("bid".equals(type)) {
                buyCount++;
            }
        }
        
        // UI 업데이트
        getActivity().runOnUiThread(() -> {
            textActiveOrders.setText("S" + sellCount + " : B" + buyCount);
        });
    }).start();
}
```

### 🌐 **9. API 호출들**
```
1. /public/orderbook/BTC_KRW  → 현재 가격 정보
2. /public/ticker/BTC_KRW     → 등락률 정보 (1시간, 24시간)
3. /info/orders               → 미체결 주문 목록 (2번 호출)
4. /info/user_transactions    → 체결 주문 목록
```

### 📊 **10. UI 업데이트**
```
✅ textCurrentPrice     → 현재 가격 (₩123,456,789)
✅ textPriceChange      → 1시간 등락폭 (+1.23%)
✅ textActiveOrders     → 활성 주문 수 (S2 : B1)
✅ 색상 변경           → 상승(빨강)/하락(파랑)
```

### 🔄 **11. DB 동기화**
```
✅ OrderEntity         → 미체결 주문 저장
✅ TransactionInfoEntity → 체결 주문 저장
✅ 실시간 관찰         → DB 변경사항 자동 UI 업데이트
```

### ⚡ **12. 성능 최적화**
```
✅ 백그라운드 스레드   → API 호출을 별도 스레드에서 실행
✅ UI 스레드 업데이트  → UI 업데이트는 메인 스레드에서
✅ 깜박임 방지        → 기존 값 유지하면서 업데이트
✅ 에러 처리          → API 실패 시 기존 값 유지
```

### 🎯 **전체 Flow 요약**

```
Refresh 버튼 클릭
    ↓
MainActivity.refreshCoinInfo()
    ↓
MainPage.refreshCoinData()
    ↓
MainPage.fetchLatestCoinData()
    ↓
├── fetchCurrentPriceFromApi() → 가격/등락률 업데이트
└── periodicSyncData() → DB 동기화
    ↓
updateActiveOrdersCount() → 활성 주문 수 업데이트
    ↓
UI 업데이트 완료
```

이 Flow는 **5개의 API 호출**과 **3개의 백그라운드 스레드**를 통해 **실시간 데이터 동기화**를 수행합니다! 🚀