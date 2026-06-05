# Designing Data-Intensive Applications — Bản dịch tiếng Việt

Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** của **Martin Kleppmann** (O'Reilly, 2017).

> ⚠️ **Lưu ý bản quyền:** Đây là sách có bản quyền của O'Reilly. Bản dịch này được thực hiện **chỉ cho mục đích học cá nhân**, **không** dùng để phân phối công khai.

## Cách dịch

- Dịch **đầy đủ, không lược bỏ** từng câu (mỗi chương đều qua bước *verify* đối chiếu lại với bản gốc để đảm bảo không thiếu sót).
- **Giữ nguyên thuật ngữ chuyên ngành tiếng Anh**, kèm nghĩa tiếng Việt trong ngoặc ở lần xuất hiện đầu tiên.
- Ở những chỗ khó, có thêm đoạn **_giải thích in nghiêng_** với ví dụ/analogy đời thực (đây là phần bổ sung của người dịch, không thay thế bản dịch gốc).
- Giữ nguyên code, SQL, JSON, log; dịch đầy đủ caption các hình.
- **Phần References (tài liệu tham khảo) ở cuối mỗi chương được lược bỏ** (nằm ngoài phạm vi dịch); các marker `[số]` trong văn bản được giữ nguyên.

## Mục lục

### Phần I — Nền tảng của các Hệ thống Dữ liệu (Foundations of Data Systems)

1. [Ứng dụng Đáng tin cậy, Khả mở rộng và Dễ bảo trì](01-reliable-scalable-maintainable.md) — *Reliable, Scalable, and Maintainable Applications*
2. [Mô hình Dữ liệu và Ngôn ngữ Truy vấn](02-data-models-query-languages.md) — *Data Models and Query Languages*
3. [Lưu trữ và Truy xuất](03-storage-and-retrieval.md) — *Storage and Retrieval*
4. [Mã hóa và Tiến hóa](04-encoding-and-evolution.md) — *Encoding and Evolution*

### Phần II — Dữ liệu Phân tán (Distributed Data)

5. [Replication](05-replication.md) — *Replication (Nhân bản)*
6. [Partitioning](06-partitioning.md) — *Partitioning (Phân vùng)*
7. [Transactions](07-transactions.md) — *Transactions (Giao dịch)*
8. [Những rắc rối với Hệ thống Phân tán](08-trouble-with-distributed-systems.md) — *The Trouble with Distributed Systems*
9. [Tính nhất quán và Đồng thuận](09-consistency-and-consensus.md) — *Consistency and Consensus*

### Phần III — Dữ liệu Phái sinh (Derived Data)

10. [Batch Processing](10-batch-processing.md) — *Batch Processing (Xử lý theo lô)*
11. [Stream Processing](11-stream-processing.md) — *Stream Processing (Xử lý luồng)*
12. [Tương lai của các Hệ thống Dữ liệu](12-future-of-data-systems.md) — *The Future of Data Systems*
