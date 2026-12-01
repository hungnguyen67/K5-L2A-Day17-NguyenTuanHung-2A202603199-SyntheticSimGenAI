# Ảnh sinh bằng AI

- Model / công cụ: Ảnh được tạo bằng Stable Diffusion v1.5 qua thư viện Diffusers trên Google Colab với GPU T4, kích thước 768×432. XML hiện có 155 box nháp trên 25 ảnh và cần được kiểm tra, chỉnh sửa thủ công trước khi xem là nhãn cuối.
- Prompt (ghi các prompt đã dùng):

| Nhóm | Tình huống yêu cầu | Prompt đã dùng | Kết quả quan sát |
|---|---|---|---|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ trên đường dân cư Việt Nam. | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | Có người và xe lớn trong bối cảnh phố dân cư; một số ảnh chưa thể hiện rõ người bước ra từ sau xe buýt. |
| G2 | Đường Hà Nội ban đêm, mưa lớn, người đi bộ băng qua và mặt đường phản chiếu đèn. | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | Mặt đường ướt và ánh đèn nổi bật; nhiều ảnh thiếu người đi bộ rõ, một số xe bị nhòe. |
| G3 | Ngõ Việt Nam hẹp ban ngày, có xe đỗ và người đi bộ. | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | Thể hiện ngõ hẹp, nhà phố và người khá rõ; xe máy xuất hiện nhiều nhưng không thuộc lớp cần gán nhãn. |
| G4 | Đường Việt Nam có sương mù dày, có xe buýt, ô tô và người bên đường. | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | Sương mù thể hiện rõ; một số ảnh không có người hoặc xe đủ rõ để nhận diện và gán box. |
| G5 | Đường phố Việt Nam giờ cao điểm với xe buýt, ô tô và người đi bộ. | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | Cảnh đông và nhiều phương tiện; xe máy, người và ô tô chồng lấp khiến việc phân biệt, gán box khó hơn. |

- Số ảnh sinh ra: 25. Số ảnh giữ lại: 25, chia đều 5 ảnh cho mỗi nhóm G1–G5. Số lượng đáp ứng yêu cầu 20–30 ảnh và tối thiểu 4 ảnh mỗi nhóm; các nhãn tự động vẫn cần rà soát trước khi nộp.
- Lỗi thường gặp ở ảnh AI: G1 chưa phải ảnh nào cũng có trẻ em ló ra từ sau xe buýt; G2 thường nổi bật mặt đường ướt và đèn hơn người đi bộ, một số ảnh bị nhòe; G4 có ảnh chỉ thấy đường và sương, thiếu vật thể mục tiêu; G5 có nhiều xe máy, vật thể chồng lấp và góc nhìn cao. Ngoài ra, một số người/xe bị méo hoặc ở quá xa để tạo box đáng tin cậy. Cần bỏ box xe máy/xe đạp, xóa box nhầm lớp và bổ sung box mục tiêu bị bỏ sót khi rà XML.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Ảnh AI bổ sung nhiều bối cảnh đường phố Việt Nam như ngõ hẹp, phố mưa ban đêm, sương mù và giờ cao điểm. Đổi lại, góc camera và hình dạng vật thể không đồng nhất; ảnh có thể nhòe, méo hoặc không chứa đúng đối tượng trong prompt, nên nhãn tự động phải được kiểm tra. Ảnh CARLA có hình học, kích thước và góc camera ổn định hơn, cùng nhãn mô phỏng sẵn; tuy nhiên, lô review lặp lại bố cục xe buýt chắn đường và ít thể hiện mưa rõ. Hai nguồn có thể bổ sung nhau nếu loại ảnh AI lỗi và rà kỹ box trước khi huấn luyện.
