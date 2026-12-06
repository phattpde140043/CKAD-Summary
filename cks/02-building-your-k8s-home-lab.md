# Bài 2 — Building Your K8s Home Lab

Bài thực hành đầu tiên của khóa: dựng lab Kubernetes cá nhân để ôn CKS. So sánh các lựa
chọn local/cloud và free tier, nắm yêu cầu lab đúng hình dạng đề thi, làm quen bộ công
cụ dựng cluster (Minikube, kubeadm, Vagrant, kops) và Killer Coda — kết thúc bằng hai
demo hoàn chỉnh: lab local bằng Vagrant và cluster trên Google Cloud bằng kops.

**Mục tiêu bài học:**

- Chọn hướng dựng lab: local hay cloud, dựng từ đầu bằng kubeadm hay dùng giải pháp turnkey
- Nắm yêu cầu tài nguyên lab theo chuẩn đề thi (2 VM: control plane + worker node)
- Hiểu vai trò từng công cụ: Minikube, Docker Desktop, Kind, kubeadm, Vagrant, kops, Killer Coda
- Chạy demo dựng cluster local bằng Vagrant + kubeadm + Cilium
- Chạy demo triển khai cluster lên Google Cloud bằng kops — và dọn dẹp tài nguyên để không bị tính phí

## Phần 1 — Các lựa chọn dựng lab

Dựng home lab vừa thú vị vừa nhiều quyết định phải đưa ra *(nhắc lại Bài 1 Phần 6)*:

| Câu hỏi | Lựa chọn |
|---|---|
| Local hay cloud? | **Local**: dễ truy cập mỗi ngày, không lo chi phí. **Cloud**: tận dụng free trial/credits |
| Dựng từ đầu hay dùng sẵn? | **kubeadm** dựng từ đầu (giống cách học CKA) hoặc dùng script/box dựng sẵn qua **Vagrant** |
| Giải pháp turnkey local? | **Minikube** (dễ nhất), **Docker Desktop** (K8s tích hợp sẵn), **Kind** (Kubernetes in Docker) |

## Phần 2 — Cloud free tier

| Provider | Ưu đãi |
|---|---|
| **Google Cloud** | ~$300 credit dùng thử |
| **DigitalOcean** | ~$200 credit, hạn ~60 ngày |
| **Azure**, **AWS** | **Free tier** xác định trước: miễn phí dưới ngưỡng utilization, vượt ngưỡng mới bắt đầu tính phí (thường không đắt) |

- Dùng VM kích thước nhỏ khi luyện tập → chi phí gần như không đáng kể
- Nguyên tắc: **không để cluster chạy qua đêm** — xóa/tắt sau khi học (xem Phần 10)

## Phần 3 — Yêu cầu tài nguyên lab (theo chuẩn đề thi)

- Tối thiểu **2 virtual machines**: 1 **control plane** + 1 **worker node** — đề thi CKS
  chạy trên đúng hình dạng 2 VM này
- Cấu hình mỗi VM:

| Thành phần | Yêu cầu |
|---|---|
| OS | **Ubuntu 22.04** |
| RAM | ~4 GB |
| CPU | 2 vCPU |
| Storage | 50 GB |

## Phần 4 — Minikube

- Cách **nhanh nhất** có cluster hoạt động: tải về, cài, chạy — turnkey hoàn toàn
- Chạy được trên Linux/Mac/Windows; dùng nhiều **virtualization driver** tùy nền tảng:
  Docker, VirtualBox, VMware...
- **Apple Silicon**: dùng biến thể **ARM** — VirtualBox không khả dụng; dùng VMware hoặc
  Parallels, và các VM phải là VM ARM
- Phiên bản: có bản K8s hiện hành + tối đa **6 bản trước đó**. Không phải bleeding edge
  (cập nhật chậm hơn bản mới nhất) — nhưng tiện để **chỉ định version cũ** khi cần test
- Hỗ trợ **multi-node** — đủ chức năng làm môi trường test cho nhu cầu Kubernetes

## Phần 5 — Minikube add-ons

- Điểm mạnh nhất của Minikube: kho **add-ons** — những thành phần vốn phải tự deploy
  thủ công nếu tự dựng cluster từ đầu
- Bật bằng một lệnh:

```bash
minikube addons enable <tên-add-on>
```

- Ví dụ: load **Istio**, **Cilium**... để test tính năng mới gần như tức thì
- Yêu cầu tài nguyên thấp — chạy được cả khi offline (vd trên máy bay) nếu **download
  toàn bộ images trước**

## Phần 6 — kubeadm

- Cách dựng cluster **từ đầu** theo chuẩn — ai đã học CKA đều quen thuộc
- Tạo cluster "minimally working" nhưng tuân theo **good practices và security
  practices** cần có
- **Liên quan trực tiếp đến CKS**: nâng cấp cluster (cluster upgrade) trong đề thường
  thực hiện bằng kubeadm
- Triển khai được trên bất kỳ VM nào: local, cloud, kể cả **Raspberry Pi**
- Yêu cầu tài nguyên nhẹ — *(theo video: tác giả nhân đôi cấu hình tối thiểu để chắc
  chắn: 4 GB RAM + 2 vCPU)*; đối chiếu yêu cầu hiện hành trong tài liệu kubeadm
- Vì sẽ dành nhiều thời gian thao tác với kubeadm trong đề → một số trường hợp nên dựng
  luôn lab bằng kubeadm để quen tay

## Phần 7 — Vagrant

- Nền tảng tạo VM dễ dàng — thực chất là **wrapper tự động hóa việc dựng VM**
- **Vagrant Cloud**: kho **box** dựng sẵn — muốn Ubuntu 22.04 thì đã có box (kèm biến
  thể ARM và các nền tảng khác)
- Vòng đời bằng 3 lệnh chính:

```bash
vagrant up       # dựng VM theo Vagrantfile (file spec mô tả cấu hình)
vagrant halt     # tắt VM có lưu trạng thái — quay lại sau
vagrant destroy  # xóa hẳn để dựng lại từ đầu
```

- Tương thích nhiều provider: **VirtualBox, Hyper-V, Docker, VMware**
- **Apple Silicon/ARM**: VirtualBox (tại thời điểm quay video) không hỗ trợ → dùng
  **VMware Fusion** (tác giả dùng — Vagrantfile trong repo khóa học viết cho VMware)
  hoặc đổi sang **Parallels** (làm được nhưng tác giả không có thiết bị để test)
- Có plugin dùng Vagrant với cloud provider nhưng **không phải cách dùng Vagrant tốt
  nhất** — muốn cloud thì theo cách ở Phần 10
- Khuyến nghị của tác giả: **kết hợp nhiều cách học nhưng ưu tiên local** — máy ~16 GB
  RAM + CPU kha khá là chạy thoải mái nhiều VM

## Phần 8 — Killer Coda

| Hạng mục | Chi tiết |
|---|---|
| Đây là gì | **Playground miễn phí** với exercises & scenarios, có bộ riêng cho CKS; do chính nhóm phát triển **killer.sh** xây dựng *(nhắc lại Bài 1 Phần 7)* |
| Giao diện | Giống phòng thi CKS: bên trái đề bài, bên phải terminal thao tác |
| Bản free | ~60 phút mỗi phiên |
| Bản trả phí | ~4 giờ, chạy được 3 scenario cùng lúc |
| Hạn chế | **Không lưu trạng thái** — không pause rồi quay lại; hết giờ là môi trường bị recycle |

- Địa chỉ: [killercoda.com](https://killercoda.com) — kho scenario tốt để luyện tay
  trước khi tự xây scenario cho riêng mình

## Phần 9 — Demo: lab local với Vagrant + kubeadm

### Demo 1 — Kiểm tra cấu hình repo và khởi động

- Repo khóa học chứa Vagrantfile + cấu hình; file settings cho thấy các tùy chọn:
  **số node**, **phiên bản phần mềm** (K8s, OS), kiến trúc (**ARM64** trên Apple Silicon)
- Cấu hình demo: **K8s 1.29.3** chạy trên **Ubuntu**

```bash
vagrant version   # xác nhận Vagrant đã cài và cập nhật
vagrant up        # pull box về, dựng VM, cài K8s bằng kubeadm, join các node (~5–10 phút)
```

### Demo 2 — Kiểm chứng cluster

```bash
kubectl get nodes   # từ máy host: 1 control plane + 2 worker — version 1.29.3
```

- `kubectl` trên host thấy cluster ngay vì quá trình cài Vagrant **copy kubeconfig** về
  máy

```bash
vagrant status              # trạng thái 3 VM đang chạy trên VMware Fusion
vagrant ssh control-plane   # hoặc node-01 / node-02 — vào từng VM
```

- Bên trong là **VM đầy đủ**: thao tác với kernel, tự cài package riêng — môi trường
  đúng nghĩa cần cho các bài lab security của CKS *(nhắc lại Bài 1 Phần 12: Falco/Trivy
  cần kernel modules → cần VM thật)*

### Demo 3 — Kiểm tra Cilium và kết thúc phiên

```bash
cilium status   # network plugin hoạt động: 3 Cilium DaemonSet (mỗi node 1 pod) + operator
vagrant halt    # tắt VM có lưu trạng thái; lần học sau chỉ cần vagrant up
```

## Phần 10 — Demo: cluster trên Google Cloud với kops

- **kops** (Kubernetes Operations): tool triển khai K8s lên **nhiều cloud provider**;
  demo này dùng **Google Compute Engine**
- Cách thay thế: tự tạo 2 VM trên provider rồi chạy kubeadm như local — kops tự động hóa
  toàn bộ chuỗi bước đó
- *(bổ sung từ nghiên cứu ngoài video)* mức hỗ trợ của kops khác nhau giữa các provider
  (AWS đầy đủ nhất); hướng dẫn cài đặt cho từng provider nằm trong
  [tài liệu kops](https://kops.sigs.k8s.io) — mục Getting Started

### Demo 4 — Chuẩn bị Google Cloud

```bash
gcloud init                              # đăng nhập, chọn project, đặt region/zone mặc định
gcloud auth application-default login    # cấp credential cho kops (lưu trong home directory)
gsutil mb -l <location> gs://<bucket>    # tạo Cloud Storage bucket chứa state của kops
export KOPS_STATE_STORE=gs://<bucket>    # lệnh kops sẽ đọc/ghi state theo biến này
gcloud config set project <project-id>
```

- Chọn đúng **project** ngay từ đầu: mọi tài nguyên cloud sau đó sinh ra bên trong
  project đó

### Demo 5 — Tạo và hiệu chỉnh manifest cluster

```bash
kops create cluster <tên-cluster> ...   # sinh manifest cấu hình — CHƯA tạo VM thật
kops edit cluster <tên-cluster>         # mở manifest trong Vim để sửa
```

- Manifest liệt kê toàn bộ những gì kops sẽ dựng (services, cấu hình) — làm thủ công sẽ
  rất dài
- **Chú ý version**: K8s mặc định gắn với phiên bản kops (kops 1.29 → K8s 1.29), nhưng
  kops ưu tiên bản "ổn định hơn" = cũ hơn (1.28.6). Sửa trong manifest thành **1.29.4**
  rồi write & quit

### Demo 6 — Triển khai và kiểm chứng

```bash
kops update cluster <tên-cluster> --yes --admin   # đẩy manifest lên Google, bắt đầu dựng (~5 phút)
kops validate cluster --wait 10m                  # chờ + test đến khi cluster sẵn sàng
kops get instances     # các VM đã tạo trong Google: control plane + node (1+1 — đúng hình dạng đề thi)
kops get cluster       # chi tiết provision + IP addresses + version K8s
kubectl get nodes      # truy cập được bằng kubectl
cilium status          # network plugin hoạt động
```

### Demo 7 — Dọn dẹp tài nguyên (tránh bị tính phí)

```bash
kops delete cluster <tên-cluster> --yes   # xóa instances, services, cấu hình đã tạo trong Google
gsutil rm -r gs://<bucket>                # xóa nốt bucket chứa state của kops
```

- Xóa cluster chưa đủ — **bucket state cũng phải xóa** thì tài nguyên mới sạch hoàn toàn

> **Ghi nhớ thi CKS**:
> - Đề thi chạy trên 2 VM (control plane + worker) — dựng lab đúng hình dạng này để quen môi trường
> - Lab xong trên cloud phải dọn sạch: `kops delete cluster --yes` + xóa bucket state — đừng để bị charge
> - Local: `vagrant halt` cuối phiên, `vagrant up` đầu phiên sau — đừng `destroy` rồi dựng lại mỗi ngày
> - kubeadm xuất hiện cả trong đề (cluster upgrade) — tối thiểu dựng lab bằng kubeadm một lần

*(Transcript phiên âm "KubeAdmin", "Kine", "Celium"/"Seleum", "COPS", "Google Cloud off
application dash default login", "gsutil make a bucket" — chuẩn hóa thành kubeadm, Kind,
Cilium, kops, `gcloud auth application-default login`, `gsutil mb`.)*
