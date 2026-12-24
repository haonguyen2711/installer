# Installer of TeX Live — ping mirror gần nhất & tải đa luồng

Fork từ [TeX-Live/installer](https://github.com/TeX-Live/installer) (nhánh `master`).

Đây là bản `install-tl` được tinh chỉnh để **tự ping chọn mirror CTAN gần nhất** và **tải nhiều gói song song (đa luồng)** khi cài đặt TeX Live qua mạng, giúp cài nhanh hơn trên đường truyền chậm.

[![Build parallel installer](https://github.com/haonguyen2711/installer/actions/workflows/build.yml/badge.svg)](https://github.com/haonguyen2711/installer/actions/workflows/build.yml)

## Thay đổi so với bản gốc

- **Tự động ping mirror**: khi mirror được chọn tự động (mặc định, `-location ctan` hoặc `-location https://mirror.ctan.org`), installer ping toàn bộ mirror CTAN trong `ctan-mirrors.pl` song song (một lệnh `curl` HTTP tối đa 32 kết nối, timeout 2,5 giây; nếu không có `curl` thì fallback sang TCP connect), in bảng xếp hạng độ trễ và chọn mirror gần nhất. Tắt bằng `-no-ping-mirror`; mirror chỉ định rõ bằng `-location URL` luôn được dùng nguyên vẹn.
- Bật sẵn cơ chế **prefetch song song** của TeX Live (`TEXLIVE_PREFETCH=auto`): vừa cài vừa tải trước nhiều gói cùng lúc, tối đa **16 luồng** tải đồng thời (bản gốc giới hạn 8).
- Thêm tùy chọn **`-threads N`** (viết tắt `-j N`) để chọn số luồng tải; đây là bí danh của `-prefetch N`.
- Có thể thêm hạn mức cache, ví dụ `-threads 12:512` = 12 luồng, tối đa 512 MB gói đã tải chờ cài.
- Các phần còn lại giữ nguyên như TeX Live gốc.

## Cách dùng

Yêu cầu: máy cần có ít nhất một trong các chương trình `aria2c`, `curl`, `wget` trong `PATH` để prefetch chạy song song (Windows 10/11 và bản zip của installer đã có sẵn `curl`/`wget`). Nếu chỉ có LWP của Perl thì installer sẽ tải tuần tự như bình thường.

Unix:

```sh
./install-tl -threads 8            # 8 luồng tải song song, tự ping mirror gần nhất
./install-tl -threads auto         # tự động theo số CPU, tối đa 16
./install-tl -threads 12:512       # 12 luồng, cache tối đa 512 MB
./install-tl -prefetch 8           # cú pháp gốc của TeX Live
./install-tl -threads 0            # tắt tải song song
./install-tl -no-ping-mirror       # tắt ping, dùng mirror.ctan.org như gốc
./install-tl -location ctan -threads auto   # ping mirror rồi tải đa luồng
```

Windows (CLI):

```bat
install-tl-windows.bat -no-gui -threads 8
install-tl-windows.bat -no-gui -texdir D:\texlive\2026 -threads auto
```

Hoặc dùng biến môi trường:

```sh
TEXLIVE_PREFETCH=12 ./install-tl
```

Khi ping, installer in ra các mirror gần nhất và độ trễ (ms) trước khi tải; thêm `-v -v` để xem toàn bộ danh sách mirror phản hồi. Chọn số luồng phù hợp với số CPU/đường truyền; đừng đặt quá cao để tránh bị mirror giới hạn.

## Ghi chú

- Cơ chế prefetch song song đã có sẵn trong TeX Live; fork này nâng giới hạn `auto` từ 8 lên 16 luồng, thêm bí danh `-threads`/`-j`, và thêm bước ping chọn mirror gần nhất.
- Đây là bản mirror của kho TeX Live; các vấn đề về TeX Live xin gửi tới danh sách thư `tex-live@tug.org`.
