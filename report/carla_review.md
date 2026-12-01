# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang qua hai vạch giữa, người ở nửa phải đã lộ toàn thân. Trời tối và đường phản sáng nhẹ, không đọc được hạt mưa rõ.
- Nhận xét nhãn: Mask và box bám thân xe, gương và dáng người. Hai nhãn gần như lộ trọn, không có ô tô con nhìn rõ.
- Cần cải thiện kịch bản: Lấy thêm ảnh khi người mới ló đầu và vai từ đầu xe, rồi khi bước tới vạch giữa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đuôi buýt vươn qua bó vỉa trái, cành cây phủ lên cửa sổ. Người đã tới gần bánh trước, mặt đường bóng dưới đèn.
- Nhận xét nhãn: Mask xe khuyết đúng phần tán cây che, visibility 0,94. Box người ôm cả đầu và chân, không có người thứ hai nhìn rõ.
- Cần cải thiện kịch bản: Dịch điểm đặt buýt vào lòng đường khoảng 1 m và thêm một người ló ra từ sau đuôi, giữ cành cây ở tiền cảnh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đoạn đường rộng dưới dãy đèn, người ở gần giữa cạnh thân buýt. Phần làn bên phải trống, ẩm nhẹ và mưa khó thấy.
- Nhận xét nhãn: Mask tách dáng người khỏi thân xe ngay cả khi hai box chồng nhau. Chưa thấy ô tô con cần bổ sung nhãn.
- Cần cải thiện kịch bản: Cho một xe con dừng ở làn phải sau buýt và lấy mẫu người qua đường theo cả hai hướng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây tiền cảnh che góc trái xe buýt, người đi sát vỉa trái, xe con đỏ ở nhánh phải. Đèn tường sáng nhưng khó thấy mưa.
- Nhận xét nhãn: Mask buýt dừng ở mép phần bị cây che (0,93). Box xe đỏ và người ôm đúng phần thấy được.
- Cần cải thiện kịch bản: Chụp thêm lúc người còn bị gốc cây che một phần và lúc người ra khỏi vỉa khoảng 1–2 m.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buýt rất gần và chiếm gần hết chiều ngang, người đứng giữa lòng đường, bồn cây bên phải làm lối đi trông hẹp.
- Nhận xét nhãn: Buýt và người có mask sát hình. Xe #4 chỉ là dải 77×5 px dưới gầm, visibility 0,01, nên lọc khi huấn luyện box.
- Cần cải thiện kịch bản: Đặt lại xe phía sau lệch ngang khoảng 1–2 m để có cả ảnh ló đầu xe và ảnh gần như bị che kín.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ở đoạn đường cong cạnh nhà mái đỏ, người ở nửa phải ngang bánh trước. Vệt bóng trên mặt đường có nhưng mưa chưa rõ.
- Nhận xét nhãn: Box người lấy đầy đủ chân và đầu. Mask buýt bám hai bánh và thân, không thấy thêm xe cần gán.
- Cần cải thiện kịch bản: Thử đặt buýt xoay bớt khoảng 20° theo chiều cua và thêm xe đi từ nhánh cong.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bên cạnh khối nhà gạch đỏ, ô tô tối màu bị cắt ở mép trái. Người ở giữa đã lộ toàn thân trước buýt.
- Nhận xét nhãn: Xe mép trái có box chạm biên đúng ảnh (0,94). Xe #7 dưới gầm chỉ cao 18 px, visibility 0,18, nên giữ riêng để QC che khuất.
- Cần cải thiện kịch bản: Tạo thêm một ảnh xe trái tiến sâu vào khung và một ảnh xe xa ló riêng ở đầu buýt thay vì chỉ hở dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm có trụ tối bên trái, đèn rất sáng bên phải và vũng phản chiếu. Người đi cạnh nửa trái buýt, không quan sát được mưa trực tiếp.
- Nhận xét nhãn: Mask người và buýt bám vật. Xe #2 chỉ lộ 38×9 px (0,03), khó nhận dạng dù có nhãn.
- Cần cải thiện kịch bản: Thêm chuỗi trước cửa hầm, ngay cửa hầm và trong hầm để thể hiện chuyển tiếp giữa mưa và chỗ có mái.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Dãy mặt tiền trắng bên phải sáng mạnh, người đã tới nửa phải cạnh bánh trước. Mặt đường có ánh loang nhưng làn ngay trước camera trống.
- Nhận xét nhãn: Mask người tách khỏi nền sáng, box buýt gồm cả phần gương. Không thấy thêm xe con trong ảnh.
- Cần cải thiện kịch bản: Giảm cường độ đèn phía mặt tiền và thêm một ca người mặc áo tối với xe phía sau có bật đèn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ở khúc cua dân cư có bãi cỏ, người đi gần bánh sau. Đường tối hơn các cảnh phố sáng và ít dấu hiệu mưa.
- Nhận xét nhãn: Biên mask người vẫn tách được ở vùng tối, box buýt bám thân và bánh; chưa thấy xe khác.
- Cần cải thiện kịch bản: Lấy mẫu hướng đi từ mép cỏ sang vỉa đối diện, ở nhiều thời điểm thay vì chỉ lấy đoạn giữa đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng cạnh tường gạch, vũng sáng tản trên mặt đường, người ở làn phải trước buýt. Không thấy rõ giọt mưa.
- Nhận xét nhãn: Nhãn người 38×115 px bao dáng đứng và chân. Hai box chồng nhau nhưng mask phân tách được hai đối tượng.
- Cần cải thiện kịch bản: Giữ hình này làm mốc và tăng mưa từ 42 lên 65 ở một lần chạy có cùng vị trí để so sánh.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buýt gần camera ở đường có nhà nhiều tầng, người ở nửa trái cạnh bánh sau. Xe chiếm phần lớn khung ngang, đường phía trước vẫn thưa.
- Nhận xét nhãn: Mask người không nhập với bánh sau. Box buýt ôm phần thân và gương, không có box xe con khả kiến.
- Cần cải thiện kịch bản: Tăng cự ly buýt từ khoảng 10–12 m lên 15–18 m để có thêm vật thể nhỏ hơn và nhiều không gian cho giao thông nền.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Buýt chắn gần tường đá bên phải, có vệt đèn tròn sáng trên tường và xe chỉ ló ít phía trái. Người ở gần giữa đường.
- Nhận xét nhãn: Xe #17 chỉ lộ 23×29 px, visibility 0,27, nên giữ làm ca khó. Xe #2 là dải cao 6 px, nên lọc khỏi tập box chính.
- Cần cải thiện kịch bản: Cho xe nền dịch dần từ sau buýt ra đường nhánh, chụp các mức lộ khoảng 25%, 50% và gần toàn xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đầu xe đỏ nằm sát mép phải ở đường nhánh, người ở nửa trái của buýt. Đèn và đường phản sáng nhưng dòng xe còn thưa.
- Nhận xét nhãn: Xe #14 lộ 0,97, box chạm mép phải phù hợp. Mask người ôm dáng đi và không lẫn vùng bánh.
- Cần cải thiện kịch bản: Lấy thêm ảnh xe đỏ tiến vào xa mép phải và cấu hình xe đi chậm trước khi tới chỗ người qua đường.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường cạnh tường đá, buýt vượt qua mép vỉa trái, người đã tới sát bánh trước bên phải. Chỉ thấy ánh đèn trên mặt đường.
- Nhận xét nhãn: Mask người bao phần trước bánh xe, box nhỏ và sát. Không thấy thêm phương tiện tách được khỏi nền.
- Cần cải thiện kịch bản: Cho buýt dừng cách tường xa hơn và lấy thêm ảnh sớm hơn khoảng 0,5–1 giây khi người vừa ló ở đầu xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Người chính sát bánh trước, người áo xanh đứng riêng trên vỉa phải. Cả hai đều nhìn rõ dưới ánh đèn, không có ca người bị xe che.
- Nhận xét nhãn: Hai box đỏ tách biệt, hai mask ôm cả hai người. Visibility của cả #3 và #7 là 1,00.
- Cần cải thiện kịch bản: Giữ người áo xanh làm đối chứng ngoài đường xe chạy rồi thêm biến thể ở sau buýt với vai và đầu vừa lộ.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trong phố cạnh tường gạch, buýt rất lớn, người đã ở nửa trái cạnh bánh sau. Có mảng ướt bên trái, không thấy xe con.
- Nhận xét nhãn: Box người #3 cao 148 px, mask tách được thân và chân khỏi nền thân buýt. Box buýt vẫn nằm trong ảnh.
- Cần cải thiện kịch bản: Bổ sung ảnh của cùng vị trí với cự ly 15–20 m và người ở ba giai đoạn: trước khi bước, giữa đường và ra khỏi làn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Có mũi tên rẽ trên đường, dải rào và cây phía phải. Người ở giữa làn trước thân buýt; nền đường có đốm phản chiếu.
- Nhận xét nhãn: Buýt có box rộng 726 px, mask ôm nóc và bánh. Box người bao trọn bước chân, không thấy xe con.
- Cần cải thiện kịch bản: Chuyển buýt về bên cạnh làn rẽ và cho xe con dừng chờ để tránh bố cục một xe chắn ngang lặp lại.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ ở hai bên, người đứng gần giữa và nhìn nghiêng nên hình rất hẹp. Vạch và mặt đường có phản xạ nhẹ.
- Nhận xét nhãn: Box người rộng 27 px nhưng cao 126 px, visibility 1,00, nên giữ. Mask vẫn tách dáng nghiêng khỏi thân buýt.
- Cần cải thiện kịch bản: Cho người đi từ góc đối diện qua vạch ở nhiều hướng, thêm xe chờ đèn đỏ ở đường cắt ngang.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới kết cấu cầu, đầu buýt gần trụ phải và người đi ở nửa phải trước bánh. Nền sáng dưới cầu, không có mưa nhìn rõ.
- Nhận xét nhãn: Box người trọn dáng, mask buýt bám sát thân. Trụ ở sau phần lớn thân xe trong ảnh, visibility buýt 0,99.
- Cần cải thiện kịch bản: Dịch tuyến camera qua một bên trụ để có cặp ảnh trước và sau khi trụ che một phần buýt hoặc người.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con có đèn ở mép trái buýt và người đang đi gần vạch giữa. Đèn xe và đèn đỏ làm cảnh giao lộ gần tình huống thực tế hơn.
- Nhận xét nhãn: Xe #4 lộ 0,58 và vẫn nhận diện được, nên giữ. Xe #2 chỉ 6×2 px ở vùng bánh, nên lọc.
- Cần cải thiện kịch bản: Chụp thêm khi xe con còn bị buýt che khoảng một nửa và lúc đã nhô ra đủ để thấy cả thân.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột hầm che đuôi buýt bên trái; phần đầu xe và người được đèn hầm chiếu rõ. Đây là đường ướt có mái, khó kiểm chứng mưa.
- Nhận xét nhãn: Mask buýt cắt theo cột, visibility 0,86. Mask người trọn dù đứng trước phần xe nhìn thấy.
- Cần cải thiện kịch bản: Đặt người bắt đầu ở sau cột, lấy thêm lúc chỉ lộ vai rồi khi bước ra vùng đèn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu có cửa gara xanh ở bên phải, người trước giữa thân buýt, đường sáng và thưa. Bố cục buýt nằm ngang tiếp tục lặp lại.
- Nhận xét nhãn: Mask người và xe tách tốt ở vùng thân xe sáng, không thấy xe con trong phần đường trống.
- Cần cải thiện kịch bản: Bổ sung xe con từ nhánh gara và giữ một biến thể ở nơi không có mái để thấy mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ lớn giữa hầm chia thân buýt làm hai mảng. Người rất tối trước chân trụ, khó thấy bằng mắt dù đã ở trong làn.
- Nhận xét nhãn: Mask buýt để đúng khoảng trống do trụ (0,66), một box bao hai mảng của cùng xe. Người visibility 1,00 nhưng tương phản thấp.
- Cần cải thiện kịch bản: Lấy chuỗi người bước qua rìa trụ và thêm một lần giảm chiếu sáng để so độ tương phản ở cùng tỷ lệ che.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Gần vạch qua đường, ảnh tối và có ánh đèn xe bên phải. Người đi ở nửa phải trước buýt, ô tô chỉ ló ở cạnh đầu xe.
- Nhận xét nhãn: Xe #6 lộ 57×36 px (0,46), nên giữ làm ca che khuất. #2 chỉ 3×3 px, nên lọc. Mask người vẫn tách được khỏi nền tối.
- Cần cải thiện kịch bản: Cho người bắt đầu từ đúng vạch và thu thêm ca ô tô chờ cách vạch một khoảng theo từng mức mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới hệ dầm cầu, vũng nước thấy rõ gần vạch vàng. Người ở gần giữa, xe nền xa chỉ xuất hiện như một chấm bên trái.
- Nhận xét nhãn: Xe #4 có visibility 1,00 nhưng box 9×4 px, nên lọc theo kích thước. Mask người và buýt vẫn rõ.
- Cần cải thiện kịch bản: Cho xe nền tiến gần qua 2–3 mốc cự ly, giữ cả ca xe nhỏ và ca đủ lớn để nhận diện.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh ở cạnh khối tường lớn bên trái, buýt tối bị khuất một phần và người đang sát mép tường. Vệt phản xạ mạnh gần chân người.
- Nhận xét nhãn: Mask buýt không phủ tường (0,80). Mask người nằm sát mép vùng tối dù visibility 1,00, khó nhận ra bằng mắt.
- Cần cải thiện kịch bản: Thêm khung sớm hơn khi tường thực sự che một phần người, rồi thêm khung người đã bước vào vùng sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Buýt chắn ngang trước tòa nhà nhiều tầng, người chính ở ngay đầu xe và người thứ hai đứng ở rìa phải gần nhà. Đường có ánh loang.
- Nhận xét nhãn: Hai người đều có mask riêng. Box người #29 cách mép phải 16 px và visibility 1,00, không thấy dấu bị cắt.
- Cần cải thiện kịch bản: Cho người thứ hai xuất phát sau đầu xe buýt trong một biến thể để có ca nhiều người với mức che khác nhau.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ở giao lộ có cột và đèn phía phải, người đứng trước vùng bánh sau và ánh đèn mạnh cạnh gầm. Mặt đường ướt nhưng vắng.
- Nhận xét nhãn: Nhãn người không phủ sang vùng lóe cạnh bánh; box buýt bao cả gương xe. Chưa thấy thêm ô tô con đủ rõ.
- Cần cải thiện kịch bản: So hai lượt cùng vị trí với đèn xe nền bật và tắt để tách hiệu ứng lóa khỏi độ tối chung.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Buýt sát tường đá và có quầng sáng rõ bên phải. Người đi gần bánh trước, xe khác chỉ ló thành vệt dưới phần đuôi.
- Nhận xét nhãn: Mask người sát dáng. Xe #2 lộ 81×11 px, visibility 0,09, có thể giữ cho QC che nặng nhưng lọc khỏi tập box chính.
- Cần cải thiện kịch bản: Dịch xe nền tới vị trí có thể ló mép đuôi thay vì chỉ lọt dưới gầm, đồng thời lấy các mức phản sáng tường khác nhau.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Bố cục lặp: cả 30 ảnh đều có buýt gần như ngang khung và người chính #3 lộ toàn thân theo nhãn. (2) Ít giao thông nhìn thấy: chỉ 10/30 ảnh có box ô tô con, nhiều box chỉ là mẩu dưới gầm hoặc ở xa; chỉ ảnh 16 và 28 có thêm người. (3) Ảnh thường có phản xạ trên mặt đường nhưng khó thấy mưa rơi, nhất là các khung trong hầm hoặc dưới cầu.
- Tình huống còn thiếu: Thiếu chuỗi người vừa ló ra từ sau xe buýt, người bị che một phần bởi xe hoặc trụ, nhiều người qua đường cùng lúc, và cảnh ngoài trời có mưa rõ cùng xe đang nhường đường. Trong hầm cần tách ca ướt do mưa trước đó khỏi cảnh đang mưa trực tiếp.
- Đề xuất kịch bản cho lần chạy sau: Giữ cấu hình S-01 làm mốc. Chạy thêm trên Town03 với nhiều seed và điểm quay (giao lộ, điểm dừng xe buýt, cửa hầm), cự ly buýt khoảng 10–12 m và 15–20 m, đổi hướng đặt buýt và hướng đi bộ. Lấy chuỗi theo giai đoạn bị che, vừa ló, lộ một phần và lộ hết. Thử mưa 25/42/65 và các mức chiếu sáng khác nhau. Sau khi xuất, thống kê số vật thể nhìn thấy theo lớp, cỡ box và visibility, giữ ca nhỏ hoặc che nặng trong nhóm QC riêng.
