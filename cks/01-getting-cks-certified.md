# Bài 1 — Getting CKS Certified

Bài mở đầu khóa CKS: vị trí của CKS trong lộ trình chứng chỉ Kubernetes, điều kiện tiên
quyết, miền kiến thức theo curriculum, cách dựng lab luyện tập, khai thác simulator và
tài liệu được mở trong phòng thi, chiến lược luyện tập, kỹ thuật tăng tốc làm bài và
kế hoạch ôn tập theo mốc thời gian.

**Mục tiêu bài học:**

- Hiểu lộ trình chứng chỉ Kubernetes của Linux Foundation và điều kiện thi CKS
- Nắm miền kiến thức và trọng số của curriculum CKS
- Biết hình thức thi, chi phí, quy định phòng thi
- Chọn giải pháp lab và khai thác simulator (killer.sh) + cộng đồng học tập
- Nắm danh mục tài liệu được mở trong phòng thi
- Xác định core skills cần luyện và kỹ thuật tăng tốc làm bài
- Luyện tập với tình huống thực tế và xây dựng kế hoạch ôn tập theo mốc thời gian

## Phần 1 — Lộ trình chứng chỉ Kubernetes của Linux Foundation

| Chứng chỉ | Đối tượng | Trọng tâm |
|---|---|---|
| **KCNA** (Kubernetes and Cloud Native Associate) | Entry-level | Cloud-native core knowledge, kỹ năng user cơ bản |
| **KCSA** (Kubernetes and Cloud Native Security Associate) | Entry-level security | Baseline security configurations, bảo vệ môi trường container, triển khai ứng dụng an toàn |
| **CKAD** (Certified Kubernetes Application Developer) | Developer | Thiết kế, build, configure, expose cloud-native apps; **autoscaling** cho app scalable |
| **CKA** (Certified Kubernetes Administrator) | Administrator | Vận hành production cluster: upgrades, cài cluster từ đầu, care and feeding |
| **CKS** (Certified Kubernetes Security Specialist) | Security | Bảo mật tổng thể: container apps, core K8s components, host OS hardening |

- CKS có phạm vi bảo mật **rộng nhất** trong nhóm: không chỉ ứng dụng mà cả core
  components của cluster và cả **host OS** bên dưới
- Ngoài nhóm Kubernetes chính, Linux Foundation còn cấp chứng chỉ cho từng thành phần
  CNCF: **Prometheus** (PCA), **Cilium** (CCA)...

*(Transcript ghi "KCNSA" — chuẩn hóa thành "KCSA" theo tên chính thức trong repo
cncf/curriculum.)*

## Phần 2 — Điều kiện tiên quyết của CKS

- CKS **chỉ dành cho người đã đỗ CKA**: có thể mua CKS trước, nhưng không thể
  **schedule** kỳ thi cho đến khi hoàn thành CKA
- *(bổ sung từ nghiên cứu ngoài video)* theo Linux Foundation, phải thi CKS khi chứng
  chỉ CKA **còn hiệu lực** — lên lịch thi CKS sớm, đừng để gần hạn 2 năm của CKA

## Phần 3 — Miền kiến thức & trọng số (curriculum v1.31)

| # | Miền kiến thức | Trọng số |
|---|---|---|
| 1 | Cluster Setup | 10% |
| 2 | Cluster Hardening | 15% |
| 3 | System Hardening | 15% |
| 4 | Minimize Microservice Vulnerabilities | 20% |
| 5 | Supply Chain Security | 20% |
| 6 | Monitoring, Logging and Runtime Security | 20% |

- Ba miền cuối chiếm **60%** đề thi — đây là trọng tâm ôn tập chính
- Curriculum bản 1.31 cập nhật tháng 9/2024. Dùng bản PDF trong repo
  [cncf/curriculum](https://github.com/cncf/curriculum/tree/master/cks) làm
  **checklist** duyệt lại trước ngày thi
- *(bổ sung từ nghiên cứu ngoài video)* curriculum hiện hành đã lên **v1.34** — luôn
  đối chiếu repo trước khi thi vì trọng số có thể thay đổi giữa các bản

*(Transcript ghi "Cluster Setup ~15% / System Hardening 10%" — chuẩn hóa thành
10% / 15% theo curriculum chính thức v1.31.)*

## Phần 4 — Thông tin kỳ thi

| Hạng mục | Chi tiết |
|---|---|
| Thời lượng | 2 giờ |
| Hình thức | Online có giám sát (streaming audio/video + screen share), thực hành trực tiếp trên **command line** |
| Môi trường | Máy ảo **Ubuntu Linux** |
| Số câu | 15–20 câu, mỗi câu gồm nhiều sub-task **xếp chồng** — task sau phụ thuộc kết quả task trước |
| Chi phí | $395, kèm 1 lần thi lại miễn phí |
| Điểm đỗ | ≈66% *(theo video)* |
| Kết quả | Email trong vòng 24 giờ |

## Phần 5 — Quy định phòng thi & môi trường làm bài

- **Không** dùng dual monitors, **không** chạy virtual machine, **không** để giấy tờ
  hay tài liệu học trên bàn
- Giám sát viên yêu cầu quay phòng bằng camera; mặt phải luôn xuất hiện trong khung hình
- Browser khuyến nghị: **Chrome**
- Được mở **online documentation** trong lúc thi — nhưng tốc độ là kẻ thù: phải biết
  trước tài liệu nằm ở đâu, không có thời gian đọc dò từng trang
- Đề hiển thị ngay trong terminal. **Chú ý namespace** của từng task — cấu hình đúng
  nhưng đặt sai namespace vẫn mất điểm
- Được cài thêm packages có sẵn trong Linux distro; một số câu có thể yêu cầu
  install components
- Trước ngày thi: đọc trang **Important Instructions** của Linux Foundation cho CKS
  (danh sách phiên bản Windows/Mac/Linux được hỗ trợ)
- Đăng nhập sớm **ít nhất 30 phút** để xử lý sự cố camera/mạng, tránh mất thời gian làm bài

## Phần 6 — Lab môi trường luyện tập

- Lab Kubernetes riêng là nhu cầu **bắt buộc** khi ôn — cách tốt nhất để học từng mục
  trong curriculum, đồng thời là tài sản lâu dài cho engineer làm việc với các công
  nghệ này

| Cách dựng lab | Ghi chú |
|---|---|
| **Minikube**, **Vagrant** | Hai cách phổ biến nhất cho lab local |
| VM trên nền ảo hóa (**Proxmox**...) | Tự cài các VM rồi dựng K8s lên trên |
| Cloud free tier (**Google Cloud**, **Azure**) | Có mức miễn phí; chỉ phù hợp nếu kiểm soát tốt chi phí |

- Dùng cloud: theo dõi **utilization**, không để cluster chạy qua đêm — dễ nhận bill đắt
- Theo tác giả: lab **local** vừa rẻ nhất vừa là một trong những cách học tốt nhất

## Phần 7 — Simulator & cộng đồng học tập

- **killer.sh**: simulator chính thức, **đã bao gồm trong giá đăng ký** thi CKS; mô phỏng
  sát kỳ thi thật (vẫn có vài khác biệt nhỏ). Mỗi chứng chỉ (CKA, CKAD, CKS...) có bộ
  riêng; đăng ký CKS được **2 phiên miễn phí**, mua lẻ khoảng **$30** cho 2 phiên
- Độ khó killer.sh **cao hơn đề thật** — đòi hỏi nhiều chi tiết và nuance hơn; làm tốt
  ở simulator thì khả năng cao vượt đề thật
- **Reddit** (subreddit r/kubernetes): kho tài liệu và tính năng search tốt để tra cách
  vận hành. Không ai đưa đáp án thi — và cũng không nên tìm, vì điều đó làm mất giá
  trị chứng chỉ; hỏi cách hoạt động mới là cách dùng đúng
- **CodeCloud**: tổ chức đào tạo cloud/DevOps có cả simulator; cộng đồng ôn chứng chỉ
  Kubernetes tốt để trao đổi với người cùng mục tiêu

## Phần 8 — Tài liệu được mở trong phòng thi

Kẻ thù lớn nhất là thời gian → phải **thuộc vị trí** và cách search tài liệu trước khi
vào thi. Các nguồn được phép mở trong browser của phòng thi:

| Nguồn | Phạm vi |
|---|---|
| **kubernetes.io/docs** và các subdomain | Toàn bộ tài liệu Kubernetes |
| **Kubernetes blog** | Bài viết kỹ thuật bổ sung |
| Bản dịch ngôn ngữ | Mọi bản dịch sẵn có (vd tiếng Trung) |
| **etcd** documentation | Tài liệu etcd |
| **Trivy** documentation | Tool được curriculum nêu đích danh |
| **Falco** documentation (+ bản dịch) | Tool được curriculum nêu đích danh |
| **AppArmor** documentation | Bắt buộc phải dùng trong đề |

- Danh sách tài nguyên được phép **thay đổi theo thời gian** — kiểm tra trang exam
  information chính thức trước ngày thi để lấy bản mới nhất

## Phần 9 — Core skills của chiến lược luyện tập

| Nhóm kỹ năng | Nội dung cần nắm |
|---|---|
| Foundational security principles | **security contexts/policies** — lifeblood của bảo mật K8s; **RBAC**: ai được truy cập resource nào, ở mức nào; **mã hóa data at rest** bảo vệ etcd (nơi chứa toàn bộ secrets) |
| Network security | Pod communicate nội bộ/ngoại; Services expose pod; **host firewall** thu hẹp attack surface của node |
| Auditing, logging, monitoring | Phát hiện và điều tra sự kiện gần real-time |
| K8s security architecture | Authentication, certificates, các cơ chế bảo mật của môi trường — nắm "lay of the land" |
| Container security | Container **immutable**/read-only (chặn attacker cài công cụ), chống **privilege escalation**; container security policies: mức truy cập, system calls được phép |
| Kỹ năng thực hành | **Bash**: script, pipe vào/ra, nối lệnh; **kubectl** — giao diện chính, dùng nhiều nhất; **docker**/**crictl** — thao tác với container runtime của pod; **YAML** manifest |

## Phần 10 — Security tools nêu đích danh trong curriculum

| Tool | Vai trò |
|---|---|
| **Falco** | Phát hiện hành vi bất thường: dùng **eBPF filters** nhìn thấy system calls của container; cảnh báo, phản hồi và hạn chế truy cập |
| **Trivy** | Scan container/image tìm **vulnerable images** và lỗ hổng phần mềm |
| **kube-bench** | Chạy **CIS Benchmark** (Center for Internet Security) against cluster — kiểm chứng cấu hình bảo mật đã bật đúng chưa, đánh giá hiện trạng môi trường |

*(Transcript phiên âm "kube-control", "Trivi", "Cree CTL", "KubeBench" — chuẩn hóa
thành kubectl, Trivy, crictl, kube-bench.)*

## Phần 11 — Tăng tốc làm bài

Tốc độ là yếu tố quyết định của kỳ thi thực hành — mọi cách rút ngắn thao tác đều cộng
điểm trực tiếp vào thời gian làm bài:

- **Alias**: `alias k=kubectl` — **đã được cấu hình sẵn** trong exam, không cần tự đặt
- **Autocompletion** (bash/zsh, phím Tab) — cũng đã cấu hình sẵn trong exam
- **kubectl Cheat Sheet** trên kubernetes.io — biết chính xác vị trí trang này; nhiều
  lệnh và alias cần dùng đã được ghi sẵn ở đó
- Sinh manifest bằng **dry-run** thay vì gõ tay toàn bộ YAML:

```bash
k run nginx --image=nginx --dry-run=client -o yaml > nginx.yaml
```

- Đóng gói flag dài vào biến môi trường để gõ nhanh:

```bash
export do="--dry-run=client -o yaml"
k run nginx --image=nginx $do
```

- Xóa pod nhanh khi cần reset cấu hình:

```bash
k delete pod nginx --grace-period=0 --force
```

  - Tiết kiệm tới **~30 giây/pod**: bỏ qua chuỗi signaling/graceful shutdown, pod bị
    gỡ khỏi etcd ngay lập tức
  - *(bổ sung cảnh báo ngoài video)* bỏ qua graceful shutdown có thể làm mất dữ liệu
    đang ghi — chỉ dùng để reset nhanh khi thi/luyện tập, không dùng cho workload
    quan trọng trong production
- **Backup file trước khi sửa** — đặc biệt là system file: mất bản gốc là mất khả năng
  revert, không có thời gian khôi phục trong phòng thi
- `k api-resources` — liệt kê toàn bộ resource kèm **SHORTNAMES** để rút gọn lệnh

> **Ghi nhớ thi CKS**:
> - `alias k=kubectl` và autocompletion **đã có sẵn** trong exam — đừng mất thời gian cấu hình lại
> - Tạo biến `export do="--dry-run=client -o yaml"` ngay đầu giờ để sinh manifest nhanh
> - Cần reset cả cụm pod cho câu hỏi: `--grace-period=0 --force` tiết kiệm ~30s/pod
> - Backup mọi file trước khi sửa — kể cả file cấu hình hệ thống

## Phần 12 — Luyện tập với tình huống thực tế

Kỳ thi hands-on đòi hỏi luyện tay nhiều hơn đọc lý thuyết — luyện đúng cách và có kế
hoạch:

- **Tự dựng cluster riêng**: môi trường tự kiểm soát, phá rồi dựng lại bao nhiêu lần
  cũng được — cách đơn giản nhất tích lũy kinh nghiệm và sự tự tin khi configure/secure
  K8s
- **Giả lập security scenarios**: tham khảo các ví dụ trong docs để tự xây tình huống —
  network breach, truy cập trái phép, container bị compromise. Mục tiêu kép: hiểu K8s
  hoạt động bên trong + nhận diện dấu hiệu bất thường
- **Dùng tools thật trong lab**: Falco/Trivy cần load kernel modules → phải có VM. Đề
  thi yêu cầu cài và thao tác các tools này → chuẩn bị sẵn trong lab của mình
- **Viết và apply custom security policies**: từng kịch bản (vd RBAC) phải có cách setup
  **sạch và nhanh** — câu quen tay làm nhanh để dành thời gian cho câu kém chắc hơn
- **Mock exam dưới áp lực thời gian**: luyện trong điều kiện giới hạn giờ để quen nhịp.
  killer.sh là môi trường gần đề thật nhất và **khó hơn đề thật**; được phép
  **download bộ câu hỏi** để chạy lại trên cluster của mình
- Theo dõi **phiên bản**: đề thi thường trễ hơn bản Kubernetes mới nhất *(theo video:
  thời điểm quay K8s 1.30, đề thi dùng 1.29)* — kiểm tra deprecation và tính năng mới
  vì nội dung curriculum bổ sung sẽ dần vào đề
- Kỹ năng **perishable** (dễ mai một): nếu hẹn thi xa ngày bắt đầu học, refresh đều
  đặn — **repetition** là yếu tố quyết định

## Phần 13 — Lịch trình ôn & kỳ vọng

- Chỉ bạn biết mình có bao nhiêu thời gian. Chuyện "đỗ trong 2–3 tuần" trên mạng — lấy
  với **hột tiêu**; ai làm K8s là công việc chính hằng ngày thì tiến độ mới nhanh
- **Deep dive từng mục curriculum** đúng mức kỹ năng đề yêu cầu — đó là thứ sẽ bị hỏi
- Đọc docs và **thực thi lệnh là hai chuyện khác nhau**: biết tài liệu nằm ở đâu ≠ từng
  gõ lệnh và thấy kết quả; kỳ thi chấm thao tác
- **Hẹn lịch thi và đặt mục tiêu** (vd 2–3 tháng) kèm study plan cụ thể. Công việc đột
  xuất xen ngang là bình thường — build vào kế hoạch và thích nghi
- Trước ngày thi: đã luyện killer.sh **đạt điểm tốt đều đặn** → nền tảng vững *(không
  phải đảm bảo đỗ, nhưng là tín hiệu sẵn sàng)*
- Trượt lần đầu vẫn còn **1 lần retake miễn phí** *(nhắc lại Phần 4)* — xem lần đầu là
  trinh sát (recon), lần sau chấm điểm tiếp

> **Ghi nhớ thi CKS**:
> - Hẹn lịch thi cụ thể + study plan có mốc — học không deadline dễ dàn trải
> - Kỹ năng perishable: lặp lại định kỳ đến sát ngày thi
> - killer.sh điểm tốt đều đặn = tín hiệu sẵn sàng; trượt lần 1 vẫn còn 1 retake
