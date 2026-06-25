1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống Core Banking cũ
A. Lỗi cấu trúc JSON
JSON bị thiếu dấu ], }.
JSON không phải mảng.
JSON chứa thuộc tính sai tên:
transaction_id thay vì id
transaction_date thay vì transactionDate

Ví dụ:

[
  {
    "transaction_id":"TX001"
  }
B. ID giao dịch không hợp lệ
id = null
id = ""
id = " "

Ví dụ:

{
  "id":"",
  "amount":100
}
C. Amount không hợp lệ
Amount âm
{
  "id":"TX001",
  "amount":-500
}
Amount bằng 0
{
  "id":"TX002",
  "amount":0
}
Amount là chuỗi
{
  "id":"TX003",
  "amount":"abc"
}
Amount chứa ký tự đặc biệt
{
  "id":"TX004",
  "amount":"12$34"
}
D. Status không hợp lệ

Chỉ chấp nhận:

SUCCESS
FAILED

Các trường hợp lỗi:

{
  "status":"PENDING"
}
{
  "status":"DONE"
}
{
  "status":""
}
{
  "status":null
}
E. Ngày tháng không hợp lệ

Sai định dạng:

{
  "transactionDate":"2025/01/01"
}
{
  "transactionDate":"01-01-2025"
}
{
  "transactionDate":"abc"
}

Ngày không tồn tại:

{
  "transactionDate":"2025-02-30T10:00:00"
}
F. Thiếu trường
{
  "id":"TX001"
}
G. Một bản ghi lỗi không được làm hỏng toàn bộ tiến trình

Ví dụ:

[
  {
    "id":"TX001",
    "amount":100,
    "status":"SUCCESS",
    "transactionDate":"2025-01-01T10:00:00"
  },
  {
    "id":"",
    "amount":"abc",
    "status":"PENDING"
  },
  {
    "id":"TX002",
    "amount":500,
    "status":"FAILED",
    "transactionDate":"2025-01-02T10:00:00"
  }
]

Kết quả:

TX001 -> hợp lệ
TX002 -> hợp lệ
record lỗi -> bỏ qua

Parser vẫn hoạt động bình thường.

2. Prompt tối ưu

Bạn là Senior Java Developer và Software Architect.

Nhiệm vụ: Sinh mã nguồn Java 17 cho module nhập dữ liệu giao dịch từ hệ thống Core Banking cũ.

Yêu cầu bắt buộc:

1. Bối cảnh

Hệ thống nhận đầu vào là một Raw JSON String chứa danh sách giao dịch.

Mỗi phần tử JSON gồm:

id
amount
status
transactionDate

Ví dụ:

[
{
"id":"TX001",
"amount":1000,
"status":"SUCCESS",
"transactionDate":"2025-01-01T10:15:30"
}
]

2. Đầu ra

Tạo:

TransactionDTO dưới dạng Java Record

record TransactionDTO(
String id,
BigDecimal amount,
String status,
LocalDateTime localDateTime
)

Class TransactionParser

public class TransactionParser

có method:

public List<TransactionDTO> parseTransactions(String rawJson)

3. Ràng buộc kỹ thuật
Java 17
Spring Boot ecosystem
Jackson ObjectMapper để parse JSON
Sử dụng SLF4J Logger
4. Validation dữ liệu

Bỏ qua record nếu:

id null
id rỗng
id chỉ chứa khoảng trắng
amount không parse được
amount <= 0
status khác SUCCESS hoặc FAILED
transactionDate không parse được thành LocalDateTime

Mỗi record lỗi:

ghi log warning/error
tiếp tục xử lý record tiếp theo
không được throw exception làm dừng toàn bộ tiến trình

Nếu toàn bộ JSON lỗi:

trả về List rỗng
5. Xử lý lỗi
Bắt JsonProcessingException
Bắt DateTimeParseException
Bắt NumberFormatException
Log đầy đủ nguyên nhân lỗi
6. Dry-run CoT

Trước khi xuất code:

Bước 1:
Liệt kê các edge case có thể xảy ra.

Bước 2:
Trình bày thuật toán xử lý từng bước.

Bước 3:
Mô phỏng chạy với dữ liệu mẫu gồm record hợp lệ và record lỗi.

Sau đó mới sinh mã nguồn.

7. Output format

Trả lời theo đúng thứ tự:

Edge Case Analysis
Algorithm Dry Run
TransactionDTO
TransactionParser
Sample Log Output

Mã nguồn phải đầy đủ import và có thể biên dịch bằng Java 17.

3. Minh chứng phản hồi AI (mô phỏng)
Edge Case Analysis
1. JSON malformed
2. Missing id
3. Blank id
4. amount <= 0
5. amount contains alphabetic characters
6. status not in SUCCESS/FAILED
7. invalid transactionDate
8. null fields
9. mixed valid and invalid records
Algorithm Dry Run
Step 1:
Read raw JSON using ObjectMapper.

Step 2:
Convert JSON array into JsonNode list.

Step 3:
For each transaction node:

  Validate id.
  Validate amount.
  Validate status.
  Validate transactionDate.

Step 4:
If validation fails:
   log warning
   continue

Step 5:
Create TransactionDTO.

Step 6:
Add DTO into result list.

Step 7:
Return result list.
TransactionDTO
package com.bank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
TransactionParser
package com.bank.parser;

import com.bank.dto.TransactionDTO;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private static final Logger logger =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper =
            new ObjectMapper();

    public List<TransactionDTO> parseTransactions(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            if (!root.isArray()) {
                logger.error("Input JSON is not an array.");
                return result;
            }

            for (JsonNode node : root) {

                try {

                    String id =
                            node.path("id").asText("").trim();

                    if (id.isEmpty()) {
                        logger.warn("Invalid transaction id.");
                        continue;
                    }

                    String amountText =
                            node.path("amount").asText();

                    BigDecimal amount =
                            new BigDecimal(amountText);

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        logger.warn("Amount must be greater than zero.");
                        continue;
                    }

                    String status =
                            node.path("status").asText();

                    if (!"SUCCESS".equals(status)
                            && !"FAILED".equals(status)) {

                        logger.warn("Invalid status: {}", status);
                        continue;
                    }

                    String dateText =
                            node.path("transactionDate").asText();

                    LocalDateTime localDateTime =
                            LocalDateTime.parse(dateText);

                    result.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    localDateTime
                            )
                    );

                } catch (NumberFormatException ex) {

                    logger.error(
                            "Amount parsing error: {}",
                            ex.getMessage()
                    );

                } catch (DateTimeParseException ex) {

                    logger.error(
                            "Date parsing error: {}",
                            ex.getMessage()
                    );

                } catch (Exception ex) {

                    logger.error(
                            "Transaction skipped: {}",
                            ex.getMessage()
                    );

                }
            }

        } catch (JsonProcessingException ex) {

            logger.error(
                    "JSON parsing failed: {}",
                    ex.getMessage()
            );
        }

        return result;
    }
}