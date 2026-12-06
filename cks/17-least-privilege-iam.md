# Bài 17 — Use Least Privilege Identity and Access Management

Bài học thuộc domain **System Hardening** trong curriculum CKS — mục "Minimize IAM
roles". Sau khi đã harden OS *(Bài 15)* và kernel *(Bài 16)*, bài này khóa **danh
tính trên chính node** và **trên cloud provider** tích hợp với Kubernetes: một
user/program/system chỉ được giữ **tập đặc quyền tối thiểu** cần thiết để hoàn
thành công việc cụ thể. Nội dung: nguyên tắc least privilege và vì sao nó giảm
rủi ro; host-based IAM (user, group, ownership file K8s, sudoers, SSH, rbash,
PATH, ACL); theo dõi thay đổi bằng **auditd**; và **cloud-based IAM/RBAC** — cách
danh tính cloud map về service account trong K8s kèm các rủi ro.

**Mục tiêu bài học:**

- Hiểu nguyên tắc **least privilege**: định nghĩa, giảm attack surface, chứa
  đựng breach (chặn "jump point"), tuân compliance và hỗ trợ audit/incident
  response
- Host-based IAM: rà soát và quản trị user/group trên node (`/etc/passwd`,
  `/etc/group`, `adduser`/`groupadd`/`usermod`), gán ownership + permission cho
  `/etc/kubernetes` và PKI
- Hạn chế đặc quyền user: **sudoers fine-grained** (drop-in `/etc/sudoers.d`),
  harden SSH (cấm root, key-only, `AllowGroups`), **rbash** và thu hẹp `PATH`
- Kiểm soát chi tiết hơn bằng **ACL** (`setfacl`) và theo dõi mọi thao tác trên
  thư mục nhạy cảm bằng **auditd** (`auditctl`, `ausearch`)
- Cloud-based IAM/RBAC: role + policy ở cloud provider, mapping về K8s qua
  webhook → service account, good practices (token rotation, MFA) và rủi ro
  (pod chạm metadata API, credential reuse)

## Phần 1 — Nguyên tắc least privilege

### Định nghĩa

- **Least privilege**: user, program hay system chỉ được vận hành với **tập đặc
  quyền tối thiểu** cần thiết để hoàn thành một tác vụ cụ thể
- Trọng tâm: **giảm access ⇒ giảm risk** — càng nhiều quyền, rủi ro càng lớn khi
  có sự cố
- Đặc biệt quan trọng thời cloud: việc spin up service/VM/Cloud workload quá dễ
  dàng dẫn tới **nhiều account highly-privileged** dùng để tương tác các dịch vụ
  đó — least privilege là cơ chế chủ chốt để kiềm chế

### Vì sao quan trọng với Kubernetes

- **Giảm attack surface**: hạn chế điểm vào tiềm năng của attacker
- Account nhiều quyền là **mục tiêu "juicy"** — attacker luôn muốn leo thang
  đặc quyền và truy cập tới các component khác của cluster
- **Thu hẹp phạm vi tổn hại**: giới hạn được hành động của một account bị
  compromise ⇒ giảm độ phơi nhiễm và chi phí dọn dẹp sau sự cố
- **Chứa đựng sự lây lan**: account bị khóa chặt không thể dùng làm **jump
  point** nhảy sang hệ thống khác
- **Đáp ứng compliance**: hầu như mọi security best practice / quy định tuân
  thủ đều có mục về least privilege — dễ chứng minh đang làm đúng
- **Auditing & incident response dễ hơn**: định nghĩa access/role rõ ràng ngay
  từ đầu giúp rà soát nhanh khi có việc

### Hai vùng áp dụng: host và cloud

| | Host-based IAM | Cloud-based IAM |
|---|---|---|
| Phạm vi | Từng **node** K8s (user OS, file, sudo) | Tài nguyên của **cloud provider** tích hợp K8s |
| Cơ chế | User/group Unix, ownership, permission, sudoers, rbash | Role = tập permission theo job, policy quản qua dashboard |
| Bảo vệ | `/etc/kubernetes`, certificates, binaries, config, manifests | Ai được truy cập/quản lý cluster, service, action, resource |
| Nguyên tắc chung | Nhóm user theo nhu cầu (developer vs system maintainer), separation of duties: **đọc ≠ ghi** — người xem config không cần quyền sửa | Permission granular theo trách nhiệm công việc, role inheritance |

## Phần 2 — Host-based IAM: user, group và ownership

### Khung host-based IAM

- Framework quản lý **toàn bộ digital identity & access right** trên node: xác
  thực (authentication), cấp phép (authorization), định danh user
- Kiểm soát truy cập tới **tài nguyên critical trên K8s node** — quan trọng
  ngang RBAC bên trong Kubernetes
- Bảo vệ: truy cập node-level resource/config, cập nhật OS; chặn truy cập trái
  phép vào system component; giảm thiểu breach nếu account bị compromise

### Rà soát user & group hiện có

```bash
cat /etc/passwd    # danh sách toàn bộ account
cat /etc/group     # danh sách group + thành viên
sudo -l -U <user>  # xem user có quyền sudo những gì
```

Cấu trúc một dòng `/etc/passwd` (ví dụ account do Vagrant tạo, UID từ **1000**
trở lên là account người dùng trên Ubuntu):

```text
k8s-operator:x:1001:1001:,,,:/home/k8s-operator:/bin/bash
└── username ─┘ │   │   │        └─ home dir        └─ shell
                │   │   └ group ID (GID)
                │   └ user ID (UID)
                └ password thật nằm trong /etc/shadow
```

- Rà từng account: nhiều account service được cài mặc định có thể **không cần**
  (IRC là ví dụ) — gỡ bỏ để giảm bề mặt
- Tương tự với `/etc/group`: hàng loạt group legacy của Ubuntu (mail, news, fax,
  dialout, cdrom...) — rà và dọn

### Demo: tạo user + group gói quyền

Nguyên tắc: **không bao giờ dùng root làm account quản trị thường trực** — tạo
account riêng cho từng người để áp least privilege:

```bash
sudo adduser k8s-operator        # đặt password, tab qua name/room/phone
grep k8s-operator /etc/passwd    # UID/GID 1001, home /home/k8s-operator, /bin/bash

sudo groupadd k8s-ops            # group "ops" gói các admin K8s lại
sudo usermod -aG k8s-ops k8s-operator
grep k8s-ops /etc/group          # k8s-ops:x:1002:k8s-operator ✓
```

> Mỗi user tự sinh một group cùng tên; muốn gán quyền **tập thể** thì đặt
> permission lên group (như `k8s-ops`) — user thừa kế quyền của group, đúng
> tinh thần "bundle users, cấp quyền theo nhóm".

### Lockdown file & directory của Kubernetes

```bash
# Thư mục config của K8s: chỉ owner được vào
sudo chmod 700 /etc/kubernetes
sudo chown -R root:root /etc/kubernetes

# File nhạy cảm: chỉ owner được đọc/ghi
sudo chmod 600 /etc/kubernetes/admin.conf
sudo chown root:root /etc/kubernetes/admin.conf

# Toàn bộ certificates (PKI) — nếu kẻ xấu ghi được vào đây,
# chúng có thể tự thêm certificate của mình vào cluster
sudo chmod -R 600 /etc/kubernetes/pki
sudo chown -R root:root /etc/kubernetes/pki
```

- `700` = rwx cho **riêng owner** (directory); `600` = rw cho riêng owner (file)
- Owner đặt là **root** vì các process cấp cao của K8s chạy ở quyền này — user
  thường không đọc, không ghi, thậm chí không thấy được các file này
- Muốn tìm thêm khuyến nghị ownership/permission: chạy **kube-bench** *(Bài 6)*
  — nó rà và chỉ rõ từng file K8s cần chmod/chown thế nào

## Phần 3 — Hạn chế đặc quyền: sudoers, SSH, rbash, PATH

### Fine-grained sudo qua `/etc/sudoers.d`

Không phải ai cũng cần sudo, và sudo **có thể giới hạn từng lệnh**. Tạo drop-in
riêng cho group bằng `visudo` (kiểm tra cú pháp trước khi lưu):

```bash
sudo visudo -f /etc/sudoers.d/k8s-operators
```

```sudoers
%k8s-ops ALL=(ALL) NOPASSWD: /usr/bin/kubectl, /usr/bin/kubeadm
```

Ai thuộc `k8s-ops` chạy sudo **không cần password** và chỉ chạy đúng **kubectl
và kubeadm** — muốn thêm lệnh nào thì liệt kê thêm (ví dụ chỉ cho `cat` một file
cụ thể). Kiểm chứng bằng cách đăng nhập user rồi thử:

```bash
su - k8s-operator        # nhập password (dùng su - để lấy môi trường đúng)

sudo kubectl version     # chạy được — nằm trong danh sách cho phép
sudo cat /etc/hosts      # "not allowed to execute" — bị sudoers chặn ✓
```

### Harden SSH

Ubuntu chia nhỏ config SSH qua `Include` — **không sửa** `sshd_config` chính mà
tạo drop-in trong `sshd_config.d`:

```bash
sudo nano /etc/ssh/sshd_config.d/50-hardening.conf
```

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowGroups k8s-ops
```

- `PermitRootLogin no` — cấm SSH thẳng bằng root (rất nguy hiểm)
- `PasswordAuthentication no` + `PubkeyAuthentication yes` — chỉ xác thực bằng
  public key, bỏ password
- `AllowGroups k8s-ops` — chỉ group operators được SSH vào node: IAM của OS
  quyết định ai chạm được cluster từ ngoài

```bash
sudo systemctl restart sshd    # nạp cấu hình mới
```

*(Trùng hướng harden SSH đã làm ở Bài 15 — đây là góc nhìn IAM: giới hạn SSH theo
group, khóa root.)*

### rbash — restricted bash và thu hẹp PATH

- **rbash** là shell bash bị giới hạn: mặc định chặn `cd`, chặn sửa/gỡ
  `PATH`/`SHELL`/biến môi trường, chặn pipe/redirect output, chặn chạy script —
  hạ đặc quyền account xuống mức tối thiểu
- Phù hợp account **phạm vi hẹp** (viewer); không dùng cho admin thật vì cần
  đủ chức năng

```bash
sudo usermod -s /bin/rbash k8s-operator
grep k8s-operator /etc/passwd    # shell giờ là /bin/rbash

su - k8s-operator
cd /tmp      # rbash: cd: restricted ✓
```

- **Thu hẹp PATH**: export `PATH` chỉ chứa vài thư mục cần thiết vào
  `~/.bash_profile` của user — lúc đăng nhập user chỉ chạy được lệnh nằm trong
  các path đó, giảm nguy cơ dùng lệnh ngoài phạm vi

## Phần 4 — ACL và auditd: kiểm soát chi tiết + giám sát

### ACL — Access Control List (thực tế, ít gặp trong thi)

`chmod/chown` ở Phần 2 đủ cho kỳ thi; thực tế muốn **fine-grained hơn** dùng ACL:

```bash
sudo apt-get install -y acl
sudo setfacl -R -m g:k8s-ops:rx /etc/kubernetes   # group k8s-ops: read + execute
sudo setfacl -R -m g:k8s-ops:rx /var/lib/kubelet  # bảo vệ kubelet — "trái tim"
```

Kubelet chạy toàn bộ pod/container của node nên thư mục của nó cũng phải được
kiểm soát chặt như `/etc/kubernetes`.

### auditd — ghi log mọi thao tác lên thư mục nhạy cảm

Mặc định chỉ có syslog; **auditd** cho công cụ quản lý log tốt hơn nhiều:

```bash
sudo apt-get install -y auditd
```

Tạo rule theo dõi **ghi/xóa** trong các thư mục vừa khóa:

```bash
sudo tee /etc/audit/rules.d/kubernetes.rules <<'EOF'
-w /etc/kubernetes/ -p wa -k kubernetes-config
-w /var/lib/kubelet/ -p wa -k kubelet
EOF

sudo systemctl restart auditd
sudo auditctl -l        # liệt kê rules — xác nhận đã nạp ✓
```

Sinh sự kiện thử (create + delete file trong hai thư mục bị theo dõi):

```bash
sudo touch /etc/kubernetes/testfile && sudo rm /etc/kubernetes/testfile
sudo touch /var/lib/kubelet/testfile && sudo rm /var/lib/kubelet/testfile
```

Tra cứu log theo keyword đã gán:

```bash
sudo ausearch -k kubernetes-config
# thấy đủ event: tạo file, DELETE, lệnh rm, ai chạy, lúc nào...
sudo ausearch -k kubelet       # tương tự cho phía kubelet
```

Thực tế sẽ **pipe log này về hệ thống alert** để trigger khi có thay đổi — đây
là loại auditing cần duy trì để giữ mức bảo mật của host. *(auditd/ausearch đã
giới thiệu ở Bài 15; ở đây áp cụ thể cho thư mục K8s.)*

## Phần 5 — Cloud-based IAM/RBAC và rủi ro

### Cách cloud IAM tích hợp với Kubernetes

- Đa số workload K8s đều có **cloud component** — dùng IAM của provider để dựng
  cluster nhanh là mô hình phổ biến
- Cloud IAM cung cấp kiểm soát tương đương host-based IAM **cộng thêm** quản trị
  truy cập tài nguyên cloud: role = tập permission cho một job, policy định
  service/action/resource nào được truy cập, quản lý qua dashboard của provider
- Tích hợp K8s: cloud IAM **map user/role vào trong cluster** — dễ tạo user K8s
  hơn; **role inheritance** giảm công quản trị (tương tự **aggregated roles**
  native K8s — *Bài 12*)
- Cơ chế: quản lý username/token ở cloud provider, profile map sang đặc quyền
  tương ứng; trong K8s có **webhook map identity đó về một service account** —
  cấu hình một lần ở dashboard, dùng được bên trong K8s

### Rủi ro cần chú ý

- **Pod có thể chạm dịch vụ cloud**: metadata API, DNS records, load balancer,
  database service... — các service này gắn quyền với user/token cụ thể; phải
  kiểm soát chặt token/user nào được chạm gì ở phía cloud *(nhắc lại SSRF
  metadata — Bài 7)*
- Credential/root bị dùng bừa: đừng dùng root account cho mọi việc

### Good practices

- **Hạn chế tái sử dụng admin credential** — không dùng chung một credential
  admin cho mọi tương tác với cluster
- **Enforce token rotation mạnh**, quản lý log hoạt động user khi kết nối vào
- **Least privilege** ở mọi tầng quyền cloud
- **MFA** — nhiều provider khuyến nghị thậm chí bắt buộc
- **Kết hợp cả hai phía**: NetworkPolicy trong K8s chặn pod, **cộng** firewall
  rule + access policy của cloud provider — phải đầu tư thời gian cho cả hai

> **Ghi nhớ thi CKS**:
> - Least privilege = quyền tối thiểu cho từng tác vụ; giảm attack surface,
>   chặn privilege escalation và jump point, dễ audit/compliance
> - User/group: `adduser`, `groupadd`, `usermod -aG <group> <user>`; xem qua
>   `cat /etc/passwd` (UID ≥ 1000 là người dùng) và `cat /etc/group`; kiểm quyền
>   sudo của user: `sudo -l -U <user>`
> - File K8s: `chmod 700 /etc/kubernetes`, `chmod 600 admin.conf`,
>   `chmod -R 600 /etc/kubernetes/pki` + `chown root:root` — kube-bench chỉ các
>   mục còn thiếu
> - sudoers drop-in: `sudo visudo -f /etc/sudoers.d/<tên>` với dòng
>   `%<group> ALL=(ALL) NOPASSWD: /path/lệnh1, /path/lệnh2`
> - SSH: sửa drop-in `/etc/ssh/sshd_config.d/*.conf` (không sửa file chính):
>   `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication
>   yes`, `AllowGroups <group>` → `systemctl restart sshd`
> - rbash: `sudo usermod -s /bin/rbash <user>` — chặn `cd`, sửa PATH, pipe,
>   script; thu hẹp PATH qua `~/.bash_profile`
> - ACL: `setfacl -R -m g:<group>:rx <dir>` — chi tiết hơn chmod
> - auditd: rule `-w <dir> -p wa -k <key>` trong
>   `/etc/audit/rules.d/kubernetes.rules`; nạp lại + xem bằng `auditctl -l`;
>   tra cứu bằng `ausearch -k <key>`
> - Cloud IAM: map user/role → K8s qua **webhook → service account**; tránh
>   credential reuse, rotate token, MFA, kết hợp NetworkPolicy + cloud firewall

*(Chuẩn hóa transcript: "Etsy" → `/etc`, "ChangeMod" → `chmod`, "kube-control" →
`kubectl`, "kube-admin" → `kubeadm`, "AU search" → `ausearch`, "audit CTL dash
L" → `auditctl -l`, "vi-sudo ... sudoers directory" → `visudo -f
/etc/sudoers.d/...`, " Lease Privilege" = phiên âm sai của "Least Privilege".
Nội dung dòng sudoers, drop-in SSH, rule auditd và cấu trúc `/etc/passwd` được
viết chuẩn hóa từ mô tả trong video. Lệnh `usermod` demo dùng `-aG` (append
group) thay vì `-G` như transcript nói tắt — `-G` không có `-a` sẽ xóa user khỏi
các group phụ khác.)*

*(Transcript giới thiệu bài là "Lesson 17 Use Least Privilege Identity and
Access Management" — đánh số theo lesson của khóa học; nối tiếp chuỗi file của
repo (Bài 16 = Lesson 16) nên đây là Bài 17.)*
