# FishBot Laser Control - Bug Fixes and Optimizations

## Overview
This document describes critical bugs found in the fishbot-laser-control firmware and the applied fixes.

**Date:** 2026-12-08  
**Version:** V1.5.0.261208  
**Previous Version:** V1.4.0.250711

---

## 🔴 Critical Bugs Fixed

### 1. Blocking Socket Recv - System Hang/Watchdog Reset Risk

**Severity:** CRITICAL

**Location:** 
- `components/tcp_client_protocol/tcp_client_protocol.c:97-98`
- `components/udp_client_protocol/udp_client_protocol.c:90-91`

**Problem:**
Both `recv()` and `recvfrom()` are blocking calls without timeout. If the server stops sending data:
- The `data_tcp_rx_data` task blocks indefinitely
- The watchdog reset never executes
- System watchdog triggers → ESP8266 reboots

**Root Cause:**
Sockets created without receive timeout setting, causing indefinite blocking when no data arrives.

**Fix Applied:**
Added socket receive timeout of 1 second to both TCP and UDP sockets. This allows the receive loop to periodically check connection status and reset the watchdog timer.

**Files Modified:**
- `components/tcp_client_protocol/tcp_client_protocol.c`
- `components/udp_client_protocol/udp_client_protocol.c`

---

### 2. Missing TCP Keepalive Implementation

**Severity:** CRITICAL

**Location:** `components/tcp_client_protocol/tcp_client_protocol.c:54-56`

**Problem:**
Keepalive constants defined in header but never applied. Silent TCP connection failures (e.g., server crash, network partition) won't be detected for extended periods.

**Root Cause:**
Socket options for TCP keepalive were not configured after socket creation.

**Fix Applied:**
Implemented TCP keepalive with the following parameters:
- Keepalive enabled: Yes
- Idle time before keepalive probes: 5 seconds
- Interval between probes: 5 seconds
- Number of probes before timeout: 3 probes
- Total detection time: ~20 seconds

**Files Modified:**
- `components/tcp_client_protocol/tcp_client_protocol.c`

---

### 3. Socket Descriptor Not Invalidated After Error

**Severity:** HIGH

**Location:**
- `components/tcp_client_protocol/tcp_client_protocol.c:81-84`
- `components/udp_client_protocol/udp_client_protocol.c:72-75`

**Problem:**
When `send()` or `recv()` fails, the code sets `is_xxx_client_init_ = false` but doesn't invalidate the socket descriptor. The reconnect logic then tries to shutdown an already-broken socket, potentially causing errors.

**Root Cause:**
Incomplete error handling - socket state not fully reset on errors.

**Fix Applied:**
- Close socket and set descriptor to -1 when send/recv fails
- Properly cleanup socket state before reconnection attempts

**Files Modified:**
- `components/tcp_client_protocol/tcp_client_protocol.c`
- `components/udp_client_protocol/udp_client_protocol.c`

---

### 4. Race Condition on Connection State Flags

**Severity:** HIGH

**Location:**
- `components/tcp_client_protocol/tcp_client_protocol.c:17`
- `components/udp_client_protocol/udp_client_protocol.c:17`

**Problem:**
`is_tcp_client_init_` and `is_udp_client_init_` flags accessed from multiple tasks without synchronization:
- Data tasks read them
- TX/RX functions write them
- Reconnect tasks write them

This could lead to race conditions where one task reads stale values.

**Root Cause:**
Missing volatile qualifier on shared state variables.

**Fix Applied:**
Added `volatile` qualifier to connection state flags to ensure proper memory ordering and visibility across tasks.

**Files Modified:**
- `components/tcp_client_protocol/tcp_client_protocol.c`
- `components/udp_client_protocol/udp_client_protocol.c`

---

## 🟡 Performance Optimizations

### 5. PWM Stop/Start Overhead

**Severity:** MEDIUM

**Location:** `components/mpwm/mpwm.c:40-44`

**Problem:**
Every call to `pwm_set_percent()` stops and restarts PWM, causing:
- Motor speed glitches
- Inconsistent scan frequency
- Unnecessary CPU overhead

**Impact:**
Motor stuttering affects scan quality and mechanical wear.

**Fix Applied:**
Optimized PWM update to modify duty cycle without stopping/starting the PWM peripheral.

**Files Modified:**
- `components/mpwm/mpwm.c`

---

### 6. Unnecessary Delay in UART RX

**Severity:** MEDIUM

**Location:** `components/uart_protocol/uart_protocol.c:43`

**Problem:**
`vTaskDelay(2 / portTICK_PERIOD_MS)` adds 2ms latency to every laser data packet, reducing effective throughput by ~500 packets/second.

**Impact:**
Reduced data rate from laser scanner, potentially missing scan points at high speeds.

**Fix Applied:**
Removed unnecessary delay. The `uart_read_bytes()` function already has built-in timeout handling.

**Files Modified:**
- `components/uart_protocol/uart_protocol.c`

---

## 🟢 Code Quality Fixes

### 7. Duplicate Condition Check

**Severity:** LOW

**Location:** `main/main.c:255`

**Problem:**
Condition `current_status == WIFI_WRONG_PASSWORD` appears twice in the same if statement.

**Fix Applied:**
Removed duplicate condition.

**Files Modified:**
- `main/main.c`

---

## Testing Recommendations

After applying these fixes, test the following scenarios:

1. **Network Reliability:**
   - Disconnect network cable while running → should auto-reconnect
   - Stop server application → should detect and attempt reconnection
   - Block network traffic with firewall → TCP keepalive should detect failure

2. **Long-Duration Testing:**
   - Run for 24+ hours → no watchdog resets
   - Monitor system logs for connection state changes

3. **Performance Testing:**
   - Measure laser data throughput before/after
   - Verify motor speed stability with oscilloscope
   - Check scan quality with known test environment

4. **Edge Cases:**
   - Rapid server restart cycles
   - WiFi signal degradation
   - High network latency (>100ms)

---

## Configuration Notes

The fixes maintain backward compatibility with existing configuration parameters:

- `motor_speed` (default: 600) - Controls scan frequency
- `laser_baud` (default: 115200) - UART baud rate
- `net_mode` (default: "tcp") - Network protocol
- `server_ip` (default: "192.168.4.1") - Server address
- `server_port` (default: "8889") - Server port

---

## Build and Flash

```bash
# Build
docker run -it --rm --privileged -v=/dev:/dev -v `pwd`:`pwd` -w `pwd` xingrz/esp8266-rtos-builder make

# Flash
docker run -it --rm --privileged -v=/dev:/dev -v `pwd`:`pwd` -w `pwd` xingrz/esp8266-rtos-builder make flash
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| V1.5.0.261208 | 2026-12-08 | Critical bug fixes and optimizations |
| V1.4.0.250711 | 2025-07-11 | Previous stable release |
| V1.3.0.alpha.250101 | 2025-01-01 | Mode display and IP features |
| V1.0.0.20230111 | 2023-01-11 | SSD1315 support and key fixes |
| V1.0.0.220919 | 2022-09-19 | Initial release |

---

## Author
Bug fixes applied by Claude Code analysis and automated patching.

## License
Follows original project license: FishBot Open Source Organization
