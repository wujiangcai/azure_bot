# 腾讯云持久运行部署说明

下面以 Ubuntu/Debian 腾讯云服务器为例。把命令里的 `ubuntu@你的服务器IP` 改成你的真实 SSH 用户和公网 IP；如果你用 root 登录，就改成 `root@你的服务器IP`。

## 1. 本地上传文件

在 Windows PowerShell 里执行：

```powershell
cd C:\Users\caiwujiang\Desktop\bot
scp .\azure_vm_bot.py .\.env ubuntu@你的服务器IP:/home/ubuntu/azure-vm-bot/
```

如果提示远程目录不存在，先执行：

```powershell
ssh ubuntu@你的服务器IP "mkdir -p /home/ubuntu/azure-vm-bot"
```

然后重新执行上传命令。

## 2. 登录服务器并测试

```powershell
ssh ubuntu@你的服务器IP
```

服务器里执行：

```bash
cd ~/azure-vm-bot
chmod 600 .env
python3 --version
python3 azure_vm_bot.py
```

后台模式启动成功会看到：

```text
[HeadlessClient] connected. running without console input.
[AzureVmBot] started
```

按 `Ctrl+C` 停止测试。

## 3. 安装 systemd 服务

服务器里执行：

```bash
sudo tee /etc/systemd/system/azure-vm-bot.service >/dev/null <<'EOF'
[Unit]
Description=Azure VM Bot Autostart Guard
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/azure-vm-bot
ExecStart=/usr/bin/python3 /home/ubuntu/azure-vm-bot/azure_vm_bot.py
Restart=always
RestartSec=10
User=ubuntu
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable azure-vm-bot
sudo systemctl start azure-vm-bot
```

如果你用 root 用户部署，把服务文件里的这些地方改掉：

```text
/home/ubuntu/azure-vm-bot
User=ubuntu
```

改成：

```text
/root/azure-vm-bot
User=root
```

## 4. 查看运行状态和日志

```bash
sudo systemctl status azure-vm-bot --no-pager
sudo journalctl -u azure-vm-bot -f
```

停止服务：

```bash
sudo systemctl stop azure-vm-bot
```

重启服务：

```bash
sudo systemctl restart azure-vm-bot
```

## 5. 当前运行模式说明

`.env` 里已经开启：

```env
AZURE_BOT_HEADLESS=true
AUTOSTART_DEFAULT_ENABLED=true
```

这表示程序会在服务器后台长期运行，并自动检查 Azure VM 状态；如果发现 Azure VM 未运行，会自动尝试开机。

注意：这个后台版不会读取终端输入，所以不能在腾讯云终端里输入 `/status`。如需本地手动测试，可以临时把 `.env` 改成：

```env
AZURE_BOT_HEADLESS=false
```
