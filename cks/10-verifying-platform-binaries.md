# Bài 10 — Verifying Platform Binaries Before Deployment

Bài học thuộc domain **Cluster Setup** trong curriculum CKS: các binary thành phần của
Kubernetes — kube-apiserver, kubelet, kubectl... — được tải về từ internet trước khi vào
cluster, và đó là một mắt xích **supply chain** cần kiểm soát. Nội dung: vì sao phải
verify binary, cơ chế hash **SHA-256**, nguồn tải chính thức theo đúng version/arch,
verify checksum bằng `sha256sum`, verify chữ ký số bằng **cosign**, và gộp tất cả vào
một bash script.

**Mục tiêu bài học:**

- Hiểu vì sao phải verify platform binary trước khi deploy — và rủi ro nếu bỏ qua
- Nắm cơ chế hash SHA-256: tính one-way, vì sao phát hiện được file hỏng hoặc bị tamper
- Tải binary từ nguồn chính thức theo đúng version/arch, kèm bộ file `.sha256` / `.sig` / `.cert`
- Verify checksum bằng `sha256sum --check` và chữ ký số bằng `cosign verify-blob`
- Tự động hóa toàn bộ quá trình download + verify bằng một script bash

## Phần 1 — Vì sao phải verify binary trước khi deploy

- **Platform binary** là các binary của chính Kubernetes: kube-apiserver,
  kube-controller-manager, kube-scheduler, kubelet, kube-proxy, kubectl — những thành
  phần đã gặp khi đi qua kiến trúc cluster *(nhắc lại Bài 4)*
- Khi dựng mới hoặc nâng cấp cluster, các binary này được **tải về từ internet** rồi đặt
  lên node. Binary chạy với quyền rất cao — kube-apiserver là cửa vào toàn cluster,
  kubelet chạy trên mọi node. Binary bị thay đổi một byte cũng đồng nghĩa trao quyền
  kiểm soát cho mã nguồn không tin cậy
- Kênh tải có thể hỏng ở nhiều điểm: file lỗi bit trong quá trình truyền, mirror bị xâm
  nhập, attacker chủ động thay binary bằng bản chứa mã độc

Verify trước khi deploy mang lại:

1. **Phát hiện file hỏng** — download lỗi vài bit do mạng, file không nguyên vẹn
2. **Đảm bảo integrity** — binary đúng như bản nhà phát hành công bố, không bị tamper
3. **Đối chiếu baseline** — so hash với giá trị đã biết là tốt
4. **Tự động hóa được** — verify là phép so sánh máy làm được, nhét vào script/CI dễ dàng
5. **Xác thực với checksum nhà phát hành công bố** — không phải tin vào file tải về "trông bình thường"

Rủi ro khi bỏ qua verify — hậu quả của một binary bị thay thế:

- **Malware/backdoor**: mã độc nhúng thẳng vào thành phần lõi của cluster
- **Unauthorized access / cluster takeover**: attacker điều khiển cluster qua backdoor
  trong binary
- **Secrets exfiltration**: binary giả mạo đọc Secret, credential của workload
- **Crypto-mining**: cluster bị mượn tài nguyên đào tiền điện tử — cùng loại hậu quả
  với sự cố dashboard Tesla *(nhắc lại Bài 9 Phần 2)*

## Phần 2 — Hash SHA-256 và các công cụ

### Cơ chế hash

- **Hash function** nhận input kích thước bất kỳ → output độ dài cố định (SHA-256 cho
  ra 256 bit)
- **One-way**: không thể suy ngược từ hash về nội dung gốc — hash không "chứa" file
- **Avalanche effect**: thay đổi **duy nhất 1 bit** của input → hash output khác hoàn toàn,
  không có khái niệm "gần khớp" — chính tính chất này phát hiện mọi thay đổi, kể cả nhỏ nhất
- Verify = tính lại hash của file vừa tải, **so sánh** với hash nhà phát hành công bố:
  khớp → file nguyên vẹn; lệch → hỏng hoặc bị thay

### Công cụ theo nền tảng

```bash
sha256sum <file>          # Linux
shasum -a 256 <file>      # macOS — tương đương
```

*(Lệnh macOS là bổ sung từ nghiên cứu ngoài video — lab Vagrant chạy Linux nên demo dùng
`sha256sum`.)*

Ngoài hash, bài dùng thêm ba công cụ: **cosign** (tool của project **Sigstore** để verify
chữ ký số — cài riêng, không có sẵn), **curl** (tải file) và **jq** (truy vấn JSON từ
command line).

## Phần 3 — Nguồn tải binary chính thức

- Documentation Kubernetes → trang **Download Kubernetes**: hướng dẫn cài kubectl cho
  từng nền tảng, link tải binary mọi version, container images tại **registry.k8s.io**,
  và danh sách architecture được hỗ trợ
- **downloadkubernetes.com** — trang tra cứu link tải cho **mọi version**, kể cả bản cũ
  như 1.29.4 dùng trong demo; các link trỏ về dl.k8s.io và **scriptable** — copy thẳng
  vào script được

Binary nằm trên **dl.k8s.io** theo cấu trúc:

```
https://dl.k8s.io/v<version>/bin/<os>/<arch>/<binary>
```

Mỗi binary có kèm ba file phụ:

| File | Nội dung | Dùng để |
|---|---|---|
| `<binary>` | Binary | Deploy lên node |
| `<binary>.sha256` | Checksum SHA-256 | Verify **integrity** — file nguyên vẹn? |
| `<binary>.sig` | Chữ ký số (signature bundle) | Verify **nguồn gốc** — ai phát hành? |
| `<binary>.cert` | Certificate của người ký | Xác thực identity người ký |

- `<os>/<arch>` phải khớp môi trường: `linux/arm64` cho VM ARM (Apple Silicon),
  `linux/amd64` cho máy x86 — dùng sai arch là binary không chạy

## Phần 4 — Demo: verify checksum kube-apiserver

Tải binary kèm file checksum (bản 1.29.4, arm64 cho lab):

```bash
wget https://dl.k8s.io/v1.29.4/bin/linux/arm64/kube-apiserver
wget https://dl.k8s.io/v1.29.4/bin/linux/arm64/kube-apiserver.sha256
```

### So sánh thủ công

```bash
cat kube-apiserver.sha256        # hash nhà phát hành công bố
sha256sum kube-apiserver         # hash tính từ file vừa tải
```

- Hai chuỗi khớp từng ký tự → file nguyên vẹn; cách này hiểu cơ chế nhưng so bằng mắt
  không dùng được trong automation

### Verify bằng một lệnh

```bash
echo "$(cat kube-apiserver.sha256)  kube-apiserver" | sha256sum --check
# kube-apiserver: OK
```

- File `.sha256` của dl.k8s.io chứa **chỉ hash**, không có tên file — lệnh ghép thành
  chuỗi `"<hash>  <tên file>"` đúng format mà `sha256sum` đọc được
- Chú ý **hai dấu cách** giữa hash và tên file
- `--check` bảo sha256sum tính lại và so sánh — in ra `OK` khi khớp, `FAILED` khi lệch
- Trên macOS thay bằng `shasum -a 256 --check` *(bổ sung từ nghiên cứu ngoài video)*

## Phần 5 — Demo: verify chữ ký bằng cosign

Checksum trả lời "file có đúng như công bố không" — nhưng nếu chính nguồn tải bị xâm
nhập, attacker thay **cả binary lẫn file `.sha256`** thì checksum vẫn khớp. Chữ ký số
trả lời thêm câu hỏi "**ai** phát hành": chữ ký được verify đối chiếu certificate, và
certificate được kiểm tra identity có đúng bên phát hành chính thức hay không
*(bổ sung từ nghiên cứu ngoài video — phân biệt hai lớp verify)*.

Tải kubectl kèm chữ ký và certificate:

```bash
curl -Ls https://dl.k8s.io/v1.29.4/bin/linux/amd64/kubectl -o kubectl
curl -Ls https://dl.k8s.io/v1.29.4/bin/linux/amd64/kubectl.sig -o kubectl.sig
curl -Ls https://dl.k8s.io/v1.29.4/bin/linux/amd64/kubectl.cert -o kubectl.cert
```

Verify:

```bash
cosign verify-blob kubectl \
  --bundle kubectl.sig \
  --certificate kubectl.cert \
  --certificate-identity=signer@kubernetes-releases.iam.gserviceaccount.com \
  --certificate-oidc-issuer=https://accounts.google.com
# Verified OK
```

Ý nghĩa các cờ:

| Cờ | Ý nghĩa |
|---|---|
| `verify-blob` | Verify chữ ký cho một file rời (không nằm trong registry/container image) |
| `--bundle` | File chữ ký `.sig` tải kèm binary |
| `--certificate` | File `.cert` — public key + identity của người ký |
| `--certificate-identity` | Identity kỳ vọng: service account `signer@kubernetes-releases.iam.gserviceaccount.com` của quy trình release Kubernetes |
| `--certificate-oidc-issuer` | Issuer cấp identity đó: `https://accounts.google.com` |

- Output **Verified OK** = chữ ký hợp lệ **và** người ký đúng identity Kubernetes
  release — cả hai lớp integrity + nguồn gốc đều đạt
- Documentation Kubernetes có trang walkthrough verify binary với sẵn lệnh copy-paste —
  và docs **được mở trong phòng thi**, không cần thuộc mặc lòng các cờ

## Phần 6 — Demo: script tự động hóa download + verify

Mỗi binary cần tải 4 file và chạy 2 lệnh verify — làm tay cho cả cụm thành phần là hàng
chục lệnh lặp. Script hóa toàn bộ:

```bash
#!/bin/bash
# Cách dùng: ./download_k8s.sh 1.29.4
VERSION="$1"
ARCH="arm64"                      # đổi thành amd64 theo môi trường
OS="linux"
BASE="https://dl.k8s.io/v${VERSION}/bin/${OS}/${ARCH}"
BINARIES="kube-apiserver kube-controller-manager kube-scheduler kubelet kubectl"

mkdir -p "k8s-${VERSION}-${ARCH}" && cd "k8s-${VERSION}-${ARCH}"

# Tải binary + checksum + chữ ký + certificate cho từng thành phần
for B in $BINARIES; do
  curl -Ls "${BASE}/${B}"        -o "${B}"
  curl -Ls "${BASE}/${B}.sha256" -o "${B}.sha256"
  curl -Ls "${BASE}/${B}.sig"    -o "${B}.sig"
  curl -Ls "${BASE}/${B}.cert"   -o "${B}.cert"
done

# Verify từng binary: checksum trước, chữ ký sau
for B in $BINARIES; do
  echo "$(cat "${B}.sha256")  ${B}" | sha256sum --check
  cosign verify-blob "${B}" \
    --bundle "${B}.sig" --certificate "${B}.cert" \
    --certificate-identity=signer@kubernetes-releases.iam.gserviceaccount.com \
    --certificate-oidc-issuer=https://accounts.google.com
done
```

```bash
chmod +x download_k8s.sh
./download_k8s.sh 1.29.4
```

- Version nhận qua tham số `$1` — chỉ cần đổi đối số cho lần nâng cấp sau
- Mọi binary in ra `OK` + `Verified OK` → bộ binary an toàn để đem đi deploy
- Muốn script dừng ngay ở lần verify thất bại đầu tiên (không tiếp tục tải/verify phần
  còn lại), thêm `set -e` ở đầu script *(bổ sung từ nghiên cứu ngoài video)*

> **Ghi nhớ thi CKS**:
> - Verify checksum: `echo "$(cat <file>.sha256)  <file>" | sha256sum --check` → `<file>: OK` — **hai dấu cách** giữa hash và tên file; macOS dùng `shasum -a 256 --check`
> - URL tải: `https://dl.k8s.io/v<version>/bin/<os>/<arch>/<binary>` kèm `.sha256` / `.sig` / `.cert`; arch phải khớp máy (arm64/amd64); version cũ tra downloadkubernetes.com
> - Verify chữ ký: `cosign verify-blob <file> --bundle <file>.sig --certificate <file>.cert --certificate-identity=signer@kubernetes-releases.iam.gserviceaccount.com --certificate-oidc-issuer=https://accounts.google.com` → `Verified OK`
> - Checksum = integrity; chữ ký + certificate = nguồn gốc phát hành — thi thường yêu cầu cả hai
> - Docs Kubernetes được mở trong phòng thi — trang verify binary có sẵn lệnh copy-paste
> - Nguyên tắc: verify **trước khi** đặt binary vào cluster — kể cả khi tải từ nguồn chính thức

*(Chuẩn hóa phiên âm transcript: "kube-api-server" → kube-apiserver, "co-sign" → cosign,
"JSON quiz" → jq, "download Kubernetes dot com" → downloadkubernetes.com. Lệnh cosign
và script `download_k8s.sh` được viết lại đầy đủ từ các cờ và các bước nêu trong video.)*

*(Transcript giới thiệu bài là "Lesson 9 Verifying Platform Binaries Before Deployment"
— đánh số theo lesson của khóa học; trong chuỗi file của repo đây là Bài 10.)*
