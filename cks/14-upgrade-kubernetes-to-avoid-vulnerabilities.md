# Bài 14 — Upgrade Kubernetes to Avoid Vulnerabilities

Bài học thuộc domain **Cluster Hardening** trong curriculum CKS — mục "Upgrade
Kubernetes frequently". Upgrade không chỉ là để "sử dụng version mới nhất" — đó là
biện pháp **giảm vulnerability lõi** của chính các component Kubernetes, đồng thời
K8s thay đổi nhanh tới mức càng chờ lâu thì khoảng cách phải nhảy càng lớn, upgrade
càng khó và rủi ro hơn. Nội dung: vì sao phải upgrade đều đặn, cách đọc số hiệu
phiên bản `major.minor.patch`, **version skew policy** (quan hệ phiên bản giữa các
component trong cluster), checklist lập kế hoạch upgrade (backup etcd, drain,
rollback plan), các phương pháp upgrade (manual, **kubeadm**, blue-green, canary,
IaC, cloud provider), cuối cùng là demo đầy đủ upgrade cluster **1.29.7 → 1.30.3**
bằng kubeadm trên cả control plane lẫn worker node.

**Mục tiêu bài học:**

- Hiểu lý do upgrade thường xuyên: vá lỗ hổng core component, bug fix, performance
  & stability, xử lý deprecated APIs, giữ màu cloud provider support và community
  support
- Đọc đúng số hiệu phiên bản X.Y.Z: major / minor / patch — mỗi tầng thay đổi gì
- Nắm **version skew policy**: kube-apiserver lên trước và cao nhất; kubelet,
  controller-manager, scheduler được chậm trễ bao nhiêu minor version; kubectl lệch
  ±1; công cụ quản lý cluster phải cùng version control plane
- Lập kế hoạch upgrade: chọn version đích, đọc release notes, cập nhật manifests
  theo API thay đổi, kiểm tra tương thích công cụ (Helm, operators), **backup etcd
  + kubeconfig**, đặt cửa sổ downtime (drain), chuẩn bị rollback
- Thực hiện upgrade bằng kubeadm: thêm repo version mới → nâng **kubeadm trước** →
  `kubeadm upgrade plan` → `apply` trên control plane → `drain` + `kubeadm upgrade
  node` + nâng kubelet/kubectl trên worker → `uncordon`

## Phần 1 — Vì sao upgrade & cách đọc phiên bản

### Upgrade là một thực hành bảo mật

- **Giảm vulnerability trong core component**: mỗi bản release mang theo fix cho
  lỗ hổng được phát hiện ở chính các thành phần lõi của Kubernetes
- **Bug fix, performance & stability**: ngoài bảo mật, upgrade còn sửa lỗi và tăng
  độ ổn định
- **Quản lý deprecated features & APIs**: API cũ bị gỡ dần theo từng version —
  upgrade kèm việc cập nhật manifests theo API mới
- **Cloud provider support**: mỗi provider chỉ hỗ trợ một tập version K8s nhất định
  và liên tục thay đổi theo khả năng mới
- **Community support**: cộng đồng trả lời chính xác hơn cho các version gần đây;
  version quá cũ khó tìm hỗ trợ
- **Đặc tính "compound interest"**: K8s thay đổi liên tục — càng chờ lâu, khoảng
  cách version càng rộng, upgrade càng khó; có quy trình upgrade đều đặn là thực
  hành tốt về lâu dài

### Số hiệu phiên bản `major.minor.patch`

Ví dụ `1.28.1`:

| Thành phần | Giá trị | Ý nghĩa |
|---|---|---|
| **Major** (X) | `1` | Thay đổi lớn, thường **không backwards compatible** (1.x → 2.0 là breaking) |
| **Minor** (Y) | `28` | Feature enhancement, API changes, deprecated APIs, thêm/gỡ capability |
| **Patch** (Z) | `1` | Bug fixes + security fixes — `1.28.1` là stability patch sau release `1.28.0` |

### Quy trình upgrade tổng quan (thứ tự bắt buộc)

1. **Upgrade control plane** — "bộ não" của Kubernetes, luôn đi trước
2. **Upgrade các node** trong cluster (worker node)
3. **Upgrade client** (kubectl...) và **điều chỉnh manifests** đang dùng APIs đã
   thay đổi/deprecated — phải theo dõi kỹ các thay đổi này

Chọn **manual hay automation** tuỳ môi trường: manual đòi hỏi hiểu sâu kiến trúc và
phù hợp môi trường phức tạp/fragile; automation tool (kubeadm) là cách tốt nhất cho
đa số trường hợp — nhưng phải biết dùng công cụ.

### Version skew policy

Quan hệ version **tối đa được phép** giữa các component trong cùng cluster:

| Component | Skew so với kube-apiserver |
|---|---|
| **kube-apiserver** | Cao nhất trong cluster — **phải upgrade trước tiên** |
| **kubelet** | Chậm hơn tối đa **2 minor version**; **không được mới hơn** API server |
| **kubectl** | Lệch ±1 minor version (trước hoặc sau) so với API server |
| **kube-controller-manager, kube-scheduler, cloud-controller-manager** | Chậm hơn tối đa **2 minor version**, không mới hơn |
| **Công cụ quản lý cluster** (kubeadm...) | Cùng version với control plane |

- Kubelet **không bao giờ mới hơn** kube-apiserver — API server version thấp hơn
  kubelet là cấu hình không hợp lệ
- Chính sách khá "liberal" nhưng chạm ngưỡng 2 minor version là bắt đầu có vấn đề
  — luôn lên kế hoạch giữ mọi component **trong cửa sổ lệch cho phép**

## Phần 2 — Lập kế hoạch & các phương pháp upgrade

### Checklist trước khi upgrade

1. **Xác định version đích** — major hay minor quyết định độ phức tạp và khối lượng
   việc phải làm
2. **Đọc documentation & release notes** — "best friend" của bạn: mọi thay đổi,
   khuyến nghị và hướng dẫn đều nằm ở đây
3. **Cập nhật manifests** — ứng dụng đang dùng API nào bị thay đổi/deprecated thì
   phải sửa theo
4. **Kiểm tra tương thích công dụng cụ tương tác API server** — ví dụ **Helm**, các
   công cụ phụ thuộc API cần được nâng cùng lúc
5. **Backup etcd data và kubeconfig** — không được rơi vào tình huống upgrade hỏng
   mà không có điểm restore (big no-no)
6. **Lập kế hoạch downtime** — phải **drain node**, workload không chạy trong lúc
   upgrade → cần đặt window bảo trì
7. **Chuẩn bị rollback plan** — "dây co giật/parachute": luôn có đường về trạng
   thái đang hoạt động

### Các phương pháp upgrade phổ biến

| Phương pháp | Đặc điểm | Khi nào phù hợp |
|---|---|---|
| **Manual / in-place** | Cập nhật từng component thủ công; đòi hỏi kiến trúc K8s sâu, "not for the faint of heart" | Môi trường nhiều add-on, nhiều core component phải cập cùng lúc, hoặc quá phức tạp cho tool |
| **kubeadm** | Tool chính thức: bootstrap cluster, `upgrade plan` (flight check), apply upgrade, tự xử lý quy trình | Cách dễ nhất — lựa chọn mặc định |
| **Operators** | Chạy trong cluster như "agent" quản lý component (ví dụ **Argo CD operator** cho DevOps) | Phải xác minh operator hỗ trợ version K8s mới trước khi upgrade |
| **Blue-green** | Dựng **cluster mới** (green) chạy version mới song song cluster cũ (blue), migrate ứng dụng sang khi đã kiểm chứng | Muốn tránh rủi ro trên cluster đang chạy |
| **Canary** | Upgrade **một phần** cluster, theo dõi lỗi — tận dụng skew policy để chạy song song nhiều version, test rồi rollback hoặc tiếp tục | Muốn thử nghiệm trước khi phủ toàn cluster |
| **IaC / config management** | **Terraform/Pulumi** tự động hoá provisioning; **Ansible** quản lý config + upgrade core component | Muốn tự động hoá mà vẫn giữ tính linh hoạt như manual |
| **Cloud provider tools** | Công cụ đơn giản, đôi khi **tự động upgrade control plane** và hỗ trợ worker node | Trên managed K8s (EKS/GKE/AKS...) — tận dụng phần việc provider đã làm sẵn |

## Phần 3 — Demo: upgrade cluster 1.29.7 → 1.30.3 bằng kubeadm

Kịch bản: cluster 2 node (1 control plane + 1 worker) đang chạy K8s **1.29.7**,
nâng lên **1.30.3**. OS dùng apt (Ubuntu/Debian). Nguyên tắc xuyên suốt: **nâng
kubeadm trước, rồi mới tới control plane, sau đó tới worker + kubelet**.

### Bước 0 — Trên control plane: thêm repo của version mới

`kubectl version` cho thấy đang chạy 1.29.7. Muốn kéo package 1.30.x phải thêm
repo + signing key mới (các component lấy từ repo riêng theo version):

```bash
# Tải signing key của repo v1.30
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Thêm repo v1.30 vào danh sách nguồn apt
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

# Xem các version kubeadm khả dụng
apt-cache madison kubeadm
# 1.30.3-1.1 | 1.30.2-1.1 | 1.30.1-1.1 | 1.30.0-1.1 ...
```

### Bước 1 — Nâng kubeadm trước tiên

```bash
kubeadm version    # vẫn đang 1.29.x — chưa đủ để upgrade lên 1.30

sudo apt-get install -y kubeadm=1.30.3-1.1
kubeadm version    # 1.30.3 ✓
```

### Bước 2 — `kubeadm upgrade plan` (flight check)

```bash
sudo kubeadm upgrade plan
```

Kết quả cho thấy:

- Cluster **đạt điều kiện** upgrade lên 1.30.3
- Warning **no kube-proxy** — vì lab dùng **Cilium** thay thế kube-proxy (bình
  thường, không chặn upgrade)
- Danh sách **component phải nâng thủ công** (kubelet trên từng node...) và các
  component sẽ tự nâng (kube-apiserver, etcd...)
- Bảng **API version switch** — cảnh báo API bị thay đổi/deprecated kèm yêu cầu
  nâng cấp thủ công nếu manifest đang dùng

### Bước 3 — `kubeadm upgrade apply` trên control plane

```bash
sudo kubeadm upgrade apply v1.30.3
```

*(Thiếu `sudo` sẽ bị **permission denied** — lệnh này phải chạy với root.)*

Quá trình chạy: pre-flight check → health check → hỏi xác nhận (yes) → pull images
→ upgrade lần lượt:

1. **etcd** được nâng trước
2. **kube-apiserver**
3. **kube-controller-manager**
4. **kube-scheduler**
5. Cập nhật config files trong `/etc/kubernetes/`

kubeadm đồng thời **backup toàn bộ manifests cũ** (để rollback) và cập nhật các
**RBAC rules** mới của version này.

### Bước 4 — Nâng kubelet + kubectl trên control plane

```bash
sudo apt-get install -y kubelet=1.30.3-1.1 kubectl=1.30.3-1.1
```

> Khi apt hỏi có **overwrite cấu hình kubelet** không → trả lời **No** (giữ mặc
> định) để không ghi đè cấu hình tuỳ chỉnh đã có.

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Kiểm chứng:

```bash
kubectl version     # client 1.30.3 — server 1.30.3 ✓
kubectl get nodes
# control-plane   v1.30.3 ✓
# worker-node01   v1.29.x  — chưa nâng nhưng vẫn hoạt động bình thường
```

Worker chưa nâng vẫn chạy được nhờ **version skew policy** — có thể tận dụng
khoảng trống này để test trước khi nâng tiếp.

### Bước 5 — Trên worker node: drain trước khi nâng

Làm lại **đúng chuỗi repo** như bước 0 trên worker (tải key v1.30, thêm repo,
`sudo apt-get update`, `apt-cache madison kubeadm`), rồi nâng kubeadm:

```bash
sudo apt-get install -y kubeadm=1.30.3-1.1
```

**Drain node** — chuyển workload đang chạy sang node khác và **cordon** (đánh dấu
không nhận pod mới):

```bash
kubectl drain worker-node01 --ignore-daemon-sets
```

### Bước 6 — `kubeadm upgrade node` + kubelet

```bash
sudo kubeadm upgrade node
```

Chạy rất nhanh — kubeadm nhận biết node này **không phải control plane** nên chỉ
cập nhật phần cần thiết, rồi nhắc: "hãy nâng package kubelet bằng package manager":

```bash
sudo apt-get install -y kubelet=1.30.3-1.1 kubectl=1.30.3-1.1   # vẫn trả lời No khi hỏi overwrite config
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

### Bước 7 — Uncordon và kiểm chứng toàn cluster

```bash
kubectl uncordon worker-node01    # mở lại lịch trình cho node
kubectl get nodes
# control-plane   v1.30.3 ✓
# worker-node01   v1.30.3 ✓
```

Toàn bộ cluster đã lên 1.30.3. Đây là quy trình đã học từ khóa Kubernetes
Administrator (CKA) — nhưng thuộc nhóm **rất có thể bị yêu cầu thực hiện trực tiếp
trong kỳ thi CKS**.

> **Ghi nhớ thi CKS**:
> - Thứ tự upgrade: **kubeadm → control plane (`upgrade apply`) → từng worker
>   (drain → `upgrade node` → kubelet → uncordon)**
> - Trên control plane: `sudo kubeadm upgrade apply v1.30.3`; trên worker:
>   `sudo kubeadm upgrade node` (không có version)
> - Luôn nâng **kubeadm trước** đúng version đích — version cũ không upgrade được
>   lên version mới hơn nó
> - Skew policy: API server cao nhất & lên trước; kubelet ≤ 2 minor chậm hơn (từ
>   K8s 1.28 được nới tới 3), không được mới hơn API server; kubectl ±1; quản lý
>   cluster tool = control plane
> - Drain node: `kubectl drain <node> --ignore-daemon-sets`; mở lại:
>   `kubectl uncordon <node>`
> - Trước khi nâng: **backup etcd + kubeconfig**, đọc release notes, rà manifests
>   dùng API deprecated, kiểm tra Helm/operator tương thích
> - Cài package phải **ghim đúng version**: `apt-get install -y kubeadm=1.30.3-1.1`
>   (xem chuỗi version bằng `apt-cache madison kubeadm`)
> - Khi apt hỏi overwrite kubelet config → **No**
> - Sau khi nâng kubelet: `systemctl daemon-reload && systemctl restart kubelet`
> - Version `X.Y.Z`: major = breaking, minor = feature/API, patch = bug/security

*(Chuẩn hóa transcript: "kubadmin" = **kubeadm**, "kube-control" = **kubectl**,
"SKU policy" = **skew policy**, "Plumy" = **Pulumi**, "128.1" = 1.28.1. Các lệnh
thêm repo/signing key pkgs.k8s.io và chuỗi suffix `-1.1` của package được chuẩn hóa
từ mô tả trong video (video chỉ nói "download key mới + thêm repository"). Về skew
policy: từ K8s 1.28 kubelet được phép chậm tới **n-3** so với kube-apiserver —
khóa học dạy theo ngưỡng n-2; nguyên tắc an toàn là luôn giữ trong cửa sổ hẹp.)*

*(Transcript giới thiệu bài là "Lesson 13 Upgrade Kubernetes to Avoid
Vulnerabilities" — đánh số theo lesson của khóa học; trong chuỗi file của repo đây
là Bài 14.)*
