
# BÀI TẬP 4

## I. Mục Tiêu Kiểm Thử

Hai class cần kiểm thử đều thuộc tầng **Business Logic**, do đó kịch bản kiểm thử phải tuân thủ nghiêm ngặt các nguyên tắc sau:

* **Branch Coverage:** Bao phủ tất cả các nhánh rẽ của code.
* **Boundary Conditions:** Bao phủ các giá trị tại vùng biên.
* **Exception Paths:** Bao phủ và kiểm soát các ngoại lệ.
* **Data Integrity:** Đảm bảo dữ liệu đầu ra chính xác và hệ thống không bị crash.

---

## II. Phân Tích `TransactionParser`

### 1. Luồng Xử Lý Dữ Liệu (Workflow)

```
Raw JSON ➔ Kiểm tra Null/Blank ➔ Jackson Parse ➔ Duyệt từng Transaction ➔ Validate (ID, Amount, Status, Date) ➔ Convert sang DTO

```

### 2. Các Nhóm Kịch Bản Kiểm Thử Biên

#### Nhóm 1. Biên Dữ Liệu Đầu Vào (Input JSON Boundary)

Đây là lớp biên đầu tiên và quan trọng nhất vì toàn bộ quá trình parser phía sau phụ thuộc hoàn toàn vào dữ liệu này.

| STT | Kịch bản test (Case) | Giá trị đầu vào (`rawJson`) | Kết quả mong đợi (Expected) |
| --- | --- | --- | --- |
| 1.1 | Dữ liệu null | `null` | Trả về `Empty List` |
| 1.2 | Chuỗi rỗng | `""` | Trả về `Empty List` |
| 1.3 | Chuỗi khoảng trắng | `" "` | Trả về `Empty List` |
| 1.4 | Mảng JSON rỗng | `"[]"` | Trả về `Empty List` |
| 1.5 | Sai format JSON | `"{}"` | Trả về `Empty List` |
| 1.6 | JSON lỗi cú pháp | `invalid json` (ví dụ: `{"id":}`) | Trả về `Empty List` / Bắn ngoại lệ được catch an toàn |

#### Nhóm 2. Biên Dữ Liệu Định Danh (Boundary của ID)

> **Điều kiện Validate:** `id == null` hoặc `id.isBlank()`.
> Đây là vùng biên phân định giữa: `Blank` $\rightarrow$ `Valid`.

| STT | Giá trị đầu vào (`id`) | Kết quả mong đợi (Expected) | Ghi chú / Hành vi |
| --- | --- | --- | --- |
| 2.1 | `null` | **Skip** | Bỏ qua transaction này |
| 2.2 | `""` (Rỗng) | **Skip** | Bỏ qua transaction này |
| 2.3 | `" "` (Khoảng trắng) | **Skip** | Bỏ qua transaction này |
| 2.4 | `"A"` | **Pass** | Hợp lệ (Độ dài tối thiểu) |
| 2.5 | `" TX01 "` | **Pass** | Phải được `trim()` thành `"TX01"` trước khi lưu |

#### Nhóm 3. Biên Dữ Liệu Số Tiền (Boundary Amount)

> **Điều kiện Validate:** `new BigDecimal(raw.amount)` và yêu cầu `amount > 0`.
> Vùng biên thực sự nằm ở khoảng chuyển dịch: `-0.0001` $\rightarrow$ `0` $\rightarrow$ `0.000001`.

| STT | Giá trị đầu vào (`amount`) | Kết quả mong đợi (Expected) | Bản chất lỗi / Hành vi |
| --- | --- | --- | --- |
| 3.1 | `null` | **Exception / Skip** | Không thể parse số |
| 3.2 | `""` | **NumberFormatException / Skip** | Chuỗi rỗng |
| 3.3 | `"abc"` | **NumberFormatException / Skip** | Sai định dạng số |
| 3.4 | `-100` | **Skip** | Số âm |
| 3.5 | `-0.0001` | **Skip** | Cận dưới (Biên âm) |
| 3.6 | `0` | **Skip** | Giá trị biên không hợp lệ |
| 3.7 | `0.00` | **Skip** | Giá trị biên không hợp lệ |
| 3.8 | `0.000001` | **Pass** | Biên dương tối thiểu (Hợp lệ) |
| 3.9 | `1` | **Pass** | Giá trị dương hợp lệ |
| 3.10 | `999999999999.99` | **Pass** | Số cực lớn (Very large decimal) |

#### Nhóm 4. Biên Trạng Thái (Boundary Status)

> **Điều kiện Validate:** Chỉ chấp nhận `SUCCESS` hoặc `FAILED` sau khi đã xử lý chuỗi bằng `.trim().toUpperCase()`.

| STT | Giá trị đầu vào (`status`) | Kết quả mong đợi (Expected) | Hành vi hệ thống |
| --- | --- | --- | --- |
| 4.1 | `null` | **Skip** | Bỏ qua transaction |
| 4.2 | `""` | **Skip** | Chuỗi rỗng |
| 4.3 | `" "` | **Skip** | Chuỗi khoảng trắng |
| 4.4 | `"SUCCESS"` | **Pass** | Khớp hoàn toàn |
| 4.5 | `"success"` | **Pass** | Chuyển thành chữ hoa thành công |
| 4.6 | `" Success "` | **Pass** | Cần `trim()` và chuyển chữ hoa thành công |
| 4.7 | `"FAILED"` | **Pass** | Khớp hoàn toàn |
| 4.8 | `"failed"` | **Pass** | Chuyển thành chữ hoa thành công |
| 4.9 | `"FAIL"` | **Skip** | Sai từ khóa hệ thống |

---

*Mẹo cho bạn: Nếu bạn cần bổ sung tiếp **Nhóm 5 (Boundary Date)** hoặc **Class thứ 2**, bạn có thể viết tiếp theo cấu trúc bảng và blockquote như trên để đảm bảo tính đồng bộ cho toàn bộ tài liệu nhé!*


# Nội dung Prompt kiểm thử logic do bạn thiết kế:
``` 
Với vai trò là 1 Senior QA Engineer
Hãy phân ttích bối cảnh sau, 
Bối cảnh: Để chuẩn bị đưa phân hệ kiểm soát giao dịch của SecureBank lên môi trường thử nghiệm UAT, Tech Lead yêu cầu viết unit test để kiểm thử toàn diện class TransactionParser
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper.copy()
                .configure(
                        DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,
                        false
                );
    }

    public List<TransactionDTO> parse(String rawJson) {

        if (rawJson == null || rawJson.isBlank()) {
            return Collections.emptyList();
        }

        List<RawTransaction> raws;

        try {
            raws = objectMapper.readValue(
                    rawJson,
                    new TypeReference<List<RawTransaction>>() {
                    }
            );
        } catch (Exception e) {
            log.error("Cannot parse transaction JSON.", e);
            return Collections.emptyList();
        }

        List<TransactionDTO> result = new ArrayList<>();

        for (RawTransaction raw : raws) {

            if (raw == null) {
                log.warn("Skip null transaction.");
                continue;
            }

            try {

                if (raw.id == null || raw.id.isBlank()) {
                    log.warn("Skip transaction because id is empty.");
                    continue;
                }

                BigDecimal amount =
                        new BigDecimal(raw.amount);

                if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                    log.warn("Invalid amount: {}", raw.amount);
                    continue;
                }

                String status =
                        raw.status == null
                                ? ""
                                : raw.status.trim().toUpperCase();

                if (!status.equals("SUCCESS")
                        && !status.equals("FAILED")) {

                    log.warn("Invalid status: {}", raw.status);
                    continue;
                }

                LocalDateTime date =
                        LocalDateTime.parse(raw.transactionDate);

                result.add(
                        new TransactionDTO(
                                raw.id.trim(),
                                amount,
                                status,
                                date
                        )
                );

            } catch (NumberFormatException ex) {

                log.warn(
                        "Invalid amount: {}",
                        raw.amount
                );

            } catch (DateTimeParseException ex) {

                log.warn(
                        "Invalid date: {}",
                        raw.transactionDate
                );

            } catch (Exception ex) {

                log.warn(
                        "Skip invalid transaction: {}",
                        raw.id,
                        ex
                );
            }
        }

        return result;
    }

    private static class RawTransaction {

        public String id;

        public String amount;

        public String status;

        public String transactionDate;
    }
}

và LedgerBalanceCalculator
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts,
                                        String branch,
                                        boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts found. Total balance = 0");
            return 0.0;
        }

        List<Account> eligibleAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(this::hasPositiveBalance)
                .filter(account -> isEligibleStatus(account, activeOnly))
                .toList();

        double totalBalance = eligibleAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Ledger calculation completed. Branch={}, ActiveOnly={}, ProcessedAccounts={}, TotalBalance={}",
                branch,
                activeOnly,
                eligibleAccounts.size(),
                totalBalance
        );

        return totalBalance;
    }

    private boolean belongsToBranch(Account account, String branch) {
        return Objects.equals(branch, account.getBranch());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }

    private boolean isEligibleStatus(Account account, boolean activeOnly) {
        return !activeOnly || ACTIVE_STATUS.equals(account.getStatus());
    }
}
Hãy Sử dụng JUnit 5 kết hợp thư viện Mockito để mock các repository hoặc dependencies.
2. Kịch bản kiểm thử (Test Cases): Phải bao phủ toàn bộ các trường hợp dữ liệu biên:
Đối với TransactionParser: kiểm thử chuỗi JSON rỗng, JSON bị lỗi định dạng, JSON chứa số tiền âm, và JSON đúng định dạng.
Đối với LedgerBalanceCalculator: kiểm thử danh sách Account null, danh sách rỗng, danh sách chứa tài khoản có số dư âm hoặc null, và kiểm thử tính đúng đắn khi lọc theo trạng thái hoạt động (activeOnly).
3. Ràng buộc đầu ra: Code JUnit 5 sạch, sử dụng @Mock, @InjectMocks, có chú thích chi tiết bằng tiếng Việt.

hãy Phần phác thảo của bạn về các kịch bản kiểm thử biên cần thiết cho cả 2 class trên.
```

# Phản hồi từ AI:
## 1. Phân tích bối cảnh

Ở góc nhìn của **Senior QA Engineer**, mục tiêu của bộ Unit Test không chỉ là đạt **Code Coverage** cao mà còn phải xác minh:

* Bao phủ toàn bộ các luồng xử lý (Happy Path + Exception Path).
* Kiểm thử các điều kiện biên (Boundary Value Analysis).
* Kiểm thử dữ liệu không hợp lệ (Negative Testing).
* Đảm bảo các nhánh điều kiện (Decision Coverage) đều được thực thi.
* Kiểm thử khả năng xử lý lỗi nhưng không làm crash hệ thống (Robustness Testing).

Trong bài toán này có hai class với hai mục đích hoàn toàn khác nhau:

| Class                   | Vai trò                        | Kiểu kiểm thử chính                          |
| ----------------------- | ------------------------------ | -------------------------------------------- |
| TransactionParser       | Parse và validate dữ liệu JSON | Boundary + Invalid Input + Exception Testing |
| LedgerBalanceCalculator | Lọc Account và tính tổng số dư | Business Rule + Branch Coverage              |

---

# 2. Phác thảo Test Scenario cho TransactionParser

## Mục tiêu

Đảm bảo parser:

* Không throw exception
* Bỏ qua dữ liệu lỗi
* Chỉ sinh TransactionDTO hợp lệ

---

## Nhóm A. Input Validation

### TC01 - JSON = null

**Input**

```java
null
```

**Expected**

* trả về emptyList
* không exception

---

### TC02 - JSON = ""

**Input**

```java
""
```

**Expected**

* emptyList

---

### TC03 - JSON chỉ chứa khoảng trắng

```java
"      "
```

Expected

* emptyList

---

## Nhóm B. JSON Parsing

### TC04 - JSON sai format

Ví dụ

```json
[
{id:}
```

Expected

* ObjectMapper throw exception
* parse() catch exception
* return emptyList

---

### TC05 - JSON không phải Array

```json
{}
```

Expected

* return emptyList

---

## Nhóm C. RawTransaction Validation

### TC06 - Transaction = null

Ví dụ

```json
[
null
]
```

Expected

* skip
* result = empty

---

### TC07 - id = null

```json
[
{
"id":null
}
]
```

Expected

* skip

---

### TC08 - id = ""

Expected

* skip

---

### TC09 - id chỉ chứa khoảng trắng

Expected

* skip

---

## Nhóm D. Amount Validation

### TC10 - amount âm

```json
"-500"
```

Expected

* skip

---

### TC11 - amount = 0

Expected

* skip

---

### TC12 - amount không phải số

```json
"ABC"
```

Expected

* NumberFormatException
* skip

---

### TC13 - amount = null

Expected

* catch Exception
* skip

---

## Nhóm E. Status Validation

### TC14 - status = SUCCESS

Expected

* pass

---

### TC15 - status = FAILED

Expected

* pass

---

### TC16 - status = success

Expected

* chuyển thành SUCCESS
* pass

---

### TC17 - status = " success "

Expected

* trim
* uppercase
* pass

---

### TC18 - status = PENDING

Expected

* skip

---

### TC19 - status = null

Expected

* skip

---

## Nhóm F. Date Validation

### TC20 - Date đúng ISO

Ví dụ

```
2026-06-27T10:00:00
```

Expected

* pass

---

### TC21 - Date sai format

```
27/06/2026
```

Expected

* DateTimeParseException
* skip

---

### TC22 - Date = null

Expected

* skip

---

## Nhóm G. Happy Path

### TC23 - JSON hợp lệ

Ví dụ

```json
[
{
"id":"TX001",
"amount":"1000",
"status":"SUCCESS",
"transactionDate":"2026-06-27T08:00:00"
}
]
```

Expected

* size =1
* DTO đúng dữ liệu

---

## Nhóm H. Mixed Data

### TC24 - JSON gồm cả record đúng và sai

Ví dụ

```
5 transaction

3 đúng

2 sai
```

Expected

* chỉ giữ lại 3 transaction hợp lệ

---

# Tổng hợp TransactionParser

| Nhóm             | Số TC                |
| ---------------- | -------------------- |
| Input Validation | 3                    |
| JSON Parsing     | 2                    |
| Null Object      | 3                    |
| Amount           | 4                    |
| Status           | 6                    |
| Date             | 3                    |
| Happy Path       | 1                    |
| Mixed Data       | 1                    |
| **Tổng**         | **23–24 Test Cases** |

---

# 3. Phác thảo Test Scenario cho LedgerBalanceCalculator

## Mục tiêu

Đảm bảo:

* lọc Account đúng
* tính tổng chính xác
* bao phủ tất cả điều kiện Stream Filter

---

## Nhóm A. Input Validation

### TC01 - accounts = null

Expected

```
0
```

---

### TC02 - accounts rỗng

Expected

```
0
```

---

## Nhóm B. Null Object

### TC03 - List chứa Account = null

Ví dụ

```
[
null,
Account(...)
]
```

Expected

* bỏ qua null
* không exception

---

## Nhóm C. Branch Filter

### TC04 - đúng branch

Expected

* được tính

---

### TC05 - sai branch

Expected

* không tính

---

### TC06 - branch truyền vào null

Expected

* chỉ Account có branch null mới được tính (theo `Objects.equals`)

---

## Nhóm D. Balance Filter

### TC07 - balance >0

Expected

* được tính

---

### TC08 - balance =0

Expected

* không tính

---

### TC09 - balance âm

Expected

* không tính

---

## Nhóm E. Active Filter

### TC10 - activeOnly = false

Expected

* ACTIVE
* INACTIVE
* LOCKED

đều được tính nếu balance >0

---

### TC11 - activeOnly = true

Expected

* chỉ ACTIVE

---

### TC12 - status = ACTIVE

Expected

* được tính

---

### TC13 - status = INACTIVE

Expected

* bị loại

---

### TC14 - status = null

Expected

* bị loại

---

## Nhóm F. Tổng số dư

### TC15 - nhiều account hợp lệ

Ví dụ

```
100

200

300
```

Expected

```
600
```

---

### TC16 - tất cả account bị loại

Expected

```
0
```

---

### TC17 - dữ liệu hỗn hợp

Ví dụ

```
ACTIVE
INACTIVE
balance âm
branch sai
null
```

Expected

* chỉ cộng account hợp lệ

---

# Tổng hợp LedgerBalanceCalculator

| Nhóm             | Số TC             |
| ---------------- | ----------------- |
| Input Validation | 2                 |
| Null Object      | 1                 |
| Branch           | 3                 |
| Balance          | 3                 |
| Active Filter    | 5                 |
| Total Balance    | 3                 |
| **Tổng**         | **17 Test Cases** |

---

# 4. Ma trận bao phủ (Coverage Matrix)

| Chức năng            | Test Case |
| -------------------- | --------- |
| JSON null/rỗng       | ✅         |
| JSON sai cú pháp     | ✅         |
| Object null          | ✅         |
| ID null/rỗng         | ✅         |
| Amount âm            | ✅         |
| Amount = 0           | ✅         |
| Amount không phải số | ✅         |
| Status hợp lệ        | ✅         |
| Status không hợp lệ  | ✅         |
| Date hợp lệ          | ✅         |
| Date sai định dạng   | ✅         |
| JSON hỗn hợp         | ✅         |
| Account list null    | ✅         |
| Account list rỗng    | ✅         |
| Account null         | ✅         |
| Balance âm           | ✅         |
| Balance = 0          | ✅         |
| Branch đúng/sai/null | ✅         |
| ActiveOnly=true      | ✅         |
| ActiveOnly=false     | ✅         |
| Tổng số dư chính xác | ✅         |
