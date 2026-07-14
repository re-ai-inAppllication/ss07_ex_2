# Bai 2: Toi uu prompt giai nghia stack trace va go loi

## 1. Prompt sau khi toi uu

```text
Hay dong vai tro la mot Java Debugger co kinh nghiem trong du an Spring Boot.

Boi canh:
Toi dang chay thu lop PaymentProcessor va gap NullPointerException.

Ma nguon hien tai:
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chua duoc khoi tao

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

Stack Trace:
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)

Yeu cau:
1. Giai thich root cause cua loi dua tren stack trace.
2. De xuat cach sua an toan nhat bang cach khoi tao map bang ConcurrentHashMap.
3. Khong pha vo tinh bao dong cua OOP: khong cho truy cap truc tiep bien exchangeRates tu ben ngoai.
4. Bo sung validate input cho currency va amount.
5. Tra ve ma nguon Java hoan chinh va giai thich ngan gon vi sao cach sua nay an toan.
```

## 2. Giai thich loi

Nguyen nhan goc re la bien instance `exchangeRates` chua duoc khoi tao nen co gia tri `null`. Khi phuong thuc `processPayment` goi `exchangeRates.get(currency)`, JVM nem `NullPointerException`. Stack trace chi ro loi xay ra tai `PaymentProcessor.processPayment(PaymentProcessor.java:7)`.

## 3. Ma nguon Java da sua

```java
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public PaymentProcessor(Map<String, Double> initialRates) {
        if (initialRates != null) {
            initialRates.forEach(this::updateExchangeRate);
        }
    }

    public void updateExchangeRate(String currency, double rate) {
        validateCurrency(currency);
        if (rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be greater than 0");
        }
        exchangeRates.put(currency, rate);
    }

    public double processPayment(String currency, double amount) {
        validateCurrency(currency);
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("Unsupported currency: " + currency);
        }

        return amount * rate;
    }

    public Map<String, Double> getExchangeRatesSnapshot() {
        return Map.copyOf(exchangeRates);
    }

    private void validateCurrency(String currency) {
        if (Objects.isNull(currency) || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank");
        }
    }
}
```

## 4. Vi sao cach sua an toan

`ConcurrentHashMap` dam bao map luon duoc khoi tao va phu hop hon neu co nhieu luong cap nhat ty gia. Bien `exchangeRates` van la `private final`, nen ben ngoai khong the sua truc tiep. Lop chi mo cac phuong thuc co validate nhu `updateExchangeRate`, `processPayment` va chi tra ve ban sao khong sua duoc qua `Map.copyOf`.

