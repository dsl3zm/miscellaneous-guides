# WireGuard SSH Setup: Android 16 to Mac Studio

This guide outlines the steps to connect an Android 16 native Linux terminal to a Mac Studio using a direct WireGuard tunnel, utilizing port forwarding on a Google Nest router.

## Phase 1: Network Preparation (Google Nest & Mac Studio)
To ensure the port forwarding rule doesn't break, the Mac Studio needs a static local IP.

1. **Find the Mac Studio MAC Address:**
   * Go to **System Settings > Network**.
   * Click your active connection, then **Details > Hardware**.
   * Note the MAC address.
2. **Set a Static IP in Google Home:**
   * Open the **Google Home app** on your phone.
   * Navigate to **Wi-Fi > Network Settings > Advanced Networking > DHCP IP reservations**.
   * Add the Mac Studio and assign it a static local IP (e.g., `192.168.86.50`).
3. **Configure Port Forwarding:**
   * In **Advanced Networking**, go to **Port management**.
   * Create a new rule for the Mac Studio's static IP.
   * Set both the **Internal Port** and **External Port** to `51820`.
   * Set the **Protocol** to **UDP**.

## Phase 2: Configure the Mac Studio (The Server)
Generate the server-side configuration using the official WireGuard macOS app.

1. Open WireGuard and click **+ > Add Empty Tunnel**.
2. Name the tunnel `MacServer`. 
3. Note the auto-generated **Public Key** (you will need this for the phone).
4. Configure the `[Interface]` section:
   ```ini
   [Interface]
   PrivateKey = <Mac_Auto_Generated_Private_Key>
   ListenPort = 51820
   Address = 10.8.0.1/24
   ```
5. *Do not activate yet.* Leave this window open while you generate the phone's keys.

## Phase 3: Configure the Android 16 Terminal (The Client)
Set up the WireGuard tools inside the native Debian environment on your phone.

1. **Generate Keys on Android:**
   Open the terminal and run:
   ```bash
   wg genkey | tee privatekey | wg pubkey > publickey
   ```
   View and save both keys using `cat privatekey` and `cat publickey`.

2. **Add the Peer to the Mac Studio:**
   Go back to the Mac Studio WireGuard app and append the phone's public key:
   ```ini
   [Peer]
   PublicKey = <Your_Android_Public_Key>
   AllowedIPs = 10.8.0.2/32
   ```
   Save the configuration and click **Activate**.

3. **Create the Android Configuration:**
   In the Android terminal, create and edit the config file:
   ```bash
   sudo nano /etc/wireguard/wg0.conf
   ```
   Add the following configuration (replace the placeholder brackets with your actual keys and home public IP):
   ```ini
   [Interface]
   PrivateKey = <Your_Android_Private_Key>
   Address = 10.8.0.2/32

   [Peer]
   PublicKey = <Your_Mac_Public_Key>
   Endpoint = <Your_Home_Public_IP>:51820
   AllowedIPs = 10.8.0.1/32
   PersistentKeepalive = 25
   ```
   *Note: `AllowedIPs = 10.8.0.1/32` restricts the VPN tunnel strictly to traffic destined for the Mac Studio.*

## Phase 4: Connect and SSH
Ensure **Remote Login** is enabled on the Mac Studio (`System Settings > General > Sharing`).

1. **Start the Tunnel on Android:**
   ```bash
   sudo wg-quick up wg0
   ```
2. **Verify the Connection:**
   Ping the Mac Studio's virtual WireGuard IP:
   ```bash
   ping -c 3 10.8.0.1
   ```
3. **Initiate the SSH Session:**
   If the ping is successful, connect to the Mac:
   ```bash
   ssh username@10.8.0.1
   ```