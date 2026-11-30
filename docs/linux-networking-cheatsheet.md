
# Linux & Networking Cheat Sheet

## Users and Groups
whoami                    # Current user
id                        # User ID and group memberships
groups                    # Groups of current user
getent passwd USER        # User account information
getent group GROUP        # Group information

## Files and Permissions
pwd                       # Current directory
ls -lah                   # List files and permissions
chmod 640 file            # Change file permissions
chmod 750 folder          # Directory permissions
chown user:group file     # Change ownership
stat file                 # File metadata

## Processes and Services
ps aux                    # Running processes
pgrep -af python          # Find Python processes
top                       # Live resource monitoring
systemctl status SERVICE  # Inspect service status
journalctl -u SERVICE     # Service logs

## Pipes and Logs
grep "ERROR" app.log
journalctl -u cron | grep ERROR
cat app.log | tail -20
find /data -name "*.csv"

## Networking
ip -brief address         # Network interfaces
getent hosts example.com  # DNS resolution
ss -tuln                  # Listening ports
curl -I https://example.com

## SSH and File Transfer
ssh user@server_ip
ssh -p 22 user@server_ip
scp file user@server_ip:/path/
scp -P 22 file user@server_ip:/path/

## Common Ports
22    SSH
53    DNS
80    HTTP
443   HTTPS
5432  PostgreSQL
3306  MySQL
6379  Redis
9092  Kafka (common default)

## Important Concepts
IP      = Network address
DNS     = Hostname resolution
Port    = Transport endpoint
SSH     = Secure remote access
SCP     = Secure file transfer
HTTP    = Application communication protocol
TLS     = Secure transport protocol
VPC     = Isolated AWS virtual network
