# Installer of TeX Live — bản tải đa luồng

Fork từ [TeX-Live/installer](https://github.com/TeX-Live/installer) (nhánh `master`).

Đây là bản `install-tl` được tinh chỉnh để **tải các gói song song (đa luồng)** khi cài đặt TeX Live qua mạng, giúp cài nhanh hơn trên đường truyền chậm.

[![CI](https://github.com/TeX-Live/installer/actions/workflows/ci.yml/badge.svg)](https://github.com/TeX-Live/installer/actions/workflows/ci.yml)

## Thay đổi so với bản gốc

- Bật sẵn cơ chế **prefetch song song** của TeX Live (`TEXLIVE_PREFETCH=auto`): vừa cài vừa tải trước các gói, tối đa **16 luồng** tải đồng thời (bản gốc giới hạn 8).
- Thêm tùy chọn **`-threads N`** (viết tắt `-j N`) để chọn số luồng tải; đây là bí danh của `-prefetch N`.
- Có thể thêm hạn mức cache, ví dụ `-threads 12:512` = 12 luồng, tối đa 512 MB gói đã tải chờ cài.
- Các phần còn lại giữ nguyên như TeX Live gốc.

## Cách dùng

Yêu cầu: máy cần có ít nhất một trong các chương trình `aria2c`, `curl`, `wget` trong `PATH` để prefetch chạy song song (Windows 10/11 thường đã có sẵn `curl`). Nếu chỉ có LWP của Perl thì installer sẽ tải tuần tự như bình thường.

Unix:

```sh
./install-tl -threads 8            # 8 luồng tải song song
./install-tl -threads auto         # tự động theo số CPU, tối đa 16
./install-tl -threads 12:512       # 12 luồng, cache tối đa 512 MB
./install-tl -prefetch 8           # cú pháp gốc của TeX Live
./install-tl -threads 0            # tắt tải song song
```

Windows (CLI):

```bat
install-tl-windows.bat -no-gui -threads 8
```

Hoặc dùng biến môi trường:

```sh
TEXLIVE_PREFETCH=12 ./install-tl
```

Chọn số luồng phù hợp với số CPU/đường truyền; đừng đặt quá cao để tránh bị mirror giới hạn.

## Ghi chú

- Cơ chế prefetch song song đã có sẵn trong TeX Live; fork này nâng giới hạn `auto` từ 8 lên 16 luồng và thêm bí danh `-threads`/`-j`.
- Đây là bản mirror của kho TeX Live; các vấn đề về TeX Live xin gửi tới danh sách thư `tex-live@tug.org`.
