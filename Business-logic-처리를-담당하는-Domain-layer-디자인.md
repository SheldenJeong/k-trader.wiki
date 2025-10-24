설계한 Data class를 이용하여 UI에 표현을 위해 처리하는 Bussiness logic을 모아서 Domain layer를 만들려고 해. Domain layer에 Business logic을 처리하는 Class를 생성하고 UI 업데이트를 위해 데이터 핸들링하는 코드들을 모아서 Domain layer에서 처리하도록 설계해줘.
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

----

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