# Dựng phim Vô Tri

Ứng dụng dựng phim nhỏ cho Windows, chạy không cần mạng: cắt ghép nhiều dòng, phụ đề, lồng tiếng, xuất MP4. Có tự động làm phụ đề tiếng Việt và tách giọng nói khỏi nhạc + tiếng động, xử lý ngay trên máy.

## Tải về

**[Tải bộ cài cho Windows (239 MB)](https://github.com/tunguyen0592/dung-phim-vo-tri/releases/latest/download/Cai_dat_Dung_phim_Vo_Tri.exe)**

Cần Windows 10 hoặc 11, loại 64-bit.

## Cài đặt

1. Mở tệp vừa tải.
2. Nếu Windows hiện bảng "Windows protected your PC", bấm **More info** rồi **Run anyway**. Bộ cài chưa có chữ ký số nên Windows cảnh báo.
3. Bấm tiếp tới hết, rồi mở ứng dụng bằng biểu tượng ngoài màn hình.

Kiểm tra tệp tải đúng (SHA-256):

```
7459d50f331ed63c3208f6f4a9538a960b9f19d1b19197a059f54db6c2cf2bdc
```

## Chuyển dự án sang máy khác

Menu góc trái, chọn **Xuất dự án đang mở**, chép tệp `.zip` sang máy kia rồi chọn **Nhập dự án**.

## Thành phần dùng lại

- [Electron](https://www.electronjs.org/), MIT
- [Mediabunny](https://mediabunny.dev/), MPL 2.0
- [ONNX Runtime Web](https://onnxruntime.ai/), MIT
- [MRX](https://github.com/merlresearch/cocktail-fork-separation) để tách giọng, MIT, Mitsubishi Electric Research Laboratories
- [VietASR Zipformer](https://huggingface.co/zzasdf/viet_iter3_pseudo_label) để nhận dạng tiếng Việt, Apache 2.0
