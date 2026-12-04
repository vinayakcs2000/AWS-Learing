# How to Start StackPort After Restarting Your PC

StackPort is installed inside a Python virtual environment in Ubuntu WSL.

After restarting your PC, you do not need to install StackPort again. You only need to start the AWS Emulator and StackPort.

## 1. Start AWS Emulator

Open Ubuntu Terminal 1 and run:

```bash
aws-emulator --bind 127.0.0.1 --port 9297 --telemetry off
```

Keep this terminal open.

The emulator runs at:

```text
https://127.0.0.1:9297
```

## 2. Start StackPort

Open a second Ubuntu terminal.

Activate the existing Python virtual environment:

```bash
source ~/stackport-env/bin/activate
```

Your terminal should now show:

```text
(stackport-env) vinayak@cskills:~$
```

Start StackPort:

```bash
AWS_ENDPOINT_URL=https://127.0.0.1:9297 stackport
```

You should see:

```text
Uvicorn running on http://127.0.0.1:8080
```

Keep this terminal open.

## 3. Open StackPort Dashboard

Open Google Chrome or another browser in Windows.

Visit:

```text
http://localhost:8080
```

You can now use the StackPort dashboard to view your local AWS resources.

## 4. Terminal Summary

| Terminal | Command | Purpose |
|---|---|---|
| Terminal 1 | `aws-emulator --bind 127.0.0.1 --port 9297 --telemetry off` | Starts AWS Emulator |
| Terminal 2 | `source ~/stackport-env/bin/activate` | Activates StackPort environment |
| Terminal 2 | `AWS_ENDPOINT_URL=https://127.0.0.1:9297 stackport` | Starts StackPort |

## 5. Important Notes

- AWS CLI installation remains installed.
- AWS Emulator installation remains installed.
- StackPort installation remains installed.
- Python virtual environment remains available.
- You do not need to reinstall these applications after restarting your PC.
- You must start AWS Emulator and StackPort again after a PC restart.
- Your emulator currently uses in-memory storage, so buckets and objects may be lost when the emulator stops or your PC restarts.

## 6. Stop Applications

To stop StackPort:

Press:

```text
CTRL + C
```

To stop AWS Emulator, go to Terminal 1 and press:

```text
CTRL + C
```

**Remember:** Start AWS Emulator first, then StackPort.