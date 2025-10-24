설계한 Data class를 이용하여 UI에 표현을 위해 처리하는 Bussiness logic을 모아서 Domain layer를 만들려고 해. Domain layer에 Business logic을 처리하는 Class를 생성하고 UI 업데이트를 위해 데이터 핸들링하는 코드들을 모아서 Domain layer에서 처리하도록 설계해줘. Clean Architecture를 위한 SRP 를 고려해서 설계해줘
아래는 현재 구현되어 있는 UI Class와 Business logic Class에 대한 정보야.

[UI Class]
- ProcessdOrderPage
- PlacedOrderPage
- MainPage
- MainActivity
- TransactionItemFragment
- TransactionLogFragment
- SettingsActivity
- Listviewitem

[Business logic class]
- TransactionJobService
- OrderManager
- TradeDataManager
- TradeData


그리고 아래 분석 결과 고려해서 설계해줘.
----
Domain Layer 설계를 위해 현재 구현된 UI 클래스와 Business Logic 클래스들을 분석하고, Clean Architecture 패턴에 맞는 Domain Layer를 설계하겠습니다.
현재 코드를 분석한 결과를 바탕으로 Domain Layer를 설계하겠습니다. 현재 구조의 문제점과 개선 방향을 파악했습니다.

## Domain Layer 설계
### 1. Domain Models 설계
### 2. Repository Interfaces 설계
### 3. Use Cases 설계
### 4. Domain Services 설계
### 5. UI와 Domain Layer 연결 설계
### 6. 의존성 주입 및 DI Container 설계
### 7. 마이그레이션 가이드 및 구현 계획

# Domain Layer 설계 완료
현재 구현된 UI 클래스와 Business Logic 클래스들을 분석하여 Clean Architecture 패턴에 맞는 Domain Layer를 설계했습니다.
## 📋 완료된 Domain Layer 설계

### ✅ 1. Domain Models (`DomainModels.java`)
- **순수한 비즈니스 로직 모델들**
- `Trade`, `CoinPriceInfo`, `BalanceInfo`, `TradingStatistics`, `TradingSettings` 등
- UI와 데이터 저장소에 독립적인 도메인 객체들
- 비즈니스 규칙과 계산 로직 포함

### ✅ 2. Repository Interfaces (`RepositoryInterfaces.java`)
- **데이터 접근 추상화 인터페이스들**
- `TradeRepository`, `CoinPriceRepository`, `BalanceRepository` 등
- Clean Architecture의 Dependency Inversion Principle 적용
- RxJava를 활용한 반응형 프로그래밍 지원

### ✅ 3. Use Cases (`UseCases.java`)
- **비즈니스 로직을 캡슐화한 Use Case들**
- `ManageTradingDataUseCase`, `MonitorCoinPriceUseCase`, `AutoTradingUseCase` 등
- 단일 책임 원칙을 따르는 각각의 비즈니스 기능
- UI와 데이터 레이어 사이의 중재 역할

### ✅ 4. Domain Services (`DomainServices.java`)
- **복잡한 비즈니스 로직과 도메인 규칙 처리**
- `TradingAnalysisService`, `TradingExecutionService`, `PortfolioManagementService`
- 여러 Repository를 조합한 복합적인 비즈니스 로직
- 거래 분석, 실행, 포트폴리오 관리 서비스

### ✅ 5. ViewModels (`ViewModels.java`)
- **UI와 Domain Layer 연결을 위한 ViewModel들**
- `MainViewModel`, `OrderManagementViewModel`, `PortfolioViewModel`, `SettingsViewModel`
- Android Architecture Components 패턴 적용
- LiveData를 활용한 반응형 UI 업데이트

### ✅ 6. Dependency Injection Container (`DIContainer.java`)
- **의존성 주입을 통한 느슨한 결합**
- 중앙 집중식 의존성 관리
- Repository 구현체들과 Use Case 연결
- ViewModel Factory 제공

## 🔄 기존 코드와의 매핑

### 현재 UI 클래스 → 새로운 ViewModel 매핑

| 현재 UI 클래스 | 새로운 ViewModel | 주요 기능 |
|---------------|------------------|-----------|
| `MainActivity` | `MainViewModel` | 메인 화면 데이터 관리, 실시간 가격 관찰 |
| `MainPage` | `MainViewModel` | 거래 상태 토글, 코인 정보 표시 |
| `PlacedOrderPage` | `OrderManagementViewModel` | 대기 중인 주문 관리 |
| `ProcessedOrderPage` | `OrderManagementViewModel` | 완료된 주문 조회 및 분석 |
| `TransactionItemFragment` | `MainViewModel` | 거래 아이템 표시 |
| `TransactionLogFragment` | `OrderManagementViewModel` | 거래 로그 관리 |
| `SettingsActivity` | `SettingsViewModel` | 거래 설정 관리 |

### 현재 Business Logic 클래스 → 새로운 Domain Layer 매핑

| 현재 클래스 | 새로운 Domain Layer | 역할 |
|------------|-------------------|------|
| `TransactionJobService` | `AutoTradingUseCase` + `TradingExecutionService` | 자동 거래 로직 |
| `OrderManager` | `TradingExecutionService` + `TradeRepository` | 주문 관리 |
| `TradeDataManager` | `ManageTradingDataUseCase` + `TradeRepository` | 거래 데이터 관리 |
| `TradeData` | `Trade` (Domain Model) | 거래 데이터 모델 |

## 🏗️ 새로운 아키텍처 구조

```
┌─────────────────────────────────────────────────────────────────┐
│                        Presentation Layer                        │
├─────────────────────────────────────────────────────────────────┤
│  Activities/Fragments  │  ViewModels  │  UI Components          │
│  - MainActivity        │  - MainVM    │  - TransactionCard       │
│  - PlacedOrderPage     │  - OrderVM   │  - CoinInfo             │
│  - ProcessedOrderPage  │  - PortfolioVM│  - BalanceDisplay        │
│  - SettingsActivity    │  - SettingsVM│  - ListViewItem         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Domain Layer                            │
├─────────────────────────────────────────────────────────────────┤
│  Use Cases          │  Domain Services  │  Domain Models         │
│  - ManageTradingData│  - TradingAnalysis│  - Trade               │
│  - MonitorCoinPrice │  - TradingExecution│  - CoinPriceInfo       │
│  - AutoTrading      │  - PortfolioMgmt │  - BalanceInfo          │
│  - ManageSettings   │                  │  - TradingStatistics    │
│  - SyncData         │                  │  - TradingSettings      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Data Layer                              │
├─────────────────────────────────────────────────────────────────┤
│  Repository Impl    │  API Service    │  Local Database         │
│  - TradeRepoImpl    │  - BithumbApi   │  - Room Database        │
│  - PriceRepoImpl    │  - HttpClient   │  - Entities             │
│  - BalanceRepoImpl  │  - Gson Parser  │  - DAOs                 │
│  - SettingsRepoImpl │  - Error Handler│  - Type Converters      │
└─────────────────────────────────────────────────────────────────┘
```

## 📁 생성된 파일들

1. **`app/src/main/java/com/example/k_trader/domain/model/DomainModels.java`**
   - 도메인 모델 클래스들

2. **`app/src/main/java/com/example/k_trader/domain/repository/RepositoryInterfaces.java`**
   - Repository 인터페이스들

3. **`app/src/main/java/com/example/k_trader/domain/usecase/UseCases.java`**
   - Use Case 클래스들

4. **`app/src/main/java/com/example/k_trader/domain/service/DomainServices.java`**
   - 도메인 서비스 클래스들

5. **`app/src/main/java/com/example/k_trader/presentation/viewmodel/ViewModels.java`**
   - ViewModel 클래스들

6. **`app/src/main/java/com/example/k_trader/di/DIContainer.java`**
   - 의존성 주입 컨테이너

7. **`DOMAIN_LAYER_MIGRATION_GUIDE.md`**
   - 상세한 마이그레이션 가이드

## 🎯 주요 개선 사항

### 1. **아키텍처 개선**
- **Clean Architecture** 패턴 적용
- **단일 책임 원칙**으로 각 클래스의 역할 명확화
- **의존성 주입**으로 느슨한 결합 구현

### 2. **비즈니스 로직 분리**
- UI 로직과 비즈니스 로직 완전 분리
- 도메인 모델을 통한 순수한 비즈니스 로직 구현
- Use Case를 통한 비즈니스 기능 캡슐화

### 3. **반응형 프로그래밍**
- RxJava를 활용한 반응형 데이터 처리
- LiveData를 통한 UI 자동 업데이트
- 비동기 처리 최적화

### 4. **테스트 용이성**
- Repository 인터페이스로 Mock 객체 사용 가능
- Use Case 단위 테스트 가능
- ViewModel 테스트 가능

### 5. **확장성 향상**
- 새로운 기능 추가 시 기존 코드 영향 최소화
- 모듈화된 구조로 독립적인 개발 가능
- 다양한 데이터 소스 지원 가능

## 🚀 다음 단계

1. **의존성 추가**: Android Architecture Components 및 RxJava 라이브러리 추가
2. **Repository 구현체 개발**: Data Layer에서 Repository 인터페이스 구현
3. **UI 마이그레이션**: 기존 Fragment/Activity를 새로운 ViewModel과 연결
4. **비즈니스 로직 마이그레이션**: 기존 서비스들을 새로운 Use Case로 이전
5. **테스트 작성**: 단위 테스트 및 통합 테스트 구현

이 Domain Layer 설계를 통해 K-Trader 앱은 더욱 안정적이고 확장 가능하며 유지보수가 용이한 구조로 발전할 수 있습니다.