# Bài 3 — Testing and Maintaining Your Lab

Tiếp nối Bài 2: lab đã dựng xong, giờ khai thác **Minikube** để có cluster nhanh nhất phục vụ học,
kiểm thử cluster **trước khi** bắt tay vào ôn (Cilium, Hubble, connectivity test, workload mẫu),
và duy trì môi trường giữa các phiên học — pause/halt/snapshot để không mất công dựng lại
hay trả tiền cloud vô ích.

**Mục tiêu bài học:**

- Dựng cluster nhanh bằng Minikube (driver Docker) và chỉ định đúng version K8s của đề thi
- Bật add-ons (ingress, DNS) và cài **Cilium** + **Hubble** để quan sát network flow
- Chạy **connectivity test** và workload mẫu (NGINX + NodePort + tunnel `minikube service`)
- Duy trì lab giữa các phiên: `minikube pause`/`unpause`, `vagrant halt`, VM snapshot
- Theo dõi version theo curriculum và nâng cấp lab khi đề đổi version

## Phần 1 — Minikube: cluster nhanh nhất để học

- Script dựng sẵn như `vagrant up` *(nhắc lại Bài 2 Phần 7)* đã đơn giản; Minikube còn nhanh hơn
  cho việc học — khởi động với cấu hình mặc định là có cluster
- Cần **internet connection** để launch (download components lần đầu) — offline (vd trên máy bay)
  không ổn, trừ khi tải sẵn toàn bộ images *(nhắc lại Bài 2 Phần 5)*
- Trên Mac, tác giả dùng driver **Docker** qua **Docker Desktop** (bản trả phí); thay thế bằng
  VirtualBox hoặc driver khác tùy nền tảng

### Demo 1 — Khởi động và kiểm tra

```bash
minikube start --kubernetes-version=1.29.4
```

- **1.29.4** là version trong đề tại thời điểm quay video; Minikube cũng hỗ trợ 1.30 — bleeding
  edge nhưng chưa vào đề *(nhắc lại Bài 1 Phần 12: đề trễ hơn bản mới nhất)*
- Quá trình start: cài Minikube vào môi trường Docker, download các components, sinh keys và
  triển khai — tạo 2 Docker containers với CPU count 2 cho control plane và node

```bash
minikube status   # control plane + node đang chạy
minikube ip       # IP của cluster — laptop truy cập trực tiếp (vd dashboard)
```

- Minikube để học/test **trên laptop** — không dùng để nhận kết nối từ bên ngoài vào

## Phần 2 — Add-ons: ingress và DNS

- Bật add-on chỉ cần một lệnh *(nhắc lại Bài 2 Phần 5)*:

```bash
minikube addons enable ingress      # nhận kết nối inbound vào cluster
minikube addons enable ingress-dns  # gắn DNS cho các ingress đã tạo
minikube addons list                # liệt kê toàn bộ add-ons + trạng thái bật/tắt
```

- Add-ons đáng chú ý trong danh sách: **gVisor** (sandboxed container runtime — liên quan CKS),
  NVIDIA GPU device plugin (cho AI workloads)...
- Đây là lý do Minikube tiện để học: thành phần vốn phải tự deploy thủ công thì bật bằng 1 lệnh

## Phần 3 — Cilium và Hubble

- Minikube mặc định **chưa có Cilium** *(khác lab Vagrant ở Bài 2)* → cài bằng cilium CLI:

```bash
cilium install
cilium status --wait   # giữ nguyên cửa sổ, chờ đến khi cluster healthy
```

- **Hubble** — thành phần đi kèm Cilium: nhìn thấy **flows** — thông tin và dữ liệu trao đổi
  giữa các pod; toàn bộ network communication được địa chỉ hóa và trực quan hóa

```bash
cilium hubble enable          # deploy Hubble + Hubble Relay
cilium status                 # Hubble Relay đã up and running
cilium hubble port-forward &  # mở đường truy cập từ CLI, chạy nền bằng &
hubble status                 # đã kết nối, nhận thông tin trả về
```

- Kết nối xong có thể xem flows đang diễn ra (lệnh `hubble observe`)
- Cilium chạy trên **eBPF** — nền tảng cũng cấp capability cho Falco *(nhắc lại Bài 1 Phần 10)*;
  Cilium sẽ ngày càng xuất hiện nhiều hơn khi trưởng thành

## Phần 4 — Cilium connectivity test

```bash
cilium connectivity test
```

- Chạy **full battery of tests**: nhiều test cases về kết nối + thiết lập policy và ép thi hành
  rules — khá extensive, mất thời gian
- Kết quả trong demo: vài **encryption tests** fail do cách cấu hình hiện tại của lab; mọi thứ
  khác hoạt động đúng

## Phần 5 — Triển khai workload thử nghiệm

### Demo 2 — NGINX deployment + expose NodePort

```bash
kubectl apply -f <file-deployment>.yaml   # deployment chạy 2 pod NGINX (namespace default)
kubectl get pods -A                       # thấy 2 pod NGINX đang Running
kubectl expose deployment nginx-deployment --port=80 --type=NodePort
kubectl get svc                           # service đã có, type NodePort
```

- **NodePort**: service nhận địa chỉ của một trong các node — traffic vào node là tới pod

### Demo 3 — Tunnel từ laptop vào service

```bash
minikube service list               # các service đang chạy trên cluster
minikube service nginx-deployment   # mở tunnel, trả về URL dạng http://localhost:<port>
curl http://localhost:<port>        # trả về trang mặc định NGINX — service hoạt động
```

- Trong demo: URL `localhost:57268`, `curl` từ terminal khác trả về trang NGINX — xác nhận toàn
  chuỗi hoạt động; có thể thay tunnel bằng ingress (đã bật ở Phần 2)
- Dừng tunnel xong → có môi trường Kubernetes hoàn chỉnh, bắt đầu học

## Phần 6 — Nguyên tắc: test trước khi học

- Kiểm chứng này áp dụng cho **mọi platform** đã dựng — cloud, Vagrant hay Minikube
- Cluster hỏng ngay đầu phiên học → thời gian tiêu tốn vào **đuổi bug** thay vì học — rabbit hole
  làm sai lệch mục tiêu buổi học
- Làm một lần chắc chắn; sau đó **test lại mỗi khi thay đổi cấu hình môi trường** — tránh đuổi
  theo "vấn đề" không có thật do môi trường gây ra

## Phần 7 — Duy trì lab giữa các phiên & tiết kiệm chi phí

| Môi trường | Cách duy trì |
|---|---|
| Cloud | **Tắt/halt sau mỗi phiên học** — "meter is running", không để chạy qua đêm *(nhắc lại Bài 2 Phần 10)* |
| Simulator (killer.sh, Killer Coda) | Không lưu được work-in-progress → **copy/paste YAML + commands vào VS Code** để lưu lại và tái tạo *(nhắc lại Bài 2 Phần 8)* |
| Vagrant | `vagrant halt` cuối phiên — tắt VM có lưu trạng thái, `vagrant up` khi quay lại *(nhắc lại Bài 2 Phần 7)* |
| VM tự dựng "the hard way" | **VM snapshots** giữa các mốc/version — hệ thống ổn định, thay đổi xong revert được |
| Minikube | `minikube pause` / `minikube unpause` — tạm dừng, dồn tài nguyên sang một bên, quay lại sau |

```bash
minikube pause     # pause môi trường hiện tại
minikube unpause   # quay lại môi trường như cũ
```

- Lưu work ra VS Code còn giúp **nắm chắc nguyên lý** khi tự tái tạo ngoài simulator

## Phần 8 — Quản lý phiên bản theo curriculum

- Luôn ra **curriculum** đối chiếu version K8s đang dùng với version trong đề
  *(nhắc lại Bài 1 Phần 3 và Phần 12)*
- Khi nâng version: phần lớn mọi thứ giống hệt; rủi ro nằm ở **late-breaking features** và
  **deprecation của một số APIs** — API mới được thêm hoặc bị bỏ có thể làm hỏng cấu hình cũ
- Với các tool này, nâng cấp dễ: **đổi số version** đang dùng + update components (Minikube là
  ví dụ) → upgrade gần như liền mạch

> **Ghi nhớ thi CKS**:
> - Test cluster trước khi học: `minikube status` + connectivity test + workload mẫu — đừng đuổi bug trên môi trường hỏng
> - Simulator không lưu trạng thái — copy/paste YAML + commands vào VS Code ngay khi làm
> - Mỗi môi trường có cách pause riêng: `minikube pause`/`unpause`, `vagrant halt`, VM snapshot; cloud phải tắt sau phiên — meter chạy liên tục
> - Đề dùng version trễ hơn bản mới nhất — đối chiếu curriculum; nâng lab thì chú ý API deprecated

*(Tên bài đặt theo nội dung transcript — transcript không nêu tiêu đề video.)*

*(Transcript phiên âm "Celium", "Minikube services NGINX deployment", "add-ons enable ingress
DNS" — chuẩn hóa thành Cilium, `minikube service nginx-deployment`, và hai lệnh
`minikube addons enable ingress` + `minikube addons enable ingress-dns`: mỗi lệnh chỉ nhận một
ADDON_NAME theo tài liệu Minikube.)*
