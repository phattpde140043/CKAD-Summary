# Bài 16 — Kernel Hardening

Bài học thuộc domain **System Hardening** trong curriculum CKS — mục "Kernel hardening".
Kernel là lõi của hệ điều hành: cầu nối giữa hardware và phần mềm, đồng thời là **ranh
giới bảo mật nền tảng** cho container — mọi container trong cluster đều gọi thẳng vào
kernel của host. Attacker chiếm được kernel là có toàn quyền hệ thống, nên đây là tầng
phải harden "sâu nhất" của hạ tầng Kubernetes. Nội dung: các mối đe dọa tầng kernel,
cơ chế **syscall** (cửa ngõ vào kernel), hai lớp phòng thủ **seccomp** (lọc syscall) và
**AppArmor** (MAC cho tài nguyên), cuối cùng là cách **test và kiểm chứng** kernel
security đang hoạt động đúng.

**Mục tiêu bài học:**

- Nhận diện kernel threats: vì sao nghiêm trọng nhất, kèm các lỗ hổng thật (runC 2019, Docker/containerd 2016, TCP 2019)
- Hiểu cơ chế syscall — interface giữa user space và kernel space mà container dùng để chạm tới host kernel
- Cấu hình **seccomp** cho pod: `RuntimeDefault`, custom profile kiểu `Localhost`, và bật seccomp mặc định cho kubelet
- Cấu hình **AppArmor**: profile, enforcing vs complain mode, áp vào pod qua securityContext
- Kiểm thử & kiểm chứng: `crictl inspect`, đọc log AppArmor (syslog) và seccomp (`SCMP_ACT_LOG` + `ausearch`), tool `amicontained`

## Phần 1 — Mối đe dọa tầng kernel

- Kernel = core của OS, **bridge giữa hardware và software** — kết nối mọi application
  và service chạy trên host
- Là foundational layer — security boundary cho container và các công nghệ bên dưới,
  nên phải lock down
- Attacker compromise kernel ⇒ **full access & control toàn hệ thống**
- Kernel-level threats thường **nghiêm trọng nhất** — mỗi kernel vulnerability đòi hỏi
  cộng đồng upgrade/patch hệ thống *(nhắc lại Bài 14)*, nên cần cơ chế nhận diện sớm và
  kế hoạch remediate ngay khi biết tin

Một số lỗ hổng thật cho thấy phạm vi của vấn đề:

| Năm | Lỗ hổng | Tác động |
|---|---|---|
| 2019 | **runC** (CVE-2019-5736) — component chạy container runtime, dùng chung cho Docker & Kubernetes | Thoát khỏi container và **ghi đè binary runC trên host** — binary này chạy quyền root ⇒ root-level access & execution trên host |
| 2016 | **Docker/containerd** | Process độc hại trong container **leo thang đặc quyền**, khai thác các syscall của Linux kernel để **break out** container, truy cập trọn host OS |
| 2019 | **Linux TCP stack** (SACK — CVE-2019-11477) | Gửi TCP request malformed ⇒ **remote DoS**, đánh sập hệ thống hàng loạt |

Hai công cụ phòng thủ chính của bài:

| | **seccomp** | **AppArmor** |
|---|---|---|
| Là gì | Sandboxing facility của Linux, lọc **syscall** bằng khả năng **Berkeley Packet Filter (BPF)** | Linux kernel module cung cấp **Mandatory Access Control (MAC)** cho application |
| Kiểm soát | Process được gọi syscall nào, gọi tới đâu — syscall không được duyệt thì **block** | Application được tương tác process/tài nguyên gì — theo **profile** |
| Triết lý | Chỉ cho syscall cần cho chức năng; syscall lạ bị fail | Profile mô tả **hành vi bình thường** của app; ngoài profile = bị chặn (**deny-by-default**) |

## Phần 2 — Syscall: cửa ngõ vào kernel

- **Syscall** là interface / programming mechanism giữa **user space** application và
  **kernel space** — có trên practically mọi OS hiện đại
- Hãy coi nó là **abstraction layer**: tách quyền truy cập hardware (CPU, RAM, storage,
  network) ra khỏi ứng dụng, cung cấp một programmatic interface đơn giản để chương
  trình "đặt dịch vụ" từ kernel
- Ví dụ: mở file, tạo process mới, giao tiếp mạng — tất cả đều đi qua syscall
- Luồng hoạt động:
  1. Application gọi syscall (tập lệnh giao tiếp với kernel)
  2. Processor thấy request ⇒ chuyển **user mode → kernel mode**
  3. Kernel thực thi thao tác (ví dụ thiết lập kết nối mạng) rồi trả kết quả về
  4. Processor chuyển lại **user mode** — context switch diễn ra theo nhu cầu truy cập
- Trong Kubernetes: mọi container/pod đều dùng syscalls để tương tác với **host kernel
  của OS** — bản chất container là tách kernel ra, confine và kiểm soát truy cập nó
- Vì vậy **mỗi syscall của container đều có thể monitor và restrict theo policy** —
  build pod có thể thiết lập và theo dõi syscall được dùng. Đây là nền tảng cho seccomp
  và AppArmor ở hai phần sau

## Phần 3 — seccomp

seccomp cho phép **restrict các syscall mà một process được dùng** — kiểm soát hoàn toàn
cách application tương tác với hệ Linux bên dưới; áp dụng được cho từng container/pod
qua cấu hình Kubernetes. Từ Kubernetes 1.27 kubelet còn hỗ trợ chạy với **seccomp
default** (dùng profile RuntimeDefault để bảo vệ cả kubelet) — 1.30 việc cấu hình càng
dễ hơn nữa *(theo video)*.

### Kiểm tra kernel có hỗ trợ seccomp

Kernel Linux hiện đại có sẵn; kiểm tra nhanh cấu hình kernel:

```bash
grep SECCOMP /boot/config-$(uname -r)   # CONFIG_SECCOMP=y, CONFIG_SECCOMP_FILTER=y
```

### Baseline: pod không có seccomp

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-seccomp-pod
spec:
  containers:
  - name: ubuntu
    image: ubuntu:22.04
    command: ["sleep", "3600"]
```

Test bằng lệnh nguy hiểm **`unshare`** — tạo **namespace mới chồng lên namespace hiện
có**, có khả năng map user (map root vào process) ⇒ tiềm năng **leo thang đặc quyền**:

```bash
kubectl exec -it no-seccomp-pod -- unshare --user --map-root-user sh
# thành công — vận hành như root (UID 0) trong namespace ảo, không restrict gì
```

### Pod với RuntimeDefault

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: runtime-default-seccomp-pod
spec:
  containers:
  - name: ubuntu
    image: ubuntu:22.04
    command: ["sleep", "3600"]
    securityContext:
      seccompProfile:
        type: RuntimeDefault        # baseline khá permissive — điểm khởi đầu
```

RuntimeDefault cho phép nhiều syscall tương đối lành tính, chặn một số syscall riêng —
**không có trong danh sách là bị từ chối mặc định**.

Inspect xem profile thật sự áp lên container:

```bash
sudo crictl ps                        # lấy container ID
sudo crictl inspect <containerID>     # xem seccomp profile & danh sách syscall
```

- Profile dạng JSON: `defaultAction` ở đầu là **error** (`SCMP_ACT_ERRNO`) — syscall
  không được liệt kê sẽ fail
- Danh sách cho phép rất dài (permissive), khai báo theo architecture (lab arm64)
- Đáng chú ý: **`unshare` không có trong danh sách**; `clone3` bị chặn riêng ở cuối

Test lại cùng lệnh:

```bash
kubectl exec -it runtime-default-seccomp-pod -- unshare --user --map-root-user sh
# unshare: Operation not permitted — bị chặn, exit code lỗi ⇒ seccomp hoạt động
```

### Custom profile

Tạo `/tmp/custom-seccomp.json` — ví dụ dạng **blocklist** (`defaultAction` cho phép,
chặn riêng vài syscall):

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_ARM64"],
  "syscalls": [
    {
      "names": ["fchmod", "fchmodat"],
      "action": "SCMP_ACT_ERRNO"
    }
  ]
}
```

- Chặn cụ thể `fchmod`/`fchmodat` (đổi permission file), **mọi syscall khác vẫn được
  phép** — kể cả `unshare`! Blocklist chỉ hợp use-case hẹp; khuyến nghị vẫn là dạng
  **allowlist** (default ERRNO, chỉ cho đúng cái cần) như RuntimeDefault

Đưa profile vào thư mục chuẩn của kubelet rồi hỏi pod dùng nó:

```bash
sudo mkdir -p /var/lib/kubelet/seccomp
sudo cp /tmp/custom-seccomp.json /var/lib/kubelet/seccomp/
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-seccomp-pod
spec:
  containers:
  - name: ubuntu
    image: ubuntu:22.04
    command: ["sleep", "3600"]
    securityContext:
      seccompProfile:
        type: Localhost
        localhostProfile: custom-seccomp.json   # đặt trong /var/lib/kubelet/seccomp/
```

Test — lệnh `chmod` trên path gọi syscall fchmod/fchmodat:

```bash
kubectl get pod custom-seccomp-pod       # running — profile áp dụng thành công
kubectl exec custom-seccomp-pod -- chmod 777 /tmp
# chmod: Operation not permitted ⇒ custom profile đang chặn đúng như thiết kế
```

### Bật seccomp mặc định cho kubelet

Thay vì mặc định **không** seccomp, cấu hình kubelet để pod nào cũng tự chạy
RuntimeDefault — sửa file config của kubelet (lab kubeadm: `/var/lib/kubelet/config.yaml`),
thêm ở cuối:

```yaml
seccompDefault: true
```

- Save lại; kubelet thấy config thay đổi sẽ tự restart để áp dụng
- Xóa pod `no-seccomp-pod` cũ rồi tạo lại **nguyên bản không có securityContext** —
  `crictl inspect` xác nhận container giờ chạy RuntimeDefault: tự động hóa bảo mật,
  không cần khai báo trong từng pod

> **Tài liệu thi:** Tutorials → Security → **Restrict Container Syscalls with Seccomp**
> — walkthrough đầy đủ trên môi trường kind, sẵn command/config snippets. Docs được mở
> trong phòng thi ⇒ không cần thuộc lòng YAML, biết đường tới là dùng được.

## Phần 4 — AppArmor

- AppArmor là Linux kernel component (module) — **giới hạn capabilities của application**
  khi tương tác tài nguyên: kiểm soát chặt app làm gì / không làm gì trên host
- Hai mode: **enforcing** (chặn thật sự) và **complain** (chỉ log + cảnh báo — hợp để
  test ban đầu và phát hiện hành vi đáng ngờ); kèm năng lực logging mạnh
- Dùng **Mandatory Access Control** cho process isolation: quyết định file/thư mục nào
  được truy cập...
- Cách bảo vệ:
  - **Profile-based restrictions** — nhiều profile định sẵn; tạo profile mới đơn giản,
    ví dụ chặn app ghi vào một thư mục
  - **Deny-by-default** — chỉ cho những gì profile mô tả, còn lại chặn: posture khuyến
    nghị (cho cái biết là tốt, chặn cái chưa nghĩ tới)
  - **Mitigate exploit** — khi vulnerability đã lộ mà chưa có patch/version mới,
    AppArmor có thể chặn các malicious action mà exploit dựa vào
- Docs: kubernetes.io/docs/tutorials/security/... AppArmor — mở được trong phòng thi

### Demo: cài đặt và quan sát

```bash
sudo apt-get update
sudo apt-get install apparmor apparmor-utils   # apparmor có sẵn; apparmor-utils thì KHÔNG mặc định
sudo systemctl status apparmor                 # active (running), profiles loaded
```

Lệnh quan trọng nhất — liệt kê trạng thái profiles:

```bash
sudo apparmor_status
```

- Hiện: profiles đang load, profiles đang **enforce**, các profile ở complain/unconfined
- Ubuntu cài sẵn nhiều profile; đáng chú ý **cri-containerd.apparmor.profile** — profile
  nảy sinh khi cài package containerd

### Demo: profile chặn ghi vào /tmp

Tạo `/etc/apparmor.d/deny-write-temp`:

```
#include <tunables/global>

profile deny-write-temp flags=(attach_disconnected) {
  #include <abstractions/base>

  file,

  # Chặn mọi thao tác ghi vào /tmp
  deny /tmp/** w,
}
```

Load profile bằng parser — bước then chốt:

```bash
sudo apparmor_parser -r /etc/apparmor.d/deny-write-temp
sudo apparmor_status | grep deny-write-temp    # xác nhận đã load
```

Áp vào pod — cấu trúc rất giống seccomp, cũng nằm trong `securityContext`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: apparmor-demo
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "echo hello > /tmp/test && cat /tmp/test; sleep 3600"]
    securityContext:
      appArmorProfile:
        type: Localhost
        localhostProfile: deny-write-temp
```

- Muốn **đeo cả seccomp lẫn AppArmor** thì khai báo cả `seccompProfile` và
  `appArmorProfile` trong cùng securityContext
- Cluster cũ không có field `appArmorProfile` thì dùng annotation
  `container.apparmor.security.beta.kubernetes.io/<tên-container>: localhost/deny-write-temp`
  *(bổ sung từ docs Kubernetes)*

Kiểm chứng:

```bash
kubectl get pod apparmor-demo        # running
kubectl logs apparmor-demo
# can't create /tmp/test: Permission denied ⇒ profile chặn ghi /tmp hoạt động đúng
```

Phân vai với seccomp: **seccomp = syscall, AppArmor = resources/applications** (có chồng
lấn nhẹ ở phần syscall AppArmor tự chặn, nhưng trọng tâm khác nhau).

## Phần 5 — Kiểm thử và kiểm chứng kernel security

Dựng lại bộ test (các bước quen từ Phần 3–4): xác nhận AppArmor bật (`apparmor_status`),
load `deny-write-temp`, đặt custom seccomp profile vào `/var/lib/kubelet/seccomp/`. Tạo
pod busybox **đeo cả hai**:

```yaml
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    securityContext:
      seccompProfile:
        type: Localhost
        localhostProfile: custom-seccomp.json
      appArmorProfile:
        type: Localhost
        localhostProfile: deny-write-temp
```

- `kubectl describe pod` **thấy được** appArmorProfile trong cấu hình — seccomp thì
  không hiện ở đây, phải inspect trên container:

```bash
sudo crictl ps                         # lấy container ID
sudo crictl inspect <containerID>      # thấy cả seccomp profile lẫn apparmor profile
```

Test song song hai lớp:

```bash
kubectl exec <pod> -- chmod 777 /tmp                  # bị chặn bởi seccomp (syscall)
kubectl exec <pod> -- sh -c 'echo hi > /tmp/test'     # bị chặn bởi AppArmor (resource)
```

### Xem quyết định của AppArmor

```bash
grep apparmor /var/log/syslog
# dòng apparmor="DENIED" operation=... cho từng thao tác mkdir/write bị chặn trong pod
```

### Bật log cho seccomp

Mặc định seccomp chỉ chặn, không log — phải đổi action trong profile: chỗ
`SCMP_ACT_ERRNO` đổi thành **`SCMP_ACT_LOG`** để syscall được ghi vào audit log (chế độ
dùng khi troubleshoot/kiểm chứng policy). Recreate pod rồi truy vấn bằng công cụ audit
đã gặp ở Bài 15:

```bash
sudo ausearch -m seccomp      # thấy các seccomp decision: syscall nào bị chặn, chi tiết
```

> Trong production không nên để logging này bật thường trực — tốn tài nguyên; chỉ bật
> khi cần troubleshoot.

### Tool amicontained

Tool ngoài (container công khai) inspect từ **bên trong** container: seccomp mode,
AppArmor profile, capabilities:

```bash
kubectl run amicontained --image=r.j3ss.co/amicontained --restart=Never
kubectl logs amicontained
```

- Output cho thấy: seccomp đang filtering hay disabled, apparmor profile nào đang áp
  (mặc định là profile cri-containerd của containerd), danh sách capabilities
- Image chỉ có **amd64** (không có bản arm) — chạy trên máy x86
- Chạy đeo cả hai profile lần đầu bị lỗi permission denied ⇒ chuyển profile sang
  **complain mode** để tool chạy được:

```bash
sudo aa-complain /etc/apparmor.d/deny-write-temp
sudo apparmor_status              # deny-write-temp giờ ở complain — log nhưng không chặn
```

- Xóa pod, chạy lại với cả hai profile ⇒ amicontained hoàn tất: apparmor profile đang
  complain, seccomp đang filter, capabilities liệt kê rõ
- **Không có sẵn trong phòng thi** — nhưng rất tốt để test policy trong lab khi chỉnh
  sửa cấu hình

> **Ghi nhớ thi CKS**:
> - seccomp trong pod: `securityContext.seccompProfile.type: RuntimeDefault|Localhost`;
>   `Localhost` kèm `localhostProfile` — profile JSON phải đặt trong
>   `/var/lib/kubelet/seccomp/`, chỉ cần nêu tên file
> - Custom profile JSON: `defaultAction` + `architectures` + `syscalls[].names/action`;
>   `SCMP_ACT_ALLOW` cho phép, `SCMP_ACT_ERRNO` chặn — khuyến nghị allowlist (default
>   chặn), blocklist dễ sót syscall nguy hiểm
> - Bật mặc định: `seccompDefault: true` trong `/var/lib/kubelet/config.yaml` — kubelet
>   tự restart, pod mới tự chạy RuntimeDefault
> - AppArmor: profile trong `/etc/apparmor.d/`, load bằng `apparmor_parser -r`, xem bằng
>   `apparmor_status`; đổi mode bằng `aa-complain` / `aa-enforce`
> - Áp AppArmor vào pod: `securityContext.appArmorProfile` (`type: Localhost` +
>   `localhostProfile`); cluster cũ dùng annotation
>   `container.apparmor.security.beta.kubernetes.io/<container>: localhost/<profile>`
> - Kiểm chứng: `crictl ps` + `crictl inspect <id>` thấy cả seccomp lẫn apparmor;
>   `kubectl describe pod` chỉ thấy apparmor
> - Log: AppArmor → `grep apparmor /var/log/syslog`; seccomp → đổi `SCMP_ACT_LOG` rồi
>   `ausearch -m seccomp` (cần auditd — Bài 15)
> - Docs mở trong thi: Tutorials → Security → seccomp & AppArmor — lấy sẵn YAML/command
> - Phân vai: seccomp chặn **syscall**, AppArmor chặn **truy cập tài nguyên** (MAC)

*(Chuẩn hóa phiên âm transcript: "apparmr" → AppArmor, "run C" → runC, "SecComp/setcomp"
→ seccomp, "CRE CTL/Cree CTL" → crictl, "fchange mod/fchangemodat" → fchmod/fchmodat,
"au search/audit search" → ausearch, "deny-at-write-temp" → deny-write-temp,
"amicontain" → amicontained, "etsy apparmor.d" → /etc/apparmor.d. Lệnh kiểm tra kernel
(`grep SECCOMP /boot/config-...`), nội dung custom-seccomp.json, profile
deny-write-temp, pod YAML và image amicontained (`r.j3ss.co/amicontained`) được viết lại
chuẩn hóa từ mô tả trong video; số CVE (2019-5736, 2019-11477) bổ sung từ nghiên cứu
ngoài video.)*

*(Transcript giới thiệu bài là "Lesson 16 Kernel Hardening" — đánh số theo lesson của
khóa học; loạt tóm tắt nhảy từ Lesson 14 (Bài 15) thẳng tới Lesson 16, nên bài này được
đánh nối tiếp chuỗi file của repo: Bài 16. Nếu sau này bổ sung Lesson 15, chèn sau thành
Bài 17.)*
