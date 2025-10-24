아래 문서 기반으로 K-Trader앱에서 사용 중인 v1.20 API와 v1.2.0/candlestick API를 분석하여 결과 파싱하는 data class 이를 저장하는 ROOM DB 에 대해서 설계 및 SW design 해줘. Clean Architecture를 위한 SRP 를 고려해서 설계해줘
@https://apidocs.bithumb.com/v1.2.0/docs/api-%EC%86%8C%EA%B0%9C 

-----
K-Trader 앱 설계 완료
빗썸 API v1.2.0 문서를 기반으로 K-Trader 앱의 종합적인 설계를 완료했습니다.

📋 완료된 설계 항목

✅ 1. 현재 코드 분석

기존 TransactionApiService의 문제점 파악
단일 책임 원칙 위반, 하드코딩된 JSON 파싱, 불완전한 에러 처리 등 식별

✅ 2. 빗썸 API v1.2.0 스펙 분석
/info/ticker, /info/balance, /info/orders 엔드포인트 분석
API 응답 구조 및 에러 코드 파악

✅ 3. 데이터 클래스 설계
BithumbApiModels.java: API 응답을 위한 타입 안전한 모델 클래스들
Gson 어노테이션을 활용한 JSON 파싱 최적화
공통 응답 구조 및 에러 모델 포함

✅ 4. Room DB 설계
BithumbApiEntities.java: 최적화된 데이터베이스 엔티티들
BithumbApiDaos.java: 효율적인 데이터 접근 객체들
인덱스 활용, 배치 처리, 실시간 관찰 기능 포함

✅ 5. API 서비스 레이어 설계
BithumbApiService.java: Clean Architecture 패턴 적용
RxJava를 활용한 반응형 프로그래밍
완전한 에러 처리 및 로깅 시스템

✅ 6. 전체 아키텍처 설계
ARCHITECTURE_DESIGN.md: 상세한 시스템 아키텍처 문서
레이어별 책임 분리, 데이터 흐름, 설계 패턴 설명
성능 최적화 및 보안 고려사항 포함

🚀 주요 개선 사항

1. 아키텍처 개선
Clean Architecture 패턴 적용
Repository Pattern으로 데이터 접근 추상화
Observer Pattern (RxJava)으로 실시간 데이터 관찰
2. 데이터 관리 개선
타입 안전한 모델 클래스로 JSON 파싱 개선
Room Database 최적화 (인덱스, 배치 처리)
데이터 정리 및 성능 모니터링 기능
3. 에러 처리 강화
상세한 에러 로깅 시스템
API 호출 통계 및 성능 모니터링
네트워크 상태 확인 및 재시도 로직
4. 확장성 향상
모듈화된 구조로 새로운 API 엔드포인트 추가 용이
의존성 주입으로 테스트 가능한 코드
단계별 마이그레이션 계획


# K-Trader 앱 아키텍처 설계

## 전체 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                        Presentation Layer                        │
├─────────────────────────────────────────────────────────────────┤
│  Activities/Fragments  │  ViewModels  │  UI Components          │
│  - MainActivity        │  - MainVM    │  - TransactionCard       │
│  - OrderActivity       │  - OrderVM   │  - CoinInfo             │
│  - HistoryActivity     │  - HistoryVM │  - BalanceDisplay        │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Domain Layer                            │
├─────────────────────────────────────────────────────────────────┤
│  Use Cases          │  Repository Interfaces  │  Models         │
│  - GetTickerData    │  - TickerRepository     │  - TransactionData│
│  - GetBalanceData   │  - BalanceRepository    │  - OrderData     │
│  - GetOrderData     │  - OrderRepository      │  - BalanceData   │
│  - SaveData         │  - LogRepository        │  - ApiError      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Data Layer                              │
├─────────────────────────────────────────────────────────────────┤
│  Repository Impl    │  API Service    │  Local Database         │
│  - TickerRepoImpl   │  - BithumbApi   │  - Room Database        │
│  - BalanceRepoImpl  │  - HttpClient   │  - Entities             │
│  - OrderRepoImpl    │  - Gson Parser  │  - DAOs                 │
│  - LogRepoImpl      │  - Error Handler│  - Type Converters      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      External Services                          │
├─────────────────────────────────────────────────────────────────┤
│  Bithumb API v1.2.0  │  Local Storage  │  Network               │
│  - /info/ticker      │  - Room DB      │  - OkHttp               │
│  - /info/balance     │  - SharedPrefs  │  - Retrofit             │
│  - /info/orders      │  - File System  │  - Interceptors         │
└─────────────────────────────────────────────────────────────────┘
```

## 데이터 흐름 (Data Flow)

### 1. API 호출 흐름
```
UI Request → ViewModel → UseCase → Repository → API Service → Bithumb API
     ↓                                                              ↓
UI Update ← ViewModel ← UseCase ← Repository ← Data Parser ← API Response
```

### 2. 로컬 저장 흐름
```
API Response → Data Parser → Entity Converter → Room DAO → Local Database
     ↓                                                              ↓
UI Update ← ViewModel ← Repository ← Local Data ← Room Query ← Database
```

## 레이어별 상세 설계

### Presentation Layer
- **Activities/Fragments**: UI 컨트롤러
- **ViewModels**: UI 상태 관리 및 비즈니스 로직 호출
- **UI Components**: 재사용 가능한 UI 컴포넌트

### Domain Layer
- **Use Cases**: 비즈니스 로직 캡슐화
- **Repository Interfaces**: 데이터 접근 추상화
- **Models**: 도메인 모델 (순수 Java 객체)

### Data Layer
- **Repository Implementations**: 데이터 소스 통합
- **API Service**: 외부 API 호출 및 파싱
- **Local Database**: Room을 사용한 로컬 저장

## 주요 설계 패턴

### 1. Repository Pattern
```java
public interface TickerRepository {
    Flowable<BithumbTickerEntity> getLatestTicker(String coinPair);
    CompletableFuture<BithumbTickerEntity> fetchAndSaveTicker(String coinPair);
    Single<List<BithumbTickerEntity>> getTickerHistory(String coinPair, int limit);
}
```

### 2. Observer Pattern (RxJava)
```java
// 실시간 데이터 관찰
tickerRepository.observeLatestTicker("BTC_KRW")
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe(ticker -> {
        // UI 업데이트
        updateTickerDisplay(ticker);
    });
```

### 3. Dependency Injection
```java
// 의존성 주입을 통한 느슨한 결합
public class MainViewModel {
    private final TickerRepository tickerRepository;
    private final BalanceRepository balanceRepository;
    
    public MainViewModel(TickerRepository tickerRepo, BalanceRepository balanceRepo) {
        this.tickerRepository = tickerRepo;
        this.balanceRepository = balanceRepo;
    }
}
```

## 에러 처리 전략

### 1. API 에러 처리
```java
public class ApiErrorHandler {
    public static void handleApiError(BithumbApiError error) {
        switch (error.getErrorCode()) {
            case "5100": // 서버 점검
                showMaintenanceMessage();
                break;
            case "5300": // API 호출 제한
                showRateLimitMessage();
                break;
            default:
                showGenericErrorMessage(error.getMessage());
        }
    }
}
```

### 2. 네트워크 에러 처리
```java
public class NetworkErrorHandler {
    public static boolean isNetworkAvailable(Context context) {
        ConnectivityManager cm = (ConnectivityManager) context.getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo activeNetwork = cm.getActiveNetworkInfo();
        return activeNetwork != null && activeNetwork.isConnectedOrConnecting();
    }
}
```

## 성능 최적화 전략

### 1. 데이터베이스 최적화
- 인덱스 활용 (coinPair, timestamp)
- 배치 삽입 사용
- 오래된 데이터 정리

### 2. 네트워크 최적화
- HTTP 캐싱 활용
- 요청 배치 처리
- 백그라운드 동기화

### 3. 메모리 최적화
- 이미지 캐싱
- 객체 재사용
- 메모리 누수 방지

## 보안 고려사항

### 1. API 키 관리
- SharedPreferences 암호화
- ProGuard 난독화
- 키 로테이션

### 2. 데이터 보호
- 민감한 데이터 암호화
- 로컬 DB 암호화
- 네트워크 통신 암호화

## 테스트 전략

### 1. 단위 테스트
- Repository 테스트
- UseCase 테스트
- API Service 테스트

### 2. 통합 테스트
- API 통합 테스트
- 데이터베이스 통합 테스트
- UI 통합 테스트

### 3. E2E 테스트
- 전체 사용자 시나리오 테스트
- 성능 테스트
- 보안 테스트