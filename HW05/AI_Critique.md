# Tạo API spec
- Output của AI tạo ra đầy đủ, không có lỗi nhưng vẫn bị thừa thông tin so với prompt yêu cầu do AI vẫn nhớ ngữ cảnh của phiên hiện tại. 

# Tạo data
AI tạo dữ liệu không hoàn thiện số sản phẩm thì chỉ có 5 nhưng trong test lại có productId lên đến 10. Nguyên nhân là không cung cấp số lượng sản phẩm cho AI dẫn đến AI tự giả định và sinh dữ liệu theo giả định. Kết quả này có thể chấp nhận để sử dụng thì cần thêm dữ liệu cho 5 sản phẩm nữa. Vì vậy khi tạo dữ liệu nên cho AI biết trước dữ liệu nào có trong database thì AI sẽ tạo ra dữ liệu chuẩn hơn và không cần phải sửa dữ liệu

# Tạo test file
- Khi tạo file 23120027_load_20261201.jmx AI tạo dùng đến 2 loại report bị dư. Nguyên nhân là không có yêu cầu gì trong prompt đối với report nên AI tự động quyết định. Kết quả này có thể chấp nhận chỉ cần xóa 1 loại. Tương tự file 23120027_stress_20261201.jmx và 23120027_spike_20261201.jmx cũng bị vấn đề này. 
Nên với file 23120027_stress_20261201.jmx cũng sửa tương tự load xóa report có rồi.
Còn với file 23120027_spike_20261201.jmx xóa cả 2 listener và thêm listener View Result Tree. 

- Các file test đếu có tên test plan không đúng nguyên nhân là do AI được đưa thông tin giả định rồi tiếp tục sử dụng thông tin giả định làm đầu vào. Nên yêu cầu tên test plan trog prompt để AI tạo đúng. 

- Các file test chỉ assert dựa vào status code. Không có kiểm tra dữ liệu. Thêm response assertion cho test. Và flow AI viết không có query lại để kiểm tra status. Không có kiểm tra logic hoạt động. 

- Các flow mới sau khi sửa:
03.1 – GET /api/products/:id: nằm sau Add to Cart, có Auth header và JSON Extractor lấy product_price.
08 – GET /api/cart: gọi lại giỏ hàng sau khi cancel, có assert 200 và check giỏ hàng phải rỗng.
09 – GET /api/orders/${orderId}: có assert 200 và check status phải là canceled.

- Các check đã thêm: 
04 – POST /api/checkout: thêm JSR223 PreProcessor tính expected_total_amount = product_price × quantity.
05 – GET my-orders: thêm "Check access to other's order".
06 – GET order details: thêm "Check expect total amount".

và các check kiểm tra response của API. 

Khi yêu cầu AI tạo test plan nên đưa những assertion dùng trong từng API để AI tạo test đúng hơn. 
