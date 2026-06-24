# **1\. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu**

## **1\. Vi phạm SRP (Single Responsibility Principle)**

Lớp `ReportGenerator` đang thực hiện cùng lúc 3 nhiệm vụ:

### **Đọc file**

BufferedReader r \= new BufferedReader(new FileReader(f));

### **Xử lý nghiệp vụ**

if (p\[2\].equals("COMPLETED")) {

    double amt \= Double.parseDouble(p\[1\]);

    ...

}

### **Ghi báo cáo**

PrintWriter w \= new PrintWriter(new FileWriter(out));

\=\> Một thay đổi ở bất kỳ phần nào cũng làm ảnh hưởng toàn bộ class.

---

## **2\. Tên biến không có ý nghĩa**

String l;

double t;

BufferedReader r;

PrintWriter w;

String\[\] p;

Khó đọc và khó bảo trì.

Nên đổi thành:

line

totalAmount

reader

writer

columns

---

## **3\. Không xử lý ngoại lệ an toàn**

throws Exception

Bắt quá rộng.

Ngoài ra:

Double.parseDouble(...)

có thể phát sinh:

NumberFormatException

làm chương trình dừng hoàn toàn.

---

## **4\. Không kiểm tra dữ liệu đầu vào**

Có thể lỗi:

p\[2\]

nếu dòng CSV thiếu cột.

Ví dụ:

ORD01,120

\=\> ArrayIndexOutOfBoundsException

---

## **5\. Quản lý tài nguyên thủ công**

r.close();

w.close();

Nếu exception xảy ra trước đó:

close()

không được gọi.

Nên dùng:

try-with-resources

---

## **6\. Logging sai chuẩn doanh nghiệp**

System.out.println(...)

Không có:

* Log level  
* Trace  
* Correlation  
* Monitoring

---

## **7\. Hardcode logic**

COMPLETED

100

Khó thay đổi khi nghiệp vụ thay đổi.

---

# **2\. Refinement Chain gồm 3 vòng**

## **Vòng 1 – Robustness**

Bạn là Senior Java Engineer.

Hãy refactor đoạn mã dưới đây với mục tiêu tăng độ ổn định (Robustness).

Yêu cầu:

1. Giữ nguyên hành vi nghiệp vụ hiện tại.  
2. Bổ sung kiểm tra:  
   * filePath null hoặc rỗng  
   * outputPath null hoặc rỗng  
   * dòng dữ liệu CSV không đủ cột  
3. Xử lý NumberFormatException khi parse amount.  
4. Xử lý IOException an toàn.  
5. Nếu một dòng dữ liệu bị lỗi:  
   * bỏ qua dòng đó  
   * tiếp tục xử lý các dòng còn lại  
   * không làm sập chương trình.  
6. Sử dụng try-with-resources.  
7. Không dùng catch(Exception).  
8. Giải thích từng thay đổi trước khi sinh code.

---

## **Vòng 2 – Clean Code & SRP**

Tiếp tục cải tiến phiên bản ở vòng 1\.

Mục tiêu: Clean Code và Single Responsibility Principle.

Yêu cầu:

1. Tách logic thành các lớp hoặc phương thức riêng:  
   * FileReaderService  
   * ReportCalculationService  
   * ReportWriterService  
2. Mỗi lớp chỉ đảm nhiệm một trách nhiệm.  
3. Đổi tên toàn bộ biến theo chuẩn CamelCase có ý nghĩa rõ ràng.

Ví dụ:

* r \-\> reader  
* w \-\> writer  
* l \-\> line  
* p \-\> columns  
* t \-\> totalAmount  
4. Loại bỏ các if lồng nhau không cần thiết bằng Guard Clause.  
5. Tạo model OrderRecord.  
6. Mã nguồn phải dễ unit test.  
7. Giải thích SRP được áp dụng như thế nào trước khi sinh code.

---

## **Vòng 3 – Logging & Context Tuning**

Tiếp tục cải tiến phiên bản ở vòng 2\.

Mục tiêu: Chuẩn doanh nghiệp (Enterprise Grade).

Yêu cầu:

1. Tích hợp Lombok:  
   * @Slf4j  
   * @RequiredArgsConstructor nếu phù hợp  
2. Thay toàn bộ System.out.println bằng log.info(), log.warn(), log.error().  
3. Log các trường hợp:  
   * bắt đầu xử lý file  
   * bỏ qua dòng lỗi  
   * ghi báo cáo thành công  
   * lỗi IO  
4. Không hardcode:  
   * trạng thái COMPLETED  
   * ngưỡng 100  
5. Chuyển các giá trị trên thành tham số truyền vào hoặc cấu hình.  
6. Tuân thủ Java 17\.  
7. Sinh mã nguồn hoàn chỉnh cuối cùng.

# **3\. Mã nguồn Java hoàn chỉnh sau tối ưu**

## **OrderRecord.java**

public record OrderRecord(

        String orderId,

        double amount,

        String status

) {

}

---

## **ReportSummary.java**

import java.util.List;

public record ReportSummary(

        double totalAmount,

        List\<String\> orderIds

) {

}

---

## **FileReaderService.java**

import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;

import java.io.IOException;

import java.nio.file.Files;

import java.nio.file.Path;

import java.util.ArrayList;

import java.util.List;

@Slf4j

public class FileReaderService {

    public List\<OrderRecord\> readOrders(Path filePath) throws IOException {

        List\<OrderRecord\> orders \= new ArrayList\<\>();

        try (BufferedReader reader \= Files.newBufferedReader(filePath)) {

            String line;

            while ((line \= reader.readLine()) \!= null) {

                String\[\] columns \= line.split(",");

                if (columns.length \< 3\) {

                    log.warn("Skipping invalid row: {}", line);

                    continue;

                }

                try {

                    String orderId \= columns\[0\].trim();

                    double amount \= Double.parseDouble(columns\[1\].trim());

                    String status \= columns\[2\].trim();

                    orders.add(

                            new OrderRecord(

                                    orderId,

                                    amount,

                                    status

                            )

                    );

                } catch (NumberFormatException ex) {

                    log.warn(

                            "Skipping row due to invalid amount: {}",

                            line

                    );

                }

            }

        }

        return orders;

    }

}

---

## **ReportCalculationService.java**

import java.util.ArrayList;

import java.util.List;

public class ReportCalculationService {

    public ReportSummary calculate(

            List\<OrderRecord\> orders,

            String targetStatus,

            double minimumAmount

    ) {

        double totalAmount \= 0;

        List\<String\> orderIds \= new ArrayList\<\>();

        for (OrderRecord order : orders) {

            if (\!targetStatus.equals(order.status())) {

                continue;

            }

            if (order.amount() \<= minimumAmount) {

                continue;

            }

            totalAmount \+= order.amount();

            orderIds.add(order.orderId());

        }

        return new ReportSummary(

                totalAmount,

                orderIds

        );

    }

}

---

## **ReportWriterService.java**

import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

import java.io.PrintWriter;

import java.nio.file.Files;

import java.nio.file.Path;

@Slf4j

public class ReportWriterService {

    public void writeReport(

            Path outputPath,

            ReportSummary summary

    ) throws IOException {

        try (PrintWriter writer \=

                     new PrintWriter(

                             Files.newBufferedWriter(outputPath)

                     )) {

            writer.println(

                    "Total: " \+ summary.totalAmount()

            );

            for (String orderId : summary.orderIds()) {

                writer.println(

                        "Order ID: " \+ orderId

                );

            }

        }

        log.info(

                "Report generated successfully at {}",

                outputPath

        );

    }

}

---

## **ReportGenerator.java**

import lombok.RequiredArgsConstructor;

import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

import java.nio.file.Path;

import java.util.List;

import java.util.Objects;

@Slf4j

@RequiredArgsConstructor

public class ReportGenerator {

    private final FileReaderService fileReaderService;

    private final ReportCalculationService calculationService;

    private final ReportWriterService writerService;

    public void generateReport(

            String inputFilePath,

            String outputFilePath,

            String targetStatus,

            double minimumAmount

    ) {

        Objects.requireNonNull(

                inputFilePath,

                "inputFilePath cannot be null"

        );

        Objects.requireNonNull(

                outputFilePath,

                "outputFilePath cannot be null"

        );

        try {

            log.info(

                    "Start processing file {}",

                    inputFilePath

            );

            List\<OrderRecord\> orders \=

                    fileReaderService.readOrders(

                            Path.of(inputFilePath)

                    );

            ReportSummary summary \=

                    calculationService.calculate(

                            orders,

                            targetStatus,

                            minimumAmount

                    );

            writerService.writeReport(

                    Path.of(outputFilePath),

                    summary

            );

            log.info(

                    "Processing completed successfully"

            );

        } catch (IOException ex) {

            log.error(

                    "Failed to generate report",

                    ex

            );

        }

    }

}

## **Kết quả sau tối ưu**

*  Áp dụng SRP hoàn chỉnh.  
*  Tách đọc file, tính toán, ghi file thành các service riêng.  
*  Dùng `try-with-resources`.  
*  Xử lý `IOException` và `NumberFormatException`.  
*  Không làm sập luồng khi gặp dòng lỗi.  
*  Thay `System.out.println()` bằng `@Slf4j`.  
*  Loại bỏ hardcode bằng tham số động.  
*  Dễ unit test, mở rộng và bảo trì theo chuẩn doanh nghiệp Java/Spring Boot.

