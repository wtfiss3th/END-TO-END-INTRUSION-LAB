# Phase 6: Data Exfiltration

## Objective

Transfer a file containing simulated financial information from the compromised Windows machine to the Kali Linux attacker machine.

## What I Did

During this phase, I attempted to retrieve the `finance.xlsx` file located in the compromised Windows machine's Public directory.

### 1. Locating the File

I inspected the contents of `C:\Users\Public\` and confirmed that `finance.xlsx` existed.

The directory listing showed:

```text
finance.xlsx       38
```

### 2. Initial Transfer Attempt

My initial download attempt was unsuccessful.

Meterpreter returned:

```text
[-] stdapi_fs_stat: Operation failed: The system cannot find the file specified.
```

### 3. Successful File Transfer

I retried the transfer, and Meterpreter successfully downloaded the file to the Kali Linux machine.

**Transfer Result:**

```text
[*] Downloaded 38.00 B of 38.00 B (100.0%)

[*] Completed: C:\Users\Public\finance.xlsx -> /root/Desktop/finance.xlsx
```

<img width="1919" height="894" alt="Screenshot 2026-11-24 145049" src="https://github.com/user-attachments/assets/7cdc8080-1b91-4baf-8150-b29007c7171f" />

I then confirmed if the file was indeed transferred to the kali machine by running the `ls -ltr` command in my kali machine.

Results:

<img width="874" height="136" alt="Screenshot 2026-12-28 232715" src="https://github.com/user-attachments/assets/956b092b-5a55-4ff8-9613-401e24c7ced1" />

## Conclusion

- The initial transfer attempt failed, but the second attempt completed successfully.

- The `finance.xlsx` file was successfully transferred from the compromised Windows machine to the Kali Linux attacker machine.

- This demonstrated how an attacker could retrieve files from a compromised endpoint during a simulated intrusion.


