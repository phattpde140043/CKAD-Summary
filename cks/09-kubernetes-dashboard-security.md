# Bài 9 — Kubernetes Dashboard Security

Dashboard là **giao diện đồ họa (GUI)** quản lý Kubernetes — thứ hay bị bỏ qua khi
tính bề mặt tấn công của cluster. Bài đi qua kiến trúc dashboard (frontend Angular,
backend Go, **Kong API gateway**), cài dashboard kèm **metrics-server** bằng Helm, và
trọng tâm **RBAC** — nội dung lõi của domain Identity and Access Management trong đề
CKS, thực hành qua GUI: từ tài khoản admin đầy quyền đến tài khoản **read-only** bị
chặn ngay khi thử tạo pod.

**Mục tiêu bài học:**

- Hiểu kiến trúc dashboard: frontend, backend, Kong API gateway — và luồng request
  từ trình duyệt tới API server
- Cài metrics-server và dashboard bằng Helm; customize cấu hình qua `values.yaml`
- Truy cập dashboard an toàn bằng `kubectl port-forward` — và vì sao **không** expose
  NodePort ra ngoài (bài học Tesla 2018)
- Cấu hình RBAC cho dashboard: ServiceAccount + binding + token đăng nhập; cấp admin
  để test rồi thu hẹp xuống read-only theo least privilege

## Phần 1 — Kiến trúc dashboard: từ GUI đến API server

- Dashboard là project lâu đời: giao diện web thân thiện để **quản trị** lẫn **quan
  sát** cluster — launch pod, Deployment, Secret... gần như mọi thao tác đều làm
  được qua UI
- **Frontend** viết bằng **Angular** — lớp người dùng nhìn thấy, snappy và khá đẹp
- **Backend** viết bằng **Go** — ngôn ngữ gốc của Kubernetes nên tích hợp tự nhiên;
  nhận thao tác trên UI, chuyển thành request tới **API server** để fetch và modify
  mọi cluster resource
- **Kong API gateway** — thành phần mới ở các phiên bản gần đây: proxy ngồi trước
  backend, đảm nhiệm **authentication** và **routing** request từ UI về đúng backend
  service; kèm các tính năng như **rate limiting** — việc trước đây phải tự dựng bằng
  ingress server. Cả gói được triển khai bằng một Helm chart thay vì loạt manifest rời

| Thành phần | Công nghệ | Vai trò |
|---|---|---|
| Frontend | Angular | Web UI — nơi người dùng thao tác quản trị/quan sát |
| Backend | Go | Chuyển thao tác UI thành request tới API server — fetch + modify mọi resource |
| Kong API gateway | Kong | Ngồi trước backend: authentication, routing, rate limiting |

Luồng request (hai chiều — response đi ngược lại):

```
User → Angular frontend → Kong (routing + authorization)
      → Backend service (authenticate) → API server
```

- Kiến trúc gọn, nhưng dashboard là web service **phải được expose** cho người dùng
  somehow — chính điểm này cần xử lý cẩn thận (Phần 2)

## Phần 2 — Dashboard security: threat và nguyên tắc truy cập

- Dashboard là **web-based management tool** → mục tiêu tấn công hấp dẫn: chiếm được
  dashboard là điều khiển được cluster
- Mô hình đăng nhập dựng trên RBAC chuẩn của Kubernetes: tạo **ServiceAccount** →
  bind vào **(Cluster)Role** bằng **(Cluster)RoleBinding** → quyền của role trở thành
  quyền của "user" đó → đăng nhập bằng **bearer token**. Có thể đặt quyền hạn rất cụ
  thể cho từng người dùng dashboard *(chi tiết role cho từng use case ở các bài sau)*
- Hai cách truy cập: `kubectl proxy` hoặc `kubectl port-forward`. Với Kong, port-forward
  thẳng service là đơn giản nhất — kết nối "piped right through kubectl"
- **Không expose dashboard bằng NodePort trong production**: NodePort mở port cao
  trên **mọi node** *(nhắc lại Bài 8 Phần 1)* — cách "cho tiện" mà nhiều admin dùng,
  và là cách rất dễ bị hack

### Tesla 2018 — bài học kinh điển

- Dashboard của Tesla phơi trên Internet → attacker truy cập → deploy **malware đào
  tiền điện tử (crypto mining)** vào cluster. Lỗi được vá sau đó, nhưng sự cố khẳng
  định nguyên tắc: dashboard rất tiện — miễn đừng cung cấp nó "unfettered to the
  Internet"

## Phần 3 — Demo: cài metrics-server

Dashboard hiển thị CPU/memory (và cả lệnh `kubectl top`) đều dựa vào **Metrics API** —
cluster lab tự dựng chưa có. **metrics-server** là project của **kubernetes-sigs**
(nhóm special interest group giữ các add-on ngoài lõi Kubernetes), cài được bằng
manifest hoặc Helm chart.

Kiểm chứng chưa có, thêm repo và xem values:

```bash
kubectl top nodes        # lỗi: Metrics API not available — chưa có metrics-server

helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update

helm search repo metrics-server          # chart metrics-server/metrics-server, bản 3.12.1
helm show values metrics-server/metrics-server --version 3.12.1 > metrics-values.yaml
```

Sửa `metrics-values.yaml` — hai điểm cần cho lab dùng **certificate tự ký**:

```yaml
apiService:
  insecureSkipTLSVerify: true   # API server bỏ qua verify cert tự ký của metrics-server
hostNetwork:
  enabled: false                # chỉ bật khi CNI đặc thù (vd Weave trên EKS) chặn API server gọi metrics-server
args:
- --kubelet-insecure-tls        # metrics-server bỏ qua verify cert tự ký của kubelet khi scrape
```

- Hai flag phục vụ **hai kết nối TLS khác nhau** *(bổ sung từ nghiên cứu ngoài video —
  video gộp chung là "side effect của cert tự ký")*: `insecureSkipTLSVerify` cho đường
  API server → metrics-server, `--kubelet-insecure-tls` cho đường metrics-server →
  kubelet

Cài và kiểm chứng:

```bash
kubectl create namespace metrics
helm upgrade --install metrics-server metrics-server/metrics-server \
  --namespace metrics --values metrics-values.yaml

kubectl get pods -n metrics      # chờ pod Running
kubectl top nodes                # hiển thị CPU/memory của control plane + worker node
```

## Phần 4 — Demo: cài dashboard và truy cập

Documentation dashboard có walkthrough đầy đủ — cũng chỉ hai lệnh chính:

```bash
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm repo update

helm search repo kubernetes-dashboard    # chart bản 7.4
helm show values kubernetes-dashboard/kubernetes-dashboard > dashboard-values.yaml
```

- Nhiều tài liệu cũ trên mạng nói về bản **2.7** — từ **3.0** dashboard đổi hoàn toàn
  kiến trúc (multi-container + Kong như Phần 1) và chuyển sang triển khai bằng Helm;
  cách load manifest cũ bị coi là **deprecated** *(bổ sung từ nghiên cứu ngoài video:
  từ chart 7.0.0 manifest-based installation chính thức bị bỏ, chỉ còn Helm)*
- Lần này không đổi gì trong `dashboard-values.yaml` — nhưng lưu sẵn file là thói quen
  tốt: muốn customize về sau (thêm ingress chẳng hạn) chỉ cần sửa file rồi upgrade lại

```bash
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard \
  --create-namespace --namespace kubernetes-dashboard --values dashboard-values.yaml

kubectl get pods -n kubernetes-dashboard
```

- Các pod của chart: `web` (frontend), `kong` (API gateway), `auth` (xác thực về API
  server), `metrics-scraper` (thu metrics hiển thị trên UI) — tất cả Running là ổn

### Truy cập qua port-forward

```bash
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
```

- Port-forward service **kong-proxy** — nhờ Kong mà truy cập đơn giản, không expose
  gì ra ngoài cluster
- Mở `https://localhost:8443` — trình duyệt cảnh báo certificate tự ký → Proceed;
  dashboard hiện màn yêu cầu **token** → cần cấu hình RBAC (Phần 5)
- Cách khác: `kubectl proxy --port=8001` rồi truy cập URL dạng
  `http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard-kong-proxy:443/proxy/`
  *(URL đầy đủ từ docs dashboard — bổ sung từ nghiên cứu ngoài video)*

## Phần 5 — Demo: tài khoản admin (đầy quyền — chỉ để test)

Hai object, một file manifest:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin            # role có sẵn — full quyền toàn cluster
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

```bash
kubectl apply -f admin-user.yaml
kubectl -n kubernetes-dashboard create token admin-user    # xuất token đăng nhập
```

- Token mặc định sống **24 giờ**; cần dài hơn thêm cờ `--duration` *(bổ sung từ nghiên
  cứu ngoài video — cờ chuẩn của `kubectl create token`, vd `--duration 8760h` cho
  1 năm)*
- Copy token → màn đăng nhập dashboard → **Bearer token** → Sign in: vào với toàn
  quyền — UI hiển thị đang đăng nhập `admin-user`, deploy hay xóa gì cũng được
- Rõ ràng đây là tài khoản **over-provisioned**, không an toàn — chỉ dùng để kiểm chứng
  luồng đăng nhập, sau đó thu hẹp lại (Phần 6)

## Phần 6 — Demo: thu hẹp quyền — read-only user

Dựng lại bộ ba RBAC theo **least privilege**: quyền chỉ `get/list/watch` trên một số
resource — xem được nhưng không tạo/sửa/xóa.

**Bước 1 — ServiceAccount:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-read-only
  namespace: kubernetes-dashboard
```

**Bước 2 — Role tự tạo** (không phải cluster-admin):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dashboard-read-only
  namespace: kubernetes-dashboard
rules:
- apiGroups: [""]                 # core API group
  resources: [pods, services, configmaps, secrets]   # video liệt kê một số tiêu biểu
  verbs: [get, list, watch]       # chỉ đọc — không create/update/delete
```

**Bước 3 — RoleBinding** nối SA với Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dashboard-read-only
  namespace: kubernetes-dashboard
subjects:
- kind: ServiceAccount
  name: dashboard-read-only
  namespace: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: dashboard-read-only
```

### Lấy token — hai cách

```bash
# Cách 1 — cách hiện đại (khuyến nghị)
kubectl -n kubernetes-dashboard create token dashboard-read-only

# Cách 2 — cách legacy đọc từ Secret (video dùng cách này)
kubectl -n kubernetes-dashboard get sa dashboard-read-only \
  -o jsonpath='{.secrets[0].name}'                 # tên secret chứa token
kubectl -n kubernetes-dashboard get secret <secret-name> \
  -o jsonpath='{.data.token}' | base64 -d          # token lưu base64 trong Secret
```

- Cách 2 chỉ hoạt động khi có token secret đính kèm SA — từ Kubernetes **1.24** SA
  không còn được cấp token secret tự động nữa *(bổ sung từ nghiên cứu ngoài video)*;
  muốn dùng phải tự tạo Secret loại `kubernetes.io/service-account-token` gắn
  annotation `kubernetes.io/service-account`

### Đăng nhập và kiểm chứng

- Logout admin → dán token mới → Sign in với `dashboard-read-only`
- Danh sách namespace và các mục trên UI **không còn đầy đủ** như tài khoản admin —
  UI chỉ hiện phần nằm trong quyền hạn; một số mục báo lỗi là bình thường với tài
  khoản ít quyền
- Thử upload một pod NGINX qua UI → nhận lỗi **"deploying file has failed — forbidden
  pods"**: user không có quyền create → đúng kịch bản read-only
- Tùy deployment có thể phải chỉnh thêm cấu hình để UI hoạt động trọn vẹn — demo này
  tập trung vào việc RBAC giới hạn đúng quyền

### So sánh hai tài khoản

| | admin-user | dashboard-read-only |
|---|---|---|
| Role | ClusterRole `cluster-admin` (có sẵn) | Role tự tạo, scoped trong namespace |
| Binding | ClusterRoleBinding | RoleBinding |
| Verbs | `*` trên toàn cluster | `get, list, watch` trên vài resource |
| Token | `kubectl create token` (24h) | `create token` hoặc legacy Secret |

> **Ghi nhớ thi CKS**:
> - Bộ ba RBAC: ServiceAccount → (Cluster)RoleBinding → (Cluster)Role; đăng nhập dashboard bằng token: `kubectl -n kubernetes-dashboard create token <sa>` — mặc định ~24h, dài hơn thêm `--duration`
> - Read-only = verbs `[get, list, watch]`; demo full quyền mới dùng ClusterRole `cluster-admin` qua ClusterRoleBinding
> - Dashboard v7.x chỉ cài bằng Helm: `helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/` → `helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard`
> - Truy cập: `kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443` → `https://localhost:8443` (cert tự ký — browser warning)
> - Đừng bao giờ expose dashboard NodePort/Internet — Tesla 2018 bị cài crypto miner qua dashboard hở
> - `kubectl top` cần metrics-server: `helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/`; lab cert tự ký cần `apiService.insecureSkipTLSVerify: true` + arg `--kubelet-insecure-tls`
> - Self-check quyền không cần UI: `kubectl auth can-i create pods --as=system:serviceaccount:kubernetes-dashboard:dashboard-read-only` → phải trả "no" *(bổ sung từ nghiên cứu ngoài video)*

*(Chuẩn hóa phiên âm transcript: "kube control" → kubectl; "helm update" → `helm repo
update`; "base 64 for a decode" → `base64 -d`; "metrics values.yaml" →
`metrics-values.yaml`; lệnh token legacy viết lại đầy đủ từ mô tả "get secret ...
pull out from the JSON the secrets name ... piped to base64 decode".)*

*(Transcript bảo set `insecureSkipTLSVerify: true` — theo values chart hiện hành của
metrics-server, key này đã mặc định `true`; nếu file values của bạn đã vậy thì không
cần đổi. Cờ `--kubelet-insecure-tls` ghi vào key `args` (chart append vào
`defaultArgs`), không sửa trực tiếp `defaultArgs`.)*

*(Transcript giới thiệu bài là "Lesson 8 Kubernetes Dashboard Security" — đánh số
theo lesson của khóa học; trong chuỗi file của repo đây là Bài 9.)*
