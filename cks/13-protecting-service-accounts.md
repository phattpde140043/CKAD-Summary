# Bài 13 — Protecting Service Accounts

Bài học thuộc domain **Cluster Hardening** trong curriculum CKS — mục "Minimize use
of, and access to, user IDs and service accounts". Nếu Bài 12 trả lời câu hỏi *user*
được làm gì, bài này chăm lo subject còn lại của RBAC: **service account** — identity
cho workload chứ không phải cho người. SA giống một chiếc "passkey" tự động gắn vào
mọi pod: nếu không kiểm soát, bất kỳ pod nào cũng mang sẵn token gọi được API server.
Nội dung: vai trò và bản chất của service account, tạo SA an toàn và gán quyền tối
thiểu bằng RBAC, vô hiệu hóa cơ chế **auto-mount token** mặc định (ở cả mức pod và
mức service account), cuối cùng là kiểm chứng toàn diện quyền hạn của một SA để chắc
chắn nó bị giới hạn đúng như cấu hình.

**Mục tiêu bài học:**

- Hiểu vai trò service account: identity cho ứng dụng/process giao tiếp API server,
  không dùng cho user cá nhân; default SA có sẵn trong mọi namespace
- Tạo SA riêng cho ứng dụng: gán quyền tối thiểu qua Role + RoleBinding, gắn SA vào
  pod, kiểm chứng bằng `kubectl auth can-i` với cú pháp fully-qualified
  `system:serviceaccount:<namespace>:<name>`
- Vô hiệu hóa auto-mount token: `automountServiceAccountToken: false` trên pod spec
  và trên service account (patch default SA cho cả namespace)
- Kiểm chứng bảo mật SA: liệt kê quyền thực tế, test biên namespace, quyền đọc
  secrets, quyền tạo SA, khả năng impersonate, rà role binding, và xác nhận cluster
  dùng TokenRequest API thay vì token long-lived

## Phần 1 — Service account: identity cho workload

### SA là gì, dùng khi nào

- **Identity cho workload**: service account cung cấp danh tính để một ứng dụng,
  service hay component giao tiếp với API server, và là nơi gắn bộ capability cho
  từng service — component nào cần dùng dịch vụ gì của cluster thì cấp đúng mức đó
- **Không dành cho user cá nhân**: dù SA cũng chịu sự điều tiết của RBAC, cách quản
  trị granularity và lifecycle của user (cert X.509, group, kubeconfig — *Bài 12*)
  phù hợp hơn cho con người; dùng SA làm tài khoản người dùng là một anti-pattern
- **Mỗi namespace có ít nhất một SA**: namespace nào được tạo thì `default`
  service account xuất hiện theo — xóa nó thì hệ thống tạo lại ngay, không thể dời
  bỏ hẳn
- **Pod không chỉ định SA** → tự động gắn `default` SA của namespace đó, và token
  của SA được **auto-mount** vào pod

### Rủi ro mặc định: token nằm trong mọi pod

Token của SA được mount tại
`/var/run/secrets/kubernetes.io/serviceaccount` trên **mọi pod** trừ khi chủ động
tắt — bên trong có `ca.crt`, `namespace` và `token`. Ai chiếm được token này (pod
bị RCE, image độc hại, log lộ...) là có giấy thông hành gọi API server với danh
tính của SA đó.

### Best practices

- **Tránh dùng default SA cho workload**: quyền của nó mờ mịt và không thể biết
  app nào đang dùng nó lúc nào — hãy tạo **một SA riêng cho từng ứng dụng** để
  kiểm soát chính xác mục đích sử dụng
- **Isolate credential theo service**: chỉ cấp những operation service đó cần —
  đúng tinh thần least privilege *(Bài 12)*
- **Rotate token định kỳ**: token kiểu cũ tồn tại rất lâu (video nói "khoảng một
  năm") — đổi định kỳ để giảm cửa sổ bị lợi dụng
- **Monitor hoạt động SA**: phát hiện SA bị dùng sai mục đích hoặc lọt tay kẻ xấu
- **Giới hạn bằng RBAC**: phương thức chính để thu hẹp độ phơi nhiễm của SA

## Phần 2 — Demo: tạo SA và gán quyền theo least privilege

Ngoài default SA được tạo tự động cho mỗi namespace, user có thể chủ động tạo SA
riêng:

```bash
kubectl create serviceaccount my-service-account    # dạng tổng quát
```

### Bước 1 — Namespace và service account

```bash
kubectl create namespace demo-ns
kubectl create serviceaccount demo-sa -n demo-ns
kubectl get serviceaccount demo-sa -n demo-ns -o yaml    # xác nhận đã tạo, thuộc demo-ns
```

### Bước 2 — Role tối thiểu: `pod-reader`

SA mới sinh ra gần như không có quyền. Tạo Role chỉ cho đọc pod:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: demo-ns
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]    # chỉ đọc — không create/update/delete
```

### Bước 3 — RoleBinding gán Role cho SA

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: demo-ns
subjects:
- kind: ServiceAccount
  name: demo-sa
  namespace: demo-ns
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl get rolebinding read-pods -n demo-ns -o yaml
# thấy đủ: subjects (demo-sa) + roleRef (pod-reader)
```

*(Khác biệt so với Bài 12: `subjects.kind` là `ServiceAccount` kèm trường
`namespace`, thay vì `User` kèm `apiGroup`.)*

### Bước 4 — Pod chạy với SA vừa tạo

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  namespace: demo-ns
spec:
  serviceAccountName: demo-sa
  containers:
  - name: nginx
    image: nginx
```

```bash
kubectl get pod demo -n demo-ns -o yaml | grep -i serviceaccount
# serviceAccountName: demo-sa — pod đã chạy với SA riêng
```

### Bước 5 — Kiểm chứng RBAC bằng `can-i`

Với SA, `--as` phải dùng **tên fully-qualified** `system:serviceaccount:<ns>:<sa>`
— khác với user thường chỉ cần `--as=user`:

```bash
kubectl auth can-i get pods -n demo-ns \
  --as=system:serviceaccount:demo-ns:demo-sa        # yes — Role cho phép

kubectl auth can-i create pods -n demo-ns \
  --as=system:serviceaccount:demo-ns:demo-sa        # no — không có trong verbs
```

Đúng như kỳ vọng: đọc pod thì được, tạo pod thì bị chặn — SA được tạo, gán quyền
RBAC và gắn vào pod với tập quyền rất hẹp.

## Phần 3 — Demo: vô hiệu hóa auto-mount token

Token SA nếu không can thiệp sẽ tự mount vào mọi pod của namespace. Có **hai chỗ**
để tắt:

1. **Trên service account** — trong cấu hình SA (gồm cả default SA của namespace):
   đặt `automountServiceAccountToken: false`; mọi pod dùng SA đó không còn nhận
   token
2. **Trên pod** — trong `spec` của pod: đặt `automountServiceAccountToken: false`

### Mức độ phơi nhiễm mặc định

Tạo pod bình thường (không chỉ định gì) rồi soi volume mount:

```bash
kubectl run default-token-pod --image=nginx
kubectl get pod default-token-pod -o yaml | grep -A5 volumeMounts
# volume kube-api-access-xxxx tự được thêm vào — không phải do mình cấu hình

kubectl exec default-token-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount
# ca.crt  namespace  token

kubectl exec default-token-pod -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/token
# JWT (base64) — giải mã payload:
kubectl exec default-token-pod -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/token | cut -d '.' -f2 | base64 -d
# lộ: issuer "kubernetes/serviceaccount", namespace, tên SA, cluster info...
```

Payload JWT cho thấy lượng thông tin không nhỏ bị phơi bày trong pod — đủ để ai đó
trong pod dùng token này gọi API server.

### Tắt ở mức pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  automountServiceAccountToken: false
  containers:
  - name: nginx
    image: nginx
```

```bash
kubectl get pod my-pod -o yaml | grep -A5 volumeMounts    # không còn volume nào
kubectl exec my-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount
# No such file or directory — mount đã không được cung cấp
```

### Tắt ở mức service account (cả namespace)

Để chặn hàng loạt, vá luôn **default SA** của namespace mới — pod nào sau này rơi
vào namespace này cũng không nhận token:

```bash
kubectl create namespace secure-ns
kubectl get serviceaccount default -n secure-ns -o yaml   # SA mặc định, chưa có gì

kubectl patch serviceaccount default -n secure-ns \
  -p '{"automountServiceAccount": false}'

kubectl get serviceaccount default -n secure-ns -o yaml
# automountServiceAccountToken: false đã xuất hiện
```

Kiểm chứng bằng pod chỉ định rõ `serviceAccountName: default`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: secure-ns
spec:
  serviceAccountName: default
  containers:
  - name: nginx
    image: nginx
```

```bash
kubectl get pod secure-pod -n secure-ns -o yaml | grep -A5 volumeMounts  # trống
kubectl exec -n secure-ns secure-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount
# No such file or directory
```

Dù pod khai báo rõ dùng `default` SA, token vẫn không được mount vì SA đã tắt
auto-mount. Muốn pod riêng lẻ nhận lại token thì phải bật lại ở chính pod spec đó.

> **Thứ tự ưu tiên**: cài đặt `automountServiceAccountToken` ở **pod spec override**
> cài đặt ở service account — pod là nơi quyết định cuối cùng.

## Phần 4 — Kiểm chứng bảo mật của service account

Kiểm tra "SA có thực sự bị khóa chặt không" — dùng SA `default` trong `secure-ns`
(vừa tắt auto-mount ở Phần 3):

### 1. Auto-mount đã tắt chưa

```bash
kubectl get serviceaccount default -n secure-ns -o yaml
# automountServiceAccountToken: false ✓
```

### 2. Liệt kê toàn bộ quyền thực tế

```bash
kubectl auth can-i --list --as=system:serviceaccount:secure-ns:default
# danh sách rất ngắn — không có role binding nào, chỉ mặc định tối thiểu
```

### 3. Test từng biên quyền

```bash
kubectl auth can-i create pods -n default \
  --as=system:serviceaccount:secure-ns:default       # no

kubectl auth can-i get secrets \
  --as=system:serviceaccount:secure-ns:default       # no — không được đọc secrets

kubectl auth can-i create serviceaccounts \
  --as=system:serviceaccount:secure-ns:default       # no — không tự sinh SA mới

kubectl auth can-i list pods -A \
  --as=system:serviceaccount:secure-ns:default       # no — không vượt biên namespace

kubectl auth can-i impersonate users \
  --as=system:serviceaccount:secure-ns:default       # no — không mạo danh user
```

Ý nghĩa từng check: SA không tạo pod tùy tiện, không đọc được secrets (chỉ cấp khi
workload thật sự cần), không tự nhân bản quyền bằng cách tạo SA mới, không với tay
sang namespace khác, và không impersonate user để leo thang — impersonation là một
trong những quyền nguy hiểm nhất nếu rơi vào tay sai.

### 4. Rà role binding

```bash
kubectl get rolebindings -A -o wide
# chỉ thấy binding bootstrap của hệ thống — không binding nào trỏ tới default SA này
```

### 5. Xác nhận dùng TokenRequest API (K8s ≥ 1.24)

Từ Kubernetes 1.24, cơ chế an toàn hơn thay cho token long-lived: kubelet xin token
**ngắn hạn theo yêu cầu** qua **TokenRequest API** (token dạng projected, tự rotate)
thay vì hard-code token vào Secret:

```bash
kubectl get secrets -n secure-ns
# không có secret token nào của SA → đúng: đang dùng TokenRequest API,
# không tồn tại legacy token dài hạn để lộ
```

*(Cách chủ động xin token kiểu này đã dùng ở Bài 9 cho dashboard:
`kubectl create token <sa> -n <ns>`.)*

> **Ghi nhớ thi CKS**:
> - SA là identity cho workload, **không** dùng cho user; mỗi namespace có `default`
>   SA không xóa được; pod không khai báo SA thì dùng default + auto-mount token
> - Tạo SA: `kubectl create serviceaccount <tên> -n <ns>`; gắn vào pod qua
>   `spec.serviceAccountName`; cấp quyền bằng Role + RoleBinding với
>   `subjects.kind: ServiceAccount` (kèm `namespace`)
> - Kiểm tra quyền SA: `kubectl auth can-i <verb> <resource> -n <ns>
>   --as=system:serviceaccount:<ns>:<sa>` — nhớ dạng fully-qualified; liệt kê toàn
>   bộ quyền bằng `kubectl auth can-i --list --as=...`
> - Tắt auto-mount: `automountServiceAccountToken: false` ở pod spec HOẶC trên SA;
>   vá default SA cả namespace:
>   `kubectl patch serviceaccount default -n <ns> -p '{"automountServiceAccountToken": false}'`
> - Token mặc định nằm ở `/var/run/secrets/kubernetes.io/serviceaccount`
>   (`ca.crt`, `namespace`, `token`) — soi bằng `kubectl exec ... ls/cat`
> - Pod spec override SA khi hai nơi khai báo khác nhau
> - K8s ≥ 1.24: không còn tự sinh token long-lived; pod nhận projected token ngắn
>   hạn qua TokenRequest API — `kubectl get secrets` trống là dấu hiệu tốt

*(Chuẩn hóa transcript: "the tokens will last for a year" — token kiểu legacy
(secret-based) là long-lived và không có cơ chế hết hạn tự nhiên nên phải rotate
thủ công; token dạng mới qua TokenRequest API có TTL ngắn (mặc định ~1 giờ) và do
kubelet tự rotate. Các manifest Role/RoleBinding/Pod được viết đầy đủ từ các bước
nêu trong video. Vị trí mount token dạng projected hiện đại thường là
`/var/run/secrets/kubernetes.io/serviceaccount` trong volume
`kube-api-access-xxxx` — giữ nguyên đường dẫn này khi thao tác.)*

*(Transcript giới thiệu bài là "Lesson 12 Protecting Service Accounts" — đánh số
theo lesson của khóa học; trong chuỗi file của repo đây là Bài 13.)*
