# Hệ thống Tính toán Đa bên (MPC) sử dụng Threshold Signature Scheme

Dự án này triển khai một hệ thống Tính toán Đa bên (MPC) sử dụng Threshold Signature Scheme (TSS) dựa trên thư viện [binance/tss-lib](https://github.com/bnb-chain/tss-lib). Hệ thống cho phép nhiều bên tham gia cùng tạo và sử dụng một khóa riêng tư được chia sẻ để ký các giao dịch một cách an toàn.

## Tính năng

- **Tạo khóa (Key Generation)**: Triển khai cơ chế tạo khóa 2-trên-3, nơi ba bên tham gia vào quá trình tạo khóa phân tán.
- **Ký (Signing)**: Cho phép bất kỳ 2 trong số 3 bên tham gia ký một thông điệp mà không cần tiết lộ phần khóa riêng tư của họ.
- **Xác minh (Verification)**: Xác minh tính hợp lệ của chữ ký được tạo bởi quá trình ký MPC.
- **Xử lý lỗi**: Xử lý các lỗi phù hợp trong quá trình tạo khóa, ký và xác minh.

## Yêu cầu

- Go 1.18+
- Git

## Cài đặt

1. Clone dự án:
   ```
   git clone https://github.com/nguyenbatam/mpc_project.git
   cd tss-mpc
   ```

2. Cài đặt các phụ thuộc:
   ```
   go mod download
   ```

## Sử dụng

### Tạo khóa

Lệnh sau sẽ mô phỏng quá trình tạo khóa TSS 2-trên-3:
