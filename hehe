#!/usr/bin/env bash
set -Eeuo pipefail
trap 'echo "Lỗi tại dòng $LINENO. Xem /var/log/percy-setup.log" >&2' ERR
APP=/home/percy
PORT=3000
if [[ $EUID -ne 0 ]]; then exec sudo bash "$0" "$@"; fi
DOMAIN=${1:-}
if [[ -z "$DOMAIN" ]]; then read -rp "Nhập domain: " DOMAIN; fi
DOMAIN=${DOMAIN,,}
if [[ ! "$DOMAIN" =~ ^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$ ]] || [[ ${#DOMAIN} -gt 253 ]]; then
    echo "Domain không hợp lệ. Chỉ nhập tên miền, không có https:// hoặc đường dẫn." >&2
    exit 1
fi
LOG=/var/log/percy-setup.log
: > "$LOG"
run() { "$@" >>"$LOG" 2>&1; }
apt_ready=0
apt_install() {
    if [[ $apt_ready -eq 0 ]]; then
        run apt-get update
        apt_ready=1
    fi
    DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a run apt-get -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install -y "$@"
}
check() {
    if command -v "$1" >/dev/null 2>&1; then
        echo "[OK] $1 da cai"
        return 0
    fi
    echo "[THIEU] $1"
    return 1
}
# Kiem tra theo thu tu yeu cau, sau do cai theo phu thuoc.
for cmd in npm pm2 node nginx; do
    check "$cmd" || true
done
if ! command -v node >/dev/null 2>&1 || ! command -v npm >/dev/null 2>&1; then
    apt_install nodejs npm
fi
if ! command -v pm2 >/dev/null 2>&1; then
    run npm install -g pm2
fi
if ! command -v nginx >/dev/null 2>&1; then
    apt_install nginx
fi
if [[ -f "$APP/percy.rar" ]] && ! command -v unrar-free >/dev/null 2>&1; then
    apt_install unrar-free
fi
if ! command -v fuser >/dev/null 2>&1; then
    apt_install psmisc
fi
if ! command -v curl >/dev/null 2>&1; then
    apt_install curl
fi
echo "Đã cài môi trường"
echo "Đang kiểm tra tất cả cổng TCP đang mở..."
run ss -ltnp
# Tim Percy tren moi cong qua thu muc lam viec cua tien trinh.
percy_listeners() {
    local pid cwd
    while read -r pid; do
        cwd=$(readlink -f "/proc/$pid/cwd" 2>/dev/null) || continue
        if [[ "$cwd" == "$APP" || "$cwd" == "$APP/"* ]]; then
            printf '%s\n' "$pid"
        fi
    done < <(ss -H -ltnp | grep -oE 'pid=[0-9]+' | cut -d= -f2 | sort -u)
}
mapfile -t old_pids < <(percy_listeners)
if ((${#old_pids[@]})) || fuser -n tcp "$PORT" >/dev/null 2>&1 || pm2 describe percy >/dev/null 2>&1; then
    echo "Phát hiện Percy cũ hoặc trùng cổng, đang dọn sạch..."
    run pm2 delete percy || true
    run pm2 save --force
    for signal in TERM KILL; do
        mapfile -t old_pids < <(percy_listeners)
        if ((${#old_pids[@]})); then
            run kill -s "$signal" "${old_pids[@]}" || true
            sleep 2
        fi
    done
    if [[ -n $(percy_listeners) ]]; then
        echo "Percy cũ vẫn đang chạy. Dừng cài đặt." >&2
        exit 1
    fi
    rm -f -- "${PM2_HOME:-/root/.pm2}"/logs/percy-out*.log "${PM2_HOME:-/root/.pm2}"/logs/percy-error*.log
    rm -rf -- "$APP/.next"
else
    echo "Không có Percy cũ hoặc trùng cổng, cài bình thường"
fi
mkdir -p "$APP"
cd "$APP"
if [[ -f percy.rar ]]; then echo "Đang giải nén Percy..."; run unrar-free -x percy.rar; fi
[[ -f package.json ]] || { echo 'Khong tim thay /home/percy/package.json'; exit 1; }
echo "Đang cài dependencies..."
run npm i
echo "Đang cài PM2..."
run npm i pm2 -g
echo "Đang build Percy..."
rm -rf -- "$APP/.next"
run npm run build
echo "Đang kiểm tra cổng $PORT..."
if fuser -n tcp "$PORT" >/dev/null 2>&1; then
    echo "Cổng $PORT đang được sử dụng, đang giải phóng..."
    run fuser -k -TERM -n tcp "$PORT" || true
    sleep 2
    if fuser -n tcp "$PORT" >/dev/null 2>&1; then
        run fuser -k -KILL -n tcp "$PORT" || true
        sleep 2
    fi
fi
if fuser -n tcp "$PORT" >/dev/null 2>&1; then
    echo "Cổng $PORT vẫn bị chiếm. Dừng cài đặt." >&2
    exit 1
fi
echo "Cổng $PORT đã sẵn sàng"
echo "Đang bật Percy cổng $PORT..."
run pm2 start npm --name percy -- run start -- -p "$PORT"
run pm2 save
run pm2 startup systemd -u root --hp /root
echo "Đang tạo percy.conf..."
CONF=/etc/nginx/conf.d/percy.conf
if [[ -f "$CONF" ]]; then
    cp "$CONF" "$CONF.bak"
fi
cat > "$CONF" <<EOF
server {
    listen 80;
    server_name $DOMAIN;
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }

    error_page 404 /index.html;
}
EOF
if ! run nginx -t; then
    if [[ -f "$CONF.bak" ]]; then cp "$CONF.bak" "$CONF"; else rm -f "$CONF"; fi
    echo "Cấu hình Nginx lỗi. Xem $LOG" >&2
    exit 1
fi
run systemctl enable --now nginx
run systemctl restart nginx
echo "Đang cài Certbot..."
run sudo apt update
DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a run sudo apt install -y certbot python3-certbot-nginx
echo "Đang cài SSL cho $DOMAIN..."
run certbot --nginx -d "$DOMAIN" --non-interactive --agree-tos --register-unsafely-without-email --redirect
cd
echo "Đang kiểm tra và khởi động lại Nginx..."
nginx -t && systemctl restart nginx || exit 1
echo "Đang kiểm tra log Percy..."
# Chỉ kiểm tra log mới, không dựa vào lỗi từ lần cài trước.
health_check() {
    for ((i=0; i<30; i++)); do
        if curl -sS --max-time 3 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$PORT/" 2>>"$LOG" | grep -Eq '^[234][0-9]{2}$'; then
            sleep 3
            return 0
        fi
        sleep 2
    done
    return 1
}
collect_logs() {
    pm2 logs percy --nostream --lines 100 > /tmp/percy-setup-pm2.log 2>&1
    cat /tmp/percy-setup-pm2.log >> "$LOG"
}
healthy=0
health_check && healthy=1
collect_logs
if grep -Eqi 'EADDRINUSE|Failed to find Server Action|reading .workers.|Could not find a production build|Cannot find module' /tmp/percy-setup-pm2.log || [[ $healthy -eq 0 ]]; then
    echo "Phát hiện lỗi Percy, đang kiểm tra và khắc phục..."
    if grep -Eqi 'Failed to find Server Action|reading .workers.|Could not find a production build|Cannot find module' /tmp/percy-setup-pm2.log; then
        run pm2 stop percy
        cd "$APP"
        rm -rf -- "$APP/.next"
        run npm i
        run npm run build
    else
        run pm2 stop percy
    fi
    if fuser -n tcp "$PORT" >/dev/null 2>&1; then
        run fuser -k -TERM -n tcp "$PORT" || true
        sleep 2
        if fuser -n tcp "$PORT" >/dev/null 2>&1; then
            run fuser -k -KILL -n tcp "$PORT" || true
            sleep 2
        fi
    fi
    if fuser -n tcp "$PORT" >/dev/null 2>&1; then
        echo "Không giải phóng được cổng $PORT. Xem $LOG" >&2
        exit 1
    fi
    run pm2 flush percy
    run pm2 restart percy
    healthy=0
    health_check && healthy=1
    collect_logs
fi
if [[ $healthy -eq 0 ]] || grep -Eqi 'EADDRINUSE|Failed to find Server Action|reading .workers.|Could not find a production build|Cannot find module|uncaught exception|unhandled rejection' /tmp/percy-setup-pm2.log; then
    echo "Percy vẫn có lỗi. Xem $LOG" >&2
    cat /tmp/percy-setup-pm2.log >&2
    exit 1
fi
run pm2 save
cd
echo "Percy đã phản hồi HTTP, không phát hiện lỗi đã biết trong log mới."
echo "Hoàn tất cài đặt Percy: https://$DOMAIN"
pm2 logs percy --nostream --lines 20
