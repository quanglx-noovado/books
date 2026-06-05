# Concurrency in Go — Bản dịch tiếng Việt

Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017).

> ⚠️ **Bản quyền:** Đây là sách O'Reilly có bản quyền. Bản dịch này chỉ dùng cho **mục đích học cá nhân**, không phân phối công khai.

Phong cách: dịch **đầy đủ, không lược bỏ** (mọi câu/đoạn/dòng code/bảng của bản gốc đều được dịch, đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh (goroutine, channel, deadlock, work stealing...), kèm giải thích _in nghiêng_ bằng ví dụ đời thực; giữ nguyên code block Go.

## Mục lục

| Ch | Nội dung | File |
|----|----------|------|
| 1 | An Introduction to Concurrency (Giới thiệu về Concurrency) | [01-introduction-to-concurrency.md](01-introduction-to-concurrency.md) |
| 2 | Modeling Your Code: CSP (Mô hình hóa code: CSP) | [02-modeling-your-code-csp.md](02-modeling-your-code-csp.md) |
| 3 | Go's Concurrency Building Blocks (Các khối xây dựng Concurrency) | [03-concurrency-building-blocks.md](03-concurrency-building-blocks.md) |
| 4 | Concurrency Patterns in Go (Các mẫu Concurrency) | [04-concurrency-patterns.md](04-concurrency-patterns.md) |
| 5 | Concurrency at Scale (Concurrency ở quy mô lớn) | [05-concurrency-at-scale.md](05-concurrency-at-scale.md) |
| 6 | Goroutines and the Go Runtime (Goroutine và Go Runtime) | [06-goroutines-and-runtime.md](06-goroutines-and-runtime.md) |

✅ Đã dịch xong cả 6 chương. _(Appendix — phụ lục liệt kê công cụ/lệnh — chưa dịch; có thể bổ sung nếu cần.)_

## Nội dung từng chương (tóm lược)

- **Ch1**: vì sao concurrency khó — race condition, atomicity, memory access synchronization, deadlock/livelock/starvation.
- **Ch2**: concurrency vs parallelism, CSP (Communicating Sequential Processes), triết lý của Go.
- **Ch3**: goroutine, gói sync (WaitGroup, Mutex/RWMutex, Cond, Once, Pool), channel, select, GOMAXPROCS.
- **Ch4**: confinement, for-select, ngăn rò rỉ goroutine, or-channel, error handling, pipeline, fan-out/fan-in, or-done/tee/bridge-channel, queuing, gói context.
- **Ch5**: error propagation, timeout & cancellation, heartbeat, replicated requests, rate limiting, healing goroutine.
- **Ch6**: cách Go runtime lập lịch goroutine — work stealing, task vs continuation stealing.
