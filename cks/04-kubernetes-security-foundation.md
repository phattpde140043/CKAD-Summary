# Bài 4 — Kubernetes Security Foundation

Bài nền tảng bảo mật đầu tiên của khóa: xem cách ứng dụng tiến hóa từ monolith sang
cloud-native để hiểu vì sao bề mặt tấn công thay đổi, nắm khung tư duy 4 C's, soi lại
kiến trúc Kubernetes và luồng tạo pod dưới góc nhìn "cần bảo vệ ở đâu", rồi đi vào hệ
certificate PKI của cluster và quy trình threat modeling với STRIDE, mổ xẻ các sự cố
hack ngoài đời thật rồi khép lại bằng OWASP Kubernetes Top 10.

**Mục tiêu bài học:**

- Nắm nguyên tắc bảo mật nền tảng của **cloud-native applications**
- Áp dụng mô hình **4 C's** (Code, Container, Cluster, Cloud) làm khung tư duy bảo mật
- Hiểu chức năng từng thành phần kiến trúc Kubernetes và cách chúng giao tiếp — căn cứ để đặt control
- Nắm kiến trúc **PKI**: hệ certificate/key bảo mật giao tiếp giữa các component
- Làm quen **threat modeling** với STRIDE — nhận diện và giảm thiểu threat
- Phân tích các sự cố hack Kubernetes ngoài đời thật, có góc nhìn về vulnerabilities
- Nắm **OWASP** top 10 security risks của Kubernetes

## Phần 1 — Từ ứng dụng truyền thống đến cloud-native

- Ứng dụng truyền thống: **three-tier architecture** (presentation, application, data
  layer) — client nối tới server, phía sau là một database giao dịch duy nhất (SQL hoặc
  tương tự); mô hình này tồn tại rất lâu
- Ràng buộc lớn nhất: phải biết trước **có bao nhiêu user**. Phục vụ thêm người dùng là
  phải "nâng máy" — thêm server, gắn load balancer, hoặc đổi server lớn hơn — tốn công
  chuẩn bị đáng kể
- Đặc điểm: **ít component nhưng phức tạp, nằm gọn trên một server** — dạng
  **monolithic application**

### Microservices thay đổi cách xây ứng dụng

- Tách (decouple) các thành phần lõi của monolith thành những dịch vụ nhỏ, mỗi dịch vụ
  **purpose-built** cho đúng một nhiệm vụ

| Tiêu chí | Monolith | Microservices |
|---|---|---|
| Thành phần | Ít nhưng phức tạp, gộp chung một khối | Nhiều dịch vụ nhỏ, tập trung |
| Kết nối | Ràng buộc nội bộ, custom protocol | **Loosely coupled** qua **REST**/API chuẩn |
| Công nghệ | Một stack cho cả ứng dụng | Độc lập ngôn ngữ (Python, Rust...) miễn kết nối được |
| Scale | Thêm server / load balancer | Thêm bản sao dịch vụ — scale theo **load thực tế** |
| Chịu lỗi | Ảnh hưởng cả khối | **Fault tolerance**: hỏng một component → thay bằng bản khác |

- Thiết kế khuyến khích **stateless**: component không giữ trạng thái nên thay thế/scale
  thoải mái

### Cloud-native hiện đại

- Điểm vào: client (app trên device hoặc website) gọi API vào một **API gateway**;
  phần "ma thuật" nằm ở **request layer** nơi các microservice sống, giao tiếp nội bộ
  qua **messaging bus**, phía sau nối nhiều nguồn dữ liệu (SQL, NoSQL...)
- Không cần dự đoán trước số user: các microservice **dynamically scaled** theo lượng
  truy cập
- Cái giá của sự linh hoạt: **độ phức tạp phân tán** — thay vì một server, hệ thống trải
  khắp data center/cloud → bảo mật phải nghĩ theo nhiều lớp (dẫn vào Phần 2)

## Phần 2 — Mô hình 4 C's của cloud-native security

Khung **4 C's** chia việc bảo mật cloud-native thành 4 lớp, mỗi lớp một trọng tâm:

| Lớp | Trọng tâm bảo mật |
|---|---|
| **Code** | Secure development: build security ngay lúc viết code; enforce chuẩn tốt; bảo vệ codebase khỏi sửa đổi trái phép; tooling tự động hỗ trợ quét/kiểm tra |
| **Container** | Lock down container: bảo mật **runtime environment** (dành nhiều thời gian nhất khi ôn CKS); **image & process security** — image càng sạch vulnerability càng tốt, chỉ load image đã kiểm định là hợp lệ; **configuration & patch management**; **vulnerability scanning** bằng tool tích hợp; access control tối thiểu cho user |
| **Cluster** | Bảo vệ **control plane** và host OS; **authentication/authorization**; mã hóa mạnh; kiểm tra — thu hồi credential cũ, theo dõi usage; bảo vệ etcd (database của cluster, cần chú ý đặc biệt); giám sát malicious activity qua logs |
| **Cloud** | Bảo mật hạ tầng provider đạt chuẩn; dùng credential đúng cách; bảo mật kết nối vào cloud — lỗ hổng có thể bị lợi dụng chạy dịch vụ trên tài khoản cloud của bạn, tốn tiền nghiêm trọng |

- Container layer: **không patch container mà rebuild** — thay vì sửa, thay mới toàn
  phần (kiến trúc **immutable**); đảm bảo phiên bản phần mềm mới nhất, không dùng
  component lỗi thời/lỗ hổng
- Vulnerability scanning của container layer là địa bàn của **Trivy**
  *(nhắc lại Bài 1 Phần 10)*
- *(bổ sung từ nghiên cứu ngoài video)* tài liệu Kubernetes mô tả 4 C's theo lớp lồng
  nhau — Cloud ⊃ Cluster ⊃ Container ⊃ Code: mỗi lớp kế thừa ranh giới bảo mật của lớp
  bên ngoài

## Phần 3 — Kiến trúc Kubernetes dưới góc nhìn bảo mật

Ai đã qua CKA đều quen các thành phần này — nhưng muốn **secure** thì phải hiểu chính
xác chức năng từng component và chúng **giao tiếp ở đâu**, vì đó là căn cứ đặt control.

### Control plane

| Thành phần | Vai trò | Ghi chú bảo mật |
|---|---|---|
| **kube-apiserver** | Gateway vào Kubernetes: nhận request RESTful từ kubectl, tương tác với mọi phần còn lại của hệ thống | Chức năng nhiều nhất — ưu tiên bảo vệ đầu tiên |
| **etcd** | **Key-value store** = database của cluster: lưu trạng thái pod và **toàn bộ secrets** (service account, credentials) | Chặn truy cập trái phép; là mục tiêu mã hóa at rest *(nhắc lại Bài 1 Phần 9)* |
| **kube-scheduler** | "Matchmaker": phân tích affinities/constraints rồi gán pod vào node, khởi động quá trình deploy | |
| **kube-controller-manager** | Chạy control loop đảm bảo **desired state**: cần 3 pod mà 1 crash → deploy pod thay thế | |
| **cloud-controller-manager** | Nối vào API của cloud provider — load balancing, DNS và dịch vụ cloud-specific | Chỉ xuất hiện khi chạy trên cloud |

### Node components

| Thành phần | Vai trò | Ghi chú bảo mật |
|---|---|---|
| **kubelet** | "Bộ não" của node: nối node vào cluster, giao tiếp trực tiếp với API server | |
| **kube-proxy** | Dựng các **Service** cho pod-to-pod communication; nơi áp network/communication security policies (vd truy cập theo namespace) | Mặc định của K8s; network plugin như Cilium *(nhắc lại Bài 3 Phần 3)* có thể thay thế, nhưng đây là thứ CKS nhiều khả năng hỏi |
| **container runtime** | Chạy container; kubelet giao tiếp qua **CRI** (Container Runtime Interface) — lớp trung gian cho phép chọn runtime (containerd, CRI-O...) | CRI là điểm mở rộng — cũng là điểm cần kiểm soát |

- *(bổ sung từ nghiên cứu ngoài video)* video nêu Docker như một lựa chọn runtime; từ
  K8s 1.24 (bỏ dockershim) runtime phải tuân CRI — Docker Engine không dùng trực tiếp
  được, phổ biến là containerd và CRI-O

### Add-ons

- **CoreDNS**: tìm pod/service theo tên; **Dashboard**: web UI chạy như một container
  trên node; container resource monitoring; cluster-level logging; network plugins
  (service mesh...) — tất cả mở rộng khả năng của cluster, chọn theo nhu cầu

## Phần 4 — Luồng hệ thống: đời sống của một pod

Hiểu luồng tạo pod = biết dữ liệu đi qua đâu và lưu ở đâu — biết chỗ đặt control và
chỗ điều tra khi có sự cố:

1. `kubectl create -f pod.yaml` — kubectl gửi request tới **API server**, chứng thực
   bằng certificate/credential trong **kubeconfig**
2. API server ghi request vào **etcd** — desired state mới: "chạy pod này"
3. **Controller manager** luôn watching for changes — phát hiện desired state mới
4. **Scheduler** dò các pod **chưa được gán node**, chọn node phù hợp, gửi kết quả
   ngược về API server
5. API server lưu trạng thái "pod thuộc node nào" vào etcd
6. **Kubelet** trên node thấy pod mới gán cho mình → nhận spec từ API server → gọi
   **container runtime** qua CRI → container khởi chạy
7. Kubelet báo trạng thái pod về API server (deploy thành công? lỗi gì?) → lưu vào etcd

- Mọi trạng thái đều hội tụ về etcd qua API server → etcd là điểm tập trung thông tin
  nhạy cảm nhất của cluster

## Phần 5 — Kiến trúc PKI: hệ certificate của cluster

- Kubernetes dùng rất nhiều **certificate** và **key** rải rác trong hệ thống để bảo
  mật giao tiếp giữa các component
- Dựng cluster bằng **kubeadm** *(nhắc lại Bài 2 Phần 6)*: toàn bộ certificate được
  tạo trong quá trình **bootstrapping**; có thể dùng CA của riêng mình, mặc định cluster
  có một **root CA** duy nhất — certificate private, thường hiệu lực **~1 năm**
- Vị trí: `/etc/kubernetes/pki` — liệt kê certificate ở đây; gặp sự cố certificate
  mismatch thì bắt đầu tra từ thư mục này
- Một số component cần certificate **hai chiều** (mutual authentication): etcd có cả
  server + client cert (đảm bảo mutual auth); **etcd-peer** phục vụ kết nối giữa các
  etcd với nhau; component khác đóng vai client hoặc server tùy nhu cầu

| Kết nối | Certificate |
|---|---|
| kubectl → API server | Client cert + CA, cấp qua **kubeconfig** |
| API server ↔ kubelet | **Hai chiều**: kubelet có client cert khi gọi API server + server cert để API server gọi ngược lại kubelet |
| scheduler / controller-manager → API server | Client cert riêng của từng component |
| API server → front-proxy | Cert cho phần mở rộng aggregation — API server chủ động khởi tạo kết nối |
| API server → etcd | Cert bảo mật kết nối tới "database" của cluster |

- `etcdctl`: bộ lệnh thao tác etcd — xem thông tin, troubleshoot, và **mã hóa database**
  *(nhắc lại Bài 1 Phần 9)*

## Phần 6 — Threat modeling và STRIDE

- **Threat modeling**: quy trình **có cấu trúc, lặp lại được** để nhận diện và giảm
  thiểu threat — triage rủi ro phát sinh từ lỗ hổng kiến trúc và xếp thứ tự ưu tiên
  khắc phục
- Lý do phải làm chủ động: **attacker cũng đang threat model hệ thống của bạn** trước
  khi tấn công — họ rà xem bạn triển khai gì và yếu ở đâu

### Quy trình threat modeling

1. **Define security requirements**: có những component nào, mức rủi ro chấp nhận được,
   yêu cầu compliance (vd nhận thẻ tín dụng → lo **PCI compliance**)
2. **Create diagram**: vẽ kiến trúc ứng dụng — càng nắm rõ các kết nối và hành vi kỳ vọng
   của component, càng dễ thấy điểm yếu khi đối chiếu threat
3. **Identify threats**: threat từ ngoài và từ trong có thể lợi dụng kết nối/yếu tố nào
   của kiến trúc
4. **Mitigate**: rủi ro thấp có thể chấp nhận; rủi ro cao phải tập trung xử lý
5. **Validate**: xác nhận mọi threat đã được xử lý ở mức tốt nhất — quy trình **liên
   tục**: mỗi thay đổi lớn về ứng dụng hoặc kiến trúc đều phải model lại

### Phân loại STRIDE

| Threat | Ý nghĩa |
|---|---|
| **S**poofing | Mạo danh service/thành phần để lấy thêm quyền truy cập |
| **T**ampering | Sửa dữ liệu trên đĩa, sửa packet trên đường truyền |
| **R**epudiation | Phủ nhận hành động đã thực hiện — đòi audit trail đủ để chứng minh |
| **I**nformation Disclosure | Lộ thông tin cho bên không được phép xem |
| **D**enial of Service | Làm cạn kiệt tài nguyên/quá tải dịch vụ |
| **E**levation of Privileges | Leo thang quyền vượt mức được cấp |

*(Video giải thích chi tiết Spoofing và Tampering; định nghĩa Repudiation, Information
Disclosure, Denial of Service, Elevation of Privileges bổ sung theo mô hình STRIDE
chuẩn.)*

- Cách dùng: overlay từng threat lên **sơ đồ kiến trúc** rồi rà từng kết nối
- Công cụ vẽ threat model diagram: **OWASP Threat Dragon** (miễn phí của OWASP; có các
  bản trả phí khác) — diagram trở thành **working document** theo suốt quá trình khắc
  phục
- Threat modeling Kubernetes không khác ứng dụng nào khác: hiểu component giao tiếp ra
  sao rồi áp cùng một quy trình

## Phần 7 — Sự cố hack Kubernetes ngoài đời thật

Bốn sự cố cho thấy threat không dừng ở lý thuyết — điểm chung: kẻ tấn công lợi dụng
**misconfiguration** để có foothold, rồi dùng tài nguyên cluster của nạn nhân kiếm tiền,
phổ biến nhất là **cryptojacking** (đào tiền mã hóa bằng tài nguyên của người khác):

| Thời điểm | Vectơ tấn công | Diễn biến & hậu quả |
|---|---|---|
| 07/2021 | Hàng trăm cluster chạy **Argo Workflows** expos do cấu hình sai | Argo được dùng rộng rãi nhưng ít được hiểu rõ; instance expos với quyền không phù hợp, chứa code, credential, tên image private — attacker deploy workflow độc hại chạy crypto miner (nghiên cứu của Intezer) |
| 10/2022 | Docker API và Kubernetes Dashboard expos | Chiến dịch cryptojacking **Kiss-a-Dog** (tên do CrowdStrike đặt): lấy foothold rồi chạy container/pod độc hại đào crypto |
| 01/2023 | PostgreSQL server cấu hình sai expos + container chạy với quyền quá cao (security parameters không đặt) | Nhóm **Kinsing**: privilege escalation trong workload → truy cập K8s ban đầu → lan ra phần còn lại của hệ thống, cài crypto miner |
| 08/2023 | Cho phép **anonymous access** kèm quyền nâng cao + `kubectl proxy` cấu hình sai (chấp nhận hosts) | 350+ tổ chức bị ảnh hưởng (finance, aerospace, automotive), ~60% để đào crypto — cloud security firm **Aqua** báo cáo |

- Điểm chung đáng nhớ: **không cần zero-day** — chỉ cần một cấu hình sai expos ra
  Internet là đủ cho attacker vào
- Danh sách không tĩnh (video quay 2024): theo dõi các cuộc tấn công K8s hiện hành và
  trang **vulnerabilities (CVE) trên website Kubernetes** — attacker nhắm vào đúng
  những CVE đang được công bố

## Phần 8 — OWASP Kubernetes Top 10

- **OWASP** (Open Web Application Security Project): tổ chức kiểu cộng đồng, nổi tiếng
  với các danh sách Top 10 rủi ro — khái niệm được auditor dùng rộng rãi khi đánh giá
  môi trường
- Danh sách 10 rủi ro bảo mật K8s lớn nhất; tác giả có slide map từng mục sang
  curriculum CKS — dùng như **checklist** rà lại trước khi thi:

| # | Rủi ro | Ghi chú |
|---|---|---|
| 1 | **Insecure workload configurations** | Foundational — cấu hình sai workload, đặc biệt quyền của pod |
| 2 | **Supply chain vulnerabilities** | Lỗ hổng ở OS, pod, registry nơi image lưu trữ — inspect và ngăn chặn |
| 3 | **Overly permissive RBAC** | Cluster có nhiều credential/PKI; team quá tải dễ "quên khóa cửa" |
| 4 | **Lack of centralized policy enforcement** | Mọi thao tác qua API server — dùng webhook validate policy (gặp lại ở các bài sau) |
| 5 | **Inadequate logging and monitoring** | Phủ cả OS lẫn K8s; API server là thành phần logging; theo dõi traffic pod in/out và ingress |
| 6 | **Broken authentication mechanisms** | Anonymous auth, password challenge thay cho PKI đúng cách |
| 7 | **Missing network segmentation controls** | Pod communicate nội bộ/ngoại; kết nối inbound từ bên ngoài |
| 8 | **Secrets management failures** | Lấy được secrets là dùng được cho bất kỳ service nào |
| 9 | **Misconfigured cluster components** | Component cấu hình sai được phát hiện qua logging/auditing |
| 10 | **Outdated and vulnerable K8s components** | Upgrade trong khoảng version khá dễ — đau đầu ở manifest gắn version cũ và API deprecated |

- Nên đọc:
  [OWASP Kubernetes Top 10](https://owasp.org/www-project-kubernetes-top-ten/)

> **Ghi nhớ thi CKS**:
> - 4 C's là khung định vị: gặp câu hỏi bảo mật, xác định nó thuộc lớp Code/Container/Cluster/Cloud để biết hướng xử lý
> - etcd chứa toàn bộ secrets và mọi trạng thái đi qua API server — điểm nhạy cảm nhất: mã hóa + chặn truy cập trái phép
> - Sự cố certificate: tra từ `/etc/kubernetes/pki` — nơi kubeadm đặt toàn bộ cert khi bootstrap
> - Không patch container — rebuild (immutable); chỉ load image đã qua kiểm định và quét vulnerability
> - STRIDE: rà từng kết nối trong sơ đồ kiến trúc, rồi quyết định mitigate hay chấp nhận rủi ro
> - Bốn sự cố thật chung một công thức: misconfiguration expos → foothold → cryptojacking — cấu hình đúng là phòng tuyến đầu
> - OWASP Kubernetes Top 10 = checklist rà trước ngày thi: nhận diện rủi ro nào ứng với mục nào trong curriculum

*(Transcript giới thiệu bài là "Lesson 3 Kubernetes Security Foundation" — videointro
đánh số theo lesson của khóa học, khác chuỗi đánh số theo video trong repo; file này là
Bài 4.)*

*(Transcript phiên âm "kube-admin", "kube control", "Seleum", "cryo", "etc Kubernetes
PKI", "Dragon" — chuẩn hóa thành kubeadm, kubectl, Cilium, CRI-O, `/etc/kubernetes/pki`,
OWASP Threat Dragon. Transcript gán việc xác định node cho pod cho kube-controller-manager —
chuẩn hóa: chọn node là việc của kube-scheduler, controller-manager đảm bảo desired state.
Ở Phần 7: "inser", "Argo CD workflo", "Kensing", "postgres SQL Server", "Kiss a Dog" —
chuẩn hóa thành Intezer (xác minh qua tìm kiếm: nghiên cứu 07/2021 về Argo Workflows
expos), Argo Workflows (video gọi lẫn Argo CD/Argo Workflows), Kinsing, PostgreSQL,
Kiss-a-Dog.)*
