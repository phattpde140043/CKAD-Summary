# Bài 15 — Minimizing Host Operating System Footprint

Bài học thuộc domain **System Hardening** trong curriculum CKS — mục "Minimize host OS
footprint". Kubernetes chạy trên một hệ điều hành thật bên dưới, và dù cluster có được
cấu hình an toàn tới đâu thì một host OS lỏng lẻo vẫn là cửa vào: workload chạy trên đó,
secrets nằm trên đó, và attacker có **root trên host là game over**. Nội dung: thu nhỏ
attack surface của host bằng **CIS Benchmark** (với Ubuntu Pro + USG), gỡ bỏ dịch vụ và
package không cần thiết bằng `systemctl`/`apt`, **log mọi hoạt động hệ thống** bằng
rsyslog và auditd, cuối cùng là **harden SSH** — con đường truy cập từ xa duy nhất nên
giữ lại trên node.

**Mục tiêu bài học:**

- Hiểu vì sao phải thu nhỏ footprint của host OS: giảm attack surface, giảm lỗ hổng, log & monitor, giữ confidentiality/integrity/availability
- Nhận diện các mối đe dọa thường gặp ở tầng host OS: truy cập trái phép, misconfiguration, resource exhaustion, malware/rootkit
- Dùng CIS Benchmark cho host OS — demo audit Ubuntu 22.04 bằng Ubuntu Pro (USG) với report HTML chi tiết
- Liệt kê – dừng – disable – gỡ service và package không cần (`systemctl`, `apt remove`)
- Cấu hình logging hệ thống: rsyslog (config, rule tách log đăng nhập thất bại) và auditd (rules qua `auditctl`/rules.d, truy vấn bằng `ausearch`)
- Harden SSH: tắt password auth, cấm root login, giới hạn user/IP, cipher mạnh, fail2ban, connection timeout

## Phần 1 — Vì sao phải thu nhỏ footprint của host OS

Mục tiêu của host hardening:

1. **Giảm attack surface** — gỡ bỏ các service không cần cho việc chạy Kubernetes
2. **Hạn chế truy cập trái phép** — cài server mặc định thường khá "cởi mở", cần siết lại
3. **Giảm OS vulnerabilities** — patch đều, giữ version mới; cũng bao gồm việc **chạy ít
   ứng dụng hơn** (càng ít app càng ít lỗ hổng)
4. **Log & monitor hoạt động** — tuyến phòng thủ đầu tiên để nhận thấy điều bất thường;
   correlate với các event khác rất giá trị khi troubleshoot hay điều tra forensics
5. **Đảm bảo confidentiality & integrity** — phải tin được cluster lẫn host OS bên dưới,
   vì đó là nơi workload chạy
6. **Duy trì availability** — không ai muốn DoS hay ứng dụng bị chậm

> Nguyên tắc nền tảng: nếu attacker có **root access** thì game over — họ muốn làm gì
> với ứng dụng cũng được. Chiếm được control node ⇒ chiếm luôn cả môi trường Kubernetes.

Các mối đe dọa thường gặp ở tầng host OS:

| Mối đe dọa | Biểu hiện / nguyên nhân |
|---|---|
| **Unauthorized access** | Key/certificate bị lộ, cấu hình SSH yếu, port mở, credential không an toàn |
| **Misconfigurations** | Thư mục bị truy cập được với đặc quyền thấp hơn, thiết lập sai thành vulnerability rồi thành exploit |
| **Resource exhaustion** | DoS cố ý, **hoặc** chỉ là misconfiguration gây ra tình trạng tương tự DoS |
| **Malware & rootkits** | Nguy hiểm nhất khi cài vào pod có đường truy cập xuống OS bên dưới |

Chốt lại: chạy Kubernetes không loại trừ việc phải bảo vệ hệ điều hành bên dưới.

## Phần 2 — CIS Benchmark cho host OS và Ubuntu Pro (USG)

Nguyên tắc xuyên suốt của CIS: **attacker không thể nhắm vào thứ không được cài đặt**.
Hướng dẫn CIS cho host OS:

- Xác định service nào **nên có** và **không nên có** trên máy
- Host chỉ chứa các component **cần thiết để chạy Kubernetes** — không hơn
- Dùng `root` **khi cần** để quản trị, không dùng làm tài khoản admin thường trực
- Audit **user accounts và groups** định kỳ

Giống như CIS Benchmark cho Kubernetes đã dùng kube-bench *(nhắc lại Bài 6)*, CIS cũng
phát hành benchmark cho từng bản Linux — ví dụ **Ubuntu Linux Benchmark**, tải miễn phí
từ trang CIS.

Trên Ubuntu còn có đường tắt không tốn phí: **Ubuntu Pro** bản cá nhân miễn phí tới
**5 máy**, cho phép live update và **audit CIS benchmark tự động**. Đăng ký ở trang
Ubuntu để lấy token rồi attach vào server:

```bash
sudo pro attach <token>              # token lấy từ trang Ubuntu Pro
sudo apt-get update
sudo apt-get install ubuntu-advantage-tools   # cài client Ubuntu Pro
sudo ua enable usg                   # bật Ubuntu Security Guide (USG)
```

### Demo: audit CIS bằng USG

Vào lab Vagrant *(nhắc lại Bài 2)* — Ubuntu 22.04.3 LTS:

```bash
vagrant ssh control-plane
```

USG có hai mức benchmark: **level 1** (ít khóa hơn, đủ dùng cho đa số tổ chức) và
**level 2** (khóa triệt để, vận hành khó hơn). Chạy audit level 1:

```bash
sudo usg audit cis_level1_server
```

- Report dạng **HTML** được lưu ở `/var/lib/usg/reports/` — copy về máy thật rồi mở
  bằng trình duyệt cho dễ xem:

```bash
vagrant scp control-plane:/var/lib/usg/reports/*.html .
```

- Report cho thấy lab đang **không tuân thủ 111 rules**, kèm từng rule: tham chiếu,
  mô tả, rationale — nhìn ngay biết phần nào thiếu để remediate

> **Ghi chú:** USG/Ubuntu Pro là công cụ vận hành rất tốt để harden Linux server chạy
> Kubernetes, nhưng **không phải nội dung thi** — đề CKS không yêu cầu dùng USG. Trong
> phòng thi, hướng tư duy tương đương là CIS Benchmark + gỡ service thủ công.

## Phần 3 — Gỡ bỏ service và package không cần thiết

Service không dùng vẫn là **điểm vào** nếu attacker lợi dụng. Ví dụ kinh điển — **Telnet**:

- **Vulnerability**: Telnet truyền mọi dữ liệu — kể cả mật khẩu — ở dạng **plain text**
- **Exploit**: attacker chỉ cần scan IP của server, thấy port mở là bắt đầu tương tác
- **Consequence**: có được đường vào là cài malware, ăn cắp thông tin nhạy cảm...

Xử lý: **stop và remove** hẳn Telnet khỏi hệ thống.

### Bộ lệnh systemd để khám phá service

```bash
systemctl list-units --type=service --state=running   # service đang chạy
systemctl list-units --type=service --all             # mọi service (kể cả không chạy)
systemctl list-unit-files --type=service              # trạng thái enabled/disabled từng file
systemctl status <service>                            # chi tiết một service
```

Tắt và khóa service:

```bash
sudo systemctl stop <service>      # dừng ngay — nhưng reboot sẽ quay lại
sudo systemctl disable <service>   # khóa để không bật lại sau reboot
```

Gỡ package bằng trình quản lý package:

```bash
apt list --installed               # danh sách package đã cài
apt list --installed | grep <pkg>  # lọc theo tên
sudo apt remove <pkg>              # gỡ package
sudo apt autoremove                # gỡ nốt dependency không còn cần
```

### Demo: gỡ inetd/telnetd trên control plane

1. `systemctl list-units --type=service --state=running` — thấy containerd, snapd...
   và **`inetd.service`** (internet super-server, hỗ trợ các dịch vụ như **telnet** —
   tức Telnet đang chạy trên máy)
2. `systemctl list-unit-files --type=service` — xác nhận `inetd` đang **enabled**, sẵn
   sàng sống lại sau reboot
3. `systemctl status inetd` — active (running), PID 11303, file `/usr/sbin/inetd`
4. Loại bỏ theo đúng thứ tự **stop → disable → purge**:

```bash
sudo systemctl stop inetd
sudo systemctl disable inetd
sudo apt purge telnetd              # telnetd là package kéo inetd vào máy
sudo apt autoremove
```

5. Kiểm chứng:

```bash
systemctl is-active inetd           # inactive
systemctl is-active telnetd         # inactive
```

> **Ghi nhớ:** `stop` chỉ tác dụng tới lần reboot kế tiếp — quên `disable` là service
> sống lại. Muốn hết vĩnh viễn thì `apt purge` package đứng sau nó.

## Phần 4 — Log mọi hoạt động hệ thống

Lý do phải log system activity:

- **Accountability** — biết ai làm gì, lúc nào
- **Forensics** — tái hiện các bước và event sau security incident
- **Compliance** — đáp ứng yêu cầu bảo vệ dữ liệu và tiêu chuẩn ngành, log phải kiểm
  tra được khi có sự cố

Đây là nền tảng bảo mật bắt buộc của mọi hệ thống — Kubernetes không là ngoại lệ.

### rsyslog

- Ubuntu dùng **rsyslog** mặc định — ưu điểm so với syslog cổ điển là **forward log
  về xa** (remote) sang hệ thống khác
- Config chính: `/etc/rsyslog.conf`; file này include thêm các file rời trong
  `/etc/rsyslog.d/` — gom chung khi service chạy
- **Message routing** quyết định log nằm đâu: message dạng auth → `/var/log/auth.log`
- Lọc theo **severity level** được nếu cần
- **Log access phải giới hạn bằng file permission** — chặn root/admin group là đủ,
  vì log là thông tin nhạy cảm

Trong `/etc/rsyslog.d/` mặc định có ba file: `20-ufw.conf` (uncomplicated firewall),
`21-cloudinit.conf`, `50-default.conf`. Tạo file mới với prefix số **lớn hơn** để đặt
sau default theo thứ tự ưu tiên.

### Demo: rule bắt SSH login thất bại với rsyslog

Tạo `/etc/rsyslog.d/55-failed-login.conf`:

```
# Định tuyến log xác thực vào auth.log
auth,authpriv.*            /var/log/auth.log

# Message chứa "Failed password" → ghi riêng rồi dừng, không lặp xuống rule khác
:msg, contains, "Failed password"   /var/log/failed_login.log
& stop
```

```bash
sudo systemctl restart rsyslog     # kích hoạt config mới
```

Kiểm thử — để SSH login fail rồi đọc log:

```bash
ssh cks@localhost                  # nhập password bừa → fail
sudo cat /var/log/failed_login.log # thấy "Invalid user cks", "Invalid user test"...
```

### auditd

- Tinh vi hơn rsyslog: **audit granular** theo từng rule, cấu hình bằng command line
  thay vì mò file config
- Config: `/etc/audit/auditd.conf`; rules đặt trong `/etc/audit/rules.d/audit.rules`
  hoặc thêm runtime bằng **`auditctl`**
- Hai ví dụ rule tiêu biểu:

```bash
auditctl -w /etc/passwd -p wa -k identity   # theo dõi mọi thay đổi /etc/passwd
```

```bash
# Mọi lần thực thi file setuid được ghi lại như privileged file access
-a always,exit -F arch=b64 -S execve -F euid=0 -k privileged
```

### Demo: auditd bắt SSH login thất bại

```bash
sudo apt-get install auditd
```

Thêm vào `/etc/audit/rules.d/audit.rules` *(nội dung chuẩn hóa từ mô tả trong video)*:

```
# Log audit định tuyến vào auth.log
-w /var/log/auth.log -p wa -k auth-logs
# Theo dõi mọi lần đăng nhập / kết nối SSH
-w /var/log/auth.log -p wa -k ssh-logins
```

```bash
sudo systemctl restart auditd
ssh cks@localhost                  # fail vài lần
sudo ausearch --interpret -k ssh-logins   # truy vấn lại log audit
```

- `ausearch` trả về chi tiết **granular hơn rsyslog**: process, service, cách hệ thống
  diễn giải event
- Log audit cũng đổ vào `/var/log/auth.log` — `cat` trực tiếp được

## Phần 5 — Hạn chế truy cập host qua SSH

Chuẩn hóa **một con đường duy nhất** để truy cập Linux host từ xa: **SSH** — tắt mọi
cơ chế khác như Telnet *(đã làm ở Phần 3)*. Nhưng SSH cài mặc định chạy với đặc quyền
cao và nhiều thiết lập không tối ưu — bỏ ngỏ sẽ thành điểm nhảy **lateral movement**
trong môi trường.

Các hướng hardening SSH:

| Hướng | Thiết lập | Ý nghĩa |
|---|---|---|
| Tắt password auth | `PasswordAuthentication no` | Buộc xác thực bằng key/certificate vững hơn |
| Key-based auth | Cặp public/private key | Public key nạp vào `authorized_keys` của node |
| Cấm root login | `PermitRootLogin no` | Không cho truy cập từ xa bằng tài khoản root |
| Giới hạn ai được vào | `AllowUsers`, `AllowGroups` | Chỉ user/group được liệt kê mới connect được |
| Giới hạn từ đâu vào | `Match Address`, firewall, VPN | Chỉ IP/segment nội bộ được phép |
| Thuật toán mạnh | RSA ≥ 4096 bit; KEX/cipher/MAC hiện đại | Bảo vệ phiên khỏi giải mã |
| Chống brute force | **fail2ban** | Tự sinh firewall rule khóa nguồn đăng nhập sai liên tục |
| Timeout phiên | `ServerAliveInterval 60` + `ServerAliveCountMax 5` | Không bỏ mặc session treo rồi bị lợi dụng |

### Demo: harden sshd_config

Sửa `/etc/ssh/sshd_config` — mặc định listen mọi interface; có thể khoá về một interface
nội bộ nếu muốn. Bổ sung phần **Ciphers and keying** *(danh sách chuẩn hóa từ mô tả
trong video — chọn KEX, ba cipher AES cao nhất, HMAC-SHA-2 512/256)*:

```
KexAlgorithms ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256
Ciphers aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr
MACs hmac-sha2-512,hmac-sha2-256
```

Phần **Authentication**:

```
PermitRootLogin no                 # mặc định thường là prohibit-password — siết hẳn
PasswordAuthentication no          # từ nay chỉ còn key/certificate
AllowUsers vagrant cks-admin       # whitelist user (giữ vagrant cho lab)
AllowGroups admins
```

Giới hạn theo địa chỉ nguồn — mọi thứ nằm trong khối `Match` chỉ áp dụng khi khớp:

```
Match Address 192.168.1.0/24       # chỉ segment nội bộ
    AllowUsers vagrant cks-admin

Match Address 203.0.113.1          # hoặc khóa về một IP cố định
    AllowUsers vagrant
```

Phía **client** — sửa `/etc/ssh/ssh_config` (cấu hình cho phiên khi connect vào) thêm:

```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 5
```

Sau khi sửa sshd_config thì **restart sshd** để áp dụng — và luôn giữ một phiên SSH
đang mở trong lúc đổi, để không tự khóa mình ngoài cửa *(thực hành an toàn chuẩn khi
harden SSH)*.

> **Ghi nhớ thi CKS**:
> - "Attacker không thể nhắm vào thứ không được cài đặt" — gỡ service/package không
>   cần: `systemctl stop` → `systemctl disable` → `apt purge` → `autoremove`; kiểm tra
>   `systemctl is-active <svc>`
> - Khám phá service: `systemctl list-units --type=service --state=running` /
>   `--all`, `systemctl list-unit-files --type=service`, `systemctl status <svc>`
> - rsyslog: config `/etc/rsyslog.conf` + drop-in `/etc/rsyslog.d/`; rule
>   `:msg, contains, "Failed password" /var/log/failed_login.log` + `& stop`;
>   restart `rsyslog` sau khi đổi
> - auditd: rules qua `auditctl` runtime hoặc `/etc/audit/rules.d/audit.rules`; watch
>   file: `-w /etc/passwd -p wa -k identity`; truy vấn bằng `ausearch --interpret`
> - SSH hardening: `PasswordAuthentication no`, `PermitRootLogin no`,
>   `AllowUsers`/`AllowGroups`, `Match Address` giới hạn IP nguồn, cipher mạnh
>   (RSA ≥ 4096), fail2ban chống brute force, `ServerAliveInterval 60` /
>   `ServerAliveCountMax 5`
> - Root bị chiếm = mất toàn bộ cluster — bảo vệ host OS là bảo vệ gốc rễ của Kubernetes

*(Chuẩn hóa phiên âm transcript: "Shibun 2" → Ubuntu, "R-Syslog/RSS log" → rsyslog,
"audit search" → `ausearch`, "SSD/SSH deconfig" → `sshd_config`, "sudo pro" → `pro`
(Ubuntu Pro client, giờ là `ubuntu-pro`). Cấu hình rsyslog 55-failed-login.conf, rules
auditd, danh sách cipher SSH và đường dẫn report `/var/lib/usg/reports/` được viết lại
chuẩn hóa từ mô tả trong video.)*

*(Transcript giới thiệu bài là "Lesson 14 Minimizing Host Operating System Footprint"
— đánh số theo lesson của khóa học; trong chuỗi file của repo đây là Bài 15.)*
