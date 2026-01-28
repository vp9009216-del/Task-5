# Task-5
import time
from datetime import datetime

# Keywords indicating suspicious activity
SUSPICIOUS_KEYWORDS = [
    "failed password",
    "authentication failure",
    "unauthorized",
    "invalid user",
    "access denied"
]

LOG_FILE = "system.log"
INCIDENT_REPORT = "incident_report.txt"


def detect_incident(log_line):
    """Check if log line contains suspicious keywords"""
    for keyword in SUSPICIOUS_KEYWORDS:
        if keyword.lower() in log_line.lower():
            return True
    return False


def log_incident(log_line):
    """Save detected incident into report file"""
    with open(INCIDENT_REPORT, "a") as report:
        report.write(f"[{datetime.now()}] INCIDENT DETECTED:\n")
        report.write(log_line + "\n\n")


def monitor_logs():
    print("🔍 Incident Response System Started...\n")

    try:
        with open(LOG_FILE, "r") as logfile:
            logfile.seek(0, 2)  # Move to end of file

            while True:
                line = logfile.readline()
                if not line:
                    time.sleep(1)
                    continue

                if detect_incident(line):
                    print("🚨 ALERT! Suspicious Activity Detected!")
                    log_incident(line)

    except FileNotFoundError:
        print("❌ Log file not found. Please check the log file path.")


if __name__ == "__main__":
    monitor_logs()Jan 10 10:22:01 server sshd[1234]: Failed password for invalid user admin
Jan 10 10:22:10 server sshd[1234]: Authentication failure[2026-01-28 14:32:10] INCIDENT DETECTED:
Jan 10 10:22:01 server sshd[1234]: Failed password for invalid user admin
