# HW05 – Performance Testing

## 1. Thông tin cá nhân
**Họ và tên:** Nguyễn Hải Đăng 
**MSSV:** 23120027

## 2. Performance testing

### Các endpoint và luồng kiểm thử end to end

- **Luồng kiểm thử end to end:**  
Đăng nhập → thêm vào giỏ → đặt hàng → xem lịch sử & chi tiết đơn → hủy đơn	

- **Các endpoint kiểm thử:** 
| *API* | *Endpoint Groups* |
|---|---|
| POST /api/login | Auth-heavy |
| GET /api/cart | Read-heavy |
| GET /api/orders/my-orders | Read-heavy |
| GET /api/orders/:id | Read-heavy |
| POST /api/cart | Transactional |
| POST /api/checkout | Transactional |
| PUT /api/orders/:id/cancel | Transactional |

### Test data và test plan

Cấu trúc thư mục:

```text
performance-test
├── results
│   ├── load-test
│   ├── spike-test
│   └── stress-test
├── test-data
│   ├── load-test
│   │   ├── cart_items.csv
│   │   ├── orders.csv
│   │   └── users.csv
│   ├── spike-test
│   │   ├── cart_items.csv
│   │   ├── orders.csv
│   │   └── users.csv
│   ├── stress-test
│   │   ├── cart_items.csv
│   │   ├── orders.csv
│   │   └── users.csv
│   └── test-data-requirements.json
├── .gitignore
├── 23120027_load_20261201.jmx
├── 23120027_spike_20261201.jmx
└── 23120027_stress.20261201.jmx
```

- Test data của mỗi plan được lưu trong các thư mục riêng thành các file csv. Mỗi loại dữ liệu được lưu thành csv riêng. 
- Các file test .jmx được lưu cùng cấp với thư mục test data. Result la thư mục tạo ra để lưu các kết quả, báo cáo khi chạy test. Khi chạy test, test plan load dữ liệu cùng với plan chạy. 

### Test report

#### Load

- **Bằng chứng:** 
![alt text](image-17.png)

- **Report:** 
- Test plan này thực hiện tổng cộng 3500 sample trên 10 API endpoint. est pass 85.71%, fail 14.29%. Test fail ở API 06 - GET /api/orders/12013 do kiểm tra số tiền order không đúng với số tiền kỳ vọng. 
- Thời gian phản hồi trung bình của api API /api/checkout là cao nhất, API GET /api/cart có thời gian phản hồi trung bình thấp nhất. 

- **Summary Report:**
![alt text](image-19.png)

#### Stress

- **Bằng chứng:** 
![alt text](image-13.png)

- **Report:**
- Test plan này thực hiện tổng cộng 21000 sample trên 10 API endpoint. Test pass 85.71%, fail 14.29%. Test fail ở API 06 - GET /api/orders/12013 do kiểm tra số tiền order không đúng với số tiền kỳ vọng. Không phát hiện được lỗi do quá tải hệ thống.

- **Aggregate Report:**
![alt text](image-14.png)

#### Spike

- **Bằng chứng:**
![alt text](image-15.png)

- **Report:**
- Test plan này thực hiện tổng cộng 5250 sample trên 10 API endpoint. Test pass 85.71%, fail 14.29%. Test fail ở API 06 - GET /api/orders/12013 do kiểm tra số tiền order không đúng với số tiền kỳ vọng. Không phát hiện được lỗi do quá tải hệ thống.

- **View Results Tree:**
![alt text](image-16.png)

#### Determine the endurance threshold

Để tìm được endurance threshold thì chúng ta sẽ run load với các thông số khác bao gồm Loop sẽ là infinite và duration là 900 giây.

- **Bằng chứng:** 
![alt text](image-18.png)

- **Report** 
- Test plan này thực hiện tổng cộng 3500 sample trên 10 API endpoint. est pass 85.71%, fail 14.29%. Test fail ở API 06 - GET /api/orders/12013 do kiểm tra số tiền order không đúng với số tiền kỳ vọng. 
- Thời gian phản hồi trung bình của api API /api/checkout là cao nhất, API GET /api/cart có thời gian phản hồi trung bình thấp nhất. 

## 3. Đánh giá của AI

### Load

### Stress

### Spike

## 4. Continuous Performance Testing proposal (Disrupt)


## 5. References
ISTQB Foundation Level Syllabus (latest edition).
Hardman, P. (2025). A Post-AI Learning Taxonomy.
Fuster Rabella, M. (2025). OECD Education Working Paper No. 338.
Anthropic (2025). Building Reliable AI Test Agents — engineering blog.
DeepEval & Promptfoo documentation — LLM testing frameworks.
