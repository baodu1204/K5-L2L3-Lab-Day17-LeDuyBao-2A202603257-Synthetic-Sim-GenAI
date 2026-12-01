# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối và có nguồn sáng yếu, mặt đường ẩm nhưng vệt mưa không rõ; xe buýt chiếm phần lớn khung và người đi bộ đứng ngay phía trước bên phải xe. Bố cảnh bám S-01 vì có xe buýt, người băng ngang và mật độ không gian đô thị vừa phải.
- Nhận xét nhãn: Box xe buýt rộng [224,73,579,242] sát phần nhìn thấy, visibility 0.986; người box [528,208,42,128], visibility 1.0 và box sát. Các instance xe/người visibility 0 là vật hoàn toàn khuất, không nên tạo box.
- Cần cải thiện kịch bản: Giữ khung bus-person và tăng khoảng cách từ 10–12 m xuống 8–10 m ở vài frame để người rõ hơn; đặt thêm tia đèn pha và hiệu ứng giọt mưa vừa để mưa không chỉ thấy trên mặt đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh chập tối có ánh đèn đường; bus ở giữa che gần hết trước xe, người đi bộ ở bên phải nhìn rõ và đang chuyển động. Bố cục phù hợp S-01, nhưng mưa 42 trông chưa mạnh và mặt đường chưa có phản chiếu rõ.
- Nhận xét nhãn: Box bus [96,52,659,271] sát; người [620,207,48,145] đầy đủ visibility. Nhiều xe/người có visibility 0 và bbox null do nằm sau bus hay ngoài vùng nhìn, nên giữ nhãn ẩn thay vì ép box.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên 55–60 và giảm roughness của mặt đường để xuất hiện phản chiếu đèn; thêm 1–2 người khuất phía sau bus.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ánh sáng đêm, có trần và cột đèn; xe buýt ngang tầm nhìn, người đi bộ đứng ở khoảng giữa trước bus. Mưa ít trông như độ ẩm nhẹ nên chưa đạt mức “mưa 42” trực quan; cảnh vẫn đúng hướng S-01.
- Nhận xét nhãn: Bus [133,75,569,240], visibility 0.987 và person [394,210,40,120], visibility 0.999 đều box sát. Không thấy vật visible nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số giọt mưa trong ảnh, giảm exposure 10–15% và thêm hạt spray sau bánh; giữ nhân vật làm frame chính nhưng đổi vị trí sang mép trái ở vài frame.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cảnh tối có cây bên trái và xe con phía xa bên phải; bus chiếm 55% khung, người chính đi trước bus. Khoảng sáng đêm chưa tạo tương phản mạnh nhưng vẫn phù hợp S-01.
- Nhận xét nhãn: Bus [175,86,533,230], person [264,200,44,123] box tốt; xe con xa [774,227,129,39] visibility 1.0 nhưng kích thước ngang/dọc nhỏ, nên kiểm tra ngưỡng 20×20 trước khi lọc.
- Cần cải thiện kịch bản: Dời bus vào khoảng cách 10–12 m và đặt xe con xa hơn để tránh che lẫn; tăng đèn chiếu nhẹ để người không mất chi tiết.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cảnh tối, xe buýt che phần lớn khu phố; người đi bộ ở giữa và có một phần thân xe con lộ sát dưới phía trước bus. Mưa/khiên che khuất không nổi bật, còn lặp lại bối cảnh Town03.
- Nhận xét nhãn: Bus [20,25,713,316] sát; person [409,205,46,156] visibility 0.999 đầy đủ. Xe con [444,295,77,5] visibility 0.012 quá dẹt và dưới ngưỡng 20×20, nên lọc khỏi huấn luyện.
- Cần cải thiện kịch bản: Đẩy xe con ra khỏi mép bus để thành vật có box dùng được thay vì phần cao 5 px; tăng người khuất sau xe buýt và hiệu ứng mưa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm mưa nhẹ, bus chiếm một nửa khung và người đứng gần mép phải phía trước bus. Xe buýt lớn và có vẻ đặt gần camera; cảnh còn thiếu xe con/xế hai bánh rõ.
- Nhận xét nhãn: Bus [180,69,628,255], visibility 0.985 và person [560,208,44,138], visibility 1.0 đều được bao sát. Không có person/xe visible nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách bus 10–12 m, tăng chênh 1–2 m để bus nhỏ hơn 10–15%; thêm một xe con phía trước bên trái hoặc phải.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh đêm có đèn đường phía trên, bus đặt ngang khung và người đi ở vùng trước; một xe con ở mép trái và một phần xe ở dưới bus. Tư thế người rõ, nhưng mật độ xe/người thấp.
- Nhận xét nhãn: Bus [265,88,554,228] và person [500,211,38,119] sát; xe che thấp [428,283,82,18], visibility 0.183 là vùng 18 px nên cân nhắc lọc. Xe trái [0,233,207,71] visibility 0.935 box lớn nhưng cắt mép.
- Cần cải thiện kịch bản: Tăng mật độ xe bằng cách thêm 2–3 xe con ngoài vùng bus; giữ xe mép trái làm ca che một phần và tăng rain streak.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ánh đèn đường và đường mòn ánh sáng phía trước; bus ngang nhìn rõ, người đứng thẳng trước bên trái bus. Cảnh khá tối ở mép khung và xe buýt chiếm quá nửa chiều cao.
- Nhận xét nhãn: Bus [190,68,606,260], person [272,208,49,138] box đúng; xe con [240,286,38,9], visibility 0.031 chỉ còn một đoạn nhỏ nên bỏ khỏi box huấn luyện.
- Cần cải thiện kịch bản: Giảm kích thước bus 5–10% bằng cách đặt bus xa hơn 1–2 m; bổ sung người sau bus ở các frame kế tiếp và tăng đèn nhẹ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh tối có tòa nhà và đèn sáng, bus ở trung tâm, người đi ngay trước gần đầu bus. Mặt đất có phản chiếu nhưng chưa thể hiện rõ mưa; kịch bản vẫn đúng.
- Nhận xét nhãn: Bus [107,52,614,275] bao sát 98.8% vật; person [506,209,43,133], visibility 1.0 box vừa. Các person visibility 0 là vật hoàn toàn che khuất.
- Cần cải thiện kịch bản: Giữ visibility cao của person chính, thêm người sau bus ở 2–3 độ sâu khác nhau và làm mặt đường ướt hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, đường rộng hai làn, bus ở trung tâm và người băng qua gần mép trái bus. Ánh nền tương đối đồng đều, không rõ mưa hoặc giọt mưa trên kính.
- Nhận xét nhãn: Bus [122,67,604,255], visibility 0.980 và person [318,210,45,129], visibility 1.0 đều box chính xác. Không có vật visible bị mất nhãn.
- Cần cải thiện kịch bản: Tăng rain từ 42 lên 50–55, thêm giọt trên kính và 1 frame người che một phần bởi bus.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh đêm tối, hai bờ đường có ít cây và đèn; bus lớn che phần lớn, người chính ở trước giữa bus. Góc nhìn và vật thể phù hợp S-01.
- Nhận xét nhãn: Bus [157,78,544,239], visibility 0.989 và person [479,212,38,115], visibility 1.0 box sát. Không nhìn thấy xe con visible khác trong khung.
- Cần cải thiện kịch bản: Bổ sung ít nhất một xe con phía xa như yêu cầu “một xe con phía trước”; tăng exposure nhẹ để chi tiết bus không lẫn nền tối.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Cảnh chập tối, bus chiếm gần toàn chiều rộng và người đứng bên trái trước bus. Nền khá lặp lại, ít xe và người, mưa không có spray/giọt rõ.
- Nhận xét nhãn: Bus [46,32,680,302], visibility 0.978 box bao toàn thân; person [242,204,52,146], visibility 1.0 box vừa và sát. Các vật visibility 0 nên không đánh box.
- Cần cải thiện kịch bản: Giảm bus 5–8% để có không gian hai bên; tăng mật độ người lên 5–8 người phân bố sau và quanh bus thay vì chỉ 1 người.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh đêm có ánh đèn mạnh; bus ở trung tâm, person đi qua bên phải và xe con phía xa có phần bị che. Mật độ thấp, nhưng bức ảnh đủ các đối tượng chính.
- Nhận xét nhãn: Bus [242,94,533,216], person [513,221,36,113] và xe con [256,284,80,6] visibility 0.028. Đoạn xe con cao 6 px nên lọc; vật [222,235,23,29], visibility 0.265 có thể giữ nếu phần nhìn thấy rõ nhưng đang nhỏ.
- Cần cải thiện kịch bản: Thêm xe con phía trước có độ rộng và cao >20 px; giữ person ở nhiều độ che 20–70% qua các frame kế.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh tối gần giao lộ, bus chiếm khung và người đi ở trung tâm bên trái. Có xe con ở mép phải, nhưng phần này trông nhỏ và chiếm ít diện tích.
- Nhận xét nhãn: Bus [130,66,615,263], person [354,208,48,140] và xe phải [779,227,181,59], visibility 0.968 đều box đúng; người/xe visibility 0 không có phần nhìn thấy.
- Cần cải thiện kịch bản: Dời xe con mép phải vào vị trí trước bus hơn để box rõ; tăng rain streak và ánh phản chiếu từ đèn trên mặt ẩm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cảnh đêm có cây, bus cạnh phải khung và người đi bên mép phải bus. Nền tối khá lặp và góc nhìn không tạo độ che mạnh.
- Nhận xét nhãn: Bus [175,86,564,230] box sát, person [650,211,38,122], visibility 0.999 box rõ; không có vật visible khác bị thiếu nhãn.
- Cần cải thiện kịch bản: Đưa person đi từ sau sang trước bus trong chuỗi frame thay vì đứng song song ở mọi ảnh; tăng mưa và wetness mặt đường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh tối có nhà gạch, cây xanh và ánh đèn mạnh; bus ở phía trước, person chính bên phải và thêm person cao ở mép phải. Mưa/khiên che khuất chưa rõ.
- Nhận xét nhãn: Bus [142,61,629,271], person chính [604,207,48,145] và person mép [759,187,53,187] đều visibility gần 1.0, box sát. Có vài person/xe visibility 0 nên không có bbox.
- Cần cải thiện kịch bản: Tăng thêm person sau/giữa bus để tạo ca che; tăng mật độ light nhưng vẫn giữ mặt trời −8°.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh đêm có đường rộng, người đứng gần mép trái bus và bus nằm gần trung tâm. Nền phía sau bus khá trống, thiếu xe con rõ bên ngoài bus.
- Nhận xét nhãn: Bus [139,39,656,298], visibility 0.984 và person [278,206,53,148], visibility 1.0 đều box sát. Không thấy vật visible thiếu nhãn.
- Cần cải thiện kịch bản: Thêm một xe con phía trước theo yêu cầu và vài nhân vật phía sau bus; tăng độ ướt để vệt đèn rõ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Cảnh tối có hai cột đèn và nhà cao; bus rộng gần toàn khung, person ở trung tâm bên phải. Mưa không nổi bật và không có xe con visible.
- Nhận xét nhãn: Bus [102,46,726,292], visibility 0.986 và person [530,205,52,163], visibility 1.0 box tốt. Các vật visibility 0 là vật khuất hoàn toàn.
- Cần cải thiện kịch bản: Nới khoảng cách giữa bus và camera để bus không che quá 70%; thêm xe con và 2 person ở độ che khác nhau.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh đêm đường hai làn, bus ở giữa và người đi ở bên phải, với ánh đèn ổn định. Bố cục đúng S-01 nhưng không thấy mưa hoặc nhiều phương tiện.
- Nhận xét nhãn: Bus [215,80,582,237], person [501,210,27,126], visibility 1.0 và xe visibility 0. Person box 27×126 vẫn sát; không có vật visible nhỏ bị nhãn sai.
- Cần cải thiện kịch bản: Tăng number_of_vehicles tối thiểu thành 20–30 ở frame; tăng rain streak và wetroad parameter.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh tối có cột đèn đường và bus chiếm trung tâm; person đứng bên phải phía trước bus. Mưa nhẹ và màu sắc ổn, nhưng mật độ xe/người thấp.
- Nhận xét nhãn: Bus [150,63,594,258], person [583,209,41,128], visibility 1.0 box sát. Các instance visibility 0 nên không tạo box.
- Cần cải thiện kịch bản: Tăng số người sau bus và số xe con khác, giữ person chính ở độ che 0–30% thay vì đứng rõ suốt cả chuỗi.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh tối có xe con bên trái, xe con/đồ vật bị che phía dưới và person đi sát mép trái bus. Mật độ chưa đạt tối đa và một xe con khá gần camera.
- Nhận xét nhãn: Person [255,206,54,154], visibility 1.0 box tốt; xe [307,294,6,2] visibility 0.001 quá nhỏ nên lọc. Xe [49,234,129,77], visibility 0.58 vẫn còn 129×77 nhưng bị che nhiều.
- Cần cải thiện kịch bản: Giữ xe con che một phần làm ca khó, nhưng dịch khỏi mép 294 px để không còn box 6 px; tăng người khuất sau bus.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh tối có bus vừa, person đứng bên phải bus và ít cảnh vật khác. Bus không chiếm khung quá lớn so với các ảnh trước, tạo góc nhìn khá tương phản.
- Nhận xét nhãn: Bus visibility 0.862 và box [230,74,552,249] bao phần nhìn thấy; person [574,208,44,137], visibility 1.0 box sát. Visibility bus thấp hơn do che khuất nên kiểm tra mask thay vì box.
- Cần cải thiện kịch bản: Giữ bus ở khoảng cách vừa nhưng đặt person hoàn toàn hiện diện từ 0–40% che; tăng xe con và mưa để khớp S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cảnh đêm có tòa nhà sáng, bus rộng và person ở giữa phía trước. Mặt đường có một vài vệt sáng, nhưng chưa tạo hiệu ứng mưa rõ.
- Nhận xét nhãn: Bus [159,51,683,282], visibility 0.984 và person [485,206,49,153], visibility 1.0 đều box sát. Không thấy vật visible nào thiếu nhãn.
- Cần cải thiện kịch bản: Giữ bus-person làm chuỗi chính, thêm 2 person sau bus hiện dần và tăng độ ẩm/mưa nhẹ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh tối có cảnh quan và mặt đường mở, bus bị che phần lớn hơn [visibility 0.66], person đứng rõ trước bus. Đây là một ca che khuất đáng giữ, nhưng bối cảnh còn thiếu xe con.
- Nhận xét nhãn: Bus box [109,59,628,274], visibility 0.66 cho thấy phần che khá mạnh; person [304,207,53,150], visibility 1.0 sát. Box bus vẫn bao phần nhìn thấy, không cần mở rộng sang vùng che.
- Cần cải thiện kịch bản: Đặt thêm 2 frame bus che person ở mức 60–70% và 2 frame ló ra; thêm xe con và mưa 50–55.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh đêm có person bên phải bus và hai xe con ở vùng xa/gần; mưa không rõ. Một xe con mép phải lộ rõ ở [664,235,57,36], visibility 0.457.
- Nhận xét nhãn: Bus [145,69,547,248], person [538,211,33,117] đúng; xe [294,283,3,3], visibility 0.002 quá nhỏ nên lọc. Xe [664,235,57,36] bị che 54.3% nhưng vẫn có kích thước gần ngưỡng.
- Cần cải thiện kịch bản: Dời xe con mép phải ra trung tâm khung để box lớn hơn 20×20; tăng số xe con và độ mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh tối, bus chiếm gần giữa và person đứng bên trái bus; có hai vật nhỏ ở mép/xa. Mặt đường được chiếu đèn nhưng không trông mưa mạnh.
- Nhận xét nhãn: Bus [211,52,654,279], person [482,209,48,146] và một vật xe nhỏ [113,230,9,4] được ghi visibility 1.0. Vật 9×4 dưới ngưỡng 20×20 nên không giữ.
- Cần cải thiện kịch bản: Loại vật quá nhỏ khỏi bộ huấn luyện; thêm xe con đủ lớn phía xa và tăng rain/wet road để bù ca hiếm.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh tối có xe buýt bị che nhiều (visibility 0.797) và người đứng gần trung tâm. Tư thế che khuất ổn, nhưng khung hình khá trống và ít xe/người khác.
- Nhận xét nhãn: Bus [342,78,492,243] và person [383,209,29,131], visibility 1.0 box sát. Các person/xe visibility 0 là vật khuất hoàn toàn; không nên tạo bbox.
- Cần cải thiện kịch bản: Tăng bus che 50–80% trong một chuỗi frame, thêm xe con hai bên và người khác độ che 40–70%.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh đêm, bus rộng ở giữa và person chính bên phải; có thêm person rõ ở mép phải. Mặt đường hẹp và nhiều bóng tối, nên S-01 đúng nhưng mật độ người vẫn chưa cao.
- Nhận xét nhãn: Bus [97,61,670,274], person chính [665,206,53,152], person mép [904,207,40,92], visibility gần 1.0 đều box sát. Không thấy vật visible bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm 2–3 person giữa bus và mép phải, tăng rain streak và một xe con phía trước đủ kích thước.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cảnh tối có bus gần trung tâm, person đi trước bus và ít xe khác. Ánh đèn tương đối đều, đường không phản chiếu mạnh nên mưa không trông nổi.
- Nhận xét nhãn: Bus [227,75,598,245], visibility 0.982 và person [404,209,40,131], visibility 1.0 box chính xác. Không có visible object thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mặt đường ướt, độ mưa 42 lên 50–55 và bổ sung xe con phía trước cùng người khuất sau bus.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh đêm có đèn mạnh, bus ở trung tâm và person đi phía trước bên phải. Xe con [295,278,81,11], visibility 0.094 gần mép bus và chỉ cao 11 px.
- Nhận xét nhãn: Bus [275,89,539,226], visibility 0.985 và person [599,211,38,117], visibility 1.0 box sát. Xe con dẹt dưới ngưỡng 20×20 nên lọc khỏi dữ liệu huấn luyện.
- Cần cải thiện kịch bản: Dời xe con ra khỏi vùng dưới bus để box cao >20 px; tăng rain/wet road và 2–3 person khuất, giữ bus-person làm frame chính.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Xe buýt chiếm khoảng 50–70% khung ở hầu hết 30 ảnh và một số frame đặt gần camera hơn khoảng 10–12 m, làm giảm không gian quan sát và lặp lại bố cục.
  2. Mưa ở mức tham số 42 thường chỉ thể hiện nhẹ qua độ ẩm nền; ít giọt trên kính, splash hoặc phản chiếu mạnh, trong khi mật độ xe con và người băng qua cũng thấp.
  3. Có nhiều xe con/xe khuất chỉ còn vài pixel hoặc visibility dưới 0.1; một số box nhỏ/dẹt có thể làm nhiễu mô hình nếu không áp dụng lọc kích thước 20×20.
- Tình huống còn thiếu: Chuỗi người ló ra từ hoàn toàn sau bus rồi bước sang 50–100% nhìn thấy; nhiều người cùng lúc ở độ che khác nhau; xe con đủ lớn phía trước; người che bởi bus hoặc xe con; và frame mưa lớn kèm phản chiếu rõ.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03, seed 1729 và mặt trời −8°, đặt bus ở 10–12 m; tăng rain lên 50–55, mây 66–75 và dùng wetness 70–90; tăng 20–30 xe và 8–12 người, thêm 1 xe con phía trước đủ lớn; sinh chuỗi liên tiếp có person xuất hiện phía sau bus ở mức che 20%, 50%, 80% và 100%.
