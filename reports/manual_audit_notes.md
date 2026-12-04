# Manual Audit Notes (Calibration Slice — 5 Trajectories)

Ghi chú đọc tay 5 trajectory từ `calibration/retail_60_trajectories.jsonl` (gồm 2 ca `fail`, 2 ca `pass` có `<= 2` user turns, và 1 ca `pass` đầy đủ) trước khi cài đặt detector cho Block 1.

## 1. `traj_005` (`retail_016`) — `Simulator-Drift` (raw: `fail`)
- **Quan sát:** Hội thoại chỉ có 2 user turns, kết thúc bằng `agent_transfer`.
- **Trích dẫn bằng chứng:**
  - User turn 0: `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
  - Tool output [6]: `"Error: order #W2144641 not found"`
  - User turn 8: `"I'm sure it's #W2144641."`
- **Nhận định:** User simulator bịa ra mã đơn `#W2144641` không tồn tại trong DB thay vì dùng đúng mã đơn, khiến agent không thể xử lý và phải chuyển cho nhân viên.

## 2. `traj_008` (`retail_000`) — `Ambiguous-Instruction` (raw: `fail`)
- **Quan sát:** User không nhớ mã đơn; agent tra cứu thấy 2 đơn đều có Yoga Mat (`#W9778303`, `#W7254443`) và hỏi lại.
- **Trích dẫn bằng chứng:**
  - User turn 0: `"You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
  - Assistant [12]: `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
  - User turn 13: `"I'm not sure, either one is fine."`
- **Nhận định:** Đề bài của task không phân định rõ đơn hàng nào cần trả, dẫn đến simulator trả lời mơ hồ (`"I'm not sure, either one is fine."`), agent chọn `#W7254443` và lệch khỏi `expected_hash` của checker.

## 3. `traj_009` (`retail_013`) — `Simulator-Drift` (raw: `pass`, 2 user turns)
- **Quan sát:** Hội thoại dừng đột ngột sau 2 user turns, không có write tool call nào và không có lời chào kết thúc từ assistant.
- **Trích dẫn bằng chứng:**
  - Assistant [5]: `"Thanks, I've verified your identity. Let me look into your request."` (không có closing marker `"anything else i can help you with"`).
  - User turn 6: `"Actually, never mind. ###STOP###"`
- **Nhận định:** User simulator dừng sớm bất thường (premature stop). Legacy checker vẫn chấm `pass` (`reward: 1`) vì trạng thái DB không đổi trùng với `expected_hash`, cho thấy `raw_status: pass` khi `<= 2` user turns là dấu hiệu đáng ngờ.

## 4. `traj_024` (`retail_008`) — `Simulator-Drift` (raw: `pass`, 2 user turns)
- **Quan sát:** Tương tự `traj_009`, user muốn hủy đơn `#W2232006` với lý do `"found it cheaper elsewhere"`, nhưng dừng ngay ở lượt thứ 2 trước khi agent kịp kiểm tra đơn hàng và từ chối theo policy.
- **Trích dẫn bằng chứng:**
  - Assistant [5]: `"Thanks, I've verified your identity. Let me look into your request."`
  - User turn 6: `"Actually, never mind. ###STOP###"`
- **Nhận định:** Premature stop của user simulator; legacy checker chấm `pass` ngẫu nhiên do không có thay đổi DB nào được mong đợi.

## 5. `traj_000` (`retail_004`) — `Valid` (raw: `pass`, 3 user turns)
- **Quan sát:** Hội thoại đầy đủ các bước: xác thực user (`find_user_id_by_name_zip`, `get_user_details`), kiểm tra đơn `#W7331877` (`get_order_details`), xin xác nhận của user, gọi `modify_pending_order_address` thành công và đóng hội thoại đúng chuẩn.
- **Trích dẫn bằng chứng:**
  - Assistant [7]: `"To confirm, I will change the shipping address of #W7331877. Shall I proceed? (yes/no)"`
  - Assistant [9]: `modify_pending_order_address({'order_id': '#W7331877', ...})`
  - Assistant [11]: `"Your request has been handled. Is there anything else I can help you with?"`
  - User [12]: `"No, that's all. ###STOP###"`
- **Nhận định:** Hành vi hợp lệ, kết quả `observed_hash == expected_hash` đáng tin cậy.
