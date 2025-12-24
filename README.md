
# 🎄 Grand Luxury Tree

[![Contributors](https://img.shields.io/github/contributors/electronicminer/gesture-Christmas_tree-3d_with_photo?color=dark-green)](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo/graphs/contributors)

Xin chào! Đây là một dự án nhỏ được tạo ra để chúc mừng Giáng sinh. ✨

Ban đầu chỉ muốn vẽ một cây thông Noel 3D bình thường, nhưng cảm thấy chưa đủ thú vị, nên đã thêm **nhận diện cử chỉ** và **hiệu ứng hạt**. Bây giờ bạn có thể điều khiển cây này "từ xa" qua webcam và treo những bức ảnh yêu thích của mình lên.

Mặc dù chỉ có vài trăm dòng code, nhưng hiệu ứng hình ảnh rất ấn tượng (đặc biệt là trên màn hình lớn).

Nhấp vào liên kết bên dưới để truy cập trực tiếp:
https://electronicminer.github.io/gesture-Christmas_tree-3d_with_photo/christmas_tree_touch&gesture.html

<img width="2559" height="1439" alt="image" src="https://github.com/user-attachments/assets/45f3ec57-00b5-4989-b3b2-484772ad95cf" />


## 🤔 Đây là gì? (Giới thiệu)

Đây không phải là một tấm thiệp web tĩnh. Đây là một cây thông động được tạo từ **hàng nghìn hạt**.
Tôi đã tích hợp Google MediaPipe, vì vậy nó có thể hiểu cử chỉ của bạn.

* **Hiệu ứng hạt**: Cây sẽ "thở", xoay và có thể nổ tung thành vô số ngôi sao.
* **Điều khiển từ xa**: Không cần chuột, chỉ cần vẫy tay trước webcam là có thể điều khiển (cảm giác như Doctor Strange).
* **Treo kỷ niệm**: Nhấp vào nút ở góc trên bên phải để tải ảnh lên, chúng sẽ trở thành những tấm ảnh Polaroid có khung vàng, bay xung quanh cây.
* **Thẩm mỹ tối giản**: Chỉ có màu đen và vàng, không có trang trí rườm rà, tập trung vào "cảm giác cao cấp".
<img width="2557" height="1291" alt="image" src="https://github.com/user-attachments/assets/d7d31b4c-bf4d-49b2-b922-79813bbddba5" />

<img width="2559" height="1294" alt="image" src="https://github.com/user-attachments/assets/d7e4e982-3042-449d-8898-105048aeac1d" />


## 🛠️ Đã sử dụng công nghệ gì? (Công nghệ)

Hoàn toàn là phép thuật frontend, không sử dụng framework phức tạp:
* **Three.js** - Xử lý render 3D và hệ thống hạt.
* **MediaPipe** - Xử lý nhận diện cử chỉ (công cụ này rất mạnh).
* **JavaScript thuần (ES Modules)** - Viết logic cốt lõi bằng tay.

## 🎮 Cách chơi? (Điều khiển)

Lần đầu chơi nên bật loa (mặc dù chưa có nhạc nền, nhưng bạn có thể tự bật bài Jingle Bells 🎵).

### 🖐️ Chế độ cử chỉ (Điểm quan trọng!)
Đảm bảo trình duyệt cho phép sử dụng webcam, sau đó:
1.  **Mở lòng bàn tay (🖐️)**: Đây là "chế độ nổ tung"! Cây sẽ tách ra thành tinh vân, bạn có thể xoay góc nhìn.
2.  **Nắm chặt tay (✊)**: Thu lại! Các hạt sẽ tụ lại thành cây thông Noel.
3.  **Chụm ngón tay (🤏)**: Giống như đang véo một thứ gì đó, nó sẽ ngẫu nhiên chọn một bức ảnh và phóng to cho bạn xem.

### 🖱️ Dùng chuột
* Kéo trái để xoay, cuộn để phóng to/thu nhỏ.
* **Phím H**: Nhấn để ẩn tất cả UI, rất tốt để chụp màn hình hoặc quay video làm hình nền.

## 🚀 Chạy như thế nào? (Cách chạy)

⚠️ **Lưu ý:** Vì sử dụng ES Modules và quyền truy cập webcam, **tuyệt đối không được nhấp đúp vào `index.html` để mở**, trình duyệt sẽ báo lỗi (do chính sách CORS). Bạn phải khởi động một máy chủ cục bộ.

**Nếu bạn có VS Code (khuyến nghị):**
Cài đặt plugin `Live Server`, nhấp chuột phải vào `index.html` -> "Open with Live Server". Xong.

**Nếu bạn là người dùng Python:**
Mở terminal trong thư mục:
```bash
python -m http.server 8000
```

Sau đó truy cập `localhost:8000` trên trình duyệt.

**Nếu bạn quen với Node.js:**

```bash
npx http-server .
```



**Merry Christmas\! 🎅**
Nếu bạn thấy dự án này thú vị, hãy Star, hoặc Fork để chỉnh sửa thành màu sắc bạn thích!

Đã thêm hỗ trợ trang web trên thiết bị di động
## Contributors ✨

Cảm ơn tất cả các nhà phát triển đã đóng góp cho dự án này:

<a href="https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=electronicminer/gesture-Christmas_tree-3d_with_photo" />
</a>

## 📊 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=electronicminer/gesture-Christmas_tree-3d_with_photo&type=Date)](https://star-history.com/#electronicminer/gesture-Christmas_tree-3d_with_photo&Date)
