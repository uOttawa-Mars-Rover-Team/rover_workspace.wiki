# Service Setup Script

```bash
#!/bin/bash

# ============================================================
# Rover Systemd Services Setup Script
# Sets up CAN and chassis services for the Jetson
# ============================================================

set -e  # Exit on error

# ---------------------- Colors ------------------------------
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# ---------------------- Helpers -----------------------------
log_info()    { echo -e "${GREEN}[INFO]${NC} $1"; }
log_warning() { echo -e "${YELLOW}[WARN]${NC} $1"; }
log_error()   { echo -e "${RED}[ERROR]${NC} $1"; }

check_root() {
    if [ "$EUID" -ne 0 ]; then
        log_error "Please run as root (sudo)"
        exit 1
    fi
}

# ---------------------- Scripts -----------------------------
create_can_start_script() {
    log_info "Creating can-start.sh..."
    cat > /usr/local/bin/can-start.sh << 'EOF'
#!/bin/bash

interface=can0
if [ $# -gt 0 ]; then
    interface=$1
fi

sudo ip link set $interface down
sudo ip link set $interface type can bitrate 1000000
sudo ip link set $interface up
sudo ip link set $interface txqueuelen 1000
EOF
    chmod +x /usr/local/bin/can-start.sh
    log_info "can-start.sh created successfully"
}

create_chassis_start_script() {
    log_info "Creating chassis-start.sh..."
    cat > /usr/local/bin/chassis-start.sh << 'EOF'
#!/bin/bash

source /opt/ros/humble/setup.bash
[ -d /home/roverpc/rover_workspace/src/chassis_controls/lib/arm64 ] && \
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/roverpc/rover_workspace/src/chassis_controls/lib/arm64
[ -f /home/roverpc/rover_workspace/install/setup.bash ] && \
    source /home/roverpc/rover_workspace/install/setup.bash

ros2 launch chassis_controls rover.launch.py use_rviz:=false
EOF
    chmod +x /usr/local/bin/chassis-start.sh
    log_info "chassis-start.sh created successfully"
}

# ---------------------- Services ----------------------------
create_can_service() {
    log_info "Creating can-start.service..."
    cat > /etc/systemd/system/can-start.service << 'EOF'
[Unit]
Description=Starts the CAN network

[Service]
ExecStart=/usr/local/bin/can-start.sh

[Install]
WantedBy=multi-user.target
EOF
    log_info "can-start.service created successfully"
}

create_chassis_service() {
    log_info "Creating chassis-start.service..."
    cat > /etc/systemd/system/chassis-start.service << 'EOF'
[Unit]
Description=Starts the drive system
After=can-start.service

[Service]
User=roverpc
Group=roverpc
ExecStart=/usr/local/bin/chassis-start.sh

[Install]
WantedBy=multi-user.target
EOF
    log_info "chassis-start.service created successfully"
}

# ---------------------- Enable Services ---------------------
enable_services() {
    log_info "Reloading systemd daemon..."
    systemctl daemon-reload

    log_info "Enabling services..."
    systemctl enable can-start.service
    systemctl enable chassis-start.service

    log_info "Starting services..."
    systemctl start can-start.service
    systemctl start chassis-start.service
}

# ---------------------- Verify ------------------------------
verify_services() {
    log_info "Verifying services..."
    local failed=0

    for service in can-start chassis-start; do
        if systemctl is-active --quiet "$service.service"; then
            log_info "$service.service is running"
        else
            log_error "$service.service failed to start"
            failed=1
        fi
    done

    if [ $failed -eq 1 ]; then
        log_warning "One or more services failed, check logs with:"
        echo "  journalctl -u can-start.service"
        echo "  journalctl -u chassis-start.service"
        exit 1
    fi
}

# ---------------------- Main --------------------------------
main() {
    check_root

    log_info "Starting rover services setup..."
    echo "----------------------------------------"

    create_can_start_script
    create_chassis_start_script

    create_can_service
    create_chassis_service

    enable_services
    verify_services

    echo "----------------------------------------"
    log_info "Setup complete!"
}

main
```

## Usage

**Save and run the script:**
```bash
chmod +x setup-services.sh
sudo ./setup-services.sh
```

**Check service status manually:**
```bash
sudo systemctl status can-start.service
sudo systemctl status chassis-start.service
```