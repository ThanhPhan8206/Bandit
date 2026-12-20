# Bandit
[OverTheWire - Bandit](https://overthewire.org/wargames/bandit/).


## Day01
### # Level 0
**1. Lệnh thực hiện:**
```bash
# Cách 1 (Phổ biến):
ssh bandit0@bandit.labs.overthewire.org -p 2220

# Cách 2 (Dùng cờ -l để đẩy tên user ra sau):
ssh bandit.labs.overthewire.org -p 2220 -l bandit0
```
**2. Kết quả thực thi:**<br><br>
<img width="657" height="286" alt="image" src="https://github.com/user-attachments/assets/a7999478-4385-47c7-a743-9131c6d4aa02" />
<br>

### # Level 0 -> Level 1
**1. Lệnh thực hiện:**
```bash
ls          # Hiển thị danh sách các file và thư mục hiện có
cat readme  # Đọc và in nội dung của file readme ra màn hình
```
**2. Kết quả thực thi:**<br><br>
<img width="692" height="177" alt="image" src="https://github.com/user-attachments/assets/edb4aee2-0a58-45bc-9441-6f01d32eaeb9" />
<br>
> 🔑 **KEY:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`
<br>

### # Level 1 -> Level 2
**1. Lệnh thực hiện:**<br>
```bash
Dùng mật khẩu ở level trước để đăng nhập: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```
<img width="590" height="237" alt="image" src="https://github.com/user-attachments/assets/105d9df3-5bba-4d93-899d-34449ed1018a" /><br>
```bash
cat ./-   # Đọc file có tên là "-" bằng đường dẫn tương đối (./) để tránh hệ thống hiểu nhầm "-" là tham số (stdin)
```
**2. Kết quả thực thi:**<br><br>
<img width="326" height="103" alt="image" src="https://github.com/user-attachments/assets/bc8e3c30-c566-4679-96cf-c695c27f0b6d" />
<br>
> 🔑 **KEY:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`
<br>

### # Level 2 -> Level 3
**1. Lệnh thực hiện:**<br>
```bash
cat ./"--spaces in this filename--"
```
**2. Kết quả thực thi:**<br><br>
<img width="512" height="146" alt="image" src="https://github.com/user-attachments/assets/6ca6dcb0-2577-4277-837d-5d7ed061193b" />
<br>
> 🔑 **KEY:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`
<br>

## Day02

### # Level 3 -> Level 4
**1. Lệnh thực hiện:**<br>
```bash
ls
cd inhere                 # Di chuyển vào thư mục "inhere"
ls -la                    # Liệt kê chi tiết toàn bộ file, bao gồm cả file ẩn (bắt đầu bằng dấu chấm ".")
cat ...Hiding-From-You    # Đọc nội dung file ẩn để lấy mật khẩu
```
**2. Kết quả thực thi:**<br><br>
<img width="585" height="297" alt="image" src="https://github.com/user-attachments/assets/5a924cf5-b7a1-47b6-9455-4316168275bf" />
<br>
> **💡 Note:** Trong Linux, các file hoặc thư mục có tên bắt đầu bằng dấu chấm (`.`) là **file ẩn** (ví dụ: `...Hiding-From-You`). Lệnh `ls` thông thường sẽ bỏ qua chúng, do đó phải dùng cờ `-a` (all) trong lệnh `ls -la` (hoặc `ls -a`) mới có thể nhìn thấy.
>
> 🔑 **KEY:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`
<br>

### # Level 4 -> Level 5

**1. Lệnh thực hiện:**<br>
```bash
cd inhere             # Di chuyển vào thư mục "inhere"
ls -la                # Kiểm tra danh sách các file hiện có trong thư mục
strings -f ./-file0*  # Trích xuất các chuỗi văn bản đọc được từ tất cả các file bắt đầu bằng "-file0" kèm tên file (-f)
```

**2. Kết quả thực thi:**<br><br>

<img width="543" height="497" alt="image" src="https://github.com/user-attachments/assets/d9b7859a-2fe1-4a6c-b407-21d5bf14b6a0" />

<br>

> **💡 Note (Kiến thức mới):**
> * **Ký tự đại diện `*` (Wildcard):** Đại diện cho một chuỗi ký tự bất kỳ (từ 0 đến nhiều ký tự). Khi viết `./-file0*`, hệ thống sẽ tự động khớp và thao tác cùng lúc trên tất cả các file có phần đầu là `-file0` (`-file00` đến `-file09`).
> * **Lệnh `strings`:** Quét và trích xuất các chuỗi ký tự đọc được (ASCII/UTF-8, mặc định dài từ 4 ký tự trở lên) ra thành từng dòng riêng biệt, đồng thời loại bỏ hoàn toàn dữ liệu nhị phân (binary) gây lỗi hiển thị. Kết hợp thêm cờ `-f` giúp in kèm tên file ở đầu mỗi dòng kết quả để biết chuỗi mật khẩu nằm ở file nào.
> 
> 🔑 **KEY:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

<br>

### # Level 5 -> Level 6

**1. Lệnh thực hiện:**<br>
```bash
cd inhere                                  # Di chuyển vào thư mục "inhere"
find . -type f -size 1033c ! -executable   # Tìm file thường (-type f), nặng 1033 bytes (-size 1033c) và không có quyền thực thi (! -executable)
cat ./maybehere07/.file2                   # Đọc nội dung file tìm được để lấy mật khẩu
```

**2. Kết quả thực thi:**<br><br>

<img width="532" height="598" alt="image" src="https://github.com/user-attachments/assets/da271b2d-fbab-4419-aa19-d929a44af516" />


<br>

> **💡 Note (Kiến thức mới - Lệnh `find`):**
> * **Cú pháp cốt lõi:** `find <phạm_vi_tìm> <các_điều_kiện_lọc>`
>   * Dấu `.` ngay sau `find` chỉ định phạm vi tìm kiếm bắt đầu từ **thư mục hiện tại** và đệ quy (quét sâu) xuống toàn bộ các thư mục con bên trong. (Nếu thay bằng `/` sẽ tìm trên toàn bộ hệ thống).
>   * Khi viết nhiều điều kiện liền nhau, `find` mặc định hiểu là toán tử **AND** (file phải thỏa mãn đồng thời tất cả các điều kiện).
> * **Giải nghĩa các cờ lọc thuộc tính (Flags) quan trọng:**
>   * **`-type <loại>` (Phân loại đối tượng):** Dùng `-type f` để chỉ lọc **file thông thường** (*regular file*), hoặc `-type d` nếu muốn lọc **thư mục** (*directory*).
>   * **`-size <số><đơn_vị>` (Kích thước):** Lọc theo dung lượng file. Trong đó hậu tố đơn vị gồm: **`c`** (*bytes*), **`k`** (*Kilobytes*), **`M`** (*Megabytes*), **`G`** (*Gigabytes*).
>     * Viết `1033c`: Chính xác bằng 1033 bytes.
>     * Viết `+1033c` hoặc `-1033c`: Lớn hơn (`+`) hoặc nhỏ hơn (`-`) 1033 bytes.
>   * **`-readable` / `-executable` (Quyền hạn):** Kiểm tra file có đọc được (*readable*) hoặc có quyền chạy thực thi (*executable*) hay không.
>   * **Toán tử phủ định `!` (hoặc `-not`):** Đặt dấu `!` (có khoảng trắng phía sau) trước bất kỳ cờ nào để đảo ngược điều kiện. Cụm `! -executable` nghĩa là chỉ lấy những file **KHÔNG** có quyền thực thi.
> 
> 🔑 **KEY:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`
<br>

### # Level 6 -> Level 7

**1. Lệnh thực hiện:**<br>
```bash
find / -group bandit6 -user bandit7 -size 33c 2>/dev/null   # Tìm trên toàn hệ thống (/) file thuộc group bandit6, user bandit7, nặng 33 bytes và ẩn lỗi
cat /var/lib/dpkg/info/bandit7.password                     # Đọc nội dung file tìm được để lấy mật khẩu
```

**2. Kết quả thực thi:**<br><br>

<img width="607" height="86" alt="image" src="https://github.com/user-attachments/assets/7feb50c6-f588-443e-8624-3f89ac779a64" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Tìm kiếm toàn hệ thống (`find /`):** Thay dấu `.` (thư mục hiện tại) bằng dấu `/` (thư mục gốc - root directory) để quét toàn bộ các file trên máy chủ.
> * **Lọc theo chủ sở hữu và nhóm:**
>   * **`-user <tên_user>`:** Lọc các file thuộc quyền sở hữu của người dùng chỉ định (`bandit7`).
>   * **`-group <tên_group>`:** Lọc các file thuộc quyền quản lý của nhóm chỉ định (`bandit6`).
> * **Kỹ thuật ẩn thông báo lỗi `2>/dev/null`:** Khi quét toàn bộ hệ thống (`/`), user thường sẽ bị từ chối quyền truy cập ở nhiều thư mục hệ thống và sinh ra hàng loạt lỗi `Permission denied`. Trong Linux, `2` là luồng lỗi chuẩn (*stderr*), toán tử `>` dùng để chuyển hướng đầu ra, và `/dev/null` là một thiết bị ảo dùng để hủy dữ liệu. Cụm `2>/dev/null` giúp loại bỏ toàn bộ các dòng báo lỗi để chỉ hiển thị đường dẫn file cần tìm.
> 
> 🔑 **KEY:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

<br>

## Day03

### # Level 7 -> Level 8

**1. Lệnh thực hiện:**<br>
```bash
ls                          # Kiểm tra danh sách các file hiện có trong thư mục
grep "millionth" data.txt   # Tìm và in ra dòng có chứa từ khóa "millionth" bên trong file data.txt
```

**2. Kết quả thực thi:**<br><br>

<img width="483" height="157" alt="image" src="https://github.com/user-attachments/assets/36970c1c-99d6-458f-bf2a-7bac2a37c089" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Lệnh `grep` (`grep "<từ_khóa>" <file>`):** Lọc và trích xuất đúng những dòng chứa chuỗi ký tự cần tìm **bên trong nội dung file** (phân biệt với `find` dùng để tìm vị trí file ngoài hệ thống).
> * **Các cờ mở rộng hay dùng:** `-i` (không phân biệt chữ hoa/thường), `-n` (in kèm số thứ tự dòng), `-v` (chỉ in những dòng **không** chứa từ khóa).
> 
> 🔑 **KEY:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

<br>

### # Level 8 -> Level 9

**1. Lệnh thực hiện:**<br>
```bash
ls                        # Kiểm tra danh sách các file hiện có trong thư mục
sort data.txt | uniq -u   # Sắp xếp các dòng trong data.txt rồi lọc ra dòng duy nhất không bị trùng lặp (-u)
```

**2. Kết quả thực thi:**<br><br>

<img width="401" height="165" alt="image" src="https://github.com/user-attachments/assets/128f3f4e-03ae-4120-b079-95aa1d016dbe" />

<br>

> **💡 Note (Kiến thức mới):**
> * **Toán tử Pipe (`|`):** Truyền trực tiếp kết quả đầu ra (*stdout*) của lệnh đứng trước (`sort`) làm dữ liệu đầu vào (*stdin*) cho lệnh đứng sau (`uniq`).
> * **Combo `sort` + `uniq`:** Lệnh `uniq` chỉ nhận diện và xử lý được các dòng trùng lặp khi chúng **nằm ngay sát cạnh nhau**. Do đó, luôn phải dùng `sort` để gom các dòng giống nhau về liền kề trước, sau đó dùng `uniq -u` (*unique*) để trích xuất dòng duy nhất chỉ xuất hiện 1 lần (hoặc dùng `uniq -c` để đếm số lần xuất hiện, `uniq -d` để in các dòng bị trùng).
> 
> 🔑 **KEY:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

<br>


### # Level 9 -> Level 10

**1. Lệnh thực hiện:**<br>
```bash
strings -f data.txt | grep "=="   # Trích xuất các chuỗi đọc được từ file nhị phân data.txt rồi lọc các dòng có dấu "=="
```

**2. Kết quả thực thi:**<br><br>

<img width="462" height="130" alt="image" src="https://github.com/user-attachments/assets/53ad29a2-f6cd-4e5d-afcd-d05ef44760eb" />

<br>

> **💡 Note (Kiến thức tổng hợp):**
> * **Combo `strings` + `grep`:** Kỹ thuật kinh điển trong CTF khi xử lý file nhị phân (binary). Dùng `strings` để lọc bỏ toàn bộ mã máy rác, chỉ giữ lại các chuỗi ký tự ASCII con người đọc được, sau đó truyền qua ống dẫn `|` vào `grep "=="` để bắt chính xác các dòng chứa dấu hiệu nhận biết của mật khẩu.
> 
> 🔑 **KEY:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`


<br>

### # Level 10 -> Level 11

**1. Lệnh thực hiện:**<br>
```bash
ls                  # Kiểm tra danh sách các file hiện có trong thư mục
cat data.txt        # Xem nội dung file data.txt (phát hiện chuỗi mã hóa Base64 kết thúc bằng dấu "==")
base64 -d data.txt  # Giải mã (decode) nội dung Base64 trong file data.txt về văn bản gốc
```

**2. Kết quả thực thi:**<br><br>

<img width="586" height="198" alt="image" src="https://github.com/user-attachments/assets/b7953ec7-8613-4c86-a30d-d127c4a78a0c" />

<br>

> **💡 Note (Kiến thức mới):**
> * **Định dạng Base64:** Chuỗi mã hóa gồm chữ cái (`A-Z`, `a-z`), số (`0-9`), dấu `+`, `/` và thường có dấu `=` hoặc `==` ở cuối để đệm độ dài (*padding*).
> * **Lệnh `base64`:** Công cụ mã hóa và giải mã Base64 trực tiếp trên Linux. Mặc định `base64 <file>` dùng để mã hóa (*encode*), thêm cờ **`-d`** (hoặc `--decode`) để giải mã ngược về văn bản gốc.
> 
> 🔑 **KEY:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`


<br>


### # Level 11 -> Level 12

**1. Lệnh thực hiện:**<br>
```bash
ls                                           # Kiểm tra danh sách file trong thư mục
cat data.txt                                 # Đọc nội dung bị mã hóa dịch vòng ROT13
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt         # Dịch ngược toàn bộ chữ cái hoa/thường theo ROT13
```

**2. Kết quả thực thi:**<br><br>

<img width="475" height="90" alt="image" src="https://github.com/user-attachments/assets/a5664481-f075-44a7-ac85-4c32667b8ccb" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Mật mã ROT13:** Dịch vòng từng chữ cái trong bảng chữ cái 13 vị trí (giữ nguyên số và ký tự đặc biệt); áp dụng ROT13 hai lần sẽ trả về văn bản gốc.
> * **Lệnh `tr` (Translate):** Ánh xạ hoặc thay thế ký tự theo cặp tập hợp (`'A-Za-z'` → `'N-ZA-Mn-za-m'`), nhận dữ liệu qua `<` (redirect từ file) hoặc `|` (pipe).
> 
> 🔑 **KEY:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

<br>


### # Level 12 -> Level 13

**1. Lệnh thực hiện:**<br>
```bash
mkdir /tmp/flag12 && cd /tmp/flag12          # Tạo thư mục tạm trong /tmp (do thư mục ~ không cho ghi)
cp ~/data.txt .                              # Copy file hexdump vào thư mục tạm
xxd -r data.txt f                            # Chuyển ngược hexdump về file nhị phân gốc

file f                                       # Kiểm tra định dạng -> gzip
mv f f.gz && gzip -d f.gz                    # Giải nén lớp 1 (gzip)

file f                                       # Kiểm tra định dạng -> bzip2
mv f f.bz2 && bzip2 -d f.bz2                 # Giải nén lớp 2 (bzip2)

file f                                       # Kiểm tra định dạng -> gzip
mv f f.gz && gzip -d f.gz                    # Giải nén lớp 3 (gzip)

file f                                       # Kiểm tra định dạng -> POSIX tar archive
tar -xvf f                                   # Giải nén lớp 4 (tar) -> ra data5.bin
tar -xvf data5.bin                           # Giải nén lớp 5 (tar) -> ra data6.bin

mv data6.bin data6.bz2 && bzip2 -d data6.bz2 # Giải nén lớp 6 (bzip2) -> ra data6
tar -xvf data6                               # Giải nén lớp 7 (tar) -> ra data8.bin

mv data8.bin data8.gz && gzip -d data8.gz    # Giải nén lớp 8 (gzip) -> ra data8
cat data8                                    # Đọc file ASCII text lấy mật khẩu
```

**2. Kết quả thực thi:**<br><br>

<img width="645" height="227" alt="image" src="https://github.com/user-attachments/assets/6a9a6601-57e6-491b-a337-280b2a1fdd47" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Thư mục tạm `/tmp`:** Khi thư mục hiện tại bị giới hạn quyền ghi (`Permission denied`), dùng `mkdir /tmp/<tên>` hoặc `mktemp -d` để tạo không gian làm việc riêng.
> * **`xxd -r <file_hex> <file_out>`:** Khôi phục file nhị phân gốc từ bản in thập lục phân (hexdump).
> * **Giải nén nhiều lớp:** Luôn dùng `file` để soi định dạng thật trước mỗi bước, đổi đúng đuôi bằng `mv` nếu cần rồi giải nén bằng `gzip -d` (`.gz`), `bzip2 -d` (`.bz2`), hoặc `tar -xvf` (`.tar`).
> 
> 🔑 **KEY:** `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

<br>

### # Level 13 -> Level 14

**1. Lệnh thực hiện:**<br>
```bash
# Thoát khỏi bandit13 về máy Kali (do server Bandit chặn SSH từ localhost)
exit

# Tải file khóa riêng tư sshkey.private về máy Kali bằng SCP
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .

# Cấp quyền bảo mật cho file khóa (chỉ chủ sở hữu được đọc/ghi)
chmod 600 sshkey.private

# Đăng nhập thẳng vào bandit14 bằng khóa riêng tư thay cho mật khẩu
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220

# Đọc file mật khẩu của Level 14
cat /etc/bandit_pass/bandit14
```

**2. Kết quả thực thi:**<br><br>

<img width="807" height="361" alt="image" src="https://github.com/user-attachments/assets/6987edbe-fc7d-4e45-9f27-ba4da212c978" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Lệnh `scp` (Secure Copy):** Sao chép file an toàn giữa máy cá nhân và server qua giao thức SSH. Cờ chỉ định cổng của `scp` là **`-P`** (viết hoa), khác với `-p` của `ssh`.
> * **Lệnh `chmod 600`:** Giới hạn quyền file chỉ cho phép chủ sở hữu đọc và ghi (`-rw-------`). SSH sẽ từ chối dùng Private Key nếu quyền truy cập mở quá rộng.
> * **Cờ `ssh -i <file_key>`:** Chỉ định file khóa riêng tư (*Identity File*) để xác thực đăng nhập không cần mật khẩu.
> 
> 🔑 **KEY:** `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`


<br>

### # Level 14 -> Level 15

**1. Lệnh thực hiện:**<br>
```bash
# Mở kết nối TCP tới cổng 30000 trên localhost bằng netcat
netcat localhost 30000

# Dán mật khẩu của bandit14 (aaWecNkG4FhxJQxz07uiwzVP6bJiYS65) rồi nhấn Enter
# Hoặc chạy gọn trong 1 dòng:
# cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

**2. Kết quả thực thi:**<br><br>

<img width="542" height="140" alt="image" src="https://github.com/user-attachments/assets/ce2269d4-26d6-4789-891f-e1a6eed9b8af" />


<br>

> **💡 Note (Kiến thức mới):**
> * **Lệnh `netcat` (viết tắt `nc`):** Công cụ mạng đa năng dùng để đọc/ghi dữ liệu qua kết nối TCP hoặc UDP trực tiếp từ terminal.
> * **Cú pháp `netcat <host> <port>`:** Kết nối tới một dịch vụ đang lắng nghe trên máy đích (`localhost` là máy hiện tại `127.0.0.1`, cổng `30000`) để gửi dữ liệu xác thực và nhận phản hồi.
> 
> 🔑 **KEY:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

















