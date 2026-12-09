# UDP/TCP Latency Optimization

## Problem Analysis

**Observed Performance:**
- Scan rate: ~10 Hz (should be higher for laser scanners)
- Max latency: 300-383ms 
- Std deviation: ~60ms (high jitter)

**Root Causes:**

### 1. OLED Updates on Every Packet (CRITICAL)
**Location:** `main/main.c:66, 70`

**Problem:**
- `oled_update_with_wifi_status()` called on EVERY packet
- OLED I2C operations take 20-50ms each
- At 10 Hz scan rate, this adds 200-500ms latency
- Causes high jitter and packet delays

**Impact:** 🔴 CRITICAL - Main cause of latency

---

### 2. LED Flash on Every Packet
**Location:** `main/main.c:72`

**Problem:**
- `led_flash()` called on every packet
- Adds CPU overhead and potential GPIO delays

**Impact:** 🟡 MEDIUM - Contributes to jitter

---

### 3. Low Task Priority
**Location:** `main/main.c:220-222`

**Problem:**
- Data forwarding tasks use priority 4
- Periodic test task uses priority 5 (higher!)
- Low priority means data tasks get preempted

**Impact:** 🟡 MEDIUM - Causes scheduling delays

---

### 4. UART Timeout Too High
**Location:** `components/uart_protocol/uart_protocol.c:41`

**Problem:**
- Timeout set to 6ms per read
- When no data available, wastes 6ms
- Reduces responsiveness

**Impact:** 🟢 LOW - Minor latency contribution

---

## Optimizations Applied

### 1. Remove OLED Updates from Data Path ✅
- Remove `oled_update_with_wifi_status()` calls from packet handling
- Create separate periodic task to update OLED (once per second)
- Reduces latency by 20-50ms per packet

### 2. Remove LED Flash from Data Path ✅
- Remove `led_flash()` from packet handling loop
- LED already blinks in separate task
- Reduces CPU overhead

### 3. Increase Task Priority ✅
- Change data tasks priority from 4 to 6
- Higher than periodic test task (5)
- Ensures real-time data forwarding

### 4. Reduce UART Timeout ✅
- Change from 6ms to 2ms
- Faster response when no data
- Better for bursty traffic

### 5. Add Small Yield on No Data ✅
- When no UART data received, yield briefly
- Prevents CPU spinning
- Better task scheduling

---

## Expected Performance Improvement

**Before:**
- Scan rate: ~10 Hz
- Max latency: 300-383ms
- Std dev: ~60ms

**After (Expected):**
- Scan rate: 20-30+ Hz (depending on laser scanner)
- Max latency: <50ms
- Std dev: <10ms

**Latency Reduction:** ~80-90% improvement

---

## Configuration for Best Performance

For UDP mode (lowest latency):
```bash
$net_mode=udp
$laser_baud=230400  # If laser supports higher baud
$motor_speed=600    # Adjust based on laser specs
$command=restart
```

For TCP mode (more reliable):
```bash
$net_mode=tcp
$laser_baud=230400
$motor_speed=600
$command=restart
```

---

## Testing Commands

### Check scan rate:
```bash
ros2 topic hz /scan
```

### Check latency:
```bash
ros2 topic delay /scan
```

### Monitor network performance:
```bash
# Check UDP packet loss
netstat -su | grep -i "packet receive errors"

# Check network latency
ping <ESP8266_IP>
```

---

## Additional Optimization Tips

1. **WiFi Optimization:**
   - Use 2.4GHz WiFi with good signal strength
   - Reduce WiFi distance to router
   - Avoid WiFi channel interference

2. **Network Configuration:**
   - Use static IP for ESP8266
   - Disable power saving on WiFi router
   - Use QoS to prioritize laser data

3. **Laser Scanner Settings:**
   - Increase baud rate if supported (230400 or 460800)
   - Adjust motor speed for desired scan rate

---

## Version
V1.5.0.260108 - Latency optimizations applied
