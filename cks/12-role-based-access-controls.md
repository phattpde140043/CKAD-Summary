# Bài 12 — Role Based Access Controls

Bài học thuộc domain **Cluster Hardening** trong curriculum CKS — mục "Use Role-Based
Access Controls to minimize exposure". Sau khi đã khóa cửa vào ở mức mạng và TLS
*(nhắc lại Bài 11)*, RBAC là lớp **authorization** quyết định từng subject được làm gì
trên từng resource — mục tiêu là giảm rủi ro mà vẫn quản lý truy cập hiệu quả. Nội
dung: mô hình RBAC (subject – resource – operation), phân đoạn bằng namespace, tạo
**user account** an toàn bằng X.509 certificate qua **CertificateSigningRequest**, gán
quyền bằng **Role / ClusterRole** và các **binding**, các kết hợp role–binding và
**role aggregation**, rồi kiểm chứng và troubleshoot cấu hình bằng `kubectl
describe` / `kubectl auth can-i`.

**Mục tiêu bài học:**

- Hiểu mô hình RBAC: subject (user / group / service account), resource, operation
  (verb) — và cách namespace chia cắt phạm vi áp dụng policy
- Tạo user account an toàn: cặp key X.509, gửi CSR vào cluster, phê duyệt, nạp user
  vào kubeconfig
- Gán quyền cho user: Role + RoleBinding theo namespace, ClusterRole +
  ClusterRoleBinding toàn cluster, các kết hợp hợp lệ
- Cấu hình ClusterRole thu hẹp quyền admin và ghép nhiều role thành một bằng
  aggregation label
- Kiểm chứng và troubleshoot RBAC: xác nhận role rules đúng cấu hình, test thấy
  quyền bị chặn ở đúng chỗ (user không thể tự nâng quyền), truy label aggregation
  và nguồn binding khi thấy quyền bất ngờ

## Phần 1 — Mô hình RBAC: subject, resource, operation

RBAC xoay quanh ba đối tượng:

| Đối tượng | Trả lời câu hỏi | Giá trị |
|---|---|---|
| **Subject** | Ai / cái gì? | User, group, service account |
| **Resource** | Tác động lên cái gì? | Pod, node, ConfigMap, Secret, Deployment... |
| **Operation** | Được làm gì? | Các verb chuẩn RESTful: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete` |

Một policy RBAC luôn quy về việc ghép cả ba: subject nào, được thao tác verb nào,
trên resource nào.

### Namespace và non-namespaced

- **Resource thuộc namespace** là cơ sở để phân đoạn: tách team, tách giai đoạn phát
  triển (dev/staging/prod), tách thành phần ứng dụng, hoặc tách vùng nhạy cảm cho
  tuân thủ quy định (PCI...) và multi-tenancy
- **Resource không thuộc namespace** áp dụng ở tầm cluster (node, namespace,
  ClusterRole...): thường gắn với vai trò quản trị hoặc monitoring — loại quyền cần
  cẩn trọng nhất vì một cấp là chạm tới mọi nơi
- Tra cứu resource nào thuộc nhóm nào:

```bash
kubectl api-resources --namespaced=true    # resource scoped theo namespace
kubectl api-resources --namespaced=false   # resource tầm cluster
```

### Hệ thống phân cấp RBAC

Trong **mỗi namespace** định nghĩa một cặp: **Role** quy định *what* — verbs trên các
resource, chỉ có hiệu lực trong namespace đó; **RoleBinding** quy định *who* — gán
Role cho user, group hoặc service account. Namespace khác cần cặp Role + RoleBinding
riêng. Ở tầng trên, **ClusterRole** + **ClusterRoleBinding** hoạt động tương tự nhưng
không gắn với namespace — định nghĩa một lần, có hiệu lực toàn cluster:

```
Namespace A ─┬─ Role          : WHAT — verbs + resources, chỉ trong ns A
             └─ RoleBinding   : WHO  — gán Role cho user/group/service account
Namespace B ─┬─ Role + RoleBinding riêng (ns B có policy độc lập)
Cluster     ─┬─ ClusterRole        : verbs + resources ở tầm cluster
             └─ ClusterRoleBinding : gán cho user/group/service account toàn cluster
```

### Good practices

- **Principle of least privilege**: cấp đúng mức cần để hoàn thành chức năng/job.
  Ưu tiên Role + RoleBinding theo namespace thay vì cluster binding — phạm vi nhỏ
  hơn, tránh cho phép chạm vào namespace user không được phép
- **Không cấp wildcard** (`verbs: ["*"]`, `resources: ["*"]`): wildcard là "vé thông
  hành" — overly permissive accounts là một trong những nguồn compromise phổ biến
  nhất
- **Hạn chế cluster-admin**: quyền quá cao, gần như workload nào cũng không cần
- **Không thêm user vào group `system:masters`**: group này **bypass toàn bộ RBAC
  checks** — có thể dùng tạm khi troubleshoot nhưng phải xóa ngay; để tồn tại account
  này thì "có cũng như không làm RBAC"
- **Kiểm soát privileged token**: tối thiểu hóa workload chạy với quyền vượt mức,
  phân segment pod theo mức tin cậy *(nhìn trước — chi tiết ở bài service account)*
- **Giới hạn truy cập anonymous**: chặn những gì group `system:unauthenticated` đọc
  được, để thông tin không lộ cho người không có quyền *(nhắc lại Bài 11: anonymous
  request phải nhận 403)*
- **Tránh auto-mount service account token** vào pod *(nhìn trước — chi tiết ở bài
  service account)*
- **Review định kỳ**: quyền tích tụ và thay đổi theo thời gian; đồng thời dọn các
  user/group cũ không còn dùng — account bị bỏ quên lâu không soi xét là điểm dễ bị
  lợi dụng

## Phần 2 — Demo: tạo user account bằng X.509 certificate

Kubernetes không có object "user" — user là chứng chỉ X.509 được CA của cluster ký.
Quy trình: tạo cặp key + CSR → ký bởi CA → nạp vào kubeconfig.

### Bước 1 — Tạo key và CSR

```bash
openssl genrsa -out user.key 2048
openssl req -new -key user.key -out user.csr -subj "/CN=user/O=Acme"
ls    # user.csr + user.key đã xuất hiện
```

Trong subject: `CN=user` trở thành tên user, `O=Acme` trở thành group của user khi
cert được dùng để xác thực.

### Bước 2 — Lấy CA từ control plane

Cặp CA của cluster nằm tại `/etc/kubernetes/pki/` trên control plane. Trong lab
Vagrant: SSH vào control plane, `sudo cp` `ca.crt` và `ca.key` về nơi đang thao tác.

### Bước 3 — Ký CSR

Hai đường ký (demo dùng cả hai):

**Ký trực tiếp bằng CA** — control được thời hạn cert:

```bash
openssl x509 -req -in user.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out user.crt -days 365
```

**Ký qua API server bằng object `CertificateSigningRequest`** — base64 CSR thành
trường `spec.request`:

```bash
cat user.csr | base64 | tr -d '\n'    # dán vào spec.request của manifest dưới
```

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: user
spec:
  request: <base64 của user.csr>
  signerName: kubernetes.io/kube-apiserver-client   # signer cấp cert cho client
  usages: ["client auth"]
```

```bash
kubectl apply -f user-csr.yaml
kubectl get csr                      # user   Pending
kubectl certificate approve user     # phê duyệt bằng account có đủ quyền
kubectl get csr user -o jsonpath='{.status.certificate}' | base64 -d > user.crt
```

### Bước 4 — Nạp user vào kubeconfig

```bash
kubectl config set-credentials user --client-certificate=user.crt --client-key=user.key
kubectl config set-context user-context --cluster=kubernetes --user=user
kubectl config use-context user-context
```

### Kiểm chứng: user mới gần như không có quyền

```bash
kubectl version          # vẫn đọc được version
kubectl api-resources    # danh sách resource rất ngắn
kubectl config view      # thấy context + credentials vừa thêm
```

User xác thực thành công nhưng chưa có role binding nào nên bị từ chối ở lớp
authorization *(nhắc lại Bài 11 Phần 2)* — đúng theo thiết kế: cert mới chỉ giải
quyết "ai", chưa có "được làm gì". Phần tiếp theo gán quyền.

## Phần 3 — Roles và bindings: gán quyền theo phạm vi

*(Mô hình Role + binding + token đã dùng nhanh cho dashboard ở Bài 9 — phần này đi
vào cấu trúc đầy đủ.)*

- **Role** — định nghĩa bộ permissions: verbs (`get`, `list`, `create`, `delete`...)
  trên các resource, **trong một namespace cụ thể**
- **RoleBinding** — gán Role đó cho một tập user / group / service account trong
  namespace ấy: ví dụ Role cho read pods trong namespace A, RoleBinding là thứ cấp
  read access đó cho từng user cụ thể
- **ClusterRole** / **ClusterRoleBinding** — cùng cơ chế nhưng không gắn namespace.
  Use case điển hình: role monitoring cần list metrics/pods **trên mọi namespace** —
  định nghĩa một ClusterRole, cấp qua ClusterRoleBinding cho nhóm vận hành

### Bốn kết hợp role–binding

| Kết hợp | Phạm vi hiệu lực | Nhận xét |
|---|---|---|
| Role + RoleBinding | Một namespace | Cách chuẩn cho quyền namespace-scoped |
| ClusterRole + ClusterRoleBinding | Toàn cluster | Cho quyền cluster-wide (vd monitoring) |
| ClusterRole + RoleBinding | Một namespace | Tái sử dụng định nghĩa cluster nhưng giới hạn hiệu lực vào một namespace — vừa cụ thể vừa không quá rộng |
| Role + ClusterRoleBinding | — | Không dùng: API hiện hành chỉ cho ClusterRoleBinding tham chiếu ClusterRole; nhưng ngay cả ý tưởng kết hợp này cũng gây nhầm scope local vs cluster |

### Role aggregation

- Kết hợp nhiều ClusterRole thành **một aggregated role** bằng label selector: các
  ClusterRole mang label khớp `matchLabels` của `aggregationRule` sẽ được cuộn vào
  rules của role tổng hợp
- Lợi ích: định nghĩa đặc tính (vd quyền đọc pod) **một lần**, tham chiếu từ nhiều
  role; khi cần thay đổi chỉ sửa một chỗ — thay đổi tự lan tới mọi policy dùng lại
  *(demo đầy đủ ở Phần 4)*

### Demo: gán developer role cho user

Trước tiên xác nhận đang ở context đủ quyền để tạo RBAC object:

```bash
kubectl config current-context    # kubernetes-admin
```

Tạo Role `developer` trong namespace `default` — bộ rule điển hình cho developer:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: default
rules:
- apiGroups: [""]
  resources: ["pods", "services", "persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "statefulsets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

RoleBinding gán Role cho user đã tạo ở Phần 2:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: default
subjects:
- kind: User
  name: user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

Chuyển sang user context và test từng biên quyền:

```bash
kubectl config use-context user-context

kubectl get pods               # CHO PHÉP — namespace default đang trống
kubectl get pods -A            # FORBIDDEN — bị chặn ở biên namespace, binding hoạt động đúng
kubectl create deployment nginx --image=nginx   # CHO PHÉP — tạo được workload
kubectl get pods               # pod nginx đã chạy

kubectl create clusterrole test ...             # FORBIDDEN — user không thể tự nâng quyền
```

Đọc kết quả: đúng những gì Role cho phép thì qua, vượt namespace hoặc tìm cách tạo
ClusterRole để leo thang quyền đều bị RBAC chặn — cấu hình enforce đúng như kỳ vọng.

## Phần 4 — Demo: ClusterRole và role aggregation

Tiếp nối user đã tạo ở Phần 2: thêm một cấp quyền ở tầm cluster — vừa tạo
ClusterRole thu hẹp quyền admin, vừa ghép nhiều role nhỏ thành một bằng aggregation.

### Tạo ClusterRole `limited-cluster-admin`

ClusterRole thu hẹp từ gần-mọi-thứ (cluster-admin) xuống một tập rule kiểm soát
được — cùng kiểu rules như Role `developer` ở Phần 3 nhưng hiệu lực toàn cluster:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: limited-cluster-admin
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

Hai cách xem role vừa tạo:

```bash
kubectl describe clusterrole limited-cluster-admin     # tổng quan từng rule: resources + verbs
kubectl get clusterrole limited-cluster-admin -o yaml  # chi tiết đầy đủ theo apiGroups
```

### Tạo các role thành phần mang label

Hai ClusterRole nhỏ, mỗi role gắn label `aggregate-to-limited-admin: "true"` — label
chính là "magic" của aggregation:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader
  labels:
    aggregate-to-limited-admin: "true"
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
  labels:
    aggregate-to-limited-admin: "true"
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list"]
```

Verify từng role:

```bash
kubectl get clusterrole pod-reader -o yaml     # chỉ get/list/watch pods
kubectl get clusterrole node-reader -o yaml    # chỉ get/list nodes
```

### Tạo role tổng hợp bằng `aggregationRule`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: aggregated-limited-admin
aggregationRule:
  clusterRoleSelectors:
  - matchLabels:
      aggregate-to-limited-admin: "true"    # cuộn vào mọi ClusterRole mang label này
rules: []   # để trống — controller tự sinh rules từ các role được chọn
```

### Binding cho user và xem kết quả gộp

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: aggregated-limited-admin-binding
subjects:
- kind: User
  name: user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: aggregated-limited-admin
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl describe clusterrole aggregated-limited-admin
```

Describe lúc này cho thấy quyền đọc pods + nodes từ hai role thành phần **cộng
thêm** các rule của `limited-cluster-admin` — tất cả được cuộn vào một role duy
nhất. Cấu trúc lồng nhau này cho phép đóng gói rất granular: ghép đúng những
capability cần thiết rồi cấp cả gói cho user.

## Phần 5 — Demo: kiểm chứng và troubleshoot RBAC

### Xem lại toàn bộ role và binding đã tạo

```bash
kubectl get clusterroles
# 4 role vừa tạo: aggregated-limited-admin, limited-cluster-admin,
# node-reader, pod-reader (cộng các role hệ thống có sẵn)

kubectl describe clusterrole limited-cluster-admin    # đối chiếu rules với policy đặt ra
kubectl get clusterrolebindings
kubectl describe clusterrolebinding aggregated-limited-admin-binding
# thấy binding gắn đúng user — đúng chủ đích
kubectl get clusterrolebinding aggregated-limited-admin-binding -o yaml
# xác nhận roleRef: aggregated-limited-admin, subject: user
```

### Liệt kê toàn bộ quyền của một user

`kubectl auth can-i --list` trả lời "user này đang được gì" trong **một lệnh duy
nhất** — không cần đổi context hay đụng đến cert:

```bash
kubectl auth can-i --list --as=user
# pods, services, deployments, replicasets ... đầy đủ verbs
# nodes chỉ get + list — đúng như node-reader
```

Test riêng từng quyền nghi ngờ:

```bash
kubectl auth can-i get pods --as=user             # yes
kubectl auth can-i create deployments --as=user   # yes
kubectl auth can-i delete nodes --as=user         # no — chặn đúng chỗ
```

### Troubleshoot aggregation: truy label

Thấy quyền bất thường (thừa hoặc thiếu) khi dùng aggregation — bước đầu là xem
label đang gộp những role nào:

```bash
kubectl get clusterroles --show-labels
kubectl get clusterroles -l aggregate-to-limited-admin=true
# 3 role đang được cuộn: limited-cluster-admin, node-reader, pod-reader
```

Từ đó mở từng role để tìm nguồn quyền dư thừa.

### Thu hẹp quyền động: rút role khỏi aggregation

Muốn loại một role khỏi gói aggregation — **xóa label** của nó, không cần sửa
binding hay role tổng hợp:

```bash
kubectl edit clusterrole limited-cluster-admin
# xóa dòng: aggregate-to-limited-admin: "true" rồi lưu
```

Ngay sau đó aggregation chỉ còn cuộn `node-reader` + `pod-reader` — quyền thay đổi
tức thì, kiểm chứng lại:

```bash
kubectl get clusterroles -l aggregate-to-limited-admin=true   # còn 2 role
kubectl auth can-i get pods --as=user             # vẫn yes — từ pod-reader
kubectl auth can-i create deployments --as=user   # giờ no — mất quyền từ limited-cluster-admin
kubectl auth can-i delete nodes --as=user         # vẫn no
```

### Truy nguồn binding bất ngờ

Còn nghi ngờ quyền đến từ đâu — liệt kê mọi binding đế user:

```bash
kubectl get clusterrolebindings -A | grep user
# chỉ một binding gắn user → không còn nguồn cấp quyền ẩn nào khác
```

Kết thúc demo: user chỉ còn get/list/watch pods và get/list nodes — đúng mức đã thu
hẹp. Đây là bộ kỹ năng verify/troubleshoot mà đề thi CKS sẽ hỏi trực tiếp — "make
sure you have" theo lời instructor.

> **Ghi nhớ thi CKS**:
> - Luồng tạo user: `openssl genrsa` → `openssl req -subj "/CN=<user>/O=<group>"` →
>   base64 CSR vào object `CertificateSigningRequest` (`signerName:
>   kubernetes.io/kube-apiserver-client`, `usages: ["client auth"]`) →
>   `kubectl certificate approve` → `kubectl get csr <tên> -o
>   jsonpath='{.status.certificate}' | base64 -d > user.crt` → `kubectl config
>   set-credentials` / `set-context` / `use-context`
> - `kubectl api-resources --namespaced=true|false` — tra resource nào scoped theo
>   namespace, resource nào tầm cluster
> - Ba bộ ba kết hợp dùng được: Role+RoleBinding (1 ns), ClusterRole+
>   ClusterRoleBinding (cả cluster), ClusterRole+RoleBinding (định nghĩa cluster,
>   hiệu lực 1 ns) — Role+ClusterRoleBinding không hợp lệ
> - `kubectl auth can-i --list --as=<user>` — liệt kê mọi quyền của user trong một
>   lệnh; `kubectl auth can-i <verb> <resource> [-n <ns>] --as=<user>` — test đúng
>   một quyền; không cần đổi context
> - Aggregation: `kubectl get clusterroles --show-labels` hoặc `-l <label>=true` để
>   tìm role đang được gộp; `kubectl edit clusterrole <tên>` xóa label là rút role
>   khỏi aggregation — hiệu lực tức thì, không cần sửa binding
> - Truy nguồn cấp quyền bất ngờ: `kubectl get clusterrolebindings -A | grep <user>`
> - Least privilege khi tự viết rule: tránh wildcard `*`, tránh cluster-admin, tuyệt
>   đối không đưa user vào group `system:masters` (bypass toàn bộ RBAC)

*(Chuẩn hóa transcript: "systems masters group" → group `system:masters`;
"hardening the systems on an authenticated group" → giới hạn group
`system:unauthenticated` cho truy cập anonymous; "kube control off can I" /
"kubectl off can I" → `kubectl auth can-i`. Các manifest/lệnh openssl được viết
đầy đủ từ các bước nêu trong video — `signerName`/`usages` là trường bắt buộc của
`certificates.k8s.io/v1`; YAML `limited-cluster-admin` cũng tái lập từ mô tả
(video đọc to toàn bộ rules nhưng không hiển thị manifest). Kết hợp Role +
ClusterRoleBinding: API hiện hành chỉ cho ClusterRoleBinding tham chiếu
ClusterRole — video khuyến nghị "đừng dùng" đúng theo hướng đó.)*

*(Transcript giới thiệu bài là "Lesson 11 Role Based Access Controls" — đánh số theo
lesson của khóa học; trong chuỗi file của repo đây là Bài 12.)*
