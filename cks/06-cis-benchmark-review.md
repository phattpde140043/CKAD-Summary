# Bài 6 — CIS Benchmark Review of Kubernetes Components

Bài học dùng **CIS Benchmark** làm khung chuẩn để rà soát và củng cố cấu hình bảo mật
của các Kubernetes component — etcd, kubelet, kube-dns, kube-apiserver. Giới thiệu các
công cụ scan compliance (CIS-CAT Pro, Kubescape, **kube-bench**), cài đặt kube-bench
trên lab Vagrant rồi chạy kiểm tra, đọc kết quả FAIL và remediate bằng cách sửa manifest
kube-apiserver.

**Mục tiêu bài học:**

- Hiểu CIS Benchmark là gì và vì sao nó là khung chuẩn (standardized framework) để harden
  cấu hình Kubernetes
- Nắm các lựa chọn công cụ scan: CIS-CAT Pro, Kubescape, kube-bench
- Cài đặt kube-bench natively trên node của cluster Vagrant
- Chạy compliance check, đọc output, remediate một check FAIL và xác nhận PASS

## Phần 1 — CIS Benchmark và các công cụ scan

### Center for Internet Security (CIS)

- Tổ chức **phi lợi nhuận** công bố các good practices **community-sourced** cho việc
  triển khai ứng dụng và infrastructure một cách bảo mật
- Đã trở thành "benchmark" de-facto — tổ chức deploy ứng dụng và **test against it**
- Offering chính: **benchmark series** — đánh giá trọn vẹn security posture và đưa ra
  **remediation opportunities** cho các lỗ hổng đang tồn tại
- Phạm vi không chỉ Kubernetes: có benchmark cho các giải pháp K8s thương mại lớn
  (Red Hat **OpenShift**, các cloud provider), cho mọi **operating system** và các
  infrastructure component
- Tra cứu tại **cissecurity.org**

### Tự động hóa việc scan

Kiểm tra tay theo benchmark là không thực tế — cần **automated scanning**:

| Công cụ | Giá | Nguồn đánh giá | Ghi chú |
|---|---|---|---|
| **CIS-CAT Pro** | Trả phí (thành viên CIS Secure Suite) | Toàn bộ benchmark CIS | Scan tự động mọi OS/component CIS hỗ trợ |
| **Kubescape** | Free | CIS + NSA/CISA + MITRE ATT&CK | Đánh giá cả 3 framework trong một tool |
| **kube-bench** | Free | **CIS benchmark** (nguồn chính) | CLI tool của **Aqua Security**; hoạt động giống Kubescape nhưng tập trung hẳn vào CIS |

## Phần 2 — Demo: cài kube-bench trên cluster Vagrant

- Cài trong **lab Vagrant** *(xây ở Bài 2)* vì truy cập trực tiếp vào VM để load package
- Cách khác: triển khai như một **Job** chạy trong cluster *(bổ sung ngoài video:*
  `kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml`*)*
- **Native install trên node** nhanh và dễ nhất — nhiều khả năng là cách sẽ gặp trên
  kỳ thi CKS

### Các bước cài

```bash
vagrant status              # control-plane + node đều running
vagrant ssh control-plane   # SSH vào VM Ubuntu
```

- Vào trang docs kube-bench của Aqua Security; site có thể hiển thị phiên bản cũ
  (0.6.15) — vào **GitHub releases** lấy bản mới nhất (demo dùng **0.7.3**)
- **Mac Apple Silicon (ARM64)**: đổi URL download từ amd64 sang **arm64** — bản native
  cho performance tốt nhất so với chạy container Intel qua lớp virtualization

```bash
wget <URL release GitHub — gói .deb arm64>
sudo dpkg -i kube-bench_0.7.3_linux_arm64.deb
kube-bench version          # 0.7.3 — sẵn sàng benchmark
```

## Phần 3 — Demo: chạy compliance check và remediate

```bash
sudo kube-bench
```

- Phải chạy bằng **sudo** (tool cần đọc file cấu hình hệ thống)
- Chạy rất nhanh: đứng trên **control plane node** nên truy cập được toàn bộ file,
  manifest, component của cluster — **full visibility** cho các check
- Đọc từ trên đỉnh output: **control plane checks** ở đầu; mỗi check có ID, mô tả,
  trạng thái **PASS/FAIL** kèm hướng dẫn remediation

### Remediate check 1.2.16 — profiling argument

1. Check **1.2.16 — "Ensure that the profiling argument is set to false"**: **FAIL**
2. Xem remediation: sửa manifest kube-apiserver, thêm argument theo hướng dẫn
3. **Backup manifest trước khi sửa** (khuyến cáo mạnh của tác giả), rồi thêm
   `--profiling=false`:

```bash
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml{,.bak}
sudo nano /etc/kubernetes/manifests/kube-apiserver.yaml   # thêm --profiling=false
```

4. Kubernetes phát hiện thay đổi manifest qua **periodic poll** rồi mới restart
   static pod → hiệu lực **không tức thời**
5. Chạy lại `sudo kube-bench` — lần đầu có thể vẫn FAIL (pod chưa kịp restart), chạy
   tiếp: **1.2.16 PASS** ✓

### Kinh nghiệm cho kỳ thi

- Kịch bản thi: chạy kube-bench → xác định check cần thay đổi → sửa manifest → chạy
   lại để confirm PASS
- **Luôn backup manifest** trước khi sửa: chỉ cần một lỗi nhỏ mà không nhớ cấu hình
   gốc là phải recreate cả file — không ai muốn ở tình huống đó
- Lệnh kube-bench khá straightforward — tham khảo thêm docs nếu cần

> **Ghi nhớ thi CKS**:
> - `sudo kube-bench` chạy trực tiếp trên node; cài bằng gói `.deb`/`.rpm` từ GitHub releases (chú ý đúng arch arm64/amd64)
> - Remediation đa số là sửa static pod manifest tại `/etc/kubernetes/manifests/<component>.yaml`
> - Sau khi sửa manifest: kubelet poll định kỳ mới restart static pod → đợi rồi chạy lại kube-bench để confirm
> - Backup manifest (`cp file file.bak`) trước khi sửa — mọi lần
> - kube-bench (Aqua Security) = CIS benchmark; Kubescape = CIS + NSA/CISA + MITRE ATT&CK; CIS-CAT Pro = bản trả phí của CIS
> - Không có SSH vào node? Chạy kube-bench như Job trong cluster

*(Transcript giới thiệu bài là "Lesson 5 CIS Benchmark Review of Kubernetes
Components" — đánh số theo lesson của khóa học; trong chuỗi file của repo đây là
Bài 6.)*

*(Chuẩn hóa phiên âm transcript: "kubbench" → kube-bench, "KubeScape" → Kubescape,
"CIS Cat Pro" → CIS-CAT Pro, "kube-api-server" → kube-apiserver, "etsy kubernetes
manifest" → `/etc/kubernetes/manifests`, "version 6.15" → 0.6.15. Lệnh backup trong
demo được viết tắt bằng brace expansion `{,.bak}` — tương đương copy thủ công mà tác
giả khuyến cáo.)*
