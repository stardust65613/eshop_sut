-CPU: Intel(R) Core(TM) i5-1035G1 CPU @ 1.00GHz  
-OS: Microsoft Windows 11
-RAM: 8GB
-CPU Cores/Threads: 4 cores / 8 threads (Intel Ice Lake, thế hệ 10)
-CPU Boost Clock: tối đa 3.6 GHz
-Storage: SSD 256 GB
-Kiến trúc hệ thống: Dạng Client–Server trên cùng 1 máy (JMeter và ứng dụng đều chạy local)
-Target URL: http://localhost:3000
-Công cụ test: Apache JMeter (Thread Group: "Load Test - E2E User Workflow")
-Số lượng user đồng thời: 50
-Tổng số request: 3,500 (7 API x 500 lần)
-Throughput: ~14.3 requests/giây
-Dung lượng truyền tải: ~3.7 MB nhận, ~1.2 MB gửi
-Connect time trung bình: ~0.12 ms (do kết nối nội bộ localhost)
-Thời gian phản hồi trung bình: ~25.9 ms (p95: 23 ms, max: 4,061 ms)
-hostname: CCCCCC

Bằng chứng: 
![alt text](image.png)