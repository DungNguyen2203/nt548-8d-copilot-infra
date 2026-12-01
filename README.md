# 8D Copilot · NT548 Infrastructure

Terraform quản lý EC2 và mạng AWS. Ansible cấu hình K3s, Argo CD và bootstrap môi trường Academy. Các script node phục vụ kiểm thử triển khai và được playbook nạp từ `ops/scripts`.

| Đường dẫn | Trách nhiệm |
| --- | --- |
| `ops/terraform/` | Hạ tầng AWS và biến cấu hình mẫu |
| `ops/ansible/` | Thiết lập K3s và môi trường Academy |
| `ops/scripts/` | Smoke test trên node và cổng kiểm tra Checkov |
| `.github/workflows/validate.yml` | Kiểm tra Terraform và Ansible khi push hoặc mở pull request |

Từ thư mục gốc, với Terraform 1.12.2 và Ansible 2.18 chạy trên Linux hoặc WSL:

```bash
terraform -chdir=ops/terraform fmt -check
terraform -chdir=ops/terraform init -backend=false -lockfile=readonly
terraform -chdir=ops/terraform validate
ansible-playbook --syntax-check -i localhost, ops/ansible/k3s.yml
```

Xem hướng dẫn triển khai AWS Academy trong `ops/ACADEMY.md` của repo ứng dụng. Khi tách repo, dùng checkout này cho `ops/terraform`, `ops/ansible` và file mà playbook tham chiếu. Repo ứng dụng giữ script tunnel và pipeline phát hành. Lưu state Terraform, inventory thật và khóa máy vận hành ngoài Git.

Snapshot gốc từ repo ứng dụng ở commit `078feaa5bd0179aeb1f84feb8a342d4ccc3a169a`.
