# CKS Summary — Certified Kubernetes Security Specialist

Notes ôn tập cho kỳ thi Certified Kubernetes Security Specialist (CKS) — hướng đi
tiếp theo sau CKAD/CKA. Điều kiện thi: **đã đỗ CKA** (xem Bài 1).

## Bài học

- [Bài 1 — Getting CKS Certified](01-getting-cks-certified.md): lộ trình chứng chỉ Kubernetes, điều kiện tiên quyết, miền kiến thức & trọng số, thông tin & quy định kỳ thi, lab + killer.sh + tài liệu được mở trong phòng thi, core skills & kỹ thuật tăng tốc làm bài, chiến lược luyện tập & lịch trình ôn
- [Bài 2 — Building Your K8s Home Lab](02-building-your-k8s-home-lab.md): lựa chọn local/cloud & free tier, yêu cầu lab chuẩn đề thi (2 VM), Minikube + add-ons, kubeadm, Vagrant, Killer Coda, demo lab local (Vagrant) + demo cluster Google Cloud (kops)
- [Bài 3 — Testing and Maintaining Your Lab](03-testing-and-maintaining-your-lab.md): Minikube demo (start/status/ip, add-ons ingress + DNS), Cilium + Hubble + connectivity test, workload NGINX + NodePort + `minikube service`, nguyên tắc test trước khi học, duy trì lab (pause/halt/snapshot) & quản lý version theo curriculum
- [Bài 4 — Kubernetes Security Foundation](04-kubernetes-security-foundation.md): từ monolith sang cloud-native & bề mặt tấn công, mô hình 4 C's, kiến trúc K8s + luồng tạo pod, PKI `/etc/kubernetes/pki`, threat modeling STRIDE, sự cố hack thật (Argo Workflows, Kiss-a-Dog, Kinsing...) & OWASP Kubernetes Top 10
- [Bài 5 — Network Security Policies](05-network-security-policies.md): traffic trong cluster (pod/Service/namespace, kube-proxy), CNI & các plugin (Calico, Cilium, Flannel), service mesh, good practices, NetworkPolicy (default deny, additive), workload segmentation + demo phân segment ứng dụng 3 tầng (NGINX/Flask/PostgreSQL) kiểm chứng bằng Hubble, công cụ Cyclonus & Network Policy Editor
- [Bài 6 — CIS Benchmark Review](06-cis-benchmark-review.md): CIS Benchmark & các công cụ scan (CIS-CAT Pro, Kubescape, kube-bench), cài kube-bench trên lab Vagrant, chạy compliance check và remediate check FAIL bằng cách sửa manifest kube-apiserver
- [Bài 7 — Protect Node Metadata and Endpoints](07-protect-node-metadata-and-endpoints.md): vai trò kubelet, các port nhạy cảm (6443/2379/10250/10255...) & firewall host/cloud, rủi ro lộ metadata + SSRF cloud metadata, NetworkPolicy chặn 169.254.169.254, demo recon kubelet API bằng curl, hardening kubelet (anonymous/webhook/readOnlyPort/rotateCertificates) + checklist kiểm chứng kubelet & kube-apiserver
- [Bài 8 — Properly Setting Up Ingress with TLS](08-setting-up-ingress-with-tls.md): 4 phương thức truy cập ứng dụng (ClusterIP, NodePort, LoadBalancer, Ingress), tạo Ingress object với host/path routing, TLS secret từ OpenSSL (CN + SAN), fan-out Ingress, kiểm thử `curl -k`/`-v` và troubleshoot (logs, Events, 308 redirect, `openssl s_client`, RBAC)
- [Bài 9 — Kubernetes Dashboard Security](09-kubernetes-dashboard-security.md): kiến trúc dashboard (Angular frontend, Go backend, Kong API gateway) & luồng request, cài metrics-server + dashboard bằng Helm (values cho lab cert tự ký), truy cập qua `port-forward` — không NodePort (Tesla 2018), RBAC cho dashboard: ServiceAccount + ClusterRoleBinding `admin-user` + `kubectl create token`, thu hẹp xuống read-only (Role get/list/watch + RoleBinding) và kiểm chứng lỗi forbidden
- [Bài 10 — Verifying Platform Binaries Before Deployment](10-verifying-platform-binaries.md): vì sao verify platform binary (rủi ro supply chain: malware/backdoor, cluster takeover, lộ secrets, crypto-mining), cơ chế hash SHA-256 (one-way, avalanche), nguồn tải chính thức (trang Download Kubernetes, dl.k8s.io theo cấu trúc version/os/arch, downloadkubernetes.com cho bản cũ) kèm bộ file `.sha256`/`.sig`/`.cert`, demo verify checksum kube-apiserver bằng `sha256sum --check`, verify chữ ký `cosign verify-blob` (certificate-identity/oidc-issuer), script `download_k8s.sh` tự động hóa tải + verify
- [Bài 11 — Restrict Access to Kubernetes API](11-restrict-access-to-kubernetes-api.md): cấu trúc API endpoint (group/version/namespace/resource) & REST verbs, ba lớp kiểm soát truy cập Authentication → Authorization → Admission Controllers (phương thức authn, authorization mode, admission controller), harden kube-apiserver manifest (secure port 6443, TLS cert/key, etcd TLS, `bind-address` vs `advertise-address`, `Node,RBAC`), TLS min version + cipher suites (kể cả kubelet/etcd), rate limiting `--max-requests-inflight` & API Priority and Fairness (FlowSchema + PriorityLevelConfiguration), demo kiểm chứng `openssl s_client` / `curl -k` 403 anonymous / tự tạo priority queue test reject
- [Bài 12 — Role Based Access Controls](12-role-based-access-controls.md): mô hình RBAC (subject–resource–operation) & phân đoạn namespace, good practices (least privilege, tránh wildcard/cluster-admin/`system:masters`), tạo user an toàn bằng X.509 certificate qua object `CertificateSigningRequest` + nạp kubeconfig, Role/ClusterRole + các binding (4 kết hợp), demo gán developer role & limited cluster admin kèm role aggregation (label + `aggregationRule`), kiểm chứng & troubleshoot bằng `describe`, `auth can-i --list`, `--show-labels`, grep bindings
- [Bài 13 — Protecting Service Accounts](13-protecting-service-accounts.md): service account như identity cho workload (default SA mỗi namespace, không dùng cho user), demo tạo SA + Role/RoleBinding least privilege & test `--as=system:serviceaccount:<ns>:<sa>`, vô hiệu hóa auto-mount token ở mức pod/service account (`automountServiceAccountToken: false`, patch default SA), kiểm chứng bảo mật SA (`can-i --list`, secrets, impersonation) & TokenRequest API từ K8s 1.24
- [Bài 14 — Upgrade Kubernetes to Avoid Vulnerabilities](14-upgrade-kubernetes-to-avoid-vulnerabilities.md): vì sao upgrade thường xuyên (vulnerability core, deprecated APIs, cloud/community support), phiên bản `major.minor.patch`, version skew policy (kube-apiserver trước & cao nhất, kubelet ≤ 2 minor chậm hơn, kubectl ±1), checklist kế hoạch (backup etcd/kubeconfig, drain, rollback), các phương pháp (manual, kubeadm, blue-green, canary, Terraform/Ansible, cloud provider) & demo upgrade cluster 1.29.7 → 1.30.3 bằng kubeadm (repo pkgs.k8s.io, nâng kubeadm trước, `upgrade plan`/`apply`/`node`, drain/uncordon, giữ kubelet config khi apt hỏi)
- [Bài 15 — Minimizing Host Operating System Footprint](15-minimizing-host-os-footprint.md): vì sao thu nhỏ attack surface của host OS (root bị chiếm = mất cluster) & các mối đe dọa tầng host, audit CIS Ubuntu bằng Ubuntu Pro/USG (report HTML), gỡ service & package không cần (`systemctl stop/disable`, `apt purge/autoremove`, demo gỡ inetd/telnetd), log hệ thống bằng rsyslog (rule bắt SSH login fail) & auditd (`auditctl`, `ausearch`), harden SSH (tắt password auth, cấm root, `AllowUsers`/`Match Address`, cipher mạnh, fail2ban, keepalive timeout)
- [Bài 16 — Kernel Hardening](16-kernel-hardening.md): vì sao kernel là mục tiêu nghiêm trọng nhất (runC 2019, Docker/containerd 2016, TCP SACK 2019) & cơ chế syscall user↔kernel space, chặn syscall bằng seccomp (pod không seccomp vs RuntimeDefault, custom profile Localhost trong `/var/lib/kubelet/seccomp`, kubelet `seccompDefault`), AppArmor MAC cho tài nguyên (profile deny-write-temp, `apparmor_parser`, enforcing/complain, `appArmorProfile` trong securityContext), kiểm chứng bằng `crictl inspect`, log (`grep apparmor` syslog, `SCMP_ACT_LOG` + `ausearch`) & tool amicontained
- [Bài 17 — Use Least Privilege Identity and Access Management](17-least-privilege-iam.md): nguyên tắc least privilege (giảm attack surface, chứa đựng breach, compliance), host-based IAM trên node (rà `/etc/passwd`, `/etc/group`, `adduser`/`groupadd`/`usermod -aG`, chmod/chown `/etc/kubernetes` + PKI), hạn chế đặc quyền (sudoers drop-in NOPASSWD từng lệnh, SSH drop-in `AllowGroups` + cấm root/password, rbash + thu hẹp PATH), ACL `setfacl`, auditd rule theo dõi `/etc/kubernetes` & kubelet (`ausearch -k`), cloud IAM (role/policy, webhook map về service account, token rotation, MFA, NetworkPolicy + cloud firewall)

## Tiến độ

- [x] Bài 1 — Getting CKS Certified
- [x] Bài 2 — Building Your K8s Home Lab
- [x] Bài 3 — Testing and Maintaining Your Lab
- [x] Bài 4 — Kubernetes Security Foundation
- [x] Bài 5 — Network Security Policies
- [x] Bài 6 — CIS Benchmark Review
- [x] Bài 7 — Protect Node Metadata and Endpoints
- [x] Bài 8 — Properly Setting Up Ingress with TLS
- [x] Bài 9 — Kubernetes Dashboard Security
- [x] Bài 10 — Verifying Platform Binaries Before Deployment
- [x] Bài 11 — Restrict Access to Kubernetes API
- [x] Bài 12 — Role Based Access Controls
- [x] Bài 13 — Protecting Service Accounts
- [x] Bài 14 — Upgrade Kubernetes to Avoid Vulnerabilities
- [x] Bài 15 — Minimizing Host Operating System Footprint
- [x] Bài 16 — Kernel Hardening
- [x] Bài 17 — Use Least Privilege Identity and Access Management

Nguồn: [CNCF curriculum CKS](https://github.com/cncf/curriculum/tree/master/cks) —
xác nhận 2026-11-21 (curriculum hiện hành: v1.34).
