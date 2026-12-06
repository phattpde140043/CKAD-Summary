# Bài 8 — Properly Setting Up Ingress with TLS

Bài đi sâu vào **cấu hình Ingress object** — cơ chế quản lý external access vào các
Service trong cluster. Ingress đóng vai trò **gatekeeper**: bảo vệ hệ thống nội bộ khỏi
thế giới bên ngoài. Nội dung: bốn phương thức truy cập ứng dụng, tạo Ingress với
host/path routing, trang bị **TLS** — cách expose Ingress an toàn, một trọng tâm lớn
của CKS — và quy trình kiểm thử, troubleshoot khi encryption có vấn đề.

**Mục tiêu bài học:**

- Hiểu Ingress và vai trò của nó như gatekeeper của cluster
- Tạo và quản lý Ingress object: routing theo host và theo URL path (fan-out)
- Tạo certificate bằng OpenSSL (**CN + SAN**), tạo TLS secret, gắn vào Ingress
- Kiểm thử Ingress access: đảm bảo hoạt động đúng và chặn được truy cập trái phép

## Phần 1 — Bốn phương thức truy cập ứng dụng trong Kubernetes

| Phương thức | Phạm vi | Cơ chế | Ghi chú |
|---|---|---|---|
| **ClusterIP** | Nội bộ cluster | Service cấp một IP ổn định đại diện cho nhóm pod | Pod nhận IP mới mỗi lần tạo lại — Service đảm bảo địa chỉ nhất quán để pod giao tiếp với nhau |
| **NodePort** | External, qua node | Expose service trên public IP của **mọi node** với port trong dải **30000–32767** | Port gán ngẫu nhiên khi tạo service (chọn được port cụ thể nếu muốn); dùng IP node nào cũng đến được service |
| **LoadBalancer** | External | Cấp external IP route traffic vào cluster | Thường do **cloud provider** cung cấp; lab tự dựng dùng **MetalLB** — cài thẳng vào cluster, dễ deploy ở home lab |
| **Ingress** | External, HTTP/HTTPS | Ingress controller làm **TLS termination** với client + **routing rules** theo host/URL path | Chủ yếu cho web traffic; controller phổ biến: **NGINX**, Traefik |

- **ClusterIP** được dùng thường xuyên nhất khi thiết kế ứng dụng — các pod cần gọi nhau
  qua một địa chỉ không đổi
- **Ingress** linh hoạt nhất cho web traffic: một điểm vào duy nhất, terminate kết nối
  TLS phía client, rồi route host/URL nào tới pod nào theo rules định nghĩa trong
  Ingress object

## Phần 2 — Demo: tạo Ingress object và expose Service

### Chuẩn bị từ documentation

- Documentation Kubernetes **được mở trong phòng thi** — search "Ingress", lấy example
  (virtual host) copy về sửa: khởi điểm nhanh với cấu hình đã biết chạy được
- Ứng dụng demo: **app1** chạy NGINX + `app1-service`; **app2** chạy HTTPD +
  `app2-service`; mỗi app **2 replica** (4 pod). Hai server trả response khác nhau để
  xác nhận routing đi đúng backend khi test bằng `curl`
- Ingress: `ingressClassName: nginx` (default class của môi trường demo), rule cho từng
  host trỏ về service tương ứng port 80

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: app1.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app1-service
            port:
              number: 80
  - host: app2.com            # rule thứ hai tương tự, trỏ app2-service
```

*(YAML đối chiếu example virtual host trong docs — được mở trong phòng thi; video copy
example rồi sửa tên host/service.)*

### Triển khai

```bash
kubectl apply -f app1.yaml -f app2.yaml   # Deployment + Service của từng app
kubectl apply -f app-ingress.yaml
kubectl get svc                           # app1-service, app2-service (default namespace)
kubectl describe ingress app-ingress
```

- `describe ingress` hiển thị: hai host với backend service tương ứng, annotation
  **rewrite-target** — mọi path vào được rewrite về `/` trước khi chuyển backend, tránh
  backend trả **404** vì không nhận diện được path
- Nếu service chưa deploy hoặc sai tên, lỗi hiện ngay trong describe — lệnh kiểm tra
  đầu tiên sau khi apply

### minikube tunnel

- Minikube chạy với Docker driver trên Mac cần **tunnel** để truy cập LoadBalancer /
  Ingress từ localhost:

```bash
minikube tunnel   # chạy ở cửa sổ riêng, sẽ hỏi password sudo
```

- Bật thêm `hubble observe -f` để theo dõi flows real-time khi test — công cụ học, không
  có trên exam *(nhắc lại Bài 5 Phần 5)*

### Kiểm thử

```bash
curl -H "Host: app1.com" http://127.0.0.1   # response NGINX → app1 đúng
curl -H "Host: app2.com" http://127.0.0.1   # response HTTPD → app2 đúng
```

- `-H` set header **Host** — thay vì phải sửa `/etc/hosts` thủ công
- Hai response khác nhau chứng kiến routing theo host hoạt động đúng

## Phần 3 — Demo: trang bị TLS cho Ingress

### Tạo TLS secret bằng OpenSSL

Secret loại TLS cần **certificate + private key** — tạo bằng OpenSSL rồi đưa vào
Kubernetes:

```bash
openssl req -new -x509 -keyout tls.key -out tls.crt -subj "/CN=ingress.tls"
kubectl create secret tls secret-tls --cert=tls.crt --key=tls.key
```

- Tạo Ingress bằng lệnh imperative cũng hỗ trợ rule kèm TLS — và mẹo xem YAML trước khi
  tạo:

```bash
kubectl create ingress simple --rule="foo.com/bar=service1:8080,tls=secret-tls" \
  --dry-run=client -o yaml
```

- `--dry-run=client -o yaml` xuất YAML mà không gửi lên cluster — sửa/edit thoải mái
  trước khi apply

### Fan-out Ingress với TLS

- Docs example "**simple fan out**": một host duy nhất, **URL path** quyết định backend
  service — áp cho môi trường đã deploy ở Phần 2 (deployment giữ nguyên)
- Ingress mới: host `myapp.com`, hai path `/app1` và `/app2` trỏ về hai service; thêm
  block `tls` tham chiếu secret `myapp-tls`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.com
    secretName: myapp-tls
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /app1
        pathType: Prefix
        backend:
          service:
            name: app1-service
            port:
              number: 80
      - path: /app2               # tương tự, trỏ app2-service
```

### Các bước triển khai

```bash
kubectl delete ingress example-ingress   # dọn ingress cũ, tránh nhầm lẫn

# Certificate tự ký cho host myapp.com
openssl req -x509 -newkey rsa:2048 -nodes -keyout tls.key -out tls.crt \
  -subj "/CN=myapp.com" -addext "subjectAltName=DNS:myapp.com"

kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key
kubectl get secret myapp-tls             # xác nhận secret đã tạo
kubectl describe secret myapp-tls        # chi tiết: tls.crt, tls.key

kubectl apply -f app-ingress-tls.yaml
kubectl describe ingress app-ingress     # hiện thêm TLS: myapp-tls
```

**Tại sao vừa CN vừa SAN** — điểm dễ bị hỏi:

- **subjectAltName (SAN)** đã thành chuẩn khi validate certificate; nhiều tool sẽ
  complain với certificate chỉ có **CN**
- CN đang được coi là **deprecated** — gộp cả hai để certificate nhất quán với cách
  validate hiện nay

*(Lệnh openssl viết đầy đủ từ các cờ nêu trong video: `-x509`, subject CN
`myapp.com`, extension `subjectAltName=DNS:myapp.com`.)*

### Kiểm thử TLS

```bash
curl --insecure -H "Host: myapp.com" https://127.0.0.1/app1   # NGINX → đúng
curl --insecure -H "Host: myapp.com" https://127.0.0.1/app2   # HTTPD → đúng
curl -v --insecure -H "Host: myapp.com" https://127.0.0.1/app1
```

- `--insecure` (`-k`): certificate **tự ký** nên curl không validate được — flag cho phép
  vẫn kết nối tiếp
- `-v` hiển thị toàn bộ handshake: kết nối SSL được thiết lập dùng **TLS 1.3**, server
  đưa ra certificate, kèm cảnh báo không verify được identity (vượt qua nhờ
  `--insecure`) — công cụ troubleshoot nối TLS hàng đầu

*(bổ sung từ nghiên cứu ngoài video)* Output `-v` trong demo ghi certificate là
"Kubernetes Ingress Controller Fake Certificate" — certificate mặc định của controller,
không phải `myapp-tls`. Lý do: curl gửi **SNI** theo hostname trong URL (127.0.0.1),
không theo header `-H Host` — không khớp host nào trong block `tls` nên controller trả
default cert. Kết nối vẫn mã hóa TLS bình thường; muốn thấy đúng certificate vừa tạo
thêm `-servername myapp.com` (dùng ở Phần 4).

## Phần 4 — Troubleshooting Ingress và TLS

Kiểm tra theo thứ tự: từ ingress controller bề ngoài, đi dần vào backend, secret,
certificate và RBAC.

### 1. Pod của ingress controller

```bash
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx <controller-pod>
```

- Logs ghi lại từng connection inbound (mỗi lệnh `curl` một entry) — nơi đầu tiên thấy
  lỗi NGINX gặp trong operation thường nhật

### 2. Ingress object và Events

```bash
kubectl describe ingress app-ingress
```

- Đối chiếu: host, TLS → secretName, hai backend service + port, annotation
- Cuối output là **Events**: `None` là tốt — nếu service không tồn tại hoặc backend có
  vấn đề, lỗi hiện ở đây

### 3. Config của NGINX controller

- Xem configuration NGINX đang chạy để kiểm tra bước **translation** từ Ingress object
  sang NGINX thực tế — output khá dài, cần hiểu cách NGINX hoạt động; hữu ích khi nghi
  K8s config và NGINX runtime lệch nhau

### 4. Pod của ứng dụng và Service

```bash
kubectl get pods                        # app1, app2 — mỗi app 2 pod Running
kubectl describe svc app1-service       # ports + endpoints của backend pod
```

- `describe svc` cho thấy port và IP các pod phía sau — xác nhận traffic lẽ ra phải đến
  đâu; làm tương tự cho `app2-service`

### 5. Secret và certificate bên trong

```bash
kubectl get secret myapp-tls
kubectl get secret myapp-tls -o yaml    # data base64
echo "<nội dung trường tls.crt>" | base64 --decode
```

- Secret chỉ **base64 encoded** — decode để đối chiếu certificate trong secret khớp
  đúng cert đã tạo

### 6. Redirect và connection

```bash
curl -H "Host: myapp.com" http://127.0.0.1/app1    # nhận 308
```

- **308 Permanent Redirect**: request HTTP bị đẩy sang HTTPS — hành vi **đúng như mong
  đợi** khi TLS đã bật (cả `/app2` như nhau)
- `curl -v --insecure ...` như Phần 3 để xem toàn bộ handshake và lý do không verify được

```bash
openssl s_client -connect 127.0.0.1:443 -servername myapp.com
```

- Kết nối thẳng vào TLS endpoint, hiển thị chi tiết certificate: version, thuật toán
  encryption, **CN** và các setting đã đặt — nơi nhận diện vấn đề của certificate

### 7. RBAC của ingress-nginx

```bash
kubectl get clusterrole,clusterrolebinding | grep nginx
```

- Controller cần **ClusterRole / ClusterRoleBinding** để được authorize hoạt động trong
  cluster — cấu hình RBAC thiếu hoặc sai là một nguyên nhân tiềm năng khiến ingress
  không chạy đúng

> **Ghi nhớ thi CKS**:
> - 4 phương thức exposure: ClusterIP (nội bộ), NodePort (mọi node, port 30000–32767), LoadBalancer (external IP — MetalLB cho lab), Ingress (HTTP/HTTPS + TLS termination + routing rules)
> - Docs Ingress được mở trong exam — copy example (virtual host / simple fan out) về sửa nhanh hơn viết từ đầu
> - Test host ảo không cần sửa `/etc/hosts`: `curl -H "Host: myapp.com" ...`
> - Cert tự ký gộp cả CN và SAN (CN đã deprecated): `openssl req -x509 -newkey rsa:2048 -nodes -keyout tls.key -out tls.crt -subj "/CN=myapp.com" -addext "subjectAltName=DNS:myapp.com"`
> - Tạo secret: `kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key`
> - Muốn xem YAML trước khi tạo: thêm `--dry-run=client -o yaml` vào lệnh create bất kỳ
> - Cert tự ký → test bằng `curl -k`; thêm `-v` để xem TLS version + certificate; request HTTP nhận **308** = redirect sang HTTPS (đang đúng)
> - Xem certificate đang serve: `openssl s_client -connect 127.0.0.1:443 -servername myapp.com` — thiếu `-servername` sẽ thấy default fake cert của controller
> - Thứ tự troubleshoot: controller pod → logs → `describe ingress` (Events) → app pod + svc → secret (`base64 --decode`) → RBAC (`clusterrolebinding | grep nginx`)

*(Transcript giới thiệu bài là "lesson six ... properly setting up Ingress with TLS" —
đánh số theo lesson của khóa học; trong chuỗi file của repo đây là Bài 8.)*

*(Chuẩn hóa phiên âm transcript: "traffic" (trong danh sách ingress plugin) → Traefik,
"metal load balancer" → MetalLB, "subject alt name" → subjectAltName, "open SSL" →
OpenSSL, "or" (giữa CN và SAN) → dùng cả hai, "dash capital H" → `-H`. Các lệnh
openssl/s_client được viết lại đầy đủ từ các cờ nêu trong video; `-servername` cho
`s_client` là bổ sung để SNI khớp host — khớp với output mô tả trong video là thấy được
CN myapp.com.)*
