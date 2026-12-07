---
type: guide
created: 2026-12-06
tags:
  - system
  - guide
---

# Hướng dẫn sử dụng hệ thống Notes

## 1. Mục đích

Notes là nơi lưu những kiến thức, điều đã học, kinh nghiệm, trải nghiệm, quyết định, ý tưởng và bài học mà mình muốn có thể tìm lại trong tương lai.

Nguyên tắc chính: **ghi lại để tương lai mình hiểu được, không phải ghi cho thật nhiều hoặc thật đẹp.**

## 2. Cấu trúc tổng quan

- `00 - Inbox`: nơi ghi nhanh mọi thứ khi chưa biết xếp ở đâu.
- `01 - Technology`: kiến thức công nghệ và kỹ thuật.
- `02 - Learning`: quá trình học tập, sách và khóa học.
- `03 - Career`: công việc, kỹ năng và định hướng nghề nghiệp.
- `04 - Personal Development`: thói quen, năng suất và phát triển bản thân.
- `05 - Finance`: kiến thức và ghi chép về tài chính cá nhân.
- `06 - Life`: trải nghiệm và bài học trong cuộc sống.
- `07 - Ideas`: ý tưởng chưa thuộc một lĩnh vực cụ thể.
- `99 - Templates`: các mẫu ghi chú.
- `Projects`: tài liệu gắn với một dự án cụ thể.
- `Resources`: tài liệu nguồn như PDF, ebook và đường dẫn tham khảo.

Nếu chưa chắc một ghi chú thuộc đâu, cứ lưu vào `00 - Inbox`. Đừng dừng việc ghi chép chỉ để phân loại.

## 3. Chọn template nào?

| Nhu cầu                                            | Template               |
| -------------------------------------------------- | ---------------------- |
| Lưu thông tin, khái niệm hoặc ghi chú thông thường | `01 - General Note`    |
| Học một chủ đề, công nghệ, ngôn ngữ hoặc từ sách   | `02 - Learning Note`   |
| Ghi lại một sự việc đã trải qua và điều rút ra     | `03 - Experience Note` |
| Ghi lại một quyết định quan trọng và lý do         | `04 - Decision Note`   |

Không cần dùng template nếu ghi chú chỉ có một vài dòng. Template là trợ giúp, không phải quy định bắt buộc.

## 4. Quy trình sử dụng hằng ngày

1. **Ghi nhanh:** tạo note mới trong `00 - Inbox`.
2. **Đặt tiêu đề rõ nghĩa:** ưu tiên tên giúp nhận ra nội dung khi nhìn trong kết quả tìm kiếm.
3. **Viết bối cảnh:** nếu thông tin có thể không còn rõ sau vài tháng, ghi thêm thời điểm, hoàn cảnh hoặc lý do.
4. **Viết bằng lời của mình:** không cần sao chép nguyên văn tài liệu; hãy ghi điều mình hiểu và điều muốn nhớ.
5. **Phân loại:** khi thuận tiện, chuyển note từ Inbox sang thư mục phù hợp.
6. **Liên kết:** dùng `[[Tên ghi chú]]` khi có một ghi chú liên quan thực sự hữu ích.

## 5. Quy tắc đặt tên

- Dùng tên cụ thể, dễ hiểu: `PostgreSQL Index` tốt hơn `Database Note 01`.
- Một ghi chú nên tập trung vào một chủ đề chính.
- Có thể dùng tiếng Việt hoặc tiếng Anh; chọn cách diễn đạt tự nhiên và nhất quán.
- Không cần thêm ngày vào mọi tên file. Chỉ thêm ngày khi thời gian là một phần quan trọng của nội dung, ví dụ `2026-12-06 - Weekly Reflection`.

## 6. Dùng Tags vừa đủ

Folder trả lời câu hỏi: **ghi chú thuộc lĩnh vực nào?**

Tag trả lời câu hỏi: **ghi chú có tính chất gì?**

Bắt đầu với một số tag đơn giản:
- `#learning`
- `#experience`
- `#decision`
- `#idea`
- `#reference`
- `#review`

Không cần gắn tag cho mọi note. Tránh tạo nhiều tag gần nghĩa nhau.

## 7. Tìm lại ghi chú

Khi cần tra cứu:
1. Tìm bằng từ khóa trong Obsidian Search.
2. Nếu nhớ lĩnh vực, mở folder tương ứng.
3. Nếu muốn tìm theo tính chất, tìm tag như `#experience` hoặc `#decision`.
4. Mở các liên kết `[[...]]` để đi tới ghi chú liên quan.

Hãy đặt tiêu đề và viết nội dung có những từ khóa tự nhiên mà tương lai bạn có thể nhớ để tìm.

## 8. Review định kỳ

Mỗi tuần hoặc khi có thời gian:
- Xem lại `00 - Inbox`.
- Chuyển các note đã rõ chủ đề vào folder phù hợp.
- Bổ sung bối cảnh hoặc bài học còn thiếu.
- Xóa nội dung trùng lặp không còn cần thiết hoặc liên kết tới note chính.
- Không cần đọc lại toàn bộ kho Notes.

## 9. Ví dụ: một ghi chú hoàn chỉnh

Ví dụ về ghi chú trải nghiệm:

**Tiêu đề:** `Lần đầu tự setup môi trường Backend bằng Docker`

- Bối cảnh: bắt đầu một project backend mới.
- Trải nghiệm: tự tạo Dockerfile, compose file và kết nối database.
- Kết quả: ứng dụng chạy được trong container; ban đầu gặp lỗi kết nối do dùng sai hostname.
- Bài học: khi các container giao tiếp trong cùng network, cần dùng service name thay vì `localhost` để kết nối tới container database.
- Lần sau: kiểm tra network, service name và environment variables ngay từ đầu.

Ví dụ này chỉ minh họa cách ghi lại trải nghiệm. Khi áp dụng thực tế, hãy ghi đúng vấn đề và kết quả của chính mình.

## 10. Những điều không cần làm

- Không mất thời gian phân loại ngay lúc đang cần ghi nhanh.
- Không tạo folder hoặc tag mới chỉ vì một ghi chú đơn lẻ.
- Không ép mọi note phải theo template.
- Không cố biến mọi trải nghiệm thành một bài viết dài.
- Không phụ thuộc vào việc nhớ chính xác note nằm ở đâu; hãy dùng tìm kiếm.

**Nguyên tắc cuối cùng:** hệ thống tốt là hệ thống bạn thực sự sử dụng được lâu dài. Ưu tiên ghi lại, sau đó mới cải thiện cách tổ chức.
