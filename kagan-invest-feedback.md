🔴 КРИТИЧЕСКИЙ АНАЛИЗ КОДОВОЙ БАЗЫ KAGAN-INVEST-FRONTEND

## 📊 СТАТИСТИКА ПРОБЛЕМ

| Категория                         | Количество                   |
| --------------------------------- | ---------------------------- |
| Использование `any` типов         | **121** файл / **183** места |
| Дублированный код форм (buy/sell) | **4** идентичных компонента  |

---

## 🔥 КРИТИЧЕСКИЕ ПРОБЛЕМЫ (LEVEL: CRITICAL)

### 1. **Массивные утечки памяти и race conditions в компонентах**

`action-card.tsx` — **778 строк с 12 useState и 5 useEffect**:

```23:75:src/app/[locale]/(client)/(protected)/stocks/[stock_code]/components/action-card.tsx
const StockActionCard = ({
  symbol,
  onSignDocumentsClick,
}: StockActionCardProps) => {
  const t = useTranslations();
  const [price, setPrice] = useState(0);
  const [hasStocks, setHasStocks] = useState(true);
  const [stockCount, setStockCount] = useState(0);
  const router = useRouter();
  const [isInputVisible, setIsInputVisible] = useState(false);
  const [activeTab, setActiveTab] = useState<"quantity" | "price">("quantity");
  const [priceChange, setPriceChange] = useState<PriceChange>({
    value: 0,
    percentage: 0,
  });
  const [activeAction, setActiveAction] = useState<"buy" | "sell">("buy");
  // Store form values in parent to persist across remounts
  const [buyQuantityFormValue, setBuyQuantityFormValue] = useState<string>("");
  const [buyPriceFormValue, setBuyPriceFormValue] = useState<string>("");
  const [sellQuantityFormValue, setSellQuantityFormValue] = useState<string>("");
  const [sellPriceFormValue, setSellPriceFormValue] = useState<string>("");
  // ...
  const [capturedPrices, setCapturedPrices] = useState<{...} | null>(null);
  // ...
```

**Проблемы:**

- 12+ useState для управления состоянием → нереактивные обновления
- 5 useEffect с разными зависимостями → каскадные ререндеры
- Данные синхронизируются между стейтами вместо единого источника правды

---

### 2. **Слабая типизация — 121+ файл с `any`**

```62:65:src/app/[locale]/(client)/(protected)/stocks/[stock_code]/page.tsx
  // Keep the legacy API call for compatibility with existing components
  const { data: assetData } = useApiQuery<any>(
    ["asset-data", stock_code],
    `/stocks/trading/assets/${stock_code}`,
  );
```

```118:128:src/app/[locale]/(client)/(protected)/dashboard/components/portfolio-chart.tsx
  // Fetch current portfolio data
  const { data: openPositions } = useApiQuery<any>(
    ["open-positions"],
    `/stocks/trading/account/openpositions`,
  );

  const { data: accountData } = useApiQuery<any>(
    ["account"],
    `/stocks/trading/account`,
  );
```

```220:223:src/app/[locale]/(client)/(protected)/trading/components/create-order-form.tsx
  const { mutate: createOrder, isPending: isCreating } = useApiMutation<
    any,
    any
  >("/trading/order", "POST", {
```

**Критично:** API-запросы без типов → невозможно отследить breaking changes с бэкенда. Ошибки уйдут в production.

---

### 3. **ГРУБЫЙ КОПИПАСТ: 4 формы buy/sell с 90% идентичным кодом**

**`buy-by-price-form.tsx`** vs **`sell-by-price-form.tsx`** — практически идентичны:

```23:59:src/app/[locale]/(client)/(protected)/stocks/[stock_code]/components/buy-by-price-form.tsx
const buyByPriceSchema = z.object({
  price: z
    .string()
    .refine((val) => {
      if (val === "" || val === "." || val === "0.") {
        return true;
      }
      const num = parseFloat(val);
      return !isNaN(num) && num > 0;
    }, "Please enter a valid price greater than 0")
    // ... 36 строк идентичной валидации
```

```25:61:src/app/[locale]/(client)/(protected)/stocks/[stock_code]/components/sell-by-price-form.tsx
const sellByPriceSchema = z.object({
  price: z
    .string()
    .refine((val) => {
      if (val === "" || val === "." || val === "0.") {
        return true;
      }
      // ... БУКВАЛЬНО ТОТ ЖЕ КОД
```

Также: `buy-by-quantity-form.tsx`, `sell-by-quantity-form.tsx` — копипаста 4х файлов.

**Должен быть ОДИН компонент `OrderForm` с параметром `side: 'buy' | 'sell'`.**

---

### 4. **Неправильный порядок проверок — isLoading после проверки данных**

```275:299:src/app/[locale]/(client)/(protected)/dashboard/components/portfolio-chart.tsx
      {!hasBalance ? (
        // Show simplified view when user has no balance
        <>
          <Card className="p-6">
            ...
          </Card>
        </>
      ) : (
        // ... chart rendering
      )}
```

**Проблема:** Сначала проверяется `hasBalance`, а `isLoading` проверяется только внутри `TabsContent` на строке 378. Это создает flash of incorrect content при загрузке.

---

### 5. **Дублирование инвалидации кэша в каждом месте**

```159:191:src/app/[locale]/(client)/(protected)/stocks/[stock_code]/components/buy-by-price-form.tsx
        // Invalidate queries to refresh UI data
        queryClient.invalidateQueries({
          queryKey: ["/trading/order/my"],
          exact: false,
        });
        queryClient.invalidateQueries({
          queryKey: ["trading-orders"],
          exact: false,
        });
        queryClient.invalidateQueries({
          queryKey: ["recent-trading-orders"],
          exact: true,
        });
        queryClient.invalidateQueries({
          queryKey: ["stock-orders"],
          exact: false,
        });
        queryClient.invalidateQueries({
          queryKey: ["stocks-balance"],
          exact: true,
        });
        queryClient.invalidateQueries({
          queryKey: ["my-balance"],
          exact: true,
        });
        queryClient.invalidateQueries({
          queryKey: ["open-positions"],
          exact: true,
        });
        queryClient.invalidateQueries({
          queryKey: ["account"],
          exact: true,
        });
```

**Этот блок повторяется в 4+ формах!** Должна быть одна функция `invalidateOrderQueries()`.

---

### 6. **Хрупкая пагинация с потенциальной потерей данных**

`history/page.tsx` — **два разных механизма запросов для одного эндпоинта**:

```tsx
// Первый запрос — через React Query с автоматическим рефетчем
const { data: historyResponse } = useApiQuery<PaginatedHistoryResponse>(
  ["stocks-history", ...filters],
  `/stocks/history?${buildHistoryParams()}`,
  { refetchInterval: 10000 }, // ← Рефетч каждые 10 секунд
);

// Второй запрос — ручной apiClient для подгрузки страниц
const handleLoadMore = async () => {
  const response = await apiClient<PaginatedHistoryResponse>(
    `/stocks/history?${buildHistoryParams(nextPageToken)}`,
    "GET",
  );
  setAllItems((prev) => [...prev, ...response.items]);
};

// useEffect который перезаписывает ВСЕ страницы при рефетче
useEffect(() => {
  if (historyResponse?.items) {
    setAllItems(historyResponse.items); // ← Теряем все загруженные страницы!
  }
}, [historyResponse]);
```

**Сценарий бага:**

1. Пользователь загрузил 3 страницы (60 записей)
2. Сделал торговую операцию на другой вкладке
3. Через 10 секунд `refetchInterval` срабатывает
4. Сервер возвращает данные с новой операцией → `historyResponse` изменился
5. `useEffect` перезаписывает `allItems` первой страницей → **потеряно 40 записей**

**Почему баг не проявляется сразу:** React Query использует structural sharing — если данные идентичны, ссылка не меняется и `useEffect` не срабатывает. Работает **случайно**, пока данные на сервере статичны.

**Правильное решение:** использовать `useInfiniteQuery` из React Query, который специально создан для пагинации и сохраняет все страницы при рефетче.

**Критичность:** 🔴 HIGH — баг проявится в production при активном использовании (торговля + просмотр истории).

**Оценка для Middle разработчика:** Недопустимо.

- React Query имеет `useInfiniteQuery` специально для пагинации — Middle обязан знать основные хуки библиотеки
- Смешение `useQuery` + ручной `apiClient` говорит о непонимании архитектуры React Query
- Отсутствие анализа edge cases ("а что будет при рефетче?") — базовый навык
- Код работает случайно из-за structural sharing, а не by design

---

## 🟠 СЕРЬЕЗНЫЕ ПРОБЛЕМЫ (LEVEL: HIGH)

### 7. **Мертвый код и неиспользуемые страницы**

Страницы которые указаны как "не должны быть":

- `referral-network/` — 258 строк активного кода, используется
- `verification/` — 253 строки, **устаревший UI для KYC**
- `my-assets/` — закомментированный `BalanceSection`
- `transfer/` — рабочая функциональность
- `trading/` — рабочая страница
- `transaction-history/` — рабочая страница
- `profile-old/` — **ПРЯМОЙ ДУБЛИКАТ `profile/`**, 157 строк мертвого кода
- `exchange-rates/` — одна строчка импорта из другого места
- `platform-comissions/` — рабочая страница

**Реальные мертвые страницы:** `profile-old/`, возможно `verification/` (если KYC переехал).

---

### 8. **Захардкоженные данные в UI**

```39:50:src/app/[locale]/(client)/(protected)/dashboard/components/my-stocks.tsx
  const myStocksData = [
    {
      name: t("my-stocks.day"),
      value: "day",
      stocks: openPositions || [],  // ← Один и тот же массив для "Day" и "All"
    },
    {
      name: t("my-stocks.all"),
      value: "all",
      stocks: openPositions || [],  // ← Табы бесполезны!
    },
  ];
```

**Табы "За день" и "Все" показывают идентичные данные. Декоративный UI без функционала.**

---

### 9. **Отсутствие единого API-клиента для эндпоинтов**

Эндпоинты захардкожены по всему проекту:

- `/stocks/trading/account/openpositions` — используется в 4+ местах
- `/stocks/trading/account` — используется в 5+ местах
- `/payment-order/my` — захардкожен в page.tsx

**Должен быть `/api/endpoints.ts` с константами.**

---

### 10. **Смешение ответственности в components/shared**

`components/shared/` содержит 32 компонента, но:

- `order-fee-estimate.tsx` — используется только в одном месте (transfer)
- `finnhub-stock-logo.tsx` — специфичен для stocks
- `requisite-field.tsx` — специфичен для deposit/withdraw

---

**Проблема:** `handleFilterChange` принимает `value: any` и вручную разбирает ключи. Должен быть строго типизированный reducer или form controller.

---

## 📋 ИТОГОВАЯ ТАБЛИЦА ПРИОРИТЕТОВ

| Приоритет | Проблема                                          | Impact | Effort  |
| --------- | ------------------------------------------------- | ------ | ------- |
| P0        | Рефакторинг action-card.tsx (12 useState)         | High   | High    |
| P0        | Удаление any типов в API                          | High   | Medium  |
| P0        | Merge 4 форм buy/sell в одну                      | High   | Medium  |
| P0        | Рефакторинг пагинации history на useInfiniteQuery | High   | Low     |
| P1        | Создание API endpoints constants                  | Medium | Low     |
| P1        | Централизация invalidateQueries                   | Medium | Low     |
| P1        | Удаление profile-old                              | Low    | Trivial |
| P2        | Вынос специфичных компонентов из shared           | Low    | Medium  |
| P3        | Рефакторинг useEffect с []                        | Low    | Medium  |

---

## 🎯 ВЕРДИКТ

**Код написан на уровне Junior-** с серьезными архитектурными проблемами:

1. **Нет понимания разделения ответственности** — action-card.tsx это монстр на 778 строк
2. **Copy-paste programming** — 4 формы buy/sell с 90% идентичным кодом
3. **Игнорирование TypeScript** — 121 файл с any убивает весь смысл статической типизации
4. **Отсутствие DRY** — invalidateQueries копипаста в каждой форме
5. **Fake UI** — табы в my-stocks которые ничего не делают
6. **Незнание инструментов** — ручная пагинация вместо useInfiniteQuery, баг скрыт structural sharing
