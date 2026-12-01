# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang phần lớn mặt đường, một người đi bộ băng ngay phía trước. Cảnh là ban đêm và mặt đường phản sáng, nhưng không thấy mưa rơi rõ nên chưa thể hiện đủ S-01.
- Nhận xét nhãn: Box xe buýt và người đi bộ ôm khá sát phần nhìn thấy; hai đối tượng chính dễ nhận biết. Các xe/người khuất hoàn toàn có `bbox=null`, phù hợp để không dùng làm box huấn luyện.
- Cần cải thiện kịch bản: Giữ bố cục xe buýt chắn tầm nhìn nhưng tăng mưa nhìn thấy được (hạt mưa, nước bắn hoặc vệt gạt mưa) và thêm vài frame người vừa ló khỏi đầu xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm sát bức tường, chiếm gần hết khung hình; người đi bộ ở cạnh phải xe, tư thế cúi/nghiêng. Ánh sáng tối, đường có phản quang nhưng không thấy mưa rõ.
- Nhận xét nhãn: Box bus và person khớp với phần nhìn thấy; người vẫn được tách khỏi thân xe. Không thấy xe khác đủ rõ để cần box trong ảnh này.
- Cần cải thiện kịch bản: Thêm khoảng trống giữa xe buýt và tường để tạo nhiều mức che khuất, đồng thời sinh các tư thế người đi bộ đang bước ngang thay vì chỉ đứng sát xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt chắn ngang làn đường, người đi bộ nhỏ hơn và ở gần phần đầu xe. Có đèn đường và nhà phía sau nhưng không có dấu hiệu mưa rõ.
- Nhận xét nhãn: Box bus và person bao đúng các đối tượng nhìn thấy; người khá nhỏ so với xe nhưng vẫn rõ trong ảnh gốc. Không có nhãn xe khác nhìn thấy rõ.
- Cần cải thiện kịch bản: Bổ sung frame người đi từ sau thân xe ra giữa làn, với nhiều khoảng cách tới camera; giữ một số frame người nhỏ để kiểm tra khả năng nhận diện vật thể xa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt bị cây và tường đá bao quanh, người đi bộ ở bên trái xe; có một ô tô nhỏ ở xa bên phải. Bối cảnh tối, không thấy mưa rơi.
- Nhận xét nhãn: Box bus/person và box ô tô xa bên phải có vẻ khớp với vật thể nhìn thấy; ô tô nhỏ nên vẫn là ca khó. Mask xe buýt cần được xem ở ảnh gốc vì có tán cây chồng lên mép trên.
- Cần cải thiện kịch bản: Tạo thêm cảnh mưa rõ trên nền đường và kính xe; tăng số frame có xe con ở các vị trí, kích thước và mức che khuất khác nhau.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần, bị cắt sát mép trái và gần kín chiều ngang; người đi bộ ở ngay trước thân xe. Mặt đường sáng phản chiếu nhưng không thấy mưa rõ.
- Nhận xét nhãn: Box bus và person nhìn chung sát vật thể. Nhãn ô tô chỉ còn dải rất mỏng (77×5 px, visibility 0.01), không hữu ích cho nhận diện; nên loại hoặc chỉ giữ nếu mục tiêu là kiểm tra vật thể gần như bị che hoàn toàn.
- Cần cải thiện kịch bản: Giữ một ít ảnh cận làm ca biên, nhưng thêm nhiều ảnh thấy trọn xe buýt và người; sinh mưa nhìn thấy được thay vì chỉ dùng mặt đường bóng.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt đỗ chắn đường trước dãy nhà, một người đi bộ đứng gần bánh xe. Cảnh đêm khá tối, không thấy mưa.
- Nhận xét nhãn: Box bus/person ôm đúng hai đối tượng chính; người không bị xe che đáng kể. Không có xe khác hiện rõ trong khung hình để đối chiếu nhãn.
- Cần cải thiện kịch bản: Đổi vị trí người qua nhiều frame (sau xe, ló nửa người, bước vào làn) và bổ sung mưa/sương nước để kiểm tra khả năng nhìn trong thời tiết xấu.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang đường, một người đi bộ đứng phía trước; có ô tô ở mép trái khung hình. Bối cảnh đô thị ban đêm, đường tương đối sáng nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box bus, person và ô tô bên trái nhìn khớp vật thể. Một nhãn ô tô khác rất nhỏ/bị che (82×18 px, visibility 0.18), không nên xem là mẫu xe đầy đủ; cân nhắc lọc theo ngưỡng visibility.
- Cần cải thiện kịch bản: Tăng đa dạng giao thông nhìn thấy được và ghi rõ quy tắc giữ/lọc xe bị che nhiều; thêm các frame có người xuất hiện từ phía khuất của bus.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt ở trong lối có mái/tường sáng, người đi bộ cạnh bánh trước; vùng trái tối sâu. Đây là cảnh có ánh sáng tương phản mạnh, nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person khớp hình; nhãn ô tô còn lại chỉ là mảnh 38×9 px (visibility 0.03), quá nhỏ và không đủ thông tin để huấn luyện, nên lọc.
- Cần cải thiện kịch bản: Giữ cảnh tương phản sáng-tối làm ca phụ, đồng thời thêm cảnh đường mở ngoài trời đúng góc dashcam và mưa nhìn thấy rõ; tránh để nhãn xe vài pixel lọt vào bộ dữ liệu.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn ngang giữa các tòa nhà, người đi bộ ở gần giữa khung hình. Ánh sáng ban đêm tương đối đều, mặt đường hơi bóng nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person nhìn sát phần vật thể hiện ra; người có kích thước đủ để nhận biết. Không thấy xe khác rõ ràng bị bỏ nhãn.
- Cần cải thiện kịch bản: Thêm mưa và vũng nước có mức độ khác nhau; thay đổi vị trí người từ giữa đường sang sau đầu/đuôi xe buýt để có ca che khuất thực tế hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt và người đi bộ nằm trên đoạn đường cong, bên đường có cây và nhà thấp. Người ở gần đầu xe; cảnh tối nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person đúng vị trí các vật thể nhìn thấy; không có box xe khác cần kiểm tra. Đây là một trong các ảnh ít yếu tố giao thông phụ.
- Cần cải thiện kịch bản: Sinh thêm cảnh xe buýt ở nhiều góc tương đối với camera và thêm xe con chạy/đỗ ở hậu cảnh; tăng lượng mưa thay vì chỉ tạo phản sáng trên đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn đường giữa hàng cây và tường gạch; một người đi bộ ở gần thân xe. Khung cảnh tối, mặt đường có ánh sáng nhưng không có mưa rõ.
- Nhận xét nhãn: Nhãn bus/person bao đúng các đối tượng chính, người nhìn thấy trọn vẹn. Không có đối tượng car rõ ràng cần thêm box.
- Cần cải thiện kịch bản: Thêm các frame người bị xe che một phần rồi bước ra, ghi nhận visibility thấp/cao; thêm dấu hiệu mưa trên cảnh thay vì chỉ tăng độ bóng mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chắn ngang trước khu nhà cao tầng, người đi bộ ở gần bánh trước và hơi hòa vào nền xe. Đèn đường sáng nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person đúng vị trí; người bị chồng nền với bánh và thân xe nên mask overlay hữu ích để kiểm tra. Không có nhãn xe khác hiện rõ.
- Cần cải thiện kịch bản: Tạo người với quần áo/màu sắc đa dạng và khoảng cách khác nhau; thêm mưa và một số frame người bị che một phần bởi thân xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chạy ngang trước tường đá, một người đi bộ ở cạnh xe; phía trái có xe rất nhỏ/xa. Đường có ánh phản chiếu nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box bus/person hợp lý. Có hai nhãn car khó dùng: một box chỉ 80×6 px (visibility 0.03), box còn lại 23×29 px (visibility 0.27); cần xem lại box nhỏ thứ hai và lọc mảnh xe gần như bị che.
- Cần cải thiện kịch bản: Đặt xe con ở khoảng cách đủ để có box hữu ích, đồng thời tăng mưa rõ ràng; tránh tính các mảnh vài pixel thành mẫu xe có nhãn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn đường sát tường, một người đi bộ qua trước xe và có ô tô đỏ ở mép phải. Cảnh đêm, phản sáng mạnh hơn nhưng không thấy hạt mưa.
- Nhận xét nhãn: Box bus/person và ô tô đỏ (visibility 0.97) đều có vẻ khớp với vật thể nhìn thấy. Người tách rõ khỏi xe buýt.
- Cần cải thiện kịch bản: Giữ xe con ở tiền/hậu cảnh với nhiều khoảng cách; thêm mưa thật và frame người bước ra từ phía bị xe buýt che.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn phần lớn đường cạnh tường đá, người đi bộ xuất hiện sát mép phải thân xe. Cảnh tối, không thấy mưa rõ.
- Nhận xét nhãn: Box bus/person ôm đối tượng; người gần mép xe nhưng vẫn nhìn thấy đủ. Không có nhãn xe khác đáng kể.
- Cần cải thiện kịch bản: Bổ sung chuỗi vị trí người từ sau xe đến lúc bước vào làn để thể hiện nguy cơ bất ngờ; thêm giọt mưa/vệt gạt kính.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: một người đi sát đầu xe buýt và một người mặc áo xanh ở lề đường. Đây là ảnh hiếm có hơn một người đi bộ; đường tối nhưng không có mưa rõ.
- Nhận xét nhãn: Hai box person và box bus đều tách đúng các vật thể; người ở lề đường cũng được gán nhãn riêng. Giữ ảnh này để tăng đa dạng số lượng người.
- Cần cải thiện kịch bản: Tạo thêm cảnh nhiều người với hướng đi và độ che khuất khác nhau, đồng thời tăng mưa và giữ một số người ở xa để kiểm tra ngưỡng kích thước.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt chắn ngang trên đoạn đường tương đối mở, người đi bộ ở cạnh bánh sau; nền trời tối và không thấy mưa.
- Nhận xét nhãn: Box bus/person khớp hình, người được thấy trọn vẹn dù đứng gần xe. Không có xe khác rõ ràng cần nhãn.
- Cần cải thiện kịch bản: Thêm frame người đang đi qua làn thay vì đứng gần thân xe; thay đổi mức mưa và tạo phản ứng ánh đèn trên mặt đường ướt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm ngang đường trước hàng rào và cây; một người đi bộ ở giữa thân xe. Mặt đường bóng, cảnh tối nhưng không có dấu hiệu mưa rõ.
- Nhận xét nhãn: Box bus/person bao sát vật thể; người có tương phản vừa phải với nền xe. Không thấy đối tượng car bị bỏ nhãn.
- Cần cải thiện kịch bản: Bổ sung mưa rơi có thể quan sát và người bước từ sau đầu xe; tăng cảnh có xe khác để lô không chỉ gồm một bus và một person.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang tại giao lộ có đèn tín hiệu, người đi bộ băng trước xe. Đường có vẻ ẩm và đèn phản chiếu, nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box bus/person phù hợp; đèn tín hiệu và vạch đường không thuộc ba lớp cần gán. Không có xe khác rõ trong vùng nhìn thấy.
- Cần cải thiện kịch bản: Giữ giao lộ làm biến thể bối cảnh, thêm mưa trực tiếp, xe con và frame người xuất hiện từ vùng khuất sau bus.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt và người đi bộ ở khu vực có mái che/công trình, xe chiếm phần lớn đường. Ánh sáng đêm khá đều; không thấy mưa.
- Nhận xét nhãn: Box bus/person khớp các đối tượng nhìn thấy; người đủ rõ nhưng bối cảnh có mái che không đại diện tốt cho đường mưa ngoài trời.
- Cần cải thiện kịch bản: Giữ một số ca có mái che, nhưng ưu tiên camera nhìn ra đường mở, kính có giọt nước và mặt đường mưa; đa dạng hóa nền cảnh.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chắn ngang, người đi bộ ở tiền cảnh và một ô tô ở mép trái; đây là một trong số ít ảnh có xe con nhìn thấy tương đối rõ. Cảnh tối và không thấy mưa.
- Nhận xét nhãn: Box bus/person và ô tô bên trái (visibility 0.58) có vẻ bám vật thể. Một nhãn car khác chỉ 6×2 px, visibility gần 0, không có giá trị huấn luyện nên lọc.
- Cần cải thiện kịch bản: Tăng số xe con nhìn thấy rõ và giữ các mức che khuất có chủ đích; loại nhãn vài pixel theo ngưỡng thống nhất.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột/kết cấu lớn ở tiền cảnh che phần trái khung hình và một phần xe buýt; người đi bộ xuất hiện ở trước xe. Bối cảnh tối như đường có mái, không thấy mưa.
- Nhận xét nhãn: Bus có visibility 0.86 và box bao phần xe; person được gán riêng. Đây là ca che khuất hữu ích, cần kiểm tra mask ở sát mép cột để chắc chắn không tô lên vật che.
- Cần cải thiện kịch bản: Giữ các mức che khuất nhưng tạo tình huống người thật sự ló ra khỏi xe buýt; thêm mưa và các cảnh ngoài trời để không thiên lệch sang đường hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang con đường giữa các công trình, người đi bộ ở phía trước xe. Cảnh sáng hơn một số ảnh khác nhưng vẫn là ban đêm/chạng vạng; không có mưa rõ.
- Nhận xét nhãn: Box bus/person nhìn khớp và người không bị che nhiều. Không thấy xe con đủ rõ để cần box.
- Cần cải thiện kịch bản: Dùng cùng bố cục ở nhiều mức sáng và thời tiết; thêm frame mưa ban đêm đúng trọng tâm S-01 và thay đổi hướng di chuyển của người.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột lớn che gần nửa thân xe buýt trong khu vực có mái; người đi bộ ở sát cột nên phần thân người bị khuất. Cảnh tối, không thấy mưa.
- Nhận xét nhãn: Bus visibility 0.66 là ca che khuất phù hợp để giữ. Tuy nhiên overlay tô mask person đỏ trên vùng cột che khuất trong khi box/person ghi visibility 1.00; cần sửa mask/visibility theo phần người thực sự nhìn thấy trước khi dùng nhãn này.
- Cần cải thiện kịch bản: Giữ ảnh làm ca che khuất sau khi sửa nhãn; thêm các frame người ló ra dần khỏi vật cản và sinh điều kiện mưa ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh đêm rất tối, có vạch qua đường, xe buýt chắn ngang và người đi bộ trước xe; một xe con ở phía phải bị che một phần. Không thấy mưa rõ.
- Nhận xét nhãn: Box bus/person hợp lý; xe con có box nhưng visibility 0.46 nên là mẫu che khuất một phần cần giữ có chọn lọc. Nhãn car 3×3 px, visibility 0, nên loại.
- Cần cải thiện kịch bản: Tăng sáng vừa đủ để còn thấy chi tiết người và xe trong ca mưa đêm; giữ một số xe bị che, nhưng bỏ vật thể gần như không có pixel nhìn thấy.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt chắn đường dưới kết cấu có mái, người đi bộ đứng cạnh xe. Đèn trong hầm sáng mạnh nhưng đây không phải tình huống mưa ngoài trời.
- Nhận xét nhãn: Box bus/person khớp hình. Nhãn car ở mép trái chỉ khoảng 9×4 px dù visibility ghi 1.00; quá nhỏ để phân loại đáng tin cậy, nên bỏ hoặc gán lại nếu xem được xe rõ hơn.
- Cần cải thiện kịch bản: Dùng hầm làm một nhóm phụ, tăng ảnh đường phố mở; kiểm tra giới hạn kích thước box và loại các nhãn xe chỉ vài pixel.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Một mảng tường/cột tiền cảnh che phần trái xe buýt, chỉ còn phần thân xe trong vùng sáng; người đi bộ ở sát ranh vật che. Cảnh rất tối và không thấy mưa.
- Nhận xét nhãn: Bus visibility 0.80 ghi nhận mức che khuất; person có box hẹp 29 px nhưng còn thấy được. Cần rà mask person ở vùng tối để bảo đảm không lấn lên tường.
- Cần cải thiện kịch bản: Giữ ca che khuất nặng nhưng thêm ánh sáng/đèn xe để người vẫn có thể nhận ra; sinh thêm mưa rõ và người bước ra khỏi sau xe.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn ngang ở khu phố, có một người cạnh đầu xe và một người khác ở xa sát mép phải ảnh. Đây là một trong số ít cảnh có hai người.
- Nhận xét nhãn: Cả hai box person và box bus đều xuất hiện trong overlay; box người xa bị cắt bởi mép ảnh nhưng bao phần còn nhìn thấy, nên giữ làm ca biên. Không có xe con rõ.
- Cần cải thiện kịch bản: Tăng số ảnh có nhiều người và nhiều khoảng cách; tạo thêm trường hợp người ở sát mép ảnh nhưng vẫn giữ đủ phần cơ thể nhìn thấy, kèm mưa ban đêm.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt nằm chắn ngang đoạn đường khá trống, người đi bộ đứng gần bánh xe. Ánh sáng ban đêm, ít xe và không có dấu hiệu mưa.
- Nhận xét nhãn: Box bus/person khớp với hình; người có kích thước vừa đủ. Không thấy xe khác rõ để cần thêm nhãn.
- Cần cải thiện kịch bản: Tăng biến thiên mật độ giao thông và vị trí người; thêm mưa nhìn thấy trực tiếp cùng xe con để phù hợp mục tiêu S-01 hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt chắn ngang sát tường đá, một người đi bộ ở trước xe. Có vùng phản sáng mạnh trên đường nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box bus/person nhìn đúng. Nhãn car chỉ là dải thấp 81×11 px, visibility 0.09; không đủ chi tiết để dùng như mẫu xe thông thường, nên lọc hoặc đánh dấu riêng là vật thể bị che nhiều.
- Cần cải thiện kịch bản: Giữ một số mẫu visibility thấp để đánh giá, nhưng đặt ngưỡng lọc thống nhất; bổ sung mưa, xe khác nhìn thấy rõ và các frame người băng qua từ sau xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Không thấy mưa rơi dù nhiều ảnh có mặt đường bóng/phản sáng; (2) bố cục lặp lại: bus chiếm ngang khung hình và thường chỉ có một người đi bộ nhìn rõ; (3) nhiều ảnh tối hoặc trong lối có mái, một số nhãn xe còn lại chỉ vài pixel/visibility rất thấp.
- Tình huống còn thiếu: Mưa thể hiện rõ trên kính và trong không khí; người (đặc biệt trẻ em) bất ngờ ló ra sau xe buýt ở nhiều mức che khuất; đa dạng người đi bộ, nhiều xe con/xe buýt, khoảng cách và góc nhìn camera trên xe.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03, seed và thông số S-01 làm baseline nhưng xác nhận mưa thực sự hiển thị trong ảnh; chụp liên tiếp các thời điểm người còn khuất, ló một phần và băng qua; lấy thêm góc dashcam hướng trước với bus cách 10–12 m, thay đổi mật độ xe/người và độ sáng; kiểm tra mask/box, visibility và loại các box chỉ vài pixel trước khi phát hành.
