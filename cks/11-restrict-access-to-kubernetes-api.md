# Bài 11 — Restrict Access to Kubernetes API

Bài học thuộc domain **Cluster Hardening** trong curriculum CKS — mục "Restrict access
to Kubernetes API". API server là cửa vào duy nhất của cluster: mọi thao tác quản trị
và mọi tương tác của workload với control plane đều đi qua nó, nên bảo vệ API server
chính là bảo vệ toàn cluster. Nội dung: cấu trúc API endpoint và REST verbs, ba lớp
kiểm soát truy cập (**Authentication → Authorization → Admission Controllers**), harden
manifest kube-apiserver (secure port, TLS, etcd, `bind-address`/`advertise-address`),
rate limiting và **API Priority and Fairness**, enforce TLS min version + cipher suites,
và kiểm chứng toàn bộ bằng `openssl` / `curl` / `kubectl`.

**Mục tiêu bài học:**

- Hiểu cấu trúc một API endpoint: API group + version + namespace + resource type, và
  các REST verb dùng để tương tác
- Nắm ba lớp kiểm soát truy cập: phương thức authentication, các authorization mode,
  vai trò của admission controller
- Cấu hình hardening cho kube-apiserver qua manifest: secure port, TLS cert/key, TLS
  cho etcd, `--bind-address` vs `--advertise-address`, `--authorization-mode=Node,RBAC`
- Enforce TLS tối thiểu 1.2 (khuyến nghị 1.3) và khóa cipher suites — gồm cả kubelet
  và etcd
- Hiểu rate limiting thô (`--max-requests-inflight`) và cơ chế ưu tiên **API Priority
  and Fairness** (FlowSchema + PriorityLevelConfiguration)
- Kiểm chứng cấu hình: test TLS bằng `openssl`, test anonymous access bằng `curl`,
  kiểm tra FlowSchema / PriorityLevelConfiguration và tự tạo priority queue để test

## Phần 1 — API server và cấu trúc API

### Vai trò của API server

- Thành phần **trung tâm của control plane**: expose Kubernetes API, là front end để
  tương tác với shared state của cluster — quản trị, vận hành, deploy đều đi qua đây
  *(nhắc lại Bài 4)*
- Giao tiếp bằng **REST qua HTTPS**: trong cluster, Service `kubernetes` phục vụ trên
  port **443** và trỏ về tiến trình kube-apiserver đang listen trên `--secure-port`
  **6443** (mặc định)
- Cửa vào duy nhất này là lý do bài học tập trung "restrict access" vào đúng một điểm

### Giải phẫu một API endpoint

Ví dụ: `/api/v1/namespaces/default/pods`

| Thành phần | Ý nghĩa |
|---|---|
| `/api` | API group (ở đây là core group) |
| `v1` | API version — đang dùng version nào |
| `namespaces/default` | Namespace chứa resource — một số lệnh bắt buộc có để định vị resource |
| `pods` | Resource type |

Tương tác bằng **RESTful verb**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` — là nền
tảng cho mọi lệnh `kubectl` đã dùng ở các bài trước.

### API groups

- **Core / legacy group** — đường dẫn `/api/v1`: tập các năng lực lõi không cần chuyên
  môn hóa (pods, nodes, services, namespaces...)
- **Named groups** — đường dẫn `/apis/<group>/<version>`, ví dụ `/apis/apps/v1`,
  `/apis/batch/v1`: nhóm theo chức năng; cấu trúc này cho phép **mở rộng API** bằng
  custom resources (CRD). Các tính năng phức tạp của Kubernetes hầu hết nằm ở named
  groups — đây là nhóm sẽ dùng nhiều nhất

### API versions

- Mỗi group có thể có nhiều version theo mức độ trưởng thành: **Alpha → Beta → Stable
  (GA)**
- Cho phép API tiến hóa mà vẫn giữ ổn định: manifest đang dùng version stable vẫn chạy
  khi có alpha/beta mới
- Version mới ra theo từng release Kubernetes, version cũ bị **deprecate dần** → khi
  nâng cấp cluster phải rà soát và cập nhật `apiVersion` trong manifest — việc quản
  lý này là bắt buộc khi đi sau các version Kubernetes

### Ghép URL tài nguyên

Công thức: **resource URL = API group + version (+ namespace + name) + resource type
(+ tên resource)**

- Có namespace (namespaced):
  `/apis/apps/v1/namespaces/default/deployments/myapp` — Deployment tên `myapp`
  trong namespace `default`
- Không namespace (cluster-scoped) — bỏ hẳn phần `namespaces/<name>`:
  `/api/v1/nodes`, `/apis/rbac.authorization.k8s.io/v1/clusterroles` — các URL sẽ gặp
  lại khi làm RBAC

Ví dụ các request thường gặp:

```
GET    /api/v1/namespaces/default/pods                 # list pods trong namespace default
POST   /apis/apps/v1/namespaces/default/deployments    # tạo deployment (gửi kèm body)
GET    /api/v1/nodes/node1                             # xem chi tiết node1
GET    /apis/<custom-group>/<version>/<resource>       # custom resource (CRD)
```

Vì sao phải thuộc cấu trúc này: khi viết **RBAC**, rule của Role/ClusterRole chính là
kết hợp *verb + resource + API group* — không hiểu URL thì không điều khiển được ai
được phép làm gì trên API server.

## Phần 2 — Ba lớp kiểm soát truy cập

Mọi request vào API server đi qua ba lớp theo thứ tự:

```
Request → 1. Authentication (ai?) → 2. Authorization (được làm gì?) → 3. Admission Controllers (request có hợp lệ/cần sửa không?)
```

Danh tính bắt đầu từ **user** hoặc **service account**.

### Lớp 1 — Authentication

| Phương thức | Đặc điểm |
|---|---|
| **X.509 client certificate** | Dùng CA nội bộ hoặc ngoài; CA ngoài cho cert được verify, không self-signed |
| **Static token file** | Token tĩnh trong file |
| **Bootstrap token** | Dùng trong lúc dựng cluster (kubeadm join) |
| **Service account token** | Cho workload/pod truy cập API |
| **OIDC** | Tích hợp identity provider thứ ba (Google, Azure...) — token do hệ đó validate |
| **Webhook token auth** | Bearer token được service ngoài verify — linh hoạt |
| **Authenticating proxy** | Proxy ngoài đảm nhiệm auth, truyền user info qua HTTP header — phổ biến cho ứng dụng chạy trong cluster |
| **Node auth** | Cho kubelet: tạo CSR khi kết nối ban đầu để cấp cert |

Good practices:

- Dùng **RBAC** làm cơ chế chính; kết hợp OIDC / X.509 client cert cho API server auth
- **Không dùng service account token làm credential vĩnh viễn** — mất token như mất
  chìa khóa nhà: ai nhặt được là vào được cluster
- **Rotate credential đều đặn** — credential sống quá lâu là rủi ro bị lộ; ưu tiên lớp
  auth có thêm two-factor

### Lớp 2 — Authorization

Sau khi xác thực, mọi kết nối đều là REST call — authorization quyết định cho phép
hay từ chối từng verb/endpoint. Các mode (cấu hình qua `--authorization-mode`):

| Mode | Đặc điểm |
|---|---|
| **Node** | Cho kubelet đọc tài nguyên liên quan đến chính nó |
| **ABAC** | Attribute-based, cấu hình qua policy file — **đã deprecated**, thay bằng RBAC |
| **RBAC** | Role + permission gắn với user/group qua binding — granular, **khuyến nghị dùng** |
| **Webhook** | Hỏi service ngoài mỗi lần authorize |
| **AlwaysAllow / AlwaysDeny** | Cho hết / chặn hết — chỉ dùng để test khi fine-tune, **không dùng production** |

Good practices:

- **Least privilege**: đừng cấp quyền ngoài mức cần — hệ thống quá rộng quyền là nơi
  thấy nhiều compromise nhất
- **Audit và review permission/role thường xuyên** — nhu cầu ứng dụng thay đổi theo
  thời gian, role thừa quyền trở thành lỗ hổng
- Cấu hình chuẩn: `--authorization-mode=Node,RBAC` — node cho kubelet, RBAC cho user
  và service account

### Lớp 3 — Admission Controllers

- Tích hợp sẵn trong API server hoặc bên thứ ba; chỉ tác động lên request **create /
  update / delete** — **không xử lý GET/list** (phần đọc thuộc về authorization)
- Ngoài chặn như authorization, admission controller còn **sửa request**:

  - Enforce governance & policy
  - Áp default settings cho object (ví dụ bắt buộc thuộc tính nhất định khi deploy)
  - Validate resource (đảm bảo workload đặt đúng nơi xử lý được)
  - **Mutate** request theo chuẩn nội bộ (naming convention...)
  - Tối ưu tài nguyên, tăng cường security posture, tích hợp hệ thống ngoài, bảo vệ
    cluster-wide resources

- Admission controller cần bật: **PodSecurity**, **ValidatingAdmissionPolicy**,
  **AlwaysPullImages**, **LimitRanger** — một số có mặc định, số khác thêm qua cấu
  hình API server
- Cẩn trọng admission controller bên thứ ba — nguồn không rõ ràng (GitHub lạ) là rủi
  ro khi đưa vào enforcement path của cả cluster

## Phần 3 — Harden cấu hình kube-apiserver

Mọi flag nằm trong manifest static pod:
`/etc/kubernetes/manifests/kube-apiserver.yaml` — sửa file xong kubelet tự khởi động
lại kube-apiserver với cấu hình mới *(đã dùng mẫu file này ở Bài 6 để remediate
kube-bench)*.

### Các flag hardening chính

| Flag | Vai trò |
|---|---|
| `--secure-port=6443` | Port TLS duy nhất API server lắng nghe (insecure port đã bị loại bỏ) |
| `--tls-cert-file` / `--tls-private-key-file` | Cert + private key cho kết nối TLS đến API server |
| `--etcd-certfile` / `--etcd-keyfile` | TLS + mutual auth khi nối etcd — etcd lưu mọi Secrets của cluster, bắt buộc phải mã hóa |
| `--client-ca-file` | CA (internal Kubernetes CA) dùng verify client cert |
| `--bind-address` | IP/interface API server **lắng nghe** |
| `--advertise-address` | IP/DNS API server **quảng bá cho client** |
| `--authorization-mode=Node,RBAC` | Bật node auth cho kubelet + RBAC cho user/SA |

### bind-address vs advertise-address

- **`--bind-address`** — mặt server: interface nào chấp nhận request. Mặc định nghe
  trên **mọi interface** — mọi interface nối với node đều thành đường vào API server.
  Khắc phục: đặt về **private IP không route ra internet** (ví dụ
  `--bind-address=10.0.0.1`), kết hợp firewall/VPN ở phía trước
- **`--advertise-address`** — mặt client: địa chỉ client dùng để nối tới (kubectl của
  admin, hoặc pod cần gọi API như Helm). Mặc định lấy interface mặc định của host —
  thiếu kiểm soát. Nên đặt **IP ổn định hoặc DNS name**
  (`--advertise-address=k8sapi.example.com`): DNS tạo lớp trung gian, đổi IP không
  phải sửa lại manifest/hệ thống phụ thuộc
- Hai flag phối hợp: nghe trên private IP + advertise IP công cộng phía sau load
  balancer/proxy có lớp bảo vệ — cluster thích ứng được nhiều topology mạng mà vẫn
  giữ được bảo vệ

### Demo: giới hạn interface lắng nghe

Kiểm tra hiện trạng trong manifest: secure-port 6443, kubelet client cert, etcd
cert/key, client-ca-file, `--advertise-address=192.168.56.10`,
`--authorization-mode=Node,RBAC` đều có — chỉ thiếu `--bind-address`:

```bash
sudo nano /etc/kubernetes/manifests/kube-apiserver.yaml

# xác nhận trước khi sửa — API server đang nghe trên mọi interface (0.0.0.0)
netstat -tnlp | grep 6443
# tcp  0.0.0.0:6443 ...
```

Thêm vào `command:` của manifest:

```yaml
- --bind-address=192.168.56.10
```

Lưu file → static pod tự restart → kiểm chứng lại:

```bash
netstat -tnlp | grep 6443
# tcp  192.168.56.10:6443 ...   (không còn wildcard 0.0.0.0)
```

## Phần 4 — Giảm bề mặt tấn công và chống flood

### NetworkPolicy + firewall

- Áp **NetworkPolicy default deny cho mọi namespace** *(chuỗi bài của Bài 5 và Bài 7)*
  và chỉ mở cho node/admin đáng tin cậy nối tới API server (6443) và etcd (2379)
- Không cần truy cập từ pod thì **đừng thêm rule** — giữ default deny
- Kết hợp firewall vật lý/ảo, VPN phía trước API server: bề mặt tấn công càng nhỏ,
  kết nối càng ít thì càng an toàn

### Rate limiting thô

- Hai flag tạo hai "bucket": `--max-requests-inflight` (tổng request đồng thời) và
  `--max-mutating-requests-inflight` (request ghi đồng thời)
- Ngăn spam/barrage request gây denial of service và giúp server kịp xử lý kịp
- Hạn chế: **không phân biệt loại request** — chỉ là "núm vặn thô", không còn là giải
  pháp khuyến nghị

### API Priority and Fairness (APF)

- Có từ **Kubernetes 1.20**, **bật mặc định** — cơ chế phân loại request ưu tiên sử
  dụng thay cho rate limiting thô
- Cấu trúc: request match **FlowSchema** → ánh xạ sang **PriorityLevelConfiguration**
  (mỗi level có concurrency shares, hàng đợi) — xây được policy khá tinh vi
- Vẫn dùng song song với hai flag max-inflight: tổng của hai flag được **cộng lại rồi
  chia** cho các priority level đã định nghĩa — chạy cùng nhau nhưng không bắt buộc

### TLS version và cipher suites

- **SSL, TLS 1.0, TLS 1.1 đã insecure — loại hoàn toàn**, không cho làm fallback khi
  negotiate; mặc định Kubernetes vẫn chấp nhận cipher/version cũ nên **phải chủ động
  khóa**
- Tối thiểu **TLS 1.2**; muốn bảo mật tối đa thì enforce **1.3**:

```yaml
- --tls-min-version=VersionTLS1.3
- --tls-cipher-suites=TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384,TLS_CHACHA20_POLY1305_SHA256,...
```

- Cipher yếu → nguy cơ lộ **key material** trong pha negotiate. Danh sách cipher an
  toàn nằm trong documentation Kubernetes (flag `--tls-cipher-suites`), kèm cả danh
  sách insecure cần tránh; nếu không set, mặc định dùng Go cipher suites
- **Đừng quên kubelet và etcd**: cùng phải set TLS ở manifest của từng thành phần —
  kubelet phải làm trên **mọi node** trong môi trường

### Demo: áp TLS min version + cipher suites

Thêm hai flag trên vào manifest, lưu, chờ static pod restart. Kiểm tra tiến trình đã
nhận cấu hình mới:

```bash
ps aux | grep kube-apiserver   # thấy --tls-min-version và --tls-cipher-suites mới
```

Server restart xong sẽ chỉ nhận TLS 1.3 với bộ cipher đã chọn (test ở Phần 5).

## Phần 5 — Demo: kiểm chứng cấu hình

### Định vị API server và các endpoint

```bash
kubectl get endpoints -A
# default/kubernetes   192.168.56.10:6443   ← API server của lab

kubectl get --raw /     # list mọi API endpoint account này thấy được (admin thấy hết)
```

### Kiểm tra TLS

```bash
openssl s_client -connect 192.168.56.10:6443 -tls1_2   # bị từ chối — không negotiate được
openssl s_client -connect 192.168.56.10:6443 -tls1_1   # cũng bị từ chối
openssl s_client -connect 192.168.56.10:6443 -tls1_3   # kết nối OK + cipher mạnh được chọn
```

→ Chỉ TLS 1.3 kết nối được: cấu hình min version và cipher suites đã phát huy tác dụng.

### Kiểm tra anonymous access

```bash
curl -k https://192.168.56.10:6443
# HTTP 403 Forbidden
```

- Mã hóa tốt nhưng anonymous vẫn đọc được gì đó là lỗ hổng lớn — **kỳ vọng nhận 403**;
  nếu không forbidden = massive security vulnerability

### Kiểm tra FlowSchema và PriorityLevelConfiguration

```bash
kubectl get flowschema                        # các bucket match request
kubectl get flowschema service-accounts -o yaml
kubectl get prioritylevelconfigurations       # các bucket ưu tiên + concurrency + queue length
kubectl get prioritylevelconfiguration workload-low -o yaml
```

Đọc kết quả:

- FlowSchema `service-accounts`: rules với verbs/resources khớp mọi thứ (`*`), subject
  là service account → ánh xạ sang priority level **`workload-low`**
- PriorityLevelConfiguration `workload-low`: type **Limited** — giới hạn và **xếp
  hàng** cho request chứ không reject ngay, tránh áp lực đột biến

### Tạo priority queue riêng và test rate limiting

Tạo PriorityLevelConfiguration cấp thấp nhất cho tài khoản admin:

```yaml
apiVersion: flowcontrol.apiserver.k8s.io/v1
kind: PriorityLevelConfiguration
metadata:
  name: admin-priority
spec:
  type: Limited
  limited:
    nominalConcurrencyShares: 1   # mức tối thiểu có thể cấu hình
    lendablePercent: 0            # không mượn sức chứa của level khác → demo dễ thấy
    limitResponse:
      type: Reject                # vượt giới hạn là từ chối, không xếp hàng
```

FlowSchema map user `kubernetes-admin` vào level đó:

```yaml
apiVersion: flowcontrol.apiserver.k8s.io/v1
kind: FlowSchema
metadata:
  name: admin-flow
spec:
  matchingPrecedence: 100          # precedence cao → match sớm
  priorityLevelConfiguration:
    name: admin-priority
  rules:
    - subjects:
        - kind: User
          name: kubernetes-admin
      resourceRules:
        - verbs: ["*"]
          apiGroups: ["*"]
          resources: ["*"]
```

Script dồn một loạt request đồng thời vào API server:

```bash
#!/bin/bash
# test_apf.sh
for i in $(seq 1 200); do
  kubectl --user kubernetes-admin get --raw / >/dev/null &
done
wait
```

```bash
chmod +x test_apf.sh
watch -n 1 'kubectl get prioritylevelconfiguration admin-priority -o yaml'
./test_apf.sh
```

Quan sát ở cửa sổ `watch`: các chỉ số **dispatched requests / rejected requests** tăng
dần, request bị reject với lý do **concurrency limit** (demo thấy số reject tăng từ 66
lên 113 qua hai lần chạy) → rate limiting + APF đang enforce đúng như cấu hình.
*(Script và cách theo dõi chỉ số được chuẩn hóa lại từ mô tả trong video; các chỉ số
dispatched/rejected requests đến từ metrics của API server.)*

Ý nghĩa thực tế: cơ chế này chống resource starvation và denial of service khi cluster
bị dồn request — kể cả từ chính các thành phần bên trong.

> **Ghi nhớ thi CKS**:
> - Luồng ba lớp: **Authentication → Authorization → Admission** — admission chỉ can thiệp create/update/delete, GET/list thuộc authorization
> - Manifest: `/etc/kubernetes/manifests/kube-apiserver.yaml` — static pod, lưu là tự restart, kiểm tra bằng `ps aux | grep kube-apiserver`
> - Flag hay gặp: `--secure-port`, `--tls-cert-file`/`--tls-private-key-file`, `--etcd-certfile`/`--etcd-keyfile`, `--bind-address` (interface lắng nghe) vs `--advertise-address` (địa chỉ quảng bá cho client), `--authorization-mode=Node,RBAC`
> - Test TLS: `openssl s_client -connect <ip>:6443 -tls1_2` (phải fail) vs `-tls1_3` (OK); anonymous: `curl -k https://<api>` → phải **403**
> - TLS: `--tls-min-version=VersionTLS1.3` + `--tls-cipher-suites` (danh sách an toàn trong docs) — nhớ làm cả kubelet (mọi node) và etcd
> - APF: `kubectl get flowschema`, `kubectl get prioritylevelconfigurations`; rate limiting thô: `--max-requests-inflight`, `--max-mutating-requests-inflight` — APF lấy tổng hai giá trị chia cho các priority level
> - Cấu trúc URL `/apis/<group>/v1/namespaces/<ns>/<resource>/<name>` chính là nguyên liệu viết rule RBAC ở bài kế tiếp

*(Chuẩn hóa transcript: "kube API server" → kube-apiserver; port "443" mà video nhắc
là port của Service `kubernetes` trong cluster, còn tiến trình kube-apiserver lắng
nghe `--secure-port=6443` như demo dùng; các lệnh `openssl`/script test được viết đầy
đủ từ các bước nêu trong video.)*

*(Transcript giới thiệu bài là "Lesson 10 Restrict Access to Kubernetes API" — đánh
số theo lesson của khóa học; trong chuỗi file của repo đây là Bài 11.)*
