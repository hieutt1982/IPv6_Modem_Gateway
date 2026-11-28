# IPv6 Modem Gateway 0.8.0 – Universal TCP Tunnel

## Mục tiêu
Android B/PC truy cập dịch vụ TCP trên modem hoặc thiết bị LAN thông qua IPv6 Cellular của Android A. Tunnel không phân biệt HTTP, HTTPS, Telnet, SSH hay giao thức ứng dụng khác. Người dùng chỉ chọn PORT TCP đích.

## Nguyên tắc
- Android A mở một Gateway TCP trên IPv6 Cellular (mặc định `8080`).
- Proxy Server cấp một Relay Port riêng cho mỗi cặp Android A.
- Khi đăng ký Proxy, APK gửi kèm `targetPort` đang chọn. Proxy gửi header định tuyến nội bộ `VNT1` + 2 byte PORT đích trước luồng dữ liệu.
- APK đọc và loại bỏ header định tuyến, mở socket tới `modemHost:targetPort` qua `wifiNetwork.getSocketFactory()`, sau đó relay byte nguyên bản hai chiều.
- Header chỉ nằm giữa Proxy và APK; dữ liệu HTTP/TLS/Telnet/SSH của ứng dụng không bị phân tích, giải mã hoặc sửa đổi.
- Kết nối trực tiếp vào IPv6 Gateway (không qua Proxy) vẫn tương thích: APK dùng PORT đang cấu hình và giữ nguyên các byte đầu nhận được.

## PORT có thể dùng
Ví dụ `80` (HTTP), `443` (HTTPS), `23` (Telnet), `22` (SSH), `7547` hoặc bất kỳ TCP port nào thiết bị đích đang mở. Các tên HTTPS/TELNET trên giao diện chỉ là lựa chọn nhanh để đặt PORT phổ biến; bộ relay luôn là TCP thuần.

## Luồng kết nối qua Proxy
1. Android A kết nối Wi-Fi modem và bật dữ liệu di động.
2. Nhập IP đích (mặc định `192.168.1.1`), PORT đích và Gateway Port (mặc định `8080`).
3. Nhấn LƯU CẤU HÌNH, sau đó KHỞI ĐỘNG GATEWAY.
4. Sao chép link Proxy trong APK và mở link đó. Proxy đăng ký IPv6, Gateway Port và targetPort, sau đó cấp Relay Port.
5. Android B/PC kết nối tới `ProxyHost:RelayPort` bằng client phù hợp với dịch vụ đích.
6. Proxy mở TCP tới `AndroidA-IPv6:GatewayPort`, gửi header `VNT1 + targetPort`, rồi chuyển tiếp byte hai chiều.
7. APK kết nối qua Wi-Fi tới `modemHost:targetPort` và chuyển tiếp byte hai chiều.

## Đổi PORT đích
Đổi PORT trong APK, lưu cấu hình, sau đó sao chép và mở lại link Proxy để cập nhật `targetPort` cho cặp đó. Mỗi cặp Android A hiện có một Relay Port và một PORT đích đang chọn tại một thời điểm. Nếu cần nhiều PORT đích đồng thời trên cùng một cặp, cần mở rộng thành nhiều Relay Port/service mapping riêng.

## Tương thích trực tiếp
Kết nối thẳng tới `[IPv6-Android-A]:GatewayPort` không gửi header định tuyến; APK sẽ dùng PORT modem đang lưu trong cấu hình.

## Bảo mật và giới hạn
- Tunnel TCP không tự mã hóa. HTTPS vẫn mã hóa đầu cuối theo TLS của modem; HTTP/Telnet không mã hóa. Nên đặt Proxy sau firewall/ACL hoặc bổ sung xác thực cho Relay Port trước khi triển khai công khai.
- Với HTTPS passthrough, trình duyệt vẫn có thể cảnh báo chứng chỉ tự ký hoặc tên miền không khớp. Tunnel không thay đổi chứng chỉ hay Host/SNI.
- Telnet/SSH chỉ hoạt động nếu dịch vụ tương ứng được bật trên thiết bị đích.
- Android A phải còn kết nối Wi-Fi tới thiết bị đích và có IPv6 Cellular có thể truy cập từ Proxy.

## Build
Mở thư mục `IPv6_Modem_Gateway` bằng Android Studio hoặc dùng GitHub Actions hiện có để build `assembleDebug`.
