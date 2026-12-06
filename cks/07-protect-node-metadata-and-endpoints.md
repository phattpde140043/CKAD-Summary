# Bài 7 — Protect Node Metadata and Endpoints

Trọng tâm chuyển từ network policy giữa các pod *(Bài 5)* xuống bảo vệ chính các **node** —
nơi workload sống. Bài học đi qua vai trò của **kubelet**, các port/endpoint nhạy cảm của
cluster và cách firewall chúng, rủi ro lộ **metadata** (kể cả **cloud metadata** qua SSRF),
cấu hình **kubelet authentication/authorization**, và cuối cùng là checklist kiểm chứng
toàn bộ cấu hình này bằng curl và `stat`.

**Mục tiêu bài học:**

- Hiểu vai trò của kubelet trong kiến trúc cluster — từ pod lifecycle đến bảo mật
- Nhận diện các port nhạy cảm (API server, etcd, kubelet, scheduler, controller-manager)
  và cách hạn chế truy cập bằng firewall của host/cloud — **khác** NetworkPolicy của K8s
- Hiểu vì sao metadata là mục tiêu recon số một và cách Attacker khai thác kubelet API
- Viết NetworkPolicy chặn pod truy cập **cloud metadata service** (169.254.169.254)
- Cấu hình kubelet authentication/authorization trong `config.yaml` và kiểm chứng lại
- Có checklist hoàn chỉnh: kubelet config, kube-apiserver manifest, file permissions

## Phần 1 — Kubelet: vai trò trong cluster

- Kubelet là agent chạy trên **mỗi node** — "thứ biến một cluster thành cluster": nối node
  về control plane, giao tiếp với API server và quản lý mọi pod/container trên node của nó
- Nó **không tự chạy container** — điều khiển **container runtime** bên dưới theo pod spec
  nhận từ API server

### Nhóm vai trò chính

- **Pod lifecycle**: nhận pod spec từ API server → pull image → chạy container qua runtime;
  gửi termination command khi pod bị xóa; restart container khi fail; mount/unmount volumes
- **Pod status reporting**: cập nhật trạng thái pending/running/failed... lên API server
  để control plane theo dõi vòng đời pod
- **Resource monitoring & allocation**:
  - Thu thập metrics CPU/memory/disk của node và pod, gửi về API server → scheduler quyết
    định đặt pod tốt hơn
  - Enforce resource limits: throttle/terminate container vượt limit — tránh resource outage
  - Allocate CPU/memory của node cho pod theo requests/limits
- **Health monitoring**:
  - Báo node conditions (resource constraints, file system hỏng...) lên API server
  - Mất kết nối control plane: tiếp tục chạy pod hiện có — redundancy tạm thời trong lúc
    khôi phục; nhưng nếu kubelet ngừng gửi heartbeat, node bị đánh dấu **unreachable** →
    không schedule pod mới lên đó và pod được reschedule sang node khỏe khác
  - Cluster autoscaling: đọc annotation yêu cầu scale up/down — kubelet "chỉ nhận order"
  - **Drain** pod khi node đưa vào bảo trì
- **Security & logging**:
  - Mutual TLS với API server — mỗi bên vừa là client vừa là server, hai chiều đều xác
    thực; **tự động rotate certificate** trước khi hết hạn
  - Restrict access tới sensitive API: logs, metrics, `exec`
  - Quản lý container logs — lưu trên node, truy cập được qua `kubectl logs`
  - Cung cấp audit trail (sự kiện lifecycle, resource usage) phục vụ forensics và broker
    việc debug/trace cluster

## Phần 2 — Bảo vệ endpoint: các port nhạy cảm và firewall

Cluster mở nhiều port, mỗi port là một phần của **attack plane**. Attacker luôn rà API
server trước — con đường nhanh nhất vào hệ thống.

| Port | Dịch vụ | Ai được phép truy cập |
|---|---|---|
| 6443 | kube-apiserver | User đã xác thực + control plane — không expose Internet (VPN/auth) |
| 2379–2380 | etcd | **Chỉ** kube-apiserver và chính etcd — bắt buộc TLS |
| 10250 | **Kubelet API** (mọi node) | Chỉ IP của control plane — expose ra ngoài là rủi ro nghiêm trọng |
| 10255 | Read-only port (nếu bật) | Nên **tắt hẳn** (`readOnlyPort: 0`) — good practice |
| 10259 | kube-scheduler | Control plane |
| 10257 | kube-controller-manager | Control plane |

- Control plane node **cũng chạy kubelet** — các component K8s là container; còn worker
  node thì 10250 là mục tiêu lớn nhất
- Firewall ở đây là rule của **host/cloud** (iptables, security group...) — **không phải**
  NetworkPolicy của K8s *(Bài 5 quản lý traffic pod-level)*
- **iptables** trên worker node: chỉ chấp nhận connection tới 10250 từ dải IP control
  plane. Ví dụ dạng rule *(bổ sung từ nghiên cứu ngoài video — transcript chỉ mô tả ý
  tưởng wildcard IP range)*:

```bash
iptables -A INPUT -p tcp --dport 10250 -s <control-plane-CIDR> -j ACCEPT
iptables -A INPUT -p tcp --dport 10250 -j DROP
```

- **API server (6443)**: chỉ user đã auth + control plane (các component nội bộ dùng cùng
  stack này); cân nhắc VPN thay vì mở trực tiếp ra Internet
- **etcd**: tuyệt đối không cho gì ngoài control plane; enforce TLS
- **NodePort**: một khi bật, port mở trên **mọi node** trong cluster — kể cả node không
  chạy pod của Service đó → chỉ expose chọn lọc và đặt rule firewall đi kèm
- **Cloud provider**: GCP dùng *master authorized networks* giới hạn truy cập control
  plane/node; AWS dùng *security groups* cho API server và node-to-node traffic; on-prem
  đặt perimeter firewall lọc theo source IP
- **Monitoring**: giá trị lớn nhất của firewall rule là làm **hệ thống báo động** — theo
  dõi traffic pod/node tìm anomalous behavior (node bỗng connect outbound nơi chưa từng
  connect), aggregate logs, và **đặt alert riêng cho 10250** — ngay cả khi rule đã chặn,
  vẫn cần biết ai đang dò hệ thống

## Phần 3 — Bảo vệ metadata: rủi ro, SSRF và khai thác

### Vì sao metadata là mục tiêu recon số một

Recon và information gathering là bước đầu tiên của mọi attacker — metadata là mỏ thông
tin. Qua kubelet API (10250) chưa được bảo vệ, attacker có thể:

- **Map kiến trúc cluster**: pod, container, namespace, cấu hình — xác định mục tiêu
- Lấy **version/component information** → tìm vulnerability để privilege escalation
- **Lateral movement**: tạo pod mới, lan truyền malware qua cluster
- **Steal secrets**: certificates, passwords, keys — mọi thứ lưu dạng Secret
- **Thực thi code**: gọi thẳng `exec`/`run` qua kubelet API — chạy lệnh tùy ý trong
  container, cơ chế y hệt `kubectl exec`

### SSRF tới cloud metadata service

Luồng tấn công trên hệ thống cloud cấu hình sai:

```
Attacker → SSRF vào web app → app forward request tới metadata service
         → metadata (credentials/keys) trả về → attacker nhận được
```

- Cloud provider dùng metadata (tại **169.254.169.254** — AWS/GCP) để vận hành dịch vụ
  cho instance (elastic load balancer...) — nhưng cũng có thể lộ credentials và keys
- Phòng thủ:
  - **NetworkPolicy** chặn pod truy cập địa chỉ metadata (demo dưới)
  - **IAM minimal privilege**: credential riêng và duy nhất cho cluster — không dùng
    general-purpose credential, tuyệt đối không dùng root/admin login
  - **Workload Identity** (GCP) / **IAM roles for service accounts** (AWS): map quyền
    theo ServiceAccount, quản lý tập trung thay vì cấu hình trong K8s
  - Monitor traffic pod → metadata service

### Demo: truy vấn kubelet API không xác thực (recon)

Trên lab Vagrant *(xây ở Bài 2)* — kiểm tra tình trạng "lộ" của kubelet:

```bash
vagrant ssh control-plane
curl http://localhost:10250/pods                 # redirect → HTTPS đã được bật
curl -sk https://localhost:10250/pods | jq       # toàn bộ pod + cấu hình
kubectl get nodes -o wide                        # lấy IP worker node
curl -sk https://192.168.56.11:10250/pods | jq   # recon kubelet trên worker node
```

- Kết quả: tên container (Alpine, BusyBox...), namespace, cấu hình, địa chỉ — tất cả
  **không cần xác thực**
- Các endpoint đáng chú ý:

| Endpoint | Trả về |
|---|---|
| `/pods` | Mọi pod trên node: container, namespace, cấu hình |
| `/configz` | Cấu hình kubelet: settings, đường dẫn file config |
| `/runningpods/` | Pod đang chạy (Cilium, metrics-server, dashboard, busybox, alpine) |
| `/run`, `/exec` | Chạy container/lệnh — cùng cơ chế `kubectl exec` dùng |

### NetworkPolicy chặn cloud metadata

Egress cho phép mọi địa chỉ **trừ** metadata server *(YAML cụ thể — chuẩn hóa từ mô tả
trong video)*:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-except-metadata
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32
```

- Cẩn thận: một số pod **cần** metadata (app thiết kế để dùng cloud service) — chỉ chặn
  pod không cần; sẽ biết pod nào cần vì app được thiết kế cho nó
- Trong phòng thi **không có** AWS/GCP thật, nhưng có thể gặp câu NetworkPolicy dạng này
- Policy này chỉ khai báo `Egress` — **không ảnh hưởng ingress** của pod

## Phần 4 — Kubelet authentication & authorization

### Cơ chế

- **Mặc định nguy hiểm**: unauthenticated request vẫn vào được kubelet endpoint, hệ thống
  gán username `system:anonymous`, group `system:unauthenticated` — có quyền hay không
  tùy RBAC của cluster
- Mong muốn: anonymous request nhận **401 Unauthorized**. Muốn vậy, kubelet phải chạy với
  cờ `--anonymous-auth=false`
- **Xác thực bằng certificate**: cờ `--client-ca-file` trỏ tới CA — kubeadm bootstrap tự
  set; nhớ là **mutual authentication**: API server cũng phải giữ client certificate/key
  của kubelet
- **Authorization**: default là `AlwaysAllow` — quá rộng. Đổi sang **`Webhook`**: với mỗi
  request đã xác thực, kubelet gọi API server để hỏi có được phép hay không (RBAC) — và
  request này được **log**, cho cảnh giác brute-force
- Yêu cầu phía API server: bật authorization mode tương ứng (Node, RBAC) và NodeRestriction
  admission plugin — chi tiết ở Phần 5

### Demo: hardening kubelet

Tìm và sửa file config của kubelet:

```bash
sudo nano /var/lib/kubelet/config.yaml
```

Bốn thay đổi then chốt:

```yaml
authentication:
  anonymous:
    enabled: false        # đổi từ true — chặn anonymous access
  webhook:
    enabled: true
authorization:
  mode: Webhook           # đổi từ AlwaysAllow — delegate sang API server
rotateCertificates: true  # tự rotate cert trước khi hết hạn
readOnlyPort: 0           # tắt hẳn port 10255
```

Áp dụng và kiểm chứng:

```bash
sudo systemctl restart kubelet        # cần sudo (password Vagrant lab: vagrant)
curl -sk https://localhost:10250/configz   # → Unauthorized — đúng như mong đợi
curl -s http://localhost:10255/pods        # → không kết nối được — port đã tắt
```

## Phần 5 — Kiểm chứng kubelet & node metadata security

### Checklist kubelet — `/var/lib/kubelet/config.yaml`

| Key | Giá trị | Tác dụng |
|---|---|---|
| `authentication.anonymous.enabled` | `false` | Chặn anonymous vào kubelet API |
| `authentication.webhook.enabled` | `true` | Để API server enforce RBAC |
| `authorization.mode` | `Webhook` | Kubelet hỏi API server cho từng request |
| `protectKernelDefaults` | `true` | Từ chối sysctl làm mất kernel defaults an toàn — kubelet báo lỗi thay vì chấp nhận |
| `readOnlyPort` | `0` | Tắt read-only port 10255 |
| `rotateCertificates` | `true` | Tự động rotate kubelet client certificates |

### Checklist kube-apiserver — `/etc/kubernetes/manifests/kube-apiserver.yaml`

| Flag | Giá trị | Tác dụng |
|---|---|---|
| `--anonymous-auth` | `false` | Không cho anonymous vào API server |
| `--authorization-mode` | `Node,RBAC` | RBAC + node authorization cho kubelet |
| `--enable-admission-plugins` | `NodeRestriction` | Kubelet chỉ sửa được object của node mình |
| `--kubelet-client-certificate` / `--kubelet-client-key` | cert/key | Phía API server của mutual authentication |
| `--kubelet-certificate-authority` | CA | Verify certificate kubelet trình lên |
| `--kubelet-https` | `true` | Bắt buộc TLS tới kubelet — `false` nghĩa là clear text |

### Demo: audit cấu hình

Tìm vị trí file config kubelet đang dùng (xem tham số lúc khởi động):

```bash
ps aux | grep kubelet        # thấy --config /var/lib/kubelet/config.yaml
sudo nano /var/lib/kubelet/config.yaml        # đối chiếu checklist bên trên
sudo nano /etc/kubernetes/manifests/kube-apiserver.yaml   # đối chiếu flags
stat /var/lib/kubelet/config.yaml             # owner root:root, mode 644
```

- Good practices còn lại: **firewall port 10250/10255** (đặc biệt khỏi Internet), **patch
  kubelet** đều đặn, và giữ **permissions chặt** cho config file — `644`, owner `root`,
  group `root`
- Test chủ động hơn: từ ngoài cluster thử curl/nmap vào các port — mong đợi không với
  tới được

> **Ghi nhớ thi CKS**:
> - Port phải thuộc lòng: 6443 API server · 2379–2380 etcd · **10250 kubelet** · 10255 read-only (tắt) · 10259 scheduler · 10257 controller-manager
> - Tìm config kubelet: `ps aux | grep kubelet` → cờ `--config`; file chuẩn kubeadm là `/var/lib/kubelet/config.yaml`
> - 6 khóa kubelet: `anonymous.enabled=false`, `webhook.enabled=true`, `authorization.mode=Webhook`, `protectKernelDefaults=true`, `readOnlyPort=0`, `rotateCertificates=true` → restart bằng `sudo systemctl restart kubelet`
> - Phía API server đi kèm: `--anonymous-auth=false`, `--authorization-mode=Node,RBAC`, `--enable-admission-plugins=NodeRestriction`, `--kubelet-https=true` + bộ cert mutual auth
> - Test bằng `curl -sk https://<node-ip>:10250/pods` — cấu hình tốt phải trả **Unauthorized**
> - `stat /var/lib/kubelet/config.yaml` → `644` root:root
> - Chặn cloud metadata: NetworkPolicy Egress với `ipBlock.cidr: 0.0.0.0/0` + `except: 169.254.169.254/32`

*(Chuẩn hóa phiên âm transcript: "10.2.50"/"10,250" → 10250; "10.2.55"/"10.255" → 10255;
"kube control" → kubectl; "var lib Kubelet config.yaml" →
`/var/lib/kubelet/config.yaml`; "etsy kubernetes manifest kube-api-server.yaml" →
`/etc/kubernetes/manifests/kube-apiserver.yaml`; "Celium" → Cilium; "configs" →
endpoint thật của kubelet là `/configz` *(bổ sung từ nghiên cứu ngoài video)*; "the
anonymous off equals false flag" → cờ `--anonymous-auth=false`; "client CA file flag" →
`--client-ca-file`.)*

*(Transcript nói policy chỉ set Egress thì "pod cũng không nhận được inbound traffic" —
sai theo tài liệu Kubernetes: policy không khai báo `Ingress` trong `policyTypes` thì
không ràng buộc gì ingress; chuẩn hóa lại thành "không ảnh hưởng ingress".)*

*(Transcript giới thiệu bài là "Lesson 7 Protect Node Metadata and Endpoints" — sau hai
bài lệch một số (Bài 5 ← Lesson 4, Bài 6 ← Lesson 5), lần này đánh số của khóa học trùng
chuỗi đánh số của repo.)*
