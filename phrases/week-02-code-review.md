# Tuần 2: Code Review & Thảo luận Pull Request (PR)

## Thứ 2: Mở & giải thích PR
1. **open a PR**: tạo pull request
   - *Ex:* "I've opened a PR for the HTTP client fix in the order API."
2. **walk (someone) through the changes**: dẫn người khác đi qua các thay đổi
   - *Ex:* "Let me walk you through the changes before you start reviewing."
3. **refactor**: tái cấu trúc code (không đổi hành vi)
   - *Ex:* "I refactored the timeout handling into a shared helper."
4. **clean up**: dọn code thừa, log debug, import không dùng
   - *Ex:* "I also cleaned up some debug logs I added while tracking down the regression."
5. **keep the PR small**: giữ PR gọn, dễ review
   - *Ex:* "To keep the PR small, I'll put the Aurora config changes in a separate PR."

## Thứ 3: Góp ý nhẹ nhàng
nitpick / minor nit, readability, naming convention, worth considering, make sense

## Thứ 4: Phản biện kỹ thuật & edge case
edge case, account for, break existing functionality, backward compatible, fail gracefully

## Thứ 5: Kiến trúc code & bảo trì
tightly coupled, decouple, reusable, hardcode, technical debt

## Thứ 6: Chốt & merge PR
address the comments, push a fix, LGTM, good to merge, hold off on merging

## Lồng thêm trong tuần (nợ từ Tuần 1)
hand over, align on, keep everyone in the loop
