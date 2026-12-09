# Bài 5 — Network Security Policies

Bài đầu tiên đi sâu vào network security của CKS: hệ thống hóa cách traffic đi lại trong
cluster (pod-to-pod, Service, ingress, kube-proxy), làm quen **CNI** — nơi network policy
được thi hành thật sự — cùng các good practices, rồi viết **NetworkPolicy** từ mức đơn giản
(default deny) đến bộ policy phân segment một ứng dụng 3 tầng, kiểm chứng bằng Cilium Hubble
và hai công cụ trực quan hóa policy.

**Mục tiêu bài học:**

- Nắm các hình thức giao tiếp network trong Kubernetes: internal (pod, Service, namespace)
  và external (ingress, NodePort, load balancer)
- Hiểu vai trò của **CNI** plugin — thành phần biến NetworkPolicy thành hành động thật trên node
- Nắm các kỹ thuật encrypt traffic giữa ứng dụng: qua plugin (built-in) và **service mesh**
- Áp dụng good practices: segmentation, firewall, đổi default port, RBAC, audit logs
- Viết NetworkPolicy từ default deny đến bộ policy phân segment ứng dụng 3 tầng
  (NGINX → Flask → PostgreSQL) và test bằng Hubble
- Làm quen hai công cụ trực quan hóa policy: **Cyclonus** và **Network Policy Editor**

```mermaid
flowchart LR
    Ext["External Traffic\n(Ingress / NodePort / LB)"] --> Svc["Service\n(kube-proxy routing)"]
    Svc --> CNI["CNI Plugin\n(Enforce NetworkPolicy)"]
    CNI --> Pod["Pod\n(Flat Network, no NAT)"]
```

## Phần 1 — Giao tiếp network trong Kubernetes

### Internal communications

- **Pod-to-pod**: truy cập trực tiếp lẫn nhau, kể cả across nodes — mỗi pod có một IP
  **cluster-wide duy nhất**; nhiều container trong cùng pod dùng chung IP đó
- **Service**-to-pod: Service cung cấp **static IP** đại diện cho nhóm pod đang động
  (IP được gán thay đổi) — một địa chỉ đứng ra đại diện tất cả pod phía sau nó
- **Namespace**: gán cho pod như một "segment" — pod trong namespace giao tiếp trực tiếp
  với nhau; đây là cơ chế để đặt **segmentation rules**: mỗi namespace có rule riêng về
  namespace nào được giao tiếp với mình. Các pod cùng nằm trên một node giao tiếp qua
  local loopback

### External communications

- **Ingress** và **NodePort**: mở đường vào kiến trúc container bên trong K8s — dùng
  external IP address hoặc địa chỉ node + port number *(nhắc lại Bài 3 Phần 2 và Phần 5)*
- **Load balancer**: tích hợp cloud provider để cấp IP gán cho các Service; ngoài môi
  trường cloud dùng **MetalLB** hoặc giải pháp tương tự — nghe "load balancer" thường là
  context cloud deployment

### kube-proxy và service abstraction

- **kube-proxy** *(nhắc lại Bài 4 Phần 3)*: lo **traffic routing** — đưa traffic tới
  Service rồi nối tới pod phù hợp phía dưới; có các mode (iptables, userspace...) để
  enforce rule và traffic management
- Đây là cách **translate NetworkPolicy thành hành động thật trên node**: block access,
  drop packet nằm ngoài policy
- **Service abstraction** (kube-proxy cung cấp): ẩn chi tiết pod IP nội bộ sau một
  external IP duy nhất — xử lý được tính động của môi trường, truy cập nhất quán dù sau
  Service có bao nhiêu pod

### Thiết kế "flat network" có chủ đích

- **Pod-to-pod không NAT** — một core capability của K8s: thiết kế muốn môi trường phẳng,
  tránh network address translation vì NAT tạo **latency**
- Node cũng giao tiếp với mọi pod **không NAT**

## Phần 2 — CNI và các network plugin

- **CNI** (Container Network Interface): cho phép K8s hỗ trợ nhiều loại networking plugin
- Plugin đảm nhiệm:
  - Cung cấp **pod network** — cách pod giao tiếp lẫn nhau, IP được gán
  - **Policy implementation** — mọi NetworkPolicy định nghĩa ra đều do plugin thi hành
  - Capability riêng của từng plugin: service mesh...
- Phổ biến: **Calico**, **Flannel**, **Weave**, **Cilium** *(nhắc lại Bài 3 Phần 3)*

| Plugin | Network policy | Ghi chú |
|---|---|---|
| **Calico** | Đầy đủ | Full-featured: built-in encryption, xử lý mọi yêu cầu policy — tốn tài nguyên hơn |
| **Cilium** | Đầy đủ | Full-featured (chạy trên eBPF), built-in encryption — tốn tài nguyên hơn |
| **Flannel** | Không có | Chỉ basic networking |
| **Weave** | — | Được nhắc tên trong nhóm phổ biến |

- "Your mileage will vary": Calico/Cilium tốn resource hơn nhưng feature rich; Flannel
  nhẹ nhưng không làm network policy

### Service mesh

- Dùng để **locate và connect network resources** trong môi trường K8s — là **add-on**,
  K8s không có service mesh native
- Cung cấp cả security functions: encryption, authorization, authentication — kể cả
  **mutual authentication** giữa các ứng dụng ngay ở pod level
- Phổ biến: **Istio** (một trong những cái oldest), Cilium (có sẵn service mesh
  capability), **Traefik**, **NGINX**
- Có thể không bị thi trực tiếp trên CKS nhưng cần hiểu khái niệm

## Phần 3 — Good practices bảo vệ network cluster

- **Segment network traffic**: tách traffic theo component và theo security level — việc
  đầu tiên và quan trọng nhất
- **Isolate sensitive workloads** trong K8s — một core benefit của segmentation
- Cung cấp **firewall capabilities** cho external access; block các security port không
  cần thiết — attacker rà tìm những "lỗ hở" đang mở trong môi trường
- **Đổi default port**: làm được trong K8s nhưng theo tác giả *more headache than it's
  worth* — phải đổi theo phía user, có education process và admin overhead. Lý do đổi:
  attacker thường thử default port trước — đánh đổi cần cân nhắc
- **RBAC** *(nhắc lại Bài 1 Phần 9)*: giới hạn exposure tới tài nguyên cluster và harden
  control plane — **first line of defense**: quyết định ai vào được environment và mức
  bảo vệ của nó
- **Audit logs**: xem network telemetry để nhận diện malicious traffic
- Điểm mấu chốt về logging: **K8s mặc định KHÔNG có logging mechanism** ghi lại cái gì
  được permit hay deny — phải dùng thêm plugin. Cilium *(nhắc lại Bài 3 Phần 3)* vừa log
  vừa monitor traffic đi qua, thấy được real-time điều gì được phép/từ chối (demo ở
  Phần 5)

## Phần 4 — NetworkPolicy: cấu trúc và nguyên tắc

- Mục đích chính: **isolate và restrict network access** từ/đến pod
- Linh hoạt khi định nghĩa: dùng **namespace**, **IP address**, **port**, label — hoặc
  bất kỳ combination nào của các thứ đó
- NetworkPolicy native **không** làm được: encryption (dùng plugin), detect attacks,
  deny/permit logging (dùng dịch vụ khác)
- Documentation về NetworkPolicy **được mở trong phòng thi** — biết sẵn các example ở
  đâu sẽ tiết kiệm thời gian lúc construct policy

### Các quyết định khi xây một policy

1. **Ingress hay egress?** — quyết định traffic vào hay ra khỏi pod; ingress/egress luôn
   tính từ góc nhìn pod hoặc namespace
2. **Pod nào được phép** — dùng **podSelector** match theo label, role...
3. **Namespace nào được phép** — chỉ namespace của pod này hay thêm namespace khác (tùy
   cách ứng dụng xây dựng)
4. **IP block (CIDR)**: phù hợp cho service giữ IP cố định; **tránh dùng cho pod** vì IP
   pod thay đổi — sẽ phải mở block rất rộng
5. Selector match pod/namespace — xác định policy apply vào pod nào

- Ví dụ CIDR: cho phép `10.0.0.0/24` → mọi địa chỉ 10.0.0.0–10.0.0.255 đều được phép
  trong egress của pod đó
- Hai thứ **không chặn được**: pod truy cập node của chính nó, và pod truy cập chính nó

### Default deny — policy đơn giản nhất

- Rule of thumb: **deny trước, rồi allow cụ thể những gì policy yêu cầu**
- Ví dụ **default deny egress**: chặn mọi outbound ra ngoài cluster của mọi pod khớp
  policy; muốn chặn luôn inbound → thêm `ingress` vào `policyTypes`
- Network policy là **additive**: nhiều policy cộng dồn với nhau — traffic được phép nếu
  có **một** policy cho phép (union)

### Network policy recipes

- GitHub repo tổng hợp sẵn nhiều policy theo use case kèm YAML — nơi lấy ý tưởng khi
  viết policy cho workload *(bổ sung từ nghiên cứu ngoài video)* đó là repo
  [ahmetb/kubernetes-network-policy-recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes)

## Phần 5 — Demo: default deny và kiểm chứng bằng Hubble

Môi trường demo: hai cửa sổ — một cho minikube/kubectl, một bật **Hubble** của Cilium
để forward toàn bộ policy decision. Hubble không có trên exam nhưng là cách học tuyệt:
thấy real-time policy nào chặn, cái nào cho qua *(nhắc lại Bài 3 Phần 3: bật hubble +
port-forward)*.

```bash
hubble status   # connected — đã thấy được các flows
```

### Bước 1 — Workload + pod test, mặc định mọi thứ thông

```bash
kubectl run web --image=nginx --labels=app=web --expose --port=80
```

- Một lệnh tạo cả pod lẫn Service (`--expose`)

```bash
kubectl run test --image=alpine -it -- sh   # pod Alpine để test
wget -O - http://web
```

- Kết quả: **thành công ngay lập tức** — mặc định network policy của K8s là *everything's
  allowed*
- `hubble observe` (namespace default): thấy pod query DNS lấy IP của web → nối tới
  port 80 → mọi thứ được FORWARD

### Bước 2 — Áp default deny (web-deny-all)

Mẹo paste YAML từ documentation:

```bash
kubectl apply -f - <<EOF
<paste YAML network policy copy từ docs>
EOF
```

- Gõ `kubectl apply -f -`, paste example "web deny all" lấy từ trang recipes/docs, gõ
  EOF — policy được apply

### Bước 3 — Test lại

```bash
wget -O - http://web   # FAIL
```

- Pod **vẫn resolve được địa chỉ** (DNS vẫn hoạt động) nhưng không kéo về dữ liệu
- `hubble observe`: thấy **policy deny** — mọi thứ tới web bị DROP; riêng DNS vẫn đi qua
  (core systems vẫn truy cập được)
- Quy trình kiểm chứng policy: apply → test → quan sát Hubble. Phần tiếp theo đi vào
  bộ policy phức tạp hơn cho một ứng dụng nhiều tầng

## Phần 6 — Workload segmentation

- **Segmentation là ranh giới giữa môi trường secure và insecure**: không phân tách được
  traffic nhạy cảm khỏi traffic thường → thảm họa chỉ chờ xảy ra khi có sự cố
- Mục đích chính: **logical separation** — chặn kẻ tấn công dùng một pod làm đòn bẩy
  nhảy sang phần còn lại của namespace rồi leo thang privilege lên cluster
- Tách theo use case: namespace riêng (hoặc cluster riêng) cho từng mục đích — payment
  processing, private information, front-end/back-end tách biệt nhau

### Best practices

- **Limit egress**: chỉ mở kết nối ra ngoài cho những pod thật sự cần
- Chỉ cho phép **approved traffic flow** — tư duy **whitelist-only**: chặn mặc định,
  mở từng flow đã được phê duyệt
- **Hiểu ứng dụng của mình** — theo tác giả đây là điều quan trọng nhất: không biết app
  giao tiếp với ai thì không viết được policy đúng
- **Service mesh** *(nhắc lại Phần 2)*: thêm authentication/authorization và encryption
  giữa các service

### Ví dụ: chặn egress của backend

- Policy match pod theo label backend, khai báo `policyTypes: ["egress"]` **không kèm
  rule egress nào** → mọi outbound của pod backend bị chặn
- Nguyên tắc quay lại từ Phần 4: bắt đầu **default deny**, mở dần theo flow cần thiết

## Phần 7 — Demo: phân segment ứng dụng 3 tầng

Ứng dụng demo gồm 3 tầng chạy trong namespace **open-app** — mục tiêu: không tầng nào
trở thành **jump-off point** (điểm bật nhảy) để kẻ tấn công lan sang phần còn lại của
hệ thống.

| Tầng | Image | Port | Service |
|---|---|---|---|
| front-end | NGINX | 80 | frontend-service |
| backend | **Flask** | 5000 | backend-service |
| database | **PostgreSQL** | 5432 | database-service |

- Mỗi tầng một deployment + service; front-end và backend chạy 2 replica, database 1
- Password của database truyền qua **environment variable** — *(video nhắc rõ: không
  secure, chỉ dùng cho demo; secrets đúng cách ở các bài sau)*

### Bước 1 — Triển khai

```bash
kubectl create namespace open-app
kubectl apply -f <backend>.yaml    # từng tầng một file: deployment + service
kubectl apply -f <frontend>.yaml
kubectl apply -f <database>.yaml
kubectl get pods -n open-app       # tất cả Running
```

### Bước 2 — Kết nối mặc định: mọi thứ thông

Lấy tên pod động không cần gõ tay — lồng `$()` với jsonpath:

```bash
kubectl exec -n open-app $(kubectl get pods -n open-app \
  -o jsonpath='{.items[0].metadata.name}') -- \
  curl --connect-timeout 5 http://backend-service:5000
# hello world
```

- front-end cũng login thẳng vào database bằng psql client được — *(video: "not a great
  design")*: chưa có policy nên mọi tầng nối tự do với mọi tầng

### Bước 3 — Theo dõi bằng Hubble

```bash
hubble observe --follow -n open-app
```

### Bước 4 — Xây từng lớp policy

Cách làm: **mỗi hướng và mục đích một policy riêng** — gộp vào một YAML được nhưng khó
theo dõi; tách file nhỏ dễ audit hơn.

| Policy | Hướng | Cho phép |
|---|---|---|
| default-deny-all (lấy từ docs) | Ingress + Egress | Không gì cả |
| default-deny + DNS | Egress | DNS tới kube-system: UDP 53 + TCP 53 |
| front-end egress | Egress | Sang backend, TCP 5000 |
| front-end ingress | Ingress | TCP 80 từ **mọi nguồn** — nhận connection của client |
| backend ingress | Ingress | Chỉ từ front-end, TCP 5000 |
| backend egress | Egress | Sang database, TCP 5432 |
| database ingress | Ingress | Chỉ từ backend, TCP 5432 — **không có egress** |

- Bài học rút ra từng bước:
  - default-deny-all giết luôn **DNS** → quá restrictive, phải bổ sung rule DNS
    (kube-system UDP/TCP 53)
  - Đã có egress của front-end mà curl sang backend **vẫn fail** — một flow cần đủ
    **cả hai đầu**: egress của pod nguồn VÀ ingress của pod đích
  - database **không có policy egress**: database không có lý do gì nối ra internet
  - backend **không** có allow-any ingress như front-end — chỉ front-end nhận
    connection từ bên ngoài

### Bước 5 — Kiểm chứng cuối cùng

```bash
kubectl run test --image=busybox -n default -it -- sh
wget --spider http://frontend-service.open-app   # remote file exists
```

- Hubble cho thấy flow: default → open-app → front-end-service được FORWARD
- backend → database: kết nối được, Hubble xác nhận
- **front-end → database trực tiếp: DENIED** — đúng mục tiêu phân segment: đường tắt
  bỏ qua backend không còn tồn tại

## Phần 8 — Công cụ làm việc với network policy

### Cyclonus

- Network policy cộng dồn theo union *(nhắc lại Phần 4)* — nhiều policy chồng lên nhau
  làm khó đoán kết quả cuối; **Cyclonus** giải thích và trực quan hóa policy đã combine
- Hoạt động như thành phần mở rộng của kubectl — in ra cho từng pod: ingress rules,
  egress rules và phần quan trọng nhất là **combined rules** sau khi gộp mọi policy
- Demo: policy allow-any port 80 "đè lên" default deny (policy permissive thắng) trong
  khi mọi flow khác vẫn bị chặn — front-end dù bị compromised cũng không tải phần mềm
  lạ về được
- *(bổ sung từ nghiên cứu ngoài video)* repo
  [mattfenwick/cyclonus](https://github.com/mattfenwick/cyclonus) — cài như kubectl
  plugin qua krew
- **Không có trên kỳ thi CKS** (không mang tool riêng vào phòng thi) — dùng để học và
  kiểm chứng policy ngoài giờ thi

### Network Policy Editor

- Upload YAML policy có sẵn → trực quan hóa traffic vào/ra → thêm capability bằng nút
  bấm (vd **Allow DNS**) → download/copy lại YAML mang đi
- Có kèm tutorials; hỗ trợ cả **CiliumNetworkPolicy** — khả năng mạnh hơn
  NetworkPolicy native *(nhắc lại Phần 2: Cilium)*, không bị thi trên CKS nhưng đáng
  biết khi deploy thật (editor dịch được K8s → Cilium)
- *(bổ sung từ nghiên cứu ngoài video)* công cụ ở
  [networkpolicy.io](https://networkpolicy.io) — do cộng đồng Cilium xây dựng

> **Ghi nhớ thi CKS**:
> - Mặc định K8s: mọi traffic ĐƯỢC PHÉP — luôn mở đầu bằng default deny rồi mới allow từng thứ cần thiết
> - Network policy additive theo union: chỉ cần một policy cho phép là traffic đi được
> - Default deny xong phải mở DNS (UDP + TCP 53 tới kube-system) — quên DNS là app chết dù policy đúng ý
> - Mỗi flow cần đủ hai đầu: egress của pod nguồn VÀ ingress của pod đích — thiếu một cái là flow không đi
> - Không chặn được pod → node của chính nó và pod → chính nó
> - Native NetworkPolicy không encrypt, không detect attack, không log permit/deny — Cilium/Hubble bù phần logging/monitor (không có trong exam nhưng cực tốt để học)
> - CIDR cho service giữ IP cố định; tránh cho pod vì IP pod động
> - Tách policy theo hướng (ingress/egress) và mục đích thành file riêng — dễ đọc, dễ track
> - Database chỉ cần ingress từ backend, không egress ra internet; chỉ front-end mới đáng allow-any ingress (port 80)
> - Hiểu ứng dụng giao tiếp thế nào TRƯỚC khi viết policy — whitelist-only theo đúng flow của app
> - Docs NetworkPolicy được mở trong exam — `kubectl apply -f -` + heredoc EOF để paste YAML nhanh

*(Transcript giới thiệu bài là "Lesson 4 Network Security Policies" — đánh số theo
lesson của khóa học, khác chuỗi đánh số theo video trong repo; file này là Bài 5.)*

*(Transcript phiên âm "kube control", "Selium"/"Celium", "Ishto", "metal load balancer",
"traffic as well as Nginx", "10.0.0.0 to 2.55", "wget-o" — chuẩn hóa thành kubectl,
Cilium, Istio, MetalLB, Traefik và NGINX, dải 10.0.0.0–10.0.0.255 (mạng /24), `wget -O -`.
Về tính additive: transcript diễn đạt mơ hồ "the most restrictive or the least
restrictive" — chuẩn hóa theo tài liệu Kubernetes: policy cộng dồn theo union, traffic
được phép nếu bất kỳ policy nào cho phép.)*

*(Nửa sau bài, transcript phiên âm "kget", "kube system", "Postgres SQL", "Seleum's
network policy" — chuẩn hóa thành `kubectl get`, kube-system, PostgreSQL,
CiliumNetworkPolicy. Hai công cụ cuối bài được xác minh qua tìm kiếm: Cyclonus là repo
github.com/mattfenwick/cyclonus (dùng như kubectl plugin, cài qua krew); Network Policy
Editor ở networkpolicy.io — do cộng đồng Cilium xây dựng.)*
