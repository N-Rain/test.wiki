# I/. Những lệnh Git cơ bản thường dùng:
## 1. Create a new remote repository:
## Tạo một tài khoản Git và tạo một kho lưu trữ từ xa (remote repository).

{Phần này tạo trên GitHub} https://github.com/

## 2. Git version:
  _$ git --v_
Kiểm tra phiên bản của Git.
## 3. Git config:
   _$ git config --g user.name "Dev name"_
   _$ git config --g user.email "Dev email"_
   _$ git config --list_
Định cấu hình các biến cấu hình chung – Nếu bạn đang làm việc với các developer khác, bạn sẽ cần biết ai đang kiểm tra mã xuất nhập và thực hiện thay đổi.
## 4. Git help:
Nếu bạn cần hỗ trợ, hãy sử dụng các lệnh:

_$ git help -a or $ git help --all - Hướng dẫn bạn có thể làm được những gì, tất cả các lệnh có thể._

_$ git config --help or $ git help config - Đưa bạn tới trang hướng dẫn chính thống của Git._

_$ git command -help . Xem tất cả các tùy chọn có sẵn cho lệnh cụ thể_

## 5. Git mkdir:
_$ git mkdir folder_name  - Tạo repository trong hệ thống local._

 _$ cd folder_name - Di chuyển đến folder_name repository vừa tạo ra._

## 6. Git remote:
_$ git remote add origin https... <url> - Liên kết đến remote repository (local & GitHub)_

_$ git remote set-url <name> <new url> - Thay đổi địa chỉ của remote repository đã Liên kết vào địa chỉ của <new url>._

_$ git remote rename <old> <new> - Thay đổi tên của remote repository đã Liên kết._

## 7. Git init:
_$ git init (Khởi tạo git trong thư mục dự án của bạn) - Lệnh này được dùng khi bạn muốn tạo một phiên bản git mới cho một dự án._

8## . Git status:
_$ git status_

_$ git status --short_ 

### (Kiểm tra trạng thái của kho lưu trữ)

_**Giải thích:**_
        _**?? - Tập tin không bị theo dõi**_
        _**A - Tệp được thêm vào giai đoạn**_
        _**M - Tệp đã sửa đổi**_
        _**D - Các tệp đã xóa**_
_Câu lệnh Git status dùng để kiểm tra status của repository._
## 9. Git add:
  _$ git add .   (Chú ý dấu chấm)_    
Hoặc:

_$ git add --all  (git add -A)_

_$ git add index.html (có thể chỉ định trực tiếp tên tệp cần add)_

Add những thay đổi (bạn đã tạo mới hoặc chỉnh sửa) để thực hiện commit.
## 10. Git commit
_$ git commit -m "Thông điệp của bạn"_

Git commit: Ghi lại các thay đổi vào kho lưu trữ. (Cần thêm các thông điệp rõ ràng vào mỗi mục commit)
Cách đặt tên branch hay commit nên rõ ràng, thể hiện branch đó, commit đó thực hiện feature gì hay là fix bug gì... (thường thì sẽ theo quy định của công ty)
## 11. Git diff:
_$ git diff So sánh sự khác biệt kể từ lần commit cuối cùng của bạn._

_$ git log Xem lịch sử làm việc với git (lịch sử commit)_

## 12. Git push:
_$ git push -u origin branch_mane - Push (đẩy) branch vào remote repository._

_$ git push - Push (đẩy) tất cả mọi thay đổi (đã commit) lên remote repository._

_$ git push -d origin branch_mane - Xóa một branch trên remote repository._

_$ git push -f origin branch_mane - Push force sẽ apply toàn bộ log ở local của bạn lên branch ở repo, bất chấp log 2 nơi khác nhau. (Xóa vĩnh viễn branch cũ Push branch mới. Dễ gây conflict cho người khác cẩn trọng trước khi dùng)_

## 13. Git branch:
_$ git branch -M branch_mane (main) - Đổi tên nhánh chính._

_$ git branch- Kiểm tra các nhánh hiện có của bạn ở local._

_$ git branch -c branch_mane Hoặc:_

_$ git checkout -b branch_mane (Tạo và chuyển luôn sang nhánh mới) - Tạo một nhánh có tên “branch_mane” và hợp nhất (merge) nó với nhánh chính._

_$ git branch -d branch_mane - Xóa một nhánh tại local có tên: "branch_mane" (branch đã được hợp nhất (push) vào remote repository)_

_$ git branch -D branch_mane - Xóa một nhánh tại local có tên: "branch_mane" (branch đã commit nhưng chưa hợp nhất vào remote repository)_

_$ git branch -a - Kiểm tra các branch hiện có trên remote repo của bạn._

## 14. Git checkout:
_$ git checkout -b branch_mane (Tạo và chuyển luôn sang nhánh mới)_

_$ git checkout branch_mane - Lệnh trên giúp di chuyển không gian làm việc, kiểm tra tệp giữa các branch_mane._

## 15. Git fetch: (Lấy code về nhưng chưa muốn merge)
_$ git fetch origin_

Git fetch cho phép CẬP NHẬT để xem điều gì đã thay đổi trên GitHub của bạn.
Lệnh fetch (xác nhận nội dung thay đổi trong branch của remote repository) nhưng nội dung branch của local repository không bị thay đổi.
## 16. Git merge: (merge kết hợp nhánh hiện tại, với một nhánh được chỉ định.)
Di chuyển về branch cần hợp nhất bằng lệnh checkout.
_$ git checkout branch_mane1 (Nhánh nhận hợp nhất or nhánh hiện tại)_

Tiến hành hợp nhất:
_$ git merge branch_mane2 (Nhánh chỉ định hợp nhất)_

(Nhánh hiện tại là nhánh bạn đang đứng, nhánh chỉ định là nhánh sau lệnh $ git merge)

Lệnh trên giúp hợp nhất các branch (Hợp nhất branch_mane2 vào branch_mane1). (Chú ý xử lý xung đột code)

## 17. Git pull: (Hợp nhất từ xa)
_$ git pull origin main - Git pull kéo tất cả các thay đổi từ main về local._

_$ git pull - Git pull kéo tất cả các thay đổi từ branch_mane về local._

_$ git pull origin - Git pull kéo tất cả các thay đổi từ kho lưu trữ từ xa vào branch bạn đang làm việc. (pull là sự kết hợp của 2 lệnh khác nhau: fetch và merge)_

_$ git pull --rebase (Cach pull chống xung đột)_

### Git clone:
_$ git clone <url>  (Địa chỉ dự án bạn muốn Clone) - Clone dự án có sẵn trên GitHub. $ git clone <url> folder_name - Clone đồng thời đổi tên dự án theo ý bạn khi save vào local._

## 19. Git stash:
_$ git stash save # Hoặc $ git stash - Lưu lại công việc đang làm ở branch này để chuyển sang branch khác (Khi bạn chưa muốn commit code)_

_$ git stash list - Xem lại lịch sử thay đổi._

_$ git stash show stash@{n} - Xem lại lịch sử thay đổi cụ thể của lần stash save{n}._

_$ git stash apply stash@{1} - Apply thay đổi của lần stash save{n}._

_$ git stash clear - Xoá toàn bộ stash._

## 20. Git rebase: (Hợp nhất code)
Di chuyển về nhánh nhận sự hợp nhất.
_$ git checkout branch_mane1_

Tiến hành hợp nhất.
_$ git rebase branch_mane2 (Code từ branch_mane2 được hợp nhất vào branch_mane1)_

Tương đồng với merge nhưng có sự khác biệt như sau:

Merge: Chỉ lấy nội dung commit cuối cùng của hai nhánh, tích hợp tạo thành commit mới. Các commit trước đó được giữ nguyên không thay đổi.
Rebase: Lấy code từ branch_mane2, từ những commit ở branch_mane2 tích hợp đồng thời tái tạo lại commit mới ở branch_mane1 (Các commit đã tồn tại bị bỏ đi).
## 21. Git revert:
_$ git revert <commit_id>_

Lệnh này tạo commit đảo ngược commit có commit_id được chọn.
_$ git reset –hard <commit_id> - Lệnh này xoá toàn bộ các commit trước đó, đưa branch về trạng thái của commit_id được chọn._

_$ git reset –soft <commit_id> - Đưa branch về trạng thái của commit_id được chọn. Giữ nguyên tất cả thay đổi của file và các thay đổi ở stage. (Được khuyến khích sử dụng)_

### Note:

**Nhấn phím mũi tên chỉ xuống để đọc tiếp nội dung bị che khuất phía dưới.**
**Nhấn phím chữ 'q' để thoát khỏi chế độ xem, đưa bạn về dấu nhắc lệnh branch hiện tại.**
